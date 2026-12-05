---
title: One interface for 43 hate speech datasets
date: 2026-12-05
topic: Datasets
tile: l
draft: true
description: Every offensive language dataset has its own format and its own idea of what offensive means. A loader per dataset, shared classes, and the traps in between.
---

Research on hate speech and offensive language has produced dozens of datasets, and nearly every one comes in its
own shape: CSV or TSV, JSON lines, tweet IDs to rehydrate, labels as strings or integers, sometimes in a separate
file, sometimes split into parts with different columns. Combining a few of them for training, or testing a model on
a dataset it wasn't trained on, starts with an afternoon of format wrangling, every time.
[off-load](https://github.com/neospe/off-load) is that afternoon done once: Python loaders for 43 datasets in 18
languages, all returning the same thing.

## One shape

Every loader returns a list of dictionaries with `text` and `label`:

```python
from off_load.loader import en_hate1, hateval2019

data = en_hate1()
data[0]            # {'text': '...', 'label': 'neither'}

es = hateval2019('es')     # multilingual datasets take the language first
```

off-load doesn't ship any data. You download each dataset from its source and put it below `data/`; the default
paths follow the layout of the original repositories, so for datasets published on GitHub, cloning them into the
right place is usually enough. A loader can also read from a MongoDB/GridFS store instead, for setups where the data
lives on a server.

What the loaders deliberately don't do: deduplicate across datasets, or split into train and test. Both depend on
what you're doing, and a loader that does them silently makes results hard to compare.

## Shared classes

Datasets don't agree on what they annotate. Davidson et al. separate hate speech from offensive language, OLID has
offensive vs. not, GermEval has insults, abuse and profanity, HatEval has hate speech against two target groups. To
combine them, `off_load.preproc` maps their labels to shared classes, in two granularities:

- **binary:** none (0) vs. offense (1)
- **multi-class:** none (0), spam (1), profanity (2), insult (3), hate (4)

![Dataset labels mapped to shared classes](cover.svg "Labels of four datasets and the multi-class mapping. The dashed line is a trap: integer labels pass through unchanged.")

Combining datasets is then one line:

```python
from off_load.preproc import MAPPING_BINARYCLASS

data = en_hate1() + en_olid() + hateval2019('en')
X = [d['text'] for d in data if d['label'] in MAPPING_BINARYCLASS]
y = [MAPPING_BINARYCLASS[d['label']] for d in data if d['label'] in MAPPING_BINARYCLASS]
```

The mapping is a judgment call, and it's documented per dataset: every dataset page in the
[documentation](https://off-load.readthedocs.io/) has a table of its labels with their binary and multi-class
class. Where a dataset's categories don't fit (attitudes towards ethnic groups rather than offensiveness, say), the
page says not to use the mappings at all.

## Traps

A few things turned up while building and documenting the loaders that are worth knowing whatever tools you use.

**Integers mean different things.** The mappings map their own class numbers to themselves, so datasets that already
use 0 and 1 pass through. But HatEval's `1` means hate speech, and in the multi-class mapping, class 1 is spam. A
mapping that accepts integers can't know whose integers they are; check before you combine.

**The same data under two names.** A popular Kaggle dataset, *Malignant Comment Classification*, turned out to be the
training set of Jigsaw's *Toxic Comment Classification Challenge* with renamed columns (toxic → malignant, obscene →
rude, insult → abuse, identity_hate → loathe). Same comments, same IDs. Training on one and testing on the other
measures memorization. The documentation now says so on both pages.

**Placeholders instead of tweets.** Many Twitter datasets are published as tweet IDs, and the texts have to be
fetched again. Some come back not as the tweet but as Twitter's notice that "@…'s account is temporarily unavailable
because it violates the Twitter Media Policy", which then ends up as training text, with the tweet's label, unless
the loader filters it. The Italian loader now does.

**Normalization isn't neutral.** The text cleaning function in `preproc` was written for English and German social
media, and it removes control characters and right-to-left scripts. On Hindi or Arabic text it destroys words.
The documentation warns about it now; the general version of this problem is
[its own post](../what-is-a-word/).

## Citing the data

Each dataset belongs to the people who built it. Every dataset page in the documentation has the full reference,
looked up from the publisher's own records (ACL Anthology, Crossref, arXiv) rather than copied from somewhere, and for
datasets that exist only on Kaggle or GitHub, a citation of the dataset itself. If off-load saves you time, cite the
datasets you use.
