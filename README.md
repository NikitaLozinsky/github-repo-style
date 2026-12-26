<a name="top"></a>
<h1 align="center">GitHub Repo Style</h1>
<p align="center">A reusable agent skill for bilingual GitHub READMEs, repository metadata and offline checks.<br>Навык для оформления README на двух языках, настройки репозитория и автономных проверок.<br><em>SKILL.md · GitHub CLI · Mermaid</em></p>

<p align="center">
<a href="https://github.com/NikitaLozinsky/github-repo-style/actions/workflows/offline.yml"><img alt="Offline checks" src="https://github.com/NikitaLozinsky/github-repo-style/actions/workflows/offline.yml/badge.svg?branch=main"></a>
<a href="LICENSE"><img alt="MIT" src="https://img.shields.io/badge/License-MIT-3F826B?style=flat-square"></a>
<a href="https://github.com/NikitaLozinsky/github-repo-style/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/NikitaLozinsky/github-repo-style?style=flat-square&color=C69A54"></a>
<a href="https://github.com/NikitaLozinsky/github-repo-style/issues"><img alt="Issues" src="https://img.shields.io/github/issues/NikitaLozinsky/github-repo-style?style=flat-square&color=C69A54"></a>
</p>
<p align="center">
<img alt="Markdown" src="https://img.shields.io/badge/Markdown-222222?style=flat-square">
<img alt="GitHub CLI" src="https://img.shields.io/badge/GitHub-CLI-704827?style=flat-square">
<img alt="README languages" src="https://img.shields.io/badge/README-EN%20%2F%20RU-3F826B?style=flat-square">
</p>
<p align="center"><a href="#english">English</a> · <a href="#русский">Русский</a> · <a href="#architecture">Architecture</a> · <a href="#архитектура">Архитектура</a> · <a href="#installation">Installation</a> · <a href="#установка">Установка</a> · <a href="https://github.com/NikitaLozinsky/github-repo-style/releases">Releases</a></p>

## English

Give an agent the [PathfinderToolkit](https://github.com/NikitaLozinsky/PathfinderToolkit) publishing checklist. It inspects existing files and metadata before proposing changes.

### Features

| Area | Available functionality |
|---|---|
| README | English and Russian sections, badges, navigation and diagrams |
| Repository | Description, topics, optional homepage and license review |
| CI | Offline tests or manifest checks depending on the project |

### Example

> Use github-repo-style to prepare a bilingual README and offline checks. Show me the diff before publishing.

### Architecture

```mermaid
flowchart LR
  A["Repository"]:::entry --> B["Agent + SKILL.md"]:::runtime
  B --> C["README + CI"]:::store
  B --> D["GitHub metadata"]:::store
  classDef entry fill:#23434c,stroke:#73b1c4,color:#fff
  classDef store fill:#275343,stroke:#84bf9e,color:#fff
  classDef runtime fill:#704827,stroke:#deb175,color:#fff
```

### Installation

For agents that read ~/.agents/skills, run in PowerShell with Git installed. Use the first command for a new installation and the second for updates.

```powershell
git clone https://github.com/NikitaLozinsky/github-repo-style.git "$HOME/.agents/skills/github-repo-style"
git -C "$HOME/.agents/skills/github-repo-style" pull --ff-only
```

Start a new agent session in your target project and use the example above. GitHub operations require authenticated GitHub CLI access. Review the [checklist](SKILL.md) and licensing before publishing.

### Source, verification and history

No build step. Run offline checks from the cloned directory with Python 3.10+ and its standard library.

```powershell
python scripts/check_docs.py
```

Checks cover skill metadata and documentation structure. They do not run an agent or change a remote repository. [Change history](https://github.com/NikitaLozinsky/github-repo-style/commits/main/)

[Back to top](#top) · [Русский](#русский)

## Русский

Передайте агенту правила оформления [PathfinderToolkit](https://github.com/NikitaLozinsky/PathfinderToolkit). Сначала агент проверит файлы и настройки репозитория.

### Возможности

| Область | Что доступно |
|---|---|
| README | Английский и русский разделы, бейджи, навигация и схемы |
| Репозиторий | Описание, темы, домашняя страница при наличии и проверка лицензии |
| CI | Автономные тесты или проверка манифестов по типу проекта |

### Пример

> Оформи README на двух языках по github-repo-style и добавь автономные проверки. Покажи изменения до публикации.

### Архитектура

```mermaid
flowchart LR
  A["Репозиторий"]:::entry --> B["Агент + SKILL.md"]:::runtime
  B --> C["README + CI"]:::store
  B --> D["Настройки GitHub"]:::store
  classDef entry fill:#23434c,stroke:#73b1c4,color:#fff
  classDef store fill:#275343,stroke:#84bf9e,color:#fff
  classDef runtime fill:#704827,stroke:#deb175,color:#fff
```

### Установка

Для агентов с поддержкой ~/.agents/skills выполните команды в PowerShell с установленным Git. Первая команда устанавливает навык, вторая обновляет его.

```powershell
git clone https://github.com/NikitaLozinsky/github-repo-style.git "$HOME/.agents/skills/github-repo-style"
git -C "$HOME/.agents/skills/github-repo-style" pull --ff-only
```

Откройте новую сессию агента в целевом проекте и используйте пример выше. Для операций с GitHub нужна авторизация в GitHub CLI. Перед публикацией проверьте [правила](SKILL.md) и лицензию.

### Исходники, проверка и история

Сборка не требуется. Запускайте автономные проверки из каталога навыка с Python 3.10+ и стандартной библиотекой.

```powershell
python scripts/check_docs.py
```

Проверки охватывают метаданные навыка и структуру документации. Они не запускают агента и не меняют удалённый репозиторий. [История изменений](https://github.com/NikitaLozinsky/github-repo-style/commits/main/)

[К началу](#top) · [English](#english)
