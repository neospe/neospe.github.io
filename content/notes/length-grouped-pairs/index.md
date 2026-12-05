---
title: Batching contrastive pairs by length
date: 2026-12-05
topic: Models
tile: s
draft: true
description: A batch is padded to its longest text. Sorting pairs by length in chunks keeps batches random and halves the padding on long-tailed data.
---

SetFit-style fine-tuning trains a sentence embedding on pairs of texts: same class or different class. Batches of
pairs are tokenized together, and every text in a batch is padded to the longest one. With short texts that's cheap.
With a long-tailed corpus, where most texts are short and a few are very long, one long text makes the whole batch
expensive, and with random batches almost every batch has one.

![Padding in random and in length-grouped batches](cover.svg "The same twelve texts in three batches of four. Each batch is padded to its longest text.")

## How much padding?

To put a number on it, here are two English datasets, 2,000 texts each, turned into pairs the way
[autofit2](https://github.com/neospe/autofit2) does it (five rounds, one positive and one negative partner per text:
20,000 pairs), tokenized for MiniLM and batched by 16. The table counts the tokens the model actually processes,
padding included, relative to the real number of tokens:

| Data | Mean tokens per text | Random batches | Length-grouped | Saving |
|---|---:|---:|---:|---:|
| Tweets (Davidson et al.) | 31 | 2.15× | 1.70× | 21% |
| Wikipedia comments (Jigsaw) | 73 | 3.12× | 1.65× | 47% |

With random batches on the Wikipedia comments, two thirds of the computation is spent on padding.

## Sort in chunks, then shuffle

Sorting all pairs by length would minimize padding, but then every batch is full of similar texts, the training
order isn't random any more, and the first batches see only the shortest ones. The usual compromise is to sort
locally. autofit2's batch sampler shuffles the pairs, sorts them by length within chunks of 50 batches, cuts the
chunks into batches and shuffles the batches:

```python
class LengthGroupedBatchSampler(DefaultBatchSampler):
    def __init__(self, dataset, batch_size, drop_last, valid_label_columns=None, generator=None, seed=0):
        super().__init__(dataset, batch_size=batch_size, drop_last=drop_last,
                         valid_label_columns=valid_label_columns, generator=generator, seed=seed)
        self.lengths = np.maximum([len(s) for s in dataset['sentence1']], [len(s) for s in dataset['sentence2']])

    def __iter__(self):
        rng = np.random.default_rng(self.seed + self.epoch)
        order = rng.permutation(len(self.lengths))
        chunk = self.batch_size * 50
        batches = []
        for i in range(0, len(order), chunk):
            part = order[i:i+chunk]
            part = part[np.argsort(-self.lengths[part], kind='stable')]
            batches += [part[j:j+self.batch_size].tolist() for j in range(0, len(part), self.batch_size)]
        for k in rng.permutation(len(batches)):
            yield batches[k]
```

Each batch still comes from a random 800-pair slice of the data and appears at a random point in the epoch; only its
members are similar in length. sentence-transformers takes the class as `batch_sampler` in the training arguments,
so it's a drop-in:

```python
args = SentenceTransformerTrainingArguments(..., per_device_train_batch_size=16,
                                            batch_sampler=LengthGroupedBatchSampler)
```

## Why not less?

Even grouped, the model processes 1.65–1.7 times the real tokens. The reason is the pairs: the two sides of a pair are
padded separately, each to the longest text on its side of the batch, but the sampler can only sort pairs by one
number. It uses the longer of the two texts, in characters. Since the partner of each text is drawn at random, a
short text often comes with a long partner, and one side of the batch is padded anyway.

Two ways to go further, neither implemented here: draw partners of similar length when building the pairs (which
changes the training signal a little), or sort by the sum of both lengths, which balances the two sides better on
average.

## What it buys

A transformer's cost grows with the padded sequence length, attention even with its square, so fewer padded tokens
mean less work per step. How much of that shows up as wall-clock time depends on the hardware and on how much else
the training step does; the numbers above are token counts, not timings. Either way it comes for free: same pairs,
same loss, same number of steps.
