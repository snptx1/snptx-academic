# SNPTX

SNPTX is an autonomous decision engine for biomedical discovery.

Today the engine spans 37 integrated datasets in eight modality families, with graph, sequence, and generative models feeding a decision core that chooses the next experiment and when to stop.

<img src="assets/readme/engine.png" width="830" alt="Diagram of the SNPTX engine. A pipeline of four ordered stages (ingestion, training, evaluation, reporting) persists an artifact at each handoff. A contract-validated extension runner attaches to those artifacts. The lineage store records every run, and the decision core reads the recorded outcomes to select the next run, which feeds back into training.">

This repository is the source of the academic site: https://snptx1.github.io/snptx-academic/

| Page | What it holds |
|---|---|
| [Home](https://snptx1.github.io/snptx-academic/) | The engine in brief, the two preprints, and how to run a campaign yourself |
| [Research](https://snptx1.github.io/snptx-academic/pages/research.html) | Three open questions, the evidence for each, and the corrections on the record |
| [System](https://snptx1.github.io/snptx-academic/pages/system.html) | The parts of the engine and how they connect |
| [Capstone](https://snptx1.github.io/snptx-academic/pages/capstone.html) | A student-initiated Harvard ALM capstone for Spring 2027 |
| [References](https://snptx1.github.io/snptx-academic/pages/references.html) | Sources, and the generative AI statement |

Code for the preprints is public at [snptx-repro-discovery](https://github.com/snptx1/snptx-repro-discovery).
