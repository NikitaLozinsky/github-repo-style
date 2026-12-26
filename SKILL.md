---
name: github-repo-style
description: >-
  Style and configure a GitHub repository following NikitaLozinsky's PathfinderToolkit standard:
  bilingual EN/RU README with centered hero header, flat-square badges, Mermaid architecture diagram,
  MIT LICENSE, .gitignore, offline GitHub Actions CI workflow, and GitHub repo metadata
  (description, homepage, topics). Use whenever the user asks to format, polish, or set up a
  GitHub repository like PathfinderToolkit.
---

# GitHub Repo Style (PathfinderToolkit Standard)

Apply this standard when asked to format, polish, or prepare a GitHub repository for publication in the style of `https://github.com/NikitaLozinsky/PathfinderToolkit`.

## 1. Repository Metadata (via `gh`)

Inspect current metadata first (`gh repo view <owner>/<repo> --json description,homepageUrl,repositoryTopics,licenseInfo`), then set missing or outdated fields with `gh repo edit`:

- **Description:** Concise 1–2 English sentences stating what the project does, target platform/game, and key interface (CLI/MCP/UMM/etc.).
- **Homepage:** External release/docs URL if applicable (e.g. Nexus Mods page); leave empty if none.
- **Topics:** 6–12 lowercase hyphenated tags covering domain, ecosystem, language, and framework (for Owlcat/WotR mods: `pathfinder`, `wotr`, `owlcat`, `unity-mod-manager`, `harmony`, `modding`, `dotnet`, `csharp`, plus project-specific tags).

## 2. Standard Root Files

- **`LICENSE`:** MIT License (`Copyright (c) <current_year> NikitaLozinsky`) unless the project already uses another license. Ensure GitHub detects it (`licenseInfo.key == "mit"`).
- **`.gitignore`:** Exclude build outputs (`bin/`, `obj/`), local release archives (`releases/`), `artifacts/`, `graphify-out/`, IDE user files (`.vs/`, `.idea/`, `*.user`, `*.DotSettings.user`), and local dumps/saves/logs. Remove already-tracked build artifacts with `git rm -r --cached` if needed.
- **`.github/workflows/offline.yml`:** Add a lightweight, deterministic CI check running on `push` and `pull_request` to the default branch (`main`/`master`):
  - For standalone .NET/Python/Node projects: build and run offline unit/schema tests.
  - For mods requiring local game DLLs (`WOTR_PATH` / `KM_PATH`): validate JSON manifests (`Info.json`, `Repository.json`), version consistency between manifests, localization completeness, and existence of referenced assets.
  - After pushing, verify the workflow finishes green via `gh run watch`.
- **Agent instructions rule:** Never create `CLAUDE.md`; use `AGENTS.md` (or project convention like `CODEX.md`).

## 3. Bilingual `README.md` Layout

Structure `README.md` in two full sections (`## English` and `## Русский`) using verified facts from the codebase only:

1. **Centered Hero Block (`<a name="top"></a>`):**
   - `<h1 align="center">Project Name</h1>`
   - Optional centered preview/screenshot (`<p align="center"><img src="..." width="..."></p>`).
   - Bilingual 2-line tagline + italic tech line.
   - **Badge row 1 (status & links, `style=flat-square`):**
     - Offline checks CI (`actions/workflows/offline.yml/badge.svg?branch=<default_branch>`)
     - License (`License-MIT-3F826B`)
     - Latest Release (`Release-vX.Y.Z-C69A54`)
     - External store/mod page if any (e.g. Nexus Mods `#DA8E35`)
     - GitHub `stars` and `issues` (`color=C69A54`)
   - **Badge row 2 (tech stack, `style=flat-square`):** Windows `#0078D4`, C#/.NET `#512BD4`, Python `#3776AB`, Unity `#222222`, UMM/Harmony `#704827`, Locales `#3F826B`, etc.
   - Centered quick-navigation links (`English · Русский · Architecture · Архитектура · Installation · Установка · Releases`).

2. **Content Sections (mirrored in `## English` and `## Русский`):**
   - **Overview:** 1–2 sentences explaining what the project does.
   - **Features / Возможности:** Markdown table (`Area | Available functionality` / `Область | Что доступно`).
   - **Visuals / Интерфейс:** Side-by-side preview table and/or collapsible `<details><summary>...</summary></details>` blocks for screenshots.
   - **Architecture / Архитектура:** `mermaid` flowchart using the PathfinderToolkit palette:
     - `classDef entry fill:#23434c,stroke:#73b1c4,color:#fff`
     - `classDef store fill:#275343,stroke:#84bf9e,color:#fff`
     - `classDef runtime fill:#704827,stroke:#deb175,color:#fff`
   - **Installation & Usage / Установка и использование:** Exact, verified steps and copy-pasteable commands.
   - **Verification & Changelog / Проверка и история изменений:** Concise summary of verified platforms/checks and recent releases.
   - **Build from source / Сборка из исходников:** Exact prerequisites, env vars, and build commands.
   - Footer navigation back to top and the other language (`[Back to top](#top) · [Русский](#русский)` / `[К началу](#top) · [English](#english)`).

## 4. Verification Checklist Before Finishing

- Commit cleanly (never commit `bin/`, `obj/`, `releases/`, `artifacts/`, or secrets).
- Push to `origin` and confirm `gh run watch` passes.
- Re-check `gh repo view` to confirm `description`, `homepageUrl`, `licenseInfo`, and `repositoryTopics` are all populated.
