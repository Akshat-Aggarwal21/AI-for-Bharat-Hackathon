# Requirements Document: WERP (Welfare Eligibility Rejection Predictor)

## Executive Summary

Government portals validate document formats but cannot predict approval likelihood. Officers reject applications based on cross-document inconsistencies that portals miss—name variations, address mismatches, temporal violations, income-occupation conflicts. Citizens receive vague rejection messages and waste weeks resubmitting.

WERP predicts rejection risk BEFORE submission by analyzing document consistency using AI. It explains specific issues in natural language and suggests corrections—enabling citizens to fix problems before wasting time on doomed applications.

## Hackathon Prototype Scope

This prototype demonstrates pre-submission rejection prediction for a single workflow: scholarship or welfare application with 3-5 documents.

**What the Prototype Does:**
- Accept document uploads (Aadhaar, income certificate, address proof, educational certificates)
- Extract entities using OCR and NLP (names, dates, addresses, income, occupation)
- Detect cross-document inconsistencies that officers would flag
- Predict rejection probability with confidence score
- Explain top 3 risk factors in natural language (Hindi/English)
- Suggest specific corrections to improve approval likelihood
- Support voice interaction for low-literacy users

**What the Prototype Does NOT Do:**
- Connect to real government databases or portals
- Make official approval/rejection decisions
- Cover all government schemes
- Implement nationwide deployment infrastructure
- Train custom ML models from scratch (uses managed AI services)

**Success Criteria:**
- Process sample application end-to-end in <30 seconds
- Detect 5+ types of cross-document inconsistencies
- Generate natural language explanations
- Achieve >70% accuracy on test applications
- Demonstrate voice interaction in Hindi/English

## Problem Statement

Government portals validate document formats but cannot predict approval likelihood. Officers reject 40-60% of applications on first submission due to cross-document inconsistencies that portals miss—name variations, address mismatches, temporal violations, income-occupation conflicts. Citizens receive vague rejection messages ("documents insufficient") and resubmit an average of 2.3 times over 30+ days.

**Core Issues:**
- Portal validation checks syntax, not semantics
- Officers apply implicit risk heuristics portals cannot encode
- No feedback loop to improve submission quality
- Informal workers face highest rejection rates due to non-standard documentation

## Core Innovation

WERP's innovation is **semantic cross-document reasoning**—understanding relationships between documents that rule-based systems cannot capture. It models the implicit risk heuristics officers apply by learning from patterns, not explicit rules.

## Decision Modeling Principle

WERP does not determine whether a citizen qualifies for a scheme. Instead, it predicts whether an application will be administratively accepted by human reviewers.

**Critical Distinction:**

**Eligibility** is defined in policy rules:
- Age between 18-25 for scholarship
- Income below ₹2.5 lakh for welfare scheme
- Caste certificate for reserved category benefits

**Approval** is determined by human verification behavior:
- Does the income certificate match employment type?
- Are addresses consistent across documents?
- Do dates follow logical temporal sequence?
- Does the applicant profile match typical approved cases?

**The Gap:**

Most rejections occur not because citizens are ineligible, but because applications fail administrative interpretation. A citizen may meet all eligibility criteria yet be rejected because:
- Income certificate is dated before employment start (temporal inconsistency)
- Self-employment income lacks supporting bank statements (credibility gap)
- Address differs between Aadhaar and domicile certificate (documentation mismatch)
- Name spelling varies across documents (identity verification concern)

These are not eligibility failures—they are administrative interpretation failures. The citizen is entitled to the benefit but cannot successfully navigate the verification process.

**WERP's Role:**

WERP models administrative interpretation patterns, not legal entitlement. It predicts: "Will this application pass human verification?" rather than "Does this citizen qualify?"

This distinction is fundamental:
- WERP cannot determine eligibility (that requires legal interpretation)
- WERP can predict approval likelihood (that requires pattern recognition)
- Officers remain the authority on both eligibility and approval
- WERP helps citizens present eligible applications in administratively acceptable form

## Real World User Workflow

### Current Workflow (Without WERP)

