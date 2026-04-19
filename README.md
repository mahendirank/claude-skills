# Claude Skills Library

Unified skill library for Claude Code — auto-loaded for every project.

## Domains
| Folder | Skills |
|---|---|
| `trading/` | Pine Script, SMC, ICT, NSE markets |
| `content/` | Video → PPT, Notes, RAG pipeline |
| `marketing/` | SEO, Ads, Copywriting, Analytics |
| `shared/` | Global user profile & rules |

## How to Sync
```bash
cd ~/claude-skills
bash sync.sh
```

## How It Works
- `sync.sh` pulls latest from GitHub
- Updates `~/.claude/CLAUDE.md` (global, loaded in every project)
- Any new project instantly gets all skills
