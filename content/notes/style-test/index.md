---
title: One interface for many hate speech datasets
date: 2026-12-05
topic: Datasets
tile: l
themeswitch: true
description: Design sample with code, a table, math and a figure. The text is placeholder content.
---

Every hate speech dataset comes in its own format: CSV or TSV, JSON lines, tweet IDs to rehydrate, labels
as strings or integers, sometimes in a separate file. [off-load](https://github.com/neospe/off-load) turns
each of them into the same list of dictionaries, so they can be combined in one line.

## Loading

```python
from off_load.loader import en_hate1, en_olid, hateval2019
from off_load.preproc import MAPPING_BINARYCLASS

data = en_hate1() + en_olid() + hateval2019('en')
X = [d['text'] for d in data if d['label'] in MAPPING_BINARYCLASS]
y = [MAPPING_BINARYCLASS[d['label']] for d in data if d['label'] in MAPPING_BINARYCLASS]
```

Inline code looks like `en_hate4()`, and a shell command like this:

```bash
pip install "off-load[datalake]"
export DATALAKE_ADDR=127.0.0.1:27017
```

## Labels

The datasets don't agree on what offensive means. Some separate profanity from insults, some don't:

| Dataset | Original label | Shared class | Binary |
|---|---|---:|---:|
| en_hate4 | `PROF` | profanity | 1 |
| en_hate4 | `NONE` | insult | 1 |
| en_olid | `NOT` | not offensive | 0 |
| hateval2019 | `1` | hate | 1 |

## Weighting

With $k$ datasets of sizes $n_1, \dots, n_k$, sampling each example with probability proportional to
$n_i^{\alpha}$ for $0 < \alpha \le 1$ keeps the large datasets from drowning out the small ones:

$$
p_i = \frac{n_i^{\alpha}}{\sum_{j=1}^{k} n_j^{\alpha}}
$$

At $\alpha = 1$ this is plain concatenation; at $\alpha = 0$ every dataset gets the same share.

## A figure

![A bar chart with placeholder values](chart.png "Placeholder figure. Captions are written in the image title and may contain *Markdown*.")

> A quote, for completeness: block quotes are set in the muted text colour with a thin rule.

That's all the building blocks: headings, lists, code, tables, math, figures and quotes.
