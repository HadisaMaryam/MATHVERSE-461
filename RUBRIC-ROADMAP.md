# MATHVERSE 461 — CASPAM Competition Rubric Roadmap

This review is based on the uploaded `MATH461_Interactive_Lab.html` and the seven-page `MATH461_Website_Competition_Student_Instructions.pdf`. It distinguishes code-visible features from items not evidenced in the supplied site. Source inspection is not a substitute for browser testing or a live judging demonstration.

## Source review

| Requirement | Guide minimum | Evidence in supplied code | Status / next action |
|---|---:|---|---|
| Revised course topics | 19 | 19 module definitions, covering foundations, supervised, unsupervised and face detection | Present; check each page's completeness |
| Interactive 2D visualizations | 10 | Canvas-based lab with 2D view and per-topic experiments | Present as a shared lab system; document and test 10 distinct views |
| Interactive 3D visualizations | 5 | 3D view control, projection and pointer rotation logic | Present as a mode; verify 5 mathematically meaningful plots, zoom and labels |
| Algorithm animations | 8 | Play, Step and Reset controls; step-based update functions | Present for multiple labs; test algorithm-specific sequences |
| Computational simulations | 10 | Parameter controls call compute / draw / model reset paths | Present in code; verify every calculation and reported metric |
| What-if scenarios | 10 | Per-lab sliders/selectors and parameter-dependent updates | Present as controls; add 10 named scenarios with comparisons and interpretation |
| Functional digital artifacts | 5 | No five separate visitor-facing task tools evidenced | Build 5 complete tools, with inputs, outputs and documentation |
| Real-world datasets | 3 | Labs describe synthetic data; no three documented external datasets evidenced | Add 3 permitted datasets, citations, licenses, source and data dictionary |
| Model comparison experiments | 3 | No three consistent benchmark comparisons evidenced | Compare models using same data splits, preprocessing and metrics |
| Assessment questions | 30 | 19 module question objects | Add at least 11 more; add feedback and numerical questions |
| Python examples | 10 | 19 module code examples | Count exceeds minimum; execute and verify all snippets |
| End-to-end ML project | 1 | A project workbench idea is shown, but no fully documented project pipeline is evidenced | Add one complete problem-to-decision project and functional artifact |
| Public GitHub repository | 1 | Files are prepared for upload; public publication not verified | Publish repository and enable Pages |

## Scoring rubric (100 marks)

| Criterion | Marks |
|---|---:|
| Course coverage and concepts | 10 |
| Mathematical correctness | 15 |
| Interactive 2D visualization | 7 |
| Interactive 3D visualization | 8 |
| Algorithm animations | 8 |
| Dynamic simulations | 10 |
| What-if analysis | 10 |
| Digital artifacts and applications | 12 |
| End-to-end ML project | 5 |
| Website design and UX | 5 |
| Technical quality | 5 |
| Originality and presentation | 5 |
| **Total** | **100** |

## Priority order

1. Build five genuinely usable digital artifacts.
2. Add three sourced, licensed real-world datasets and data dictionaries.
3. Implement three fair model-comparison experiments with shared train/test splits and documented metrics.
4. Expand assessments from 19 to at least 30, including numerical exercises and explanatory feedback.
5. Complete one end-to-end ML project: problem, dataset, EDA, preprocessing, feature engineering, model selection, validation, evaluation, interpretation, artifact and decision use.
6. Create a test sheet for 10 what-if scenarios, 10 2D visualizations, 5 3D views, 8 animations and 10 simulations. Record the tested controls, expected calculation and observed output.
7. Test mobile layout, keyboard access, all buttons, local-storage behavior and GitHub Pages from a clean browser session.

## Important limitations

- The current site uses generated / synthetic educational examples in its labs. Do not label them real-world datasets.
- A code example displayed on a page is not proof that it executes successfully. Run and verify snippets.
- A 3D toggle is not enough by itself: the view must be meaningful, labelled and useful for understanding the relevant data or model.
- A slider is not automatically a what-if experiment: record a meaningful question, changed assumption, recalculated result, comparison and interpretation.
- A project idea or generic workflow is not the required end-to-end project until the dataset, evaluation and functional artifact are present.
- AI assistance is allowed by the guide, but must be disclosed; the student must verify, explain and modify the work.
