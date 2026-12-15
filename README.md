# Kaolin

Full-text search for Cave. Kaolin keeps an inverted index in memory: you
define fields, add documents, and search them with a small query language
(words, `"phrases"`, `prefix*`, `fuzzy~1`, `field:word`, `AND`/`OR`/`NOT`,
`+`/`-`, parentheses). Results are ranked with BM25, can be paged and
counted by facet, and come with highlighted snippets. An index saves to
and loads from one checksummed file.

Text is analyzed by a UTF-8-aware tokenizer, case folding (ASCII, Latin,
Greek, Cyrillic), optional accent stripping, a replaceable stopword list
and the Snowball English (Porter2) stemmer, which gives exactly the stems
of Snowball's own C implementation. It has no dependencies.

## Using it

Depend on the package by its source directory in your `quarry.manifest`:

```
entry:src/main.cave
dep:kaolin=../kaolin/src
```

and build with Quarry:

```sh
quarry build --compiler /path/to/cave --manifest my-app/quarry.manifest
```

Without Quarry, pass the same directory to the compiler:
`cave build main.cave --dep kaolin=../kaolin/src`.

## Guide

### A first search

An index is built in three steps: create it with an analyzer, define its
fields, add documents. A document is an id and (field, value) pairs.

```cave
use kaolin::Index

fn add(ix: &mut Index, id: &str, title: &str, body: &str, tag: &str) {
    var d = kaolin::doc_new(id)
    kaolin::doc_add(&mut d, "title", title)
    kaolin::doc_add(&mut d, "body", body)
    kaolin::doc_add(&mut d, "tag", tag)
    match kaolin::add(ix, &d) {
        Ok(n) => { }
        Err(e) => { print("not added") }
    }
}

fn main() -> i32 {
    var ix = kaolin::index_new(kaolin::analyzer_english())
    let t = kaolin::add_text_field(&mut ix, "title", 2.0, true)
    let b = kaolin::add_text_field(&mut ix, "body", 1.0, true)
    let g = kaolin::add_keyword_field(&mut ix, "tag", true)
    add(&mut ix, "a", "Kaolin", "Kaolin is a soft white clay mineral.", "mineral")
    add(&mut ix, "b", "Porcelain", "Porcelain is made by heating kaolin clay.", "craft")
    add(&mut ix, "c", "Pottery", "Potters shape clays on a wheel.", "craft")
    match kaolin::search_str(&mut ix, "clay", 0, 10) {
        Ok(r) => {
            for i in 0..len(r.docs) {
                var line = kaolin::doc_id(&ix, r.docs[i])
                std::append_str(&mut line, " ")
                std::append_f64(&mut line, r.scores[i])
                print(&line)
            }
        }
        Err(e) => { }
    }
    return 0
}
```

```text
c 0.14181954802880328
a 0.12974028053108186
b 0.12974028053108186
```

"clays" in document `c` matches "clay" because both stem to `clay`. `c`
ranks first because its body is the shortest; `a` and `b` tie and go in
document order.

`add_text_field` takes a name, a boost (the field's BM25 score is
multiplied by it) and whether to store the text, which `stored`,
`snippet` and `match_offsets` need. A keyword field keeps each value
whole: `tag:craft` matches it exactly (case and all), and `facets` counts
its values. Fields must be defined before the first document; field names
are 1 to 64 ASCII letters, digits, `_`, `.` or `-`, starting with a letter
or `_`. Adding a document whose id is already in the index replaces it.

### Queries

`parse` turns query text into a `Query` for one index; `search` runs it.
`search_str` does both.

| Query | Matches |
|-------|---------|
| `clay` | the word, analyzed like indexed text, in any text field |
| `"white clay"` | the words at consecutive positions in one field |
| `porce*` | any term starting with `porce` (folded, not stemmed) |
| `kaolim~1`, `kaolim~` | any term within one edit (`~2`: two) |
| `title:clay`, `title:(a OR b)` | only in field `title` |
| `tag:craft`, `tag:"two words"` | a keyword field's value, exactly |
| `a b`, `a AND b` | both |
| `a OR b` | either |
| `-a`, `NOT a` | documents without `a` |
| `+a` | `a` is required, also inside an OR group |
| `( ... )` | grouping |

