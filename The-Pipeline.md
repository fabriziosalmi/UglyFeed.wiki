# How the pipeline works

Four scripts, run in order. The **Run scripts** page in the UI has a button that runs the first three sequentially.

```
main.py           retrieve and group
llm_processor.py  rewrite each group
json2rss.py       build the feed
                  then serve or deploy
```

## 1. Retrieve and group (`main.py`)

Reads the feeds listed in `input/feeds.txt`, fetches the items, deduplicates them, preprocesses the text in the language each article is detected to be in, vectorises it with TF-IDF, and groups the result with agglomerative clustering so that items covering the same story end up together.

**Only groups holding more than one article are written.** A story covered by a single source is dropped here and never reaches the model or the feed.

**Failure looks like**: groups that mix unrelated stories, or an empty output directory because every item ended up alone. Both are silent, and both determine everything that follows. One setting controls this, and it runs in the direction opposite to its name: see [Tuning the grouping](Tuning-The-Grouping).

## 2. Rewrite (`llm_processor.py`)

Sends each group to the configured model with your prompt, and writes the result as JSON.

**Failure looks like**: an API error, which is visible, or a confident article about a story that never happened, which is not. The model receives whatever the grouping gave it and has no way to know the group was wrong.

This is also the stage that costs money on a hosted provider and takes time on a local one.

## 3. Build the feed (`json2rss.py`)

Turns the rewritten JSON into a valid RSS document, `uglyfeed.xml`, applying retention and presentation settings.

**Failure looks like**: a feed reader refusing the document. If the XML validates and the reader still shows nothing, the problem is usually upstream: an empty JSON because stage 2 produced nothing.

## 4. Serve or deploy

Four ways to get the file out. The feed is the same in each case; what differs is who can reach it:

| Route | Use |
| --- | --- |
| Local filesystem | Scripting, or a reader that reads files |
| Download from the UI | One-off |
| HTTP server on `:8001` | `http://<host>:8001/uglyfeed.xml`, started from the **View and Serve XML** page |
| Push to GitHub or GitLab | From the **Deploy** page. Returns the public URL, which is the simplest way to give a reader something stable |

## Running it on a schedule

The intended shape is a cron job that runs the scripts in order, so the feed refreshes without you. Two things worth deciding first:

**How often.** Each run costs an LLM call per cluster. Hourly against twenty feeds and a hosted model is a real bill; the same thing against Ollama is only electricity.

**What happens when it fails.** A cron job that errors quietly leaves a stale feed that looks fine. Check the exit status, or at least look at the feed's newest timestamp occasionally.

## Where the moderation filter sits

In stage 3, not in the model. `json2rss.py` reads a `moderation` block:

```yaml
moderation:
  enabled: false                  # off by default
  words_file: 'moderation/IT.txt' # EN.txt is also shipped
  allow_duplicates: false         # drop repeated source links
```

When enabled it substitutes words found in `words_file` in the title and body, and it is exactly that: a list-driven word replacement over the generated text. It does not read the source, does not compare the output against it, and has no notion of whether the article is accurate. Nothing in the pipeline checks the rewriting for factual drift, which is why the grouping stage matters as much as it does.
