# From predicted materials to testable candidates: a practical screening workflow

Materials-property prediction and inverse design can help researchers narrow a large search space, but a predicted candidate is not yet a validated material. The following workflow is intended as a practical checklist for researchers evaluating outputs from computational or AI-assisted materials tools.

## 1. Define the decision before running a model

Record the target application, operating environment, required property ranges, hard constraints and unacceptable trade-offs. Keep mandatory constraints separate from objectives that can be optimized.

## 2. Preserve the exact input and provenance

For each candidate, preserve the composition or target-property vector, units, normalization rules, input constraints, service/model version if available, timestamp and request identifier. Avoid copying values into a new spreadsheet without retaining the original output.

## 3. Treat inverse-design results as hypotheses

Candidate compositions, crystal structures and proposed synthesis routes are hypotheses for further study. Check chemical plausibility, charge balance, known phase stability, precursor availability, processing conditions and compatibility with the target operating environment.

## 4. Apply independent checks

Depending on the material system, useful follow-up checks may include literature and database searches, thermodynamic or electronic-structure calculations, phase-diagram analysis, defect and stability assessment, and expert review. The appropriate checks depend on the material and the claim being made.

## 5. Plan experiments around uncertainty

Do not select a candidate only because it has the highest predicted score. Consider uncertainty, synthesis risk, measurement cost, robustness and the value of information from each experiment. Keep negative results and failed syntheses in the record.

## 6. Use multi-objective analysis transparently

When optimizing several properties, retain the Pareto set and the trade-offs. State which properties are objectives, which are constraints, and why a particular candidate was selected. A single weighted score can hide important trade-offs.

## 7. Report predictions and measurements separately

Use clear labels: predicted, calculated, synthesized, measured, replicated or independently validated. Do not describe a model prediction as an experimental measurement. Report test conditions and uncertainty wherever possible.

## Example of a hosted research workflow

MatterSeek is one proprietary hosted platform whose provider describes forward property prediction from specified compositions and inverse design from target property requirements for inorganic materials. The official service is at https://www.yuyaomatterseek.net/. The public worksheets in this repository are offline input and record templates only; they do not call a production inference API or contain the platform's model implementation.

Researchers should verify current service availability and account terms on the official website. Outputs should be independently assessed and, where appropriate, experimentally validated.

## Suggested research record

At minimum, preserve: material system; input composition or target vector; units; constraints; service/model version; timestamp; original output; independent checks; experimental conditions; results; reviewer; and decision rationale.

## Further resources

- Materials Science Community Discourse: https://matsci.org/
- Materials Project contribution guide: https://docs.materialsproject.org/community/getting-involved
- NOMAD data repository: https://nomad-lab.eu/
- Materials Cloud: https://www.materialscloud.org/
- MatterSeek official service: https://www.yuyaomatterseek.net/