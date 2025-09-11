# JM Article Summarizer — Public Showcase

> Upload a **PDF** or paste a **URL/DOI**, then get a structured, skimmable summary with extracted figures.  
> **This repo is a public showcase (docs + screenshots).** Production source and models remain private.

**Live App:** https://jmsum.com  
**Contact:** jmschulz@med.miami.edu

---

## Overview

**JM Article Summarizer** helps researchers, founders, and clinicians **digest long papers in minutes**. It accepts a PDF or a DOI/URL, attempts to fetch and normalize the content, then generates an **auditable outline**:

- ⚡ **Major Findings** (claims & caveats)  
- 📊 **Major Results** (what actually moved the needle)  
- 🧪 **Experiments** (setup, cohorts, controls, metrics)  
- 💬 **Discussion** (trade‑offs, context vs prior work)  
- ⚠️ **Pitfalls & Next Steps** (limitations, open questions)  
- 🖼️ **Extracted Figures & Tables** (with captions + brief analysis)

The goal is *skeptical utility*: surface what matters, call out common statistical/benchmarking traps, and give you **links + figures** so you can validate quickly.

---

## Why it’s useful

- **Time compression.** Turn a 30‑page paper into a **1‑page brief** you can review in 2–3 minutes.
- **Skeptical by design.** Sections explicitly track **limitations, biases, and missing controls**, encouraging healthy doubt.
- **Figure‑aware.** Pulls **figures/tables** and adds a short **“Figure Analysis”** to anchor claims to visuals.
- **Export‑ready.** One‑click **PDF** export for sharing inside labs, Slack, or Notion.

---

## What it takes in / what it gives back

**Inputs**
- DOI, publisher URL, or PDF upload (single file).  
- Optional figure images (PNG/JPG) if you want to override auto-extraction.

**Outputs**
- Structured summary (web view).  
- **Preview PDF** and **Download PDF** of the summary.  
- Extracted figures/tables with captions + bite‑size analysis.

---

## Example (content style)

Below is a real example theme from an AF3 vs **PRosettaC** benchmarking paper. The system will:

- Call out that **AF3 Complete** can look strong because **accessory proteins inflate DockQ**, and that scores drop when scaffolds are removed.
- Note that **PRosettaC** shows **broader DockQ variability** with **rare high‑scoring outliers**, often aligned with specific crystal systems.
- Recommend **dynamic evaluation** (e.g., **MD frames**) when static alignment looks poor but **transient compatibility** might exist.
- Record **sampling failures** (e.g., **linker search**) and dataset biases (e.g., **VHL‑heavy** benchmarks).

This is the tone throughout: **useful, careful, and transparent** rather than breathless.

---

## Screenshots

**Login (invite-only)**
![Login](assets/jm-sum-login.png)

**Submit (DOI or PDF)**
![Form](assets/jm-sum-form.png)

**Summary Results (cards)**
![Results 1](assets/jm-sum-results.png)
<!-- ![Results 2](assets/jm-sum-results-2.png) -->

**Extracted Figures & Tables**
![Figure 1](assets/jm-sum-fig1.png)
![Figure 8](assets/jm-sum-fig8.png)
![Table 1](assets/jm-sum-table1.png)
![Figure 4](assets/jm-sum-fig4.png)
![Figure 3](assets/jm-sum-fig3.png)
![Figure 5](assets/jm-sum-fig5.png)

---

## How to use (live app)

1. Go to **https://jmsum.com** and sign in (approved users).  
2. Paste a **DOI/URL** *or* upload a **PDF**.  
3. (Optional) Attach **figure images** if the PDF is scanned or tricky.  
4. Click **Summarize** → review the sections, then **Download PDF**.

> **Note:** The system logs runs (for quality control) under internal “JOURNALSUM” jobs.

---

## Accuracy, caveats & healthy skepticism

- The summary is **assistive**, not a substitute for reading methods.  
- Extracted numeric claims are **approximate**; always verify in the source.  
- PDF parsing is brittle for scans or complex layouts—use the **figure override** if needed.  
- We intentionally include **Pitfalls & Next Steps** to document risks, failure cases, and dataset biases.

---

## Security & privacy

- **Data in:** Uploaded PDFs/URLs are used solely to generate your summary.  
- **Data out:** Exported PDFs are served back to you; retention may be time‑limited.  
- **Access:** Login is restricted; rate limits prevent abuse.  
- **Ownership:** You own your uploads and exports; contact us for deletion requests.

---

## Roadmap

- Better **multi‑PDF batch** with cross‑paper comparison.  
- **Citations block** with linkouts to key figures/sections.  
- Optional **team spaces** with shared history + notes.  
- Improved **table extraction** for scanned PDFs.

---

## Contact

Questions, pilots, or enterprise access?  
**jmschulz@med.miami.edu** · **https://jmsum.com**

---

### License

Documentation and images in this showcase are provided under **MIT** (docs only).  
The production system, models, and pipelines are private.
