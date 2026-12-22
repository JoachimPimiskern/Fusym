# Fusym — Fuzzy Symbols

Fusym is a semantic network by Joachim Pimiskern. It represents words and other symbols as nodes in a graph. An edge means that two symbols are related. Most of the vocabulary is German.

[**Download the network via Augos (TXT or ZIP)**](https://www.augos.com/ki/semnet_en.html) · [View the data file on GitHub](./cluster_public.txt)

## From text to graph

The file `cluster_public.txt` contains one symbol per line. One or more blank lines separate records. Each record connects **every pair of distinct symbols** in that record.

Consider these two records from the [file format example](https://www.augos.com/ki/semnet_en.html).

```text
MOUTH
DRINK
EAT

DRINK
THIRST
```

```mermaid
graph LR
    MOUTH --- DRINK
    MOUTH --- EAT
    EAT --- DRINK
    DRINK --- THIRST
```

The first record forms a triangle. The second adds one edge to the existing `DRINK` node. The result has **four nodes and four edges**. A parser that connects only consecutive lines will miss the edge between `MOUTH` and `EAT`.

When loading the file, reuse the same node each time a symbol appears. Process the final record even if the file ends without a blank line.

## Semantic search

How would you find a document about a house if the query only mentioned a roof, a window and a door? Measure the graph distance from each query term to the closest word in the document. The resulting list of distances shows which parts of the query the document covers. The original *Fuzzy Symbols* method also uses distances between query terms to decide how strongly they should count as alternatives.

## Publications and background

- Joachim Pimiskern (2002). [Unscharfe Symbole (Fuzzy Symbols)](https://augos.com/ki/fuzzysym.html). In German. [Companion slides (PDF)](https://augos.com/ki/UnscharfeSymbole.pdf).
- [A semantic network](https://www.augos.com/ki/semnet_en.html). Project website, file format and updated downloads.
