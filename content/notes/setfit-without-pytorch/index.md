---
title: Serving a SetFit model without PyTorch
date: 2026-12-05
topic: Models
tile: t
draft: true
description: An ONNX embedding, a classifier as two NumPy arrays, and a 200-line server. Plus the telemetry onnxruntime sends by default.
---

A [SetFit](https://arxiv.org/abs/2209.11055) model is two things: a sentence-transformers embedding fine-tuned on
pairs of examples, and a small classifier on top of the embeddings, usually scikit-learn's logistic regression.
Training needs PyTorch. Serving doesn't, and leaving it out makes the serving image smaller, faster to start and
easier to reason about. This is how [autofit2](https://github.com/neospe/autofit2) does it, after replacing its old
TorchServe setup.

![The serving pipeline: tokenizer, ONNX embedding, and a classifier as weight and bias](cover.svg "Everything at serving time: a tokenizer file, an ONNX graph and two NumPy arrays per classifier.")

## The classifier is a matrix product

A fitted logistic regression is a weight matrix and a bias. Its probabilities are a sigmoid (two classes) or a
softmax (more) over one matrix product, so the export saves exactly that, plus the class names, as a NumPy archive:

```python
clf = joblib.load(path)
classes = np.array(clf.classes_.tolist())            # ints or strings, no pickled objects
if len(clf.classes_) == 2:
    weight, bias = clf.coef_[0].astype(np.float32), np.float32(clf.intercept_[0])
else:
    weight, bias = clf.coef_.astype(np.float32), clf.intercept_.astype(np.float32)
np.savez(out_dir / 'heads' / f'{model_id}.npz', classes=classes, weight=weight, bias=bias)
```

The server then computes

$$
p = \sigma(e \cdot w + b) \qquad \text{or} \qquad p = \operatorname{softmax}(e\,W^\top + b)
$$

for an embedding $e$. A nice side effect: the `.npz` file contains no pickle, so loading a classifier can't run code,
which a `.joblib` file can.

## The embedding as ONNX

The sentence-transformers model (transformer, pooling, normalization) is wrapped in a module with plain tensor inputs
and exported with the dynamo-based exporter, with batch size and sequence length as dynamic dimensions:

```python
class Embedding(torch.nn.Module):
    def __init__(self, model):
        super().__init__()
        self.model = model

    def forward(self, input_ids, attention_mask):
        return self.model({'input_ids': input_ids, 'attention_mask': attention_mask})['sentence_embedding']

batch, sequence = torch.export.Dim('batch'), torch.export.Dim('sequence', max=model.max_seq_length)
torch.onnx.export(Embedding(model).eval(), sample_inputs, 'model.onnx',
                  input_names=['input_ids', 'attention_mask'], output_names=['sentence_embedding'],
                  dynamic_shapes={'input_ids': {0: batch, 1: sequence}, 'attention_mask': {0: batch, 1: sequence}},
                  opset_version=18, dynamo=True)
```

The tokenizer is saved next to it as a `tokenizer.json` for the Rust-based `tokenizers` library, with the model's
truncation length and pad token built in.

## Check the export, every time

An export that silently changes the scores is worse than none, so the export checks itself before it writes
anything final. It embeds a few test texts with ONNX and with sentence-transformers, and compares the classifier's
sigmoid or softmax with `predict_proba`. It stops if anything differs by more than 10⁻⁴. The test texts cover the
usual suspects:

```python
CHECK_TEXTS = [
    'a short one',
    'this is a somewhat longer sentence, with punctuation, numbers like 42 and an emoji 🙂',
    'Ein deutscher Satz, damit auch andere Sprachen und Umlaute geprüft werden.',
    ' '.join(['very long text'] * 300),  # longer than max_seq_length: checks truncation
]
```

They are embedded in a batch and alone, which catches padding bugs: a model that gives a different embedding for a
text depending on what else is in the batch has a broken attention mask.

## A server in the standard library

The server is a single file that imports only onnxruntime, `tokenizers` and NumPy, and uses `http.server` for HTTP.
Requests name a model and send texts:

```bash
curl -d '{"model id": "demo-mod-en", "queries": ["have a nice day"]}' localhost:8080
```

Several models can share one embedding: each classifier in an embedding's `heads/` folder is a model, and a new
`.npz` file there is picked up without a restart. That's cheap multi-tenancy. Fifty custom classifiers on one base
embedding cost fifty small arrays, not fifty transformers.

What took the most care was batching. Each embedding has a job queue and one worker thread per device. The worker
takes a request, adds whatever else has queued up meanwhile (up to a pool of texts), sorts the texts by token length
and runs the forward passes over texts of similar length, so a few long texts don't make every batch expensive:

```python
encodings = tokenizer.encode_batch(texts)
lengths = np.array([len(e.ids) for e in encodings])
order = np.argsort(lengths, kind='stable')
for start in range(0, len(texts), MAX_BATCH):
    rows = order[start:start + MAX_BATCH]
    ids = np.full((len(rows), lengths[rows].max()), pad_id, dtype=np.int64)   # padded to this batch only
    ...
```

On GPUs this pays off. On two GTX 1080 Ti, two MiniLM models served 2,900 texts per second to 32 clients with
batching, against 1,200 without, and 220 on an 8-core CPU.

A few small things mattered more than expected:

- `request_queue_size = 128`: `http.server`'s default backlog of 5 resets clients under load.
- `disable_nagle_algorithm = True`: the handler writes headers and body separately, and with Nagle's algorithm the
  body waits for an ACK of the headers. For a keep-alive JSON API, that's a delay on every request.
- `session.intra_op.allow_spinning = 0`: onnxruntime's idle threads spin, taking the CPU away from HTTP and
  tokenizing.
- On GPUs, onnxruntime falls back to the CPU silently if CUDA doesn't load. The server checks which provider it got
  and exits otherwise.

## The telemetry

In November 2026, while the serving container was being tested, it turned out that onnxruntime 1.32 on Linux
connects to Microsoft's telemetry service by default. (The 1.26 GPU build didn't.) The API
call meant for this, `ort.disable_telemetry_events()`, didn't stop it; only an environment variable did, set before
the import:

```python
os.environ.setdefault('ORT_DISABLE_TELEMETRY', '1')
import onnxruntime as ort
```

The serving image sets it as well. If you run onnxruntime in production, it's worth checking what your own processes
connect to.

## Result

The serving image contains Python, the server file, onnxruntime, `tokenizers` and NumPy: 319 MB, running as an
unprivileged user, with `/health` as its health check. The GPU image is about 3 GB, nearly all of it CUDA libraries.
And because the exported files are plain (an ONNX graph, a tokenizer file, NumPy arrays), anything that can run ONNX
can use the models, without autofit2 and without Python.
