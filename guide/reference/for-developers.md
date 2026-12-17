# For developers

This page is for people who change cartoagent-lite or this guide. To use cartoagent-lite you need none of it.

cartoagent-lite and this guide are two repositories:
[seqscope/cartoagent-lite](https://github.com/seqscope/cartoagent-lite), the plugin, and
[seqscope/cartoagent-lite-docs](https://github.com/seqscope/cartoagent-lite-docs), this guide. The guide is kept
apart so that the plugin stays small: an agent on the web downloads the whole plugin repository.

## The layout of cartoagent-lite

| Path | What it holds |
|---|---|
| `skills/` | The skills, one folder each. `SKILL.md` is the procedure the agent reads; longer pages are in `reference/`, and the commands of most skills are in `reference/lite.md`. |
| `cartoagent_lite/` | The Python scripts that the skills run. |
| `js/` | The modules that the browser skills use inside CartoScope. |
| `scripts/` | Drivers for longer jobs, such as the templates for a compute cluster; `link-skills.sh`; and `make_plugin_zip.py`, which writes the plugin ZIP. |
| `assets/` | The logo that the manifest of Codex names. |
| `.github/workflows/` | The tests that GitHub runs on every pull request and every push to `main`, and the release of the plugin ZIP when a version is tagged. |
| `runbooks/` | Written procedures for longer work, such as fitting models on a compute cluster or the rounds of naming tissue regions. |
| `docs/` | The technical notes of the repository: file formats, tested builds, studies. They are not part of this guide. |
| `data/` | Small files the scripts read: default settings, the values tuned for a dataset, an example Bookmark settings file. |
| `tests/` | The tests, each a script that runs by itself. |
| `AGENTS.md` | The ground rules every agent reads at the start. |
| `.claude-plugin/`, `.codex-plugin/`, `.agents/`, `.antigravity-plugin/` | The files through which Claude Code, Codex and Google Antigravity find the skills. |

The [README](https://github.com/seqscope/cartoagent-lite/blob/main/README.md) has the full table (section
*Layout*) and describes every script with its options. `python3 cartoagent_lite/<script>.py --help` lists the
options of one script.

Records and scripts of the development of cartoagent-lite that the plugin does not read are kept in the guide's
repository, in the folder
[`development/`](https://github.com/seqscope/cartoagent-lite-docs/tree/main/development): the import record
`PROVENANCE.tsv`, the design notes, and the scripts and data of earlier worked examples. They are not part of
this guide.

## The scripts

The scripts need Python 3.11 or later. Most of them need numpy, scipy, pandas and matplotlib:

```bash
python3 -m pip install numpy scipy pandas matplotlib
```

[punkst](glossary.md#punkst) is the only program outside Python that a script may need. The scripts find it or
download it; the README says how (section *punkst*).

## The tests

Every test of cartoagent-lite is a script of its own. It needs no network and no punkst, and it exits with 0
when it passes:

```bash
python3 tests/test_agent_files.py
```

That one checks that the files of the plugin fit together: the plugin manifests, the front matter of every
skill, the size of `AGENTS.md`, and that every file, script and option a skill page names exists. Run it after
any change to a skill.

The tests need Python 3.11 with numpy, scipy, pandas, matplotlib and pyyaml.

The guide has its own test, `tests/test_guide.py` in the guide's repository. It checks the guide without mkdocs: every entry of the navigation is a file and every page
is in the navigation, every link and picture between the pages leads somewhere, no picture is larger than
350 kB, every skill has a row in [the skills table](../skills/index.md) and a page that can be made, and no
page holds a private path.

## The plugin ZIP and a version

The ZIP that users upload to ChatGPT or Claude is made by a script, not by GitHub's **Download ZIP**. Commit
your changes first, then run:

```bash
python3 scripts/make_plugin_zip.py ..
```

It writes `cartoagent-lite-<version>-g<commit>.zip` into the folder above the checkout. The name gives the
version and the first seven characters of the commit, and the file `VERSION` inside the ZIP gives the same.
The version is written in `pyproject.toml` and in `.antigravity-plugin/plugin.json`;
`tests/test_agent_files.py` checks that the two are equal.

To release a version, set it in both files, commit, and tag that commit `v<version>`. When the tag is pushed,
GitHub makes a release with the plugin ZIP attached, and it stops when the tag and the version differ. A
release holds the commit of its tag, so commits made after it reach users of the Releases page only with the
next version.

## Skills

A skill's front matter holds `name` (the name of its folder) and `description`. After you add, rename or
remove a skill:

1. run `scripts/link-skills.sh`, which makes the links in `.agents/skills/`;
2. add or change its row in `guide/skills/index.md` of the guide's repository.

The page of each skill in this guide is made when the site is built, from `skills/<name>/SKILL.md` of a
cartoagent-lite checkout, by `guide/hooks/skill_pages.py`. It is not a file of either repository, so there is
nothing to edit: change `SKILL.md`. The link "Edit this page" of a skill page leads to that file. The top of the page comes from the skill's row in `guide/skills/index.md`: what the skill does, where
it runs (the heading of the table that holds the row), and the request in the box "Ask for it like this" (the
quoted sentence of the last cell, with the links of that cell). The text of `SKILL.md` follows, folded. A title
in plain words can be set in `PLAIN_TITLES` of the hook.

## How to build this guide

The guide is made with [MkDocs](https://www.mkdocs.org/) and the Material theme. In the guide's repository the
settings are in `mkdocs.yml`, the pages in `guide/`, and the built site goes to `site/`, which git ignores.

The skill pages are read from a cartoagent-lite checkout. One setting says which: the environment variable
`CARTOAGENT_LITE`, the folder of the checkout. When it is not set, the build reads `../cartoagent-lite`, a folder
next to the guide's repository. When that folder is missing or has no `skills/`, the build stops and says so.
Each build prints the folder it read, with its commit and date.

```bash
python3 -m pip install -r requirements.txt
mkdocs serve
```

`mkdocs serve` shows the guide at `http://127.0.0.1:8000` and builds it again when a page changes. Before you
hand a change over, build it once with every warning treated as an error:

```bash
mkdocs build --strict
python3 tests/test_guide.py
```

The owner of the guide's repository puts the site on the web; an agent never does it without being asked,
because it publishes the site. The
[README of the guide's repository](https://github.com/seqscope/cartoagent-lite-docs/blob/main/README.md) has the
command.

## How the pages are written

- One `#` heading per page, the title. Sections are `##`, and `###` below them. No deeper level.
- Plain words and short sentences. Say "you". Explain a term where it first appears, or link it to
  [Words](glossary.md).
- A request the reader can paste is a code block that begins with `` ```text title="Type this" `` and holds
  only the request. Notes come after the block. A request that can open a session starts with "Use
  cartoagent-lite"; one that only works after another is titled `Type this as a follow-up`. Under the first
  request of an example, say "Run as written: yes" or "no".
- An example names its Dataset by the full address, from `s3://` to `catalog.yaml`.
- The setup pages are in `guide/start/` of the guide's repository: `claude-code-web.md` and `chatgpt-web.md` for a browser,
  `claude-code.md` (terminal and desktop app) and `chatgpt.md` (the Codex CLI and IDE extension), and
  `other-agents.md`. The two web pages have the same sections in the same order: Where it works, Install the
  plugin once, Start a session (or a task), Check that it works, Ask for an analysis, Get your files, How
  long it takes, Limits, Sharing, If something fails, Sources. A way that was not tried is folded
  (`??? note "Another way, not tried: ..."`).
- A statement about a product comes from what somebody tried, with the date and who tried it, or from its
  maker's documentation, from the README, from `AGENTS.md` or from `docs/presenting_results.md`. What was
  tried comes first where the two differ. A web page ends with "Sources": what was tried, and the
  documentation pages used with the date they were read. Say once, near the top, what was tried and what is
  written from the documentation. A product's menus differ between kinds of account: say what a step does,
  not only its label. A point that is still open is a line that begins with "Not yet written:".
- A picture is a real result of cartoagent-lite, or on a setup page a screenshot of the product, kept in
  `guide/assets/<page name>/` as a JPG of at most 1600 pixels in width and 350 kB. A screenshot shows nothing
  private: no account name, no session link, no text of an unrelated page. No caption is drawn into the
  picture. It is written with alt text and a caption under it:

    ```markdown
    <figure markdown="span">
      ![What the picture shows, for a reader who cannot see it](../assets/<page name>/<file>.jpg)
      <figcaption>The caption: what was drawn, from which data, and what not to read into it.</figcaption>
    </figure>
    ```

    On the built page the picture of a figure is a link to its own file, so that a reader can open it at full
    size. The hook makes the link (`link_figures`); write none yourself.

- A name given to a factor, a cluster or a region is a draft: say so where it is shown.
- A link to another page of the guide is a relative link to its `.md` file. A link to a file of cartoagent-lite
  goes to `https://github.com/seqscope/cartoagent-lite/blob/main/<path>`; `tests/test_guide.py` checks that the
  file is in the checkout.
