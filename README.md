# T Level Digital Software Development - Student Reference and Writing Framework

## Overview

This repository is a study and reference space for the **T Level Digital Software Development Occupational Specialism**. It summarises the working process for:

- **Task 1B:** Design
- **Task 1C:** Generative AI investigation
- **Task 2A:** Development
- **Task 2B:** Testing and documentation

> **Important:** The current Pearson Set Task Brief, mark scheme, official templates, filenames, timings and assessment rules always take priority. This repository is a learning aid, not an answer bank.

## Purpose

The framework helps students understand:

1. What evidence to produce.
2. What the evidence must communicate.
3. How to begin each task.
4. What strong evidence looks like.
5. Which process to follow.
6. What to check before submission.

## Evidence Thread

Keep work connected throughout the project:

```text
Requirement -> Design -> Development -> Test -> Change and retest -> Submission
```

Use the same requirement IDs across designs, code, tests and change records. For example:

```text
FR4 -> reservation interface -> create_reservation.php -> T07 -> v0.4 fix -> T07-R1
```

## Suggested Repository Structure

```text
project-root/
|
|-- README.md
|-- docs/
|   |-- reference-framework.pdf
|   |-- source-log.md
|
|-- task-1b-design/
|   |-- design-overview.md
|   |-- interface-designs/
|   |-- data-requirements.md
|   |-- architecture.md
|   |-- design-review.md
|   `-- supporting-methods/
|
|-- task-1c-ai/
|   |-- ai-log.md
|   |-- prompts/
|   |-- outputs/
|   `-- tests/
|
|-- task-2a-development/
|   |-- public/
|   |-- src/
|   |-- database/
|   `-- assets/
|
|-- task-2b-testing/
|   |-- test-log.md
|   |-- change-log.md
|   |-- version-log.md
|   |-- evidence/
|   `-- source-log.md
|
`-- final-submission/
```

Adapt the folder names to the live brief. Do not include files that are not permitted or required.

# Task 1B - Design

## Aim

Communicate the proposed solution clearly enough for:

- A client to understand it.
- Another developer to build it without guessing.

## Five Core Areas

### 1. Design Overview

Include:

- Intended users and their needs.
- Functional and non-functional requirement IDs.
- Project scope and exclusions.
- Main user journeys.
- Important technical problems or risks.

### 2. Visual and Interface Designs

Show:

- Inputs and required formats.
- Outputs and system messages.
- Navigation and next actions.
- Accessibility decisions.
- Normal, empty, loading, success, error and restricted states where relevant.

### 3. Data Requirements

Define:

- Field name and purpose.
- Source and destination.
- Data type and format.
- Validation rules.
- Required, default and null rules.
- Ownership and access rules.
- Corrective user feedback.

### 4. Design Review

Check:

- Requirement coverage.
- Consistency between interfaces, processing and data.
- Technical feasibility.
- Security and accessibility risks.
- Missing states or assumptions.
- Improvements and reasons for each change.

### 5. Architecture and Separation of Concerns

Keep responsibilities clear:

| Layer | Typical technology | Responsibility |
|---|---|---|
| Presentation | HTML and CSS | Pages, forms, navigation, labels and messages |
| Application logic | PHP | Validation, rules, authentication, sessions and decisions |
| Data | SQL/MySQL through PHP | Store, retrieve, update and relate data safely |

Expected flow:

```text
Presentation input
-> PHP validation and business rules
-> controlled SQL/MySQL operation
-> PHP processes the result
-> presentation response
```

## Supporting Methods

After completing the core areas, choose methods that solve different design problems. Examples include:

- User journey or navigation map.
- Data dictionary.
- Entity relationship diagram.
- Structured pseudocode.
- Flowchart or process design.

## Task 1B Checklist

- [ ] All required core areas are complete.
- [ ] Supporting methods are relevant and justified.
- [ ] Requirements, interfaces, processing, data and safeguards agree.
- [ ] Error, empty and restricted behaviour is designed where needed.
- [ ] A client can understand the proposal.
- [ ] A developer could implement it without guessing.
- [ ] Live brief filenames and formats are followed.

# Task 1C - Generative AI Investigation

## Aim

Investigate focused programming problems and decide whether AI output should be used, adapted or rejected.

Do not treat AI output as proof and do not request a complete solution when the live brief prohibits it.

## Investigation Process

```text
Think -> Predict -> Prompt -> Explain -> Test -> Refine -> Retest -> Compare -> Decide
```

For each investigation, record:

- The focused problem and requirement ID.
- The correct software layer.
- Inputs, outputs and constraints.
- Original and revised prompts.
- Complete relevant outputs.
- Strengths, weaknesses and risks.
- Expected and actual test results.
- Refinement and retest evidence.
- Final use, adapt or reject decision.

## 4U Check

Before keeping AI-assisted code, confirm:

- **Understand:** Can I explain the important logic?
- **Useful:** Does it solve the actual requirement?
- **Use correctly:** Is it in the correct layer and compatible with the project?
- **Verify:** Have I tested it myself?

## Task 1C Checklist

- [ ] AI use is permitted by the live brief.
- [ ] Prompts and outputs are recorded completely.
- [ ] Important logic is explained in my own words.
- [ ] Expected results were written before testing.
- [ ] Refinement responds to a specific weakness.
- [ ] The final judgement is supported by test evidence.

# Task 2A - Development

## Aim

Build a working, usable and maintainable prototype from the current requirements and designs.

## Build Vertical Slices

Develop one small but complete feature at a time:

```text
Input -> Processing -> Data -> Output
```

For each feature:

1. Select a requirement and define success.
2. Build the smallest complete version.
3. Test valid and unsuitable behaviour.
4. Record the result.
5. Improve and retest before moving on.

## Four Quality Areas

### Functionality

- The complete user journey works.
- PHP performs meaningful validation or decisions.
- Prepared SQL operations are used where required.
- Success and failure produce clear results.

### Code Organisation and Maintainability

- Files and functions have clear responsibilities.
- Presentation files do not contain raw SQL.
- Validation and business rules are placed appropriately.
- Reusable logic reduces unnecessary repetition.

### User Experience

- Inputs have clear labels and formats.
- Status and results are visible.
- Errors explain what happened, how to correct it and what to do next.
- Keyboard access, focus and readable messages are considered.

### Standards, Security and Safeguards

- Validate untrusted input on the server.
- Use prepared statements for user-supplied values.
- Check authentication, roles and record ownership.
- Handle passwords, sessions and output safely.
- Link each claimed safeguard to test evidence.

# Task 2B - Testing and Documentation

## Aim

Prove important behaviour, keep failed tests visible, show justified changes and make the submitted version traceable.

## Useful Test Types

| Test type | Purpose |
|---|---|
| Normal or valid | Proves expected use works |
| Boundary or extreme | Checks limits and edge conditions |
| Invalid or erroneous | Checks rejection and recovery |
| Security or ownership | Checks protected actions and data |
| Integration | Checks layers work together |
| Regression | Confirms a change did not break previous behaviour |
| Accessibility or usability | Checks intended users can complete the journey |

## Test Record

Each test should include:

- Test ID.
- Requirement, risk or safeguard.
- Purpose and exact setup.
- Test data, user role and preconditions.
- Expected observable outcome written before testing.
- Exact actual outcome.
- Evidence location.
- Honest pass or fail result.
- Intended action, retest and regression test where needed.

## Failure and Retest Chain

Do not delete failed tests. Record the full chain:

```text
Failure -> Cause -> Change -> Retest -> Result -> Regression
```

Example:

```text
T14 failed because the update matched booking_id only.
In v0.7, authenticated user_id was added to the prepared condition.
T14-R1 repeated the unauthorised attempt and no record changed.
T03 confirmed that the valid owner journey still worked.
```

## Records to Maintain

- Test log.
- Change log.
- Version record.
- Source, asset and code log.
- AI decision record where permitted.

# Version Control

Use meaningful commits throughout practice work:

```text
feat: add reservation date validation
fix: add ownership check to cancellation query
test: record invalid date boundary tests
refactor: separate database access from page output
docs: update change log and README
```

Commit after a complete and tested checkpoint rather than after every minor edit.

# Writing Strong Evidence

Use this structure:

```text
Identify -> Explain -> Evidence -> Effect -> Judge
```

A useful paragraph pattern is:

> **[Named choice]** was used because **[reason linked to the brief]**. It works by **[technical explanation]**. **[Evidence reference]** shows **[result]**. This means **[effect on the user, data or solution]**. Therefore, **[supported judgement]**.

Avoid vague claims such as "the page works". Name the requirement, behaviour, evidence and effect.

# Final Verification

Before submission:

- [ ] Use the exact final folder and version.
- [ ] Run the application from a clean start.
- [ ] Connect to the correct database.
- [ ] Complete important user journeys.
- [ ] Test an important error or restriction.
- [ ] Confirm all assets and evidence files open.
- [ ] Record unresolved limitations honestly.
- [ ] Check filenames, formats and locations against the live brief.
- [ ] Submit the same version that was tested and demonstrated.
- [ ] Do not modify locked evidence after submission.

# Reference

Based on **T Level Digital Software Development - Student Reference & Writing Framework**, student release version 3.0, dated 26 November 2026.

This README is a condensed study guide. Consult the original framework and current live assessment documents for full instructions.