1. **Preparation:** Citizen gathers documents based on scheme guidelines (often incomplete understanding)
2. **Portal Submission:** Uploads documents to government portal, receives format validation only
3. **Waiting Period:** 7-15 days for officer review
4. **Rejection:** Receives vague message: "Documents insufficient" or "Address proof mismatch"
5. **Confusion:** Cannot diagnose specific issue, consults friends/agents
6. **Resubmission:** Uploads same or marginally different documents
7. **Repeat Cycle:** Steps 3-6 repeat 2-3 times over 30+ days
8. **Outcome:** Either eventual approval after multiple attempts or abandonment

**Pain Points:** Wasted time, multiple office visits, dependency on intermediaries, no learning from mistakes.

### Proposed Workflow (With WERP)

1. **Pre-Check:** Citizen accesses WERP before official submission (via portal plugin, CSC, or standalone app)
2. **Document Upload:** Uploads 3-5 documents (Aadhaar, income certificate, address proof, etc.)
3. **Processing:** System extracts entities and analyzes consistency (15-30 seconds)
4. **Risk Assessment:** Receives probability score with confidence: "65% approval probability (±10%)"
5. **Explanation:** Views top 3 risk factors in natural language:
   - "Income certificate dated 2 months before employment start date (Critical)"
   - "Address in Aadhaar (Mumbai) differs from domicile certificate (Pune) (Major)"
   - "Name spelling: 'Rajesh Kumar' vs 'R Kumar' (Minor)"
6. **Guidance:** Receives specific corrections:
   - "Get updated income certificate dated after employment start"
   - "Provide explanation letter for address difference or use consistent address proof"
   - "Ensure name spelling is consistent across all documents"
7. **Correction:** Citizen obtains corrected documents, re-uploads to WERP
8. **Verification:** New score: "85% approval probability (±8%)" - risk factors resolved
9. **Confident Submission:** Proceeds to official portal submission with high confidence
10. **First-Time Approval:** Officer reviews complete, consistent application - approves on first attempt

**Behavior Change:** Citizens self-diagnose issues before official submission, reducing rejection cycles from 2.3 to <1.2 resubmissions.

### Voice Interaction Workflow (Low-Literacy Users)

1. **Voice Query:** Citizen speaks in Hindi: "Mera scholarship application reject kyun hua?" (Why was my scholarship rejected?)
2. **Document Upload Assistance:** System guides: "Apne Aadhaar card ki photo upload karein" (Upload photo of your Aadhaar card)
3. **Voice Explanation:** System responds in Hindi: "Aapke income certificate mein ek samasya hai..." (There is a problem with your income certificate...)
4. **Guided Correction:** Step-by-step voice instructions for obtaining corrected documents
5. **Confirmation:** "Ab aapka application 80% approve hone ki sambhavna hai" (Now your application has 80% approval probability)

## System Boundaries

### What the System WILL Do

- Analyze document consistency and predict rejection risk
- Explain specific issues in natural language
- Suggest corrective actions to improve approval probability
- Provide probability scores with confidence intervals
- Support multiple languages and voice interaction
- Maintain audit trail of predictions and user actions

### What the System will NEVER Do

**No Automated Decisions:**
- System will NOT approve or reject applications
- System will NOT prevent submission based on low scores
- System will NOT make eligibility determinations
- Final decisions remain with human officers

**No Legal Authority:**
- System will NOT provide legal advice
- System will NOT interpret scheme rules authoritatively
- System will NOT guarantee approval outcomes
- Predictions are advisory estimates, not binding assessments

**No Document Fabrication:**
- System will NOT suggest fraudulent documentation
- System will NOT help create fake documents
- System will NOT recommend misrepresenting information
- Suggestions are limited to legitimate documentation strategies

**No Replacement of Human Judgment:**
- System will NOT replace officer review process
- System will NOT override officer decisions
- System will NOT eliminate human verification
- Officers retain full decision-making authority

**No Universal Coverage:**
- Prototype will NOT cover all government schemes
- System will NOT integrate with all portals initially
- System will NOT handle all document types
- Scope is limited to demonstrable use cases

