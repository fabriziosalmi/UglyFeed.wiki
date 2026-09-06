# Tuning the grouping

The stage nobody tunes and everybody should. If the clustering is wrong, the rewriting is confidently wrong, and no prompt fixes it.

## What actually happens

From `config.yaml`, in order:

**Preprocessing** cleans the text: HTML removal, lowercasing, punctuation removal, lemmatisation, optional stemming, and a stopword list you can extend.

```yaml
preprocessing:
  remove_html: true
  lowercase: true
  remove_punctuation: true
  lemmatization: true
  use_stemming: false
  additional_stopwords: []
```

**Vectorisation** turns the text into vectors:

```yaml
vectorization:
  method: 'tfidf'
  ngram_range: [1, 2]     # unigrams and bigrams
  max_df: 0.85            # ignore terms in more than 85% of documents
  min_df: 0.01            # ignore terms in fewer than 1%
  max_features: 5000
```

The comment shipped next to `method` says tfidf only, but `main.py` also implements `count` and `hashing`. Two things to know before switching: an unrecognised value raises `ValueError` rather than falling back, and `hashing` receives **only** `ngram_range`, so `max_df`, `min_df` and `max_features` are silently ignored on that path. TF-IDF remains the sensible default for news, since it down-weights the words every outlet uses.

**Clustering** groups the vectors:

```yaml
similarity_threshold: 0.50

similarity_options:
  method: 'dbscan'        # or 'kmeans', 'agglomerative'
  eps: 0.5                # DBSCAN neighbourhood radius
  min_samples: 2          # DBSCAN: points needed to form a core
  n_clusters: 5           # KMeans and Agglomerative
  linkage: 'average'      # Agglomerative
```

## Symptom to setting

| What you see | Turn this |
| --- | --- |
| **Unrelated stories merged into one article** | Lower `eps` (DBSCAN) or raise `similarity_threshold`. Grouping is too generous |
| **Every item rewritten separately**, no aggregation | Raise `eps` or lower `similarity_threshold`. Grouping is too strict |
| **Most items dropped entirely** | `min_samples: 2` means an item with no partner is noise in DBSCAN. That is usually correct, and if you want singletons rewritten too, DBSCAN is the wrong method |
| **A fixed, wrong number of groups** | You are on KMeans or Agglomerative with `n_clusters: 5`, which forces exactly five groups regardless of the news. DBSCAN is the better default because it finds the number itself |
| **Grouping is dominated by boilerplate** | Add the recurring words to `additional_stopwords`: the outlet's name, "reuters", "read more", section labels |
| **Related stories in different languages never group** | TF-IDF matches words, not meaning. Cross-language grouping is not something this stage can do |

## Which method to use

**DBSCAN**, the default, decides how many clusters exist from the data and marks lonely items as noise. That fits news: the number of distinct stories in a batch is not known in advance. The two knobs are `eps`, which is the radius of what counts as similar, and `min_samples`.

**KMeans** forces exactly `n_clusters` groups. Use it only if the batch size is stable and you know roughly how many stories to expect. On a quiet day it will invent five stories out of two.

**Agglomerative** builds a hierarchy and cuts it at `n_clusters`, with `linkage` controlling how distance between groups is measured. `average` is a reasonable middle between `single`, which chains loosely related items together, and `complete`, which is strict.

## Tuning without guessing

1. **Run `main.py` alone** and look at the groups it produced before spending an LLM call on them. This is the whole trick: the grouping is inspectable and free
2. **Change one setting at a time.** `eps` first, since it has the largest effect
3. **Use a stable set of feeds** while tuning. Retuning against a changing news cycle tells you nothing
4. Only once the groups look right, run the rewriting

## The two settings that interact

`similarity_threshold` and DBSCAN's `eps` both control how close is close enough, and moving both at once makes the effect impossible to attribute. Pick one to tune and leave the other at its default until you have a feel for it.

`max_df: 0.85` also quietly matters: a term appearing in more than 85% of items is discarded as uninformative. With a small batch from a single outlet, that can throw away the very words that identify the topic. If grouping behaves strangely on few items, try raising it.
