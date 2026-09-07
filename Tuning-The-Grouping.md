# Tuning the grouping

The stage that decides the quality of everything after it. If the clustering is
wrong, the rewriting is confidently wrong, and no prompt fixes it.

This page was rewritten after reading `main.py` rather than `config.yaml`. Most
of what the configuration file appears to offer at this stage is not connected to
anything, and the one setting that does work behaves in the opposite direction
from what its name suggests. Both are covered below.

## What actually runs

`main.py` groups articles in one call:

```python
aggregate_similar_articles(articles, similarity_matrix, config.get('similarity_threshold', 0.66))
```

and that function hard-codes the algorithm:

```python
AgglomerativeClustering(
    metric='precomputed',
    linkage='average',
    distance_threshold=threshold,
    n_clusters=None
)
```

So the grouping is always agglomerative clustering with average linkage, run on
the distance matrix `1 - cosine_similarity`, and **`similarity_threshold` is the
only setting that changes it**.

## `similarity_threshold` is a distance, so higher means more merging

It is passed to `distance_threshold`, which is the linkage distance **at or above
which clusters stop being merged**. The name says similarity, the behaviour is
distance, and the two run in opposite directions.

Measured on three documents where the first two are similar (cosine 0.9) and the
third is unrelated (cosine 0.1):

| `similarity_threshold` | Result | Groups saved to disk |
| --- | --- | --- |
| 0.05 | every article alone | 0 |
| 0.20 | the two similar ones together, the third alone | 1 |
| 0.50 (shipped default) | the two similar ones together, the third alone | 1 |
| 0.66 (default in code) | the two similar ones together, the third alone | 1 |
| 0.95 | all three merged, including the unrelated one | 1 |

So:

| What you see | What to do |
| --- | --- |
| **Unrelated stories merged into one article** | **Lower** `similarity_threshold`. The grouping is reaching too far |
| **Nothing is produced at all**, empty output directory | **Raise** it. Every article ended up alone, and lone articles are never saved |
| **Too few groups, each too large** | Lower it in steps of 0.05 |
| **Grouping dominated by boilerplate** | Add the recurring words to `additional_stopwords`: the outlet name, "reuters", "read more", section labels |
| **Related stories in different languages never group** | TF-IDF matches words, not meaning. This stage cannot do cross-language grouping |

Two defaults disagree, which matters when you delete a line from your config: the
shipped `config.yaml` sets `0.50`, while the fallback inside `main.py` is `0.66`.
Removing the key makes the grouping more permissive, not neutral.

## Articles with no partner are dropped

`save_grouped_articles` writes a group only when it holds more than one article:

```python
if len(group) > 1:  # Only save groups with more than one article
```

A story covered by a single source never reaches the LLM and never appears in the
output feed. That is usually what you want from an aggregator, and it is worth
knowing before you go looking for a missing article.

## Settings at this stage that do nothing

Verified against `main.py` at the commit recorded in `.wikimeta.json`. These keys
exist in `config.yaml` and in the defaults inside `config.py`, and nothing reads
them:

| Key | Why it is inert |
| --- | --- |
| `similarity_options.method` | Selects between DBSCAN, KMeans and Agglomerative inside `cluster_texts`, which is defined in `main.py` and never called from anywhere in the repository |
| `similarity_options.eps` | Same function |
| `similarity_options.min_samples` | Same function |
| `similarity_options.n_clusters` | Same function |
| `similarity_options.linkage` | Same function. The live path is fixed at `average` |
| `preprocessing.stop_words` | The stopword language is chosen per article by `detect_language`, falling back to English. The configured value is never read |
| `preprocessing.min_word_length` | Appears only in the defaults dictionary in `config.py`, never read |
| `main.py --eps`, `--min_samples` | Accepted on the command line, merged into the configuration as top-level keys, and read by nothing |

You can check the first group yourself:

```bash
grep -rn "cluster_texts" --include="*.py" .
```

One line comes back, the definition. If a future release adds a call, this table
is the first thing to re-check.

## Settings at this stage that do work

**Preprocessing**, applied per article in the language `detect_language` reports:

```yaml
preprocessing:
  remove_html: true
  lowercase: true
  remove_punctuation: true
  lemmatization: true
  use_stemming: false
  additional_stopwords: []
```

Note that lemmatisation uses NLTK's `WordNetLemmatizer`, which is English-only, so
on Italian or other non-English sources it mostly passes tokens through unchanged.
Stemming picks a Snowball stemmer for the detected language when one exists, and
English otherwise.

**Vectorisation**:

```yaml
vectorization:
  method: 'tfidf'         # 'count' and 'hashing' are also implemented
  ngram_range: [1, 2]
  max_df: 0.85            # ignore terms appearing in more than 85% of documents
  min_df: 0.01            # ignore terms appearing in fewer than 1%
  max_features: 5000
```

Two things before switching `method`: an unrecognised value raises `ValueError`
rather than falling back to a default, and `hashing` receives **only**
`ngram_range`, so `max_df`, `min_df` and `max_features` are silently ignored on
that path. TF-IDF stays the sensible default for news, because it down-weights
the words every outlet uses.

`max_df: 0.85` deserves attention on small batches: a term appearing in more than
85% of items is discarded as uninformative, and with a handful of items from one
outlet that can throw away the very words that identify the topic. If grouping
behaves strangely on few articles, raise it.

## Tuning without guessing

1. **Run `main.py` alone** and look at the JSON files it wrote before spending an
   LLM call on them. The grouping is inspectable and free, which is the whole trick
2. **Change one setting at a time**, starting with `similarity_threshold`
3. **Use a fixed set of feeds** while tuning. Retuning against a moving news cycle
   tells you nothing
4. Only once the groups look right, run the rewriting

```bash
python main.py                       # writes output/group_*.json
ls output/ | wc -l                   # how many groups
python -c "import json,glob; [print(len(json.load(open(f))['articles']), f) for f in sorted(glob.glob('output/group_*.json'))]"
```

The last command prints how many articles ended up in each group, which is the
fastest way to see whether the threshold is reaching too far.
