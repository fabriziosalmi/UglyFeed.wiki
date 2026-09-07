# Choosing a model

## What is supported

Five providers are wired to `selected_api`, one active at a time:

```yaml
api_config:
  selected_api: "Groq"   # OpenAI, Groq, Anthropic, Ollama, Gemini
```

| Provider | Where it runs | Model key |
| --- | --- | --- |
| **Ollama** | Your machine | `ollama_model` |
| **OpenAI** | Hosted | `openai_model` |
| **Groq** | Hosted | `groq_model` |
| **Anthropic** | Hosted | `anthropic_model` |
| **Google Gemini** | Hosted, free tier available | `gemini_model` |

The model name is passed through to the provider rather than checked against a list, so a model released after your copy of `config.yaml` works as soon as your provider serves it. The commented blocks in `config.yaml` are examples, not the supported set: if a name is wrong you get the provider's own error, not a validation message from UglyFeed.

**Three more clients exist and are not reachable through `selected_api`.**
`llm_processor.py` implements Azure OpenAI, Together AI and Mistral as well, but
only the five above have an entry in its `api_mappings` table. An unrecognised
`selected_api` falls through to a branch that reads four flat keys instead, which
is how you reach them:

```yaml
api_config:
  selected_api: "mistral"    # or "azure", or "together"
  provider: "mistral"
  api_key: "<your key>"
  model: "<model name>"
  api_url: "<endpoint>"
```

The same branch accepts any provider name the client factory knows. If the name
is not one of the eight, you get `ValueError: Unsupported provider`.

## Any OpenAI-compatible endpoint works

This is the useful part and it is easy to miss: point the OpenAI API URL at anything that speaks the same protocol, and it works. LM Studio, vLLM, text-generation-inference, a local proxy, a provider not on the list.

```yaml
openai_api_url: "http://localhost:1234/v1/chat/completions"
openai_api_key: "none"
```

With a local server the key is genuinely unused, so `"none"` is the value rather than a placeholder to replace.

## Local against hosted

**Local (Ollama or an OpenAI-compatible server)**: no cost per run, no rate limit, nothing about the articles you process leaves the machine, and you can run it hourly without thinking about it. Slower, and the quality of the rewriting depends on what your hardware can hold.

**Hosted**: better output from the larger models, no local hardware, and a bill that scales with how often you run it and how many clusters each run produces. Cheap to try, and worth estimating before setting up a cron job.

**Gemini's free tier** is the sensible middle for evaluating: hosted quality without a card, with the setup documented in [free-gemini-setup.md](https://github.com/fabriziosalmi/UglyFeed/blob/main/docs/free-gemini-setup.md) and [gemini-integration.md](https://github.com/fabriziosalmi/UglyFeed/blob/main/docs/gemini-integration.md).

## What a run costs

One call per cluster, not per feed and not per item. So the cost is set by **how many distinct stories your sources produced**, which is the grouping stage again: too-strict grouping multiplies your bill as well as fragmenting your feed.

A rough way to plan: run `main.py` alone, count the clusters, multiply by your provider's price for a request of that size, then by how often the cron job runs.

## Prompts, and the language of the output

The `prompts/` folder holds ready-made prompts, and the prompt is where the output's language, tone and length are decided. There is a [translate.txt](https://github.com/fabriziosalmi/UglyFeed/blob/main/prompts/translate.txt) for producing a feed in another language, which is one of the more interesting things this tool can do: read foreign sources, publish in yours.

Two practical notes:

- **Ask for the language explicitly.** A model given Italian sources and no instruction will usually answer in Italian, but "usually" is not a setting
- **Ask for the format explicitly.** The output goes into a feed, so a preamble like "Here is the rewritten article:" ends up in your reader

## Evaluating the output

Rather than judging by eye, the repository ships metrics: `evaluate_against_reference.py` compares generated files against references, and `process_multiple_metrics.py` scores the generated content on its own, with an aggregate. Documented in [metrics.md](https://github.com/fabriziosalmi/UglyFeed/blob/main/docs/metrics.md).

Useful when comparing two models or two prompts, where an impression is not enough to decide.
