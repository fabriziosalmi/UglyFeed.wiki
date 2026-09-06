# UglyFeed Wiki

Retrieve RSS feeds, group the items that cover the same story, rewrite each group with an LLM, and serve the result as a new feed.

The [documentation](https://github.com/fabriziosalmi/UglyFeed/blob/main/docs/README.md) covers installation, Docker, the per-script reference, metrics and a 50-entry FAQ. This wiki covers the parts that decide whether the output is any good, and one question the documentation leaves to you.

## Pages

- **[How the pipeline works](The-Pipeline)**: four stages, and what a failure in each one looks like downstream
- **[Tuning the grouping](Tuning-The-Grouping)**: the stage that decides everything else, with a symptom-to-setting table
- **[Choosing a model](Choosing-A-Model)**: local against hosted, what each run costs, and the endpoint trick that opens up the rest
- **[Publishing responsibly](Publishing-Responsibly)**: this rewrites other people's journalism. Worth five minutes before you point a feed reader at it
- Setup questions are answered in the [Q&A discussion](https://github.com/fabriziosalmi/UglyFeed/discussions/60)

## The one thing to understand first

**The grouping stage decides the quality of everything after it.** If articles about two different stories land in the same cluster, the LLM will write one confident article that merges them, and it will read perfectly well. Nothing downstream detects that.

So when the output is wrong rather than merely clumsy, the fix is almost never the prompt. See [Tuning the grouping](Tuning-The-Grouping).

## Quick reference

```bash
docker run -p 8001:8001 -p 8501:8501 \
  -v /path/to/feeds.txt:/app/input/feeds.txt \
  -v /path/to/config.yaml:/app/config.yaml \
  fabriziosalmi/uglyfeed:latest
```

Port **8501** is the Streamlit UI, port **8001** serves the generated feed at `/uglyfeed.xml`. Mounting both files is what makes your sources and settings survive a restart.

Also on PyPI as `uglypy`, and there is a [test feed CDN](https://github.com/fabriziosalmi/uglyfeed-cdn) if you want to see output before running anything.
