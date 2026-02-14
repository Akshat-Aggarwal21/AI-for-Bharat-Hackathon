# Design Document: WERP (Welfare Eligibility Rejection Predictor)

## Positioning Statement

WERP is not a scheme management platform and not a citizen service portal.

It is a behavioral infrastructure layer placed before government submission systems.

Current digital governance infrastructure verifies identity and eligibility but does not model administrative judgment.
As a result, citizens interact with the state through repeated rejection cycles rather than guided correction.

WERP introduces a pre-submission verification reasoning layer that allows citizens to understand administrative expectations before entering the official workflow.

The system does not change approval rules, automate decisions, or replace officers.

It changes the interaction pattern between citizens and the verification process.

Instead of discovering requirements after rejection, citizens learn them before submission.

WERP therefore functions as:

a rehearsal environment for governance interaction rather than a decision system.


## Decision Modeling Philosophy

India’s digital governance stack verifies identity, stores documents, and accepts applications — but it does not verify administrative acceptability.

Current infrastructure layers:

• Identity layer — confirms who the citizen is
• Document layer — confirms documents exist
• Portal layer — accepts submission

Missing layer:

• Verification reasoning layer — determines whether an application survives human scrutiny

Most rejections are not eligibility failures.
They are interpretation failures.

Two citizens with identical eligibility can receive different outcomes because human officers evaluate plausibility, consistency, and credibility across documents. This evaluation is experiential, contextual, and dynamic — it cannot be expressed as deterministic rules.

As a result, citizens repeatedly enter rejection loops:
submit → wait → reject → guess → resubmit

WERP introduces a new infrastructure stage before submission:

administrative simulation

The system models how applications are interpreted by verification authorities.
Instead of checking whether a citizen qualifies, it estimates whether the application will be trusted.

This converts the workflow from:

trial-and-error governance
to
predict-and-correct governance

WERP is not an automation tool and not an eligibility calculator.
It is a pre-submission verification layer that reduces administrative friction between citizens and the state.

The goal is not faster processing.

The goal is fewer failed interactions.

## System Architecture Overview

WERP transforms government application processing from reactive rejection handling to proactive risk assessment. The architecture implements a seven-stage pipeline that mirrors officer decision-making while maintaining explainability and fairness.

## Prototype Scope and Operational Assumptions

This design document describes the full conceptual architecture of WERP.
However, the hackathon implementation demonstrates a constrained operational slice to validate feasibility.

The prototype operates under the following controlled assumptions:

• Single scheme workflow (scholarship or welfare)
• 3–5 document types
• Simulated historical dataset (synthetic approval records)
• Regional deployment in a single AWS region
• Batch training on small dataset instead of continuous retraining
• No government system integration — standalone pre-check service

The objective of the prototype is not scale but behavioral validation:

Can administrative rejection patterns be learned and explained before submission?

The large-scale architecture exists to show deployability.
The prototype exists to prove the hypothesis.


### End-to-End Pipeline

**Stage 1: Citizen Interaction** → Citizen uploads documents through web/mobile/voice interface

**Stage 2: Document Ingestion** → Secure storage, versioning, processing queue

**Stage 3: Document Intelligence** → OCR, entity extraction, semantic understanding

**Stage 4: Consistency Analysis** → Cross-document reasoning, temporal validation, inconsistency detection

**Stage 5: Approval Probability Prediction** → ML models trained on historical patterns predict rejection risk

**Stage 6: Explainability Generation** → SHAP analysis, natural language explanations, correction suggestions

**Stage 7: Human Review** → Citizen reviews predictions, implements suggestions, makes informed submission decision

This is NOT a linear sequence but an iterative loop—citizens modify applications and receive updated predictions in real-time.

## Architectural Priority Map

Not all system components contribute equally to WERP’s core value.

WERP is primarily a reasoning system, not a storage or compute system.

The architecture is divided into three conceptual layers:

### Cognitive Layer (Core Innovation)

Responsible for modeling administrative reasoning:

• Cross-document consistency analysis
• Approval probability modeling
• Risk factor attribution (SHAP)
• Natural language explanation generation

If removed, WERP loses its purpose.

### Interpretation Layer (AI Enablement)

Transforms unstructured documents into machine-understandable facts:

• OCR and entity extraction
• Entity normalization and linking
• Semantic validation

If degraded, WERP becomes inaccurate.

 ### Infrastructure Layer (Operational Reliability)

