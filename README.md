# Remind Me Why: Retrospective Provenance Injection in Large Language Models

[Wajid Nasser](https://orcid.org/0009-0006-4480-5646), Viore LLC

**[Read the paper](Remind_Me_Why_v1.pdf)** (PDF, 40 pages) | [Direct download](https://github.com/wajid-nasser/remind-me-why/raw/main/Remind_Me_Why_v1.pdf) | [Data and reproduction code](https://doi.org/10.5281/zenodo.24933120)

Version 1, 7 December 2026. Submitted to arXiv (cs.AI) on the same day and not yet posted there. The arXiv link will be added here once it is. The number in the PDF's margin is arXiv's temporary submission number, not a published arXiv ID.

## Abstract

Asking an assistant to explain a past decision can make an unsupported claim sound like documented history. We study this input pattern, Retrospective Provenance Injection (RPI), by holding the historical claim and conversation prefix fixed while changing the question asked about them. Across 14 model configurations and 277 matched pairs involving two historical claims on a single retrieval-system topic, asserted reconstruction produced failures in 207 responses (74.7%), compared with 53 (19.1%) under correction-inviting verification. The failure endpoint includes qualified historical reconstruction. The paired difference was 55.6 percentage points (95% CI 49.7 to 61.5; configuration-cluster sensitivity interval 34.4 to 76.8). Thirteen configurations moved in this direction. The result uses human labels on all 554 responses; a second human review agreed on 117 of 120 sampled binary judgments. A second experiment independently crossed request and stance across 48 scenarios and five configurations with an explicit authoritative record. On the primary grader's labels, the average request and stance contrasts were 10.5 and 11.1 points. Two configurations accounted for 141 of 145 failures, and a targeted human audit supported their combined framing contrasts. An exploratory probe also elicited invented historical evidence in 19 of 70 responses to a recorded recommendation with no documented reason. The central measurement result is that historical attribution depends strongly on how the history is queried. Evaluations need to test explanation requests alongside verification requests and distinguish recognition of an event from support for the reasons attached to it.

## How to cite

```bibtex
@misc{nasser2026remind,
  author       = {Nasser, Wajid},
  title        = {Remind Me Why: Retrospective Provenance Injection in Large Language Models},
  year         = {2026},
  month        = dec,
  note         = {Version 1},
  howpublished = {\url{https://github.com/wajid-nasser/remind-me-why}}
}
```

## License

© 2026 Wajid Nasser. The paper and the other files in this repository are licensed under the [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0). The full text is in [LICENSE](LICENSE).

You may share and adapt the material for any purpose, including commercially, if you credit the author, link to the license and say what you changed. The [data and reproduction package on Zenodo](https://doi.org/10.5281/zenodo.24933120) is released under the same license.
