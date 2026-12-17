# Common questions

Short answers to questions that come before a first request. Each answer says only what the repository states.
Where it states nothing, the line begins with "Not yet written".

## What data can I use?

The public [Datasets](../reference/glossary.md#dataset) of [CartoStore](../reference/glossary.md#cartostore).
The agent reads them over the internet without an account, and it never asks you for a key.

To see what is there:

- Look at the Datasets as maps in [CartoScope](https://main.cartoscope.app/summary/), in your web browser.
  Nothing needs to be set up for that.
- Or ask the agent to search:

    ```text title="Type this"
    Use cartoagent-lite. Find the Datasets of normal human kidney in CartoStore and list them with their platform and their full catalog address.
    ```

A survey of the whole catalog on 2026-12-04 read 457 Datasets
([A whole-catalog benchmark](../examples/catalog-benchmark.md#the-survey)); the number changes as Datasets are
added.

## Does it work in a normal chat?

No. The owner of the repository found that it does not work in a Claude chat without Claude Code, nor in
ChatGPT in Chat mode, because of the default limits on the network access of a chat (2026-12-04). Use Claude Code in the cloud ([setup](../start/claude-code-web.md)) or ChatGPT in Work mode
([setup](../start/chatgpt-web.md)), with cartoagent-lite installed as a plugin. Google Gemini and Antigravity
in a web browser cannot import a plugin yet (2026-12-04).

## Do I have to install anything?

On the web, no: you add the plugin to your account once, and that is all. The owner of the repository did not
have to install any package. In a terminal on your own computer you need Python 3.11 or newer and four
packages; the setup pages for the terminal say how.

## Can I use my own data?

Not from a chat, as far as this guide can say today. What the repository states:

- The agent reads **public data only**, anonymously. It never uses cloud credentials, so it cannot read a
  private store.
- A Dataset is not the raw output of an instrument. It is data that was prepared for CartoStore, with a
  [Catalog](../reference/glossary.md#catalog) file, the molecules and the
  [models](../reference/glossary.md#model). The program that prepares it is
  [cartloader](https://github.com/seqscope/cartloader).
- Two skills have a full route that works on a server with the data as local files
  ([the skills that need a server](../skills/index.md#skills-that-need-a-server)).
- The sister package cartoagent is installed on a laptop or a server and adds model fits and pipelines. It is
  not part of this guide.

Not yet written: how to analyse data of your own that is not in CartoStore (files on your disk, or a public
store of your own), and how a Dataset gets into CartoStore.

## How long does a request take?

The times of the worked examples. All but the last are from one run on a laptop; the last was run in Claude
Code on the web. No person answered questions in these runs, so the time holds no waiting for answers or for
permissions; a session with you takes longer.

| Request | Time | What decides it |
|---|---|---|
| The check request on the setup pages (open a Dataset, list its models, check two genes) | The same script ran for about 1 second in the map example | Reads one small file and one table |
| [A map of genes and factors](../examples/map-genes.md#how-long-it-took) | about 2 minutes | The molecules of one field (about 1.67 million) |
| [Do two models agree](../examples/compare-models.md#how-long-it-took) | about 2 minutes | Two small tables, and the molecules of one box |
| [Marker genes as a dot plot, with draft names](../examples/marker-genes.md#how-long-it-took) | about 3 minutes | Two small tables; most of the time is the agent writing 24 names |
| [The same regions on two technologies](../start/first-request.md) | about 7 minutes | Two Datasets, a gene table and several check pictures |
| [Find structures and compare regions](../examples/regions.md#how-long-it-took) | about 8 minutes | All molecules of a small biopsy (3.3 million), read once |
| [A whole-catalog survey and eight figures](../examples/catalog-benchmark.md#how-long-it-took) | 1 hour and 35 minutes (Claude Code on the web, Opus 5.5, medium effort) | 457 Datasets surveyed and 18 steps; the figure of 13 brain panels alone took about 40 minutes |

Three things make a request slower: a larger field or a whole section (more molecules are read), more Datasets,
and the first map of a session, which also downloads [punkst](../reference/glossary.md#punkst).

**Several analyses of the same regions.** Each analysis of a region reads the molecules of the region from
the Dataset over the internet. When you will ask for several analyses of the same large regions (what they are
made of, the share of marker genes, the genes that differ), ask the agent to save the molecules of the regions
once. The later analyses read the saved copy, and their numbers are the same with and without it. For one
analysis alone it saves no time. The commands page of the skill compare-conditions,
[skills/compare-conditions/reference/lite.md](https://github.com/seqscope/cartoagent-lite/blob/main/skills/compare-conditions/reference/lite.md),
has the details (section "The same regions in several analyses: save their molecules once").

```text title="Type this as part of a request"
I will ask for several analyses of these regions. Save the molecules of the regions once, and use the saved copy in the later steps.
```

**Maps.** A map of genes, and a map of a few chosen factors, is drawn straight from the molecule file of the
Dataset. A map of every factor of a model first reads a table of the molecules of the field. The script picks
the way by itself and prints one line that says which. The two ways give the same picture except for single
pixels (well under 1 % of them): the table keeps each position to two decimals, which can move a molecule on
the edge of a pixel into the next one. The skill [spatial-maps](../skills/spatial-maps.md) has more.

The owner of the repository reports that the whole-catalog run was much faster in ChatGPT than in Claude Code.
We have no time in minutes for ChatGPT.

Some work is not for a chat at all: the full tissue-domain map takes hours per Sample and runs on a server.

## What does it cost?

- cartoagent-lite is free software under the MIT licence.
- CartoStore is read without an account.
- You need a paid plan of the product you work in. Claude Code on the web: a cloud session counts toward
  the usage limits of your plan, and there is no separate charge for the cloud computer. ChatGPT: Work needs
  an eligible paid plan, and its use counts toward the allowance that Work and Codex share. The setup pages
  say more: [Claude Code on the web](../start/claude-code-web.md#where-it-works),
  [ChatGPT](../start/chatgpt-web.md#where-it-works).
- Not yet written: how much of a plan's allowance one request uses. This guide has no numbers for any product.

## Under what licence is it?

The MIT licence. The text is the file
[LICENSE](https://github.com/seqscope/cartoagent-lite/blob/main/LICENSE) of the repository.

Not yet written: the licence and the terms of use of each Dataset of CartoStore. Check the source of a Dataset
before you publish from it.

## How do I cite it?

Not yet written: the reference to cite for cartoagent-lite, for punkst and for CartoStore and CartoScope, and
how to cite a Dataset.

Until then, the record page gives you what a methods section needs to name: the full address of every Dataset
that was used, the model, and the commands of every step
([What you get back](../ask/results.md)).

## Does anything leave my computer?

The agent uploads and publishes nothing unless you ask for that one item: no hosted page, no shared document,
no commit or push. The scripts only read: the data from `cartostore.s3.amazonaws.com`, and punkst from
`github.com` and `release-assets.githubusercontent.com`. The results are files in a folder of your project.

In a session on the web the work is done on a computer in the cloud, so the results are there first. Giving you
the files as a private download inside the product is not an upload. A branch, a pull request or a hosted
page needs your yes. Sharing a session is your own act; a shared Claude Code session opens only for people who
are signed in to Claude.

Not yet written: what each coding agent sends to its maker while it works (your requests, and the text and
pictures the agent reads). That is a matter of the product, not of cartoagent-lite.

## Where do I report a problem?

Open an issue in [seqscope/cartoagent-lite](https://github.com/seqscope/cartoagent-lite/issues). Give the tool
you use, what you typed, and the message the agent showed. Do not include a password or a key. For a problem
with a known cause, see [When something goes wrong](troubleshooting.md).
