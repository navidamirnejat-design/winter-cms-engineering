# Winter CMS Engineering

Winter CMS maintenance, October porting, and an honest plan for the Laravel 9 end-of-life risk.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
![Format](https://img.shields.io/badge/format-SKILL.md-blue)
![Language](https://img.shields.io/badge/language-English%20%2F%20فارسی-blue)
![Updated](https://img.shields.io/badge/updated-December%202026-purple)
![Pack](https://img.shields.io/badge/pack-product--cms--skills-orange)

> **در یک نگاه:** وینتر CMS: نگهداری، انتقال افزونه‌های اکتبر و برنامه مهاجرت از Laravel 9.

## Why this exists

Winter CMS is a community fork of October CMS, MIT licensed, with the same plugin/theme/component architecture and Twig backend. It is the "no license key" option for October-style projects. The trade-off is a smaller team, a smaller ecosystem, and — as of 2026 — a **Laravel 9 foundation that is end-of-life upstream**.

## When to use it

- Maintaining an existing Winter site or porting an October plugin/theme.
- Building a low-budget October-style site where a license key is impossible.
- Auditing Winter for security, Laravel 9 EOL exposure, or performance.
- Comparing Winter with October, Statamic, Craft, and a custom Laravel app.
- Packaging a Winter plugin/theme for a client or marketplace.

## What it covers

- Non-negotiables
- Core concepts
- Build workflow
- Security
- Performance
- Persian/RTL
- Deployment
- Productization and marketplace notes
- Common pitfalls

## How an agent uses it

This is an operating procedure, not a checklist dump. Given a real project, the agent will:

1. Ask the intake questions it cannot infer from the repository.
2. Propose architecture and a file tree before writing files.
3. Build in slices, with lint and tests after each slice.
4. Finish against the definition of done below and report what is still open.

## Definition of done

- [ ] Winter 1.2.15+ pinned; advisories subscribed.
- [ ] Laravel 9 EOL risk documented; migration path agreed with the client.
- [ ] Backend behind 2FA/SSO/VPN; permissions reviewed.
- [ ] `APP_DEBUG=false`, `APP_KEY` backed up, HTTPS.
- [ ] Uploads validated/non-executable; SSRF protections.
- [ ] Redis cache/session/queue; queue + scheduler supervised.
- [ ] Persian/RTL verified.
- [ ] Backups restore-tested; rollback documented.
- [ ] Plugin compatibility matrix maintained.
- [ ] Handoff docs include the fork/EOL caveat.

## Install

```bash
# Shared agent skills directory
git clone https://github.com/navidamirnejat-design/winter-cms-engineering.git ~/.agents/skills/winter-cms-engineering

# Claude Code
git clone https://github.com/navidamirnejat-design/winter-cms-engineering.git ~/.claude/skills/winter-cms-engineering
```

Start a new session so the skill is discovered. To update later:

```bash
git -C ~/.agents/skills/winter-cms-engineering pull
```

## Use it

Ask naturally — the skill description contains Persian and English triggers:

- این افزونه اکتبر را به Winter منتقل کن
- ریسک Laravel 9 در پروژه Winter من چیست؟
- یک سایت وینتر با پلاگین سفارشی بساز

Or name it explicitly: *"Use the `winter-cms-engineering` skill on this project."*

## Files

| File | Purpose |
|---|---|
| `SKILL.md` | The skill itself — this is what the agent loads |
| `CHANGELOG.md` | Version history and behavior changes |
| `LICENSE` | MIT |

## Related skills

- [`october-cms-engineering`](https://github.com/navidamirnejat-design/october-cms-engineering) — October CMS Engineering
- [`statamic-engineering`](https://github.com/navidamirnejat-design/statamic-engineering) — Statamic Engineering
- [`cms-engineering`](https://github.com/navidamirnejat-design/cms-engineering) — CMS Engineering

Part of the [`product-cms-skills`](https://github.com/navidamirnejat-design/product-cms-skills) pack.

## License

MIT © 2026 [Navid Amirnejat](https://github.com/navidamirnejat-design)
