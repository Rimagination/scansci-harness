<p align="center">
  <img src="assets/scansci-harness-mark.svg" alt="ScanSci Harness logo" width="88" height="88">
</p>

<div align="center">

<h1 align="center">ScanSci Harness</h1>

[简体中文](./README.md) · **English**

<p align="center">
  <img alt="Windows desktop" src="https://img.shields.io/badge/Windows-desktop-087f70?style=flat-square">
  <img alt="Powered by Pi" src="https://img.shields.io/badge/Agent-Pi-078ba9?style=flat-square">
  <img alt="Evidence first" src="https://img.shields.io/badge/Research-evidence--first-0b1b3a?style=flat-square">
</p>

**Check a literature review against the original papers.** ScanSci Harness is a Windows research workspace. Find papers, retrieve authorized full text, search a local library at sentence level and inspect cited passages in context. Pi coordinates tools, models and skills for research tasks.

[Screenshot](#workspace-preview) · [Quick start](#quick-start) · [Capabilities](#capabilities) · [Downloads](https://github.com/Rimagination/scansci-harness/releases)

</div>

## Workspace preview

<img src="assets/scansci-pi-home.png" alt="ScanSci Harness home screen and research tasks" width="100%">

Start with a research task and a local collection. Check a claim against its source passage before citing it.

## Quick start

### Windows package

Check [GitHub Releases](https://github.com/Rimagination/scansci-harness/releases) for an available test package and verify its published SHA-256 before installing. Invited beta builds may be unsigned. Windows may display an unknown publisher or SmartScreen warning.

The default public `core` package includes chat, a knowledge base, documents, presentations, skills and MCP. Install local AI components and model weights separately as needed. Confirm that your material can be processed by the provider before using an online model, MinerU cloud parsing or external synchronization.

### Check a single paper first

Import a text-based PDF and configure an available model provider. Once parsing and indexing are complete, ask the following question.

```text
Use only this paper. Find the sentences describing the study population
and sample size. Quote them and give their locations. Mark missing details as unknown.
```

Follow the highlighted passages back to the paper. Verify numbers, units and qualifications. For image-only PDFs, check OCR and parsing before relying on citations.

## Examples

### Compare definitions

```text
Compare how these three studies define drought. Quote the relevant passage
from each paper, cite its source and explain which measures cannot be pooled.
```

### Prepare a journal club talk

```text
Outline a talk from the selected papers. Cite one passage for each main claim.
Separate disagreements and evidence gaps. Wait for my review before creating the PPTX.
```

## Capabilities

### Literature discovery and import

- More than 30 provider presets include OpenAI, DeepSeek, Zhipu and SiliconFlow.
- Agent Reach provides 12 read-only internet routes, including web pages, RSS, GitHub, Bilibili, V2EX and YouTube. Some pages require an authorized browser session.
- Import 22 formats, including PDF, DOCX, PPTX, EPUB and HTML. Zotero and Notion integrations can synchronize external libraries locally.

### Evidence search and review

- Retrieve individual sentences with sources and location information. Check references across multi-section reviews.
- Combine sqlite-vec embeddings and lexical retrieval with rank fusion. Local embedding options include BGE-M3 and GTE.
- The model catalog marks GPU requirements. Settings show CUDA availability and setup guidance.
- Inspect the original passage before drawing a conclusion. Search and citation checks can miss evidence.

### Document parsing

Optional MinerU cloud parsing handles formulas, tables and multi-column PDFs. Depending on setup, other routes include Docling, MarkItDown and pypdf. OCR options include local Tesseract, Windows OCR, Paddle and DeepSeek OCR, including support for mixed Chinese and English text.

### Deliverables

Create editable PPTX files from PDF or DOCX using six academic template options. Office tools support DOCX, XLSX and PPTX with formulas, styling and structural checks. LaTeX output can be compiled and checked with TeX Live or Tectonic.

### Desktop and local models

The Windows desktop supports narrow layouts from 800 px, light and dark modes, system themes, scaling and custom accents. The recommended `local-transformers` component supports local Qwen3-ASR transcription, MiniCPM-V 4.6 image understanding, semantic search and reranking. Ollama is an optional external connection.

### Permissions

By default, the agent has a research tool allowlist. Shell and file modification tools are disabled. API keys are stored in Windows Credential Manager by default. Provider-specific environment variables take precedence and are not overwritten in settings. Tasks support pausing and resuming from checkpoints.

## Updates and source setup

Blockmap updates require a verified cached version and server support for HTTP range requests. Otherwise the updater falls back to a complete ZIP verified by SHA-256. Updates to the main application do not force a fresh download of `local-transformers`.

### Run from source

Install the desktop dependencies from the repository, then choose a browser preview or a desktop window.

```powershell
# Core dependencies and desktop window
python -m pip install -e ".[desktop]"

# Browser preview
python scripts/scansci_preview_entry.py `
  --workspace workspace.sqlite `
  --evidence-db html-papers/evidence.sqlite `
  --host 127.0.0.1 --port 8781

# Desktop window
python scripts/scansci_desktop_entry.py
```

| Optional dependency | Purpose |
| --- | --- |
| `[desktop]` | Desktop window with pywebview |
| `[local-gpu]` | Local GPU embeddings and reranking |
| `[rerank]` | Cross-encoder reranking |
| `[enhanced-document]` | Docling document parsing |

```powershell
# Install these optional groups together
python -m pip install -e ".[desktop,local-gpu,rerank,enhanced-document]"
```

## Windows packaging

This `full` profile is for internal support or offline delivery. Public distribution defaults to `core`. See [desktop packaging](docs/desktop-packaging.zh.md).

```powershell
powershell -ExecutionPolicy Bypass -File scripts/build_desktop.ps1 `
  -Mode onedir -PackageProfile full -Name ScanSci
```

Formal releases use `scripts/release_gate.ps1` for targeted, source and executable checks. Review the [release workflow](docs/release-workflow.zh.md) before packaging.

## Development

Follow [`AGENTS.md`](AGENTS.md). Begin with targeted checks for the affected area. Inspect runtime capabilities with the following command.

```powershell
scansci doctor capabilities --root . --json
```

Run the full suite only with explicit authorization for the current task.

```powershell
$env:PYTHONPATH = "src"
python -m pytest -q
```

## Architecture

- **Pi sidecar** handles model sessions, tool selection, streaming, cancellation, recovery and context compression.
- **ScanSci Core** manages projects, evidence, task state, citation checks and artifacts.
- **Transport** shares retries, SSE handling and error normalization across Chat Completions, Responses and Anthropic protocols.
- **Optional integrations** include PydanticAI, OpenAI Agents SDK and LangGraph.
- **Managed components** include Node.js and Tectonic.

Start with the [agent handoff guide](docs/agent-startup.zh.md). The `docs/` directory includes architecture, evidence retrieval, PaperQA2 comparisons and known errors.

## About the author

<p align="center">
  <a href="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp"><img src="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp" width="800" alt="Contact card for 川柏同学 with GitHub handle Rimagination and a WeChat QR code. Open the full-size image."></a>
</p>

## Star History

<p align="center">
  <a href="https://www.star-history.com/?repos=Rimagination%2Fscansci-harness&amp;type=date&amp;legend=top-left">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Rimagination%2Fscansci-harness&amp;type=date&amp;legend=top-left&amp;theme=dark">
      <img src="https://api.star-history.com/svg?repos=Rimagination%2Fscansci-harness&amp;type=date&amp;legend=top-left&amp;theme=light" width="720" alt="GitHub star history for Rimagination/scansci-harness">
    </picture>
  </a>
</p>

[Open the interactive Star History chart](https://www.star-history.com/?repos=Rimagination%2Fscansci-harness&type=date&legend=top-left)
