# When something goes wrong

Each section below is one problem: what you see, why it happens, and what to do. When the agent stops with a
message, it should tell you the message and what it needs from you. It should not work around a problem in a way
you did not ask for.

Your tool for most of these problems is the agent itself, so most sections have a request to paste. Questions
that are not problems (your own data, how long a request takes, cost, licence) are on
[Common questions](common-questions.md).

## The agent cannot reach CartoStore in a plain chat

**What you see.** You typed a request in a Claude chat (claude.ai, without Claude Code) or in ChatGPT in
**Chat** mode. The agent says that it cannot reach CartoStore, that the host `cartostore.s3.amazonaws.com` is
not allowed, or that it has no cartoagent-lite. Or it answers from its own knowledge and reads no data.

**Why.** Every Dataset is read over the network, from the host `cartostore.s3.amazonaws.com`. The owner of
the repository found on 2026-12-04 that cartoagent-lite does not work in a Claude chat, because of the default
limits on the network access of a chat, and that in ChatGPT it works only in Work mode. We know of no setting
that makes a chat work, and we did not look for one.

**What to do.** Move to the place where it works, and install the plugin there once:

- Claude: a session of Claude Code in the cloud, at claude.ai/code:
  [On the web: Claude Code](../start/claude-code-web.md).
- ChatGPT: switch from **Chat** to **Work**: [On the web: ChatGPT](../start/chatgpt-web.md).

Google Gemini and Antigravity in a web browser have no way to import a plugin yet
([other agents](../start/other-agents.md)).

## The network is blocked

**What you see.** The agent stops and says that a file "could not be read" and names a host. Two messages that a
script prints:

```text
https://cartostore.s3.amazonaws.com/.../catalog.yaml could not be read (...): check the address; if it is right, the network settings of this session must allow cartostore.s3.amazonaws.com.
```

```text
The CartoStore index (https://cartostore.s3.amazonaws.com/metadb/datasets.parquet) could not be read (...): allow the host cartostore.s3.amazonaws.com, or give the Dataset's s3:// address.
```

The part in brackets is the reason, for example a refused connection or `HTTP 404`.

**Why.** Your tool, your session or your network does not let commands reach the host. The scripts read the data
from `cartostore.s3.amazonaws.com`; to download punkst they also need `github.com` and
`release-assets.githubusercontent.com`. An `HTTP 404` instead means the address is wrong: check every character of
the `s3://` address.

**What to do.**

- Ask the agent what was refused:

    ```text title="Type this as a follow-up"
    Tell me which host was refused and the exact message. Then tell me which setting of this tool I must change so that commands can reach it. Do not work around it.
    ```

- Allow the host the message names. The hosts are:

    | Host | What for |
    |---|---|
    | `cartostore.s3.amazonaws.com` | the data |
    | `github.com`, `release-assets.githubusercontent.com` | the download of punkst |
    | `pypi.org` | the install of Python packages, where the session installs them |

