
# Policy-Aware Finance Receipt Auditor
### An AI Agent System for Intelligent Receipt Extraction, Financial Policy Enforcement, Expense Verification, and Explainable Auditing

<p align="center">
  <strong>From unstructured receipts to policy-aware financial decisions.</strong>
</p>

<p align="center">
  AI Agents · Financial Intelligence · Document Understanding · Policy Engines · Human-in-the-Loop · Auditability
</p>


![](https://github.com/lucylow/ai-agents-Policy-Aware-Finance-Receipt-Auditor/blob/main/Policy-Aware%20AI%20Receipt%20Auditor.png?raw=true)
---

## 1. Overview

**Policy-Aware Finance Receipt Auditor** is an AI-agent-powered financial document auditing concept designed to transform receipt processing from a manual administrative task into an intelligent, explainable, and policy-aware workflow.

Traditional expense management systems frequently depend on employees manually entering receipt information, finance teams checking reimbursement policies, and auditors identifying inconsistencies across documents and expense submissions.

This project approaches the problem through a coordinated multi-agent architecture.

Rather than relying on one general-purpose AI model to make every decision, the system separates receipt understanding, financial validation, policy interpretation, anomaly detection, and audit reporting into specialized responsibilities.

The objective is to build an intelligent auditing pipeline capable of answering five fundamental questions:

1. What was purchased?
2. How much was spent?
3. Does the expense comply with the applicable financial policy?
4. Are there inconsistencies, suspicious patterns, or missing details?
5. What evidence supports the final audit decision?

### Core capabilities

- Receipt ingestion and document preprocessing.
- OCR-based extraction of financial information.
- Structured transaction normalization.
- Merchant and expense-category identification.
- Financial arithmetic and tax validation.
- Context-aware policy evaluation.
- Duplicate receipt detection.
- Anomaly and exception identification.
- Risk-based expense classification.
- Human approval and escalation workflows.
- Explainable audit findings.
- Traceable decision and evidence records.

### Design philosophy

The system follows three architectural principles:

**1. Deterministic financial controls**

Financial calculations, thresholds, required fields, and policy constraints should be validated using explicit programmatic rules rather than relying exclusively on probabilistic language-model outputs.

**2. Specialized AI agents**

Each agent has a bounded responsibility, structured inputs, defined outputs, and explicit handoff conditions.

**3. Human accountability**

AI-generated findings support financial review. They do not independently establish fraud, authorize payments, or replace accountable financial decision-makers.

---

## 2. The Problem

Expense auditing involves multiple sources of uncertainty.

| Problem | Traditional limitation | Proposed capability |
|---|---|---|
| Manual entry | Repetitive data entry | Automated extraction |
| Poor receipt quality | Difficult manual interpretation | OCR and confidence scoring |
| Policy complexity | Policies spread across documents | Structured policy evaluation |
| Duplicate expenses | Difficult to identify manually | Receipt fingerprinting |
| Arithmetic errors | Manual reconciliation | Deterministic calculations |
| Suspicious patterns | Limited contextual analysis | Anomaly detection |
| Audit preparation | Manual evidence collection | Automated audit summaries |
| Inconsistent decisions | Different reviewer interpretations | Versioned policy rules |

### The central engineering challenge

Extracting receipt information is only the first stage.

A receipt can be accurately read while still representing an invalid reimbursement.

For example:

- A receipt may exceed an employee's meal allowance.
- A merchant may be outside an approved expense category.
- A purchase may lack required business justification.
- A receipt may have already been submitted.
- The extracted total may not match the sum of the line items.
- A transaction may require additional documentation.

Consequently, the system must distinguish between:

- Document extraction.
- Financial verification.
- Policy compliance.
- Risk assessment.
- Final human approval.

These are separate computational and governance problems.

---

## 3. System Architecture

The proposed architecture separates document ingestion, agent orchestration, deterministic validation, policy enforcement, and audit persistence.

```mermaid
flowchart TB
    U["Employee / Finance User"]
    UI["Receipt Auditor Interface"]
    ING["Document Ingestion"]
    PRE["Image and PDF Preprocessing"]
    OCR["OCR / Document Intelligence"]
    NORM["Transaction Normalization"]

    subgraph AGENTS["AI AGENT ORCHESTRATION"]
        ORCH["Agent Orchestrator"]
        A1["Receipt Extraction Agent"]
        A2["Merchant Classification Agent"]
        A3["Financial Validation Agent"]
        A4["Policy Interpretation Agent"]
        A5["Anomaly Detection Agent"]
        A6["Audit Reporting Agent"]
    end

    subgraph CONTROLS["DETERMINISTIC CONTROL LAYER"]
        RULES["Policy Rules Engine"]
        CALC["Financial Calculation Engine"]
        DUP["Duplicate Detection"]
        RISK["Risk Scoring"]
    end

    subgraph DATA["PERSISTENCE AND EVIDENCE"]
        DB[("Transaction Database")]
        POL[("Policy Repository")]
        AUD[("Immutable Audit Events")]
        DOC[("Document Storage")]
    end

    REVIEW["Human Review Queue"]
    RESULT["Audit Result"]

    U --> UI
    UI --> ING
    ING --> DOC
    ING --> PRE
    PRE --> OCR
    OCR --> NORM
    NORM --> ORCH

    ORCH --> A1
    ORCH --> A2
    ORCH --> A3
    ORCH --> A4
    ORCH --> A5

    A1 --> CALC
    A2 --> RULES
    A3 --> CALC
    A4 --> RULES
    A5 --> DUP
    A5 --> RISK

    POL --> RULES
    CALC --> ORCH
    RULES --> ORCH
    DUP --> ORCH
    RISK --> ORCH

    ORCH --> DB
    ORCH --> AUD
    ORCH --> A6
    A6 --> REVIEW
    REVIEW --> RESULT
    RESULT --> UI
```

### Architectural layers

| Layer | Responsibility |
|---|---|
| Presentation | Receipt uploads, review dashboard, audit results |
| Ingestion | File validation and document intake |
| Document intelligence | OCR, extraction, field normalization |
| Agent orchestration | Specialized agent coordination |
| Policy engine | Explicit financial policy evaluation |
| Validation | Arithmetic, duplicate, and data consistency checks |
| Risk intelligence | Anomaly detection and exception prioritization |
| Persistence | Transactions, documents, policies, audit events |
| Human governance | Review, approval, rejection, escalation |

---

## 4. Multi-Agent Intelligence Architecture

The central design decision is to distribute the auditing workload across specialized agents.

Each agent operates on a defined data contract rather than independently accessing or modifying the entire financial system.

### Agent 1 — Receipt Extraction Agent

**Purpose:** Convert unstructured receipt documents into structured transaction data.

Inputs:
- Receipt image.
- PDF document.
- OCR output.
- Document metadata.

Responsibilities:
- Identify merchant names.
- Extract transaction dates.
- Extract subtotal and total.
- Identify taxes and tips.
- Extract currency.
- Identify individual line items.
- Preserve source text and document references.
- Assign field-level confidence scores.

Example structured output:

```json
{
  "document_id": "receipt_001",
  "merchant": {
    "value": "Example Restaurant",
    "confidence": 0.98
  },
  "transaction_date": {
    "value": "2026-12-18",
    "confidence": 0.96
  },
  "currency": "CAD",
  "subtotal": 42.00,
  "tax": 5.46,
  "tip": 8.00,
  "total": 55.46,
  "line_items": [
    {
      "description": "Business Lunch",
      "amount": 42.00
    }
  ],
  "extraction_status": "completed"
}
```

These values are illustrative test data.

**Important:** Low-confidence extraction must trigger verification rather than silently proceeding as if the extracted information were certain.

### Agent 2 — Merchant and Expense Classification Agent

**Purpose:** Determine the likely merchant category and business expense classification.

Responsibilities:
- Normalize merchant names.
- Identify merchant types.
- Classify expense categories.
- Identify potentially ambiguous purchases.
- Assign category confidence.
- Recommend additional review where classification is uncertain.

Example categories:

- Meals and entertainment.
- Travel and accommodation.
- Transportation.
- Office supplies.
- Software subscriptions.
- Equipment.
- Professional services.
- Other business expenses.

The agent produces a classification recommendation. The policy engine determines whether that classification is permitted.

### Agent 3 — Financial Validation Agent

**Purpose:** Verify the mathematical and structural integrity of extracted financial data.

Responsibilities:
- Recalculate receipt totals.
- Compare subtotal against line items.
- Validate tax calculations where applicable.
- Identify inconsistent totals.
- Detect missing amounts.
- Check currency consistency.
- Identify impossible or malformed dates.

Example:

```text
Subtotal:          $42.00
Tax:                $5.46
Tip:                $8.00
--------------------------------
Expected total:    $55.46
Extracted total:   $55.46

Variance:           $0.00
Validation:         PASS
```

The calculation engine should use decimal arithmetic rather than binary floating-point arithmetic for financial amounts.

### Agent 4 — Policy Interpretation Agent

**Purpose:** Translate applicable policy context into structured evaluation inputs.

Responsibilities:
- Retrieve relevant policy sections.
- Identify expense limits.
- Identify permitted categories.
- Identify documentation requirements.
- Identify approval requirements.
- Determine whether a policy is ambiguous.
- Associate findings with policy versions.

The agent must distinguish between policy text and authoritative executable rules.

It can explain the relevant policy, but it must not invent a reimbursement threshold or override an explicit rule.

### Agent 5 — Anomaly Detection Agent

**Purpose:** Identify unusual transaction characteristics requiring investigation.

Potential detection signals:

- Repeated receipt submissions.
- Unusual transaction amounts.
- Inconsistent merchant information.
- Duplicate line items.
- Unusual transaction frequency.
- Date inconsistencies.
- Suspiciously similar documents.
- Expense patterns outside an established baseline.

Possible techniques:

- Exact document hashing.
- Perceptual image hashing.
- Transaction similarity matching.
- Statistical outlier detection.
- Historical spending comparisons.
- Rule-based anomaly detection.
- Embedding-based similarity search.

An anomaly is an investigation signal, not proof of misconduct.

### Agent 6 — Audit Reporting Agent

**Purpose:** Transform validated findings into an understandable audit report.

Responsibilities:
- Summarize extracted information.
- Explain policy violations.
- Identify missing documentation.
- Present calculation results.
- Summarize anomaly indicators.
- Reference supporting evidence.
- Recommend the next review action.

Example:

```text
AUDIT SUMMARY

Transaction: receipt_001
Merchant: Example Restaurant
Total: CAD 55.46

Extraction:
PASS

Financial validation:
PASS

Policy evaluation:
REVIEW REQUIRED

Reason:
The transaction exceeds the illustrative meal
expense threshold configured for this scenario.

Anomaly detection:
NO MATCHING DUPLICATE FOUND

Recommended action:
Submit for finance reviewer approval.

Final disposition:
PENDING HUMAN REVIEW
```

---

## 5. Agent Orchestration and Handoffs

The orchestration layer coordinates execution and ensures that no agent can silently bypass required validation stages.

```mermaid
flowchart TD
    START([Receipt Submitted])
    INGEST["Ingest Document"]
    OCR["Extract Text and Fields"]
    CONF{"Extraction Confidence Acceptable?"}

    MANUAL["Request Manual Verification"]
    CLASSIFY["Merchant Classification Agent"]
    FINANCE["Financial Validation Agent"]
    POLICY["Policy Interpretation Agent"]
    RULE["Deterministic Policy Engine"]
    DUP["Duplicate Detection"]
    ANOMALY["Anomaly Detection Agent"]

    DECISION{"Audit Conditions Satisfied?"}

    AUTO["Eligible for Standard Workflow"]
    REVIEW["Human Review Required"]
    REPORT["Audit Reporting Agent"]
    STORE["Persist Decision and Evidence"]
    END([Audit Complete])

    START --> INGEST
    INGEST --> OCR
    OCR --> CONF

    CONF -->|No| MANUAL
    CONF -->|Yes| CLASSIFY

    MANUAL --> CLASSIFY
    CLASSIFY --> FINANCE
    FINANCE --> POLICY
    POLICY --> RULE
    RULE --> DUP
    DUP --> ANOMALY
    ANOMALY --> DECISION

    DECISION -->|Yes| AUTO
    DECISION -->|No| REVIEW

    AUTO --> REPORT
    REVIEW --> REPORT
    REPORT --> STORE
    STORE --> END
```

### Orchestration principles

1. Each agent receives only the information required for its task.
2. Agents return structured results.
3. Financial calculations are performed by deterministic functions.
4. Policy decisions are tied to an identifiable policy version.
5. Failed or incomplete stages cannot be treated as successful.
6. Human review is mandatory for designated exception classes.
7. Every important state transition is recorded.

### Suggested agent response contract

```json
{
  "agent_id": "financial_validation_agent",
  "execution_id": "exec_001",
  "transaction_id": "receipt_001",
  "status": "completed",
  "result": {
    "validation_passed": true,
    "variance": "0.00",
    "currency": "CAD"
  },
  "evidence": [
    "subtotal_matches_line_items",
    "total_matches_calculated_amount"
  ],
  "confidence": 1.0,
  "requires_human_review": false
}
```

---

## 6. Policy-as-Code Architecture

A defining component of the project is the separation of policy interpretation from policy enforcement.

Financial policies should be represented as structured, versioned rules that can be evaluated consistently.

### Example policy configuration

The following is an illustrative policy, not a statement of any real organization's reimbursement rules.

```yaml
policy:
  id: "EXPENSE-MEALS-001"
  name: "Business Meal Expense Policy"
  version: "1.0"
  effective_date: "2026-01-01"

  category: "meals"

  limits:
    maximum_amount: 50.00
    currency: "CAD"

  requirements:
    business_purpose: true
    receipt_required: true
    transaction_date_required: true

  approval:
    over_limit: "manager_review"
    missing_documentation: "finance_review"

  evaluation:
    enabled: true
    fail_closed: true
```

### Policy evaluation flow

```mermaid
flowchart TD
    T["Normalized Transaction"]
    P["Retrieve Applicable Policy"]
    V["Validate Policy Version"]
    C{"Required Fields Present?"}
    L{"Within Expense Limit?"}
    D{"Documentation Complete?"}

    PASS["Policy Compliant"]
    REVIEW["Manual Review"]
    FAIL["Policy Violation"]
    LOG["Record Policy Evaluation"]

    T --> P
    P --> V
    V --> C

    C -->|No| REVIEW
    C -->|Yes| L

    L -->|No| FAIL
    L -->|Yes| D

    D -->|No| REVIEW
    D -->|Yes| PASS

    PASS --> LOG
    REVIEW --> LOG
    FAIL --> LOG
```

### Why policy-as-code matters

- Consistent evaluations.
- Reproducible audit decisions.
- Explicit thresholds.
- Version-controlled policy changes.
- Easier testing.
- Reduced dependence on subjective interpretation.
- Clear explanations for finance teams.

A historical transaction must be evaluated using the policy applicable to its transaction date and the organization's defined policy-versioning rules.

---

## 7. Financial Validation Engine

Financial validation should be implemented as a separate, deterministic service.

### Validation dimensions

| Validation | Purpose |
|---|---|
| Arithmetic | Verify subtotal, tax, tip, and total |
| Line-item consistency | Reconcile individual items |
| Currency | Ensure consistent monetary units |
| Date | Validate transaction date |
| Completeness | Identify missing required fields |
| Duplicate | Detect previously submitted transactions |
| Policy | Evaluate permitted amounts and categories |
| Provenance | Preserve links to extracted source evidence |

### Financial equation

For a simple receipt:

\[
T = S + X + G - D
\]

Where:

- \(T\) = expected total.
- \(S\) = subtotal.
- \(X\) = tax.
- \(G\) = gratuity.
- \(D\) = discounts.

The system compares the expected total against the extracted total.

\[
\Delta = T_{\text{extracted}} - T_{\text{calculated}}
\]

A transaction passes arithmetic validation only when its variance is within the configured currency-specific tolerance.

### Example

```python
from decimal import Decimal

def validate_receipt(
    subtotal,
    tax,
    tip,
    discount,
    extracted_total
):
    expected = (
        Decimal(str(subtotal))
        + Decimal(str(tax))
        + Decimal(str(tip))
        - Decimal(str(discount))
    )

    actual = Decimal(str(extracted_total))

    variance = actual - expected

    return {
        "expected_total": str(expected),
        "extracted_total": str(actual),
        "variance": str(variance),
        "passed": variance == Decimal("0.00")
    }
```

Production implementations should additionally account for currency-specific precision, rounding conventions, foreign exchange, and receipt-specific tax treatment.

---

## 8. Duplicate Receipt Detection

Duplicate detection is an important financial integrity control.

A receipt may be submitted more than once through different expense reports, uploaded with a different filename, or converted into a different image format.

A layered detection approach is therefore preferable.

### Detection architecture

```mermaid
flowchart TD
    A["Incoming Receipt"]
    H["Cryptographic File Hash"]
    E{"Exact File Match?"}
    P["Perceptual Image Hash"]
    M{"Visual Similarity?"}
    N["Normalized Transaction Fingerprint"]
    S["Merchant + Date + Amount Matching"]
    R{"Potential Duplicate?"}
    D["Duplicate Review Finding"]
    C["Continue Audit"]

    A --> H
    H --> E
    E -->|Yes| D
    E -->|No| P
    P --> M
    M -->|Yes| D
    M -->|No| N
    N --> S
    S --> R
    R -->|Yes| D
    R -->|No| C
```

### Transaction fingerprint

An illustrative normalized fingerprint could include:

```json
{
  "merchant_normalized": "EXAMPLE RESTAURANT",
  "transaction_date": "2026-12-18",
  "total": "55.46",
  "currency": "CAD"
}
```

Exact matches and fuzzy matches should be reported separately.

A potential match should trigger review rather than automatic rejection, since two legitimate purchases may share the same merchant, date, and amount.

---

## 9. Risk-Based Audit Prioritization

The auditor can prioritize review queues using multiple signals.

Illustrative risk factors:

| Signal | Example |
|---|---|
| Extraction uncertainty | Low-confidence total |
| Financial inconsistency | Receipt total mismatch |
| Policy exception | Over-limit transaction |
| Duplicate similarity | Potential repeated receipt |
| Missing documentation | No business purpose |
| Unusual pattern | Spending significantly above baseline |

A configurable score can be used to prioritize cases.

\[
R = \sum_{i=1}^{n} w_i s_i
\]

Where:

- \(R\) is the review priority score.
- \(w_i\) is the configured weight for a signal.
- \(s_i\) is the normalized signal value.

The score is a prioritization mechanism, not a probability of fraud.

```mermaid
flowchart LR
    A["Extraction Signals"]
    B["Financial Signals"]
    C["Policy Signals"]
    D["Duplicate Signals"]
    E["Historical Signals"]

    A --> R["Risk Aggregation"]
    B --> R
    C --> R
    D --> R
    E --> R

    R --> L["Low Priority"]
    R --> M["Medium Priority"]
    R --> H["High Priority"]

    L --> Q["Standard Queue"]
    M --> Q2["Enhanced Review"]
    H --> Q3["Priority Human Investigation"]
```

Risk thresholds and weights should be configurable, documented, and tested for unintended bias.

---

## 10. Audit Trail and Explainability

An auditor should be able to reconstruct how a transaction was processed.

The system should retain:

- Original receipt reference.
- Extracted transaction data.
- Extraction confidence.
- Agent execution identifiers.
- Policy version.
- Financial validation results.
- Duplicate matching evidence.
- Anomaly indicators.
- Reviewer actions.
- Final disposition.
- Timestamps for important state transitions.

### Audit event example

```json
{
  "event_id": "evt_001",
  "transaction_id": "receipt_001",
  "event_type": "policy_evaluation_completed",
  "timestamp": "2026-12-23T12:00:00Z",
  "actor": "policy_rules_engine",
  "policy_id": "EXPENSE-MEALS-001",
  "policy_version": "1.0",
  "result": "review_required",
  "reason": "amount_exceeds_configured_limit"
}
```

### Event-driven audit architecture

```mermaid
flowchart TD
    AG["Agent Execution"]
    EV["Audit Event Producer"]
    BUS["Event Stream / Queue"]
    VAL["Event Validation"]
    DB[("Append-Only Audit Store")]
    IDX[("Audit Query Index")]
    UI["Audit History Interface"]

    AG --> EV
    EV --> BUS
    BUS --> VAL
    VAL --> DB
    DB --> IDX
    IDX --> UI
```

An append-only event design improves traceability. For stronger tamper evidence, implementations can introduce cryptographic event chaining, access-controlled retention, and independently verified integrity checks.

---

## 11. Data Model

A relational data model can separate receipts, extracted transactions, policy definitions, audit findings, and reviewer decisions.

### Entity relationship diagram

```mermaid
erDiagram
    USERS ||--o{ EXPENSE_REPORTS : submits
    EXPENSE_REPORTS ||--o{ RECEIPTS : contains
    RECEIPTS ||--|| TRANSACTIONS : produces
    TRANSACTIONS ||--o{ AUDIT_FINDINGS : generates
    POLICIES ||--o{ POLICY_EVALUATIONS : governs
    TRANSACTIONS ||--o{ POLICY_EVALUATIONS : evaluated_by
    TRANSACTIONS ||--o{ AGENT_EXECUTIONS : processed_by
    TRANSACTIONS ||--o{ AUDIT_EVENTS : records
    USERS ||--o{ REVIEW_DECISIONS : performs
    TRANSACTIONS ||--o{ REVIEW_DECISIONS : receives

    USERS {
        uuid user_id PK
        string role
        string organization_id
    }

    EXPENSE_REPORTS {
        uuid report_id PK
        uuid user_id FK
        string status
        datetime submitted_at
    }

    RECEIPTS {
        uuid receipt_id PK
        uuid report_id FK
        string storage_reference
        string file_hash
        datetime uploaded_at
    }

    TRANSACTIONS {
        uuid transaction_id PK
        uuid receipt_id FK
        string merchant
        date transaction_date
        decimal subtotal
        decimal tax
        decimal total
        string currency
    }

    POLICIES {
        uuid policy_id PK
        string policy_name
        string version
        datetime effective_from
    }

    POLICY_EVALUATIONS {
        uuid evaluation_id PK
        uuid transaction_id FK
        uuid policy_id FK
        string result
        string explanation
    }

    AGENT_EXECUTIONS {
        uuid execution_id PK
        uuid transaction_id FK
        string agent_name
        string execution_status
    }

    AUDIT_FINDINGS {
        uuid finding_id PK
        uuid transaction_id FK
        string finding_type
        string severity
        string evidence_reference
    }

    AUDIT_EVENTS {
        uuid event_id PK
        uuid transaction_id FK
        string event_type
        datetime created_at
    }

    REVIEW_DECISIONS {
        uuid decision_id PK
        uuid transaction_id FK
        uuid reviewer_id FK
        string decision
        string reviewer_comment
    }
```

---

## 12. API Architecture

A REST API can expose the primary auditing operations.

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/v1/receipts` | Upload a receipt |
| GET | `/api/v1/receipts/{id}` | Retrieve receipt metadata |
| POST | `/api/v1/audits` | Start an audit |
| GET | `/api/v1/audits/{id}` | Retrieve audit status |
| GET | `/api/v1/audits/{id}/findings` | Retrieve audit findings |
| GET | `/api/v1/audits/{id}/evidence` | Retrieve supporting evidence |
| GET | `/api/v1/policies` | List policies |
| POST | `/api/v1/policies` | Create a policy |
| PUT | `/api/v1/policies/{id}` | Update a policy |
| GET | `/api/v1/reviews` | Retrieve pending reviews |
| POST | `/api/v1/reviews/{id}/decision` | Record reviewer decision |
| GET | `/api/v1/audit-events/{id}` | Retrieve event history |

### Receipt submission request

```http
POST /api/v1/receipts
Content-Type: multipart/form-data
Authorization: Bearer <token>
```

### Example audit response

```json
{
  "audit_id": "audit_001",
  "transaction_id": "receipt_001",
  "status": "review_required",
  "results": {
    "extraction": "passed",
    "financial_validation": "passed",
    "policy_compliance": "exception",
    "duplicate_detection": "passed",
    "anomaly_detection": "review"
  },
  "next_action": "human_review"
}
```

API responses should use stable schemas, explicit error codes, authorization checks, and idempotency keys for operations that may be retried.

---

## 13. Security and Financial Data Governance

Receipt auditing involves sensitive business and potentially personal information.

Security must be considered throughout the system lifecycle.

### Security controls

- Authentication and role-based access control.
- Organization-level data isolation.
- Encryption in transit.
- Encryption at rest.
- Secure document storage.
- Short-lived access URLs.
- API request validation.
- File-type and file-size restrictions.
- Malware scanning.
- Secrets management.
- Audit logging.
- Retention and deletion policies.
- Access monitoring.

### Role-based permissions

| Role | Permissions |
|---|---|
| Employee | Submit and view own expenses |
| Manager | Review assigned expenses |
| Finance reviewer | Inspect findings and approve/reject |
| Auditor | Access authorized audit evidence |
| Administrator | Configure system and policies |

### AI-specific security

Receipts are untrusted input.

A receipt may contain text intended to manipulate an AI agent. OCR output and document contents must therefore be treated as data, not instructions.

Recommended controls:

1. Isolate document content from system instructions.
2. Restrict agent tool permissions.
3. Validate structured model output.
4. Prevent agents from modifying authoritative policies.
5. Require authorization for consequential actions.
6. Maintain provenance for model-generated findings.
7. Avoid sending unnecessary personal information to external model providers.

The AI agents should not possess unrestricted database or financial transaction privileges.

---

## 14. Human-in-the-Loop Review

Human review is a core governance feature.

The system should distinguish between routine transactions and transactions requiring additional attention.

### Review workflow

```mermaid
stateDiagram-v2
    [*] --> Submitted
    Submitted --> Processing
    Processing --> ExtractionReview: Low confidence
    Processing --> PolicyEvaluation: Extraction successful

    ExtractionReview --> Processing: Corrected data
    ExtractionReview --> Rejected: Invalid document

    PolicyEvaluation --> AutomatedChecks
    AutomatedChecks --> ReviewRequired: Exception detected
    AutomatedChecks --> Eligible: Checks satisfied

    ReviewRequired --> Approved: Reviewer approves
    ReviewRequired --> Rejected: Reviewer rejects
    ReviewRequired --> MoreInformation: Evidence requested

    MoreInformation --> ReviewRequired: Information received

    Eligible --> Approved: Authorized workflow

    Approved --> Completed
    Rejected --> Completed
    Completed --> [*]
```

### Reviewer capabilities

- View the original receipt.
- Inspect extracted fields.
- Compare extracted and calculated totals.
- View policy references.
- Inspect anomaly explanations.
- Correct extraction errors.
- Request missing documentation.
- Approve or reject an expense.
- Record a review comment.
- View historical decisions.

AI recommendations must remain distinct from human decisions in the data model and interface.

---

## 15. Frontend and User Experience

The proposed interface can be organized around five operational areas.

### 1. Audit dashboard

Provides a high-level overview:

- Total receipts processed.
- Pending reviews.
- Policy exceptions.
- Financial inconsistencies.
- Potential duplicates.
- Completed audits.

### 2. Receipt workspace

Displays:

- Uploaded receipt.
- OCR results.
- Merchant information.
- Transaction date.
- Line items.
- Subtotal, tax, and total.
- Confidence indicators.

### 3. Policy center

Displays:

- Active policy definitions.
- Expense limits.
- Category requirements.
- Effective dates.
- Policy versions.
- Approval conditions.

### 4. Review queue

Allows finance teams to prioritize:

- Low-confidence extraction.
- Policy violations.
- Missing evidence.
- Duplicate candidates.
- Unusual spending patterns.

### 5. Audit history

Displays:

- Agent execution history.
- Policy evaluations.
- Validation outcomes.
- Reviewer actions.
- Evidence references.
- Final disposition.

---

## 16. Suggested Technology Architecture

The precise framework selection should follow the implementation in the project source code.

The following is a reference stack rather than a claim that every component is already integrated.

| Component | Suggested technology | Responsibility |
|---|---|---|
| Mobile interface | React Native / Expo | Receipt capture |
| Web interface | React / TypeScript | Finance dashboard |
| API | Python / FastAPI | Backend services |
| Agent orchestration | LangGraph | Stateful agent workflows |
| LLM | Model-provider abstraction | Document reasoning |
| OCR | PaddleOCR / cloud OCR | Text extraction |
| Validation | Python / Decimal | Financial calculations |
| Policy engine | Python rules / OPA | Policy enforcement |
| Database | PostgreSQL | Transaction persistence |
| Cache | Redis | Temporary state |
| File storage | S3-compatible storage | Receipt documents |
| Similarity | Perceptual hashing / vector search | Duplicate investigation |
| Background jobs | Celery / task queue | Asynchronous processing |
| Monitoring | OpenTelemetry | Execution tracing |
| Testing | Pytest | Backend verification |

### Why separate the components?

The LLM should not be the authoritative source of financial truth.

A modular architecture makes it possible to replace the OCR provider, language model, database, or policy implementation without redesigning the entire auditing workflow.

---

## 17. Testing Strategy

A financial auditing system requires more than successful UI rendering.

Testing must cover extraction quality, arithmetic correctness, policy consistency, orchestration, and security.

### Unit tests

- Monetary calculations.
- Tax and total reconciliation.
- Currency validation.
- Merchant normalization.
- Policy threshold comparisons.
- Date validation.
- Duplicate fingerprint generation.

### Integration tests

- OCR to transaction normalization.
- Agent handoff.
- Policy retrieval and evaluation.
- Database persistence.
- Audit event creation.
- Review decision submission.

### Agent evaluation tests

- Incorrect merchant extraction.
- Ambiguous line items.
- Missing transaction dates.
- Low-confidence totals.
- Prompt injection in receipt text.
- Unsupported policy interpretations.
- Hallucinated evidence.
- Inconsistent structured outputs.

### Adversarial financial tests

- Altered receipt totals.
- Repeated receipt uploads.
- Similar receipts from legitimate separate transactions.
- Invalid currency codes.
- Negative transaction values.
- Missing tax information.
- Expired policies.
- Overlapping policy versions.

### Example test

```python
from decimal import Decimal

def test_receipt_total_validation():
    subtotal = Decimal("100.00")
    tax = Decimal("13.00")
    tip = Decimal("10.00")
    discount = Decimal("0.00")

    expected = subtotal + tax + tip - discount

    assert expected == Decimal("123.00")
```

### Evaluation metrics

| Metric | What it measures |
|---|---|
| Field extraction accuracy | Correctness of extracted fields |
| Total reconciliation accuracy | Financial calculation correctness |
| Policy classification accuracy | Correct rule application |
| Duplicate precision | Reliability of duplicate flags |
| Duplicate recall | Ability to identify known duplicates |
| Human escalation rate | Proportion requiring review |
| False-positive rate | Unnecessary exception flags |
| Agent failure rate | Failed or incomplete agent executions |
| Evidence completeness | Findings with supporting evidence |

---

## 18. Failure Handling and Reliability

AI systems must be designed to fail safely.

| Failure | Expected behavior |
|---|---|
| OCR unavailable | Retry or request manual extraction |
| LLM unavailable | Continue deterministic checks where possible |
| Policy unavailable | Hold the transaction |
| Database unavailable | Do not claim successful persistence |
| Low confidence | Escalate for review |
| Duplicate service unavailable | Mark duplicate check incomplete |
| Agent timeout | Retry with bounded attempts |
| Invalid model output | Reject and validate again |
| Conflicting policy versions | Escalate to policy administrator |

### Reliability principles

- Idempotent receipt submission.
- Bounded retries.
- Explicit execution states.
- Timeout management.
- Dead-letter handling.
- Transactional persistence.
- Structured error reporting.
- Observability across agent handoffs.

No transaction should be marked fully audited when a mandatory validation stage has failed or has not executed.

---

## 19. Deployment Architecture

A containerized deployment can separate the user interface, API, workers, and persistence services.

```mermaid
flowchart TB
    CLIENT["Web / Mobile Client"]
    GATEWAY["API Gateway"]

    subgraph APP["APPLICATION SERVICES"]
        API["FastAPI Service"]
        ORCH["Agent Orchestrator"]
        WORKER["Background Workers"]
        POLICY["Policy Service"]
        VALIDATOR["Financial Validator"]
    end

    subgraph INFRA["INFRASTRUCTURE"]
        QUEUE[("Task Queue")]
        POSTGRES[("PostgreSQL")]
        REDIS[("Redis")]
        OBJECT[("Object Storage")]
        EVENTS[("Audit Event Store")]
    end

    subgraph EXTERNAL["EXTERNAL SERVICES"]
        OCR["OCR Provider"]
        MODEL["LLM Provider"]
    end

    CLIENT --> GATEWAY
    GATEWAY --> API
    API --> QUEUE
    API --> OBJECT
    QUEUE --> WORKER
    WORKER --> ORCH
    ORCH --> OCR
    ORCH --> MODEL
    ORCH --> POLICY
    ORCH --> VALIDATOR
    ORCH --> POSTGRES
    ORCH --> REDIS
    ORCH --> EVENTS
```

### Environment separation

- Development: local test data and mocked external providers.
- Staging: integration tests and controlled test documents.
- Production: authenticated access, encrypted storage, monitoring, backups, and approved policy configurations.

Never use real financial documents as unrestricted development fixtures.

---

## 20. Implementation Roadmap

### Phase 1 — Document ingestion

- Receipt upload.
- Image and PDF validation.
- OCR integration.
- Structured extraction.
- Confidence reporting.

### Phase 2 — Financial intelligence

- Transaction normalization.
- Merchant classification.
- Decimal arithmetic.
- Total reconciliation.
- Required-field checks.

### Phase 3 — Policy-aware auditing

- Policy repository.
- Versioned policy definitions.
- Deterministic rule evaluation.
- Exception identification.
- Policy evidence references.

### Phase 4 — Multi-agent orchestration

- Agent orchestration.
- Specialized agent contracts.
- Execution tracking.
- Retry and timeout management.
- Structured handoffs.

### Phase 5 — Anomaly intelligence

- Duplicate detection.
- Similarity matching.
- Spending pattern analysis.
- Risk prioritization.
- Exception explanations.

### Phase 6 — Finance operations

- Review queue.
- Human approval workflow.
- Audit reports.
- Historical decision tracking.
- Exportable evidence.

### Phase 7 — Production readiness

- Security review.
- Permission enforcement.
- Monitoring.
- Load testing.
- Backup and recovery.
- Model evaluation.
- Policy governance.

---

## 21. Future Research and Development

Potential future directions include:

**Multimodal receipt understanding**

Combine OCR, layout analysis, image features, and language models to better understand complex receipts.

**Adaptive policy retrieval**

Retrieve the exact policy sections relevant to a transaction using metadata filtering and semantic search.

**Cross-document reconciliation**

Compare receipts against expense reports, purchase orders, invoices, and corporate card transactions.

**Graph-based financial relationships**

Represent relationships between merchants, employees, transactions, expense reports, and repeated submissions.

**Agent evaluation framework**

Build a repeatable evaluation harness measuring extraction accuracy, reasoning quality, policy adherence, and evidence completeness.

**Explainable anomaly detection**

Provide reviewers with the exact transaction features that contributed to a risk flag.

**Multi-currency support**

Introduce currency normalization, exchange-rate provenance, and transaction-date-aware conversion.

---

## 22. Engineering Principles

This project is guided by the following principles:

1. **Accuracy before autonomy:** Financial correctness is more important than maximizing automation.
2. **Bounded agents:** Every agent has a defined scope and explicit permissions.
3. **Policy over intuition:** Explicit organizational rules take precedence over model-generated interpretations.
4. **Evidence over assertions:** Findings must reference the information supporting them.
5. **Reproducibility:** Historical decisions must be explainable using their recorded inputs and policy versions.
6. **Human accountability:** Consequential financial decisions remain under authorized human governance.
7. **Fail-safe execution:** Missing validations cannot silently become successful audit results.
8. **Privacy by design:** Sensitive financial data must be protected throughout its lifecycle.

---

## 23. Conclusion

Policy-Aware Finance Receipt Auditor explores how specialized AI agents, document intelligence, deterministic financial validation, and executable policy controls can work together to modernize financial auditing.

The central contribution of this architecture is not simply automated receipt extraction.

It is the separation of responsibilities across an auditable decision pipeline:

- AI understands the document.
- Structured extraction organizes the transaction.
- Deterministic services verify the financial data.
- Policy controls evaluate compliance.
- Anomaly detection prioritizes investigation.
- Audit agents explain the findings.
- Human reviewers retain decision authority.

The result is a framework for building financial automation that is not only intelligent, but also explainable, traceable, and accountable.

---

## 24. License

Add the applicable project license before distributing or reusing this repository.

---

<p align="center">
  <strong>Policy-Aware Finance Receipt Auditor</strong>
  <br/>
  Intelligent Financial Auditing Through Specialized AI Agents
</p>
