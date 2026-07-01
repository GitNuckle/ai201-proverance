# Provenance Guard — Planning Document

## Architecture Narrative

When a piece of text gets submitted to the system, it hits the POST /submit endpoint with a text field and a creator_id. From there, Flask generates a unique content_id for that submission and passes the text through two independent detection signals.

The first signal sends the text to Groq's LLM and asks it to assess whether the writing reads as human or AI-generated,returning a score between 0 and 1 where higher means more likely AI. The second signal runs a pure Python 
stylometric analysis it measures sentence length variance, type token ratio, and punctuation density, then combines those into a single structural uniformity score, again 0 to 1 where higher means more uniform (more AI like).

A confidence scoring function takes both signal outputs and combines them into one final score using a weighted average, with the LLM signal carrying more weight (0.6) since it captures meaning and coherence holistically, while 
stylometrics (0.4) captures structure. That combined score gets passed to a label generator that maps it to one of three transparency label variants. Everything the signal scores, combined score, label, and statusgets written to the audit log as a structured JSON entry. The response back to the creator includes the content_id, attribution result, confidence score, and label text.

When a creator files an appeal, POST /appeal takes their content_id and their written reasoning, looks up the original record, flips the status to "under_review", logs the appeal as a linked entry in the audit log, and returns a confirmation. No automated classification loop happens, the appeal sits in the log for a human reviewer.

## Architecture Diagram

SUBMISSION FLOW
POST /submit (text, creator_id)
│
▼
[content_id generated]
│
▼
┌─────────────────┐     ┌──────────────────────┐
│ Signal 1:       │     │ Signal 2:             │
│ Groq LLM        │     │ Stylometric Heuristics│
│ → llm_score     │     │ → structural_score    │
└────────┬────────┘     └──────────┬────────────┘
│                         │
└───────────┬─────────────┘
▼
[Confidence Scoring]
0.6 × llm + 0.4 × structural
▼
combined_score (0–1)
▼
[Label Generator]
likely_ai / uncertain / likely_human
▼
[Audit Logger] ──► log entry
▼
Response: {content_id, attribution, confidence, label}
APPEAL FLOW
POST /appeal (content_id, creator_reasoning)
▼
[Lookup original record]
▼
status → "under_review"
▼
[Audit Logger] ──► appeal entry
▼
Response: {content_id, status, message}