Supports scale, reliability, and security:

• Storage, compute, orchestration, monitoring, security

If removed, WERP stops running — but still conceptually exists.

Therefore, infrastructure decisions are implementation choices,
while reasoning components define the system’s intellectual contribution.


## AWS Service Architecture

### Amazon S3

**Role in WERP**: Primary storage for 2.5-5 billion citizen documents, model artifacts, and audit logs.

**Why normal file systems fail**: At petabyte scale, traditional storage requires manual capacity planning, complex backup strategies, and cannot guarantee 99.999999999% durability. Government documents must survive hardware failures and disasters without loss.

**Why S3 specifically**: Automatic multi-facility replication provides durability guarantee critical for legal retention requirements. Lifecycle management automatically transitions old documents to cheaper tiers (50-80% cost reduction) without manual intervention. Event notifications trigger Lambda on upload, enabling real-time processing without polling. Versioning preserves all document versions for audit trails.



### AWS Lambda

**Role in WERP**: Serverless compute for document processing, API endpoints, real-time prediction serving, and orchestration logic across 50+ functions.

**Why EC2/containers fail**: WERP has 10x load spikes during scholarship deadlines with low overnight usage. Pre-provisioning EC2 for peak wastes 70-80% capacity during normal periods. Manual scaling cannot react fast enough to sudden spikes.

**Why Lambda specifically**: Scales from zero to thousands of concurrent executions automatically without capacity planning. Pay-per-100ms pricing means government pays only for actual usage—$0 cost at zero load. Event-driven integration with S3, DynamoDB, Step Functions enables reactive architecture where document upload automatically triggers processing pipeline. Sub-second cold starts meet 10-second latency target.


### Amazon Textract

**Role in WERP**: Extracts structured data (key-value pairs, tables, handwriting) from government documents varying in format, quality, and language.

**Why generic OCR fails**: Tesseract returns raw text without understanding document structure. Government forms are semi-structured—"Name: Rajesh Kumar" is a key-value pair, not just text. Extracting this requires parsing logic that breaks when formats change across states. Handwriting recognition (critical for rural applications) requires specialized models Tesseract lacks. Accuracy on poor scans is 70-80%, insufficient for automation.

**Why Textract specifically**: Trained on millions of real-world forms including government documents—automatically extracts key-value pairs, tables, and form fields without manual parsing. Handwriting recognition handles cursive and print (85-90% accuracy on Indian samples). Supports Hindi and regional languages natively. Confidence scores per field enable flagging low-confidence extractions (<0.7) for human review. Async processing handles large documents without Lambda timeouts.


### Amazon Bedrock (Claude)

**Role in WERP**: Powers semantic reasoning for cross-document consistency checks and generates natural language explanations adapted to user literacy level and language.

**Why rule-based systems fail**: Consistency rules are context-dependent—"address mismatch" may be legitimate (moved recently) or problematic (fraud). Rules cannot capture this nuance. Detecting that "applicant claims to be farmer but address is in urban high-rise" requires semantic understanding rules cannot encode. Explanation generation with 150 features and their interactions is combinatorially infeasible with templates.

**Why Bedrock specifically**: Claude's reasoning capabilities identify subtle inconsistencies by understanding context (occupation-address plausibility, temporal logic, income-asset consistency). Generates contextual, empathetic explanations adapted to user profile—simple vocabulary for low-literacy users, detailed quantitative explanations for literate users. Handles 12 languages without separate translation pipelines. Pay-per-token pricing (~$0.01 per application) is cost-effective compared to 24/7 GPU instances ($10K+/month). Data stays within AWS India regions, meeting data residency requirements.


### Amazon SageMaker

**Role in WERP**: End-to-end ML platform for training approval prediction models on 10M+ historical applications, hyperparameter tuning, multi-model hosting (50+ scheme-specific models), and drift detection.

**Why self-managed ML fails**: Training gradient boosting models on 10M+ applications requires distributed computing. Self-hosting requires expertise in distributed training frameworks, GPU cluster management, and model optimization. Hyperparameter tuning with 10+ parameters takes weeks manually. Hosting 50+ models on dedicated endpoints is prohibitively expensive.

**Why SageMaker specifically**: Distributed training automatically partitions data and coordinates across instances, reducing training time from days to hours. Automatic Model Tuning uses Bayesian optimization to find optimal hyperparameters in 2-3 days vs weeks of manual tuning. Multi-model endpoints host 50+ scheme-specific models on single endpoint (80% cost reduction vs dedicated endpoints). Model Monitor detects data drift and accuracy degradation automatically—critical as approval patterns change due to policy updates. Managed spot training reduces costs by 70-90% using spot instances with automatic checkpointing.


