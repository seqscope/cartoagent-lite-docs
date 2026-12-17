# Example: a whole-catalog benchmark

This example asks one large question of the whole of CartoStore: **which tissues can show the same named regions
on three or more technologies, and what does each such figure look like?** It uses three skills one after the
other: [catalog-survey](../skills/catalog-survey.md) to read the catalog, [cross-platform-benchmark](../skills/cross-platform-benchmark.md)
to draw one figure per tissue, and [present-results](../skills/present-results.md) to hand everything over.

This page shows one real run from the request to the result. The owner of the repository ran it on 2026-12-04
in [Claude Code on the web](../start/claude-code-web.md), with cartoagent-lite installed as a plugin. It took
1 hour and 35 minutes and gave eight figures.

!!! warning "An advanced request, and results nobody reviewed"
    Start with a smaller example if you are new: [the same regions on several technologies](cross-platform.md)
    draws one such figure for Datasets you name.

    Every name of a region, every choice of a gene and every reading of a figure on this page is the agent's.
    No person reviewed them. Take them as drafts.

## What you type

The request is long on purpose: it states 16 rules in three stages. A request of this size works best when it
states its rules in full. Every rule left out is filled in with a default, and over hundreds of Datasets a
default you did not expect changes which tissues get a figure.

```text title="Type this"
Use cartoagent-lite. Survey every Dataset in CartoStore and make one cross-platform figure for each tissue where the same regions can be shown on at least three technologies. The figures are candidates for display items in a paper: I want one informative figure per tissue, each showing the same regions on as many technologies as hold them. A tissue without such a figure gets one line, not a figure.

Read first: the skills catalog-survey, cross-platform-benchmark and present-results.

Work in one results folder, with numbered steps (--step), and tell me its path. Upload nothing, publish nothing, commit nothing.

My rules are stated here in full. Where the survey's settings file (data/catalog_survey.yaml), a skill or a default of a script says something else, my rule wins: set it with the script's option or with a settings file of your own, and tell me every place where they differed. Do not make any rule stricter than it is written. When a Dataset is doubtful under a rule, keep it and say what the doubt is.

Stage 1 - Survey (skill catalog-survey)
Run the survey over the whole catalog with these rules:
1. Leave out cancer and tumour samples and protein-only data. Keep a Dataset with RNA and protein for its RNA part.
2. Only normal samples can be panels: not diseased, injured, inflamed, reactive or mutant.
3. A section can be a panel when it holds the regions of the figure, whether it is a whole organ or a part of it (a hippocampus section is a good panel for a hippocampus figure). Do not leave a Dataset out because its section is partial, a core, a strip or a capture area. Where the survey counts only sections of the whole organ, or marks a part section as not counting for a figure, count the part sections too.
4. Merge tissue names of one organ (hippocampus, cortex, cerebellum, olfactory bulb and forebrain become brain).
5. Group human with other primates, and mouse with rat and other rodents. Never put the two groups in one figure.
6. One stage per figure. Where a Dataset's name states no stage, take it as adult unless its name, its genes or its anatomy say otherwise, and mark such panels "stage not stated". Do not ask for a published source of the age. Embryonic or fetal sections only when they are of the same day.
7. A technology is a platform with its chemistry and its preparation, as the survey names them (fresh frozen and FFPE are two technologies). Do not split technologies further. Use one Dataset per technology, and one of any likely copies of the same deposit.
8. A tissue qualifies when at least 3 technologies each have a Dataset that passes rules 1 to 7.
Show me: the tissues that qualify, with their technologies; the tissues that do not, each with the rule it failed; how many Datasets were left out for each reason; and where my rules differed from the settings file. Tell me if any exclusion, tissue merge or judgement looks wrong to you. Then continue without waiting.

Stage 2 - One figure per qualifying tissue, in the survey's order (skill cross-platform-benchmark). Two steps per tissue: the gene table with the overview sheet, then the figure.
9. Choose the regions first: 2 to 4 named regions that lie next to each other in one field and that the most technologies hold. For mouse brain this is the hippocampus: dentate gyrus, CA1 and CA3. For kidney: glomerulus, thick ascending limb and collecting duct. For other tissues choose the best-known such group. Propose two or more candidate genes per region, with a reference for each.
10. Choose one Dataset per technology, among all Datasets whose section holds these regions, and write the choice and the reason for each in SELECTION.md. Show every technology that qualifies, in one figure, however many there are.
11. Make the gene table from the candidates and choose one gene and one colour per region. Every gene of the figure must be measured in every panel. Never replace a gene on one panel. If a technology lacks a region's gene, first look for another gene of that region that all have. Only if there is none, follow the advice the gene table prints, and name what was left out. Prefer keeping technologies over keeping a fourth region.
12. Draw one overview sheet of the tissue's Datasets and find, in each section, the field that holds the regions. Leave a Dataset out only when its section does not hold the regions at all, and say so. If fewer than 3 technologies remain, the tissue gets one line and no figure.
13. Draw exactly one figure: all regions together, at most 5 genes in clearly distinct colours, a legend that reads "region: GENE". One field size in micrometres for all panels, one dot size and opacity per gene for all panels, a scale bar of the same length on every panel, and no caption inside the figure. No figure options and no second figure for the same tissue.
14. After drawing, write for every panel and region "seen: yes", "no" or "cannot tell". Keep a panel where a region is faint or cannot be told: that is a finding about the technology. Take a region out only when it is seen on fewer than 3 panels, and then draw once more. With fewer than 2 regions left there is no figure, and the tissue gets one line.
15. Never use --draw-anyway to make a figure for a tissue that fails a rule.
16. Describe what each panel shows. Do not give a ratio of molecule counts as the sensitivity of a platform, and give no cause for a halo or blur.

Stage 3 - Outputs
- For every figure: the PNG at full size, the preview at 2000 px wide, the single panels in one folder, the coverage table, the caption file and the settings file.
- In the notes file, first the survey in a few lines. Then one line per tissue with a figure: the technologies shown and left out, the regions with gene and colour, and one sentence on what differs between the technologies. Then one line per tissue without a figure, with the rule it failed.
- Then rank the figures by how well they would serve as a paper display item (number of technologies, how clearly every region is seen, how well the fields match), with one sentence of reason each.
- Then a list of every Dataset you left out that passed rules 1 and 2, with the reason, so that I can check you were not stricter than my rules.
- At the end, build the summary page and the ZIP of the whole session as present-results says.
- Lessons that would apply to any tissue: list them for me at the end. Do not edit the skills.

Run fully: do not ask me to confirm intermediate steps. Stop only when a choice changes the result and my rules do not settle it, and then give me the options. If the whole run is too long for one session, finish the tissues in order, say which are left, and still build the summary page.
```

