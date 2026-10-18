# Install the workflow in a repository

## Choose the installation path

- **New repository:** if [agent-workflow-starter](https://github.com/igavriel/agent-workflow-starter) is enabled as a GitHub template, use GitHub's **Use this template** action. Otherwise create an empty repository and copy the package files without this starter's `.git/` directory. Then run the bootstrap prompt in `prompts/bootstrap.md`.
- **Existing repository:** add the shared workflow files to the existing repository's root, merge any colliding project files, and run the adoption prompt below. Do not create a nested `agent-workflow-starter/` folder or merge the template repository's Git history into the application repository.

## Existing repository: exactly what to copy

The **source** is the root of a reviewed `agent-workflow-starter` checkout. The **destination** is the root of the existing project: the folder that already contains that project's `.git/` directory and files such as its README, source folders, or package manifest. Copy the template contents into that root; the resulting layout should have `workflow/`, `templates/`, `prompts/`, `skills/`, and `scripts/` beside the project's existing files.

Copy these shared workflow items from the template into the destination root:

- The complete `workflow/`, `templates/`, `prompts/`, and `skills/` directories.
- The `scripts/` directory, which contains the OKF validator.
- `project.config.template.yml`.
- `docs/WORKFLOW.md` and `docs/THIRD-PARTY-SKILLS.md` as workflow references. `docs/EXAMPLE-FLOWS.md` is an optional source-project illustration; include it only if it is useful to the target project.
- `AGENTS.md` and `CLAUDE.md` as agent entry points. Keep only entry points for agents the project uses.
- `.gitignore`, `.gitattributes`, `.editorconfig`, and `.vscode/settings.json` only as applicable; merge their useful defaults with existing project settings.

Do not copy the template's `.git/`, `VERSION`, `CHANGELOG.md`, or `SOURCE-INVENTORY.md` into the target as project history. Do not replace the target's `README.md`; add a short workflow section and links to its existing README. Do not copy a `project.config.yml` from the template; create the target's own `project.config.yml` from `project.config.template.yml` after configuration choices are made. `docs/INSTALLATION.md` is the install guide for the template and normally stays in the template repository.

If any destination file or folder already exists, compare its contents and merge the reusable guidance deliberately. Never overwrite application code, local instructions, user changes, or custom editor settings to make the copy easier. The target repository keeps its own Git history, README, changelog, release version, and project-specific configuration.

## Ready-to-paste prompt for an existing repository

Open Claude Code or Codex with the **existing project root** as its working repository, then paste this prompt. The agent must be able to access the template source path; change that path if your checkout is elsewhere.

```text
Install the portable workflow template from `~/git/agent-workflow-starter` into this existing repository. The destination is the root of the current repository, not a new nested folder. Read the template's VERSION file and report the exact version used.

First inspect the target repository's agent instructions, README, relevant product and technical documents, directory layout, current Git state, and existing validation/CI setup selectively. Preserve all existing changes and follow the target repository's own task and branch instructions. Do not scan the full codebase or Git history without a concrete reason, and do not merge the template's Git history.

If the template files have not already been copied, copy these items from the template source into the target repository root: `workflow/`, `templates/`, `prompts/`, `skills/`, `scripts/`, `project.config.template.yml`, `docs/WORKFLOW.md`, and `docs/THIRD-PARTY-SKILLS.md`. Copy `docs/EXAMPLE-FLOWS.md` only if its source-project illustration is useful. Merge `AGENTS.md`, `CLAUDE.md`, `.gitignore`, `.gitattributes`, `.editorconfig`, `.vscode/settings.json`, and `README.md` with existing target files; do not replace local content. Keep the target's `.git/`, `VERSION`, `CHANGELOG.md`, and `SOURCE-INVENTORY.md`. Do not create `project.config.yml` from any template copy; create the target-specific file from `project.config.template.yml` after reviewing the repository and my choices.

Preserve existing documentation language conventions. For example, if product decisions are in Hebrew and technical notes are in English, leave each in its current language; do not translate or rewrite existing documents. Identify durable product direction, specifications, decisions, and technical notes by their purpose and authority, not by language. Do not migrate, duplicate, or reformat existing knowledge until you show me the source-to-target mapping and I approve it.

Ask me to choose task management independently: Jira or repository task documents. Ask separately whether product knowledge is authoritative in Notion or an in-repository OKF bundle. Recommend the existing repository's knowledge system when it is already clear, but do not silently select or migrate to another authority. If repository knowledge is selected, every durable knowledge concept in its configured bundle must use OKF with a non-empty `type`, and the configured validator must run locally and be added as a required CI check. Tasks, handoffs, token reports, README files, and technical documentation outside the knowledge bundle are not automatically OKF concepts. Never maintain competing editable records across authorities.

Inspect the configured `token-optimizer` installation and follow `workflow/TOKEN-OPTIMIZER.md`. Do not install it or enable hooks until I have reviewed its license/privacy handling and authorized installation. Record actual token measurements when available; otherwise record `unavailable`, never estimates.

Adapt the workflow to facts found in this repository. Do not assume the product is already specified because product decisions or technical notes exist. If approved product direction is missing or incomplete, begin product discovery from the repository's actual state, distinguish approved facts from assumptions and open questions, and ask only essential unanswered questions one at a time. Do not invent the product, stack, commands, constraints, success criteria, or approvals, and do not build application features during installation.

Review the proposed file changes for overwritten content, broken references, and assumptions tied to the template's source project. Present the proposed knowledge mapping before any migration. Report the template version, files copied/merged/left out, the two authority choices and locations, language conventions preserved, validator/CI status, token-optimizer status, unresolved questions, and the next action. Do not commit, push, publish, or create external Jira/Notion records unless the target repository's instructions and my explicit authorization allow it.
```

## Installation overview

```mermaid
flowchart TD
    A[Choose target repository] --> B{Does it already exist?}
    B -->|No| C[Create new repo from template action or copy shared files]
    B -->|Yes| D[Choose the existing project root as destination]
    D --> E[Copy shared folders and merge colliding files]
    C --> G[Create project.config.yml from template]
    E --> G
    G --> H[Choose task system: Jira or repo task docs]
    H --> I[Choose knowledge system: Notion or repo OKF]
    I --> J{Repository OKF selected?}
    J -->|Yes| K[Configure validator and required CI check]
    J -->|No| L[Keep Notion as knowledge authority]
    K --> M[Run bootstrap/adoption prompt]
    L --> M
    M --> N[Inspect existing state and begin or resume discovery]
    N --> O[Owner approves direction before specification]
```

For a new repository, continue with [`../prompts/bootstrap.md`](../prompts/bootstrap.md). For an existing repository, use the adoption prompt above. When repository knowledge is selected, configure the OKF validator as a required CI check and enable branch protection in the hosting settings.
