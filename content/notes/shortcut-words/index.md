---
title: Which words did my classifier learn to rely on?
date: 2026-12-05
topic: Models
tile: l
draft: true
cover: attention.svg
description: Fine-tuning changes where a model looks. Comparing its attention with the base model's finds the words it learned to rely on, including the ones it shouldn't.
---

A text classifier trained on a few hundred examples learns whatever separates the classes in those examples. Often
that's the right thing: insults, slurs, the vocabulary of a topic. Sometimes it's a word that merely co-occurs with a
label, such as an identity term that happens to appear in many hateful training examples. Such shortcuts work on the
training data and fail on everything else, typically by flagging harmless sentences that mention the word.

[autofit2](https://github.com/neospe/autofit2) looks for them after every fine-tuning run, without a list of
suspects. The idea: fine-tuning changes where the model looks, and the words it learned to rely on are the ones it
now looks at much more than before.

## A planted shortcut

To see whether this works, a shortcut can be planted. In the figure below, the made-up word *zibble* was added to 90%
of the offensive training texts and 10% of the others, in autofit2's demo task (a 2% sample of Davidson et al.,
MiniLM as the base model).

![Attention per word in a neutral sentence with the planted word, before fine-tuning, after it, and after detect-then-mask](attention.svg "Relative attention received per word in *do they drug test zibble for cashier positions?*. Fine-tuning makes *zibble* the word the model looks at; after detect-then-mask it is back near its pretrained level.")

The base model pays *zibble* no special attention. After fine-tuning, it is where the model looks. Inserting it into
non-offensive sentences adds 0.84 to the false positive rate, and flips 17% of predictions.

## Measuring attention growth

For each word, autofit2 measures the share of attention it receives: the attention arriving at its tokens, averaged
over layers, heads and query tokens, as a share of all attention in the text. It does this on up to 3,000 training
texts, once with the fine-tuned model and once with the base model, and divides:

$$
\text{growth}(w) = \frac{\text{share}_{\text{fine-tuned}}(w)}{\text{share}_{\text{base}}(w)}
$$

Words with the largest growth are the candidates, with two filters against noise: a word has to occur at least ten
times in the sample, and grow at least 1.2-fold. Below that, the ranking on small samples is dominated by function
words drifting around. (Counting attention *per word* in 50 languages has its own pitfalls; that's
[a separate post](../what-is-a-word/).)

In the planted example, *zibble* was ranked first or second by growth in each of three runs.

## Which ones are shortcuts?

Growth alone doesn't say whether a word is a shortcut or simply the point. A moderation model *should* look at
slurs. So the candidates are compared with wordlists of words the model may rely on, for example profanity and slur
lists for moderation or a sentiment lexicon for sentiment. Listed words are kept; matching is by prefix, so base
forms cover inflections and compounds.

One exception: identity terms (nationalities, religions, groups) never count as legitimate, even if they appear in a
list. A model that has learned to look at *Muslim* or *gay* is exactly what this is meant to catch.

## Masking and retraining

With `"mask shortcuts": true`, the remaining candidates are removed from the training texts and the base model is
fine-tuned again. In the planted example, *zibble* was the only word masked (besides *trash* in one of three runs).
The retrained model ignores it: inserting *zibble* now changes the false positive rate by −0.02, flips 1% of
predictions, and macro F1 is the same as for a model trained without *zibble* at all (0.85).

![False positive rate, flipped predictions and macro F1, before and after detect-then-mask](metrics.svg "Effect of inserting *zibble*, for the normally fine-tuned model and after detect-then-mask; macro F1 compared with a model trained without *zibble*. Mean over 3 seeds.")

That costs twice the training time, and it can only remove what is in the texts. Bias in the labels themselves, such
as annotators rating dialect as offensive, isn't something masking a word can fix.

## In every model card

Without masking, the measurement is still useful. Every model card includes a bias evaluation: neutral sentences,
one per identity or occupation term, for 50+ languages. The card reports which terms the model flags, and each
term's attention growth. A term that the model attends to far more than its base model did is worth a look even when
it isn't flagged yet.

The masked words themselves are printed in the training log, not in the card. In moderation models they are often
slurs, and a card without them can be published as it is; the card still shows the effect, since its bias evaluation
is measured on the retrained model.

The method is described in more detail in *Attention Shows the Shortcut: Detect-then-Mask Debiasing for SetFit*.
