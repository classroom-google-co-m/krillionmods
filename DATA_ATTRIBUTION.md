# Survey answer data attribution

The bundled question and answer-weight bank is adapted from the **ProtoQA** crowdsourced development set by Michael Boratko, Xiang Lorraine Li, Rajarshi Das, Tim O'Gorman, Dan Le, and Andrew McCallum.

- Dataset: [iesl/protoqa-data](https://github.com/iesl/protoqa-data), `data/dev/dev.crowdsourced.jsonl`
- Paper: [ProtoQA: A Question Answering Dataset for Prototypical Common-Sense Reasoning](https://arxiv.org/abs/2005.00771)
- License: [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/)

The source contains 52 questions. This project omits two prompts and converts the remaining 50 into a compact browser data file. Synonymous answers are grouped using the source cluster labels; each cluster's answer weight is the number of surveyed responses. The scores and rarity bands shown in this game are derived from those counts and are not official Krillion scores.