### Clear Advisory Framing

All system outputs include disclaimer: "This is an advisory assessment based on document analysis. Final approval decisions are made by government officers. You may proceed with submission regardless of this assessment."

## Stakeholders

**Citizens (Primary Users):**
- Need to understand rejection probability before investing time
- Require clear, actionable guidance on fixing application weaknesses
- Must access system in regional languages via voice for low-literacy users
- Want to maintain privacy of personal information

## Functional Requirements

### FR-1: Document Upload and Processing

System SHALL accept PDF/image uploads of government documents and extract structured data using OCR. Supported document types: Aadhaar, PAN, income certificates, address proofs, educational certificates, employment proofs.

### FR-2: Entity Extraction

System SHALL extract entities from documents:
- Personal identifiers (name, DOB, Aadhaar number)
- Addresses (current, permanent)
- Income and occupation
- Dates and temporal information
- Family relationships

System SHALL handle document variability (handwritten text, poor scans, Hindi/English).

### FR-3: Cross-Document Consistency Analysis

System SHALL detect inconsistencies:
- **Name variations:** "Rajesh Kumar" vs "R. Kumar" vs "Rajesh K"
- **Address mismatches:** Different addresses across documents
- **Temporal violations:** Income certificate dated before employment start, age inconsistent with DOB
- **Occupational inconsistencies:** "Farmer" with urban address, self-employment income without supporting evidence
- **Quantitative mismatches:** Declared income inconsistent with occupation norms

System SHALL flag severity: Critical (likely rejection), Major (requires explanation), Minor (may raise questions).

### FR-4: Rejection Risk Prediction

System SHALL predict approval probability (0-100%) with confidence interval. System SHALL classify applications: High Confidence Approval (>80%), Moderate Risk (50-80%), High Risk (20-50%), Very High Risk (<20%).

### FR-5: Natural Language Explanation

System SHALL identify top 3-5 risk factors and explain each in natural language appropriate for citizen comprehension. System SHALL quantify each factor's contribution to rejection risk. System SHALL provide explanations in Hindi and English.

### FR-6: Correction Suggestions

System SHALL provide specific, actionable recommendations to address each risk factor. System SHALL suggest alternative documentation when standard documents unavailable. System SHALL indicate expected probability improvement for each correction.

### FR-7: Voice Interaction

System SHALL support voice input for queries and voice output for explanations in Hindi and English. System SHALL handle code-mixed language (Hindi-English mixing).

### FR-8: Human-in-the-Loop

System SHALL operate in advisory mode only—never auto-reject applications. System SHALL allow citizen to proceed with submission despite warnings. System SHALL clearly communicate that predictions are advisory, not decisions.

## Non-Functional Requirements

### NFR-1: Performance

- Return probability score within 10 seconds (95th percentile)
- Process document OCR within 15 seconds per document
- Support real-time updates as citizen modifies application

### NFR-2: Privacy

- Encrypt all data in transit and at rest
- Implement data minimization (collect only necessary data)
- Anonymize data for analytics
- Maintain data residency within India

### NFR-3: Availability

- Maintain >99% uptime
- Implement graceful degradation if ML models unavailable
- Provide basic rule-based assessment as fallback

### NFR-4: Usability

- Achieve SUS score >70
- Work on low-bandwidth connections (2G/3G)
- Support mobile-responsive interface
- Comply with accessibility standards (screen readers, high contrast)

## AI Requirements

### Why AI is Necessary

Rule-based systems cannot handle WERP's requirements because:

**1. Semantic Understanding:** Detecting that "Rajesh Kumar" and "R. Kumar" are the same person, or that "farmer with urban address" is inconsistent, requires semantic reasoning that rules cannot encode.

**2. Document Variability:** Government documents vary in format, quality, and language. NLP models handle this variability; rules break.

**3. Probabilistic Decisions:** Officers apply learned heuristics that vary by context. Only ML can model these patterns from data.

**4. Natural Language Explanation:** Generating contextual, empathetic explanations adapted to user literacy level requires foundation models. Templates cannot handle combinatorial complexity.

