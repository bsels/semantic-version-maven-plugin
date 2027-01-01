# Changelog

## 1.8.4 - 2027-01-01

### Patch

Dependencies:

- Bumped 'org.apache.maven.plugins:maven-enforcer-plugin ' to **3.8.0**
- Bumped 'org.apache.maven.plugins:maven-surefire-plugin' to **3.7.0**
- Bumped 'org.apache.maven.plugins:maven-source-plugin' to **3.5.0**
- Bumped 'tools.jackson:jackson-bom' to **3.3.1**

## 1.8.3 - 2026-12-12

### Patch

Dependencies:

- Bumped 'org.apache.maven:maven-core' to **3.10.3**
- Bumped 'org.commonmark:commonmark' to **0.33.0**
- Bumped 'com.samskivert:jmustache' to **1.17**
- Bumped 'org.mockito:mockito-core' to **5.25.0**

## 1.8.2 - 2026-11-15

### Patch

Dependencies:

- Bumped 'org.jacoco:jacoco-maven-plugin' to **0.8.16**
- Bumped 'org.apache.maven.plugins:maven-enforcer-plugin' to **3.7.0**
- Bumped 'org.apache.maven.plugins:maven-surefire-plugin' to **3.6.1**
- Bumped 'org.sonatype.central:central-publishing-maven-plugin' to **0.12.0**
- Bumped 'org.commonmark:commonmark' to **0.32.0**
- Bumped 'tools.jackson:jackson-bom' to **3.3.0**

## 1.8.1 - 2026-10-20

### Patch

Bugfix:

- Optimized artifact grouping in `UpdatePomMojo` by replacing a redundant `reducing` collector with `flatMapping`.
- Added multi-project dependency tests for `UpdatePomMojo`.

## 1.8.0 - 2026-10-10

### Minor

Features:

- Added support for the `project.build.outputTimestamp` property

### Patch

Dependencies:

- Bumped 'org.apache.maven:maven-core' to **3.10.0**
- Bumped 'tools.jackson:jackson-bom' to **3.2.3**
- Bumped 'org.mockito:mockito-core' to **5.24.0**

## 1.7.1 - 2026-09-14

### Patch

Bugfix:

- Avoid double bump of dependent modules.

## 1.7.0 - 2026-09-12

### Minor

Features:

- Support the `${project.version}` as version placeholder, for inter-reactor dependencies

### Patch

Dependencies:

- Bumped 'maven.compiler.plugin' to **3.16.0**
- Bumped 'maven.surefire.plugin' to **3.6.0**
- Bumped 'maven.plugin.plugin' to **3.16.0**
- Bumped 'maven.plugin.annotations' to **3.16.0**

## 1.6.1 - 2026-08-20

### Patch

Dependencies:

- Bumped 'org.commonmark:commonmark' to **0.30.0**
- Bumped 'tools.jackson:jackson-bom' to **3.2.2**
- Bumped 'org.junit.jupiter:junit-jupiter-api' to **6.1.3**

## 1.6.0 - 2026-08-02

### Minor

Features:

- Added optional template-driven changelog entries to the `create` goal, including ordered
  variable prompts, regular-expression validation, and repeatable entry blocks.
- Added remote git templates with branch/tag selection and an offline cache fallback.

## 1.5.0 - 2026-07-11

### Minor

Deprecations and Enhancements:

- Deprecated `Git.STASH` configuration property in favor of `Git.STAGING`.
- Added `PROJECT_PATH` and `GIT_STAGING` environment variables to the `versioning.update.scripts` execution context.
- Supported multi-script execution in `versioning.update.scripts` using the OS-native path separator (e.g., `:` on Unix, `;` on Windows).
- Added `update-deprecation-version.sh` maintenance script to automate version injection in deprecation notices.

Features:

- Added `SUFFIX_ONLY` version bump strategy to update only the version suffix while keeping major, minor,
  and patch components unchanged.
- Enforced mandatory `versioning.suffix` when using `SUFFIX_ONLY` strategy.

### Patch

Dependencies:

- Updated Jackson dependencies to version 3.2.1.

## 1.4.2 - 2026-07-04

### Patch

Bumped dependencies:

- Bumped 'org.sonatype.central:central-publishing-maven-plugin' to **0.11.0**
- Bumped 'org.commonmark:commonmark' to **0.29.0**
- Bumped 'tools.jackson:jackson-bom' to **3.2.0**
- Bumped 'org.junit.jupiter:junit-jupiter-api' to **6.1.1**

## 1.4.1 - 2026-06-06

### Patch

Bump plugin and dependency versions in `pom.xml`:

- `org.jacoco:jacoco-maven-plugin`: 0.8.14 -\> 0.8.15
- `org.apache.maven:maven-core`: 3.9.15 -\> 3.9.16
- `org.apache.maven.plugins:maven-enforcer-plugin`: 3.6.2 -\> 3.6.3
- `org.apache.maven.plugins:maven-dependency-plugin`: 3.10.0 -\> 3.11.0
- `org.apache.maven.plugins:maven-surefire-plugin`: 3.5.5 -\> 3.5.6
- `tools.jackson:jackson-bom`: 3.1.3 -\> 3.1.4
- `org.junit.jupiter:junit-jupiter-api`: 6.0.3 -\> 6.1.0
- Removed `org.codehaus.plexus:plexus-utils` override.

## 1.4.0 - 2026-05-10

### Minor

Bumped Jackson from 2.x.x to 3.x.x

Add support for an optional version suffix in the `update` goal via the `versioning.suffix` property.

## 1.3.4 - 2026-04-26

### Patch

Bumped `maven-core` from **3.9.14** to **3.9.15**

## 1.3.3 - 2026-04-09

### Patch

Updated project dependencies:

- Bumped `commonmark` from **0.27.1** to **0.28.0**
- Bumped `jackson-databind` / `jackson-dataformat-yaml` from **2.21.0** to **2.21.2**
- Added an override for `plexus-utils` to **3.6.1** to address transitive dependency concerns

## 1.3.2 - 2026-03-21

### Patch

Fixed default date formatting

## 1.3.1 - 2026-03-14

### Patch

Bumped dependencies:

- `maven-core` from **3.9.12** to **3.9.14**
- `maven-surefire-plugin` from **3.5.4** to **3.5.5**
- `junit-jupiter` from **6.0.2** to **6.0.3**
- `mockito` from **5.21.0** to **5.23.0**

## 1.3.0 - 2026-02-14

### Minor

Added new `graph` goal, to list the different project and their internal dependencies.

### Patch

Updated the following project dependencies:

- `maven-dependency-plugin` from `3.9.0` to `3.10.0`
- `maven-compiler-plugin` from `3.14.1` to `3.15.0`
- `assertj-core` from `3.27.6` to `3.27.7`

## 1.2.0 - 2026-01-25

### Minor

Make the headers from the CHANGELOG.md configurable.

Added a verification mojo for validation in pull requests.

### Patch

Bumped the `commonmark` version from **0.27.0** to **0.27.1**.

## 1.1.0 - 2026-01-24

### Minor

Support additional script execution during version bump for more customization

Added mode to only use artifact ID as identifier in the file based versioning.

Make the version header configurable with placeholders for the version and the date and allow custom date formats.

Added support for git for automated stashing or committing from files.

### Patch

Bumped dependencies:

- Jackson from 2.20.1 to 2.21.0
- JUnit from 6.0.1 to 6.0.2
- Central publishing maven plugin from 0.9.0 to 0.10.0

## 1.0.0 - 2026-01-20

### Major

Initial version of the **semantic-version-maven-plugin**.
