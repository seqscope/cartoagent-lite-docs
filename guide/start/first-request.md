# Your first request

This page follows one real analysis from the line you type to the files you keep. The question: are three
structures of the normal human kidney seen on two technologies, Xenium and Visium HD? The agent answered it in two
[steps](../reference/glossary.md#step).

Set up cartoagent-lite first. In your browser: [Claude Code on the web](claude-code-web.md) or
[ChatGPT](chatgpt-web.md). In a terminal: [Claude Code](claude-code.md), [Codex](chatgpt.md) or
[another coding agent](other-agents.md).

The steps are the same wherever the agent runs. Two things differ on the web: where you type the request
(step 1), and how the files reach you ([the last section](#getting-the-files-where-you-work)). The run
shown on this page was made on a laptop. A much larger run made on the web is the
[whole-catalog benchmark](../examples/catalog-benchmark.md).

!!! note "This is a middle-sized request"
    The analysis on this page took about seven minutes and reads two Datasets. If you want something smaller
    first, do the check request on your setup page, which has a known answer, or the
    [map example](../examples/map-genes.md), which took about two minutes. Come back here to see what a whole
    analysis looks like, from the request to the files.

    Run as written: no. The run was asked in shorter words (shown under the request), and no person answered
    the agent's questions.

## 1. Type the request

Where you type it:

- **Claude Code on the web:** in a new session at [claude.ai/code](https://claude.ai/code), with the plugin
  installed. Add no repository.
- **ChatGPT on the web:** in **Work** mode, with the plugin installed. Not in Chat mode.
- **In a terminal:** start your agent, then type.

```text title="Type this"
Compare Xenium and Visium HD on normal human kidney with cartoagent-lite. Show the glomerulus, the thick ascending limb and the collecting duct in one figure, with the same genes on both panels. Use the Datasets s3://cartostore/data/batch=2025_12/xenium-public-dataset-collection/xenium-v1-hkidney-nondiseased-section-20251228/catalog.yaml and s3://cartostore/data/batch=2026_01/visiumhd-public-dataset-collection/visium-hd-human-kidney-ffpe-20260102/catalog.yaml.
```

The request says three things: the [Datasets](../reference/glossary.md#dataset), by their full addresses; what to
show (three structures, two technologies, one figure); and one rule that matters to you (the same genes on both
panels). [How to write a request](../ask/how-to-ask.md) explains each part.

The run on this page was asked in shorter words:

> Use cartoagent-lite. Compare Xenium and Visium HD on normal human kidney: glomerulus, thick ascending limb and
> collecting duct in one figure.

It named the tissue, the two technologies and the three structures, but not the two addresses, so the agent
looked the Datasets up in CartoStore itself and chose these two. Naming the addresses, as above, makes the agent
use exactly these two. The request above has not been run as written.

On the web, if the agent does not seem to know cartoagent-lite, the plugin is not installed, or you are in a
plain chat: see
[The agent did not load a skill by itself](../help/troubleshooting.md#the-agent-did-not-load-a-skill-by-itself).

## 2. The agent says which defaults it will use

A [default](../reference/glossary.md#default) is a choice the agent makes where your request said nothing.
Before the work starts, the agent says in a few lines which defaults it will apply, and how to state another.
This run had no person to answer, so the agent wrote its defaults into its notes instead; in a session with you
it says them first. In this run they were:

- one Dataset per technology;
- one gene and one colour per structure, at most five genes.

Your request comes first; a default only fills a gap. If a default is not what you want, say so in plain words
and the agent changes it: [Your request comes first](../ask/rules-and-defaults.md).

## 3. Step 1: which genes both Datasets measure

The agent made a table of 14 candidate genes for the three structures and looked up which of them each Dataset
measures. This step is working material: it is folded on the record page.

What it found:

- UMOD (thick ascending limb) and AQP2 (collecting duct) are measured in both Datasets.
- The usual genes of the glomerulus (NPHS2, NPHS1, PODXL, PTPRO) are not on the Xenium panel, so no figure could
  use them on both panels.
- The agent took PTGDS for the glomerulus instead. It is measured in both, and in two check pictures it lay on the
  same round bodies as NPHS2 in the Visium HD Dataset and as PDPN in the Xenium Dataset.

**What to check here.** PTGDS is the agent's choice, made from these two sections, not from a published marker
list. It is a draft until you accept it. An agent may stop at a point like this and ask you, because the choice is
a scientific one; this run went on and marked the choice as a draft.

## 4. Step 2: the figure

The agent showed the figure as soon as it was made, with its number, its title and a few sentences on what it
shows.

<figure markdown="span">
  ![Two panels of human kidney, Xenium on the left and Visium HD on the right, with magenta round bodies for PTGDS, yellow tubules for UMOD and cyan tubules for AQP2](../assets/start/kidney-xenium-visiumhd-figure.jpg)
  <figcaption>Figure 2 of the run: normal human kidney on Xenium (left) and Visium HD (right). Each dot is one
  molecule: PTGDS for the glomerulus (magenta), UMOD for the thick ascending limb (yellow) and AQP2 for the
  collecting duct (cyan). Every panel shows a field of 1500 x 1000 µm, and the scale bar is 200 µm. On Visium HD a
  record is a square of 2 µm, and its molecules are drawn at random places inside it. The fields were chosen by eye
  and are not registered to each other. PTGDS for the glomerulus is a draft choice (step 1).</figcaption>
</figure>

What the agent said of it, in short:

- glomerulus: clear on both (round bodies);
- thick ascending limb: clear on both;
- collecting duct: clear on Xenium, faint on Visium HD.

It also said what the figure cannot tell: with one section per technology, a difference between the technologies
cannot be told apart from a difference between the two samples or the two fields.

## 5. The files

At the end the agent writes its notes: the answer, the findings, and a note for each step. Then it builds three
files and hands them over:

| File | What it is |
|---|---|
| `<name>-summary.html` | the [summary page](../reference/glossary.md#summary-page): the page to read, one file to open in a web browser |
| `<name>-record.html` | the [record page](../reference/glossary.md#record-page): your request, the Datasets, the rules applied and every step |
| `<name>-results.zip` | the [ZIP of all results](../reference/glossary.md#results-zip): both pages, and every figure, table and settings file |

`<name>` is the name of the results folder and the date and minute of the first step. With the files the agent
gives the answer in two or three sentences, and then says what not to trust and what was not checked.

In this run the ZIP was 10.6 MB with 30 files, and the whole analysis, from the first step to the files, took
about seven minutes.

## 6. Open the summary page

Open the summary page in a web browser. It is one file: every figure it shows is inside it, and it opens
without a network. We have no picture of the summary page of the run above. The picture shows the top of the
summary page of a larger run, the [whole-catalog benchmark](../examples/catalog-benchmark.md):

<figure markdown="span">
  ![The top of a summary page in one column: a bar of links and a button Dark, the question as a large headline, one sentence under it, a paragraph with the answer, six numbered findings each with a tag, a row of five numbers, and the first part of an Introduction](../assets/start/summary-page-top.jpg)
  <figcaption>The top of a summary page in a narrow window. It is the page of the whole-catalog benchmark, not
  of the run on this page, built on 2026-12-16 from the saved results of that run. Below it come the rest of
  the introduction, the findings with their figures, a table and more figures, what the results do not show,
  and the next steps.</figcaption>
</figure>

From the top:

- **The headline**: the question that was asked, with one sentence on what was compared.
- **The answer**: one short paragraph, with its key phrases marked.
- **The findings, at a glance**: one sentence per finding. Each has a tag that says how strong the finding is:
  Solid, Suggestive or Exploratory.
- **Key counts**, then the **Introduction**: the question, the approach, and what follows.
- Further down: each **finding** with its figure, **Look for yourself**, **What these results do not show**, and
  **Next steps** as requests that you can copy.

The last line of the page links to the [record page](../reference/glossary.md#record-page). It holds your
request, the addresses of the Datasets, the list [Rules applied](../reference/glossary.md#rules-applied) and
every step in the order of its number; working steps are folded below their title.

## 7. What to check

Before you use a result, read these parts again:

1. **Rules applied**, on the record page. Is every line marked "the user's request" what you meant? In this
   run, "Normal human kidney" left out four Datasets of IgA nephropathy or cancer and one rhesus Dataset, and
   "Xenium and Visium HD only" left out two Datasets of a third technology.
2. **Drafts.** A gene chosen for a structure, and any name the agent gives to a factor, a cluster or a region, is a
   [draft](../reference/glossary.md#draft-name) until you approve it in your own words.
3. **What was not verified.** The summary page says it under "What these results do not show", and the record
   page shows the agent's list "Not verified" when its notes have one. In this run, among others: PTGDS as a
   glomerulus gene rests on what was seen in these two sections; AQP2 also marks the connecting tubule, and
   UMOD also reaches the early distal convoluted tubule; and the counts of molecules describe the two fields,
   not the sensitivity of a technology.
4. **The tag of each finding.** "Exploratory" means that the result was seen and not tested.

[What you get back](../ask/results.md) says more about the files and about what not to trust.

## Getting the files where you work

The agent builds the files at the end without being asked, and hands them over in the way the place allows.

| Where the agent runs | How the files reach you |
|---|---|
| Claude Code on the web | The panel at the right of the session lists them under **Outputs**, and you download each from there. See [Get your files](claude-code-web.md#get-your-files). |
| ChatGPT on the web (Work mode) | Each file comes with a download button in the conversation. Sometimes a link does not work; asking again for the files is one thing to try. See [Get your files](chatgpt-web.md#get-your-files). |
| On your own computer (a terminal, an editor, a desktop app working in a local folder) | They are on your disk. The agent gives the full paths of the summary page and of the ZIP; the record page lies beside the summary page. |

On the web, download the files as soon as they are handed over: the cloud computer is not kept for ever. Keep
the two pages in one folder, because the summary page links to the record page by its file name.

The agent does this by itself. If you want to state it in your own words, or the agent named many files where
you wanted three, add this paragraph to a request:

```text title="Type this as part of a request"
At the end, build the summary page, the record page and the ZIP of all results as the skill present-results says, and hand me exactly these three files. Make them downloadable for me inside this product (attach them, or save them privately to my own file library here) and check that the downloads work before you give them. If you cannot, say so and give the full paths. Name no other files in the chat. Upload nothing to outside services, publish nothing, and commit nothing unless I say yes.
```

## Next

- [How to write a request](../ask/how-to-ask.md)
- [Your request comes first](../ask/rules-and-defaults.md)
- [The same regions on several technologies](../examples/cross-platform.md): this kind of analysis in more depth
