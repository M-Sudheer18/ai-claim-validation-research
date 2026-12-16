# Prompt Engineering Research Portfolio: Advanced Guide

[← Back to the simple README](README.md)

**Team 10, Excelerate Prompt Engineering Research and Integration Internship**

## Contents

- [Overview](#overview)
- [Repository structure](#repository-structure)
- [Week 1: Structured prompting](#week-1-structured-prompting)
- [Week 2: Experiments and evaluation](#week-2-experiments-and-evaluation)
- [Week 3: Validation, hallucination and bias](#week-3-validation-hallucination-and-bias)
- [Week 4: Workflow blueprint](#week-4-workflow-blueprint)
- [Week 4: Prompt repository](#week-4-prompt-repository)
- [Best practices](#best-practices)
- [Limitations](#limitations)
- [Contributors](#contributors)

## Overview

The project treats AI output as **claims to be tested, not evidence**. It moves through four steps:

1. Design structured prompts.
2. Vary them and score the outputs.
3. Verify the claims against external sources.
4. Turn the lessons into a repeatable workflow and prompt library.

## Repository structure

```text
.
├── README.md
├── README_ADVANCED.md
└── reports/
    ├── Week1_SudheerMuthyala_PromptDesignLogbook.pdf
    ├── Week2_SudheerMuthyala_PromptExperimentationReport.pdf
    ├── Week3_SudheerMuthyala_ResearchValidationMatrix.pdf
    └── Week4_SudheerMuthyala_Prototype_Developement.pdf
```

## Week 1: Structured prompting

Three research scenarios, each tested as a basic prompt (V1) and a revised RCTFC prompt (V2).

| Domain | What V2 added | Observed improvement |
|--------|---------------|----------------------|
| Digital payment adoption by small businesses in Nigeria | Drivers vs. barriers, evidence to check | Clearer evidence requirements |
| Remote work and productivity | Factors and ways to measure them | Recognised that effects differ by job |
| Single-use plastic bag restriction | More stakeholders, behavioural responses | Easier to spot research gaps |

The week also produced five reusable templates: adoption analysis, workplace productivity, policy and stakeholder impact, consumer behaviour, and multi-factor evidence verification.

## Week 2: Experiments and evaluation

Topic: **AI bias in hiring and recruitment**.

| Variation | Role | Format and limit |
|-----------|------|------------------|
| V1 | Workplace researcher | Headers and bullets, max 4 paragraphs |
| V2 | HR Technology Consultant | Structured risk table |
| V3 | Machine Learning Ethics Auditor | Table with mitigations, under 2 sentences per explanation |

Scores are out of 5. For the two risk criteria, a higher score means **lower** risk.

| Criterion | V1 | V2 | V3 |
|-----------|----|----|----|
| Accuracy | 4 | 4 | 5 |
| Clarity | 5 | 5 | 5 |
| Completeness | 3 | 4 | 5 |
| Relevance | 4 | 5 | 5 |
| Structure | 5 | 5 | 5 |
| Hallucination risk | 4 | 3 | 4 |
| Bias risk | 4 | 4 | 5 |
| **Total (of 35)** | **29** | **30** | **34** |
| **Average** | **4.1** | **4.3** | **4.9** |

These scores were assigned by the team before external fact-checking. Week 3 notes that accuracy was scored without checking legal sources.

## Week 3: Validation, hallucination and bias

The V2 output was selected because it carried the highest hallucination risk. Fourteen claims were checked against legal, peer-reviewed, institutional and journalistic sources, as of **2 October 2026**.

| Status | Claims | Share |
|--------|--------|-------|
| Verified | 1 | 7% |
| Partially verified | 12 | 86% |
| Unsupported | 1 | 7% |

### Examples of corrections

| AI wording | Evidence-supported wording |
|------------|----------------------------|
| Violates the four-fifths rule | A selection rate under 80% of the top group's is generally treated as evidence of adverse impact |
| Employers are "strictly liable" | Vendor assurances do not automatically resolve an employer's own compliance responsibilities |
| Algorithm is "programmed to favour" continuous careers | Many employers configure filters on employment gaps |

### Bias patterns found across the outputs

- **Framing:** prompts assumed AI causes bias.
- **Geography:** legal content was U.S.-centred.
- **Stereotyping:** career gaps were linked to working mothers.
- **Automation bias omitted:** no output discussed recruiters over-trusting tools.
- **Tone:** debatable claims were stated as facts.

The legal content is research, not legal advice.

## Week 4: Workflow blueprint

An eight-stage workflow with eight decision points (DP1 to DP8) and five validation checkpoints (VC1 to VC5).

```mermaid
flowchart LR
    subgraph Plan
        S1[1. Objective] --> S2[2. Prompt design]
    end
    subgraph Generate_and_Evaluate
        S3[3. Experimentation] --> S4[4. Evaluation]
    end
    subgraph Verify_and_Integrate
        S5[5. Validation] --> S6[6. Integration]
    end
    subgraph Document_and_Communicate
        S7[7. Documentation] --> S8[8. Reporting]
    end
    S2 --> S3
    S4 --> S5
    S6 --> S7
    S4 -. below threshold .-> S3
    S5 -. fails .-> S3
```

Key rules:

- Run each prompt variant at least three times and change one variable at a time.
- Proceed to validation only with an average score of at least 3.5 and hallucination risk of at least 3.
- High-priority claims need two independent credible sources.
- Never use the AI to verify its own output.
- Disclose AI use in the final report.

## Week 4: Prompt repository

Fourteen prompts built on **RTCCFE**: Role, Task, Context, Constraints, Format, Evidence and uncertainty. Full text is in the [Week 4 report](reports/Week4_SudheerMuthyala_Prototype_Developement.pdf).

| ID | Prompt | Use it to |
|----|--------|-----------|
| R-01 | Research Question Scoper | Narrow a broad topic |
| R-02 | Balanced Evidence Explorer | Find evidence for and against |
| R-03 | Source Strategy Planner | Plan where to search |
| A-01 | Feature-to-Risk Table | Link tool features to risks |
| A-02 | Data and Model Bias Auditor | Locate bias in data and models |
| A-03 | Counter-Evidence Challenger | Stress-test a conclusion |
| V-01 | Single-Fact Claim Extractor | Split output into checkable claims |
| V-02 | Verification Plan for One Claim | Define pass and fail tests |
| V-03 | Evidence-Matched Claim Rewriter | Correct overstated wording |
| E-01 | Output Scorecard | Get a first-pass quality score |
| E-02 | Hallucination and Bias Red-Flag Reviewer | Flag possible problems |
| RP-01 | Verified-Only Summary | Summarise verified findings |
| RP-02 | AI-Use Disclosure and Methods Draft | Disclose AI use |

> **Note:** the optimised version of A-01 (v2) has not yet been run and scored against the original. Treat it as the next experiment, not a proven improvement.

## Best practices

1. Ask neutral questions.
2. Ask for evidence on both sides.
3. Request named sources, and allow "no source known".
4. Ask for numbered, single-fact claims.
5. Restrict absolute words such as "always" or "systematically".
6. State the region, time frame and level of human review.
7. Log every prompt, model version, setting and date.
8. Keep personal and confidential data out of AI tools unless authorised and anonymised.

## Limitations

- The experiments cover a small number of prompts and outputs.
- Week 2 changed role, format and length together, so the effect of each cannot be isolated.
- Legal status was checked on 2 October 2026 and may have changed.
- The survey figures cited in Week 3 are self-reported 2020 data from the US, UK and Germany.

## Contributors

| Name | Weeks |
|------|-------|
| Qurat Ul Ain (Team Lead) | 1, 2, 3 |
| Sudheer Muthyala | 1, 2, 3, 4 |
| Ehimen Overcomer Felix | 1, 2, 3 |
| Favour Udoka | 1, 3 |
| Pinjari Mohammed Ashraf | 1, 2, 3 |
| Fatima Saleih | 1, 3, 4 |
| Harshini Sre Palanivenkatesan | 1 |
| Angad Pihu | 1 |
