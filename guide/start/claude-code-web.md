# On the web: Claude Code

Claude Code on the web runs in your browser, at [claude.ai/code](https://claude.ai/code). The work is done on a
computer in the cloud that Anthropic starts for your session. You add cartoagent-lite to your Claude account
once, as a plugin. After that you only type requests. You install nothing on your own computer, and nothing on
the cloud computer either.

**What was tried.** The owner of the repository went this way on 2026-12-04, on one account: the plugin was
added, a session was started, and a [benchmark over the whole catalog](../examples/catalog-benchmark.md) ran to
its end. The pictures on this page are from that account. The plans and the limits come from Anthropic's
documentation (listed under [Sources](#sources)).

**Your screen may differ.** The names of the menus, and what you are allowed to do, differ between Personal,
Team and Enterprise accounts. So each step below says what it does, not only what its label is. On a Team or
Enterprise account an Owner may first have to allow plugins or marketplaces for the members.

## Where it works

| Where | Does cartoagent-lite work there? |
|---|---|
| **Claude Code in the cloud** (a session at claude.ai/code) | Yes. This page. |
| **A plain Claude chat** (claude.ai, without Claude Code) | No. The owner found that cartoagent-lite does not work there, because of the default limits on the network access of a chat. Every Dataset is read over the network, from the host `cartostore.s3.amazonaws.com`. |
| Claude Code in a terminal or the desktop app, on your own computer | Yes: [In a terminal: Claude Code](claude-code.md). |

You need a Claude plan with cloud sessions. Anthropic's documentation names the Pro, Max, Ultra and Team plans,
and Enterprise users with premium seats or Chat + Claude Code seats. It does not name the free plan.
Organizations with Zero Data Retention, the HIPAA configuration or customer-managed encryption keys cannot
start cloud sessions.

## Install the plugin once

A plugin is a package of [skills](../reference/glossary.md#skill) that you add to your Claude account. A
marketplace is a place plugins come from. The repository `seqscope/cartoagent-lite` on GitHub is its own
marketplace, with one plugin in it. There are two ways: add the marketplace, or upload a ZIP.

### Add the marketplace

1. **Open the page of your account that lists Connectors and Skills.** Anthropic's documentation gives its
   address as [claude.ai/customize/plugins](https://claude.ai/customize/plugins). You are on the right page
   when you see the tabs **Connectors** and **Skills** and, beside them, a button **Add** (first picture
   below). If the address does not open, look for a page with these tabs in the settings of your account.

    Not yet written: the menu that leads to this page when the address does not open.

2. **Open the menu that adds things**, labelled **Add**, and choose **Add marketplace**.

    <figure markdown="span">
      ![The Add menu of Claude, open, with six entries: Upload plugin, Add custom connector, Create a plugin, Create with Claude, Add marketplace (highlighted) and Manage marketplaces](../assets/claude-code-web/add-menu.jpg)
      <figcaption>The <strong>Add</strong> menu, on the page that lists Connectors and Skills. <strong>Add
      marketplace</strong> is the entry to choose. <strong>Upload plugin</strong> is the other way, and
      <strong>Manage marketplaces</strong> is where you update later. A screenshot of one account on
      2026-12-04; your menu may have other entries.</figcaption>
    </figure>

3. **Say that the plugins come from a repository:** choose **Add from a repository**.

    <figure markdown="span">
      ![The dialog Add marketplace with two choices: Browse Anthropic sources, and Add from a repository, described as Sync a plugin marketplace from a GitHub repository or Git URL](../assets/claude-code-web/add-marketplace-choice.jpg)
      <figcaption>The dialog <strong>Add marketplace</strong>. cartoagent-lite is not among the Anthropic
      sources: choose <strong>Add from a repository</strong>.</figcaption>
    </figure>

4. **Name the repository.** Type `seqscope/cartoagent-lite` into the field **URL** and click **Sync**. Claude
   then copies the plugin from GitHub.

    <figure markdown="span">
      ![The dialog Add marketplace with the field URL holding seqscope/cartoagent-lite, a switch Sync automatically that is off, and the buttons Cancel and Sync](../assets/claude-code-web/add-marketplace-repository.jpg)
      <figcaption>The repository typed into the field <strong>URL</strong>. The switch <strong>Sync
      automatically</strong> is off here; see <a href="#keep-it-up-to-date">Keep it up to date</a>. The notice
      at the top is Anthropic's: add only marketplaces you trust, because their owners can change them
      later.</figcaption>
    </figure>

**To see that it worked,** open **Add** > **Manage marketplaces**. There is a row `cartoagent-lite`, marked
**Synced** (the picture under [Keep it up to date](#keep-it-up-to-date)). The request under
[Check that it works](#check-that-it-works) is the full test.

Not yet written: what the screen shows right after **Sync**, and whether the plugin is then installed at once or
must still be installed or switched on in a list of plugins.

If **Add marketplace** is missing or greyed out, your organization does not let members add marketplaces. Ask an
Owner to allow it, or to add cartoagent-lite for everyone.

### The other way: upload a ZIP

1. **Get the plugin ZIP.** It is not the ZIP of GitHub's green button **Code** > **Download ZIP**: ChatGPT
   refuses that one, and we have not tried it in Claude. Take the file `cartoagent-lite-<version>.zip` from the
   [Releases page](https://github.com/seqscope/cartoagent-lite/releases) of the repository; you need no GitHub
   account for that. If you have a copy of the repository on your computer, you can make the same file with
   `python3 scripts/make_plugin_zip.py ..` after committing your changes: it writes the ZIP into the folder
   above the copy, with the commit in its name.
2. On the page that lists Connectors and Skills, open **Add** and choose **Upload plugin**. Select the ZIP.

The owner says that a ZIP can be uploaded as a plugin, in Claude and in ChatGPT. We did not see the steps: the
pictures above are of the marketplace way.

Not yet written: whether Claude accepts the plugin ZIP. ChatGPT accepted it on 2026-12-05 and refused a ZIP of
the form GitHub makes; in Claude neither was tried.

**If the ZIP is refused:**

- In Claude, add the marketplace instead (above). It needs no ZIP.
- Tell us in an [issue](https://github.com/seqscope/cartoagent-lite/issues) what the product said.

### Keep it up to date

cartoagent-lite changes often. A plugin you added does not follow the repository by itself.

- **Added as a marketplace:** open **Add** > **Manage marketplaces**, open the menu of the row
  `cartoagent-lite` (the three dots), and choose **Check for updates**. The row shows the commit you have
  ("Synced commit"), which you can compare with the newest commit on GitHub.
- The switch **Sync automatically** updates the plugin whenever the repository changes. The owner notes that it
  works only when the GitHub App is connected. The GitHub App is what connects Claude to a GitHub account. You
  do not need it: without it, check for updates by hand after the repository has changed.
- **Uploaded as a ZIP:** take the newest plugin ZIP and upload it again. The name of the file says which
  version it is: `cartoagent-lite-0.2.1-g1a2b3c4.zip` is version 0.2.1, made from the commit that starts with
  `1a2b3c4`. The file `cartoagent-lite/VERSION` inside the ZIP gives the same, with the whole commit and its
  date. Compare the commit with the newest one in the
  [list of commits](https://github.com/seqscope/cartoagent-lite/commits/main). The ZIP on the
  [Releases page](https://github.com/seqscope/cartoagent-lite/releases) is made when a version is released,
  so it can be older than the newest commit; a plugin added as a marketplace takes the newest commit.

<figure markdown="span">
  ![The dialog Manage marketplaces with one row, cartoagent-lite, marked Synced, with a synced commit, and an open menu with Check for updates, a switch Sync automatically that is off, and Remove](../assets/claude-code-web/manage-marketplaces.jpg)
  <figcaption>The dialog <strong>Manage marketplaces</strong>, with the menu of the row cartoagent-lite open.
  <strong>Check for updates</strong> takes the newest state of the repository. <strong>Remove</strong> takes
  the marketplace away and uninstalls its plugin. The picture was cut at its lower edge.</figcaption>
</figure>

Start a new session after an update, so that the session has the new state of the plugin.

## Start a session

1. Open [claude.ai/code](https://claude.ai/code) and start a new session.
2. **Add no repository.** The plugin brings the skills and the scripts with it. In the owner's session the row
   **Add repository…** was left empty.
3. **Keep the environment named Default.** An environment holds the settings of the cloud computer, the
   network access among them. The owner's session shows the environment **Default**, and it read the data.
4. **Install nothing.** The owner did not have to install any package: the Python packages the scripts need
   were there, or the agent installed them without being asked.

<figure markdown="span">
  ![A Claude Code session in the cloud: the request at the top, the agent's progress lines below it, and a panel on the right with Environment: Default, Add repository with none added, the use of the context, and Outputs with three files](../assets/claude-code-web/session-whole-screen.jpg)
  <figcaption>The owner's session of 2026-12-04, after the run, with the view scrolled back to its start. Left:
  the request and the agent's first progress lines ("ran skill 3 times": the skills came from the plugin).
  Right: <strong>Environment: Default</strong>, <strong>Add repository…</strong> with none added, and
  <strong>Outputs</strong> with the three files. The model was Opus 5.5 at medium effort (bottom). Two things
  in the picture are not steps: the line at the top says that the owner had shared this session, and the grey
  text in the message box is a follow-up question that Claude suggests.</figcaption>
</figure>

Why Default is enough, according to the documentation: a new environment starts with the network access
**Limited**, whose list of allowed hosts holds `*.amazonaws.com` (so the data host is covered), GitHub and the
package index.

## Check that it works

In the new session, type:

```text title="Type this"
Use cartoagent-lite. Open the Dataset s3://cartostore/data/batch=2026_05/xenium-geo-public-dataset-collection/xenium-human-kidney-igan-bull2024-20260615-sc/catalog.yaml, tell me which models it has, and whether the genes PTPRC and NPHS2 are on the panel.
```

This uses the skill [find-datasets](../skills/find-datasets.md). It reads the Dataset's
[Catalog](../reference/glossary.md#catalog) and its table of gene counts with Python alone. It draws nothing,
so it is a quick test of the plugin, of Python and of the network.

The known answer: the Dataset has five [models](../reference/glossary.md#model) (`t12-f10`, `t12-f24`,
`t12-f48`, `scres1` and `xeniumranger`). PTPRC is on the panel, with 21,743 molecules. NPHS2 is not. The
agent should tell you the same in its own words.

- If the agent does not know cartoagent-lite, the plugin is not installed for this session: see
  [The agent did not load a skill by itself](../help/troubleshooting.md#the-agent-did-not-load-a-skill-by-itself).
- If the agent says that a file "could not be read" and names a host, see
  [The network is blocked](../help/troubleshooting.md#the-network-is-blocked).

## Ask for an analysis

Type your request in the same session, or in a new one. Name the Dataset by its full address, from `s3://` to
`catalog.yaml`.

- [Your first request](first-request.md) follows one analysis from the request to the files.
- [The examples](../examples/index.md) each start with a request you can paste.
- [How to write a request](../ask/how-to-ask.md) says what a good request holds.

You can close the browser tab while the agent works. The session goes on until the agent has finished the
task, and you find it again at claude.ai/code.

The skills that work in a live CartoScope page need a browser on your own computer. They are not for a cloud
session ([where each skill runs](../skills/index.md)).

## Get your files

At the end of an analysis the agent builds three files without being asked: the
[summary page](../reference/glossary.md#summary-page) (`<name>-summary.html`, the page to read, one file to
open in a web browser), the [record page](../reference/glossary.md#record-page) (`<name>-record.html`, every
step) and the [ZIP of all results](../reference/glossary.md#results-zip) (`<name>-results.zip`).

The panel at the right of the session has a part named **Outputs**. It lists the files the agent handed over.
In the owner's session of 2026-12-04 it listed three: the ZIP, the summary page and the agent's notes
(`notes.md`, which is also inside the ZIP). The owner reports a download button for the summary page and for
the ZIP. If you see no such button beside a file, click the name of the file. Not yet tried: the record page
under **Outputs**. It is also inside the ZIP.

<figure markdown="span">
  ![The lower part of the right panel of a session: the line Compacted 1 hour ago, then Outputs with three files: a results ZIP, a summary HTML and notes.md](../assets/claude-code-web/outputs-panel.jpg)
  <figcaption>The part <strong>Outputs</strong> of the right panel, cut from the picture above. The names are
  shortened on the screen: the first is <code>…-results.zip</code>, the second
  <code>…-summary.html</code>.</figcaption>
</figure>

Download the files as soon as you have them: the cloud computer is not kept for ever. Keep the two pages in
one folder: the summary page links to the record page by its file name.

How large the files are depends on the analysis. A page stays under 20 MB. For an analysis of one or two
Datasets the ZIP was 10 to 90 MB. The benchmark over the whole catalog gave a ZIP of 255 MB, and the owner
downloaded it.

If the agent gave only paths and **Outputs** is empty, ask:

```text title="Type this as a follow-up"
I cannot open those paths: they are on your computer, not on mine. Give me the summary page, the record page and the ZIP as downloads inside this product, and check that the downloads work. If you cannot, say so and tell me the ways out that need my yes. Upload nothing to outside services.
```

## How long it takes

- **A small request takes minutes.** The check request above reads one small file and one table. The worked
  [examples](../examples/index.md) took 2 to 8 minutes each when they were run on a laptop.
- **The benchmark over the whole catalog took 1 hour and 35 minutes**, with the model Opus 5.5 at medium
  effort: a survey of 457 Datasets, 17 more steps and eight figures. The picture above has the line "Compacted
  1 hour ago". Compacting means that Claude replaces the earlier part of the conversation by a summary to make
  room. A long session does this, and the run finished.

## Limits

These are from Anthropic's documentation.

- **Usage.** A cloud session counts toward the usage limits of your plan. There is no separate charge for the
  cloud computer. Several sessions at once use the limits faster.
- **The cloud computer.** About 4 processors, 16 GB of memory and 30 GB of disk, running Linux (Ubuntu 24.04).
  You have no command line on it; the agent runs every command.
- **One command.** The agent waits 2 minutes for a command by default and can ask for up to 10 minutes. A
  command that runs in the background can go on for up to 30 minutes more.
- **A session.** After a few minutes without activity the cloud computer pauses, with its files saved. After a
  longer time without activity the session stops and the computer is taken back. When you open the session
  again, you get the conversation back on a fresh computer; commands that were running are not restored.

**When a run is cut off.** Each finished [step](../reference/glossary.md#step) is kept in its own numbered
folder, so little is lost. Open the same session and type:

```text title="Type this as a follow-up"
The run was cut off. Look into the results folder, tell me which steps are finished, and continue from there. Run again only the step that was cut off.
```

Not yet written: the longest time one session may run, and whether the files under **Outputs** are still
there after the cloud computer was taken back. One session ran for 1 hour and 35 minutes.

## Sharing a session

A session has a share control at its top right. A shared session shows the line "Shared session. Visible to
anyone with the link." Even so, the link opens only for people who are signed in to Claude: it is not a
public web page. To show a result to somebody without a Claude account, send the two pages.

A shared session shows your whole conversation with the agent. Sharing is your own act; the agent never
shares a session, and it uploads nothing unless you ask for that one item.

## If something fails

- [The agent says it cannot reach CartoStore in a plain chat](../help/troubleshooting.md#the-agent-cannot-reach-cartostore-in-a-plain-chat)
- [The agent did not load a skill by itself](../help/troubleshooting.md#the-agent-did-not-load-a-skill-by-itself)
- [The network is blocked](../help/troubleshooting.md#the-network-is-blocked)
- [A Python package is missing](../help/troubleshooting.md#a-python-package-is-missing)
- [The files cannot be downloaded from a cloud session](../help/troubleshooting.md#the-files-cannot-be-downloaded-from-a-cloud-session)
- [A long run is cut off, or the session ended](../help/troubleshooting.md#a-long-run-is-cut-off-or-the-session-ended)

If a step on this page does not match what you see, please open an issue in
[seqscope/cartoagent-lite](https://github.com/seqscope/cartoagent-lite/issues), with the kind of account you
have (Personal, Team or Enterprise), the label on the screen and what you saw in its place.

??? note "Another way, not tried: a session on the repository"
    Anthropic's documentation also describes a session that works on a repository: connect your GitHub account
    at claude.ai/code, choose `seqscope/cartoagent-lite` in the repository selector (or your own fork of it),
    and begin the first request with "Read AGENTS.md in this folder and follow it." The agent then reads the
    skills as files of the repository. We have not tried this way. Use it only if you cannot add a plugin.

## Sources

**Tried by the owner of the repository on 2026-12-04:** adding the marketplace, updating it by hand, a session
with no repository in the environment named Default, no packages to install, the files under **Outputs** and
their download, the time of the benchmark, and that a plain chat and a shared link behave as described.

**Said by the owner, with no steps or pictures:** that a ZIP can be uploaded as a plugin, and that the automatic
sync needs the GitHub App.

**Anthropic's documentation, read on 2026-12-04:**

- [Use Claude Code in the cloud](https://code.claude.com/docs/en/claude-code-on-the-web.md): plans, usage, what
  is restored after a session stopped
- [Get started with Claude Code in the cloud](https://code.claude.com/docs/en/web-quickstart.md): the screens,
  and the session on a repository
- [Configure cloud environments](https://code.claude.com/docs/en/cloud-environments.md): the cloud computer,
  network access and its default list, how long a command may run
- [Install plugins](https://code.claude.com/docs/en/plugins/install.md) and
  [Plugins overview](https://claude.com/docs/plugins/overview): the page of plugins, **Add** > **Add
  marketplace**, and what an Owner controls

The rules on handing over the files are in
[AGENTS.md](https://github.com/seqscope/cartoagent-lite/blob/main/AGENTS.md) and
[docs/presenting_results.md](https://github.com/seqscope/cartoagent-lite/blob/main/docs/presenting_results.md)
of the repository.
