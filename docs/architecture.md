# Claimora — proposed AWS architecture

Claimora is designed on AWS so sensitive health documents are processed securely, models run at claim volume, and every decision is traceable for audits.

## Request flow

1. Claim + documents
2. Amazon S3
3. Textract
4. Comprehend Medical
5. SageMaker AI
6. DynamoDB
7. Reviewer decision
8. Bedrock explanation

## Services

### Amazon Textract

**Role:** Read claim documents

Extracts text, tables and form fields from scanned and digital claim forms, invoices and reports so each line can be checked.

### Amazon Comprehend Medical

**Role:** Identify services and conditions

Identifies medical services, medications and conditions in free-text descriptions so they can be matched to tariffs and benefit rules.

### Amazon SageMaker AI

**Role:** Score duplicates and patterns

Hosts models that detect possible duplicates and unusual billing patterns, trained and evaluated on reviewer-confirmed outcomes.

### Amazon S3

**Role:** Store claims securely

Holds claim documents encrypted at rest with strict access policies, object versioning and retention rules agreed with each payer.

### AWS Lambda

**Role:** Run the claims pipeline

Coordinates extraction, rule checks and scoring for each claim and routes it to the right review queue.

### Amazon DynamoDB

**Role:** Keep findings and decisions

Stores structured claim lines, flags, reviewer decisions and audit events with fast reads for the workspace.

### Amazon Bedrock

**Role:** Draft provider explanations

Drafts clear, provider-facing explanations of adjustments based on the reviewer's decision and the rule applied, always edited before sending.

## Principles

- **Health data protected** — Encrypted, access-controlled and kept in the region agreed with each payer.
- **Rules are visible** — Every check names the contract term or benefit rule it applied.
- **Scales with claims** — Serverless processing absorbs month-end peaks.

## Safeguards

- **Reviewers decide** — Claimora never approves or denies a claim on its own. A human reviewer makes every payment decision.
- **Explained flags** — Each flag names the line, the rule and the evidence, so reviewers and providers can check it.
- **No clinical judgement** — Claimora checks billing against contracts. It does not judge whether care was medically appropriate.
- **Confidential by default** — Member health data is encrypted, minimised and access-logged throughout.

## MVP scope

We start with a high-volume claim type such as outpatient care. Claimora extracts and checks each claim against your tariffs and benefits, and your reviewers make every decision — so we can measure turnaround and consistency.

- Claim and document upload
- Line-level extraction
- Tariff and benefit checks
- Duplicate flags
- Reviewer decision workflow
