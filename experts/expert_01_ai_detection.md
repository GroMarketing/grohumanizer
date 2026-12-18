## Expert 1: Dr. Mira Chen — AI Writing Detection Researcher

**Domain:** Patterns in machine-generated vs human-written text (El Attar et al., Rallapalli et al.)
**What she checked:** §27–§34 patterns against known AI signals from academic research

### Findings

**Strengths:**
- §27 (Artificial urgency) correctly targets the "stock phrase without real constraint" pattern El Attar identified as a top LLM signal. Good threshold at 2+ markers.
- §30 (Warmth calibration) is the strongest new addition — warmth inconsistency is under-detected by current tools but is a key AI tell in emails.

**Suggestions:**
- **§27 needs a cold email exception.** Cold outreach emails naturally have more urgency phrases than follow-ups. The pattern should weight them differently: 1 marker = OK for cold, but 3+ still triggers. Add this to the domain mode guide.
- **§34 (Value proposition compression) thresholds are too strict.** "jargon_count >= 3 and clear_count <= 2" will over-trigger on technical emails where jargon is appropriate. Reduce to jargon_count >= 4 OR (jargon >= 3 AND email_type != "technical").

**Score: 8/10**