- On the web, first check where you are. In a plain chat, move to the place where it works:
  [the section above](#the-agent-cannot-reach-cartostore-in-a-plain-chat). In Claude Code on the web, the
  owner's session in the environment named **Default** reached the data (2026-12-04), so with the plugin you
  should not need to set anything. If a host is refused all the same, this is where the
  setting is, according to the documentation of each product:

    | Where you run | Where to allow a host |
    |---|---|
    | Claude Code on the web | The gear beside the environment's name in the right panel of the session, or the environment selector under the message box; then the row **Network access**. At **Limited**, type the host on a line of its own under **Allowed domains**; or choose **Full**. A running session follows the new setting within about a minute. |
    | ChatGPT, Work mode | **Settings** > **Data controls** > **Work network access** > **Allow public internet access**. The documentation gives no way to add single hosts there. |
    | ChatGPT, a Codex Cloud environment (the other way, on a repository) | **Settings** > **Codex Cloud** > **Environments**, edit your environment. Turn on **Enable all public internet access**, or allow package managers and type the host under **Additional allowed domains**. Then **Republish** and start a new task. |

    In a ChatGPT Business or Enterprise workspace an administrator can limit network access, and your own
    setting does not override that. In Claude Code on the web, an environment shared by your organization can
    only be changed by an Owner; your own environments are yours to set.

- Not yet written: where Claude Code in a terminal and Antigravity set which hosts a command may reach.
- When only the index cannot be read, give the Dataset by its full `s3://` address: a Dataset opened by its
  address needs no index.

## A Python package is missing

**What you see.** The agent shows a message like this one, from the script that draws maps:

```text
Drawing maps needs the Python packages numpy, pandas and matplotlib, and pandas, matplotlib cannot be imported here. Install them with: python3 -m pip install numpy pandas matplotlib
```

**Why.** Most scripts need numpy, scipy, pandas and matplotlib. A script says which package it cannot import.

**What to do.** Install the four packages for the Python that runs the scripts:

```bash
python3 -m pip install numpy scipy pandas matplotlib
```

You can also ask the agent to do it:

```text title="Type this as a follow-up"
Install the Python packages numpy, scipy, pandas and matplotlib for the Python that runs the cartoagent-lite scripts, then run the step again.
```

**In a session on the web** you should not see this. With the plugin installed, the owner of the repository
did not have to install any package, in Claude Code on the web and in ChatGPT in Work mode (2026-12-04). If
you see the message all the same, the packages are missing on the cloud computer, not on yours, and you cannot
type the command there yourself. Ask the agent to install them, with the request above. An install made
during a session lasts for that session. Please also tell us in an
[issue](https://github.com/seqscope/cartoagent-lite/issues) which product and which kind of account it was.

## The system Python is too old

**What you see.** The agent says that `python3 --version` is older than 3.11. Or a script fails although the
packages are installed.

**Why.** The scripts are run with Python 3.11 or newer. Some computers have an older Python under the name
`python3`; on one Mac we checked, the built-in `python3` was 3.9.6. With that Python, the map script stopped with
the message about missing packages above, not with a message about the version.

**What to do.**

- Ask the agent which Python versions the computer has, and to run the scripts with one that is 3.11 or newer.
  Install the packages for that same Python:

    ```text title="Type this as a follow-up"
    Find a Python 3.11 or newer on this computer and tell me which ones you found. Use it for the cartoagent-lite scripts from now on, and tell me which of numpy, scipy, pandas and matplotlib it lacks.
    ```

- If there is none, install Python 3.11 or newer. Not yet written: how to do that on each system.

## punkst cannot be downloaded or run

**What you see.** A script that draws a map or runs a test stops with one sentence, for example:

```text
Reading the molecules of a Dataset needs punkst, and none was found; the punkst release v0.1.6 has no build for ... Install punkst and set CARTOAGENT_PUNKST to it.
```

Other sentences say that the downloaded punkst does not run on this computer, that it needs a newer glibc, or that
the punkst found is too old.

**Why.** [punkst](../reference/glossary.md#punkst) is the one program outside Python that the scripts may need.
A script looks for it on the computer first, and otherwise downloads the release build for this computer. The
download fails when:

- the hosts `github.com` or `release-assets.githubusercontent.com` are blocked;
- the release has no build for this computer. There are builds for Linux x86_64 (glibc 2.17 or newer) and for
  macOS (arm64 and x86_64). There is none for Windows, and none for a Linux without glibc (such as Alpine);
- a proxy stands between you and GitHub and its certificates are not known.

**What to do.**

- Ask the agent for the sentence and what it means here:

    ```text title="Type this as a follow-up"
    Show me the exact sentence the script printed about punkst, and tell me which of these it is: the download was blocked, there is no build for this computer, or the punkst that was found is too old.
    ```

- Allow the two hosts (section [The network is blocked](#the-network-is-blocked)).
- Behind a proxy, set `SSL_CERT_FILE` or `CURL_CA_BUNDLE` to the certificate bundle of the proxy.
- On Windows, or where there is no build, install punkst yourself from
  [its repository](https://github.com/Yichen-Si/punkst) and set the variable `CARTOAGENT_PUNKST` to the program.
  Not yet written: the steps to build punkst.
- Where no punkst can run, the scripts that only count the molecules of regions read them with Python instead, and
  say so. The scripts that draw maps or run tests stop.

The [README](https://github.com/seqscope/cartoagent-lite/blob/main/README.md#punkst) has the details, with the
order in which a script looks for punkst.

## A read times out

**What you see.** A step stops after a long wait, with a message that a read timed out or failed.

**Why.** Every read goes over the internet. A slow connection or a busy server can make one read too slow.

**What to do.**

- Ask the agent to run the step again:

    ```text title="Type this as a follow-up"
    Run the step that failed once more, with nothing changed, and tell me the message if it fails again.
    ```

    A run that fails is not a step: the next run gets the same number. Files a
  failed run had written are kept apart in a folder named `failed-<number>-<name>/`; they are not results.
- A survey of the whole catalog reads many files. Its script waits 60 seconds per read by default; you can ask for
  a longer wait. See the skill [catalog-survey](../skills/catalog-survey.md).

## A long run is cut off, or the session ended

**What you see.** A command stops before it is done, the agent stops in the middle of an analysis, or you come
back and the session is no longer running.

**Why.** Each product limits how long things run, and a usage limit can stop the agent.

| Where you run | What the documentation says |
|---|---|
| Claude Code on the web | The agent waits 2 minutes for a command by default and can ask for up to 10; a command in the background can go on for up to 30 minutes more. The cloud computer pauses after a few minutes without activity, with its files saved. After a longer time the session stops and the computer is taken back; when you open the session again, the conversation is restored on a fresh computer, and running commands are not. |
| ChatGPT (Work mode) | A usage limit over five hours and one over a week may apply; **Settings** > **Usage** shows what is left. |

A long run can go through: one session of Claude Code on the web ran for 1 hour and 35 minutes and finished
([the whole-catalog benchmark](../examples/catalog-benchmark.md#how-long-it-took)). The picture of that
session has the line "Compacted 1 hour ago": the earlier part of the conversation was replaced by a summary to
make room. That does not end a session.

Not yet written: the longest time a session may run in either product, how long one command may run in
ChatGPT, and whether the files of a Claude Code session on the web are still there after its computer was
taken back.

**What to do.**

- Open the same session or task again, if you can, and ask the agent to continue from the results folder.
  Each finished step is kept in its own numbered folder, so you lose at most the step that was cut off.

    ```text title="Type this as a follow-up"
    The run was cut off. Look into the results folder, tell me which steps are finished, and continue from there. Run again only the step that was cut off.
    ```

- If the results folder is gone, the steps must be run again. The punkst that was downloaded before is used
  again only while the working folder is still there.
- If a usage limit stopped the agent, wait for the reset and then ask it to continue in the same way.
- On the web, download the files as soon as a result matters to you.
- Some work is for a server, not for a chat: the full tissue-domain map takes hours per Sample. See the third table
  on the [skills page](../skills/index.md).

## The files cannot be downloaded from a cloud session

**What you see.** The agent gives paths, but you cannot open them: they are on the cloud computer, not on
yours. Or it gives a download link, and the link does not work.

**Why.** The agent is told to give the files in the product's own private way and to give only a link the
product returned. Both products have such a way, as the owner of the repository saw on 2026-12-04:

| Where you run | How the files are offered |
|---|---|
| Claude Code on the web | The panel at the right of the session lists them under **Outputs**. The owner reports a download button for the summary page and for the ZIP, and downloaded a ZIP of 255 MB. |
| ChatGPT (Work mode) | Each file comes with a download button. Sometimes ChatGPT failed to give a link that works. |

**What to do.**

- In Claude Code on the web, look at **Outputs** in the panel at the right of the session first.
- If there is no download, or the link does not work, ask again for the files. The owner did not say what
  helped when a link of ChatGPT failed, and we have not tried this request there:

    ```text title="Type this as a follow-up"
    I cannot open those paths or links from my computer. Give me the summary page, the record page and the ZIP again as downloads inside this product, and check that the downloads work. Build nothing again. If you cannot, say so and tell me the ways out that need my yes. Upload nothing to outside services.
    ```

- If only the ZIP fails, ask for the summary page and the record page first. The summary page holds the
  figures of the findings, and the record page the other figures of the steps. A page stays under 20 MB; the ZIP
  of the whole-catalog run was 255 MB.
- A way out other than a download (a branch, a pull request, a hosted page) needs your yes. The agent does
  nothing of the kind by itself.
- Download at once: the cloud computer is not kept for ever.

The setup pages say more: [Claude Code on the web](../start/claude-code-web.md#get-your-files),
[ChatGPT](../start/chatgpt-web.md#get-your-files).

## A skill needs your browser

**What you see.** The agent says it cannot do the request in this session, because it needs your browser with
CartoScope open.

**Why.** Five skills work in a live [CartoScope](../reference/glossary.md#cartoscope) page: they get the
[ROIs](../reference/glossary.md#roi) you drew out of CartoScope, put ROIs in, rename or delete them, read what an
ROI is made of, turn each polygon you draw into a numbered ROI, upload Xenium Ranger cell outlines as ROIs, or
upload and download a Bookmark. They need a browser on your own computer, driven by Playwright (an MCP server) or
by Claude in Chrome. A cloud session or a chat sandbox has no browser of yours.

**What to do.**

- Run the request on your own computer, with CartoScope open in your browser. Sign in yourself: the agent never
  signs in for you, and it never types or reads a password.
- Before it uploads, renames or deletes ROIs, or saves a Bookmark online, the agent lists what will change and
  waits for your yes.
- Much of the work needs no browser. A Bookmark file can be written and checked without one, and the analyses read
  the data directly. The [skills page](../skills/index.md) says where each skill runs.
- Not yet written: how to connect Playwright or Claude in Chrome to your agent.

## The agent did not load a skill by itself

**What you see.** The agent answers from its own knowledge, writes plotting code of its own, or does not seem to
know the skill that does what you asked.

**Why.** Each skill starts with a short description of the requests it is for. Not every tool loads a skill by
itself, and a vague request may not match any description.

**What to do.**

- Ask which skills it has. In Codex and in the Antigravity CLI, `/skills` lists them; in any tool you can ask:

    ```text title="Type this"
    Which cartoagent-lite skills do you have?
    ```

    There are 23. When fewer or none appear, check the setup page of your tool.

- On the web the skills come from the plugin. If the agent has none, check three things: that you are in
  Claude Code in the cloud or in ChatGPT in Work mode, not in
  [a plain chat](#the-agent-cannot-reach-cartostore-in-a-plain-chat); that the plugin is installed
  ([Claude Code](../start/claude-code-web.md#install-the-plugin-once),
  [ChatGPT](../start/chatgpt-web.md#install-the-plugin-once)); and that the session was started after you
  installed it. On a Team, Business or Enterprise account, an owner or administrator may have to allow the
  plugin first.

- In a session that works on a copy of the repository and has no plugin, begin with "Read AGENTS.md in this
  folder and follow it."

- Name the skill in your request, and ask the agent to read it first:

    ```text title="Type this"
    Read the cartoagent-lite skill find-datasets before you start, and follow it.
    ```

    The [skills page](../skills/index.md) says which skill does what.

- If Codex lists every skill twice, two ways of setup are in use at once. Keep one
  ([In a terminal: Codex](../start/chatgpt.md)).

## The agent applied a default you did not want

**What you see.** The result leaves out something you wanted, or uses a setting you would not have chosen: one
Dataset per technology where you wanted several sections, a field size, a model.

**Why.** Where your request says nothing, a skill fills the gap with a [default](../reference/glossary.md#default).
Your request always comes first: a default never removes or changes what you asked for. The agent should say which
defaults it applies before the work starts, and the [Rules applied](../reference/glossary.md#rules-applied) list
on the record page marks each rule as your request, a default, or a rule that is always kept.

**What to do.**

- Say what you want in plain words, and ask the agent to run the affected step again. For example, "show all
  three sections side by side" or "use the model t12-f48".
- Check the list "Rules applied" afterwards: your rule should now be marked as your request.
- A rule marked "always kept" is not a default. It keeps a comparison sound (for example, the same genes on every
  panel), and the agent will not drop it.
- If the agent kept a default although you stated another, that is a fault; please report it in an issue of
  [seqscope/cartoagent-lite](https://github.com/seqscope/cartoagent-lite/issues).

[Your request comes first](../ask/rules-and-defaults.md) explains defaults and how to state your own rule.

## Still stuck

Open an issue in [seqscope/cartoagent-lite](https://github.com/seqscope/cartoagent-lite/issues). Give the tool
you use, what you typed, and the message the agent showed. Do not include a password or a key.
