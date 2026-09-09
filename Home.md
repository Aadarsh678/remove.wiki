Healthcare Quality Measure Intelligence Platform
1. Business Problem

We receive healthcare quality-measure specifications from states, CMS, NCQA, health plans, or other clients.

Today the implementation process is heavily manual:

State/client provides a measure specification.
Product/PO reads and interprets the specification.
QA and Development identify ambiguities and ask questions.
Product communicates questions to the state/client, usually through email or chat.
State/client provides clarification.
Product communicates the interpretation to PO, Dev, and QA.
Dev writes SQL based on our input tables and data definitions.
QA creates/tests scenarios.
Product is released.
Client may later identify a QSE (quality/system issue).
Client provides a new clarification.
Product communicates the clarification back to PO/Dev/QA.
Code, SQL, and tests are changed.

The major problem is that the actual meaning of a measure becomes fragmented across:

Original specifications
PO interpretation
Product questions
State/client email
Chat conversations
Clarifications
SQL
QA test cases
QSEs
Later corrections

We want to replace this fragmented process with a single, versioned, traceable source of truth.

2. Vision

Build a Healthcare Quality Measure Intelligence and Implementation Platform.

It should not be just a chatbot or HEDIS question-answering system.

It should be an AI-assisted platform that can:

Read a new measure specification → understand it → extract implementation rules → map those rules to our data → identify ambiguities → generate edge cases → allow PO validation → maintain decisions/version history → produce implementation-ready logic and QA scenarios → preserve traceability when changes occur.

The system must support a broad measure universe, not only Medicaid.

Examples include:

HEDIS
HEDIS LTSS
State-specific measures
CMS measures
Medicaid/CHIP measures
MLTSS
FFS LTSS
HCBS
Medicare
Commercial
Health-plan-specific measures
Contract-specific measures
Administrative measures
Hybrid measures
Medical-record-review measures
ECDS/digital measures
Custom/client-specific measures

A state-specific measure such as MOREA should be handled using the same universal framework as HEDIS or CMS measures.

3. Core AI Capability

The most important capability is Specification Intelligence.

Given a specification document, the AI should not simply summarize it.

It should extract the information required to actually implement the measure.

It should identify:

Measure ID
Measure name
Measurement year
Version
Authority/owner
Program
State
Population
Eligible member definition
Age requirements
Enrollment requirements
Denominator
Numerator
Exclusions
Exceptions
Events
Event types
Service dates
Admission dates
Discharge dates
Lookback periods
Follow-up periods
Time windows
Boundary conditions
Required data elements
Required tables/fields
Value sets
Code systems
Administrative evidence
Medical-record evidence
Hybrid requirements
ECDS/digital requirements
Sampling
Attribution
Stratification
Rate calculation
Reporting requirements
Dependencies
State/client-specific modifications
Effective dates
Source section/page

Every extracted rule must retain provenance back to the original specification.

Example:

Rule:
Event date = discharge date

Source:
Specification: MOREA 2026
Section: 4.2
Page: 37


The AI must distinguish between:

What the specification explicitly says
What the AI inferred
What was clarified by the PO
What was clarified by the client/state
4. Universal Measure Model

The platform should normalize every measure into a common structure.

Conceptually:

Measure
 └── Measure Version
      ├── Population
      ├── Eligibility
      ├── Denominator
      ├── Numerator
      ├── Exclusions
      ├── Exceptions
      ├── Events
      ├── Temporal Rules
      ├── Value Sets
      ├── Data Requirements
      ├── Evidence Requirements
      ├── Methodology
      ├── Attribution
      ├── Sampling
      ├── Stratification
      └── Reporting


Measurement year and version must always be explicit.

For example:

MOREA
 ├── MY2025
 ├── MY2026
 └── MY2027


These must be treated as separate measure versions.

5. Measure DSL

The extracted specification should be converted into a structured, machine-readable representation called a Measure DSL.

Example:

measure:
  id: MOREA
  year: 2026

population:
  age: ...
  enrollment: ...

denominator:
  all:
    - eligible_member
    - qualifying_event

numerator:
  all:
    - qualifying_service
    - within_required_time_window

exclusions:
  - ...

events:
  - type: discharge
    date_field: encounter.discharge_date

data:
  tables:
    - member
    - encounter
    - claim

methodology:
  type: hybrid


The DSL becomes the canonical representation of the measure.

SQL should be generated from the approved measure definition rather than becoming the source of truth.

6. Data Semantic Layer

We already have input tables and field definitions.

The platform should understand those tables semantically.

For example:

MEMBER
- member_id
- date_of_birth
- enrollment_start
- enrollment_end

ENCOUNTER
- member_id
- service_date
- admission_date
- discharge_date
- provider_id

CLAIM
- member_id
- claim_date
- procedure_code
- diagnosis_code


The AI should map specification concepts to our data model.

Example:

Specification:
"Discharge date"

        ↓

Data mapping:

ENCOUNTER.discharge_date


Another example:

Specification:
"Eligible member"

        ↓

MEMBER
+ enrollment
+ age
+ program
+ other eligibility criteria


The system should identify when required data is unavailable or ambiguous.

7. Scenario and Edge-Case Generator

Once the specification is extracted, the AI should automatically generate implementation scenarios.

Examples:

Eligibility
Member meets all eligibility criteria
→ Eligible

Member is one day below required age
→ Not eligible

Enrollment gap exceeds allowed gap
→ Not eligible

Member enrolls after qualifying event
→ Not eligible

Event/date logic
Admission date and discharge date both exist
→ Determine which date applies