### AIR-1: Document Understanding

System SHALL use OCR to extract text from documents (handwritten and printed, Hindi/English). System SHALL use NER to extract entities (names, dates, addresses, income). System SHALL handle poor scan quality and non-standard formats.

**Technical Approach:** Managed OCR service, transformer-based NER models.

### AIR-2: Cross-Document Reasoning

System SHALL perform entity resolution (same entity referred to differently). System SHALL detect semantic inconsistencies (temporal violations, occupational mismatches). System SHALL reason about entity relationships (family structure, employment history).

**Technical Approach:** Foundation models for semantic reasoning, rule-based checks for temporal logic.

### AIR-3: Risk Scoring

System SHALL predict approval probability from extracted features (document quality, completeness, consistency). System SHALL provide confidence intervals. System SHALL identify feature importance for explainability.

**Technical Approach:** Gradient boosting or logistic regression on engineered features, SHAP for feature importance.

### AIR-4: Explanation Generation

System SHALL generate natural language explanations from technical risk factors. System SHALL adapt complexity to user literacy level. System SHALL translate to Hindi/English.

**Technical Approach:** Foundation model (LLM) for natural language generation.

### AIR-5: Voice Interaction

System SHALL convert voice to text (Hindi/English). System SHALL convert text explanations to natural-sounding speech.

**Technical Approach:** Managed speech-to-text and text-to-speech services.

## Error and Misclassification Handling

### Prediction Error Types and Impact

**False Negative (Predicts Rejection, Actually Approved):**
- Impact: Citizen may unnecessarily delay submission
- Mitigation: Advisory framing allows submission despite warnings
- Communication: "This assessment suggests risk, but officers may approve. You can proceed with submission."

**False Positive (Predicts Approval, Actually Rejected):**
- Impact: Citizen submits with false confidence, faces unexpected rejection
- Mitigation: Confidence intervals indicate uncertainty, never guarantee approval
- Communication: "85% approval probability means 15% chance of rejection. Review carefully before submission."

### Confidence Communication Strategy

**High Confidence (±5-10%):** "High confidence assessment" - Citizen can proceed with certainty
**Moderate Confidence (±10-20%):** "Moderate confidence assessment" - Citizen should review carefully
**Low Confidence (±20%+):** "Low confidence - proceed with caution" - Recommend human consultation

### Model Reliability Principles

**Transparency:** Always show confidence intervals, explain prediction limitations
**Calibration:** Ensure predicted probabilities match actual outcomes (predicted 70% = actual 70% approval rate)
**Continuous Learning:** Track prediction accuracy, retrain models on validated outcomes
**Feedback Loop:** Enable users to contest predictions, update models based on validated corrections
**Graceful Degradation:** Provide rule-based assessment when ML models cannot reliably predict

## Adoption and Deployment Context

**Primary Deployment Pathways:**

**1. Common Service Center (CSC) Operator Tool**
- CSC operators use WERP to assist citizens with applications
- Provides assisted access for low-literacy users through trusted intermediary
- Recommended for pilot: Proven infrastructure, operator training feasible

**2. Government Portal Integration**
- Integrated as "Check Application Readiness" feature in existing portals
- Seamless citizen experience within familiar portal workflow
- Requires government partnership and API integration

**3. Standalone Citizen Pre-Check App**
- Mobile/web app for self-service pre-submission checking
- Maximum citizen autonomy, no intermediary dependency
- Requires digital literacy and awareness campaigns

**Adoption Barriers:**
- Citizen awareness (mitigation: CSC/NGO outreach, in-portal prompts)
- Trust in AI predictions (mitigation: transparent explanations, confidence intervals)
- Digital literacy (mitigation: voice interface, assisted access)
- Government buy-in (mitigation: demonstrate officer workload reduction in pilot)

## Administrative Impact

**Officer Workload Reduction:**
- Processing time per application: 45 min → 30 min (33% reduction)
- Applications processed per day: 15-20 → 25-30 (50% increase)
- Total review hours per 100 applications: 103.5 → 56 hours (46% reduction)

