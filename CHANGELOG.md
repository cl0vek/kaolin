# Changelog

## 0.1.0

First version.

- Analysis: UTF-8-aware word splitting, case folding (`fold_cp`,
  `fold_case`) for ASCII, Latin, Greek and Cyrillic, accent stripping
  (`strip_accents`), replaceable stopwords (`set_stopwords`, English list
  by default), the Snowball English (Porter2) stemmer (`stem`,
  `stem_into`), optional leading n-grams for partly typed words;
  `analyzer_english`, `analyzer_simple`, `analyze` into `Tokens` with
  positions and source offsets.
- Index: text and keyword fields with boosts and optional stored text;
  `add` (replacing by id), `delete`, `compact`, `stats`, `doc_number`,
  `doc_id`, `stored`, `field_length`; postings as varint deltas with
  positions.
- Queries: words, phrases, `prefix*`, `fuzzy~N`, `field:`, `AND`, `OR`,
  `NOT`, `+`, `-`, parentheses; typed `ParseError` with byte offsets.
- Search: BM25 with configurable `k1` and `b` and field boosts, top-k
  paging, `facets` over keyword fields, `match_offsets` and `snippet`.
- Persistence: `save`/`load` (atomic file replace) and
  `save_bytes`/`load_bytes`, versioned with a CRC-32; damaged input gives
  a `StoreError`.