`AND` binds tighter than `OR`, so `a b OR c` is `(a AND b) OR c`. Words
side by side are joined by AND; set `ix.default_and = false` to join them
by OR. A query of only excluded clauses (`-draft`) matches every document
but those. A stopword matches nothing and drops out of its clause, so
`the clay` is `clay`. A word the analyzer splits (`full-text`) becomes a
phrase. `AND`, `OR` and `NOT` are operators only in capitals.

A query that cannot be parsed gives a `ParseError` with its kind and byte
offset:

```cave
fn main() -> i32 {
    var ix = kaolin::index_new(kaolin::analyzer_english())
    let b = kaolin::add_text_field(&mut ix, "body", 1.0, false)
    let queries = std::bytes_from_str("clay AND|(clay OR dust|\"white clay|colour:red|*lay|clay~3")
    var start = 0
    for i in 0..len(queries) + 1 {
        if i < len(queries) && queries[i] != '|' {
            continue
        }
        let q = std::clone_bytes(queries[start:i])
        start = i + 1
        match kaolin::parse(&mut ix, &q) {
            Ok(q) => { print("ok") }
            Err(e) => {
                var m: bytes = seq_new()
                kaolin::append_parse_error(&mut m, e)
                print(&m)
            }
        }
    }
    return 0
}
```

```text
missing search term at byte 8
( without ) at byte 0
unterminated phrase at byte 0
unknown field at byte 0
bad wildcard at byte 0
bad fuzzy suffix at byte 5
```

### Results, paging and facets

`search(ix, q, offset, limit)` returns a `Results`: `total` matching
documents, `matches` (all of them, ascending), and the page `docs` /
`scores` from `offset` to `offset + limit`, best first. Equal scores go
to the lower document number. Only the page is sorted, with a heap, so a
small page of a large result is cheap.

`facets(ix, results, field, max)` counts the values of a keyword field
over all matching documents, most frequent first:

```cave
use kaolin::Index

fn add(ix: &mut Index, id: &str, body: &str, tag: &str) {
    var d = kaolin::doc_new(id)
    kaolin::doc_add(&mut d, "body", body)
    kaolin::doc_add(&mut d, "tag", tag)
    let r = kaolin::add(ix, &d)
}

fn main() -> i32 {
    var ix = kaolin::index_new(kaolin::analyzer_english())
    let b = kaolin::add_text_field(&mut ix, "body", 1.0, true)
    let g = kaolin::add_keyword_field(&mut ix, "tag", false)
    add(&mut ix, "1", "red clay brick", "building")
    add(&mut ix, "2", "white clay bowl", "craft")
    add(&mut ix, "3", "clay roof tile", "building")
    add(&mut ix, "4", "glass bowl", "craft")
    match kaolin::search_str(&mut ix, "clay", 0, 2) {
        Ok(r) => {
            var m = std::bytes_from_str("total ")
            std::append_i64_decimal(&mut m, r.total as i64)
            std::append_str(&mut m, ", page of ")
            std::append_i64_decimal(&mut m, len(r.docs) as i64)
            print(&m)
            let f = kaolin::facets(&ix, &r, "tag", 10)
            for i in 0..len(f.values) {
                var line = std::clone_bytes(&f.values[i])
                push(line, '=')
                std::append_i64_decimal(&mut line, f.counts[i])
                print(&line)
            }
        }
        Err(e) => { }
    }
    return 0
}
```

```text
total 3, page of 2
building=2
craft=1
```

### Highlighting

`match_offsets(ix, q, doc, field)` gives the byte ranges (start, end
pairs) of the words that the query matches in a stored text field;
`snippet` picks the passage of about `width` bytes holding the most
matched words (the earliest such passage) and wraps them in your
markers. Newlines and tabs become spaces;
`...` marks cut ends.

```cave
fn main() -> i32 {
    var ix = kaolin::index_new(kaolin::analyzer_english())
    let b = kaolin::add_text_field(&mut ix, "body", 1.0, true)
    var d = kaolin::doc_new("k")
    kaolin::doc_add(&mut d, "body", "Kaolinite is a clay mineral. Rocks rich in kaolinite are known as kaolin or china clay.")
    let r = kaolin::add(&mut ix, &d)
    match kaolin::parse_str(&mut ix, "\"china clay\" OR kaolin*") {
        Ok(q) => {
            let o = kaolin::match_offsets(&mut ix, &q, 0, "body")
            var m: bytes = seq_new()
            for i in 0..len(o) {
                std::append_i64_decimal(&mut m, o[i] as i64)
                push(m, ' ')
            }
            print(&m)
            print(&kaolin::snippet(&mut ix, &q, 0, "body", 50, "<b>", "</b>"))
        }
        Err(e) => { }
    }
    return 0
}
```