Discharge date is missing
→ Identify required behavior

Member has multiple qualifying events
→ Determine applicable event

Service occurs exactly on boundary date
→ Determine inclusion

Service occurs one day outside window
→ Determine exclusion

Data issues
Duplicate claim
Conflicting service dates
Missing data
Same event in EHR and claims
Multiple providers
Retroactive enrollment
Multiple qualifying events


The AI should generate both:

Positive/happy-path scenarios
Negative/edge-case scenarios
8. PO Validation Workflow

The AI should not silently decide ambiguous business rules.

It should surface uncertainty to the PO.

Example:

AI identifies:

Question:
Which date determines the event window?

Possible interpretations:
A. Admission date
B. Discharge date
C. Service date

Recommendation:
Discharge date based on specification language.

PO:
Approve
or
Comment


If the PO comments:

"Use admission date."

the system should:

Update the interpretation.
Create a new version/change record.
Record the PO's comment.
Re-evaluate affected rules.
Regenerate affected scenarios.
Identify affected SQL.
Identify affected QA tests.
Preserve the previous interpretation.
9. Decision and Clarification Management

Every question/clarification should become a structured decision record instead of disappearing into email/chat.

Example:

Decision #27

Measure:
MOREA MY2026

Question:
Which date determines the event window?

State clarification:
Use discharge date.

AI interpretation:
event_date = encounter.discharge_date

Affected:
- Eligibility
- Numerator
- SQL
- QA scenarios

Status:
Approved

Effective version:
MOREA MY2026 v1.2


This creates a permanent audit trail.

10. Client Verification

Clients/states should eventually be able to review the interpretation before implementation.

They should be able to see:

Specification
    ↓
Extracted requirements
    ↓
AI interpretation
    ↓
Open questions
    ↓
State/client clarifications
    ↓
PO decisions
    ↓
Scenarios
    ↓
Approved measure version


The goal is to catch interpretation errors before release, rather than discovering them later through QSEs.

11. Dev and QA Outputs

After PO approval, the platform should produce implementation artifacts.

Dev

Dev should receive:

Measure definition
Approved rules
Data mappings
Input tables
Field mappings
Eligibility logic
Denominator logic
Numerator logic
Exclusions
Temporal logic
Value sets
Clarifications
Decision history
SQL draft/generated SQL
Impacted areas
QA

QA should receive:

Happy-path scenarios
Negative scenarios
Edge cases
Boundary-date tests
Missing-data tests
Enrollment tests
Multiple-event tests
Exclusion tests
Regression tests
Expected results
12. QSE Feedback Loop

QSEs should become structured learning/knowledge objects.

Instead of:

Client → Product → PO → Dev → QA


capture:

QSE
 ├── Measure
 ├── Version
 ├── Scenario
 ├── Expected behavior
 ├── Actual behavior
 ├── Root cause
 ├── Original interpretation
 ├── Client clarification
 ├── Resolution
 └── Impacted artifacts


Example:

QSE #1042

Root cause:
Specification interpretation issue

Original:
Admission date

Client clarification:
Discharge date

Impact:
Denominator + Numerator

Resolution:
New measure version

Regression scenarios:
7


The system should learn from these historical decisions and use them to improve future extraction, scenario generation, and ambiguity detection.

13. Two-Brain Architecture

Do NOT let the LLM be the sole measurement calculator.

Use two layers.

AI / Claude

Responsible for:

Specification understanding
Extraction
Interpretation
Question identification
Planning
Scenario generation
Reasoning
Explanation
QSE analysis
Impact analysis
Natural-language interaction
Deterministic Measurement Engine

Responsible for:

Eligibility
Denominator
Numerator
Exclusions
Date calculations
Value-set membership
Rates
Aggregations
Sampling
Attribution
Stratification
SQL execution
CQL/rule execution

Claude should orchestrate and reason over the deterministic engine rather than inventing measurement results.

14. Complete Workflow

The desired workflow is:

STATE/CLIENT SPECIFICATION
          ↓
SPECIFICATION AI
          ↓
EXTRACT MEASURE
          ↓
NORMALIZE INTO MEASURE DSL
          ↓
MAP TO OUR DATA MODEL
          ↓
IDENTIFY AMBIGUITIES
          ↓
GENERATE EDGE CASES
          ↓
PO REVIEW
       ↙      ↘
   APPROVE    COMMENT
                ↓
          UPDATE RULE
                ↓
          NEW VERSION
                ↓
      REGENERATE IMPACTED ITEMS
                ↓
             PO APPROVE
                ↓
       ┌────────┼────────┐
       ↓        ↓        ↓
      DEV      QA      CLIENT
       ↓        ↓        ↓
      SQL     Tests   Verification
       └────────┼────────┘
                ↓
             RELEASE
                ↓
              QSE
                ↓
        ROOT-CAUSE ANALYSIS
                ↓
      CLARIFICATION/DECISION
                ↓
          NEW VERSION
                ↓
       IMPACT + REGRESSION

15. Core Product Principle

The system should answer more than:

"What does this specification say?"

It should answer:

"What does this specification mean for our data, our measure engine, our SQL, our QA scenarios, and our implementation?"

The ultimate goal is:

Specification → Understanding → Structured rules → Data mapping → Scenarios → PO validation → Approved version → Dev/QA artifacts → Release → QSE feedback → Continuous improvement.

The AI should be able to take a previously unseen quality-measure specification and operationalize it using the same universal framework, regardless of whether the measure is HEDIS, LTSS, CMS, state-specific, administrative, hybrid, ECDS, or custom.