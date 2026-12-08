# agent-skills
My Agent Skills.

## Skills

| Skill | What it does |
| --- | --- |
| [create-skill](skills/create-skill/SKILL.md) | Turns an OSS project's documentation into skills, so the documentation and the skills share one body instead of being maintained twice. |
| [dependabot-comment](skills/dependabot-comment/SKILL.md) | Posts `@dependabot rebase` / `recreate` comments from GitHub Actions through one reusable workflow, so the PAT these comments require cannot be used for anything else. |
| [dev-flow](skills/dev-flow/SKILL.md) | Runs implementation from design through review to merge, with humans approving only the overview, the specification, and the merge, so pull requests stay understandable and within scope. |
| [github-app-private-key-aws-kms](skills/github-app-private-key-aws-kms/SKILL.md) | Delegates GitHub App JWT signing to AWS KMS, so the private key never sits in GitHub Secrets. |
| [github-auto-approve](skills/github-auto-approve/SKILL.md) | Runs auto approve across an organization so that only pull requests genuinely meeting the intended condition get approved. |
| [github-required-status-check](skills/github-required-status-check/SKILL.md) | Registers one status check per `pull_request` workflow, so the branch ruleset never needs editing when a job is added, removed, or renamed. |
| [github-trusted-tag](skills/github-trusted-tag/SKILL.md) | Lets only a dedicated GitHub App create tags, and only on the default branch's HEAD, so no tag can point at an untrusted commit. |
| [go](skills/go/SKILL.md) | Conventions and commands for Go projects: testing, linting, JSON Schema generation, error handling. |
| [manner](skills/manner/SKILL.md) | Baseline rules: write in English, never commit to a default branch, never rewrite history. |
| [pr](skills/pr/SKILL.md) | Creates a branch, commits, and opens a pull request whose description is written from the base...head diff. |
| [pr-review](skills/pr-review/SKILL.md) | Turns a pull request by someone else into documents explaining its overview, specification, and code, plus verified agent review findings, so a human without its context can review it. |
