## Expert 4: Prof. James Thornton — Computational Linguist

**Domain:** Syntax, semantics, discourse structure in English prose
**What he checked:** Syntactic patterns and semantic density of the new additions

### Findings

**Strengths:**
- §32 (Template openings/sign-offs) correctly extends §22 to email-specific territory. The distinction between "chatbot residue" (§22) and "email template language" is linguistically meaningful.
- §34's jargon-to-clear-word ratio approach aligns with what we know about AI nominalization patterns.

**Suggestions:**
- **§30 (Warmth calibration) needs to account for register variation.** Formality ≠ warmth. A formal email can be warm ("Dear colleague, I'm writing because...") while a casual one can be cold ("Hey, thought you should see this"). The pattern conflates them. Recommend adding a register dimension: track formality markers AND emotional markers separately.
- **§31's social proof regex could miss non-standard formats.** "Over 15000 companies" (no comma) and "4.9 out of five stars" would be missed by the current regex. Suggest broadening to `\d+(,\d+)?`.

**Score: 8/10**
