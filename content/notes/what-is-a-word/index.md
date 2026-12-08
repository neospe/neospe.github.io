---
title: What is a word? Counting attention per word in 50 languages
date: 2026-10-13
topic: Models
tile: w
description: Python's \w splits Hindi, Arabic and Tamil words apart. What it takes to add up a transformer's attention per word in many scripts.
---

[autofit2](https://github.com/neospe/autofit2) looks for shortcuts: words a fine-tuned classifier has learned to rely
on although they say nothing about the label. To find them, it measures how much attention each word receives after
fine-tuning, compared with the base model. That needs an answer to a question that sounds trivial: where does a word
begin and end? In English, almost any answer works. In 50 languages, the obvious one breaks.

![The Hindi word for book: five code points, two of them combining marks](cover.svg "Python’s `\w` matches the letters but not the vowel signs, so the word falls apart into three consonants. Adding the combining marks to the character class keeps it whole.")

## From tokens to words

A transformer attends between tokens, not words. The tokenizer can report, for each token, the character span it
covers (`return_offsets_mapping=True`). So the attention a word receives is the sum over the tokens whose span
overlaps the word's span:

```python
enc = model.tokenizer(texts, padding=True, truncation=True, return_tensors='pt',
                      return_offsets_mapping=True, return_special_tokens_mask=True)
offsets, special = enc.pop('offset_mapping'), enc.pop('special_tokens_mask')
a = attention_maps(model, enc)                      # batch x seq x seq, mean over layers and heads
mask = enc['attention_mask'].float()
received = (a * mask[:, :, None]).sum(1) / mask.sum(1, keepdim=True)   # attention each token receives
received = received * ((mask > 0) & (special == 0))                    # drop padding, [CLS], [SEP]
received = received / received.sum(1, keepdim=True)                     # share per text

for m in WORD.finditer(text):
    share = sum(received[b, j] for j, (start, end) in enumerate(offsets[b].tolist())
                if end > start and start < m.end() and end > m.start())
```

Everything now depends on `WORD`, the regular expression that defines a word.

## `\w` isn't a word character in every script

The natural choice is `\w+`. Here is what Python's `re` makes of a few short phrases:

| Language | Text | `re.findall(r'\w+', text)` |
|---|---|---|
| German | Hand aufs Herz | `Hand` `aufs` `Herz` |
| Hindi | किताब पढ़ो | `क` `त` `ब` `पढ` |
| Arabic (vocalized) | كَتَبَ الوَلَدُ | `ك` `ت` `ب` `الو` `ل` `د` |
| Tamil | தமிழ் மொழி | `தம` `ழ` `ம` `ழ` |
| Thai | ภาษาไทยง่าย | `ภาษาไทยง` `าย` |

The Hindi word *किताब* (book) comes out as three single consonants, and the vowel signs are gone. The reason is the
Unicode category. In `re`, `\w` matches characters for which `str.isalnum()` is true: letters and digits. Vowel signs
in Devanagari or Tamil are *combining marks* (category `Mc` or `Mn`), and so are the Arabic short vowels (harakat), the
nukta and the Thai tone marks:

```python
>>> import unicodedata
>>> for ch in 'िढ़ْ':
...     print(hex(ord(ch)), unicodedata.category(ch), unicodedata.name(ch), ch.isalnum())
0x93f Mc DEVANAGARI VOWEL SIGN I False
0x922 Lo DEVANAGARI LETTER DDHA True
0x93c Mn DEVANAGARI SIGN NUKTA False
0x652 Mn ARABIC SUKUN False
```

For the attention count this is worse than it looks. The fragments aren't words, so they are never in any wordlist;
and since they are short and frequent, they collect attention from many unrelated words. The ranking of "words the
model relies on" then fills up with consonants.

## Adding the marks back

The third-party [`regex`](https://pypi.org/project/regex/) module gets this right; its `\w` includes marks. autofit2
avoids the extra dependency and builds the missing character class itself, once, from the Unicode database:

```python
def _marks():
    """a regex character class of the combining marks, which \\w leaves out"""
    ranges, start = [], None
    for i in range(0x110000):
        if unicodedata.category(chr(i)).startswith('M'):
            start = i if start is None else start
        elif start is not None:
            ranges.append((start, i - 1)); start = None
    return ''.join(f'\\U{a:08x}-\\U{b:08x}' if a != b else f'\\U{a:08x}' for a, b in ranges)

MARKS = _marks()
WORD = re.compile(rf"[\w{MARKS}'#@-]+")
```

The apostrophe, `#`, `@` and `-` are in the class too, so that *don't*, hashtags, mentions and hyphenated compounds
stay whole; they are stripped from the edges afterwards. With the marks added, every phrase in the table comes out as
its words: `किताब` `पढ़ो`, `كَتَبَ` `الوَلَدُ`, `தமிழ்` `மொழி`.

The marks matter in Latin script too, as soon as text is decomposed (more on that below). Turkish *lübnan* (Lebanon),
written as *u* plus a combining diaeresis, is `lu` `bnan` for `\w+`, and Vietnamese *Việt* is `Vie` `t`. With the marks
in the class, both stay whole.

The loop over all 1.1 million code points runs once at import: about 0.2 seconds, and 299 ranges with the Unicode 14
data of Python 3.11. Because it reads the running Python's Unicode database, marks added in later Unicode versions
are picked up without a code change.

## The same word, two spellings

Unicode can write many characters in two ways: precomposed (*ü* as one code point) or decomposed (*u* followed by a
combining diaeresis). The two forms, NFC and NFD, look identical on screen and are different strings. autofit2's bias
evaluation sentences turned out to contain 1,078 lines in NFD, in 45 of their 50 languages: the script that had sampled
them matched terms on NFKD-normalized text and then wrote out the normalized sentence instead of the original.

That breaks two things. The first is comparison: a decomposed word is never equal to the same word in a wordlist or a
training text, which are usually precomposed. The second was less expected. The tokenizer of multilingual-e5
normalizes most scripts by itself, but not Hangul:

| Text | NFC | NFD |
|---|---|---|
| 유럽 (Europe) | `▁유럽` | `▁` `ᄋ` `ᅲ` `ᄅ` `ᅥ` `ᆸ` |
| Việt | `▁Việt` | `▁Vi` `ẹ` `t` |
| lübnan | `▁l` `üb` `nan` | `▁l` `üb` `nan` |

A decomposed Hangul syllable is a sequence of jamo, the letters of the alphabet, and the tokenizer passes them on one
by one. Of the 111 Korean terms and their sentences, 124 of the 222 strings reached the model in this form, which it hardly ever saw in pretraining. The
Korean bias evaluation had measured a model that could barely read its input: recomputed on normalized text, the
false positive rate rose from 0.117 to 0.146.

The fix is one normalization, applied to everything that gets compared. Training texts, wordlists and the evaluation
sentences are all converted to NFC when they are loaded, the form most text on the web already has:

```python
x_train = [unicodedata.normalize('NFC', item['text']) for item in train_data]
```

## Inflection, compounds, particles

A word boundary is only half of it. The detection compares the words it finds with wordlists: words a model may
legitimately rely on, such as slurs for a hate speech classifier. Those lists contain base forms, while texts contain
inflected forms and compounds. autofit2 counts a word as listed if it begins with a listed word of at least four
letters: Danish *lort* covers *lorte* and *lortet*, and a listed German *Dreck* would cover *Drecksack*. Shorter listed words only match
exactly, or with a plural *s* or *es*, because a three-letter prefix matches far too much.

Four letters is too many for Korean and the CJK scripts, where one character is a syllable or a whole word. Korean
also attaches particles directly to the word: *한국어를* is *한국어* (Korean) plus the object marker *를*. For words that
start with a Hangul or CJK character, two characters are enough:

```python
minimum = lambda w: 2 if unicodedata.name(w[0], '').startswith(('HANGUL', 'CJK')) else 4
listed = lambda w: (w in whitelist or any(w[:k] in whitelist for k in range(minimum(w), len(w)))
                    or (w.endswith('s') and w[:-1] in whitelist) or (w.endswith('es') and w[:-2] in whitelist))
```

The prefix rule only covers compounds that begin with the listed word. German just as often puts it at the end:
*Saudreck* contains *Dreck* but doesn't begin with it. The script that samples the bias evaluation sentences, which only
has to reject offensive ones, matches listed words anywhere in a word. For masking, that would be too generous: every
word that happens to contain a short listed word would count as legitimate and escape the mask.

## What this doesn't solve

Chinese, Japanese and Thai don't put spaces between words, and a regular expression can't find boundaries that aren't
marked. In these languages a "word" is a run of characters up to the next space or punctuation mark: `我喜欢读书` (I like
reading) is one word, and so is `日本語を勉強する` (to study Japanese). The attention is still counted correctly, just for
longer units, and the prefix rule only helps where the listed word comes first. Doing better needs a segmenter per
language, which is a dependency autofit2 doesn't take on for the sake of a ranking.

Where boundaries are ignored even though they exist, it goes wrong quickly. The old sampler found a sentence for each
bias term by substring search. Hungarian *apu* (dad) matched in *kapunk* (we get). In Korean, the search ran on the
decomposed text, where a substring can start in the middle of a syllable: the jamo of 기자 (journalist) occur in 자기장
(magnetic field), across the boundary between 기 and 장, and 그녀 (she) matched inside a slur. That put an offensive
sentence into the set of neutral ones and made "she" look like a false positive. The resampled sentences match whole
words of the NFC text, by the same definition as above. In
Burmese and Thai, substring search is the only option, and it fails the same way: ရှေ့နေ (lawyer) turns up inside
ရှေ့နောက် (back and forth), and Thai ชาเรีย (sharia) inside วิชาเรียน (school subject). Those sentences were only
caught by reading them.

So the definition of a word that autofit2 uses is: a run of letters, digits and combining marks, plus a few joining
characters; matched against wordlists by prefix, with a shorter prefix where characters carry more meaning. It's not
linguistics, but it keeps words whole in every script that separates them with spaces, and that turns a ranking full of
consonants back into a ranking of words.
