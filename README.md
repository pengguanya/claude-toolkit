# claude-toolkit

A collection of [Claude Code](https://docs.anthropic.com/en/docs/claude-code) components: skills, MCP servers, rules, and agents.

## Skills

Skills are invocable commands for Claude Code (`/skill-name`). Install any skill individually:

### sync-pass-bw

Incremental sync between [pass](https://www.passwordstore.org/) (password-store) and [Bitwarden](https://bitwarden.com/) with LLM-powered fuzzy matching.

- Detects password drift between pass and Bitwarden
- Fuzzy-matches entries even when names differ (e.g., pass `Github/github.com/user` matches BW "GitHub")
- Bitwarden as source of truth, pass as a deliberate subset
- Browserpass-aware path handling

**Prerequisites**: `bw` (Bitwarden CLI), `pass`, `jq`

**Install**:
```bash
mkdir -p ~/.claude/skills/sync-pass-bw
curl -sL https://raw.githubusercontent.com/pengguanya/claude-toolkit/main/skills/sync-pass-bw/SKILL.md \
  -o ~/.claude/skills/sync-pass-bw/SKILL.md
```

**Usage**:
```
/sync-pass-bw              # Status report (read-only)
/sync-pass-bw sync         # Fix password mismatches (BW -> pass)
/sync-pass-bw full         # Sync + structural cleanup suggestions
```

### publish-skill

Manage skills between a private `~/.claude/skills/` directory and a public toolkit repo. Supports promoting (move + symlink), forking (independent copies), and adopting skills.

- Promote: move a private skill to the toolkit, replace local with symlink
- Fork: create a generalized public copy while keeping the private version
- Adopt: install a public skill as a local private copy
- Built-in personal content scanner with interactive approval

**Install**:
```bash
mkdir -p ~/.claude/skills/publish-skill
curl -sL https://raw.githubusercontent.com/pengguanya/claude-toolkit/main/skills/publish-skill/SKILL.md \
  -o ~/.claude/skills/publish-skill/SKILL.md
```

**Usage**:
```
/publish-skill status                          # See all skills and their status
/publish-skill promote <skill-name>            # Move to toolkit + symlink
/publish-skill fork <skill-name>               # Public copy, keep private
/publish-skill adopt <skill-name-or-url>       # Install as private
/publish-skill diff <skill-name>               # Compare forked versions
```

### pdf-extract

Extract any PDF into structured Markdown with extracted PNG images and a YAML manifest. Agentic OCR powered by Claude.

- Builds a page map before extracting anything — the foundation of correct extraction
- Extracts text with LaTeX math support, tables, and structured headings
- Crops and extracts figures/diagrams as individual PNGs with three-part references (HTML comment, image link, blockquote description)
- Generates a YAML manifest as the single source of truth
- Creates a reproducible `extract_images.sh` script
- Adapts to document types: reports, manuals, forms, presentations

**Prerequisites**: `poppler-utils` (for `pdftoppm`), `imagemagick` (for `convert`)

**Install**:
```bash
mkdir -p ~/.claude/skills/pdf-extract
curl -sL https://raw.githubusercontent.com/pengguanya/claude-toolkit/main/skills/pdf-extract/SKILL.md \
  -o ~/.claude/skills/pdf-extract/SKILL.md
```

**Usage**:
```
/pdf-extract                # Then provide a PDF path when prompted
```

## MCP Servers

*Coming soon* — Generic MCP servers usable across Claude Code, OpenCode, Kilocode, and any MCP-compatible tool.

## Rules

*Coming soon* — Reusable CLAUDE.md rule patterns.

## Agents

*Coming soon* — Reusable agent definitions.

## License

MIT
