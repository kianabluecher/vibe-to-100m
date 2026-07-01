# vibe-to-100m

One command to bring the **Vibe to $100M** design engine into Claude.

```bash
npx github:kianabluecher/vibe-to-100m onboard --yes
```

Installs a Claude skill at `.claude/skills/vibe-to-100m/` that lets Claude:

1. **Rebuild** any site 1:1 from a reference URL (via the live extractor API)
2. **Reimagine** — build a new site from scratch, inspired by a reference
3. **Template** — scaffold from a bundled design style (Dozed, and more)

Then open Claude Code and say *"rebuild https://stripe.com"* or *"build a site with the Dozed template"*.

Options: `--global` (install into `~/.claude`), `--dir <path>`, `--help`.

More styles: https://fix-ai-design-main.vercel.app/enterprise-prompts