### AWS Step Functions

**Role in WERP**: Orchestrates 15-step document processing pipeline with parallel execution, error handling, long-running workflows (batch retraining), and human-in-the-loop (officer review).

**Why custom orchestration fails**: Chaining Lambda functions manually creates tight coupling and complex error handling. Parallel processing (OCR 5 documents simultaneously) requires coordinating invocations and aggregating results. Long-running workflows exceed Lambda's 15-minute timeout. Human-in-the-loop requires polling or complex state management.

**Why Step Functions specifically**: Declarative workflow definition (JSON-based state machine) makes 15-step pipeline visible and maintainable without code. Parallel state reduces latency from 75 seconds (sequential) to 15 seconds (parallel processing). Built-in retry logic with exponential backoff handles transient Textract/Bedrock failures automatically. Supports workflows up to 1 year for monthly retraining (4-6 hours). Task Token pattern enables pausing workflow for officer decision, resuming automatically on callback. Native integration with 200+ AWS services eliminates Lambda wrapper functions.


### Amazon DynamoDB

**Role in WERP**: Primary database for application metadata, user profiles, prediction results, and real-time state management with single-digit millisecond latency at any scale.

**Why RDS fails**: WERP's 500M applications/year with real-time updates require massive write throughput. RDS requires vertical scaling (limited) or manual sharding (complex). Latency degrades as data grows beyond tens of millions of rows. Access patterns are key-value lookups (get application by ID), not complex JOINs—RDS's relational features are unnecessary overhead.

**Why DynamoDB specifically**: Scales horizontally to millions of requests/second without manual sharding. Single-digit millisecond latency at any scale meets 10-second response target. On-Demand pricing charges per request with no minimum capacity—handles 10x spikes during deadlines without pre-provisioning. Streams capture all data changes and trigger Lambda for analytics aggregation and audit logging in real-time. Global Tables provide multi-region replication for disaster recovery. Schema-less design accommodates 50+ schemes with varying metadata without ALTER TABLE migrations.


### Amazon Transcribe + Amazon Polly

**Role in WERP**: Enable low-literacy citizens to interact via voice in 12 regional languages—convert voice queries to text, process, generate responses, convert back to voice.

**Why custom voice solutions fail**: Building ASR, NLU, and TTS for 12 languages requires training on language-specific datasets, acoustic model tuning, pronunciation dictionaries, and voice talent recording. Indian languages have dialectal variations—single Hindi ASR doesn't work for all regions. Building this infrastructure for 12 languages is prohibitively expensive.

**Why Transcribe + Polly specifically**: Transcribe provides ASR for Indian languages with Indian accent support and code-mixing (Hindi-English mixing). Custom vocabulary handles domain-specific terms (scheme names, document types), improving accuracy from 85% to 92%. Streaming API enables real-time transcription. Polly's neural TTS generates natural-sounding speech with proper intonation—critical for low-literacy users who rely entirely on voice. SSML controls speech parameters (pauses, emphasis, speed) to improve comprehension.


### Amazon CloudWatch + AWS X-Ray

**Role in WERP**: Centralized logging, monitoring, alerting, and distributed tracing across 50+ Lambda functions, 10+ SageMaker endpoints, and Step Functions workflows.

**Why custom monitoring fails**: At WERP's scale (500M applications/year, 50+ Lambda functions), custom monitoring becomes a system unto itself. Correlating logs across distributed components requires distributed tracing infrastructure. Storing and querying terabytes of logs requires specialized databases.

**Why CloudWatch + X-Ray specifically**: CloudWatch integrates automatically with all AWS services—Lambda, API Gateway, SageMaker send logs and metrics without configuration. Logs Insights provides SQL-like queries for debugging ("find all applications with prediction score <30% in last hour"). Alarms trigger automated responses (error rate >5% triggers alert, accuracy drop >5% triggers retraining). X-Ray traces end-to-end request flow (API Gateway → Lambda → Step Functions → SageMaker → Bedrock), showing latency breakdown per service—critical for identifying bottlenecks and meeting 10-second target.


### AWS IAM + KMS + CloudTrail + GuardDuty

