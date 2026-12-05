---
title: Training your own BPEmb, and why the vocabularies have to line up
date: 2026-12-05
topic: Models
tile: w
draft: true
description: Subword embeddings with SentencePiece and GloVe sound like two commands. The trouble is in between, where a BPE model and an embedding file have to agree on every piece.
---

[BPEmb](https://github.com/bheinzerling/bpemb) (Heinzerling and Strube, LREC 2018) provides subword embeddings for
275 languages: a byte-pair-encoding model per language, trained on Wikipedia, and GloVe vectors for its pieces. They
are small, fast and need no tokenizer beyond the BPE model, which makes them a good input layer for classical
classifiers. When the domain is far from Wikipedia, such as tweets full of emoji, it makes sense to train your own.
The [bpemb](https://github.com/neospe/bpemb) repository is a pipeline for that, and the `BPEmb` class loads its output
like the published models:

![Reordering GloVe vectors to the BPE model’s piece order](cover.svg "GloVe writes vectors by frequency; BPEmb reads them by piece ID. The vectors are rewritten in the model’s order, and pieces without a vector get the one of `<unk>`.")

```python
from bpemb import BPEmb
emb = BPEmb(model_file='en-custom-50k.model', emb_file='en-custom-50k-vectors.txt', dim=300)
```

The recipe has three steps: learn subwords, encode the corpus with them, train GloVe on the encoded corpus. Each step
is one tool. The work is in making their outputs fit together.

## 1. Learn the subwords

SentencePiece trains the BPE model, reading the corpus line by line:

```python
spm.SentencePieceTrainer.train(sentence_iterator=SentenceIterator(INPUT_PATH),
                               model_prefix=MODEL_NAME, model_type='bpe', vocab_size=VOCAB_SIZE)
```

Two lessons from this step:

- **Don't subsample.** SentencePiece can train on a sample of the input (`input_sentence_size`). It's faster, but
  the results were clearly better with all of the data; the training time was worth it.
- **The vocabulary size depends on how much data there is.** The published BPEmb models go up to 200k pieces, which
  suits Wikipedia-sized corpora. On a smaller corpus, many of 200k pieces occur only once and get poor vectors;
  10k–50k worked better.

Vocabulary size also decides what becomes a piece. A run of four laughing emoji, at three sizes:

| Vocabulary | Pieces |
|---|---|
| 10k | `▁🤣` `🤣` `🤣` `🤣` |
| 20k | `▁🤣` `🤣🤣` `🤣🤣` |
| 50k | `▁🤣🤣🤣` `🤣🤣` |

Declaring emoji as `user_defined_symbols` doesn't guarantee them a piece either: it only means they're always cut out
as one piece *if* they're in the vocabulary. And adding Wikipedia text to get more data pushes the Twitter-specific
pieces out. For better emoji pieces, the only real fix was more tweets.

## 2. Encode the corpus, with sampling

GloVe learns a vector for every token it sees in the encoded corpus. So every piece of the BPE model has to occur in
the encoded corpus, or it gets no vector. That's not a given: BPE learns intermediate pieces during training that the
encoder then never outputs, because a longer piece always wins.

The fix is subword regularization: encode every line several times, with sampling, so that rarer segmentations show
up as well:

```python
>>> for _ in range(5):
...     sp.encode('This is a test', out_type=str, enable_sampling=True, alpha=0.1)
['▁', 'This', '▁', 'is', '▁a', '▁', 't', 'e', 'st']
['▁T', 'h', 'i', 's', '▁is', '▁a', '▁', 'te', 's', 't']
['▁T', 'h', 'is', '▁', 'is', '▁', 'a', '▁', 't', 'est']
['▁This', '▁is', '▁a', '▁', 'te', 's', 't']
['▁This', '▁is', '▁', 'a', '▁', 't', 'e', 'st']
```

The pipeline writes ten samples per line, which makes the GloVe corpus ten times larger. That's the price for a
vector per piece.

## 3. Train GloVe, write a header

GloVe's reference implementation trains on a single text file through its `demo.sh`. Two settings matter here:
`VOCAB_MIN_COUNT` has to be low enough to keep rare pieces, and the vectors need a header line
(`write_header=1`), because BPEmb loads them with gensim's `load_word2vec_format`, which expects the word2vec text
format: a first line with the vocabulary size and the dimension.

## 4. Line the vocabularies up

This is where it broke. `BPEmb` assumes that the piece with id *i* in the BPE model has its vector in row *i* of the
embedding. GloVe writes its vectors sorted by frequency. When the two orders differ, `BPEmb` returns the wrong
vectors; when the embedding has fewer rows than the model has pieces, it fails with an `IndexError`.

Two things make them differ:

- **Pieces that never occurred.** Even with sampling, a few pieces can be missing from the encoded corpus. Here only
  two were: the special symbols `<s>` and `</s>`, which never appear in text.
- **Characters that don't survive the trip.** Invisible and control characters (zero-width joiners, bidirectional
  marks, other format characters) end up in pieces, and then get lost in GloVe's vocabulary or, at the latest, when
  BPEmb loads the vectors, so a piece and its vector no longer match.

The second is fixed before training, by normalizing the text. For this English Twitter corpus, that meant dropping
control and format characters, and a few blocks that were only noise in it (Braille, Arabic, combining diacritics):

```python
# keep emoji and ordinary punctuation, drop invisible, zero-width, bidirectional and control characters
bidi_classes = ['', 'L', 'EN', 'ES', 'ET', 'CS', 'WS', 'ON']
text = ''.join(c for c in text if not unicodedata.category(c).startswith('C')
               and unicodedata.bidirectional(c) in bidi_classes)
```

That's a balance: tweets need emoji and many special characters, so normalizing everything to ASCII isn't an option,
but the invisible ones have to go. (For a multilingual corpus the same filter would be far too aggressive, since it
throws out right-to-left scripts entirely.)

The first is fixed after training: the embedding file is rewritten in the BPE model's piece order, with the header
BPEmb expects. Pieces without a vector get the vector of `<unk>`, and `<s>` and `</s>` are put back explicitly:

```python
vocab = [sp.id_to_piece(i) for i in range(sp.get_piece_size())]
with open(MODEL_NAME + '-vectors.txt') as f:
    vectors = {line.split(' ', 1)[0]: line for line in f}     # GloVe's output, any order
unk = vectors['<unk>']
with open(MODEL_NAME + '-vectors-aligned.txt', 'w') as f:
    f.write(f'{len(vocab)} {DIM}\n')
    for piece in vocab:
        f.write(vectors.get(piece, unk.replace('<unk>', piece, 1)))
```

(The repository's version scans the whole file for every piece, and tries prefix matches before falling back to
`<unk>`. The dictionary above leaves out the prefix matches, runs in linear time, and can't write two lines for one
piece, which would shift every row after it.)

## 5. Test the round trip

The only test that really proves the alignment goes through BPEmb itself: compare the BPE model's vocabulary with the
order of the loaded vectors, and embed a few strings to check that the vectors are the ones in the file. That covers
the whole path from string to piece id to row to vector:

```python
emb = BPEmb(model_file='en-50k-100d.model', emb_file='en-50k-100d-vectors.txt', dim=100)
vocab = [sp.id_to_piece(i) for i in range(sp.get_piece_size())]
for piece, key in zip(vocab, emb.emb.index_to_key):
    if piece != key:
        print('error:', piece, '!=', key)
```

## In short

- Train SentencePiece on all of the data, with a vocabulary sized to the corpus, not to Wikipedia.
- Encode the corpus several times with sampling, so that every piece occurs.
- Normalize away invisible characters before any of it.
- Rewrite the vectors in the BPE model's piece order, and test through `BPEmb` itself.

None of these steps is hard. The original paper doesn't need to mention them because they show up only when you train
your own: a BPE model and an embedding are two separate files that have to agree on every single piece.
