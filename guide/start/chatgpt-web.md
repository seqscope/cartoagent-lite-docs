# On the web: ChatGPT

In ChatGPT, cartoagent-lite runs in **Work** mode, at [chatgpt.com](https://chatgpt.com). The work is done on
a computer in the cloud that OpenAI starts for you. You add cartoagent-lite to ChatGPT once, as a plugin, by
uploading a ZIP. After that you only type requests. You install nothing on your own computer, and nothing on
the cloud computer either.

**What was tried.** The owner of the repository went this way on 2026-12-04, on one account: the plugin was
uploaded as a ZIP, and analyses ran in Work mode and gave their files. We have no pictures of ChatGPT's
screens, so the steps below say what each step does and leave out the labels. The plans and the limits come
from OpenAI's documentation (listed under [Sources](#sources)).

**Your screen may differ.** The names of the menus, and what you are allowed to do, differ between Personal,
Team (ChatGPT also calls this plan Business) and Enterprise accounts. In a Team, Business or Enterprise
workspace an administrator may first have to allow plugins for the members.

## Where it works

| Where | Does cartoagent-lite work there? |
|---|---|
| **ChatGPT in Work mode**, with the plugin installed | Yes. This page. |
| **ChatGPT in Chat mode** | No. The owner found that cartoagent-lite works only in Work mode, for the same reason as in a plain Claude chat: the default limits on the network access of a chat. Every Dataset is read over the network, from the host `cartostore.s3.amazonaws.com`. |
| Codex in a terminal, on your own computer | Yes: [In a terminal: Codex](chatgpt.md). |

ChatGPT has a switch between **Chat** and **Work**. Work is the agent for longer tasks: it runs code on a
computer in the cloud. According to OpenAI's documentation, Work needs a paid plan; which plans, is on the page on plans listed under
[Sources](#sources). If you see no switch to **Work**, your plan or your workspace does not have it.

## Install the plugin once

A plugin is a package of [skills](../reference/glossary.md#skill) that you add to your ChatGPT account. You
give it to ChatGPT as one ZIP file.

1. **Get the plugin ZIP.** It is not the ZIP of GitHub's green button **Code** > **Download ZIP**: ChatGPT
   refuses that one. Take the file `cartoagent-lite-<version>.zip` from the
   [Releases page](https://github.com/seqscope/cartoagent-lite/releases) of the repository; you need no GitHub
   account for that. The ZIP of a release is made when a version is released, so it can be older than the
   newest commit of the repository. If you have a copy of the repository on your computer, you can make the same file with
   `python3 scripts/make_plugin_zip.py ..` after committing your changes: it writes the ZIP into the folder
   above the copy, with the commit in its name.
2. **Open the place in ChatGPT where plugins are managed**, and choose the entry that uploads a plugin. We
   have no label and no address for it. Look for the word "Plugins" in the side menu and in the settings, and
   there for an entry that adds or uploads one.
3. **Select the ZIP** in the window **Upload plugin** (it takes `.zip`, `.tar.gz` and `.tgz` files), then click
   **Add plugin**.
4. **See that it is there.** The plugin should now be in the list of your plugins. The request under
   [Check that it works](#check-that-it-works) is the full test.

Not yet written: the exact labels of these screens in ChatGPT (where plugins are managed, and what the upload
entry is called).

**If the window says "Check the plugin manifest and required files, then upload the corrected archive":** you
have a ZIP of another form, most likely the one of GitHub's **Download ZIP**. The upload asks for a version
number inside the plugin and takes no links between folders; the plugin ZIP has the first and none of the
second. Take the plugin ZIP of step 1.

**To update:** cartoagent-lite changes often. Take the newest plugin ZIP and upload it again. We have not
tried an update; if ChatGPT asks for a higher version, tell us in an
[issue](https://github.com/seqscope/cartoagent-lite/issues). Two ZIPs of the same version number, such as
0.2.1, differ only in the part after the plus sign, and the upload may not count that as a higher version.

**Which version a plugin ZIP is.** The name of the file says it: `cartoagent-lite-0.2.1-g1a2b3c4.zip` is
version 0.2.1, made from the commit that starts with `1a2b3c4` (a commit is one saved state of the
repository). Inside the ZIP, the file `cartoagent-lite/VERSION` gives the same version, the whole commit and
its date. To see whether yours is the newest, compare the commit in its name with the newest one in the
[list of commits](https://github.com/seqscope/cartoagent-lite/commits/main). The top entry of the
[Releases page](https://github.com/seqscope/cartoagent-lite/releases) is the newest release, which can be
older than the newest commit. You can also ask the agent:
"Which version of cartoagent-lite are you using? Read the file VERSION of the plugin."

Not yet tried: a version with a plus sign in it (`0.2.1+g1a2b3c4`, the form the plugin ZIP carries
inside) in the window **Upload plugin**. If ChatGPT refuses it, tell us in an
[issue](https://github.com/seqscope/cartoagent-lite/issues).

## Start a task

1. Open [chatgpt.com](https://chatgpt.com) and switch from **Chat** to **Work**.
2. **Install nothing.** The plugin brings the skills and the scripts with it. The owner did not have to
   install any package. The owner named no repository to add either; in Claude Code none was added.

## Check that it works

In Work mode, type:

```text title="Type this"
Use cartoagent-lite. Open the Dataset s3://cartostore/data/batch=2026_05/xenium-geo-public-dataset-collection/xenium-human-kidney-igan-bull2024-20260615-sc/catalog.yaml, tell me which models it has, and whether the genes PTPRC and NPHS2 are on the panel.
```

This uses the skill [find-datasets](../skills/find-datasets.md). It reads the Dataset's
[Catalog](../reference/glossary.md#catalog) and its table of gene counts with Python alone. It draws nothing,
so it is a quick test of the plugin, of Python and of the network.

The known answer: the Dataset has five [models](../reference/glossary.md#model) (`t12-f10`, `t12-f24`,
`t12-f48`, `scres1` and `xeniumranger`). PTPRC is on the panel, with 21,743 molecules. NPHS2 is not. The
agent should tell you the same in its own words.

- If the agent does not know cartoagent-lite, the plugin is not installed, or you are in Chat mode: see
  [The agent did not load a skill by itself](../help/troubleshooting.md#the-agent-did-not-load-a-skill-by-itself).
- If the agent says that a file "could not be read" and names a host, see
  [The network is blocked](../help/troubleshooting.md#the-network-is-blocked).

## Ask for an analysis

Type your request in the same task, or in a new one. Name the Dataset by its full address, from `s3://` to
`catalog.yaml`.

- [Your first request](first-request.md) follows one analysis from the request to the files.
- [The examples](../examples/index.md) each start with a request you can paste.
- [How to write a request](../ask/how-to-ask.md) says what a good request holds.

The skills that work in a live CartoScope page need a browser on your own computer. They are not for a cloud
task ([where each skill runs](../skills/index.md)).

## Get your files

At the end of an analysis the agent builds three files without being asked: the
[summary page](../reference/glossary.md#summary-page) (`<name>-summary.html`, the page to read, one file to
open in a web browser), the [record page](../reference/glossary.md#record-page) (`<name>-record.html`, every
step) and the [ZIP of all results](../reference/glossary.md#results-zip) (`<name>-results.zip`).

ChatGPT gives a file with a download button in the conversation. The owner saw this for the summary page and
for the ZIP. Not yet tried: the record page there. It is also inside the ZIP. Download the files at once, and
keep the two pages in one folder: the summary page links to the record page by its file name.

**Sometimes a link does not work.** The owner reports that ChatGPT sometimes failed to give a working link.
The owner did not say what helped. One thing to try is to ask again for the files:

```text title="Type this as a follow-up"
The download did not work. Give me the summary page, the record page and the ZIP again as downloads inside this product, and check that the downloads work. Build nothing again. Upload nothing to outside services.
```

[The files cannot be downloaded from a cloud session](../help/troubleshooting.md#the-files-cannot-be-downloaded-from-a-cloud-session)
says more.

## How long it takes

A small request takes minutes. For the large one, the owner reports that ChatGPT was much faster than Claude
Code, which took 1 hour and 35 minutes for the
[benchmark over the whole catalog](../examples/catalog-benchmark.md). We have no time in minutes for ChatGPT.

## Limits

These are from OpenAI's documentation.

- **Usage.** Work and Codex share one usage allowance. Depending on your plan there is a limit over five
  hours and one over a week. **Settings** > **Usage** shows what is left and when it is reset.
- **Network.** Work has one switch for the network: **Settings** > **Data controls** > **Work network
  access** > **Allow public internet access**. The documentation gives no way to add single hosts there. In a
  Business or Enterprise workspace an administrator can limit network access, and your own setting does not
  override that.
- **Files.** A file that Work makes can be downloaded in the conversation, or later from your Library (called
  Space on Plus and Pro accounts).

**When a run is cut off.** Each finished [step](../reference/glossary.md#step) is kept in its own numbered
folder, so little is lost. Go back to the task that was cut off, if you can, and type:

```text title="Type this as a follow-up"
The run was cut off. Look into the results folder, tell me which steps are finished, and continue from there. Run again only the step that was cut off.
```

## Sharing

We did not try a shared link of a ChatGPT conversation. To show a result to somebody else, send the two
pages: they open in any web browser, without an account.

## If something fails

- [The agent says it cannot reach CartoStore in a plain chat](../help/troubleshooting.md#the-agent-cannot-reach-cartostore-in-a-plain-chat)
- [The agent did not load a skill by itself](../help/troubleshooting.md#the-agent-did-not-load-a-skill-by-itself)
- [The network is blocked](../help/troubleshooting.md#the-network-is-blocked)
- [A Python package is missing](../help/troubleshooting.md#a-python-package-is-missing)
- [The files cannot be downloaded from a cloud session](../help/troubleshooting.md#the-files-cannot-be-downloaded-from-a-cloud-session)
- [A long run is cut off, or the session ended](../help/troubleshooting.md#a-long-run-is-cut-off-or-the-session-ended)

If a step on this page does not match what you see, please open an issue in
[seqscope/cartoagent-lite](https://github.com/seqscope/cartoagent-lite/issues), with the kind of account you
have, the label on the screen and what you saw in its place. The labels of the plugin screens are the first
thing we would like to hear.

??? note "Another way, not tried: a Codex Cloud environment on your own fork"
    OpenAI's documentation also describes Codex Cloud, which works on a repository: make your own fork of
    `seqscope/cartoagent-lite` on GitHub, start a chat with **Work in** > **Cloud**, create an environment
    that checks out the fork, install the packages numpy, scipy, pandas and matplotlib there, and allow the
    host `cartostore.s3.amazonaws.com` in the environment's network settings (the Package managers preset
    does not hold it). Codex then reads `AGENTS.md` and the skills from the repository. We have not tried
    this way. Use it only if you cannot upload a plugin. The
    [README](https://github.com/seqscope/cartoagent-lite/blob/main/README.md#use-with-codex) has the
    settings (way 3).

## Sources

**Tried by the owner of the repository on 2026-12-05:** the plugin ZIP of `scripts/make_plugin_zip.py` was
accepted in the window **Upload plugin**; the ZIP of `git archive`, which has the form of GitHub's
**Download ZIP**, was refused with the message quoted above.

**Tried by the owner of the repository on 2026-12-04:** a ZIP uploaded as a plugin, Work mode and not Chat
mode, no packages to install, the download buttons for the summary page and the ZIP and that a link sometimes fails, and
that the run was much faster than in Claude Code.

**OpenAI's documentation and Help Center, read on 2026-12-04:**

- [ChatGPT Work and Codex](https://help.openai.com/en/articles/20001275-chatgpt-work-and-codex): Chat, Work
  and Codex, and what each is for
- [Using Codex with your ChatGPT plan](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan):
  plans
- [Pricing](https://learn.chatgpt.com/docs/pricing) and
  [Managing usage in Work and Codex](https://help.openai.com/en/articles/20001516-managing-usage-with-gpt-6-astra-in-work-and-codex):
  the usage limits
- [Sandboxing, on the web](https://learn.chatgpt.com/docs/sandboxing?surface=web),
  [the file viewer](https://learn.chatgpt.com/docs/artifacts-viewer) and
  [Library](https://help.openai.com/en/articles/20001052-using-library-to-manage-files-in-chatgpt): the cloud
  computer of Work, its network switch, and downloads
- [Codex Cloud](https://learn.chatgpt.com/docs/cloud) and
  [Cloud environments](https://learn.chatgpt.com/docs/environments/cloud-environments): the other way

The rules on handing over the files are in
[AGENTS.md](https://github.com/seqscope/cartoagent-lite/blob/main/AGENTS.md) and
[docs/presenting_results.md](https://github.com/seqscope/cartoagent-lite/blob/main/docs/presenting_results.md)
of the repository.
