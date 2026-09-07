# Configuration: what wins, and what is silently ignored

Three scripts read the configuration, and they do not read it the same way. This
page is the answer to "I changed a setting and nothing happened", which is the
most common way to lose an afternoon with this project.

Everything here was read from `main.py`, `llm_processor.py` and `json2rss.py` at
the commit recorded in `.wikimeta.json`, and the traps were reproduced rather
than inferred.

## Precedence

**Command line beats environment, environment beats `config.yaml`.**

```
python main.py --similarity_threshold 0.4      # wins
SIMILARITY_THRESHOLD=0.4 python main.py        # wins over config.yaml
similarity_threshold: 0.4   # in config.yaml   # the base
```

A command-line flag you do not pass is `None` and does not overwrite anything, so
passing one flag leaves the rest of your configuration alone.

## Environment variable names have no prefix

The variable name is the configuration key, uppercased, with **no `UGLYFEED_`
prefix and no path for nested keys**. `main.py` builds them like this:

```python
env_key = key.upper()
```

So `similarity_threshold` is `SIMILARITY_THRESHOLD`, and `vectorization.max_df`
is just `MAX_DF`. Two consequences worth knowing:

- Generic names such as `ENABLED`, `METHOD`, `MODEL` or `LANGUAGE` can collide
  with variables already present in a shell or a container image.
- Nested keys collapse to their leaf name, so two blocks that use the same leaf
  key cannot be distinguished by environment.

## An environment variable only works if the key is already in your `config.yaml`

`build_env_config` walks the keys of the loaded YAML and looks up an environment
variable for each one. A key absent from your `config.yaml` is never visited, so
its environment variable is never read, even when it is a documented setting with
a default elsewhere.

If you configure through environment variables (a container, for example), keep
the key in `config.yaml` with any value and override it from the environment.

## Booleans from the environment are always true

`main.py` casts the environment value to the type of the YAML value:

```python
env_config[key] = type(value)(env_value) if env_value is not None else value
```

For a boolean that is `bool("false")`, which is `True`. Reproduced:

| `config.yaml` | Environment | Result |
| --- | --- | --- |
| `scheduling_enabled: true` | `SCHEDULING_ENABLED=false` | `True` |
| `moderation.enabled: false` | `ENABLED=false` | `True` |
| `moderation.enabled: false` | `ENABLED=""` | `False` |

**You cannot turn a flag off from the environment**, only on, and only by
accident. Set booleans in `config.yaml`.

The same cast is strict about numbers: `SIMILARITY_THRESHOLD=high` raises
`ValueError: could not convert string to float: 'high'` and the run stops. That
is the good case, because it is visible.

## The three scripts disagree about folder names

This is the trap that breaks a pipeline silently. The same two directories are
read from three different keys:

| Script | Reads groups from | Writes to | Key it uses |
| --- | --- | --- | --- |
| `main.py` | (writes groups) | `output/` | `output.output_dir` |
| `llm_processor.py` | `output/` | `rewritten/` | `folders.output_folder`, `folders.rewritten_folder` |
| `json2rss.py` | `rewritten/` | `uglyfeeds/uglyfeed.xml` | top-level `rewritten_dir`, `output_dir` |

The defaults line up, so an untouched installation works. But the shipped
`config.yaml` contains only:

```yaml
folders:
  output_folder: "output"
  rewritten_folder: "rewritten"
```

which `main.py` never reads and `json2rss.py` never reads. Change
`folders.output_folder` to `groups/` and `main.py` keeps writing to `output/`
while `llm_processor.py` starts looking in `groups/`, finds nothing, and the feed
stops updating without an error anywhere.

**If you need to move these directories, change them for all three**: the
`output` block for `main.py`, the `folders` block for `llm_processor.py`, and the
top-level `rewritten_dir` and `output_dir` for `json2rss.py`. Or pass the flags,
which is harder to get wrong:

```bash
python main.py           --output_dir groups
python llm_processor.py  --output_folder groups --rewritten_folder rewritten
python json2rss.py       --rewritten_dir rewritten --output_dir uglyfeeds
```

## Flags accepted per script

`main.py`:

```
-c, --config              --similarity_threshold    --min_samples
--eps                     --output_dir              --input_feeds_path
```

`--eps` and `--min_samples` are accepted and then read by nothing. See
[Tuning the grouping](Tuning-The-Grouping) for why.

`llm_processor.py`:

```
--config    --prompt            --api        --api_key    --model
--api_url   --output_folder     --rewritten_folder
```

`json2rss.py`:

```
--config       --max_items          --max_age_days     --feed_title
--feed_link    --feed_description   --feed_language    --feed_self_link
--author       --category           --copyright        --moderation_enabled
--moderated_words_file              --allow_duplicates
--rewritten_dir                     --output_dir
```

The provider flags belong to `llm_processor.py` and not to `main.py`, which
accepts only the six above and exits with `unrecognized arguments` for the rest.

## Where the feed list comes from

`input/feeds.txt`, one URL per line, blank lines skipped. The path is
`input_feeds_path`, settable in `config.yaml`, by `INPUT_FEEDS_PATH`, or with
`--input_feeds_path`. There is no feed list inside `config.yaml`: the file is the
only source.

## Settings that exist and do nothing

Beyond the grouping settings listed in [Tuning the grouping](Tuning-The-Grouping):

| Key | Status |
| --- | --- |
| `preprocessing.stop_words` | Never read. The stopword language comes from per-article detection, English fallback |
| `preprocessing.min_word_length` | Never read |
| `folders.output_folder` | Read by `llm_processor.py` only, not by `main.py` |

`config.py` also contains an `ensure_default_config` function whose defaults look
authoritative. Nothing in the pipeline calls it: every script loads `config.yaml`
with its own `yaml.safe_load` and applies its own fallbacks inline. Read the
script you are configuring, not that dictionary.
