> ## 📦 This repository is archived — use the new app
>
> **👉 [Coptic Transliterator](https://coptic.nayrouzstudio.com)** — live at
> **<https://coptic.nayrouzstudio.com>** · source:
> **[shehatam-dev/coptic-transliterator-app](https://github.com/shehatam-dev/coptic-transliterator-app)**
>
> This is the original (2020) rule-based Coptic → Latin transliterator. Its
> successor is an installable, **offline-capable PWA** with an on-screen Coptic
> keyboard, interlinear view, a liturgical text library (Tasbeha, Doxologies,
> Raising of Incense, the Divine Liturgy), a pronunciation guide, and optional AI
> enhancement. Its engine follows the Church's Greco-Bohairic pronunciation and is
> where all rule development now happens.
>
> The in-between Streamlit version,
> [coptic-transliterator-llm](https://github.com/shehatam-dev/coptic-transliterator-llm),
> is archived too.

# Coptic Transliteration Tool

The vision of this project is to provide an easy, bulk transliteration service
between Coptic and Latin script. The primary use case (Coptic → Latin script) is
to allow English speakers who do not read Coptic to follow along with church
services by offering transliterated text with accurate and transparent
pronunciations.

This tool supports 1-to-1 mapping for all Coptic letters. Special (1-to-many)
environments are supported for Alpha (ⲁ), Veeta (ⲃ), Gamma (ⲅ), Ei (ⲉ), and
Eeta (ⲏ).

[![Downloads](https://pepy.tech/badge/coptictranslit)](https://pepy.tech/project/coptictranslit) [![PyPI version](https://badge.fury.io/py/coptictranslit.svg)](https://badge.fury.io/py/coptictranslit)

## Installation

The maintained package is [`coptictranslit`](https://pypi.org/project/coptictranslit/)
on PyPI:

```sh
pip install coptictranslit
```

For everyday use, open the app at <https://coptic.nayrouzstudio.com>. Current
development happens in the
[coptic-transliterator-app](https://github.com/shehatam-dev/coptic-transliterator-app)
repository.

## Copyright and license

`coptictranslit` is released under the MIT license. See `LICENSE.txt` for more
information.

## Citation

If you use this tool in your program or research, we would appreciate a citation:

> [Coptic Transliteration Tool](https://github.com/shehatam-dev/coptic-transliterator/blob/master/Coptic%20Transliteration%20Tool.pdf), May 2020, Michael Shehata, Montclair State University of New Jersey, U.S.

## Collaborators

- Michael Shehata (shehatam.dev@gmail.com)
- Radobice Fass (radobice.fass@gmail.com)

## IPA Pronunciation Guide

"a" - [ɑː] as in "mark"\
"l" - [l] as in "lion"\
"r" - [r] as in "rope"\
"n"- [n] as in "no"\
"s" - [s] as in "see"\
"m" - [m] as in "may"\
"sh" - [ʃ] as in "she"\
"k" - [k] as in "key"\
"i" - [i] as in "eat"\
"e" - [ɛ] as in "send"\
"h" - [h] as in "happy"\
"t" - [t] as in "time"\
"ph" - [f] as in "Phil"\
"v" - [v] as in "vacation"\
"z" - [z] as in "zoo"\
"x" - [k s] as in "taxi"\
"o" - [oʊ] as in "code"\
"p" - [p] as in "pizza"\
"ps" - [p s] as in "wraps"\
"kk" - [k] as in "key"\
"mm" - [m] as in "may"\
"nn" - [n] as in "no"\
"ng" - [ŋ] as in "sing"\
"ia" - [i ə] as in "idea"\
"b" - [b] as in "boy"\
"g" - [g] as in "game"\
"d" - [d] as in "day"\
"th" - [θ] as in "thanks"\
"ch" - [tʃ] as in "chart"\
"w" - [w] as in "way"\
"dh" - [ð] as in "they"\
"gh" - [ɣ] as in "غني" (closest English equivalent is [g])\
"kh" - [x] as in "خمسة" (closest English equivalents are either [k] or [h])\
" ' " - [ʔ] as in "uh-oh" (sound just preceding "u" and "o", known as a glottal stop)

## References

The rules were mainly gathered from senior Coptic readers and experts in Coptic
churches.

- Makar, Father Kyrillos. The Coptic Language. Coptic Orthodox Diocese of the Southern USA. Retrieved from https://www.suscopts.org/deacons/coptic/FT-Coptic%20Language-Lectures.pdf.
- K. Gorman. 2016. Pynini: A Python library for weighted finite-state grammar compilation. In Proc. ACL Workshop on Statistical NLP and Weighted Automata, 75-80.
