# Humanizer Example Library

Curated human and AI writing samples from post-2024 sources, organized by context. These examples help calibrate Humanizer's patterns against actual human writing that has been shaped by exposure to AI prose.

## Why these matter

The original Wikipedia examples in the SKILL.md were collected when AI was still "new." Post-2024, humans have adapted their writing:
- They use fewer stock phrases (having absorbed them from years of AI text)
- The gap between human and AI has narrowed — not in vocabulary but in rhythm
- Different contexts have different norms

## Directory structure

```
examples/
├── wikipedia/          # Wikipedia examples
│   ├── human/         # Human-written (post-AI surge, 2024+)
│   └── ai/            # Known AI-generated text
├── reddit/            # Reddit writing samples
│   ├── human/         # Real Redditor posts (AskHistorians, CMV, tifu)
│   └── ai/            # AI-generated Reddit-style text
└── forums/            # Forum discussions
    ├── human/         # Hacker News, LessWrong, Stack Overflow
    └── ai/            # AI forum-style text
```

## How to use these examples

1. **Calibrate thresholds:** Compare pattern triggers against what humans actually do in each context (e.g., HN users tolerate more jargon than Reddit).
2. **Test the scorer:** Use human vs AI pairs to check whether the AI scorer is flagging real differences or surface tells.
3. **Check domain rules:** See if §27–§34 patterns apply correctly in their natural context (cold emails, follow-ups, etc.).

## Quick comparison: Human vs AI by source

| Source | Key human tells | Common AI traps |
|--------|----------------|-----------------|
| Wikipedia talk pages | Direct address, specific references, rhythm awareness | Stock transitions, vague references |
| Reddit AskHistorians | Conversational digressions, personal experience, concrete details | Stacked examples, abstract endings |
| Reddit CMV/tifu | "You're asking about," honest admission, ends on outcome not benefit | Explaining the obvious, triad lists |
| Hacker News | Practical, specific numbers, "The thing that surprised me" | Vague outcomes, stock pivots |
| LessWrong | Two-part structure ("on one hand..."), genuine consequences | Listing points disguised as argument |
| Stack Overflow | Straight to point, version-specific, personal experience | Template openings, summary endings |

## Using with Humanizer

When editing text, compare it against the examples that match your context. If a passage looks like the Wikipedia hybrid style (§3), apply §27 urgency rules differently than for pure AI text. If it reads like HN-style writing, use the dev-specific thresholds in the domain mode guide (Section H).
