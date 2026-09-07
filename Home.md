# UglyFeed Wiki

Retrieve RSS feeds, group the items that cover the same story, rewrite each group with an LLM, and serve the result as a new feed.

The [documentation](https://github.com/fabriziosalmi/UglyFeed/blob/main/docs/README.md) covers installation, Docker, the per-script reference, metrics and a 50-entry FAQ. This wiki covers what the documentation does not: how the code actually behaves when you configure it, and one question the documentation leaves to you.

## Pages

- **[How the pipeline works](The-Pipeline)**: four stages, and what a failure in each one looks like downstream
- **[Tuning the grouping](Tuning-The-Grouping)**: the stage that decides everything else, and the single setting that controls it
- **[Configuration precedence](Configuration-Precedence)**: what wins between the command line, the environment and `config.yaml`, and which settings are silently ignored
- **[Choosing a model](Choosing-A-Model)**: local against hosted, what each run costs, and the endpoint trick that opens up the rest
- **[Publishing responsibly](Publishing-Responsibly)**: this rewrites other people's journalism. Worth five minutes before you point a feed reader at it
- Setup questions are answered in the [Q&A discussion](https://github.com/fabriziosalmi/UglyFeed/discussions/60)

## Two things to know before you start

**The grouping stage decides the quality of everything after it.** If articles about two different stories land in the same group, the LLM will write one confident article that merges them, and it will read perfectly well. Nothing downstream detects that. So when the output is wrong rather than merely clumsy, the fix is almost never the prompt.

**`similarity_threshold` is the only setting that changes the grouping, and it is a distance.** Raising it merges more, lowering it merges less, which is the opposite of what the name suggests. The `similarity_options` block next to it in `config.yaml` (`eps`, `min_samples`, `n_clusters`, `linkage`, `method`) is not read by anything. Both facts are demonstrated in [Tuning the grouping](Tuning-The-Grouping).

## Quick reference

```bash
docker run -p 8001:8001 -p 8501:8501 \
  -v /path/to/feeds.txt:/app/input/feeds.txt \
  -v /path/to/config.yaml:/app/config.yaml \
  fabriziosalmi/uglyfeed:latest
```

Port **8501** is the Streamlit UI, port **8001** serves the generated feed at `/uglyfeed.xml`. Mounting both files is what makes your sources and settings survive a restart.

Also on PyPI as `uglypy`, and there is a [test feed CDN](https://github.com/fabriziosalmi/uglyfeed-cdn) if you want to see output before running anything.

## How these pages are kept honest

A wiki has no CI, so the pages here record which commit of the repository they were checked against, in `.wikimeta.json` in this wiki's git repository. Every command, key and default on these pages was read from the source at that commit, and the behaviours that contradict the configuration file were reproduced before being written down.

If something here disagrees with the code you are running, the code is right and this page is stale. [Open an issue](https://github.com/fabriziosalmi/UglyFeed/issues) and it gets corrected.
