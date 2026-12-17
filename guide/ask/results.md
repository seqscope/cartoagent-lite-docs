# What you get back

While it works, the agent shows each figure as soon as it is made. At the end of an analysis of several steps it
hands over three files: a summary page to read, a record page beside it, and one ZIP with everything. This page
shows what is in them, using a real run as the example: the survey of the whole catalog with one figure per
tissue ([the example](../examples/catalog-benchmark.md)).

## In the chat, while the agent works

- **One figure at a time.** Each figure comes with its number and title ("Figure 2.1") and a sentence or two on
  what it shows, with the one or two caveats that change how you read it.
- **Short.** Long tables are not pasted into the chat. The agent gives the path of the table and the few rows that
  matter.
- **A stop when a step needs your eye.** A region to pick, a name to approve, a figure that may be wrong: the agent
  shows it, asks, and waits.

## At the end: the files

| File | What it is |
|---|---|
| `<name>-summary.html` | The [summary page](../reference/glossary.md#summary-page), the page to read. It is written for a reader who was not in the session: the question, the answer, the findings with one figure each, the limits and the next steps. |
| `<name>-record.html` | The [record page](../reference/glossary.md#record-page). The request as you wrote it, the Datasets, the rules applied, and every step in order with its note, its files and its commands. |
| `<name>-results.zip` | The [results ZIP](../reference/glossary.md#results-zip). All results under one top folder: both pages, the agent's notes, your request, every step folder with its tables and figures at full size, and `MANIFEST.tsv`, the list of every file with its size. |

`<name>` is the name of the results folder and the date and minute of the first step, for example
`user-results-20261204-2221`.

Each page is one file that you open in a web browser. Every figure it shows is inside it, and it opens without a
network. The summary page links to the record page by its file name, so keep the two in one folder, as they are
in the ZIP. Both pages have a light and a dark look: a button at the top right switches, and the first look
follows the setting of your computer. The figures stay on white in both.

All three files are on the computer where the agent ran. On your own computer the agent gives the full paths of
the summary page and of the ZIP; the record page lies beside the summary page. In a session on the web it uses
the product's own way to give you a file: Claude Code on the web lists the files under **Outputs**, and ChatGPT
in Work mode gives a download button;
[Your first request](../start/first-request.md#getting-the-files-where-you-work) says how to get the files in
each product.

With the files, the agent gives the answer in two or three sentences, as on the summary page, and says what not
to trust and what was not verified.

The results folder also holds `index.html`, a copy of the summary page, and `index.md`, the same words as plain
text with the figures as links. The agent does not hand these two over; `index.md` is also in the ZIP.

## The summary page, from top to bottom

<figure markdown="span">
  ![The top of a summary page: a bar of links and a button Dark, a small line of topics, the question as a large headline, one sentence under it, a paragraph with the answer beside a list of six numbered findings with a tag each, a row of five numbers, and the start of an Introduction](../assets/ask/summary-page-top.jpg)
  <figcaption>The top of the summary page of the whole-catalog run: the question as the headline, the answer
  beside the six findings at a glance, each with a strength tag, the key counts, and the start of the
  introduction. The page was built on 2026-12-16 from the saved results of the run of 2026-12-04. Its question,
  answer, introduction and findings were written from those results for this build; no person reviewed
  them.</figcaption>
</figure>

1. **The headline is the question** that was asked. A small line above it names the topic, and one sentence
   under it says what was compared with what.
2. **The answer**, in one short paragraph. Its two or three key phrases are marked.
3. **The findings, at a glance**: one sentence per finding with its tag, beside the answer. When the run checked
   claims, for example those of a paper, the list is headed "The claims, at a glance", and each line also
   carries a verdict (below).
4. **Key counts**: a row of a few numbers, such as the Datasets read or the number of figures.
5. **Introduction**, in three parts. "The question" gives the background and what was asked. "The approach"
   names the data and the steps taken, as prose. "What follows" tells the findings as one story, and each
   "Finding 2" in it is a link. Two folds follow: the terms used on the page, each with one sentence, and your
   request as you wrote it.
6. **An overview figure**, when the agent gives one. The example has none.
7. **Findings**, numbered. Each has a heading that states the result, its tags, a few sentences, at most one
   figure at the full width of the page, a line that says what to look at or what the colours mean, and a fold
   "Details" with the numbers and the source tables. A click enlarges a figure. A finding can stand without a
   figure.
8. **Look for yourself**: a table that you can sort and filter, more figures in folds, and, when a run has one
   picture per sample or per donor, a set of pictures to switch between. The example has a table of the 33
   tissue sets of the survey and four more figures.
9. **What these results do not show** (the link "Limits" in the bar): the number of independent samples, what
   was not checked, and what is a draft.
10. **Next steps**: two to four requests that would settle an open point. Each says what it settles and has a
    button that copies the request, so that you can paste it into the agent.
11. **A link to the record page**, and the name of the ZIP.

The bar at the top stays in view and leads to each part.

<figure markdown="span">
  ![One finding of a summary page: a large number 4, a heading that states the result, a green tag Solid and a grey tag Exploratory with a note beside them, three sentences of text, a figure of four kidney panels with magenta and yellow tubules on black, a legend line with two colour patches, and a closed fold Details](../assets/ask/summary-page-finding.jpg)
  <figcaption>Finding 4 of the same page. The heading states the result. Two strength tags follow, with a note
  on what each is for, then the text, the figure of human and rhesus kidney on four technologies (scale bars
  200 µm), the legend (magenta: thick ascending limb, UMOD; yellow: collecting duct, AQP2) and the fold
  "Details". The text and the tags were written for the build of 2026-12-16.</figcaption>
</figure>

**The tags of a finding.** Every finding carries a strength, shown with three dots:

| Strength | What it means |
|---|---|
| Solid | The result holds across independent samples, donors or animals, by more than one measure. |
| Suggestive | The result is consistent, but rests on few independent units or on one measure. |
| Exploratory | The result was seen, not tested. |

When the run checked claims, each finding also has a verdict: **Holds**, **Holds in part**, **Runs the other
way**, **Cannot be checked**, or **New** for a result that no claim made. The example checked no claims, so its
findings carry a strength only. A note in brackets beside the tags says what a tag rests on. The agent gives the
tags; read them as its own judgement.

## The record page

<figure markdown="span">
  ![The top of a record page: a bar with a link back to the summary and links to its sections, among them The request, Datasets, Rules applied, Steps and Not verified, the same headline, a line that says there are 18 steps, and a section The request with the text of the request in a grey box](../assets/ask/record-page-top.jpg)
  <figcaption>The top of the record page of the same run. It begins with a link back to the summary page and
  the line "18 steps, in the order of their numbers". The first section is the request. Its first line says
  that it was saved after the run: the run of 2026-12-04 did not save the request itself.</figcaption>
</figure>

The record page is where you check how a result was made. From the top:

1. **A link back to the summary page**, the same headline, and one line with the number of steps.
2. **The request**, as you wrote it, word for word. The agent saves it at the start of a session.
3. **Datasets.** The full addresses of the Datasets of the main figures. Datasets named only in other steps
   (candidates, overviews) follow in a fold.
4. **Rules applied.** When rules decided which Datasets were used: one line per rule, its kind (your request, a
   default, or always kept) and how many Datasets it left out.
   [Your request comes first](rules-and-defaults.md#the-list-rules-applied) explains how to read it.
5. **Steps.** A link to each main figure, a folded list of contents, then every step in the order of its number
   (below).
6. **The other sections of the agent's notes**, each under its own heading. In the example these are one line
   per tissue, the agent's ranking of the figures, the Datasets it left out, and "Not verified".
7. **About this page**: what was done to keep the page under its size, and which files are not in the ZIP.

## Numbered steps

Every script the agent runs writes into one results folder, and each run is a step with a number:
`01-genes/`, `02-figure/` and so on. A plain listing of the folder reads in the order of the work. A step that is
drawn again keeps its number, so a figure stays with its note.

Each step on the record page has:

- its number and title, the script that made it, the time, and the folder of its files in the ZIP;
- the agent's note on the step: what it did and found, in a few sentences, with the codes and numbers that the
  summary page leaves out;
- its figures, each with a number ("Figure 3.1"). A figure that the summary page shows is not shown twice: the
  step names the finding that shows it;
- the first rows of its small tables;
- folded: the caption file of a figure, the settings, the list of all its files and the commands that were run.

**Working material is folded.** A working step holds what the agent made on the way: an overview to find a field,
a trial picture, a crop to check a gene. You can open it with one click. On a large page these pictures are made
smaller first, so the main figures stay large.

**Commands.** The commands of each step are on the record page, and the log of the runs is in the ZIP. A step
made by a script the agent wrote itself has that script saved in the results folder, so the step can be made
again.

## Words to read with care

**Draft.** A name the agent gave to a factor, a cluster or a region, or a choice it made in your place (a gene, a
field), until you approve it in your own words. In the run of [Your first request](../start/first-request.md),
the agent wrote: *Treat "glomerulus: PTGDS" as a draft choice.* See
[Draft name](../reference/glossary.md#draft-name).

**Not verified.** Something the agent did not check: a reference written from memory and not opened, a label of
the catalog that was not compared with the sample sheet, a judgement made by eye on a reduced picture. It may be
right; it has not been checked. The summary page names these under "What these results do not show". When the
agent's notes have a list "Not verified", the record page shows it near its end.

**Cannot tell.** A judgement that could not be made from the figure. In a figure that compares technologies, the
agent writes for every panel and region "seen: yes", "yes, faint", "no" or "cannot tell". "Cannot tell" is not
"no": the region may be there, but this picture does not show it clearly enough to say.

**Strength and verdict.** The tags of a finding ([above](#the-summary-page-from-top-to-bottom)) are the agent's
judgement of its own result. "Exploratory" means that something was seen and not tested. A small p value over
thousands of pixels, or over sections of one donor, is not strong evidence: look at what the independent units
were.

**What a figure does not show.** The captions say it: fields chosen by eye are not registered to each other, so
two panels never show the same piece of tissue; a ratio of molecule counts between two panels describes those two
fields, not the sensitivity of a platform; a halo or a blur is described as seen, with no cause.

## Ask for one more step or a redraw

Name the step or the figure by its number and say the one change:

```text title="Type this as a follow-up"
Draw step 2 again with the dots of AQP2 smaller in both panels. Keep everything else as it is.
```

```text title="Type this as a follow-up"
Add one more step: measure how far the molecules of UMOD and AQP2 lie beyond the outline of their tubules, on both technologies.
```

The second request asks for the skill [boundary-spread](../skills/boundary-spread.md). The notes of the run of
[Your first request](../start/first-request.md) describe a haze around the Visium HD tubules and say under "Not
verified" that no spread was measured.

The summary page offers such requests itself: each entry under "Next steps" is a request to copy and paste.

After a new step or a redraw, ask for the files again. The agent writes its note for the new step and builds
both pages and the ZIP anew:

```text title="Type this as a follow-up"
Update the notes for the new step and build the summary page, the record page and the ZIP again. Give me the three files.
```

## What the ZIP leaves out

Files above 50 MB, and working folders (downloaded tiles, the working files of [punkst](../reference/glossary.md#punkst)),
are left out of the ZIP. They are named on the record page and in `MANIFEST.tsv`, and the agent tells you when
files were left out.

**A very large figure.** A picture above 100 million pixels cannot be put into a page. The page shows its
preview in its place, with a line that says so; the file is in the ZIP. In the whole-catalog run, the full-size
figure of 13 brain panels was such a picture (19,440 x 15,865 pixels, 308 million): Finding 2 of the example
shows its preview. A figure of many panels is drawn under that limit: the script that draws it puts the panels
in smaller when the whole figure would pass 100 million pixels, says so in the caption, and leaves the files of
the single panels as they are (its option `--max-megapixels` states another limit, and 0 none).

**A compact ZIP, to share or to host.** When you ask for it, the agent also builds `<name>-compact.zip`
(`report.py --compact`): both pages, the notes, your request, the tables and the preview of every figure, without
the single panels and without any other file above 1.5 MB, each of which is named in its `MANIFEST.tsv` with the
reason. Its two pages are written for it: a file that is not inside is marked, with the name of the full ZIP
that holds it. For the example, built on 2026-12-16, the full ZIP is 254 MB with 230 files and the compact ZIP
49 MB with 175 files.

The full rules for the pages and the ZIP are in the skill [present-results](../skills/present-results.md) and in
[docs/presenting_results.md](https://github.com/seqscope/cartoagent-lite/blob/main/docs/presenting_results.md).