**Resubmission and Queue Impact:**
- Average resubmissions: 2.3 → 1.2 per application (48% reduction)
- Processing time: 30 days → 10 days average (67% reduction)
- Peak season backlogs reduced through higher quality submissions

**Cost and Quality:**
- Administrative cost per application: ₹250-400 → ₹150-200 (40% reduction)
- Citizen time savings: 20+ hours per application (reduced office visits)
- Projected improvement toward majority first-time approvals (consistent pre-screening standards)

## Ethical and Safety Guardrails

### Core Principles

**Advisory-Only Architecture:**
- System predictions are informational, not binding
- Citizens can submit regardless of predicted risk
- Officers make final decisions independently
- Clear accountability: humans decide, AI informs

**Fairness and Non-Discrimination:**
- No use of protected attributes (caste, religion, gender, disability) as direct features
- Monitor for proxy discrimination (e.g., address as proxy for caste)
- Balance historical pattern learning with fairness constraints
- Approval probability variance <10% across demographic groups

**Bias Mitigation:**
- Avoid perpetuating historical discrimination in officer decisions
- Test accuracy across demographics, oversample minority groups
- Focus on objective document consistency rather than pure outcome prediction
- Handle Hindi, English, and regional languages equally

**Prevention of Exclusion:**
- Emphasize advisory nature to avoid discouraging legitimate applications
- Provide alternative documentation suggestions for informal workers
- Voice interface and assisted access for low-literacy users
- System must remain optional, never mandatory

**Safety Mechanisms:**
- No suggestions for fraudulent documentation or misrepresentation
- Encrypt and anonymize citizen data, honor deletion requests
- Prevent misuse for surveillance, profiling, or service denial
- Disclose AI usage, explain methodology, document limitations

**Contestability:**
- Citizens can contest predictions and report bias
- Human review of contested predictions
- Model updates based on validated corrections
- Continuous improvement from feedback

### ELR-1: Advisory-Only Architecture

System SHALL clearly communicate predictions are advisory, not decisions. System SHALL NOT prevent application submission based on low scores. System SHALL maintain separation between prediction and decision-making. System SHALL emphasize citizen agency in final submission decision.

### ELR-2: Transparency

System SHALL disclose when AI is being used. System SHALL provide human-understandable explanations for all predictions. System SHALL document model limitations and known biases.

### ELR-3: Bias Mitigation

System SHALL NOT use protected attributes (caste, religion, gender) as direct features. System SHALL monitor for proxy discrimination. System SHALL balance historical pattern learning with fairness.

### ELR-4: Data Ethics

System SHALL obtain informed consent for data usage. System SHALL minimize data collection. System SHALL honor data deletion requests.

## Role in Digital Public Infrastructure (DPI)

### WERP as Pre-Validation Infrastructure Layer

WERP is not an application assistance tool but a pre-validation layer in digital governance infrastructure. It addresses a systemic gap in current government service delivery architecture.

### Current Government Portal Architecture (Three-Stage Model)

**Stage 1: Input Submission**
- Citizen uploads documents and fills forms
- Portal performs format validation (file type, size, mandatory field checks)
- Syntactic correctness verified (Aadhaar is 12 digits, PAN format is valid)
- No semantic validation or consistency checking

**Stage 2: Human Verification**
- Officer reviews application manually
- Checks cross-document consistency, temporal logic, occupational coherence
- Applies implicit risk heuristics based on experience
- Time-intensive: 45 minutes per application

**Stage 3: Approval/Rejection**
- Officer makes binary decision
- If rejected, citizen receives vague feedback
- Citizen resubmits, re-entering Stage 1
- Cycle repeats until approval or abandonment

**Systemic Inefficiency:**
- Stage 1 allows deficient applications to enter administrative workflow
- Stage 2 becomes bottleneck as officers manually detect issues portals miss
- No feedback loop to improve submission quality
- Administrative load grows with application volume

### WERP: Stage 0 Pre-Submission Intelligence

WERP introduces a missing stage before official submission:

**Stage 0: Pre-Submission Intelligence**
- Citizen uploads documents to WERP before official portal submission
- System performs semantic validation: cross-document consistency, temporal logic, occupational coherence
- Identifies issues that would cause officer rejection
- Provides actionable feedback for correction
- Citizen corrects issues and re-validates until submission-ready

**Architectural Impact:**
- Applications entering Stage 1 (official submission) are pre-validated
- Stage 2 (officer review) receives higher quality applications
- Officer time shifts from error detection to substantive evaluation
- Rejection rate at Stage 3 decreases, reducing resubmission cycles

**System-Wide Load Reduction:**
- Fewer deficient applications enter administrative workflow
- Officer workload per application decreases (45 min → 30 min)
- Resubmission volume decreases (2.3 → 1.2 per application)
- Queue backlogs reduced during peak periods
- Administrative capacity effectively increases without hiring more officers

### Horizontal Infrastructure Capability

WERP functions as a reusable infrastructure component, not a single-use application. It provides scheme-agnostic pre-validation services across government departments and programs.

**Comparison to Existing Infrastructure Components:**

**Aadhaar Verification:**
- Horizontal capability: Identity verification across all schemes
- Reusable API: Any department can verify Aadhaar
- Reduces redundant identity checks
- WERP parallel: Consistency verification across all schemes

**DigiLocker:**
- Horizontal capability: Document retrieval across all schemes
- Reusable API: Any department can fetch verified documents
- Reduces redundant document uploads
- WERP parallel: Document analysis across all schemes

**WERP Pre-Validation:**
- Horizontal capability: Consistency checking across all schemes
- Reusable API: Any department can validate application quality
- Reduces redundant error detection by officers
- Scheme-agnostic: Works for scholarships, welfare, certificates, subsidies

### Interoperability Architecture

**Scheme-Agnostic Design:**
- Core consistency checking logic is universal (name matching, date validation, address coherence)
- Scheme-specific rules are configurable (income thresholds, document requirements)
- New schemes onboard through configuration, not custom development
- Single infrastructure serves 100+ schemes across departments

**Cross-Department Reusability:**
- Ministry of Education (scholarships) uses same infrastructure as Ministry of Social Justice (welfare)
- State governments use same infrastructure as central government
- Different schemes share consistency checking, entity extraction, risk scoring capabilities
- Reduces duplication of AI/ML infrastructure across departments

**API-First Architecture:**
- WERP exposes standardized APIs for pre-validation services
- Government portals integrate via API calls
- CSC applications integrate via same APIs
- Mobile apps, NGO platforms use same infrastructure
- Consistent pre-validation experience across all access channels

### Infrastructure vs Application Distinction

**WERP is NOT:**
- A standalone application for specific scheme
- A replacement for government portals
- A scheme-specific eligibility calculator
- A document management system

**WERP IS:**
- A pre-validation service layer
- A reusable infrastructure component
- A scheme-agnostic consistency checker
- An API-accessible intelligence layer

**Analogy:**
- Aadhaar is not an "identity application"—it's identity infrastructure
- DigiLocker is not a "document application"—it's document infrastructure
- WERP is not an "application helper"—it's pre-validation infrastructure

### Deployment as Public Infrastructure

**Centralized Deployment:**
- Single WERP infrastructure serves all schemes and departments
- Economies of scale: Shared AI/ML models, OCR services, NLP capabilities
- Consistent quality: All schemes benefit from same accuracy improvements
- Reduced cost: One infrastructure vs. 100+ scheme-specific solutions

**Federated Access:**
- Departments access WERP via APIs, not direct deployment
- State governments can deploy state-specific instances with data locality
- Private sector (CSCs, NGOs) access via public APIs with authentication
- Citizens access via multiple channels (portals, apps, voice)

**Continuous Improvement:**
- Models improve from data across all schemes
- Accuracy gains in one scheme benefit all schemes
- Bias detection and mitigation applied system-wide
- Infrastructure upgrades (new languages, document types) benefit all users

### Policy Implications