```text
0 9 43 52 66 72 76 81 82 86 
...rich in <b>kaolinite</b> are known as <b>kaolin</b> or <b>china</b>...
```

The lone "clay" at byte 15 is not marked: the query asks for the phrase.

### Analysis

An `Analyzer` turns text into terms. `analyzer_english()` folds case,
strips accents, drops the English stopwords, stems, and keeps words of 1
to 64 bytes; `analyzer_simple()` only folds case and accents. Change the
plain fields of either before giving it to `index_new`:

- `lowercase`, `fold_accents`, `stem` (bools);
- `min_token_bytes`, `max_token_bytes`: longer or shorter words are
  skipped (they still take a position);
- `ngram_min`, `ngram_max`: when `ngram_min` is above 0, each indexed word
  also gives its leading `ngram_min` to `ngram_max` characters as terms
  at the same position, so that a partly typed word (`kaol`) matches
  without a `*`;
- the stopwords, with `set_stopwords(&mut a, "words separated by spaces")`
  (an empty text removes them all).

A word is a run of characters other than ASCII punctuation and spaces,
Latin-1 punctuation, general and CJK punctuation, symbols and emoji; text
that is not valid UTF-8 splits words too. Use `analyze` to see what the
index will see:

```cave
fn main() -> i32 {
    var a = kaolin::analyzer_english()
    var t = kaolin::tokens_new()
    kaolin::analyze_str(&mut a, "The Potters' Wheels: Café-Résumés, généralisation!", &mut t)
    var m: bytes = seq_new()
    for i in 0..kaolin::token_count(&t) {
        std::append_bytes(&mut m, &kaolin::token_bytes(&t, i))
        push(m, '@')
        std::append_i64_decimal(&mut m, t.pos[i] as i64)
        push(m, ' ')
    }
    print(&m)
    let w = std::bytes_from_str("generalizations")
    print(&kaolin::stem(&w))
    return 0
}
```

```text
potter@1 wheel@2 cafe@3 resum@4 generalis@5 
general
```

`t.src_start[i]` and `t.src_end[i]` give each term's byte range in the
original text. The stemmer is also available on its own (`stem`,
`stem_into` with a reusable `Stemmer`); give it lowercase words.

### Updating and deleting

`add` with an existing id replaces the document; `delete(ix, id)` removes
one. Both leave a tombstone: the old postings stay, skipped, until
`compact(ix)` rewrites the index without them and renumbers the live
documents (in their old order). `stats(ix)` reports live and deleted
documents, distinct terms and the bytes held. BM25 statistics count only
live documents.

### Saving and loading

`save(ix, path)` writes the whole index — fields, analyzer settings,
stopwords, documents, postings and stored text — to one file, atomically
(written to `path.tmp`, synced, renamed). `load(path)` reads it back.
`save_bytes` and `load_bytes` do the same in memory.

```cave
fn main() -> i32 {
    var ix = kaolin::index_new(kaolin::analyzer_english())
    let b = kaolin::add_text_field(&mut ix, "body", 1.0, true)
    var d = kaolin::doc_new("one")
    kaolin::doc_add(&mut d, "body", "porcelain needs kaolin")
    let r = kaolin::add(&mut ix, &d)
    var data = kaolin::save_bytes(&ix)
    match kaolin::load_bytes(&data) {
        Ok(back) => {
            var ix2 = back
            match kaolin::search_str(&mut ix2, "porcelain", 0, 10) {
                Ok(res) => { print(&kaolin::doc_id(&ix2, res.docs[0])) }
                Err(e) => { }
            }
        }
        Err(e) => { }
    }
    data[20] = data[20] ^ 1
    match kaolin::load_bytes(&data) {
        Ok(back) => { print("loaded") }
        Err(e) => {
            var m: bytes = seq_new()
            kaolin::append_store_error(&mut m, e)
            print(&m)
        }
    }
    return 0
}
```

```text
one
checksum mismatch
```

