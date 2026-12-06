# Integration — how to place the badge

The badge is always **clickable**, always links to a real verification
surface (never a static image with no destination), and always uses the
**dark variant** — see [`ATTRIBUTION_CRITERIA.md`](ATTRIBUTION_CRITERIA.md).

## Files

| File | Use when |
|---|---|
| [`assets/badge/verified-ai-evidence-dark.svg`](../assets/badge/verified-ai-evidence-dark.svg) | Preferred. Scales to any size with no quality loss — README, web page, print. |
| [`assets/badge/verified-ai-evidence-dark.png`](../assets/badge/verified-ai-evidence-dark.png) | Where SVG is not supported (some email clients, some document formats). High-resolution (1105×255 px); scale down, never up. |

## GitHub README

```markdown
[![Verified AI Evidence — by NeoMundi](https://raw.githubusercontent.com/neomundi-io/neomundi-verified-ai-evidence/main/assets/badge/verified-ai-evidence-dark.svg)](https://neomundi.io/verified-ai-evidence/)
```

GitHub's markdown renderer sanitizes embedded SVGs (fonts inside `<text>`
may fall back to a system sans-serif) — the badge stays legible, just not
pixel-identical to the live site.

## Web page

```html
<a href="https://neomundi.io/verified-ai-evidence/">
  <img src="verified-ai-evidence-dark.svg" width="220" alt="Verified AI Evidence — by NeoMundi">
</a>
```

Place it where it reads as a trust mark, not as a navigation item — near a
footer, an about section, or next to a specific claim it backs up. Never
resize below roughly 160 px wide: the wordmark becomes illegible first.

## Email signature

Most email clients render inline images unreliably and block remote SVGs.
Use the PNG, hosted on a server you control (not hot-linked from GitHub),
sized around 220×51 px, as a linked image:

```html
<a href="https://neomundi.io/verified-ai-evidence/">
  <img src="https://your-domain.example/verified-ai-evidence-dark.png" width="220" alt="Verified AI Evidence — by NeoMundi">
</a>
```

Always keep a text fallback next to it (`Verified AI Evidence — by
NeoMundi · neomundi.io/verified-ai-evidence/`) since images are often
blocked by default.

## Documents (PDF, slides, reports)

Embed the SVG if your tooling supports vector import; otherwise the PNG at
its native resolution or smaller. Keep the URL visible as text next to the
image — a printed document cannot be clicked.

## Wording rules, wherever the badge appears

**Allowed, because it is demonstrated:**
- "Verified AI Evidence — see the signed record."
- "This result is independently verifiable: [link]."

**Not allowed, because it is not demonstrated:**
- "Certified by NeoMundi."
- "Compliant with [regulation]."
- "Guaranteed accurate" / "Guaranteed safe."

See [`LIMITS.md`](LIMITS.md) for why.
