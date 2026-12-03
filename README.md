# tech-mentor-skill

Personal low-token Antigravity skill router (`personal-router.md`) and `tech-mentor` skill.

## Structure

- `rules/personal-router.md` — Global `always_on` router rule (low-token routing, Vietnamese Tech Lead persona, ignore `*.vi.md`).
- `skills/tech-mentor/SKILL.md` — `tech-mentor` protocol (Pre-Audit Check, Phase 1 critique, Phase 2 skill/efficiency audit, modular execution, `/guide` hand-holding).
- `skills/tech-mentor/SKILL.vi.md` — Human-only Vietnamese reference notes.

## Install / Restore (Antigravity Global)

Copy into `~/.gemini/config/`:

```powershell
Copy-Item -Force .\rules\personal-router.md "$HOME\.gemini\config\rules\personal-router.md"
Copy-Item -Recurse -Force .\skills\tech-mentor "$HOME\.gemini\config\skills\"
```

Or install the skill via `skills` CLI:

```bash
npx skills add Viet-Creator/tech-mentor-skill
```
