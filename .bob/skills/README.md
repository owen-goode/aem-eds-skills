# Custom Bob skills

Skills in this folder are loaded by Bob from `.bob/skills/<name>/SKILL.md`.

| Skill | Purpose |
|---|---|
| [`aem-client-discovery`](aem-client-discovery/SKILL.md) | Interview the user about a client's AEM Sites estate ahead of an Edge Delivery Services migration and write a client profile to `reports/<client>/client-profile.md`. |
| [`assess-aem-apis`](assess-aem-apis/SKILL.md) | Audit an AEM codebase for API calls, servlets and integrations that are not supported on Edge Delivery Services. |
| [`assess-client-codebase`](assess-client-codebase/SKILL.md) | Assess a client's codebase against the aims in `reports/<client>/client-profile.md`, the `coding-standards/` docs, and EDS migration compliance (`eds/` docs). Reuses `assess-aem-apis` and writes `reports/<client>/codebase-assessment.md`. |
| [`example-skill`](example-skill/SKILL.md) | Template for creating new skills. |

The upstream `adobe/skills` repository is kept for reference in `reference/adobe-skills/` (gitignored, not part of this repo).
