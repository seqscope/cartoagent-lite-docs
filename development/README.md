# Development files of cartoagent-lite

These files were moved out of the plugin [cartoagent-lite](https://github.com/seqscope/cartoagent-lite) on
2026-12-04, because nothing in the plugin reads them: no skill, no script, no test and not `AGENTS.md`. An agent
on the web downloads the whole plugin repository, so the plugin keeps only what it uses. Nothing was changed in
the files, except for one new row at the end of `PROVENANCE.tsv` that records this move; each file is at the path
it had in the plugin.

They are not part of the guide: the site is built from `guide/` only, and no page links here.

## How to use them

- **The scripts expect a checkout of the plugin.** They import `cartoagent_lite` and read `data/profiles/` and
  other files by paths relative to the checkout. To run one, copy it, and the files it reads, back to the same
  paths of a cartoagent-lite checkout, and run it from there. `scripts/a2_compose.py` also imports
  `scripts/partition_payloads.py`, which is still in the plugin.
- **The profile fragments** under `data/profiles/` belong beside the fragments the plugin still has, in
  `data/profiles/<name>/` of the checkout.
- **The tests of these scripts were deleted**, not moved: `test_a2.py`, `test_factor_vetting.py`,
  `test_factor_review_site.py`, `test_factor_vet_profiles.py` and `test_prose_sweep.py`. The history of the plugin
  repository has them, before the change of 2026-12-04.
- Several studies need capture files or frozen outputs that were never distributed, so they cannot be run again
  from these files alone; the documents are the record.
- Pages of the plugin that name one of these files say that it is kept here.

## Authors

ChangHee Lee wrote most of these files (the first import of cartoagent-lite); Hyun Min Kang wrote or edited the
rest. The tables name the authors of each file, from `git blame` of the plugin repository on 2026-12-04 (for the
two PNG files, from the commits).

## The files


### `PROVENANCE.tsv`

The import record: one row for each piece of code or text that came into cartoagent-lite, with where it came from, how it was changed and when. File headers in the plugin name it ("See PROVENANCE.tsv").

| File | Bytes | Authors |
|---|---:|---|
| `PROVENANCE.tsv` | 337,423 | ChangHee Lee, Hyun Min Kang |

### `data/domain_partition_ssot/`

Labels and checksums of the domain-partition example (public Xenium Prime mouse pup).

| File | Bytes | Authors |
|---|---:|---|
| `data/domain_partition_ssot/final_labels_f48.tsv` | 1,078 | ChangHee Lee |
| `data/domain_partition_ssot/prior_cls_names.tsv` | 563 | ChangHee Lee |
| `data/domain_partition_ssot/release_assets.sha256` | 213 | ChangHee Lee |

### `data/factor_vetting/`

Results of the factor-vetting example: evidence, verdicts, proposed names, two reports and two figures.

| File | Bytes | Authors |
|---|---:|---|
| `data/factor_vetting/REPORT_f48.md` | 26,262 | ChangHee Lee |
| `data/factor_vetting/REPORT_f96.md` | 56,012 | ChangHee Lee |
| `data/factor_vetting/agreement_f192val.tsv` | 3,266 | ChangHee Lee |
| `data/factor_vetting/arms.json` | 3,145 | ChangHee Lee |
| `data/factor_vetting/attractors_t18-f192.tsv` | 1,555 | ChangHee Lee |
| `data/factor_vetting/attractors_t18-f48.tsv` | 389 | ChangHee Lee |
| `data/factor_vetting/attractors_t18-f96.tsv` | 750 | ChangHee Lee |
| `data/factor_vetting/evidence_t18-f192.tsv` | 130,759 | ChangHee Lee |
| `data/factor_vetting/evidence_t18-f48.tsv` | 32,364 | ChangHee Lee |
| `data/factor_vetting/evidence_t18-f96.tsv` | 65,531 | ChangHee Lee |
| `data/factor_vetting/figs/fig_agreement_f192val.png` | 40,150 | ChangHee Lee |
| `data/factor_vetting/figs/fig_xk_validation.png` | 85,764 | ChangHee Lee |
| `data/factor_vetting/proposed_alias_f192val.tsv` | 1,845 | ChangHee Lee |
| `data/factor_vetting/proposed_alias_f48.tsv` | 1,326 | ChangHee Lee |
| `data/factor_vetting/proposed_alias_f96.tsv` | 6,614 | ChangHee Lee |
| `data/factor_vetting/review_state.tsv` | 38 | ChangHee Lee |
| `data/factor_vetting/verdicts_f192.tsv` | 68,872 | ChangHee Lee |
| `data/factor_vetting/verdicts_f192val.tsv` | 35,276 | ChangHee Lee |
| `data/factor_vetting/verdicts_f48.tsv` | 29,361 | ChangHee Lee |
| `data/factor_vetting/verdicts_f96.tsv` | 74,695 | ChangHee Lee |

### `data/factor_vetting_reference/`

Reference tables of the factor-vetting example.

| File | Bytes | Authors |
|---|---:|---|
| `data/factor_vetting_reference/ANNOTATION_REPORT.md` | 57,175 | ChangHee Lee |
| `data/factor_vetting_reference/evidence_bundle.tsv` | 147,259 | ChangHee Lee |
| `data/factor_vetting_reference/organ_minor_factors.tsv` | 16,865 | ChangHee Lee |
| `data/factor_vetting_reference/prior_verdicts_f192.tsv` | 15,637 | ChangHee Lee |
| `data/factor_vetting_reference/program_vs_celltype_verdicts.tsv` | 9,626 | ChangHee Lee |
| `data/factor_vetting_reference/xk_validation_f192.tsv` | 6,836 | ChangHee Lee |

### `data/profiles/mosta_stereoseq/`

The profile fragments of the scripts in `scripts/` here, for the MOSTA Stereo-seq dataset. The other fragments of this profile are still in the plugin.

| File | Bytes | Authors |
|---|---:|---|
| `data/profiles/mosta_stereoseq/a2_compose.json` | 829 | ChangHee Lee |
| `data/profiles/mosta_stereoseq/a2_tree.json` | 847 | ChangHee Lee |
| `data/profiles/mosta_stereoseq/anchor_concordance.json` | 386 | ChangHee Lee |
| `data/profiles/mosta_stereoseq/class_evidence.json` | 1,095 | ChangHee Lee |
| `data/profiles/mosta_stereoseq/factor_evidence.json` | 1,932 | ChangHee Lee |
| `data/profiles/mosta_stereoseq/factor_xk.json` | 1,170 | ChangHee Lee |
| `data/profiles/mosta_stereoseq/subfloor_sweep.json` | 439 | ChangHee Lee |

### `data/profiles/pup_xenium5k/`

The profile fragments of the scripts in `scripts/` here, for the Xenium Prime mouse pup dataset. The other fragments of this profile are still in the plugin.

| File | Bytes | Authors |
|---|---:|---|
| `data/profiles/pup_xenium5k/a2_compose.json` | 1,076 | ChangHee Lee |
| `data/profiles/pup_xenium5k/a2_tree.json` | 1,906 | ChangHee Lee |
| `data/profiles/pup_xenium5k/anchor_concordance.json` | 599 | ChangHee Lee |
| `data/profiles/pup_xenium5k/class_evidence.json` | 1,318 | ChangHee Lee |
| `data/profiles/pup_xenium5k/factor_evidence.json` | 3,181 | ChangHee Lee |
| `data/profiles/pup_xenium5k/factor_probe.json` | 745 | ChangHee Lee |
| `data/profiles/pup_xenium5k/factor_vet_driver.json` | 19,186 | ChangHee Lee |
| `data/profiles/pup_xenium5k/factor_xk.json` | 2,411 | ChangHee Lee |
| `data/profiles/pup_xenium5k/subfloor_sweep.json` | 572 | ChangHee Lee |

### `docs/`

Design notes and records of worked examples.

| File | Bytes | Authors |
|---|---:|---|
| `docs/DESIGN.md` | 26,184 | ChangHee Lee, Hyun Min Kang |
| `docs/domain_partition.md` | 29,775 | ChangHee Lee, Hyun Min Kang |
| `docs/factor_vetting.md` | 24,504 | ChangHee Lee, Hyun Min Kang |
| `docs/gate_audit_1027.tsv` | 383,179 | ChangHee Lee |
| `docs/inference_levels.md` | 5,863 | ChangHee Lee, Hyun Min Kang |
| `docs/mosta_launch.md` | 19,362 | ChangHee Lee |
| `docs/review_charters.md` | 5,066 | ChangHee Lee |
| `docs/review_prose.md` | 7,496 | ChangHee Lee |

### `docs/diagrams/`

The workflow picture that was on the README of the plugin, and the script that draws the README pictures.

| File | Bytes | Authors |
|---|---:|---|
| `docs/diagrams/cartoagent_lite_factor_workflow.svg` | 5,401 | Hyun Min Kang, ChangHee Lee |
| `docs/diagrams/cartoagent_lite_factor_workflow_dark.svg` | 5,401 | Hyun Min Kang, ChangHee Lee |
| `docs/diagrams/generate_readme_diagrams.py` | 7,432 | ChangHee Lee, Hyun Min Kang |
| `docs/diagrams/svg_components.py` | 30,077 | ChangHee Lee |

### `runbooks/`

Procedures that no skill of the plugin names.

| File | Bytes | Authors |
|---|---:|---|
| `runbooks/collaborator_export.md` | 4,082 | ChangHee Lee |
| `runbooks/factor_annotation_stages.md` | 15,673 | ChangHee Lee |
| `runbooks/fig_s8_tools.md` | 5,219 | ChangHee Lee |
| `runbooks/public_dataset_downloads.md` | 4,778 | ChangHee Lee |

### `scripts/`

The scripts of the factor-vetting, domain-partition and Conditional parity examples, and two one-time helpers.

| File | Bytes | Authors |
|---|---:|---|
| `scripts/a2_compose.py` | 13,664 | ChangHee Lee |
| `scripts/a2_tree.py` | 22,129 | ChangHee Lee |
| `scripts/accept_presence_v1.py` | 6,926 | ChangHee Lee |
| `scripts/anchor_concordance.py` | 8,798 | ChangHee Lee |
| `scripts/class_evidence.py` | 9,221 | ChangHee Lee |
| `scripts/compare_roi_annotation.py` | 10,879 | Hyun Min Kang |
| `scripts/factor_evidence.py` | 16,247 | ChangHee Lee |
| `scripts/factor_ingest_prior.py` | 7,265 | ChangHee Lee |
| `scripts/factor_prior_verdicts.py` | 5,700 | ChangHee Lee |
| `scripts/factor_probe.py` | 20,499 | ChangHee Lee |
| `scripts/factor_review_site.py` | 38,267 | ChangHee Lee |
| `scripts/factor_vet_driver.py` | 30,246 | ChangHee Lee |
| `scripts/factor_vet_figs.py` | 8,433 | ChangHee Lee |
| `scripts/factor_xk.py` | 12,189 | ChangHee Lee |
| `scripts/make_tile_fixture.py` | 3,454 | Hyun Min Kang |
| `scripts/parity_conditional.py` | 23,881 | ChangHee Lee, Hyun Min Kang |
| `scripts/prose_sweep.py` | 12,223 | ChangHee Lee |
| `scripts/render_class.py` | 4,002 | ChangHee Lee |
| `scripts/subfloor_sweep.py` | 6,642 | ChangHee Lee |

### `tests/fixtures/`

The scripts that once wrote test fixtures of the plugin. The fixtures themselves are in the plugin; no test runs these scripts.

| File | Bytes | Authors |
|---|---:|---|
| `tests/fixtures/bookmark/make_fixture.py` | 8,085 | Hyun Min Kang |
| `tests/fixtures/cartostore/make_fixture.py` | 13,125 | Hyun Min Kang |
| `tests/fixtures/dotplot/make_fixture.py` | 5,950 | Hyun Min Kang |

84 files, 2,161,658 bytes.
