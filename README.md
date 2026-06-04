# HydroAgent

> A PaperQA-style AI research assistant for hydrogeology. Reads a corpus of scientific PDFs and answers technical questions with rigorous, page-level citations.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/)
![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)
![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)

---

## What it does

HydroAgent ingests hydrogeology PDFs (peer-reviewed papers, BGS reports, regulatory guidance, theses) into a local vector database, then answers natural-language research questions over that corpus. Every claim in the output is grounded in retrieved evidence with inline citations of the form `[filename.pdf, p.X]`. When the corpus doesn't contain relevant information, the agent refuses to answer rather than hallucinate.

The architecture follows the [PaperQA](https://github.com/Future-House/paper-qa) pattern pioneered by [FutureHouse](https://futurehouse.org): retrieve broadly, filter for relevance with a small fast model, then synthesise with a stronger model from the filtered evidence. This two-pass design produces meaningfully more rigorous answers than naive retrieval-augmented generation.

---

## Why this exists

Hydrogeologists — in academia and consultancy alike — spend significant time chasing references across fragmented sources: peer-reviewed journals, BGS technical reports, Environment Agency and SEPA guidance, consultancy reports, and grey literature. An assistant that synthesises across that corpus with strict citation discipline is a genuine productivity win.

The same retrieval-and-synthesis scaffolding extends naturally to:

- Borehole log interpretation
- Conceptual hydrogeological model drafting
- MODFLOW input generation via FloPy
- Regulatory report drafting (EA/SEPA permit applications, hydrogeological impact assessments)

This v1 is the foundation. The roadmap below sketches where it goes.

---

## Example output

A real question to the agent over a 4-PDF corpus on the Lagos coastal aquifer system (PhD thesis + 3 published papers):

> **Q:** What are the projected impacts of urban expansion on groundwater resources?

> **A:** Urban populations have grown from 250 million in 1900 to 4.22 billion by 2022, with 60–68% of the global population projected to reside in megacities by 2030–2050 [WIREs Water - 2024 - Olabode, p.2]. In Lagos, the +50% increase in built-up area between 2000 and 2019 has driven recharge reduction through replacement of vegetated sandy soils with concrete, tar, and compacted laterite [adgeo-59-53-2022.pdf, p.3]. Quantitatively, natural groundwater recharge rates beneath expanding built-up areas in Lagos have decreased by up to ~750 mm/yr, while urban runoff has correspondingly increased by up to 1,000 mm/yr [WIREs Water - 2024 - Olabode, p.13].
>
> Water demand in Lagos is projected to rise from 1.50 billion m³/yr in 2020 to 7.26 billion m³/yr by 2100 — a nearly five-fold increase driven primarily by population growth [Long-term groundwater security, p.16]. WetSpass-M projections indicate that abstraction will exceed aquifer recharge after 2080 without intervention [Long-term groundwater security, p.14] …
>
> *[Answer continues with sections on dual urban recharge effects, MAR mitigation scenarios, and secondary hazards. Full cited source list appended.]*

**Sanity check** — the same agent asked something outside its corpus:

> **Q:** What is the typical hydraulic conductivity of the Sherwood Sandstone in Yorkshire?
>
> **A:** The retrieved sources do not contain information relevant to this question. The corpus may need to be expanded, or the question rephrased.

This refusal-on-insufficient-evidence behaviour is by design and is the property that makes the system genuinely useful for technical work.

---

## Architecture
