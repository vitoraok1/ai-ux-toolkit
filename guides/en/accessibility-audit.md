# Guide: Accessibility audit with Claude

**🇺🇸 English** · [🇧🇷 Português](../pt-br/auditoria-acessibilidade.md)

This guide shows how to use the [accessibility-audit skill](../../skills/accessibility-audit/SKILL.md) to review a screen against **WCAG 2.2 (level AA)** and **eMAG 3.1**, the Brazilian government accessibility model.

No coding required.

## When to use it

- Before handing a design off to developers
- When reviewing a page that is already live
- When you need a quick, structured checklist to start an accessibility conversation with your team

It does **not** replace testing with a screen reader, keyboard, and real users. Think of it as a first pass that catches the obvious problems early.

## Option 1: Claude.ai (easiest)

1. Download the [`SKILL.md`](../../skills/accessibility-audit/SKILL.md) file.
2. In Claude.ai, create a **Project** and paste the file's content into the project instructions.
3. Start a chat inside the project and send a screenshot of your screen with a message like:

   > Audit this screen. It's a signup form for a mobile web app.

Tip: if your plan supports **Skills**, you can upload the skill folder as a ZIP in the settings instead, and Claude will use it automatically when you ask for an accessibility review.

## Option 2: Claude Code

1. Copy the `skills/accessibility-audit` folder into `~/.claude/skills/` (available in all your projects) or into `.claude/skills/` inside a project.
2. In Claude Code, ask:

   > Run an accessibility audit on src/pages/signup.html

Claude Code can read the actual HTML, so it also checks semantics, labels, and ARIA.

## What you get back

1. A one-line summary with the number of issues.
2. A table ordered by severity (**Critical**, **Serious**, **Minor**) with:
   - where the problem is
   - which WCAG / eMAG criterion it relates to
   - how to fix it, preferably in Figma or in a design token
3. A reminder of what the audit cannot check.

## Better results: tips

- **Send states, not just the default screen.** Include error, focus, and disabled states.
- **Say the context.** Mobile or desktop? Public sector site (eMAG applies)?
- **Screenshots give estimated contrast.** For exact ratios, share the hex colors or the HTML/CSS.
- **Ask follow-ups.** For example: "Suggest a new color palette for the buttons that passes 4.5:1."

## References

- [WCAG 2.2: Quick Reference (W3C)](https://www.w3.org/WAI/WCAG22/quickref/)
- [eMAG: Modelo de Acessibilidade em Governo Eletrônico](https://emag.governoeletronico.gov.br/)
