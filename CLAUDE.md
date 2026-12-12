# Budget Your Build

A construction cost tracker (React + TypeScript + Vite) by ArConSe.

- Run: `npm run dev`. Check: `npm run lint` and `npm run build`.
- Money math (`src/utils/calculations.ts`, `src/hooks/useCalculations.ts`) needs a check
  of one worked case by hand after any change; add tests when a test runner is set up.
- Amounts in ₱. Don't change how saved data is stored without a migration, or users lose data.
- Joash is not a developer: explain in plain words.

## Harness (how this setup improves)

Map and rules: `.claude/HARNESS.md`. Keep this file short: new procedures go in skills.

- **Memory:** before non-trivial work, check `.claude/LESSONS.md` "Facts" for the area.
  When something goes wrong or Joash corrects you, add one line under "Lessons" with the evidence.
- **Subagent:** for a question over many files with a short answer, use the `scout` subagent.
- **Hook:** `.claude/hooks/test-guard.mjs` type-checks (`npx tsc -b`) after edits to `src/utils/`,
  `src/hooks/` or `src/types/` (config: `.claude/hooks/test-guard.json`). A failure comes back
  to you: fix it first.
- **Improve:** weekly or when lessons pile up, Joash runs `/harness-improve`.
  Check with `python3 scripts/check-harness.py` after changing any of these parts.
