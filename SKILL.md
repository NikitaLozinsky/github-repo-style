---
name: github-repo-style
description: >-
  Use when asked to format a GitHub repository, prepare it for publication, or
  improve its README, badges, Mermaid diagrams, metadata and offline checks.
  Provides a self-contained English and Russian documentation layout.
---

# GitHub Repo Style

Work from the target repository and the user's request. All visual conventions
are defined below. No reference project, personal configuration or separate
template is required. Apply only the sections relevant to the request.

## 1. Inspect the target

- Read local instructions, documentation, manifests, tests, workflows and license files.
  Check the working tree and preserve unrelated edits.
- Identify the intended remote, owner, repository name and default branch.
  A fork may have several remotes. Resolve ambiguity before publishing.
- With GitHub CLI access, inspect metadata using
  `gh repo view <owner>/<repo> --json description,homepageUrl,repositoryTopics,licenseInfo,defaultBranchRef`.
  Replace placeholders with verified values. An authenticated GitHub integration
  can provide the same information.
- Without GitHub access, complete local edits and list proposed remote changes.
  Omit unverified badges and links. Never invent release numbers or passing checks.

## 2. Repository settings and files

- **Description.** Explain what the project helps people do in one or two sentences.
  Mention the platform or interface when useful.
- **Homepage.** Use a verified project website or documentation URL when available.
  Leave an empty homepage empty if the project has no site.
- **Topics.** Choose 6–12 relevant lowercase tags where practical. Derive them from
  the domain, language, framework and use cases. Preserve relevant existing tags.
- **License.** Preserve the project's license and copyright notices. If a license
  is missing, confirm the license choice and rights holder before adding one.
  Never infer ownership from the account running the agent or the skill author.
- **Ignore rules.** Extend `.gitignore` for actual generated outputs, local settings,
  logs and secrets. Check tracked files separately. Avoid blanket exclusions that
  could hide source directories or test fixtures.
- **Offline checks.** Reuse existing CI where possible. For a new GitHub Actions
  workflow, use `.github/workflows/offline.yml`, the actual default branch,
  push and pull request triggers, and read-only repository access. Choose checks
  that can run without credentials or private services. Run existing unit tests
  when dependencies are available. For a documentation project, check local
  links and examples. When a required runtime is unavailable, validate manifests
  and referenced assets and explain which behavior remains untested.

## 3. README layout

Default to English and Russian unless the user specifies other languages.
Keep facts, commands and limitations consistent across translations.

### Header

1. Start with `<a name="top"></a>` and `<h1 align="center">Project Name</h1>`.
   Use the real project name. Center a short tagline in each language and an
   italic line naming the main technologies. Include a preview if one exists.
2. Center a row of linked badges for verified checks, license, latest release,
   stars and issues where applicable. Use the actual workflow file and branch.
   Use `style=flat-square` for Shields badges. Suggested colors are `#3F826B`
   for license and `#C69A54` for releases and community metrics.
3. Add a second row for the actual stack and supported languages.
4. Link to each language, architecture and installation section. Include releases
   only when available. Check anchors against the final headings.

### Mirrored sections

Under `## English` and `## Русский`, include the following as applicable.

- **Overview / Обзор.** Explain who uses the project and what they can accomplish.
- **Features / Возможности.** Pair each area with a concrete capability in a table.
- **Example / Пример.** Show a short real workflow, sample input and output,
  or screenshots with alt text. Use collapsible details for long examples.
- **Architecture / Архитектура.** Show verified relationships in a Mermaid
  flowchart. Adapt the labels and connections in this example to the project.

```mermaid
flowchart LR
  A["Input"]:::entry --> B["Processing"]:::runtime
  B --> C["Output"]:::store
  classDef entry fill:#23434c,stroke:#73b1c4,color:#fff
  classDef store fill:#275343,stroke:#84bf9e,color:#fff
  classDef runtime fill:#704827,stroke:#deb175,color:#fff
```

- **Installation and usage / Установка и использование.** State prerequisites,
  working directory and shell. Use portable paths and commands a new user can
  follow. Explain how to verify the first successful run.
- **Build and verification / Сборка и проверка.** Document supported environments,
  required configuration, build steps and tests. Separate verified results from
  instructions that still need testing. Link to releases or change history if available.
- **Navigation.** End each section with links to `#top` and the other language.

## 4. Verify and publish

Check local links, headings, diagrams, commands and translations. Run relevant
checks and review the diff for secrets, personal paths and unrelated files.
Report any checks that could not run.

Only commit, push or edit remote settings within the user's authorization.
For publication, verify the destination and branch, stage only intended files
and confirm the remote commit matches the local one. Apply requested metadata
changes with `gh repo edit <owner>/<repo>` or an equivalent integration.
Check the workflow run for that commit with `gh run watch <run-id>` or the
repository's CI interface. Recheck the published metadata and license detection.