The file starts with the magic `KAOLINIX` and a 4-byte format version
(1), and ends with a CRC-32 of everything before it. Loading checks the
checksum and then every count, length, posting list and term order, so a
damaged or hostile file gives a `StoreError` (`Io`, `BadMagic`,
`UnsupportedVersion`, `BadChecksum`, `Truncated`, `Corrupt`) rather than a
trap or a broken index.

### Scoring

Each matching (clause, field) pair adds

    boost * idf * tf * (k1 + 1) / (tf + k1 * (1 - b + b * dl / avgdl))

with `idf = ln(1 + (N - df + 0.5) / (df + 0.5))`, where `N` is the number
of live documents, `df` the live documents holding the term in that
field, `tf` its count in the document's field, `dl` the field's length in
terms (stopwords not counted) and `avgdl` the field's average over live
documents. A phrase uses the sum of its terms' idf and its own frequency;
prefix and fuzzy clauses add each expanded term. Excluded clauses add
nothing. Set `ix.k1` (default 1.2) and `ix.b` (0.75); values out of range
(`k1` negative or not finite, `b` outside 0 to 1) fall back to the
defaults. `ix.max_expansions` (default 1024) bounds the terms a prefix
(in term order) or fuzzy clause (closest first) expands to.

## API

| Item | Purpose |
|------|---------|
| `index_new(a) -> Index` | An empty index using analyzer `a` |
| `add_text_field(ix, name, boost, stored) -> i32` | Define a text field (-1 if refused) |
| `add_keyword_field(ix, name, stored) -> i32` | Define a keyword field (-1 if refused) |
| `field_index(ix, name)`, `field_index_str` | A field's number, or -1 |
| `doc_new(id)`, `doc_new_bytes(id) -> Doc` | A document to add |
| `doc_add(d, field, value)`, `doc_add_bytes` | Add a field value (repeatable) |
| `add(ix, &d) -> Result<i32, AddError>` | Add or replace; the document number |
| `AddError` | `EmptyId`, `UnknownField`, `TooLarge`, `Full` |
| `delete(ix, id)`, `delete_str -> bool` | Delete by id |
| `compact(ix)` | Drop deleted documents, renumber |
| `doc_number(ix, id)`, `doc_number_str -> i32` | Number of a live id, or -1 |
| `doc_id(ix, doc) -> bytes` | Id of a document number |
| `doc_count(ix)`, `is_live(ix, doc)` | Live documents |
| `stored(ix, doc, field) -> bytes` | Stored text of a field |
| `field_length(ix, doc, field) -> i32` | Terms in a document's field |
| `stats(ix) -> Stats` | `docs`, `deleted`, `fields`, `terms`, `postings_bytes`, `stored_bytes` |
| `parse(ix, text)`, `parse_str -> Result<Query, ParseError>` | Parse a query |
| `ParseError`, `ParseErrorKind` | `kind` and byte `offset`; kinds `Empty`, `MissingTerm`, `UnexpectedClose`, `MissingClose`, `UnterminatedPhrase`, `UnknownField`, `MisplacedOperator`, `BadWildcard`, `BadFuzzy`, `TooComplex` |
| `append_parse_error(out, e)` | Describe a parse error |
| `search(ix, &q, offset, limit) -> Results` | Run a query: `total`, `docs`, `scores`, `matches` |
| `search_str(ix, text, offset, limit)` | Parse and run |
| `facets(ix, &r, field, max) -> Facets` | Keyword value counts: `values`, `counts` |
| `match_offsets(ix, &q, doc, field) -> [i32]` | Matched byte ranges |
| `snippet(ix, &q, doc, field, width, pre, post) -> bytes` | Highlighted passage |
| `save(ix, path)`, `load(path)` | Index file (path as bytes) |
| `save_bytes(ix)`, `load_bytes(data)` | Index as bytes |
| `StoreError`, `append_store_error(out, e)` | `Io(code)`, `BadMagic`, `UnsupportedVersion`, `BadChecksum`, `Truncated`, `Corrupt` |
| `Index` fields `k1`, `b`, `default_and`, `max_expansions` | Search settings (saved with the index) |
| `analyzer_english()`, `analyzer_simple() -> Analyzer` | Analyzers |
| `set_stopwords(a, words)`, `set_stopwords_bytes`, `english_stopwords()` | Stopwords |
| `is_stopword(a, word)`, `normalize(a, word)` | Fold and test a word |
| `analyze(a, text, &mut t)`, `analyze_str` | Text to `Tokens` |
| `tokens_new`, `tokens_clear`, `token_count`, `token_start`, `token_end`, `token_bytes`, `token_eq_str` | Token access |
| `stem(word)`, `stemmer_new()`, `stem_into(st, word, out)` | Snowball English stemmer |
| `fold_cp(cp)`, `fold_case(text)`, `strip_accents(text)` | Case and accent folding |
| `ln(x)`, `bm25_idf(n, df)`, `bm25_term(...)` | Scoring arithmetic |
| `crc32(data)`, `levenshtein(a, b, max)` | Checksum, bounded edit distance |
| `Field`, `QNode`, `Query` | Inspectable structures |

