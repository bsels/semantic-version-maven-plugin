# semantic-version-maven-plugin

[![Latest version](https://img.shields.io/github/v/release/bsels/semantic-version-maven-plugin?color=blue&label=GitHub+Tag&logo=GitHub)](https://github.com/bsels/semantic-version-maven-plugin/releases)
[![Maven Central Version](https://img.shields.io/maven-central/v/io.github.bsels/semantic-version-maven-plugin?color=blue&label=Maven+Central&logo=apachemaven)](https://search.maven.org/artifact/io.github.bsels/semantic-version-maven-plugin)

[![Push create release](https://github.com/bsels/semantic-version-maven-plugin/actions/workflows/push-release.yaml/badge.svg)](https://github.com/bsels/semantic-version-maven-plugin/actions/workflows/push-release.yaml)
[![Release Build](https://github.com/bsels/semantic-version-maven-plugin/actions/workflows/release-build.yaml/badge.svg?event=release)](https://github.com/bsels/semantic-version-maven-plugin/actions/workflows/release-build.yaml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
![Java Version 17](https://img.shields.io/badge/Java_Version-17-purple?logo=data:image/svg+xml;base64,PHN2ZyBoZWlnaHQ9IjIwMHB4IiB3aWR0aD0iMjAwcHgiIHZlcnNpb249IjEuMSIgaWQ9IkNhcGFfMSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIiB4bWxuczp4bGluaz0iaHR0cDovL3d3dy53My5vcmcvMTk5OS94bGluayIgdmlld0JveD0iMCAwIDUwMi42MzIgNTAyLjYzMiIgeG1sOnNwYWNlPSJwcmVzZXJ2ZSIgZmlsbD0iIzAwMDAwMCI+PGcgaWQ9IlNWR1JlcG9fYmdDYXJyaWVyIiBzdHJva2Utd2hpdGVpZHRoPSIwIj48L2c+PGcgaWQ9IlNWR1JlcG9fdHJhY2VyQ2FycmllciIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48L2c+PGcgaWQ9IlNWR1JlcG9faWNvbkNhcnJpZXIiPiA8Zz4gPGc+IDxwYXRoIHN0eWxlPSJmaWxsOndoaXRlOyIgZD0iTTI0MC44NjQsMjY5Ljg5NGMwLDAtMjguMDItNTMuOTkyLTI2Ljk4NS05My40NDVjMC43NTUtMjguMTkzLDY0LjMyNC01Ni4wNjIsODkuMjgxLTk2LjUyOSBDMzI4LjA3NCwzOS40MzEsMzAwLjA1NCwwLDMwMC4wNTQsMHM2LjIzNCwyOS4wNzctMTAuMzc2LDU5LjE0N2MtMTYuNjA5LDMwLjExMy03Ny45MTQsNDcuNzc5LTEwMS43NDksOTkuNjc5IFMyNDAuODY0LDI2OS44OTQsMjQwLjg2NCwyNjkuODk0eiI+PC9wYXRoPiA8cGF0aCBzdHlsZT0iZmlsbDp3aGl0ZTsiIGQ9Ik0zNDUuNzQxLDEwNS44NjljMCwwLTk1LjQ5NCwzNi4zNDctOTUuNDk0LDc3Ljg0OWMwLDQxLjU0NSwyNS45MjgsNTUuMDI3LDMwLjExMyw2OC41MDkgYzQuMTQyLDEzLjUyNS03LjI2OSwzNi4zNDctNy4yNjksMzYuMzQ3czM3LjM2MS0yNS45NSwzMS4xMDUtNTYuMDYyYy02LjIzNC0zMC4xMTMtMzUuMjktMzkuNDc1LTE4LjY1OS02OS41NDQgQzI5Ni42NDYsMTQyLjc5OSwzNDUuNzQxLDEwNS44NjksMzQ1Ljc0MSwxMDUuODY5eiI+PC9wYXRoPiA8cGF0aCBzdHlsZT0iZmlsbDp3aGl0ZTsiIGQ9Ik0yMzAuNTEsMzI0Ljc0OGM4OC4yNDYtMy4xNDksMTIwLjQzLTMwLjk5NywxMjAuNDMtMzAuOTk3IGMtNTcuMDc2LDE1LjU1My0yMDguNjU0LDE0LjUzOS0yMDkuNzExLDMuMTI4Yy0xLjAxNC0xMS40MTEsNDYuNzAxLTIwLjc3Myw0Ni43MDEtMjAuNzczcy03NC43MjEsMC04MC45NTUsMTguNjggQzEwMC43NCwzMTMuNDY3LDE0Mi4zMjgsMzI3LjgzMywyMzAuNTEsMzI0Ljc0OHoiPjwvcGF0aD4gPHBhdGggc3R5bGU9ImZpbGw6d2hpdGU7IiBkPSJNMzU4LjE4NywzNjguNDk0YzAsMCw4Ni4zNjktMTguNDIxLDc3LjgyNy02NS4zMzhjLTEwLjM1NC01Ny4xMTktNzAuNTgtMjQuOTM2LTcwLjU4LTI0LjkzNiBzNDIuNjAyLDAsNDYuNzIyLDI1LjkyOEM0MTYuMzIsMzMwLjA5OCwzNTguMTg3LDM2OC40OTQsMzU4LjE4NywzNjguNDk0eiI+PC9wYXRoPiA8cGF0aCBzdHlsZT0iZmlsbDp3aGl0ZTsiIGQ9Ik0zMTUuNjI4LDM0My42MDFjMCwwLTIxLjc2NSw1LjcxNi01NC4wMTMsOS4zNGMtNDMuMjI4LDQuODUzLTk1LjQ5NCwxLjAxNC05OS42NTctNi4yNTYgYy00LjA5OC03LjI2OSw3LjI2OS0xMS40MTEsNy4yNjktMTEuNDExYy01MS45MjEsMTIuNDY4LTIzLjUxMiwzNC4yMzMsMzcuMzM5LDM4LjQxOGM1Mi4xNTgsMy41NTksMTI5Ljc5MS0xNS41NzQsMTI5Ljc5MS0xNS41NzQgTDMxNS42MjgsMzQzLjYwMXoiPjwvcGF0aD4gPHBhdGggc3R5bGU9ImZpbGw6d2hpdGU7IiBkPSJNMTgxLjczOCwzODguOTQzYzAsMC0yMy41NTUsMC42NjktMjQuOTM2LDEzLjEzN2MtMS4zNTksMTIuMzgyLDE0LjQ5NiwyMy41MTIsNzIuNjUsMjYuOTY0IGM1OC4xMzMsMy40NTEsOTguOTg4LTE1Ljg5OCw5OC45ODgtMTUuODk4bC0yNi4yOTUtMTUuOTYyYzAsMC0xNi42MzEsMy40OTQtNDIuMjM2LDYuOTQ2IGMtMjUuNjI2LDMuNDczLTc4LjE3My0yLjc4My04MC4yNDMtNy41OTNDMTc3LjU1MywzOTEuNjgyLDE4MS43MzgsMzg4Ljk0MywxODEuNzM4LDM4OC45NDN6Ij48L3BhdGg+IDxwYXRoIHN0eWxlPSJmaWxsOndoaXRlOyIgZD0iTTQwNy45OTQsNDQ1LjAwNWM4Ljk5NS05LjcwNy0yLjc4My0xNy4zMjEtMi43ODMtMTcuMzIxczQuMTQyLDQuODUzLTEuMzM3LDEwLjM3NiBjLTUuNTQ0LDUuNTIyLTU2LjA4NCwxOS4zNDktMTM3LjA2MSwyMy41MTJjLTgwLjk1NSw0LjE2My0xNjguODU2LTcuNjE1LTE3MS42MzktMTcuOTkgYy0yLjY5Ni0xMC4zNzYsNDUuMDE4LTE4LjY1OSw0NS4wMTgtMTguNjU5Yy01LjUyMiwwLjY5LTcxLjk2LDIuMDcxLTc0LjA3NCwyMC4wODJjLTIuMDcxLDE3Ljk2OCwyOS4wNTYsMzIuNTA3LDE1My42NywzMi41MDcgQzM0NC4zMzksNDc3LjQ5MSwzOTkuMDQyLDQ1NC42NDcsNDA3Ljk5NCw0NDUuMDA1eiI+PC9wYXRoPiA8cGF0aCBzdHlsZT0iZmlsbDp3aGl0ZTsiIGQ9Ik0zNTkuNTY4LDQ4NS44MTdjLTU0LjY4MiwxMS4wNDQtMjIwLjczNCw0LjA3Ny0yMjAuNzM0LDQuMDc3czEwNy45MTksMjUuNjI2LDIzMS4xMDksNC4xODUgYzU4Ljg4OC0xMC4yNjgsNjIuMzE4LTM4Ljc2Myw2Mi4zMTgtMzguNzYzUzQxNC4yNSw0NzQuNzA4LDM1OS41NjgsNDg1LjgxN3oiPjwvcGF0aD4gPC9nPiA8Zz4gPC9nPiA8Zz4gPC9nPiA8Zz4gPC9nPiA8Zz4gPC9nPiA8Zz4gPC9nPiA8Zz4gPC9nPiA8Zz4gPC9nPiA8Zz4gPC9nPiA8Zz4gPC9nPiA8Zz4gPC9nPiA8Zz4gPC9nPiA8Zz4gPC9nPiA<Zz4gPC9nPiA8Zz4gPC9nPiA8Zz4gPC9nPiA8L2c+IDwvZz48L3N2Zz4=)

A Maven plugin for automated semantic versioning with Markdown-based changelog management.

## Table of Contents

- [Overview](#overview)
- [Requirements](#requirements)
- [Installation](#installation)
- [Goals](#goals)
    - [create](#create)
        - [Changelog entry templates](#changelog-entry-templates)
    - [update](#update)
    - [verify](#verify)
    - [graph](#graph)
- [Configuration Properties](#configuration-properties)
- [Examples](#examples)
- [GitHub Action Integration](#github-action-integration)
    - [Release Workflow](#release-workflow)
    - [Pull Request Workflow](#pull-request-workflow)
- [Maintenance Scripts](#maintenance-scripts)
- [License](#license)

## Overview

The Semantic Version Maven Plugin automates version management using semantic versioning principles (MAJOR.MINOR.PATCH).
It integrates changelog management through Markdown files, enabling you to:

- Create version bump specifications with Markdown changelog entries
- Automatically update POM file versions based on semantic versioning rules
- Maintain synchronized changelog files across single and multi-module Maven projects
- Support multiple versioning strategies for different project structures

## Requirements

- **Java**: 17 or higher
- **Maven**: 3.9.12 or higher

## Installation

Add the plugin to your `pom.xml`:

```xml

<build>
    <plugins>
        <plugin>
            <groupId>io.github.bsels</groupId>
            <artifactId>semantic-version-maven-plugin</artifactId>
            <version>1.8.2</version>
        </plugin>
    </plugins>
</build>
```

With the plugin declared in your POM, use the prefix `semantic-version`, for example
`./mvnw semantic-version:verify` (not `semantic-version-maven-plugin:verify`).

## Goals

- **create**: Creates a version Markdown file for specifying version bumps.
- **update**: Updates POM file versions and CHANGELOG.md files based on version Markdown files.
- **verify**: Verifies that version Markdown files are consistent with the project scope.
- **graph**: Generates a JSON representation of the project dependency graph.

### create

**Full name**: `io.github.bsels:semantic-version-maven-plugin:create`

**Description**: Creates a version Markdown file that specifies which projects should receive which type of semantic
version bump (PATCH, MINOR, or MAJOR). The goal provides an interactive interface to select projects and their version
bump types, and allows you to write changelog entries either inline or via an external editor.

**Phase**: Not bound to any lifecycle phase (standalone goal)

#### Configuration Properties

| Property                           | Type                 | Default                                                           | Description                                                                                                                                                                                                                                                                                                                   |
|------------------------------------|----------------------|-------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `versioning.modus`                 | `Modus`              | `PROJECT_VERSION`                                                 | Versioning strategy:<br/>• `PROJECT_VERSION`: All projects in multi-module builds<br/>• `REVISION_PROPERTY`: Only current project using the `revision` property<br/>• `PROJECT_VERSION_ONLY_LEAFS`: Only leaf projects (no modules)                                                                                           |
| `versioning.identifier`            | `ArtifactIdentifier` | `GROUP_ID_AND_ARTIFACT_ID`                                        | Artifact key format in version Markdown files:<br/>• `GROUP_ID_AND_ARTIFACT_ID`: use `groupId:artifactId` keys (default)<br/>• `ONLY_ARTIFACT_ID`: use artifactId only when all modules share the same groupId                                                                                                                |
| `versioning.directory`             | `Path`               | `.versioning`                                                     | Directory for storing version Markdown files                                                                                                                                                                                                                                                                                  |
| `versioning.dryRun`                | `boolean`            | `false`                                                           | Preview changes without writing files                                                                                                                                                                                                                                                                                         |
| `versioning.backup`                | `boolean`            | `false`                                                           | Create backup of files before modification                                                                                                                                                                                                                                                                                    |
| `versioning.commit.message.create` | `String`             | `Created version Markdown file for {numberOfProjects} project(s)` | Commit message template for version Markdown file creation. Use `{numberOfProjects}` placeholder for project count                                                                                                                                                                                                            |
| `versioning.git`                   | `Git`                | `NO_GIT`                                                          | Defines the git operation mode:<br/>• `NO_GIT`: no git operations will be performed<br/>• `STAGING`: stage all changed files (added to the git index)<br/>• `STASH`: added changed files to the git staging (deprecated since 1.5.0: use STAGING)<br/>• `COMMIT`: commit all changed files with the configured commit message |
| `versioning.template.ignore`       | `boolean`            | `false`                                                           | If you have a template file defined but you want to ignore it                                                                                                                                                                                                                                                                 |

#### Example Usage

**Basic usage** (interactive mode):

```bash
mvn io.github.bsels:semantic-version-maven-plugin:create
```

**With custom versioning directory**:

```bash
mvn io.github.bsels:semantic-version-maven-plugin:create \
  -Dversioning.directory=.versions
```

**Dry-run to preview**:

```bash
mvn io.github.bsels:semantic-version-maven-plugin:create \
  -Dversioning.dryRun=true
```

**Multi-module project (leaf projects only)**:

```bash
mvn io.github.bsels:semantic-version-maven-plugin:create \
  -Dversioning.modus=PROJECT_VERSION_ONLY_LEAFS
```

#### Changelog entry templates

Repositories can enforce a uniform changelog entry format by adding
`.versioning/template.md`. When this file exists, the `create` goal prompts for the declared
variables and renders the Markdown body instead of accepting free-form input or opening an editor.

<!-- @formatter:off -->
```markdown
---
variables:
  issueKey:
    prompt: "Jira issue key"
    pattern: "[A-Z]+-\\d+"
  description:
    prompt: "What changed?"
sections:
  issues:
    addPrompt: "Add another issue?"
  descriptions:
    addPrompt: "More descriptions?"
---

{{#issues}}
- [{{issueKey}}](https://company.atlassian.net/browse/{{issueKey}})
{{#descriptions}}
  - {{description}}
{{/descriptions}}
{{/issues}}
```
<!-- @formatter:on -->

| Setting                     | Type                    | Default               | Description                                                            |
|-----------------------------|-------------------------|-----------------------|------------------------------------------------------------------------|
| `variables.<name>.prompt`   | `String`                | Variable name         | Text displayed when collecting the variable value.                     |
| `variables.<name>.pattern`  | Java regular expression | -                     | The complete input value must match; invalid input is requested again. |
| `sections.<name>.addPrompt` | `String`                | `Add another <name>?` | Text displayed after each completed section iteration.                 |

`{{name}}` inserts a variable. `{{#name}}...{{/name}}` defines a repeatable section, and
sections can be nested. Every section collects at least one iteration; after each iteration its
add-another question accepts `y` or `Y` to collect another. Sections do not need to be declared in
front matter unless their question should be customized.

Variables and section questions are prompted in body order, not declaration order. A variable
used more than once in the same block is prompted only at its first occurrence. Blank values and
values that do not match their pattern are requested again. Undeclared variables are rejected,
while declared variables that are not used in the body produce a warning and are skipped.
Partials, parents, blocks, inverted sections, and custom delimiters are not supported.

A local template can instead point to a template in another git repository:

```markdown
---
remote: git@github.com:org/versioning-standards.git
path: changelog-template.md
ref: main
---
```

`remote` accepts SSH, HTTPS, and other git URLs and uses the developer's existing git
authentication. `path` defaults to `.versioning/template.md`; `ref` may be a branch or tag and
defaults to the remote's default branch. Commit SHAs and nested remote references are not
supported.

Successfully fetched templates are cached at `.versioning/.template.cache.md`. If a later fetch
fails, the cached template is used with a warning; without a cache, the goal fails. Add the cache
file to `.gitignore`:

```gitignore
.versioning/.template.cache.md
```

Without `.versioning/template.md`, the `create` goal behaves as before.

Ready-to-use examples are available for
[local templates](src/test/resources/itests/changelog-templates/local.md),
[sectioned templates](src/test/resources/itests/changelog-templates/repeatable.md),
[nested sections](src/test/resources/itests/changelog-templates/nested.md), and
[remote references](src/test/resources/itests/changelog-templates/remote-reference.md).

More advanced examples
cover [Keep a Changelog categories](src/test/resources/itests/changelog-templates/keep-a-changelog.md), [Conventional Commits breaking changes](src/test/resources/itests/changelog-templates/conventional-breaking-change.md),
and a structured [security advisory](src/test/resources/itests/changelog-templates/security-advisory.md).

They draw on the conventions documented
by [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/),
and [GitHub release notes](https://docs.github.com/en/repositories/releasing-projects-on-github/automatically-generated-release-notes).

---

### update

**Full name**: `io.github.bsels:semantic-version-maven-plugin:update`

**Description**: Updates POM file versions and CHANGELOG.md files based on version Markdown files created by the
`create` goal. The goal reads version bump specifications from Markdown files, applies semantic versioning to project
versions, updates dependencies in multi-module projects, and merges changelog entries into CHANGELOG.md files.

**Phase**: Not bound to any lifecycle phase (standalone goal)

#### Configuration Properties

| Property                                 | Type                   | Default                                                   | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
|------------------------------------------|------------------------|-----------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `versioning.bump`                        | `VersionBump`          | `FILE_BASED`                                              | Version bump strategy:<br/>• `FILE_BASED`: Use version Markdown files from `.versioning` directory<br/>• `MAJOR`: Apply MAJOR version bump to all projects<br/>• `MINOR`: Apply MINOR version bump to all projects<br/>• `PATCH`: Apply PATCH version bump to all projects<br/>• `SUFFIX_ONLY`: Only update the version suffix (requires `versioning.suffix`)                                                                                                                                                                                                                                                                           |
| `versioning.modus`                       | `Modus`                | `PROJECT_VERSION`                                         | Versioning strategy:<br/>• `PROJECT_VERSION`: All projects in multi-module builds<br/>• `REVISION_PROPERTY`: Only current project using the `revision` property<br/>• `PROJECT_VERSION_ONLY_LEAFS`: Only leaf projects (no modules)                                                                                                                                                                                                                                                                                                                                                                                                     |
| `versioning.identifier`                  | `ArtifactIdentifier`   | `GROUP_ID_AND_ARTIFACT_ID`                                | Artifact key format in version Markdown files:<br/>• `GROUP_ID_AND_ARTIFACT_ID`: use `groupId:artifactId` keys (default)<br/>• `ONLY_ARTIFACT_ID`: use artifactId only when all modules share the same groupId                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `versioning.directory`                   | `Path`                 | `.versioning`                                             | Directory containing version Markdown files                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `versioning.dryRun`                      | `boolean`              | `false`                                                   | Preview changes without writing files                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| `versioning.backup`                      | `boolean`              | `false`                                                   | Create backup of POM and CHANGELOG files before modification                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| `versioning.commit.message.update`       | `String`               | `Updated {numberOfProjects} project version(s) [skip ci]` | Commit message template for version updates. Use `{numberOfProjects}` placeholder for project count                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `versioning.dependency.bump.message`     | `String`               | `Project version bumped as result of dependency bumps`    | Changelog entry text used when a project version is bumped because of dependency updates                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| `versioning.update.scripts`              | `String`               | `-`                                                       | Script paths to execute per updated module, separated by the OS path separator (`:` on Unix-like systems, `;` on Windows). Each script runs in the module directory with `CURRENT_VERSION`, `NEW_VERSION`, `DRY_RUN` (`true` or `false`), `GIT_STASH` (`true` or `false`. Deprecated since 1.5.0: use `GIT_STAGING`), `GIT_STAGING` (`true` or `false`), `PROJECT_PATH` (absolute path to module directory) and `EXECUTION_DATE` (yyyy-MM-dd) environment variables. For instance, to automate deprecation version management: `-Dversioning.update.scripts=./update-deprecation-version.sh` (adjusting the paths to the project root). |
| `versioning.version.header`              | `String`               | `{version} - {date#yyyy-MM-dd}`                           | Header format for version Markdown files. Supports `{version}` and `{date#yyyy-MM-dd}` placeholders; date uses a `DateTimeFormatter` pattern.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| `versioning.changelog.header`            | `String`               | `Changelog`                                               | Header label for the changelog title (H1)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `versioning.major.header`                | `String`               | `Major`                                                   | Header label for major changes in the changelog                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| `versioning.minor.header`                | `String`               | `Minor`                                                   | Header label for minor changes in the changelog                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| `versioning.patch.header`                | `String`               | `Patch`                                                   | Header label for patch changes in the changelog                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| `versioning.other.header`                | `String`               | `Other`                                                   | Header label for non-semantic changes in the changelog                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `versioning.suffix`                      | `String`               | `-`                                                       | Optional suffix to append to the bumped version (e.g., `-BETA`, `-RC1`). If it doesn't start with a dash, one will be automatically added.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              
| `versioning.handleProjectBuildTimestamp` | `HandleBuildTimestamp` | `SKIP`                                                    | Strategy for handling project build timestamp (`project.build.outputTimestamp`):<br/>• `SKIP`: Do not process or alter the build timestamp<br/>• `UPDATE_ONLY`: Update the build timestamp if it already exists<br/>• `UPSERT`: Update the build timestamp if it exists, or create it if missing                                                                                                                                                                                                                                                                                                                                        |
| `versioning.git`                         | `Git`                  | `NO_GIT`                                                  | Defines the git operation mode:<br/>• `NO_GIT`: no git operations will be performed<br/>• `STAGING`: stage all changed files (added to the git index)<br/>• `STASH`: added changed files to the git staging (deprecated since 1.5.0: use STAGING)<br/>• `COMMIT`: commit all changed files with the configured commit message                                                                                                                                                                                                                                                                                                           |

#### Example Usage

**Basic usage** (file-based versioning):

```bash
mvn io.github.bsels:semantic-version-maven-plugin:update
```

**Force MAJOR version bump** (override version files):

```bash
mvn io.github.bsels:semantic-version-maven-plugin:update \
  -Dversioning.bump=MAJOR
```

**Force MINOR version bump**:

```bash
mvn io.github.bsels:semantic-version-maven-plugin:update \
  -Dversioning.bump=MINOR
```

**Force PATCH version bump**:

```bash
mvn io.github.bsels:semantic-version-maven-plugin:update \
  -Dversioning.bump=PATCH
```

**Dry-run to preview changes**:

```bash
mvn io.github.bsels:semantic-version-maven-plugin:update \
  -Dversioning.dryRun=true
```

**With backup files**:

```bash
mvn io.github.bsels:semantic-version-maven-plugin:update \
  -Dversioning.backup=true
```

**Custom versioning directory**:

```bash
mvn io.github.bsels:semantic-version-maven-plugin:update \
  -Dversioning.directory=.versions
```

**Custom version file header**:

```bash
mvn io.github.bsels:semantic-version-maven-plugin:update \
  -Dversioning.version.header='Release {version} ({date#yyyy-MM-dd})'
```

**Multi-module project with revision property**:

```bash
mvn io.github.bsels:semantic-version-maven-plugin:update \
  -Dversioning.modus=REVISION_PROPERTY
```

**With version suffix**:

```bash
mvn io.github.bsels:semantic-version-maven-plugin:update \
  -Dversioning.suffix=BETA
```

---

### verify

**Full name**: `io.github.bsels:semantic-version-maven-plugin:verify`

**Description**: Verifies that version Markdown files are consistent with the project scope. The goal reads version
Markdown files, validates that all referenced artifacts exist in scope, enforces the selected verification mode, and
optionally requires consistent version bumps across all projects. When `versioning.git` is not `NO_GIT`, it runs
`git status` before verification. This goal does not write files; `versioning.dryRun` and `versioning.backup` have no
effect.

**Phase**: Not bound to any lifecycle phase (standalone goal)

#### Configuration Properties

| Property                             | Type                 | Default                    | Description                                                                                                                                                                                                                                                                                                                                                                                               |
|--------------------------------------|----------------------|----------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `versioning.verification.mode`       | `VerificationMode`   | `ALL_PROJECTS`             | Verification scope:<br/>• `NONE`: skip verification<br/>• `AT_LEAST_ONE_PROJECT`: require at least one version-marked project<br/>• `DEPENDENT_PROJECTS`: require all dependent projects to be version-marked<br/>• `ALL_PROJECTS`: all projects in scope must be version-marked                                                                                                                          |
| `versioning.verification.consistent` | `boolean`            | `false`                    | When `true`, all version-marked projects must share the same version bump type                                                                                                                                                                                                                                                                                                                            |
| `versioning.modus`                   | `Modus`              | `PROJECT_VERSION`          | Project scope for verification:<br/>• `PROJECT_VERSION`: all projects in multi-module builds<br/>• `REVISION_PROPERTY`: only current project using the `revision` property<br/>• `PROJECT_VERSION_ONLY_LEAFS`: only leaf projects (no modules)                                                                                                                                                            |
| `versioning.identifier`              | `ArtifactIdentifier` | `GROUP_ID_AND_ARTIFACT_ID` | Artifact key format in version Markdown files:<br/>• `GROUP_ID_AND_ARTIFACT_ID`: use `groupId:artifactId` keys (default)<br/>• `ONLY_ARTIFACT_ID`: use artifactId only when all modules share the same groupId                                                                                                                                                                                            |
| `versioning.directory`               | `Path`               | `.versioning`              | Directory containing version Markdown files                                                                                                                                                                                                                                                                                                                                                               |
| `versioning.git`                     | `Git`                | `NO_GIT`                   | Git mode. Any value other than `NO_GIT` triggers a `git status` check before verification. Supported modes:<br/>• `NO_GIT`: no git operations will be performed<br/>• `STAGING`: stage all changed files (added to the git index)<br/>• `STASH`: added changed files to the git staging (deprecated since 1.5.0: use STAGING)<br/>• `COMMIT`: commit all changed files with the configured commit message |

#### Example Usage

**Basic verification**:

```bash
mvn io.github.bsels:semantic-version-maven-plugin:verify
```

**Verify dependent projects and require consistent bumps**:

```bash
mvn io.github.bsels:semantic-version-maven-plugin:verify \
  -Dversioning.verification.mode=DEPENDENT_PROJECTS \
  -Dversioning.verification.consistent=true
```

---

### graph

**Full name**: `io.github.bsels:semantic-version-maven-plugin:graph`

**Description**: Generates a JSON representation of the dependency graph for Maven projects within the current execution
scope. It identifies internal dependencies between projects and can output the graph either to the console or to a
specified file. The output includes transitive dependencies sorted in build order (topological order).

**Phase**: Not bound to any lifecycle phase (standalone goal)

#### Configuration Properties

| Property                   | Type          | Default               | Description                                                                                                                                                                                                                                 |
|----------------------------|---------------|-----------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `versioning.graphOutput`   | `GraphOutput` | `ARTIFACT_AND_FOLDER` | Specifies the graph output format:<br/>• `ARTIFACT_ONLY`: Only Maven artifact identifiers<br/>• `FOLDER_ONLY`: Only project folder paths<br/>• `ARTIFACT_AND_FOLDER`: Both artifact identifiers and folder paths                            |
| `versioning.outputFile`    | `Path`        | `-`                   | Path to the output file. If not specified, the graph is printed to the console.                                                                                                                                                             |
| `versioning.relativePaths` | `boolean`     | `true`                | When `true`, project folder paths are resolved relative to the execution root; otherwise, absolute paths are used.                                                                                                                          |
| `versioning.modus`         | `Modus`       | `PROJECT_VERSION`     | Project scope for the graph:<br/>• `PROJECT_VERSION`: All projects in multi-module builds<br/>• `REVISION_PROPERTY`: Only current project using the `revision` property<br/>• `PROJECT_VERSION_ONLY_LEAFS`: Only leaf projects (no modules) |

#### Output Format Description

The generated JSON is a map where each key is a project's artifact identifier (`groupId:artifactId`), and the value is a
list of its internal dependencies.

**ARTIFACT_ONLY**:

```json
{
  "io.github.bsels:parent": [],
  "io.github.bsels:child": [
    "io.github.bsels:parent"
  ]
}
```

**FOLDER_ONLY**:

```json
{
  "io.github.bsels:parent": [],
  "io.github.bsels:child": [
    "."
  ]
}
```

**ARTIFACT_AND_FOLDER**:

```json
{
  "io.github.bsels:parent": [],
  "io.github.bsels:child": [
    {
      "artifact": {
        "groupId": "io.github.bsels",
        "artifactId": "parent"
      },
      "folder": "."
    }
  ]
}
```

#### Example Usage

**Basic usage** (print to console):

```bash
mvn io.github.bsels:semantic-version-maven-plugin:graph
```

**Write to file with absolute paths**:

```bash
mvn io.github.bsels:semantic-version-maven-plugin:graph \
  -Dversioning.outputFile=graph.json \
  -Dversioning.relativePaths=false
```

**Artifact-only output**:

```bash
mvn io.github.bsels:semantic-version-maven-plugin:graph \
  -Dversioning.graphOutput=ARTIFACT_ONLY
```

## Configuration Properties

### Common Properties

These properties apply to `create`, `update`, and `verify` goals. The `verify` goal does not use
`versioning.dryRun` or `versioning.backup`:

| Property                | Type                 | Default                    | Description                                                                                                                                                                                                                                                                                                                   |
|-------------------------|----------------------|----------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `versioning.modus`      | `Modus`              | `PROJECT_VERSION`          | Defines versioning strategy for project structure:<br/>• `PROJECT_VERSION`: Process all projects in topological order<br/>• `REVISION_PROPERTY`: Process only the current project using the `revision` property<br/>• `PROJECT_VERSION_ONLY_LEAFS`: Process only leaf projects (no child modules)                             |
| `versioning.identifier` | `ArtifactIdentifier` | `GROUP_ID_AND_ARTIFACT_ID` | Artifact key format in version Markdown files:<br/>• `GROUP_ID_AND_ARTIFACT_ID`: use `groupId:artifactId` keys (default)<br/>• `ONLY_ARTIFACT_ID`: use artifactId only when all modules share the same groupId                                                                                                                |
| `versioning.directory`  | `Path`               | `.versioning`              | Directory path for version Markdown files (absolute or relative to project root)                                                                                                                                                                                                                                              |
| `versioning.dryRun`     | `boolean`            | `false`                    | When `true`, performs all operations without writing files (logs output instead)                                                                                                                                                                                                                                              |
| `versioning.backup`     | `boolean`            | `false`                    | When `true`, creates `.bak` backup files before modifying POM and CHANGELOG files                                                                                                                                                                                                                                             |
| `versioning.git`        | `Git`                | `NO_GIT`                   | Defines the git operation mode:<br/>• `NO_GIT`: no git operations will be performed<br/>• `STAGING`: stage all changed files (added to the git index)<br/>• `STASH`: added changed files to the git staging (deprecated since 1.5.0: use STAGING)<br/>• `COMMIT`: commit all changed files with the configured commit message |

### create-Specific Properties

| Property                           | Type     | Default                                                           | Description                                                                                                                               |
|------------------------------------|----------|-------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| `versioning.commit.message.create` | `String` | `Created version Markdown file for {numberOfProjects} project(s)` | Commit message template used when creating version Markdown files. The `{numberOfProjects}` placeholder is replaced with the actual count |

### update-Specific Properties

| Property                                 | Type                   | Default                                                   | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
|------------------------------------------|------------------------|-----------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `versioning.bump`                        | `VersionBump`          | `FILE_BASED`                                              | Determines version increment strategy:<br/>• `FILE_BASED`: Read version bumps from Markdown files in `.versioning` directory<br/>• `MAJOR`: Force MAJOR version increment (X.0.0) for all projects<br/>• `MINOR`: Force MINOR version increment (0.X.0) for all projects<br/>• `PATCH`: Force PATCH version increment (0.0.X) for all projects<br/>• `SUFFIX_ONLY`: Only update the version suffix (requires `versioning.suffix`)                                                                                                                                                                                                       |
| `versioning.commit.message.update`       | `String`               | `Updated {numberOfProjects} project version(s) [skip ci]` | Commit message template used when updating project versions. The `{numberOfProjects}` placeholder is replaced with the actual count                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `versioning.dependency.bump.message`     | `String`               | `Project version bumped as result of dependency bumps`    | Changelog entry text used when a project version is bumped because of dependency updates                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| `versioning.update.scripts`              | `String`               | `-`                                                       | Script paths to execute per updated module, separated by the OS path separator (`:` on Unix-like systems, `;` on Windows). Each script runs in the module directory with `CURRENT_VERSION`, `NEW_VERSION`, `DRY_RUN` (`true` or `false`), `GIT_STASH` (`true` or `false`. Deprecated since 1.5.0: use `GIT_STAGING`), `GIT_STAGING` (`true` or `false`), `PROJECT_PATH` (absolute path to module directory) and `EXECUTION_DATE` (yyyy-MM-dd) environment variables. For instance, to automate deprecation version management: `-Dversioning.update.scripts=./update-deprecation-version.sh` (adjusting the paths to the project root). |
| `versioning.version.header`              | `String`               | `{version} - {date#yyyy-MM-dd}`                           | Header format for version Markdown files. Supports `{version}` and `{date#yyyy-MM-dd}` placeholders; date uses a `DateTimeFormatter` pattern.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| `versioning.changelog.header`            | `String`               | `Changelog`                                               | Header label for the changelog title (H1)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `versioning.major.header`                | `String`               | `Major`                                                   | Header label for major changes in the changelog                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| `versioning.minor.header`                | `String`               | `Minor`                                                   | Header label for minor changes in the changelog                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| `versioning.patch.header`                | `String`               | `Patch`                                                   | Header label for patch changes in the changelog                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| `versioning.other.header`                | `String`               | `Other`                                                   | Header label for non-semantic changes in the changelog                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `versioning.suffix`                      | `String`               | `-`                                                       | Optional suffix to append to the bumped version (e.g., `-BETA`, `-RC1`). If it doesn't start with a dash, one will be automatically added.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              
| `versioning.handleProjectBuildTimestamp` | `HandleBuildTimestamp` | `SKIP`                                                    | Strategy for handling project build timestamp (`project.build.outputTimestamp`):<br/>• `SKIP`: Do not process or alter the build timestamp<br/>• `UPDATE_ONLY`: Update the build timestamp if it already exists<br/>• `UPSERT`: Update the build timestamp if it exists, or create it if missing                                                                                                                                                                                                                                                                                                                                        |

### verify-Specific Properties

| Property                             | Type               | Default        | Description                                                                                                                                                                                                                                                                      |
|--------------------------------------|--------------------|----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `versioning.verification.mode`       | `VerificationMode` | `ALL_PROJECTS` | Verification scope:<br/>• `NONE`: skip verification<br/>• `AT_LEAST_ONE_PROJECT`: require at least one version-marked project<br/>• `DEPENDENT_PROJECTS`: require all dependent projects to be version-marked<br/>• `ALL_PROJECTS`: all projects in scope must be version-marked |
| `versioning.verification.consistent` | `boolean`          | `false`        | When `true`, all version-marked projects must share the same version bump type                                                                                                                                                                                                   |

### graph-Specific Properties

| Property                   | Type          | Default               | Description                                                                                                                                                                        |
|----------------------------|---------------|-----------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `versioning.graphOutput`   | `GraphOutput` | `ARTIFACT_AND_FOLDER` | Specifies the graph output format:<br/>• `ARTIFACT_ONLY`: Only artifact identifiers<br/>• `FOLDER_ONLY`: Only folder paths<br/>• `ARTIFACT_AND_FOLDER`: Artifacts and folder paths |
| `versioning.outputFile`    | `Path`        | `-`                   | Path to the output file. If not specified, output is printed to the console.                                                                                                       |
| `versioning.relativePaths` | `boolean`     | `true`                | When `true`, project paths are relative to execution root; otherwise, absolute.                                                                                                    |

## Examples

### Example 1: Single Project Workflow

1. **Create version specification**:
   ```bash
   mvn io.github.bsels:semantic-version-maven-plugin:create
   ```
    - Select MINOR version bump
    - Enter changelog: "Added new user authentication feature"

2. **Preview changes**:
   ```bash
   mvn io.github.bsels:semantic-version-maven-plugin:update -Dversioning.dryRun=true
   ```

3. **Apply version update**:
   ```bash
   mvn io.github.bsels:semantic-version-maven-plugin:update
   ```

### Example 2: Multi-Module Project Workflow

1. **Create version specifications for multiple modules**:
   ```bash
   mvn io.github.bsels:semantic-version-maven-plugin:create
   ```
    - Select `module-api` → MAJOR (breaking changes)
    - Select `module-core` → MINOR (new features)
    - Enter changelog for each module

2. **Update with backups**:
   ```bash
   mvn io.github.bsels:semantic-version-maven-plugin:update -Dversioning.backup=true
   ```

### Example 3: Emergency Patch Release

Skip version file creation and force PATCH bump:

```bash
mvn io.github.bsels:semantic-version-maven-plugin:update -Dversioning.bump=PATCH
```

### Example 4: Suffix-Only Release

Update only the version suffix without changing the semantic version:

```bash
mvn io.github.bsels:semantic-version-maven-plugin:update \
  -Dversioning.bump=SUFFIX_ONLY \
  -Dversioning.suffix=RC1
```

### Example 5: Build Timestamp Handling

Update project versions while setting or updating the `project.build.outputTimestamp` property for reproducible builds:

```bash
mvn io.github.bsels:semantic-version-maven-plugin:update \
  -Dversioning.handleProjectBuildTimestamp=UPSERT
```

### Example 6: POM Configuration

Configure the plugin directly in `pom.xml`:

```xml

<build>
    <plugins>
        <plugin>
            <groupId>io.github.bsels</groupId>
            <artifactId>semantic-version-maven-plugin</artifactId>
            <version>1.8.2</version>
            <configuration>
                <modus>PROJECT_VERSION</modus>
                <versionDirectory>.versioning</versionDirectory>
                <dryRun>false</dryRun>
                <backupFiles>true</backupFiles>
                <versionBump>FILE_BASED</versionBump>
            </configuration>
        </plugin>
    </plugins>
</build>
```

## GitHub Action Integration

### Release Workflow

You can automate your release process by integrating this plugin into a GitHub Action workflow.
Below is an example workflow that triggers on a push to the `main` branch, updates versions based on Markdown files,
commits changes, and creates a GitHub release.

```yaml
name: Push create release
on:
  push:
    branches: [ main ]
permissions:
  contents: write
jobs:
  build:
    name: Build
    runs-on: ubuntu-latest
    steps:
      - name: Setup Java
        uses: actions/setup-java@v5
        with:
          distribution: 'temurin'
          java-version: '17'

      - name: Checkout repository
        uses: actions/checkout@v7

      - name: Set up Git user
        run: |
          git config user.name github-actions[bot]
          git config user.email 41898282+github-actions[bot]@users.noreply.github.com

      - name: Run versioning
        id: bumpVersion
        run: |
          set -e
          # Run the update goal to apply version bumps and commit changes
          # We also run maintenance scripts to update the README and deprecation versions
          mvn io.github.bsels:semantic-version-maven-plugin:update \
            -Dversioning.git=COMMIT \
            -Dversioning.update.scripts=./update-deprecation-version.sh
          # Capture the new version for subsequent steps
          VERSION=$(./mvnw help:evaluate -Dexpression=project.version -q -DforceStdout)
          echo "version=$VERSION" >> $GITHUB_OUTPUT

      - name: Create tag and push
        run: |
          git tag "v${{ steps.bumpVersion.outputs.version }}"
          git push
          git push origin tag "v${{ steps.bumpVersion.outputs.version }}"

      - name: Create release
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          tag: ${{ format('v{0}', steps.bumpVersion.outputs.version) }}
        run: |
          gh release create "$tag" \
              --repo="$GITHUB_REPOSITORY" \
              --title="${GITHUB_REPOSITORY#*/} ${tag#v}" \
              --generate-notes
```

### Pull Request Workflow

To ensure that every pull request includes the necessary versioning files,
you can use the `verify` goal in your PR workflow.
This example fails the build if the versioning specifications are missing or inconsistent.

```yaml
name: Pull Request Build
on:
  pull_request:
    branches: [ main ]
permissions:
  contents: read
jobs:
  build:
    name: Build
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v7

      - name: Setup Java
        uses: actions/setup-java@v5
        with:
          distribution: 'temurin'
          java-version: '17'

      - name: Build verify versioning
        run: |
          # Run the verify goal to check for consistent versioning files
          mvn io.github.bsels:semantic-version-maven-plugin:verify
```

## Maintenance Scripts

The plugin can execute external scripts during the `update` goal via the `versioning.update.scripts` property. These
scripts are useful for keeping documentation and source code in sync with the new version.

Each script receives the following environment variables:

- `CURRENT_VERSION`: The version before the bump.
- `NEW_VERSION`: The new version being applied.
- `PROJECT_PATH`: Absolute path to the module directory.
- `DRY_RUN`: `true` or `false`.
- `GIT_STAGING`: `true` or `false` (indicates if the script should stage its changes).
- `EXECUTION_DATE`: The date of execution in `yyyy-MM-dd` format.

### update-deprecation-version.sh

This script automates the replacement of the `1.5.0` placeholder in the codebase.
It searches for the placeholder in Java source files and Markdown documentation and replaces it with the `NEW_VERSION`.

```bash
#!/usr/bin/env bash
set -e

if [ -z "$NEW_VERSION" ]; then
  echo "Error: NEW_VERSION environment variable is not set."
  exit 1
fi

PLACEHOLDER="1.5.0"
BASE_DIR="${PROJECT_PATH:-.}"

# Identify files containing the placeholder within the project path
# Exclude the script itself, .git, and target directories
FILES=$(grep -lR "$PLACEHOLDER" "$BASE_DIR" --exclude=update-deprecation-version.sh --exclude-dir=.git --exclude-dir=target || true)

if [ -z "$FILES" ]; then
  echo "No files containing placeholder $PLACEHOLDER found."
  exit 0
fi

if [ "$DRY_RUN" = "true" ]
then
  for FILE in $FILES; do
    echo "Dry run: replacement in $FILE"
    sed "s/$PLACEHOLDER/$NEW_VERSION/g" "$FILE"
  done
else
  for FILE in $FILES; do
    echo "Processing $FILE..."
    sed -i "s/$PLACEHOLDER/$NEW_VERSION/g" "$FILE"
    if [ "$GIT_STAGING" = "true" ]
    then
      git add "$FILE"
    fi
  done
  echo "Successfully updated deprecation version to $NEW_VERSION"
fi
```

**Usage in `pom.xml`**:

```xml

<configuration>
    <updateScripts>./update-deprecation-version.sh</updateScripts>
</configuration>
```

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
