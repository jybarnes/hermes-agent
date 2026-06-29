# License Audit — copyleft (AGPL/GPL/LGPL) dependencies vs MIT

> Status: findings for review. This project is licensed **MIT**; the audit
> below flags third-party packages whose licenses may conflict with that.

## Summary

The project is licensed **MIT**, but this audit found **copyleft (AGPL/GPL/LGPL)
packages** that are installed at runtime by bundled/optional skills. These are
**not** declared in `pyproject.toml` / `uv.lock`, so a standard lockfile-based
audit misses them — they are installed on demand via `pip install` calls inside
skill scripts and docs.

Most important finding: **`pymupdf` (AGPL-3.0)** is the *default* PDF-extraction
path of the `ocr-and-documents` skill and is imported in-process, so serving
this agent as a network service can trigger AGPL source-disclosure obligations.

## Scope of the audit

- **Declared deps** (`pyproject.toml` + `uv.lock`, 232 packages) — verified
  against PyPI / upstream LICENSE files. **Clean of AGPL/GPL.** Only
  weak-copyleft present: LGPL-3.0 (`edge-tts`, `python-telegram-bot`) and
  MPL-2.0 (`certifi`, `pathspec`, `mautrix`, `tqdm`) — all optional extras and
  non-infecting in normal use.
- **Skill / plugin runtime installs** (218 candidate packages extracted from
  `pip install` lines across `skills/`, `optional-skills/`, `plugins/`) — this
  is where the copyleft sits, detailed below.

## In-process imports — real propagation risk

These are imported directly, so bundling/redistributing or offering the agent as
a service can extend their license obligations to the combined work.

| Package | License | Skill | Note |
|---|---|---|---|
| `pymupdf` | **AGPL-3.0** / Artifex commercial | `productivity/ocr-and-documents` | **default PDF path** |
| `pymupdf4llm` | **AGPL-3.0** / Artifex commercial | same | `--markdown` |
| `marker-pdf` | **GPL-3.0+** | same | OCR alternative |
| `krippendorff` | **GPL-3.0+** | `research/research-paper-writing` | reliability stats |
| `num2words` | **LGPL** | `optional-skills/mlops/training/axolotl` | opt-in |
| `unsloth-zoo` | **LGPL-3.0+** | `optional-skills/mlops/training/unsloth` | opt-in |

## Separate-process / self-hosted server or CLI — no propagation to this repo

Run as separate programs that this repo only calls via API/CLI, so their
copyleft does **not** infect the MIT codebase (unless their own source is
modified and redistributed).

| Package | License | Location | Form |
|---|---|---|---|
| `searxng` | **AGPL-3.0** | `optional-skills/research/searxng-search` | self-hosted metasearch server |
| `openviking` | **AGPL-3.0** | `plugins/memory/openviking` | separate `openviking-server` |
| `comfy-cli` / ComfyUI | **GPL-3.0** | `skills/creative/comfyui` | separate app/CLI |

## Cleared / harmless

- `nano-pdf` — **MIT** (`productivity/nano-pdf`), a clean permissive alternative
  to PyMuPDF.
- Remaining skill installs (transformers, diffusers, axolotl, torchao, chromadb,
  faiss, qdrant-client, etc.) — predominantly Apache-2.0 / MIT / BSD.
- `consult` flagged by the scanner was a false positive (prose, not an actual
  install).

## Recommended actions

1. **`ocr-and-documents` skill**: replace the in-process AGPL/GPL extractors with
   permissive alternatives — `pypdfium2` (BSD-3/Apache), `pypdf` (BSD),
   `pdfminer.six` (MIT), or the already-present **`nano-pdf` (MIT)**. Covers most
   text/basic extraction needs.
2. If AGPL/GPL skills are kept, add an explicit notice in their docs that
   enabling the skill installs AGPL/GPL packages and that distribution/SaaS use
   carries those obligations.
3. Consider adding a `THIRD_PARTY_LICENSES.md` covering both declared deps and
   skill-installed packages, and a CI check that flags new copyleft
   `pip install` lines in skills.

## Methodology

Licenses were resolved from the PyPI JSON API (`license_expression` → trove
classifiers → `license` field) and, for packages with no metadata, verified
directly against upstream `LICENSE` files (e.g. `azure-core` MIT,
`mistralai` / `fal-client` / `agent-client-protocol` Apache-2.0). Skill installs
were extracted by parsing all `pip install` / `uv pip install` invocations under
`skills/`, `optional-skills/`, and `plugins/`.
