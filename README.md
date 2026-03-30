# PaperPilot Skill

PaperPilot is a resolver-first academic reading skill.

- Resolves concrete paper resources first (PDF/URL/DOI/arXiv)
- Routes paper type (`survey` vs `non-survey`)
- Uses first-principles deep reading for non-survey papers
- Uses a dedicated survey-reading workflow for survey/review papers
- Uses `evaluate-rubric` only when evaluation/critique is explicitly requested

## Install via `npx skills`

```bash
# Install this skill to specific agents
npx skills add https://github.com/eyixinwang/PaperPilot --skill paperpilot -a codex -a claude-code -a openclaw
```

Optional:

```bash
# Install globally (all supported agents)
npx skills add https://github.com/eyixinwang/PaperPilot --skill paperpilot --all
```
