# In a terminal: Claude Code

This page is for Claude Code on your own computer: in a terminal, or in the desktop app working in a local
folder. If you work in a browser, use [On the web: Claude Code](claude-code-web.md) instead; nothing is
installed there.

On your own computer cartoagent-lite is a plugin for Claude Code. Once it is installed, its
[skills](../reference/glossary.md#skill) load in any project as `cartoagent-lite:<skill>`, and you ask for an
analysis in plain words. This page says how to install it, how to check that it works, and where the results
are.

## What you need

- **Claude Code**, with a terminal where you can type the `claude` command. The install in a terminal is the
  route the repository describes. For the desktop app there is a route to try,
  [further down](#the-desktop-app).
- **Python 3.11 or newer**, with the packages numpy, scipy, pandas and matplotlib. Most scripts need these; a
  script that misses one says which. To see which Python you have, type `python3 --version` in a terminal: it
  must say 3.11 or more. If it says less, see
  [The system Python is too old](../help/troubleshooting.md#the-system-python-is-too-old). You can also leave
  the check to the agent, with the request under [Check Python](#check-python) below.
- **Network access** from the computer that runs the analysis to these hosts:

    | Host | What for |
    |---|---|
    | `cartostore.s3.amazonaws.com` | the data. Without it no Dataset can be read. |
    | `github.com` and `release-assets.githubusercontent.com` | the plugin install, and the download of [punkst](../reference/glossary.md#punkst), the one program outside Python that some scripts need |

You need no account for the data: every Dataset is read anonymously over https.

## Check Python

Do this first; an old Python is the most likely thing to get in the way. Either type `python3 --version`
yourself, or start Claude Code and type:

```text title="Type this"
Check that this computer has Python 3.11 or newer with the packages numpy, scipy, pandas and matplotlib. Tell me what is missing and how to install it, and wait for my yes before you install anything.
```

To install the four packages yourself:

```bash
python3 -m pip install numpy scipy pandas matplotlib
```

## Install the plugin

Type these two lines in a terminal:

```bash
claude plugin marketplace add seqscope/cartoagent-lite
claude plugin install cartoagent-lite@cartoagent-lite
```

The repository on GitHub is its own plugin marketplace, so the first line adds it and the second installs the
plugin from it. The install copies the repository into Claude Code's plugin folder. The skills find their scripts
there, so they work from any folder you start Claude Code in.

!!! note "Install from GitHub, not from a folder on your computer"
    The README asks for the install from GitHub. A marketplace added from a local folder also copies that
    folder's ignored files (working tables of 0.1 to 0.5 GB among them) into the plugin folder.

### Keep it up to date

```bash
claude plugin update cartoagent-lite
```

This takes the newest version of the main branch. Restart Claude Code, or type `/reload-plugins`, so that the
new version is used.

Files you add inside the installed plugin folder are lost at the next update. To change a setting of an installed
copy, use the environment variables of the
[README](https://github.com/seqscope/cartoagent-lite/blob/main/README.md#environment-variables).

## Check that it works

Start Claude Code in a folder of your own (for example a new, empty project folder) and type:

```text title="Type this"
Open the Dataset s3://cartostore/data/batch=2026_05/xenium-geo-public-dataset-collection/xenium-human-kidney-igan-bull2024-20260615-sc/catalog.yaml with cartoagent-lite. Tell me which models it has, and whether the genes PTPRC and NPHS2 are on the panel.
```

This uses the skill [find-datasets](../skills/find-datasets.md). It reads the Dataset's
[Catalog](../reference/glossary.md#catalog) and its table of gene counts, with Python alone. It draws nothing and
needs no punkst, so it is a quick test of the install and of the network.

When we ran the script behind this request, it listed five [models](../reference/glossary.md#model) of this
Dataset (`t12-f10`, `t12-f24`, `t12-f48`, `scres1` and `xeniumranger`). It said that PTPRC is on the panel, with
21,743 molecules, and that NPHS2 is not. The agent should tell you the same in its own words.

If instead the agent says that a file "could not be read" and names a host, the network is blocked: see
[When something goes wrong](../help/troubleshooting.md#the-network-is-blocked).

## Your first analysis

[Your first request](first-request.md) walks one real analysis from the first line to the files you keep.

## The desktop app

In the desktop app a session works either in a folder of your computer or in the cloud. A cloud session is
the same as a session on the web: follow [On the web: Claude Code](claude-code-web.md). A plugin installed in
the terminal of your computer is not loaded in a cloud session; there the plugin is added to your Claude
account, as that page says.

Not yet written: whether a plugin installed in the terminal is also loaded when the desktop app works in a
local folder, and how to install it there.

### The route to try until then

This is the route the repository gives for any coding agent. It has not been confirmed in the desktop app.

1. Get a copy of the repository on your own computer:

    ```bash
    git clone https://github.com/seqscope/cartoagent-lite.git
    ```

2. Open that folder as the folder of your session.
3. Start with this request. It asks the agent to read the rules and one skill first, and it is also the check
   that the setup works:

    ```text title="Type this"
    Read AGENTS.md in this folder and follow it. Then read skills/find-datasets/SKILL.md. Open the Dataset s3://cartostore/data/batch=2026_05/xenium-geo-public-dataset-collection/xenium-human-kidney-igan-bull2024-20260615-sc/catalog.yaml, tell me which models it has, and whether the genes PTPRC and NPHS2 are on the panel.
    ```

4. For a later request, name the skill the agent should read first; the [skills page](../skills/index.md) says
   which skill does what. Ask for the results in the folder `local/` of the copy (git ignores it).

## How the results reach you

At the end of an analysis of several steps the agent hands over
[three files](../ask/results.md): a [summary page](../reference/glossary.md#summary-page), a
[record page](../reference/glossary.md#record-page) and a
[ZIP of all results](../reference/glossary.md#results-zip). On your own computer all three are on your disk.
The agent gives the full paths; open the summary page in a web browser.

The agent does not upload or publish anything unless you ask for that one item. It also does not commit or push
unless you say so.

## Your browser and CartoScope

A few skills work in a live [CartoScope](../reference/glossary.md#cartoscope) page: they read or upload the
[ROIs](../reference/glossary.md#roi) you drew, or save a Bookmark. They need a browser on your own computer with
CartoScope open, driven by Playwright (an MCP server) or by Claude in Chrome. You sign in yourself; the agent never
signs in for you. Before it uploads, renames or deletes anything, it lists what will change and waits for your
yes. Not yet written: how to connect Playwright or Claude in Chrome to Claude Code.

## What was checked

??? note "What was checked, and what was not"
    The install commands are those of the
    [README](https://github.com/seqscope/cartoagent-lite/blob/main/README.md#install-as-a-plugin). The answer to
    the check request above comes from a run of its script, not from a full Claude Code session typed as written
    here. No step on this page was run in the desktop app.

If a step on this page does not match what you see, please open an issue in
[seqscope/cartoagent-lite](https://github.com/seqscope/cartoagent-lite/issues), with what you typed and what came
back.
