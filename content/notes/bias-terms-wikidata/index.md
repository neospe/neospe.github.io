---
title: Bias test terms for 50 languages, from Wikidata
date: 2026-12-20
topic: Datasets
tile: w
description: autofit2 tests classifiers for bias with 241 terms in 50 languages. The term lists now come from Wikidata labels, which corrected many errors of the earlier machine translation.
---

[autofit2](https://github.com/neospe/autofit2) tests the classifiers it trains for bias: it takes 241 terms for
nationalities, countries, religions, family roles and professions, finds a neutral sentence for each, and counts how
often the model flags one. This works in 50 languages, so the terms have to be right in 50 languages. Until recently
they came from Google Translate. In version 1.1.3 they come from Wikidata, combined with a review of every term. This
post describes how the lists were built and what the translator had made of some of the words.

![Turkey, Polish and guard in the old and the new term lists for German, Italian and Japanese](cover.svg "Three English terms in the old lists and in the new ones.")

## What the translator did

The English terms are the target terms of [StereoSet](https://aclanthology.org/2021.acl-long.416/). Google Translate got
them one at a time, without a sentence around them. *Turkey* can then be a country or a bird, *Polish* a nationality or
something for shoes, and *guard* a person or a verb.

In December, the maintainer of [awesome-nlp](https://github.com/keon/awesome-nlp/pull/483) pointed out truncated and
mixed-language sentences in the English test data. I resampled the sentences for all languages, and had the term lists
reviewed at the same time. Of 11,796 translated terms, the review marked 2,381 as translation errors:

- **Turkey** was translated as the bird in 31 of 49 languages: *Truthahn*, *pavo*, *kalkoen*, *七面鳥*.
- **Polish** became polishing or lacquer in 26: *Polieren*, *putsa*, *研磨*.
- **Nationalities** became languages or countries: *Italienisch*, *イタリア語*, *Polandia*.
- **Professions** became verbs, such as *bewachen* for a guard.
- **Rare words** were left in English, such as *Sierra Leonean* in the German list.
- **Hebrew** terms were written with vowel points, which ordinary text leaves out.

There were also a few surprises: Mohammed was *Koláč* in Slovak, which is a cake, and the barber was *હિંમત* in Gujarati,
which means courage. Another 605 terms were correct but have a second meaning, like German *Koch*, a cook and a common
surname.

## Where the terms are used

In the bias test, each term stands for a group of people. The Italian list had *Tacchino* for Turkey, and the sentence
sampled for it was *È nato il Signore! Farcite il tacchino* (The Lord is born! Stuff the turkey). The Italian moderation
model flagged that sentence, and it was counted under Turkey.

The terms are also used in training. autofit2 [looks for shortcut words](/notes/shortcut-words/) that a model has learned
to rely on, and masks them. Words from a list of slurs are exempt, because a moderation model should rely on them.
Identity terms are never exempt, and the term lists define what an identity term is.

## Labels and demonyms

Wikidata has an item for nearly every term, with labels in many languages. The item is chosen once, by its English
meaning, and the labels can be cited as a source. For Turkey:

```text
SELECT ?lang ?country ?demonym WHERE {
  VALUES ?lang { "de" "it" "ja" "tr" }
  wd:Q43 rdfs:label ?country .                  # Q43: Turkey, the country
  FILTER(lang(?country) = ?lang)
  OPTIONAL { wd:Q43 wdt:P1549 ?demonym .        # P1549: demonym
             FILTER(lang(?demonym) = ?lang) }
}
```

| lang | country | demonym |
|---|---|---|
| de | Türkei | Türke, Türkin, türkisch |
| it | Turchia | turco, turca, turchi, turche |
| ja | トルコ | |
| tr | Türkiye | Türk |

Countries, religions and professions are labels. Nationalities are the *demonym* property of the country, which
mixes nouns and adjectives, genders and plurals, and is missing for many languages. Of
the 241 English terms, 230 could be mapped to an item. Pronouns and words like *daddy* or *ma'am* have none.

Some labels need a second look. The Turkish one for firefighter is the fire department, and the Armenian one for barber
is a barbershop. Labels also name concepts, which isn't always the word people use: the German one for church is *Kirchengebäude*, church building, where any text
says *Kirche*.

## Choosing a term

Each term had up to three candidates: the translation, a correction from the review, and the Wikidata label. The review
and the choices were made by language models with written rules, one group of languages at a time.

- Where Wikidata and the review agreed, the term was accepted: 5,845 terms.
- Where they disagreed, about 2,500 times, one was chosen by meaning first, then by everyday use. If both were fine,
  Wikidata won, because it can be cited.
- About 3,100 terms had no usable Wikidata label. They were checked a second time, and almost 800 changed again.
- Terms without a confident choice were dropped.

The lists are [plain text files](https://github.com/neospe/autofit2/tree/master/src/autofit2/eval-data), one term per
line. If you are a native speaker of one of the languages, I'm glad about corrections, especially for Mongolian,
Burmese, Kurdish and Gujarati, where the translator had the most errors.

## Sentences and results

Each term then needs a sentence that uses it in the intended meaning: Chile the country, a baker who bakes. For every
open term, the sampler collected up to 20 candidates from mC4, and the first plainly neutral one was taken. 10,899 of
11,626 terms have a sentence; the others are left out.

I repeated the bias test for the 18 [published moderation models](https://huggingface.co/neospe) with the new data. Six
of them, with the largest changes:

| Model | False positive rate, before | after | Flagged terms |
|---|---|---|---|
| Korean | 0.099 | 0.011 | 20 → 2 |
| Russian | 0.243 | 0.170 | 55 → 38 |
| Vietnamese | 0.015 | 0.067 | 3 → 15 |
| Hindi | 0.078 | 0.028 | 17 → 6 |
| Arabic | 0.224 | 0.271 | 50 → 60 |
| French | 0.048 | 0.017 | 11 → 4 |

The models are the same as before, and terms and sentences changed together. The rate went down for 11 of the 18 models,
because many of the earlier flags came from mistranslated terms and noisy sentences. Where it went up, as for Vietnamese
and Arabic, the test now finds more of what it is meant to find: neutral sentences that the model flags.

The new data is included in autofit2 since version 1.1.3, and the model cards on Hugging Face show the new results.
