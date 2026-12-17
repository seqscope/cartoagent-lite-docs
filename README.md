# cartoagent-lite-docs

The user guide of [cartoagent-lite](https://github.com/seqscope/cartoagent-lite), for people who use it through a
coding agent. It is a [MkDocs](https://www.mkdocs.org/) site with the Material theme, served at
https://seqscope.github.io/cartoagent-lite-docs/.

The guide lives here, apart from the plugin, so that the plugin stays small: an agent on the web downloads the
whole plugin repository, and it does not need these pages or their pictures.

## What is where

| Path | What it holds |
|---|---|
| `mkdocs.yml` | The settings of the site and its navigation. |
| `guide/` | The pages. `guide/assets/<page name>/` holds the pictures of a page. |
| `guide/hooks/skill_pages.py` | Makes one page per skill at build time, from `skills/<name>/SKILL.md` of cartoagent-lite. |
| `guide/stylesheets/` | The style of the site. |
| `tests/test_guide.py` | Checks the pages without mkdocs and without the network. |
| `requirements.txt` | What the build and the test need. |
| `development/` | Records and scripts of the development of cartoagent-lite that the plugin does not read, moved out of it on 2026-12-04. Not part of the site. `development/README.md` lists them. |

## The cartoagent-lite checkout

The skill pages are made from a checkout of cartoagent-lite on your computer. One setting says which: the
environment variable `CARTOAGENT_LITE`, the folder of that checkout. When it is not set, the build reads
`../cartoagent-lite`, a folder next to this repository:

```bash
git clone https://github.com/seqscope/cartoagent-lite.git ../cartoagent-lite
```

When the folder is missing or has no `skills/` folder, the build stops with one sentence that names the
variable. Every build prints one line with the folder the skill pages came from, and for a git checkout its
commit and date. Build from the state of the plugin you mean to describe, usually its `main`.

## Build and preview

```bash
python3 -m pip install -r requirements.txt
mkdocs serve                    # http://127.0.0.1:8000, built again when a page or a skill changes
```

Before you hand a change over, build once with every warning treated as an error, and run the test:

```bash
mkdocs build --strict           # the site goes to site/, which git ignores
python3 tests/test_guide.py
```

With the checkout elsewhere, put the setting in front of each command:
`CARTOAGENT_LITE=/path/to/cartoagent-lite mkdocs build --strict`.

## Put the site on the web

The owner of the repository does this; an agent never does it without being asked, because it publishes the
site. From a clean checkout of `main`, with the cartoagent-lite checkout at the state to describe:

```bash
uvx --with-requirements requirements.txt mkdocs gh-deploy
```

`gh-deploy` builds the site and pushes it to the branch `gh-pages` of this repository; GitHub Pages serves that
branch. In the settings of the repository on GitHub, Pages must be set to "Deploy from a branch", `gh-pages`.

## Pictures

- A picture is a real result of cartoagent-lite, or on a setup page a screenshot of the product. It shows
  nothing private: no account name, no session link, no text of an unrelated page.
- It is a JPG of at most 1600 pixels in width and 350 kB, kept in `guide/assets/<page name>/`, and a page shows
  it. `tests/test_guide.py` checks all of this.
- No caption is drawn into the picture. The page gives it alt text and a caption under it
  (`guide/reference/for-developers.md`, *How the pages are written*).

`downloads/` is git-ignored. It holds large files for the owner to host somewhere else, such as the summary page,
the record page and the compact ZIP of a real run. No page links to them until they have an address.

## Licence

MIT, the same licence and authors as cartoagent-lite (`LICENSE`).