**Reduced Administrative Burden:**
- Officers spend less time on error detection, more on substantive evaluation
- Processing capacity increases without proportional staff increase
- Faster service delivery improves citizen satisfaction

**Improved Inclusion:**
- Vulnerable populations receive guidance before submission
- Informal workers learn alternative documentation strategies
- Language barriers reduced through multilingual support
- Digital divide addressed through voice and assisted access

**Data-Driven Policy:**
- Aggregate rejection patterns inform scheme design improvements
- Documentation requirements can be adjusted based on feasibility data
- Geographic disparities in approval rates become visible
- Evidence-based policy refinement

**Interoperability Foundation:**
- WERP complements existing infrastructure (Aadhaar, DigiLocker)
- Enables future innovations (automated document fetching, pre-filled forms)
- Creates foundation for intelligent government service delivery
- Positions India as leader in AI-enabled governance

## Success Metrics

### Prototype Demonstration Metrics

**M-1: End-to-End Processing**
- Target: <30 seconds from upload to risk assessment
- Measurement: Time from document upload to explanation delivery

**M-2: Consistency Detection**
- Target: Detect 5+ inconsistency types
- Measurement: Number of inconsistency patterns successfully identified

**M-3: Prediction Accuracy**
- Target: >70% accuracy on test set
- Measurement: Correct risk predictions / Total test applications

**M-4: Explanation Quality**
- Target: >80% of test users understand explanations
- Measurement: User feedback survey

**M-5: Voice Interaction**
- Target: Successfully demonstrate Hindi/English voice input and output
- Measurement: Successful voice query processing

### Impact Metrics (Conceptual)

**M-6: Rejection Reduction Potential**
- Baseline: 40-60% first-time rejection rate
- Target: <20% if citizens follow system guidance
- Measurement: Simulated improvement on test applications

**M-7: Time Savings**
- Baseline: 2.3 resubmissions, 30 days average resolution
- Target: <1.2 resubmissions, <10 days resolution
- Measurement: Projected based on prototype accuracy

## User Personas

**Persona 1: Priya - Student Scholarship Applicant**
- Age: 19, semi-urban, moderate digital literacy
- Needs: Understand why previous scholarship application was rejected
- Pain point: Rejection message said "documents insufficient" without specifics
- WERP value: Identifies that income certificate is dated before father's employment start, suggests getting updated certificate

**Persona 2: Ramesh - Self-Employed Worker**
- Age: 42, rural, low literacy, Hindi only
- Needs: Apply for welfare scheme but lacks formal income proof
- Pain point: Rejected multiple times, depends on paid agents
- WERP value: Voice interface in Hindi explains that self-employment income needs bank statement support, suggests alternative documentation

**Persona 3: Anjali - Urban Professional**
- Age: 28, urban, high digital literacy
- Needs: Quick assessment before investing time in application
- Pain point: Doesn't want to waste time if application will be rejected
- WERP value: Immediate probability score shows 85% approval likelihood, proceeds with confidence

## Appendix: Document Types

**Identity Documents:** Aadhaar, PAN, Voter ID, Passport, Driving License

**Address Proofs:** Ration card, Utility bills, Rent agreement, Domicile certificate

**Income Proofs:** Salary slips, Income certificate, Bank statements, ITR, Employer certificate

**Educational Documents:** Mark sheets, Degree certificates, Enrollment certificate

**Category Certificates:** Caste certificate, EWS certificate, Disability certificate

## Appendix: Inconsistency Types

1. **Name Variations:** Spelling differences across documents
2. **Address Mismatches:** Different addresses in Aadhaar vs domicile certificate
3. **Temporal Violations:** Dates that don't make logical sense
4. **Income-Occupation Mismatches:** Declared income inconsistent with occupation
5. **Document Quality Issues:** Poor scans, missing pages, expired certificates
6. **Completeness Issues:** Missing mandatory documents
7. **Occupational Inconsistencies:** Occupation doesn't match address or lifestyle indicators
8. **Quantitative Mismatches:** Numbers that don't add up across documents

---

**END OF REQUIREMENTS DOCUMENT**
