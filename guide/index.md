# cartoagent-lite

cartoagent-lite lets you analyse spatial-omics data by asking for it in plain words, in your web browser. You
open Claude Code on the web or ChatGPT, type a request, and a
[coding agent](reference/glossary.md#coding-agent) reads the public data, runs the analysis and shows you the
figures. At the end you get a summary page to read, a record of every step, and one ZIP with all results.

The data are the [Datasets](reference/glossary.md#dataset) of [CartoStore](reference/glossary.md#cartostore),
a public store that is read over the internet without an account. You can look at the same Datasets as maps in
[CartoScope](https://main.cartoscope.app/summary/) before you set anything up.

The web is the main way to use it. You add cartoagent-lite to your account once, as a plugin, in
[Claude Code on the web](start/claude-code-web.md) or in [ChatGPT in Work mode](start/chatgpt-web.md). The
agent then works on a computer in the cloud, and you install nothing: no program on your computer, and no
packages in the cloud. A plain chat (a Claude chat without Claude Code, or ChatGPT in Chat mode) is not
enough: cartoagent-lite does not work there, because of the default limits on the network access of a chat.

You can also work in a terminal on your own computer, with Claude Code, Codex or another coding agent; there
the setup is a few commands and four Python packages. Either way you only type requests. You never run the
scripts yourself.

cartoagent-lite itself is a set of [skills](skills/index.md): written procedures that tell the agent how to do
one kind of analysis, with the Python scripts they run.

## What you can ask

Each Dataset comes with several [models](reference/glossary.md#model): ready-made labellings of its molecules.
A model named `t12-f24` has 24 [factors](reference/glossary.md#factor), each a gene program such as a cell
type. Several requests below ask about models and factors.

Each request below is the first request of a worked example, word for word. The link above it leads to that
example: what the agent did and what came back. The example page says whether the request was run as written,
and which questions the agent asked on the way.

**[Open a Dataset and draw a map of genes and factors](examples/map-genes.md)**

```text title="Type this"
Use cartoagent-lite. Open the Dataset s3://cartostore/data/batch=2025_12/xenium-public-dataset-collection/xenium-v1-ff-mouse-brain-coronal-subset-ctx-hp-20251228/catalog.yaml and tell me what is in it: its Samples, models and layers. Then draw a map of three well-known marker genes of this tissue in one field, and a map of the factors of one model in the same field, with a scale bar and a legend.
```

**[Marker genes of a model, and draft names for its factors](examples/marker-genes.md)**

```text title="Type this"
Use cartoagent-lite. For the Dataset s3://cartostore/data/batch=2026_05/xenium-geo-public-dataset-collection/xenium-human-kidney-igan-bull2024-20260615-sc/catalog.yaml, draw the marker-gene dot plot of one of its models, and give me a draft name for each factor with the genes it rests on. Tell me which names you are least sure of.
```

**[Find structures, make regions and compare them with the tissue around](examples/regions.md)**

```text title="Type this"
Use cartoagent-lite. In the Dataset s3://cartostore/data/batch=2026_05/xenium-geo-public-dataset-collection/xenium-human-kidney-igan-bull2024-20260615-sc/catalog.yaml, find the glomeruli as regions, show them on a figure so I can check them, and then tell me which factors and genes differ between these regions and the tissue around them.
```

**[Do two models find the same programs](examples/compare-models.md)**

```text title="Type this"
Use cartoagent-lite. For the Dataset s3://cartostore/data/batch=2026_05/xenium-geo-public-dataset-collection/xenium-human-kidney-igan-bull2024-20260615-sc/catalog.yaml, compare two of its models: which factors of one match which of the other, shown as a heatmap, and which factors have no match.
```

**[The same regions on several technologies](examples/cross-platform.md)**

```text title="Type this"
Use cartoagent-lite. Show the glomerulus, the thick ascending limb and the collecting duct of the human kidney on Xenium and on Visium HD in one figure, with the same genes on both panels. The Datasets are s3://cartostore/data/batch=2025_12/xenium-public-dataset-collection/xenium-v1-hkidney-nondiseased-section-20251228/catalog.yaml and s3://cartostore/data/batch=2026_01/visiumhd-public-dataset-collection/visium-hd-human-kidney-ffpe-20260102/catalog.yaml.
```

**[A benchmark over the whole catalog](examples/catalog-benchmark.md)**

This one is an advanced request: it surveys every Dataset of CartoStore and draws one figure per tissue, and
it states 16 rules in full. It is too long to show here; the example page has it, with the eight figures of
a run that took 1 hour and 35 minutes in Claude Code on the web.

A request names its Dataset by the full address, the one that starts with `s3://` and ends with `catalog.yaml`.
[How to write a request](ask/how-to-ask.md) explains why, and how to find the address of a Dataset you do
not know yet.

## Where to start

1. Set it up once, where you work:

    - in your browser, by installing the plugin: [Claude Code on the web](start/claude-code-web.md) or
      [ChatGPT in Work mode](start/chatgpt-web.md);
    - in a terminal on your own computer: [Claude Code](start/claude-code.md), [Codex](start/chatgpt.md), or
      [Google Antigravity and other coding agents](start/other-agents.md).

2. Do the check request on your setup page. It is small and has a known answer.
3. Read [your first request](start/first-request.md): one analysis from the first line you type to the
   files you keep. The [map example](examples/map-genes.md) is a smaller one, which took about two minutes.
4. Read [Your request comes first](ask/rules-and-defaults.md) before a larger analysis. What you ask for
   decides; the agent fills in a default only where you said nothing, and it tells you which ones.

## What you get back

While it works, the agent shows each figure as soon as it is made, with a number, a title and a sentence or two
on what the figure shows. At the end of an analysis of several steps it hands over three files:

- **one summary page** (`<name>-summary.html`): a single file you open in a web browser. It holds the question,
  the answer, the findings with their figures, what the results do not show, and next steps as requests to copy.
- **one record page** (`<name>-record.html`): your request, the Datasets, the rules that were applied, and every
  step in order with its files and commands.
- **one ZIP** (`<name>-results.zip`): all results, with both pages and every table and figure.

In a session on the web you download the files: Claude Code lists them under **Outputs**, and ChatGPT
gives each with a download button. Your setup page has the details.

The agent also says what not to trust and what was not checked. A name that the agent gives to a factor, a
cluster or a region is a draft until you approve it. [What you get back](ask/results.md) has the details.

## What the results look like

The three pictures below were made by cartoagent-lite from public Datasets. The first two are from the example
[The same regions on several technologies](examples/cross-platform.md); the third is from a run that is not
one of the worked examples.

<figure markdown="span">
  ![Sixteen panels of the mouse hippocampus, one per Dataset, with CA1 in yellow, the dentate gyrus in magenta and CA3 in cyan](assets/home/mouse-hippocampus-16-technologies.jpg)
  <figcaption>The mouse hippocampus in 16 Datasets of different platforms and preparations, one panel each. Each dot is one molecule: Fibcd1 for CA1
  (yellow), Prox1 for the dentate gyrus (magenta) and Cpne4 for CA3 (cyan). Every panel shows a field of
  3000 x 2100 µm, and the scale bar is 500 µm. The fields were chosen by eye and do not show the same piece of
  tissue, so the number of dots in a panel is not the sensitivity of a technology.</figcaption>
</figure>

<figure markdown="span">
  ![Two panels of human kidney, Xenium on the left and Visium HD on the right, with three genes in three colours](assets/home/human-kidney-two-technologies.jpg)
  <figcaption>Human kidney on two technologies, Xenium and Visium HD. PTGDS marks the glomeruli (magenta), UMOD
  the thick ascending limb (yellow) and AQP2 the collecting duct (cyan). Every panel shows a field of
  1500 x 1000 µm, and the scale bar is 200 µm. PTGDS was chosen from the data during the analysis, because the
  usual podocyte genes are not on the Xenium panel; it does not come from a published marker list.</figcaption>
</figure>

<figure markdown="span">
  ![A square of kidney tissue with blue cell nuclei, white cell outlines, and yellow and magenta dots for two genes](assets/home/kidney-dapi-cells-genes.jpg)
  <figcaption>Several layers in one picture: a box of 200 µm of a human kidney Dataset (Xenium), with the DAPI
  image, the outlines of 244 segmented cells, and the genes PTPRC (yellow) and CD3E (magenta). The scale bar
  is 50 µm. How well the image and the molecules are aligned to each other was not measured.</figcaption>
</figure>

## More

- [The skills](skills/index.md): every kind of analysis, and what to ask for each.
- [When something goes wrong](help/troubleshooting.md).
- [Common questions](help/common-questions.md): your own data, how long a request takes, cost, licence.
- [Words](reference/glossary.md): Dataset, Sample, model, factor and the other terms of this guide.
- The repository: [seqscope/cartoagent-lite](https://github.com/seqscope/cartoagent-lite). Its
  [README](https://github.com/seqscope/cartoagent-lite/blob/main/README.md) describes every script and option.