Run as written: yes. This is the wording of the run shown below. Nobody answered questions during the run: the
request says "do not ask me to confirm intermediate steps".

The request names things of the repository that you need not know to use it: `data/catalog_survey.yaml` is
the settings file of the survey, `SELECTION.md` is the file where the agent writes which Dataset it chose for
each technology and why, and `--step` and `--draw-anyway` are options of the scripts.

??? note "What each part of the request is for"
    **The first paragraph** says the goal (one informative figure per tissue, for a paper) and what a tissue without
    a figure gets: one line, not a figure. It starts with "Use cartoagent-lite" (see
    [How to write a request](../ask/how-to-ask.md#1-use-cartoagent-lite)).

    **"Read first"** names the three skills, so the agent reads them before it starts.

    **One results folder, numbered steps, upload nothing** keep the run in order
    ([What you get back](../ask/results.md)).

    **"My rules are stated here in full"** tells the agent that the rules below win over the survey's settings file,
    over a skill and over a default of a script, and asks it to list every place where they differed. It also says:
    do not be stricter than written, and keep a doubtful Dataset and say the doubt.
    [Your request comes first](../ask/rules-and-defaults.md) explains why this matters.

    **Stage 1, rules 1 to 8: which Datasets count.**

    - Rules 1 and 2 decide which samples can be panels: no cancer, no tumour, no protein-only data, normal samples
      only.
    - Rule 3 lets a part section (a hippocampus, a core, a strip) be a panel when it holds the regions.
    - Rule 4 merges the tissue names of one organ, and rule 5 keeps human and mouse apart.
    - Rule 6 sets one stage per figure and takes a Dataset with no stated stage as adult.
    - Rule 7 says what one technology is: a platform with its chemistry and its preparation.
    - Rule 8 is the bar: at least 3 technologies.
    - "Show me" lists what the survey must report before the figures start, then "continue without waiting".

    **Stage 2, rules 9 to 16: one figure per tissue.**

    - Rule 9 chooses the regions first, named pieces of anatomy that lie next to each other, with candidate
      genes and a reference for each.
    - Rules 10 and 11 choose one Dataset per technology and one gene per region. The same gene must be measured on
      every panel. When a technology lacks a gene, the agent first looks for another gene that all have, and
      then follows the advice of the gene table. The rule prefers keeping technologies over keeping a fourth
      region.
    - Rules 12 and 13 set the fields and the figure: one field size, one dot size per gene, a scale bar on every
      panel, no caption inside the figure.
    - Rule 14 asks for a judgement of every panel and region ("seen: yes", "no", "cannot tell") and says when a
      region is taken out.
    - Rules 15 and 16 forbid forcing a figure for a tissue that fails a rule, and forbid reading a ratio of counts
      as the sensitivity of a platform.

    **Stage 3: outputs.** The files of every figure, the notes in a fixed order, a ranking of the figures, a list
    of every Dataset left out that passed rules 1 and 2 (so you can check the agent was not stricter than you),
    the files to hand over, and lessons for any tissue.

    **"Run fully"** lets the agent go on without asking at each step, and says when it must still stop: when a
    choice changes the result and the rules do not settle it.

**To try one tissue first.** The survey still reads the whole catalog, but you can ask for one figure only. Add
this sentence at the end of the request:

```text title="Type this as the last sentence of the request"
For this session only: after the survey of Stage 1, make the figure for mouse kidney only, and give the other qualifying tissues one line each saying "not drawn in this session".
```

This sentence was not part of the run on this page. An earlier trial used the same sentence for two tissues,
and it worked as asked.

## What the run gave

The agent worked in 18 [steps](../reference/glossary.md#step): the survey, then two steps per tissue (the
gene table with an overview, then the figure), and for the last tissue the gene table only.

### The survey

- The survey read **457 Datasets**. It left out 170 as cancer or tumour, 8 as protein-only data and 3 of
  organisms outside the two groups. The survey's own table counts 276 Datasets as kept and 181 as left out; the
  agent's notes say 275 kept and 182 left out. The progress lines of the session show where the second pair
  comes from: a first trial survey ("Probe survey done (275 included, 182 excluded)"), which the agent ran
  before it turned off one rule of the settings file (see
  [The rules applied](#the-rules-applied)). The notes kept the numbers of the trial. The survey's table is the
  one to use.
- 40 of the kept Datasets are not normal samples. They stay in their sets but cannot be panels.
- 222 Datasets state no stage and were taken as adult, as rule 6 says.
- **Nine tissues** have a normal sample on at least 3 technologies. Eight of them gave a figure.

| Tissue | Technologies in the survey | In the figure |
|---|---|---|
| Mouse brain | 16 | [13](#mouse-brain-the-hippocampus-on-13-technologies) |
| Mouse kidney | 5 | [4](#mouse-kidney-on-4-technologies) |
| Human colon | 4 | [4](#human-colon-on-4-technologies) |
| Human kidney (with rhesus) | 4 | [4](#human-and-rhesus-kidney-on-4-technologies) |
| Human pancreas | 4 | [4](#human-pancreas-on-4-technologies) |
| Human lymph node | 3 | [3](#human-lymph-node-on-3-technologies) |
| Human tonsil | 3 | [3](#human-tonsil-on-3-technologies) |
| Mouse and rat liver | 3 | [3](#mouse-and-rat-liver-on-3-technologies) |
| Human lung | 3 | [no figure](#the-tissue-that-got-no-figure) |

The tissues that do not qualify each got one line with the rule they failed:

- whole embryo and limb: rule 6, never 3 technologies on one embryonic day;
- mouse testis, human liver, mouse small intestine, the whole body of the newborn mouse, mouse ovary and human
  heart: rule 8, 2 technologies;
- mouse colon and human skin: rule 8, 1 technology with a normal sample.

## The eight figures

Each figure below is the preview of the run, made smaller for this page. Click a figure to open it alone, at
the full size of its file; the brain figure with its 13 panels needs that. Each dot is one molecule. In one
figure every panel shows a field of the same size, a gene has the same colour and dot size in every panel,
and every panel has the same scale bar. The readings under each figure are the agent's own, from its notes.

### Mouse brain: the hippocampus on 13 technologies

<figure markdown="span">
  ![Thirteen panels of the mouse hippocampus in four rows, one per technology. Most panels show a yellow arc, a magenta V shape and a cyan arc; four panels are faint](../assets/catalog-benchmark/mouse-hippocampus-13-technologies.jpg)
  <figcaption>Mouse brain, the hippocampus in 13 Datasets, one per technology. Prox1 marks the dentate gyrus (magenta), Fibcd1 CA1 (yellow) and Cpne4 CA3 (cyan; it is also scattered in the neocortex). Each field is 2400 x 1800 µm; the scale bar is 500 µm. Some panels are turned or mirrored so that the regions face the same way. The fields were chosen by eye and are not registered to each other, so the number of dots in a panel is not the sensitivity of a technology. The picture is 1400 pixels wide; the single panels at full size are in the results ZIP.</figcaption>
</figure>

- **The agent's reading:** all three regions are clear on most panels. They are faint on Seq-Scope, Nova-ST,
  Open-ST and VisiumHD 3' FF; CA3 on Nova-ST and CA1 on Open-ST cannot be told. What differs most is how sharp
  and how dense the three cell layers are.
- **Left out:** CosMx-SMI 1k and MERFISH, whose panels have no gene of the three regions, and Pixel-seq, whose
  section is an olfactory bulb.
- Eight of the 13 panels are marked "stage not stated".

### Mouse kidney on 4 technologies

<figure markdown="span">
  ![Four panels of mouse kidney cortex with magenta clusters for glomeruli, yellow tubules and cyan ducts; the first panel is dense, the third sparse](../assets/catalog-benchmark/mouse-kidney-4-technologies.jpg)
  <figcaption>Mouse kidney, the cortex in 4 Datasets, one per technology. Nphs2 marks the glomerulus (magenta), Umod the thick ascending limb (yellow) and Aqp2 the collecting duct (cyan). Each field is 1600 x 2000 µm; the scale bar is 200 µm. The fields were chosen by eye and are not registered to each other, so the number of dots in a panel is not the sensitivity of a technology.</figcaption>
</figure>

- **The agent's reading:** all three regions are seen on every panel, and the thick ascending limb is faint on
  Stereo-seq. What differs is whether a glomerulus reads as a filled tuft or as a sparse ring.
- **Left out:** seqFISH+, whose panel of 219 genes has no gene of the glomerulus or of the thick ascending
  limb.

### Human colon on 4 technologies

<figure markdown="span">
  ![Four panels of human colon mucosa with magenta crypt bases, a yellow surface epithelium and cyan dots between them](../assets/catalog-benchmark/human-colon-4-technologies.jpg)
  <figcaption>Human colon, the mucosa in 4 Datasets, one per technology. OLFM4 marks the crypt base (magenta), CEACAM1 the surface epithelium (yellow) and CD163 the lamina propria (cyan). Each field is 1000 x 700 µm; the scale bar is 200 µm. The CosMx field is 69 % tissue and the VisiumHD field 88 %, because the crypts lie at the edge of the section. The fields were chosen by eye and are not registered to each other, so the number of dots in a panel is not the sensitivity of a technology.</figcaption>
</figure>

- **The agent's reading:** what differs is how sharp the crypt bases are, and that the Singular-G4X section is
  cut obliquely. CD163 cannot be told on VisiumHD.
- **Left out:** a fourth region, the muscularis mucosae, because its gene MYH11 is not on the Xenium-V1 panel.

### Human and rhesus kidney on 4 technologies

<figure markdown="span">
  ![Four panels of kidney cortex with magenta and yellow tubules; two panels show dense tubules, the two VisiumHD panels are sparse](../assets/catalog-benchmark/human-kidney-4-technologies.jpg)
  <figcaption>Human and rhesus kidney, the cortex in 4 Datasets, one per technology. UMOD marks the thick ascending limb (magenta) and AQP2 the collecting duct (yellow). The VisiumHD 3' FF panel is a rhesus macaque; the other three are human. Each field is 1500 x 1000 µm; the scale bar is 200 µm. The fields were chosen by eye and are not registered to each other, so the number of dots in a panel is not the sensitivity of a technology.</figcaption>
</figure>

- **The agent's reading:** the tubules are clear on Singular-G4X and Xenium-V1, and sparse on the two VisiumHD
  panels.
- **Left out: the glomerulus, which the request named.** Xenium-V1 has no gene of the glomerulus on its panel.
  Rule 11 prefers keeping technologies, so the agent kept Xenium-V1 and dropped the region, and said so in bold.
- **The other way that was open:** with NPHS2 and without Xenium-V1, all three regions would be shown on 3
  technologies.

### Human pancreas on 4 technologies

<figure markdown="span">
  ![Four panels of human pancreas with magenta islets and yellow dots for ducts; one panel shows a clear yellow duct](../assets/catalog-benchmark/human-pancreas-4-technologies.jpg)
  <figcaption>Human pancreas in 4 Datasets, one per technology. INS marks the islets (magenta) and KRT7 the ducts (yellow; drawn on top with larger dots, because it has few molecules). Each field is 1500 x 1000 µm; the scale bar is 200 µm. The Xenium-V1 field is 79 % tissue. The fields were chosen by eye and are not registered to each other, so the number of dots in a panel is not the sensitivity of a technology.</figcaption>
</figure>

- **The agent's reading:** islets are clear on all 4 panels. The duct is clear on Xenium-V1, faint on CosMx WTx
  and VisiumHD, and cannot be told on CosMx 1k.
- **Left out:** the acinus, because no gene of the acinus is on the Xenium-V1 panel.
- **The other way that was open:** with REG1A and without Xenium-V1, the acinus would be shown on 3
  technologies.

### Human lymph node on 3 technologies

<figure markdown="span">
  ![Three panels of human lymph node with magenta follicles and a yellow zone between them; the Xenium panel is dense, the two VisiumHD panels are faint](../assets/catalog-benchmark/human-lymph-node-3-technologies.jpg)
  <figcaption>Human lymph node in 3 Datasets, one per technology. MS4A1 marks the follicles (magenta) and CCR7 the T-cell zone (yellow; CCR7 is also on naive B cells). Each field is 2000 x 1500 µm; the scale bar is 500 µm. The fields were chosen by eye and are not registered to each other, so the number of dots in a panel is not the sensitivity of a technology.</figcaption>
</figure>

- **The agent's reading:** both zones are dense and sharp on Xenium-V1 and faint on the two VisiumHD panels.
- **Left out:** the sinus (LYVE1). It was seen on Xenium-V1 only, so rule 14 took it out and the figure was
  drawn once more.

### Human tonsil on 3 technologies

<figure markdown="span">
  ![Three panels of human tonsil with magenta bands of crypt epithelium around yellow follicles; one panel has broad dense magenta bands](../assets/catalog-benchmark/human-tonsil-3-technologies.jpg)
  <figcaption>Human tonsil in 3 Datasets, one per technology. KRT5 marks the crypt epithelium (magenta) and MS4A1 the follicles (yellow). Each field is 2000 x 1500 µm; the scale bar is 500 µm. The fields were chosen by eye and are not registered to each other, so the number of dots in a panel is not the sensitivity of a technology.</figcaption>
</figure>

- **The agent's reading:** on VisiumHD probe FF, KRT5 forms broad dense bands; on VisiumHD 3' both genes are
  faint.
- **Left out:** the T-cell zone (CD3E). It could not be told on VisiumHD 3', so rule 14 took it out.

### Mouse and rat liver on 3 technologies

<figure markdown="span">
  ![Three panels of liver with magenta zones around central veins and yellow zones around portal tracts; the first panel is sharp and full, the other two are faint](../assets/catalog-benchmark/mouse-rat-liver-3-technologies.jpg)
  <figcaption>Mouse and rat liver in 3 Datasets, one per technology: MERFISH (mouse), Seq-Scope-X WTA (mouse) and VisiumHD probe (rat). Cyp1a2 marks the pericentral zone (magenta) and Pck1 the periportal zone (yellow). Each field is 2000 x 1500 µm of tissue; the scale bar is 500 µm. Seq-Scope-X is an expansion assay, drawn at the size of the tissue before expansion. The fields were chosen by eye and are not registered to each other, so the number of dots in a panel is not the sensitivity of a technology. The picture is 1200 pixels wide, the smallest on this page: at a larger size the dense MERFISH panel did not fit the size limit of this guide.</figcaption>
</figure>

- **The agent's reading:** the zonation is sharp on MERFISH and faint, but seen, on the other two.
- **Left out:** the bile duct (Epcam had 27 molecules in the Seq-Scope-X field), taken out by rule 14.
- One figure holds two species here. Rule 5 allows mouse and rat together.

## What else the run gave

### The tissue that got no figure

**Human lung** qualified in the survey with 3 technologies: Singular-G4X, Xenium-Prime and Xenium-V1 FFPE.
The agent chose airway and alveolus as the regions. On the overview sheet the Singular-G4X section holds
alveoli only, with no airway, so 2 technologies remain and rule 12 gives no figure. The agent also found no
vessel gene that is on all three panels. Lung got one line, as the request asks.

Lung had qualified only through a doubt: its Xenium-Prime Datasets are tissue microarrays whose disease field
says "multiple". The request says to keep a doubtful Dataset, so the agent kept them and said so.

### The rules applied

The agent's notes list each rule with its kind and how many Datasets it left out. In short:

| Rule | Kind | What it did |
|---|---|---|
| Cancer and tumour samples left out (rule 1) | your request | left out 170 Datasets |
| Protein-only data left out (rule 1) | your request | left out 8 |
| Normal samples only as panels (rule 2) | your request | 40 kept in their sets, not counted for a figure |
| Part sections count (rule 3) | your request | left out none; 25 marked with their part |
| Tissue names of one organ merged (rule 4) | your request | left out none; 6 renamed |
| Human with primates, mouse with rodents (rule 5) | your request | left out 3 |
| One stage per figure (rule 6) | your request | left out none; 222 marked "stage not stated" |
| One Dataset per technology (rule 7) | your request | left out none; 100 with no stated preparation add no technology; 65 marked as likely copies |
| At least 3 technologies (rule 8) | your request | 24 sets with no figure |
| The same genes on every panel | always kept | left out CosMx-SMI 1k and MERFISH in the brain, seqFISH+ in the mouse kidney, and the regions named above |
| One field size, one dot size per gene, the same scale bar | always kept | left out none |
| A region seen on fewer than 3 panels is taken out (rule 14) | your request | the sinus, the T-cell zone and the bile duct |

**Where the request differed from the settings file and the defaults.** The agent listed five points. Three
are real differences:

- The settings file asks for a "same region" judgement by a person, which the request does not ask for.
- The settings file leaves out a Dataset whose id says cancer while its name does not. The agent turned that
  off, because rule 1 leaves out cancer by sample and a doubtful Dataset is kept.
- The settings file counts only the disease value "normal". The agent also counted "multiple" and
  "wounded+normal", as doubtful. Only the lung microarray became a candidate panel through this, and lung has
  no figure.

The other two are settings the agent stated on the way:

- At least 3 technologies (rule 8), which is the same as the default.
- At least 3 regions for the gene table of the mouse kidney, because the request names three regions there.

### The agent's ranking

The request asks for a ranking of the figures as display items of a paper. The agent's order: mouse
hippocampus (13 technologies, three well-known regions on almost every panel), mouse kidney, human colon,
human tonsil, human and rhesus kidney, mouse and rat liver, human pancreas, human lymph node.

### What not to trust

From the run's own list "Not verified":

- The references for the genes were cited from memory and not checked online.
- The fields and the orientations were chosen by eye, on thinned overviews.
- The "seen" judgements are the agent's, made on the previews of 2000 px.
- The lung decision rests on the overview. A very small bronchiole in the Singular-G4X section could have been
  missed.
- Likely copies were taken from the survey's mark and not checked further.

And from us: no person reviewed the regions, the genes or the readings.

## A rule you may want to state differently

In this run rule 11 prefers keeping technologies. That is why the human kidney figure lost the glomerulus,
which the request had named, and kept Xenium-V1. If the named regions matter more to you than one more
technology, say so:

```text title="Type this in place of the last three sentences of rule 11"
The named regions with their well-known genes come first: a technology whose panel lacks those genes is left out by name, as long as at least 3 technologies stay. Do not weaken a region to a gene that is not a known marker of it only to keep one more technology.
```

This wording has not been run.

## How long it took

| | |
|---|---|
| Where | Claude Code on the web, cartoagent-lite installed as a plugin, the Default environment, no repository added |
| Model | Opus 5.5, medium effort |
| Time | 1 hour and 35 minutes, as the owner reports |
| What came back | a page of 14 MB and a ZIP of 255 MB; the owner downloaded both |

The log of the run shows where the time went. Its first step, the survey, is written at 22:21 and its last
at 23:52 (UTC): 1 hour and 30 minutes lie between them. The brain, with 13 panels and three draws, took about
40 of these minutes. The other seven tissues and the lung took about 50 minutes together. The picture
of the session has the line "Compacted 1 hour ago": the earlier part of the conversation was replaced by a
summary to make room, and the run finished.

The owner reports that the same kind of run was much faster in ChatGPT; we have no time in minutes for it.

[When something goes wrong](../help/troubleshooting.md#a-long-run-is-cut-off-or-the-session-ended) says what to
do when a long run is cut off.

## The full results

The ZIP of this run is 255 MB, which is large for a web page to offer. A compact ZIP of the same run is
49 MB with 175 files: it holds the summary page, the record page, the notes, the request, the tables and the
preview of every figure, and leaves out the single panels and the full-size figures
([What you get back](../ask/results.md#what-the-zip-leaves-out)).

The summary page (20 MB), the record page (8 MB) and the compact ZIP were built on 2026-12-16 from the saved
results of the run. The run of 2026-12-04 gave one page, which held the answer and every step. For the build,
the question, the answer, the introduction, the findings with their strength tags, the limits and the next
steps of the summary page were written from the saved tables and notes; they are not the agent's words of the
run, and no person reviewed them. The request was saved after the run, and its first line says so. The record
page keeps the agent's rules applied, its notes on the steps, its ranking and its list "Not verified" as the
run wrote them. [What you get back](../ask/results.md) shows the top of both pages.

Not yet written: the address of the summary page, of the record page and of the compact ZIP of this run. They
will be linked here once the owner has put them on the web.
