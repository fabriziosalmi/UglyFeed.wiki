# Publishing responsibly

UglyFeed takes journalism written by other people, rewrites it with a language model, and produces a feed. The README describes the project as being for fun, research and learning, and that framing is doing real work. This page is what to think about if you go further than that.

None of this is legal advice. It is the set of questions worth answering before a rewritten feed leaves your machine.

## What you are producing

Not a summary and not a quotation: **a new text derived from someone else's reporting**, in a format designed to be read instead of the original. That is a different thing from an aggregator that links out, and it is why the considerations below exist at all.

## Copyright

Rewriting does not create a clean-room work. A derived article that follows the structure and facts of a source is derivative in substance, and in most jurisdictions news reporting is protected even though the underlying facts are not.

The practical positions, in increasing order of exposure:

| What you do | Where you stand |
| --- | --- |
| Run it locally, read the output yourself | This is the documented use case |
| Publish a feed for yourself, not linked anywhere | Low exposure, still a republication |
| Publish a public feed | You are republishing derived versions of other outlets' work, under your name |
| Publish it with ads, or at scale | You are running a business on someone else's reporting |

Some outlets' terms explicitly forbid automated reuse, and some jurisdictions have neighbouring rights for press publishers that apply exactly to this shape of activity.

**Keep attribution and links to the original.** It is the single most useful thing you can do: it is honest to the reader, it sends traffic to the source, and it changes the character of what you are publishing.

## The model is confidently wrong sometimes

This is the risk specific to news. An LLM rewriting an article will occasionally change a number, merge two events, attribute a statement to the wrong person, or state as fact something the source reported as an allegation. The output will read exactly as fluently as the correct version.

Two compounding factors here:

- **Grouping errors become fabrications.** If the clustering puts two different stories in one group, the model writes one coherent article about an event that did not happen. See [Tuning the grouping](Tuning-The-Grouping)
- **Nothing downstream checks.** The only filter in the pipeline is a word substitution against a list you supply, off by default, applied when the feed is built. It never compares the output against the source, so no stage of this pipeline can notice that the rewriting is wrong

If anyone other than you reads the feed, **say what it is**. A line in the feed description stating that items are machine-rewritten from the linked sources, and may contain errors, costs nothing and sets the right expectation.

## People and defamation

Rewritten reporting about a named person carries the risk that the rewrite says something the source did not. "The model wrote it" is not a defence anywhere, and publishing is publishing.

Be especially careful with sources covering crime, litigation and allegations, where the difference between "was charged with" and "did" is one word the model may drop.

## Feeding it into other systems

The README lists dataset generation for fake-news detection research among the use cases, which is a legitimate one and worth naming its condition: **a dataset of machine-rewritten news must be labelled as such**, or it becomes exactly the pollution it was meant to help detect.

The same applies to letting the output flow into anything that ingests feeds automatically. Machine-rewritten text that is not marked will eventually be treated as reporting by something downstream.

## A short checklist before publishing

1. Keep the link and the attribution to the original in every item
2. Say in the feed description that items are machine-rewritten
3. Read a sample before the first publication, and occasionally after
4. Check the terms of the sources you are rewriting, especially commercial outlets
5. Do not monetise the output of other people's reporting
6. If a source asks you to stop, stop

## Where this project is genuinely at its best

Reading foreign-language sources in your own language, condensing many outlets covering the same story into one item, filtering a noisy feed down to what you actually read, and experimenting with what LLMs do to text. All of that works on a private feed, where none of the questions above arise.