**Role in WERP**: Protect citizen PII through fine-grained access control, encryption, audit logging, and threat detection.

**Why application-level security fails**: Implementing authentication, authorization, encryption, and audit logging in application code is error-prone. Each Lambda function would need to verify identity, check permissions, encrypt data, and log access—duplicating security logic across 50+ functions creates gaps.

**Why IAM + KMS + CloudTrail + GuardDuty specifically**: IAM provides centralized authentication and authorization—OCR Lambda can read S3 and invoke Textract but cannot access DynamoDB (principle of least privilege). Temporary credentials (STS) expire after 1 hour, reducing credential theft risk. KMS provides centralized encryption key management—keys never leave HSMs, automatic rotation every 90 days. CloudTrail logs all API calls (who, what, when) with immutable logs stored in separate account—attacker cannot delete audit trail. GuardDuty uses ML to detect threats (compromised credentials, privilege escalation, data exfiltration) and triggers automated response (disable credentials, alert security team).


## AI Decision Pipeline

The AI pipeline transforms raw application data into actionable rejection risk intelligence through six interconnected stages.

### Stage 1: Document Ingestion and Preprocessing

**Input**: Raw documents (PDFs, images) uploaded by citizen

**Output**: Cleaned, normalized documents ready for OCR

**Process**:
- API Gateway generates pre-signed S3 URL for direct upload (bypasses Lambda's 6MB limit)
- Lambda validates format, size, count; performs virus scanning (ClamAV)
- Image preprocessing for poor-quality scans: deskewing, denoising, contrast enhancement, binarization
- Lightweight CNN (MobileNet) classifies document type (Aadhaar, PAN, income certificate) for type-specific OCR
- Preprocessing improves Textract accuracy from 85% (raw scans) to 95% (preprocessed)

**Why this matters**: OCR accuracy depends on document quality. Preprocessing is the difference between automated processing and manual review.


### Stage 2: Entity Extraction

**Input**: Preprocessed documents in S3

**Output**: Structured entities (name, DOB, address, income) with confidence scores

**Process**:
- Step Functions orchestrates parallel Textract jobs for all documents
- Textract extracts key-value pairs, tables, raw text with confidence scores
- Custom NER model (multilingual BERT fine-tuned on 500K government documents) extracts domain-specific entities: PERSON, DATE, ADDRESS, INCOME, OCCUPATION, DOCUMENT_ID (Aadhaar, PAN)
- Entity normalization: standardize name variations ("Rajesh Kumar" vs "R. Kumar"), parse multiple date formats, geocode addresses, validate Aadhaar checksums
- Entity linking across documents: "Rajesh Kumar" in Aadhaar, "R Kumar" in income certificate identified as same person using string similarity + contextual similarity
- Low-confidence entities (<0.7) flagged for human review

**Mathematical Representation**:

For document d, entity extraction produces:
E(d) = {(e₁, t₁, c₁), (e₂, t₂, c₂), ..., (eₙ, tₙ, cₙ)}

Where:
- eᵢ = entity value (e.g., "Rajesh Kumar")
- tᵢ = entity type (e.g., PERSON)
- cᵢ = confidence score ∈ [0,1]

**Why this matters**: Structured entities enable semantic reasoning. Without entity extraction, documents are opaque blobs.


### Stage 3: Cross-Document Consistency Analysis

**Input**: Entities from all documents in application

**Output**: Consistency flags (critical, major, minor) with explanations

**Process**:

**Rule-Based Consistency Checks**:
- Name consistency: Compute pairwise similarity, flag if <80% similarity across documents (CRITICAL)
- Address consistency: Normalize to PIN code level, flag if different states without explanation (MAJOR)
- Date consistency: Build temporal graph, flag if order violated (income certificate dated before employment start) (MAJOR)
- Income-occupation consistency: Check if income is plausible for occupation using statistical model (>2 std deviations from mean) (MAJOR)
- Asset-income consistency: Check if asset value consistent with income using wealth accumulation model (MAJOR)

**Semantic Reasoning with Bedrock**:
- For complex inconsistencies rules cannot capture, invoke Claude with prompt: "Given these extracted facts: [entities], identify logical inconsistencies or implausible claims"
- Claude identifies subtle issues: "Applicant claims to be farmer but address is in urban high-rise building"
- LLM output parsed and added to consistency flags

**Confidence-Weighted Flagging**:
- Flag confidence = min(entity1_confidence, entity2_confidence) × rule_confidence
- Low-confidence entities produce low-confidence flags

**Mathematical Representation**:

For application A with documents D and entities E:

Consistency score C(A) = 1 - (Σ wᵢ × sᵢ) / W

Where:
- wᵢ = weight of inconsistency i (CRITICAL=1.0, MAJOR=0.5, MINOR=0.2)
- sᵢ = severity score ∈ [0,1]
- W = maximum possible weighted inconsistency

C(A) ∈ [0,1] where 1 = perfectly consistent, 0 = maximally inconsistent

**Why this matters**: Officers reject applications due to inconsistencies portals don't detect. This stage replicates officer's cross-document reasoning.


### Stage 4: Historical Approval Modeling

**Input**: Application features (entities, consistency scores, metadata)

**Output**: Approval probability P(approval | application) with confidence interval

**Feature Engineering** (150 features):
- Applicant features (50): demographics, location, employment, income, education, family
- Document features (30): completeness, quality, recency, consistency
- Application features (20): scheme, timing, history, modifications
- District features (10): historical approval rate, processing time, workload
- Cross-feature interactions (40): income × occupation, document_quality × completeness

**Model Architecture**: Ensemble of three models

**Model 1: XGBoost**
- Primary model for tabular data
- 500 trees, max_depth=8, learning_rate=0.05
- Trained on 10M historical applications
- Provides feature importance for explainability

**Model 2: Logistic Regression**
- Interpretable baseline with L1 regularization
- Provides calibrated probabilities
- Sanity check for XGBoost

**Model 3: TabNet**
- Deep learning for complex patterns
- Attention mechanism for feature importance
- Handles high-cardinality categoricals (district, scheme)

**Ensemble**: Weighted average (XGBoost=0.5, LogReg=0.2, TabNet=0.3)

**Training Process** (Monthly on SageMaker):
- Extract last 12 months of applications with officer decisions
- Split: 70% train, 15% validation, 15% test
- Handle class imbalance with SMOTE or class weights
- Hyperparameter tuning with Bayesian optimization (50 trials)
- Apply fairness constraints if demographic disparity >10%

**Uncertainty Quantification**:
- Confidence interval from ensemble disagreement
- If models agree (predictions within 5%), confidence is high
- If models disagree (predictions differ by >20%), confidence is low
- CI = [mean - 2×std, mean + 2×std] across ensemble

**Mathematical Representation**:

P(approval | A) = w₁·M₁(x) + w₂·M₂(x) + w₃·M₃(x)

Where x ∈ ℝ¹⁵⁰ are features, Mᵢ are models, wᵢ are weights

**Why ensemble**: Single models overfit or have blind spots. Ensemble combines XGBoost's accuracy, LogReg's interpretability, TabNet's deep learning power. Disagreement signals uncertainty.


### Stage 5: Risk Factor Identification

**Input**: Prediction probability, model internals, application features

**Output**: Ranked list of risk factors with contribution scores

**Process**:

**SHAP (SHapley Additive exPlanations)**:
- Compute SHAP values for this application
- SHAP value for feature i = contribution of feature i to prediction
- Negative SHAP = decreases approval probability (risk factor)
- SHAP values sum to difference between prediction and baseline

**Risk Factor Ranking**:
- Extract features with negative SHAP values
- Rank by absolute SHAP value (magnitude of impact)
- Group related features (all address-related features)
- Select top 5 risk factors for explanation

**Risk Factor Categories**:
- Document quality risks: Low OCR confidence, missing documents, expired certificates
- Consistency risks: Name mismatch, address inconsistency, income-occupation mismatch
- Eligibility risks: Income above threshold, age outside range
- Credibility risks: Self-employment without supporting evidence, asset-income inconsistency
- District pattern risks: Application profile differs from typical approved applications

**Contribution Quantification**:
- Absolute contribution: |SHAP value| / Σ|SHAP values| × 100%
- Relative contribution: How much probability would improve if risk eliminated

**Counterfactual Analysis**:
- For top risk factors, compute counterfactuals: "If you add bank statement, approval probability would increase from 45% to 65%"
- Use model to predict with modified features
- Identify minimal changes that significantly improve probability

**Mathematical Representation**:

SHAP value for feature i:
φᵢ(x) = Σ [P(x_S∪{i}) - P(x_S)] / (|S|!(|F|-|S|-1)! / |F|!)

Risk factors R = {i : φᵢ(x) < 0}, ranked by |φᵢ(x)|

**Why SHAP**: Provides theoretically grounded feature importance with local accuracy and consistency properties. Enables faithful explanations.


### Stage 6: Explanation Generation

**Input**: Risk factors with SHAP values, application context, user profile

**Output**: Natural language explanations in user's language

**Process**:

**Prompt Engineering for Bedrock (Claude)**:
```
You are explaining application rejection risks to a citizen applying for [scheme_name].

Application details:
- Applicant: [name], [age], [occupation]
- Approval probability: [probability]%
- Confidence interval: [lower]% to [upper]%

Risk factors (ranked by impact):
1. [risk_factor_1]: contribution = [percentage]%
2. [risk_factor_2]: contribution = [percentage]%

Generate explanation in [language] at [literacy_level] level:
- Explain each risk factor in simple terms
- Explain why it matters for approval
- Suggest specific actions to address it
- Be empathetic and encouraging
```

**Structured Explanation Format**:

**Overall Assessment**: "Your application has [risk_level] rejection risk with [probability]% approval probability"

**Risk Factor Explanations** (for each of top 3-5):
- What: "Your income certificate is dated before your employment start date"
- Why it matters: "Officers check if income proof timing makes sense"
- Impact: "This contributes 25% to your rejection risk"
- How to fix: "Get new income certificate dated after employment start"
- Expected improvement: "This would increase probability from 45% to 65%"

**Multilingual Translation**:
- Generate in English first (better model performance)
- Translate to target language using Bedrock or Amazon Translate

**Voice-Friendly Formatting**:
- Shorter sentences, avoid numbers, conversational tone
- Pause markers for natural speech synthesis

**Explanation Validation**:
- Faithfulness check: Ensure explanation matches SHAP values
- Clarity check: Readability score (target: Grade 8 level)

**Why LLM for explanation**: Rule-based templates are rigid and don't adapt to context. LLMs generate contextual, empathetic explanations considering user profile, risk factor combinations, and scheme specifics.


## Scheme-Agnostic Design

WERP's core value is horizontal scalability across all government schemes without per-scheme customization.

### Scheme Metadata Framework

**Scheme Configuration** (DynamoDB):
```json
{
  "scheme_id": "NSP_POST_MATRIC_SC",
  "eligibility_rules": {
    "age_min": 18, "age_max": 25,
    "income_max": 250000,
    "caste_categories": ["SC"]
  },
  "required_documents": [
    {"type": "caste_certificate", "mandatory": true},
    {"type": "income_certificate", "mandatory": true}
  ],
  "model_id": "scholarship_model_v2"
}
```

**Why this works**: Eligibility rules and document requirements are configuration, not code. New schemes added by inserting configuration, not deploying code. Enables non-technical administrators to onboard schemes.

### Transfer Learning Architecture

**Problem**: New schemes have limited historical data. Training scheme-specific models requires thousands of applications.

**Solution**: Multi-task learning with scheme embeddings

**Architecture**:
1. Shared feature extractor: Neural network learns general patterns across all schemes (3 layers, 256 units)
2. Scheme embedding layer: Each scheme has learnable embedding (64 dimensions) capturing scheme characteristics
3. Scheme-specific heads: Final prediction layers per scheme (2 layers, 64 units)

**Training**: Train on all schemes simultaneously. Shared layers learn cross-scheme patterns (document consistency matters for all). Scheme embeddings learn scheme-specific patterns (scholarship schemes stricter on income verification).

**Cold Start**: New scheme starts with zero-shot prediction using shared layers only. After 100 applications, fine-tune scheme-specific head. After 1000 applications, matches dedicated model accuracy.

**Why this works**: Most approval patterns are universal. Scheme-specific patterns captured by lightweight heads. Enables 75%+ accuracy even for new schemes with <100 applications.

### Dynamic Validation Engine

**Challenge**: Each scheme has different validation rules. Hardcoding doesn't scale.

**Solution**: Rule engine with declarative rule specification (JSON-based)

**Rule Format**:
```json
{
  "rule_id": "income_threshold_check",
  "condition": {
    "field": "declared_income",
    "operator": "less_than_or_equal",
    "value": {"source": "scheme_config", "path": "eligibility_rules.income_max"}
  },
  "severity": "critical",
  "message_template": "Your income (₹{declared_income}) exceeds limit (₹{income_max})"
}
```

**Why this works**: Declarative rules separate policy from code. Policy changes are configuration updates, not code deployments.


## Explainability Engine

Explainability operates at three levels: technical (auditors), detailed (officers), simple (citizens).

### Multi-Level Explanation Architecture

**Level 1: Technical** (for auditors, ML engineers)
- Raw SHAP values for all features
- Model internals (tree structures, weights, attention maps)
- Calibration curves, fairness metrics

**Level 2: Detailed** (for officers)
- Top 10 risk factors with contribution percentages
- Comparison with typical approved applications in district
- Historical precedents, confidence intervals

**Level 3: Simple** (for citizens)
- Overall risk assessment (high/moderate/low)
- Top 3 risk factors in plain language
- Actionable suggestions with expected impact

### Explanation Consistency Guarantees

**Validation Checks**:
1. Faithfulness: SHAP values must align with explanation
2. Completeness: Top risk factors must be explained
3. Actionability: Suggestions must be feasible
4. Consistency: Explanations update consistently as citizen modifies application

**Implementation**: Lambda validates explanations before storing. Invalid explanations trigger re-generation.

### Counterfactual Explanation Generation

**Algorithm**:
1. Identify actionable features (citizen can change)
2. Generate candidate counterfactuals (simulate changes)
3. Predict counterfactual outcomes (new probability)
4. Rank by cost-benefit ratio
5. Present top 3-5 with highest impact and feasibility

**Example**:
- "Add bank statement" → 65% probability (+20%) [Easy]
- "Get recent income certificate" → 70% probability (+25%) [Medium]
- "Add domicile certificate" → 50% probability (+5%) [Hard]

**Why this matters**: Transforms passive risk assessment into active guidance.

## Citizen Interaction Flow (Operational Behavior)

This section describes what physically happens when a citizen uses WERP for the first time.

### Step 1 — Upload Phase

Citizen uploads required documents for a scheme.

System immediately performs passive validation:

• Document type recognition
• Image readability estimation
• Field extraction confidence scoring

If document quality is too poor to interpret, the system blocks analysis and requests re-capture instead of producing misleading results.

Purpose: Prevent false predictions caused by unreadable inputs.

### Step 2 — Interpretation Phase

WERP constructs a structured identity profile by merging information across documents.

The system does NOT yet judge approval probability.

Instead it resolves:

• Which name variants refer to the same person
• Which address represents current residence
• Which dates form a consistent life timeline
• Whether documents logically belong to one applicant

If identity resolution fails, WERP flags identity ambiguity risk instead of continuing prediction.

Purpose: Avoid giving confidence scores when the application itself is semantically unclear.

### Step 3 — Administrative Simulation Phase

The system simulates a verification officer review.

It checks:

• Temporal plausibility
• Economic plausibility
• Documentation credibility
• Typical approval patterns for similar applicants

WERP produces a rejection risk score only after interpretation certainty crosses threshold.

Key Principle:
WERP predicts human doubt, not rule violation.

### Step 4 — Explanation Phase

Instead of showing a score first, the system shows:

What the officer will question

Why they will question it

What evidence would remove the doubt

Only after explanation does it show probability.

This prevents users from blindly chasing a number and instead guides correction behavior.

### Step 5 — Iterative Correction Loop

Citizen updates documents or adds supporting proof.

WERP recomputes risk incrementally rather than restarting analysis.

The system highlights which risk factors disappeared and which remain.

Behavioral Goal:
Users learn how administrative decisions are made.

### Step 6 — Submission Decision

WERP never blocks submission.

Instead it records:

• Final predicted risk
• Whether citizen proceeded despite warning

This data becomes feedback for improving the reasoning model.

Operational Outcome

The citizen does not experience a prediction tool.

They experience a rehearsal of government verification.


## Governance Layer

WERP operates as advisory system, not decision-making system. This is enforced through technical controls and workflow design.

### Human-in-the-Loop Architecture

**Advisory-Only Enforcement**: WERP never auto-approves or auto-rejects. System provides probability scores, but final submission decision rests with citizen and final approval decision rests with officer.

**Citizen Workflow**: Upload → Analyze → Review assessment → Modify application → Confirm submission despite warnings → Submit to officer. WERP never prevents submission—even 5% probability applications can be submitted.

**Officer Workflow**: Receive application with WERP assessment → Review independently → Make decision → Can override WERP (approve despite low score, reject despite high score) → Provide justification → Decision recorded with WERP score and justification.

**Override Tracking**: All officer overrides logged for: (1) Audit trail, (2) Training data for model improvement, (3) Bias detection.

**Accountability Framework**: Clear separation—WERP provides information, humans make decisions. If application wrongly rejected, accountability lies with officer, not AI.

### Appeal and Contestation Mechanism

**Citizen Appeal**: Contest through web interface → Lambda validates → Flag for human review → Admin reviews within 7 days → If valid, model updated.

**Bias Reporting**: Separate mechanism for discrimination concerns → Investigation workflow → Analyze approval distribution across demographics → If bias detected (>10% disparity), retrain with fairness constraints.

**Feedback Loop**: Contested predictions analyzed quarterly. Patterns inform model improvements.


## Scalability

WERP scales from pilot (10K applications) to national deployment (500M applications/year) without architectural changes.

### Horizontal Scaling Strategy

**Serverless Components**: Lambda, API Gateway, DynamoDB, S3, Textract, Bedrock, Polly scale automatically. During scholarship deadlines, request volume spikes 10-20x—services handle without manual intervention.

**SageMaker Auto-Scaling**: Target tracking policy maintains p95 latency <500ms. When latency exceeds target, SageMaker adds instances automatically.

**DynamoDB On-Demand**: Scales read/write capacity automatically. During peak hours, write throughput spikes 5-10x—DynamoDB scales transparently.

**Step Functions Concurrency**: Supports unlimited concurrent executions. Processes 100K applications simultaneously during deadlines.

### Load Distribution

**Multi-Region Deployment**: Mumbai and Hyderabad regions for disaster recovery and load distribution. API Gateway routes to nearest region (latency-based routing). If one region fails, traffic fails over automatically.

**CloudFront CDN**: Static assets cached in edge locations across India. Reduces latency for remote areas. Provides DDoS protection.

**DynamoDB Global Tables**: Active-active replication across regions with <1 second lag. If Mumbai fails, Hyderabad has complete data.

### Peak Load Handling

**Scholarship Season**: 10M applications in 2 months (July-August). Serverless architecture handles without pre-provisioning. Lambda scales to 10,000+ concurrent executions, DynamoDB to 100,000+ writes/second, S3 to 1M+ uploads/hour.

**Cost Optimization**: During off-peak, costs drop proportionally. Pay-per-use model aligns costs with usage—no wasted capacity.


## Failure Handling

### Transient Failure Handling

**Automatic Retries**: Step Functions retries failed steps with exponential backoff. Textract failures resolve within 3 retries (2-second initial delay, 2x backoff).

**Circuit Breaker**: Lambda implements circuit breaker for external calls. If SageMaker fails 5 times consecutively, circuit opens—requests fail fast. After 60 seconds, allows test request. Prevents cascading failures.

**Graceful Degradation**: If ML models unavailable, fall back to rule-based risk assessment (70% accuracy vs 85% ML). Fallback is transparent with note "Using simplified analysis due to temporary service issue."

### Persistent Failure Handling

**Dead Letter Queues**: Failed Lambda invocations sent to SQS DLQ for investigation. Prevents silent failures.

**Manual Review Queue**: Applications failing automated processing (OCR confidence <50%, entity extraction fails, prediction uncertainty >30%) routed to manual review. Ensures no citizen denied service due to system limitations.

**Alerting**: CloudWatch alarms trigger SNS for critical failures (error rate >5%, DLQ depth >100, SageMaker unavailable). On-call engineers respond within 30 minutes.

### Data Consistency

**Idempotency**: All Lambda functions idempotent—processing same request multiple times produces same result. Uses DynamoDB conditional writes to prevent duplicate processing.

**Eventual Consistency**: DynamoDB Global Tables provide eventual consistency (<1 second lag). UI indicates when data may be stale. Critical operations use strongly consistent reads.

**Transaction Support**: DynamoDB transactions ensure atomic updates. Application submission updates status, creates prediction record, logs audit entry in single transaction.

### Disaster Recovery

**Multi-Region Failover**: If Mumbai fails, Route 53 health checks detect and route to Hyderabad within 60 seconds. DynamoDB Global Tables ensure complete data. Brief interruption (<2 minutes), no data loss.

**Backup and Restore**: S3 versioning and cross-region replication protect documents. DynamoDB point-in-time recovery enables restoring to any second in last 35 days.

**RTO and RPO**: Recovery Time Objective = 4 hours. Recovery Point Objective = 1 hour.

---

**END OF DESIGN DOCUMENT**
