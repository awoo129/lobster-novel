---
name: lobster-novel
description: >
  Self-evolving novel writing engine. Pipeline: context → writer → multi-role review → continuity tracking.
  Built-in quality checks, foreshadowing management, character voice library, and token cost optimization.
version: 1.4.0
homepage: https://github.com/awoo129/lobster-novel
metadata: {"emoji":"🦞","os":["linux","darwin","win32"],"requires":{"bins":[]}}
---

# lobster-novel

A self-evolving novel writing engine for OpenClaw agents. Designed for long-form Chinese fiction with rigorous continuity control, multi-role quality review, and built-in token cost management.

## Quick Start

```bash
# Initialize a new novel project
python3 lobster_novel.py --dir my-novel init --title "Novel Title"

# View current status
python3 lobster_novel.py --dir my-novel status

# Generate writing context for chapter N
python3 lobster_novel.py --dir my-novel context N

# Auto-write a chapter (requires SENSENOVA_API_KEY)
python3 lobster_novel.py --dir my-novel write

# Save a manually written chapter with review
python3 lobster_novel.py --dir my-novel save N chapter.md --summary "Chapter summary"

# Run quality review on a chapter
python3 lobster_novel.py --dir my-novel review N chapter.md

# Export the full novel
python3 lobster_novel.py --dir my-novel export md --output novel.md

# Manage style templates
python3 lobster_novel.py --dir my-novel style-template list
python3 lobster_novel.py --dir my-novel style-template activate "wuxia"
```

## Architecture

```
lobster-novel/
├── core/                 # Core engine modules
│   ├── bible.py          # Novel bible manager (world-building, characters, settings)
│   ├── continuity.py     # Continuity ledger (per-chapter state snapshots)
│   ├── pipeline.py       # Writing pipeline orchestrator
│   ├── chapters.py       # Chapter generator with token analysis
│   ├── arc_planner.py    # Story arc planner
│   ├── beat_sheet.py     # Beat sheet generator
│   ├── contract.py       # Writer-agent contract enforcement
│   ├── style_lock.py     # Style constraint system
│   ├── conflict_detector.py  # Conflict detection engine
│   └── chinese_typeset.py    # Chinese typesetting helpers
├── agents/               # Specialized agent roles
│   ├── context_agent.py  # Context preparation agent
│   ├── data_agent.py     # Data extraction agent
│   ├── reviewer_agent.py # Multi-role review agent
│   └── three_laws.py     # Three Laws of Novel Writing enforcement
├── review/               # Quality review modules
│   ├── quality_check.py  # 6-role static review (Reader/Editor/Storyteller/etc.)
│   ├── aigc_detect.py    # AI-style pattern detector
│   ├── scorer.py         # Chapter scoring engine
│   ├── strand_balance.py # Strand balance checker
│   └── deai_writer.py    # De-AI writing assistant
├── memory/               # Memory & tracking systems
│   ├── bible.py          # Character roster & world bible
│   ├── character_tracker.py  # Per-chapter character state history
│   ├── character_voice.py    # Voice library (speech patterns, catchphrases)
│   ├── emotion_arc.py    # Emotion arc & tension curve tracker
│   ├── foreshadowing.py  # Foreshadowing registration & expiry alerts
│   ├── plot_tracker.py   # Plot & arc progress tracking
│   ├── relationship_tracker.py  # Dynamic relationship web
│   ├── style_library.py  # Style template library
│   └── novel_kg.py       # Novel knowledge graph
├── tools/                # CLI tools
│   ├── novel-cli.py      # Main CLI (12 subcommands)
│   ├── auto_write.py     # Batch continuous writing
│   ├── batch_refine.py   # Batch chapter refinement
│   ├── serial_writer.py  # Serial chapter writer
│   └── v3_checkpoint.py  # Version 3 checkpoint system
├── rag/                  # RAG systems
│   └── novel_rag.py      # Novel retrieval-augmented generation
├── output/               # Export modules
│   └── export.py         # Multi-format export (MD/TXT/HTML)
├── templates/            # Style templates
├── scripts/              # Utility scripts
└── tests/                # Test suites
```

## Writing Pipeline

```
User Idea → init → context → [write | manual writing]
  → save (auto quality review) → review (static + AI-style detection)
  → foreshadowing update → next chapter → export
```

### Key Principles

1. **Continuity First** — Every chapter updates the continuity ledger; no chapter proceeds without context from previous chapters.
2. **Multi-Role Review** — 6 roles evaluate each chapter: Reader, Editor, Storyteller, Satisfaction Analyst, Character Voice Validator, Web Novel Editor.
3. **AI-Style Detection** — Automatically detects and flags AI-typical patterns (cliché expressions, god's-eye narration, template structures).
4. **Token Budget** — Built-in token counting and cost estimation for every API call.
5. **Style Lock** — Enforces selected writing style constraints throughout the project.

## CLI Reference

| Command | Description |
|---------|-------------|
| `init` | Initialize a new novel project |
| `status` | Show project status and current chapter |
| `context [N]` | Generate writing context for chapter N |
| `write` | Auto-write next chapter via SenseNova API |
| `save N file.md` | Save a chapter with automatic review |
| `review N file.md` | Run quality review on a chapter |
| `export [md\|txt\|html]` | Export the full novel |
| `style-template` | Manage style templates (list/activate/show) |
| `tokens` | Token usage analysis and cost estimation |
| `bible` | Manage novel bible (characters, settings) |
| `continuity` | View continuity ledger |
| `foreshadow` | Manage foreshadowing items |

## Style Templates

Built-in templates for major Chinese fiction genres:

| Template | Description |
|----------|-------------|
| `wuxia` | Wuxia (martial arts) — Jin Yong, Gu Long style |
| `xianxia` | Xianxia (immortal heroes) — Classical cultivation |
| `xuanhuan` | Xuanhuan (mysterious fantasy) — Modern fantasy |
| `historical` | Historical fiction — Alternate history |
| `horror` | Horror & suspense |
| `romance` | Romance |
| `sci-fi` | Science fiction |
| `comedy` | Comedy & satire |

Plus 10+ preset author styles including erotic wuxia subgenres (romantic, dark, political intrigue).

## Dependencies

- **Python 3.10+** (required)
- **SenseNova API key** (for auto-writing via `SENSENOVA_API_KEY` env var)
- **tiktoken** (for token counting — auto-installed if missing)

No external LLM framework dependencies — uses direct API calls.

## Testing

```bash
cd lobster-novel
python3 -m pytest tests/ -v
```

15 test modules covering bible management, character tracking, foreshadowing, quality check, pipeline, export, and RAG.

## License

MIT
