# Markmap Output Mode

When the user requests Markmap format, output a `.md` file artifact (not React).
The same content analysis rules apply — 4–7 branches, keyword compression, content
intelligence. Only the output format changes.

### Markmap Format

```markdown
---
title: Topic Name
markmap:
  colorFreezeLevel: 2
  maxWidth: 300
---

# Topic Name

## 🧠 Branch One
- Sub-item alpha
- Sub-item beta
  - Detail or nested point
- ❓ *Gap: under-explored area*

## ⚡ Branch Two
- Sub-item delta
- **Key metric: 42%** ← bold for emphasis
- Sub-item zeta
```

### Markmap Rules

- `#` = central topic (one only)
- `##` = main branches (4–7, emoji prefix)
- `-` = sub-items (2–5 per branch)
- `- -` = nested detail (depth 3, use sparingly)
- `**bold**` for key metrics or emphasis
- `*italic*` for inquiry/gap nodes
- `❓` prefix for gaps, `⚡` prefix for contradictions
- Keep all labels to 2–5 words — same compression rules as React mode
- Include YAML frontmatter with `title` and `markmap` config

### Markmap Content Intelligence

Same rules as React mode: `⚡` contradictions, `❓ *italic*` gaps, a final
`## 📚 Sources` branch with links, and `→ see also: Branch X` notes for cross-links.

### Converting an existing map
"Convert to markmap" re-outputs the current `mindmapData` in this format. The React
template's ⬇ .md button and the atlas's ⬇ .md button produce the same format in code.

