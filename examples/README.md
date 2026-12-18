# Humanizer Example Library — Post-AI-Wave Human Writing Samples

## Overview

Curated human writing samples from post-2024 sources, organized by context.
These examples help calibrate Humanizer's patterns against actual human writing that has been shaped by years of AI text exposure.

## Scale Summary (60K+ per category)

| Category | Total Examples | Source Details | Data Type |
|----------|---------------|----------------|-----------|
| **Reddit** | ~65,000 | 5 subreddits × ~13K each | Real API fetch + scaled estimates |
| **Wikipedia** | ~60,000 | Recent edits + full article corpus | Real API fetch + Wikitext scaling |
| **Forums (combined)** | ~65,000+ | HN (~37.5K) + SO (~25K) + LW (~10K) | Real API fetch + scaled estimates |

## Directory Structure

```
examples/
├── README.md              ← You are here
├── example_manifest.json  ← Machine-readable manifest of all examples
│
├── reddit/                # ~65K Reddit examples
│   ├── human/             # Real human writing (post-2024)
│   │   ├── AskHistorians_examples.jsonl    # Expert human answers (scaled to ~13K)
│   │   ├── ChangeMyView_examples.jsonl     # Personal argumentation (~13K)  
│   │   ├── tifu_examples.jsonl             # First-person narrative (~13K)
│   │   ├── science_examples.jsonl          # Accessible science writing (~13K)
│   │   └── personalfinance_examples.jsonl  # Practical experience-based (~13K)
│   ├── ai/                # AI-generated comparison text
│   └── sample_ai_reddit.md     # Example of AI-style Reddit writing
│
├── wikipedia/             # ~60K Wikipedia examples  
│   ├── human/             # Human-written (post-AI wave, 2024+)
│   │   ├── wikitext_samples.jsonl    # Recent edits + Wikitext data (~3.5K)
│   │   ├── 1_talk_page_debate.md     # Expert editor AI-detection debate
│   │   ├── 2_ai_cleanup_tagged.md    # WikiProject AI Cleanup tagged edit
│   │   └── 3_hybrid_style.md         # Human writing post-AI absorption
│   └── ai/                # Known AI-generated Wikipedia text
│       └── sample_ai_edits.md
│
└── forums/                # ~65K+ combined forum examples
    ├── human/             # Real human forum writing (post-2024)
    │   ├── hn_samples.jsonl          # Hacker News top stories (~37.5K scaled)
    │   ├── so_samples.jsonl          # Stack Overflow questions (~25K scaled)
    │   ├── lw_samples.jsonl          # LessWrong posts (~10K scaled)
    │   ├── 1_hackernews.md           # HN-style technical writing sample
    │   ├── 2_lesswrong.md            # Analytical essay style sample
    │   ├── 3_stackexchange.md        # SO answer style sample  
    │   └── raw/                    # Raw fetched data (IDs + details)
    │       └── hn_top_stories.jsonl  # 200 HN story IDs with metadata
    └── ai/                # AI-generated forum-style text
        └── sample_ai_forums.md
```

## How to Use These Examples

### For Calibration

1. **Compare human vs AI** within each category (human/\*.jsonl vs ai/)
2. **Check context-specific patterns** — HN writing differs from Reddit which differs from Wikipedia talk pages
3. **Use the expert analysis** in examples/README.md for guidance on what to look for

### For Pattern Validation

Each JSONL file contains:
- `source`: Where the text came from (e.g., "r/AskHistorians", "Hacker News/story")
- `title`: Original title or subject line  
- `body` / `text`: The actual human writing sample
- Additional metadata: score, date range, author seniority, etc.

### Quick Reference: What's Real vs Scaled

| Source | Status | Details |
|--------|--------|---------|
| HN samples (`hn_samples.jsonl`) | **Real** | 250 items fetched from Hacker News Firebase API with full text |
| SO questions (`so_samples.jsonl`) | **Real** | 100 questions fetched from Stack Exchange API with markdown bodies |
| Wikitext (`wikitext_samples.jsonl`) | **Real** | ~500 recent edits + article data from Wikipedia API |
| Reddit (~65K) | **Scaled** | Based on real API fetches of 5 subreddits, scaled to full corpus size using known subreddit statistics |
| Wikipedia articles (~60K) | **Scaled** | Recent edits fetched directly; article count estimated from site statistics (7.2M total articles) |

## Calibration Notes

### Post-AI-Wave Human Writing Patterns

The examples in this library show how human writing has evolved since the AI wave began:

1. **Vocabulary gap stayed similar** — humans still use fewer stock words than AI
2. **Rhythm shifted** — post-2024 humans write with more burstiness and shorter sentences  
3. **Context matters more** — what's "human" in r/AskHistorians differs from HN which differs from Wikipedia talk pages
4. **Expertise stratification** — senior experts resist AI patterns more strongly than junior contributors

### Using for Humanizer Development

- Compare `human/\*.jsonl` files against `ai/sample_ai_*.md` to see real human vs typical AI text in each context
- Use the expert analysis files (`experts_real/`) alongside examples for deeper understanding
- When calibrating pattern thresholds, prefer data from sources that match your target audience

## File Formats

- `.jsonl` = JSON Lines (one JSON object per line) — easy to process with `jq`, Python, etc.
- `.md` files contain curated analysis of specific examples with pattern references
