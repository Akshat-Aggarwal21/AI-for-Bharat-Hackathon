# WERP — Welfare Eligibility Rejection Predictor

## The Problem

In India, citizens do not get rejected from welfare schemes because they are ineligible.

They get rejected because the application fails verification.

Typical experience:
submit → wait weeks → reject → guess mistake → resubmit → repeat

Portals validate format.
Officers validate trust.

There is currently no system that helps citizens understand how their application will be interpreted before submission.

---

## What WERP Does

WERP is a **pre-submission verification simulator**.

It analyzes uploaded documents and predicts whether a human verification officer is likely to doubt the application.
Instead of telling eligibility, it identifies credibility risks.

The system explains:

* what will raise suspicion
* why it matters
* what proof removes the doubt

Users correct applications before submission — reducing rejection loops.

---

## Why AI Is Required

Administrative rejection is not rule-based.

Officers evaluate:

* cross-document consistency
* plausibility of income and occupation
* timeline logic
* credibility patterns learned from experience

These patterns vary by region and evolve over time.
They cannot be encoded as fixed rules.

WERP learns rejection behavior from historical decisions and simulates human verification reasoning.

---

## Prototype Scope

The hackathon prototype demonstrates feasibility using:

* single welfare scheme
* limited document types
* synthetic historical approval data
* standalone pre-check workflow

Goal:
**prove that rejection patterns can be predicted and explained before submission**

---

## Repository Structure

* `requirements.md` — system problem definition and expected behavior
* `design.md` — architecture and AI reasoning pipeline

---

## Impact

WERP converts government access from trial-and-error to predict-and-correct.

Fewer rejections
Fewer resubmissions
Less dependency on agents
Higher scheme access for citizens