## Limits

- **One process, one thread, in memory.** The whole index lives in memory;
  a file is written and read whole. There is no incremental or concurrent
  writing.
- **Languages.** Case folding covers ASCII, Latin-1, Latin Extended-A,
  basic Greek and Cyrillic; accent stripping covers U+00C0 to U+017F.
  There is no Unicode normalisation (a decomposed `é` is `e` plus a
  combining mark, which is a word character) and no word segmentation for
  scripts written without spaces: a run of Chinese or Japanese is one word.
  Stemming is English only.
- **Stopwords in phrases** take a position, so `"start the engine"`
  matches "start a engine" but not "start engine".
- **Prefix and fuzzy** clauses expand to at most `max_expansions` terms.
  Fuzzy matching scans the field's whole dictionary, about 7 ms per field
  for 250,000 terms; prefix matching is a binary search in sorted terms.
- **Sizes.** Document numbers are `i32`; ids up to 64 KiB and a
  document's values up to 10^9 bytes in all; up to 250 fields; queries up to 64 KiB, 32 levels of nesting,
  1024 clauses in a group and 4096 nodes.
- **Positions** are per field; values of a repeated field are 100
  positions apart.
- **Deletes** are tombstones until `compact`, which renumbers documents.
- **File format** version 1. The index file is not encrypted and holds
  the stored text in clear.

## Examples

- `examples/idx`: `idx build LIST INDEX` indexes the files named in LIST
  (one path per line; first line as title, the rest as body, extension
  as a keyword) and saves the index; `idx search INDEX "query"` prints
  the ten best files with snippets and counts by extension; `idx stats
  INDEX` prints the statistics.
- `examples/grepsearch`: `grepsearch "query" FILE...` splits Markdown
  files at their headings and searches the sections in memory, printing
  `FILE:LINE heading` with a highlighted snippet and matches per file.

```sh
quarry build --compiler /path/to/cave --manifest examples/grepsearch/quarry.manifest
examples/grepsearch/quarry-out 'heading:limits unicode' ../*/README.md
```

## Testing

`cave test tests/kaolin_test.cave --dep kaolin=src` runs 292 tests:
folding, the tokenizer, published Porter2 vectors (`consign`... and
`knack`... from the Snowball site) and Snowball 3 special cases, the
query parser and every error kind, query semantics, BM25 values worked by
hand, paging and top-k, facets, highlighting, n-grams, and persistence
(every truncation and every bit flip of a saved index is rejected, and
every byte of one rewritten to five values with a valid checksum loads or
fails without a trap). The file tests write in `/tmp`, or in the
directory named by `KAOLIN_TEST_DIR`.

Cross-checks (scripts in `_crosscheck/kaolin/`), over a corpus of 13,314
documents (8,983 rendered man pages and 4,331 text files from
`/usr/share/doc`, 132 MB):

- **Stemmer**: 373,910 words (the corpus vocabulary, 150,000 random
  strings and suffix combinations; 99,846 with non-ASCII letters) stemmed
  by kaolin and by libstemmer 3.1.1 (Snowball's C implementation):
  identical output.
- **BM25**: 3,000 random queries (terms, phrases, prefixes, fuzzy terms,
  fields, booleans) against an independent Python implementation: the
  same top 10 for all 3,000, scores within 7.1e-15.
- **Matching**: 3,000 more random queries, evaluated by brute force in
  Python: the same document sets for all 3,000.

On that corpus with `--release`: indexing takes 4.1 s (91 MB peak),
the saved file is 34 MB and loads in 0.3 s. The random queries (often a
dozen clauses each) take 1.4 ms on average with only words and phrases,
8 ms with prefixes (expanding to up to 1,024 terms each) and 20 ms with
fuzzy terms.

## License

MIT OR Apache-2.0, at your option.
