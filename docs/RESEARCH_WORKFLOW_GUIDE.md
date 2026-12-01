# MatterSeek researcher workflow guide

This guide describes a cautious workflow for evaluating a hosted materials-research platform. It is not a substitute for the official product documentation or scientific validation.

## 1. Define the research question

Record the target material family, application context, operating conditions, required properties, acceptable ranges and hard constraints. Distinguish mandatory constraints from optimization objectives.

## 2. Choose a workflow

### Forward prediction

1. Prepare a candidate composition and record its source.
2. Check units, normalization and any required input conventions in the official application.
3. Submit the composition through the official service.
4. Preserve the returned output exactly as provided, including units, model/version information and timestamp if available.
5. Compare each returned property with the predefined target interval.
6. Mark candidates for rejection, further computation or experimental review.

### Inverse design

1. Define target properties and units.
2. Specify feasible ranges and hard constraints.
3. Record the constraints and objectives separately.
4. Submit the request through the official service.
5. Preserve candidate composition, structure, process information and predicted properties as returned.
6. Independently check chemical plausibility, stability, synthesis feasibility and relevant literature before selecting candidates.

## 3. Preserve provenance

For every run, record:
- Date and time.
- Official service endpoint or application page used.
- User-defined inputs and units.
- Output copied without alteration.
- Product/model version where exposed.
- Any filters, constraints or post-processing.
- Independent calculations and experiments.
- Reviewer and decision.

Do not describe a predicted candidate as synthesized or experimentally confirmed unless supporting evidence exists.

## 4. Multi-objective decisions

When several properties compete, identify which are objectives and which are constraints. Preserve the full candidate set and the trade-off information. Do not select a single candidate solely from a composite score unless the weighting and rationale are documented.

## 5. Reproducibility and limits

The worksheets in this repository are offline records. They do not execute MatterSeek inference, call a production API or validate model accuracy. Platform outputs are research estimates and should be assessed independently. Availability of individual properties and workflows depends on the current official service.

## Official service

https://www.yuyaomatterseek.net/
