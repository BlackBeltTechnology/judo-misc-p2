# Judo Misc P2 Site - Project Documentation

## Project Overview


**Repository:** BlackBeltTechnology/judo-misc-p2
**License:** Eclipse Public License 2.0 (EPL-2.0)
**Java Version:** 21
**Build System:** Maven 3.9.4 with Maven Wrapper (`./mvnw`)

1. This project creates an **Eclipse P2 update site** by repackaging Maven Central artifacts as OSGi bundles
2. It currently bundles **Apache Commons Text 1.9** (with transitive dependencies) into a P2 feature
3. The output is a self-contained P2 repository (ZIP archive) that Eclipse IDE can consume as an update site
4. It is part of the [judo-community](https://github.com/BlackBeltTechnology/judo-community) aggregator ecosystem

## Code Instructions

1. First think through the problem, read the codebase for relevant files.
2. Before you make any major changes, check in with me and I will verify the plan.
3. Please every step of the way just give me a high level explanation of what changes you made.
4. Make every task and code change you do as simple as possible. We want to avoid making any massive or complex changes. Every change should impact as little code as possible. Everything is about simplicity.
5. Maintain a documentation file that describes how the architecture of the app works inside and out.
6. Never speculate about code you have not opened. If the user references a specific file, you MUST read the file before answering. Make sure to investigate and read relevant files BEFORE answering questions about the codebase. Never make any claims about code before investigating unless you are certain of the correct answer - give grounded and hallucination-free answers.
7. For implementation use TDD (Test-Driven Development): write or update tests first to define the expected behaviour, verify they fail, then write the minimal implementation to make them pass.
8. Use DRY (Don't Repeat Yourself): extract reusable logic into separate classes, utilities, or components. If the same pattern appears in multiple places, refactor it into a shared helper.

## Directory Structure

```
judo-misc-p2/
├── pom.xml                    # Main build file — artifact declarations, feature definitions, profiles
├── category.xml               # P2 category definitions (groups features in Eclipse update site)
├── src/assembly/assembly.xml  # Maven assembly descriptor — packages P2 repo as ZIP
├── .github/workflows/         # GitHub Actions CI/CD pipelines (build, release, merge)
├── .github/CIFLOW.md          # CI/CD workflow documentation
├── openspec/                  # OpenSpec configuration and change tracking
├── .vscode/settings.json      # VS Code Java settings
├── .zed/settings.json         # Zed editor Java settings
├── README.md                  # Project overview and usage
├── CONTRIBUTING.md            # Contribution guidelines
├── CHANGELOG.md               # Release changelog
└── LICENSE.txt                # EPL-2.0 license text
```

## Technology Stack

### Core Technologies

- **p2-maven-plugin 2.0.0** (org.reficio) — converts Maven artifacts to OSGi bundles and generates P2 repository metadata
- **maven-assembly-plugin 3.4.2** — packages the `target/repository/` directory into a distributable ZIP
- **flatten-maven-plugin 1.3.0** — resolves CI-friendly `${revision}` version property

### Build & Quality

- **Maven 3.9.4** via wrapper (`./mvnw`)
- **JaCoCo 0.8.16** for code coverage
- **SonarQube** integration (sonar-maven-plugin 3.9.1.2184)
- **maven-surefire-plugin 3.0.0-M7** for test execution

## Build Commands

```bash
# Full build and install
./mvnw clean install

# Package P2 site (produces target/repository/ and ZIP)
./mvnw clean package

# Deploy to JudoNG Nexus
./mvnw -Prelease-judong deploy

# Upload P2 repository to Nexus via WebDAV
./mvnw -Prelease-p2-judong deploy

# Deploy to Maven Central (with signing)
./mvnw -Psign-artifacts,release-central deploy

# Test deploy to /tmp/
./mvnw -Prelease-dummy deploy
```

### Maven Profiles

| Profile | Purpose |
|---------|---------|
| `sign-artifacts` | GPG-sign artifacts using `sign-maven-plugin` |
| `release-dummy` | Deploy to local `/tmp/` directory for testing |
| `release-judong` | Deploy to JudoNG Nexus (`nexus.judo.technology`) |
| `release-central` | Deploy to Maven Central via OSSRH (auto-release, 15min timeout) |
| `release-p2-judong` | Upload P2 repository to Nexus via WebDAV |
| `generate-github-asciidoc-diagrams` | Generate PlantUML diagrams from AsciiDoc sources |
| `update-source-code-license` | Update file headers with EPL-2.0 license |

## Key Configuration Files

| File | Purpose |
|------|---------|
| `pom.xml` | Declares bundled artifacts in `<featureDefinitions>`, all build plugins, and deployment profiles |
| `category.xml` | Maps P2 features to categories (`judo_misc`, `judo_misc_source`) displayed in Eclipse |
| `src/assembly/assembly.xml` | Defines the ZIP assembly that packages `target/repository/` |
| `.github/workflows/build.yml` | Main CI — builds, deploys, tags, creates GitHub releases |
| `.github/workflows/release.yml` | Manual release trigger — creates PRs to master and bumps develop version |

## How to Add a New Dependency

1. In `pom.xml`, add an `<artifact>` entry inside an existing `<feature>` block (or create a new `<feature>` in the `<featureDefinitions>` section):
   ```xml
   <artifact>
       <id>group.id:artifact-id:version</id>
       <transitive>true</transitive>
       <source>true</source>
   </artifact>
   ```
2. In `category.xml`, add `<feature>` and `<category-def>` entries for the new feature
3. Run `./mvnw clean package` and verify bundles appear in `target/repository/plugins/`

## Development Environment

**Required:**
- Java 21 JDK (Zulu distribution recommended)
- Maven 3.9+ (or use `./mvnw` wrapper)

**No Java source code exists in this project.** It is purely a Maven POM project that orchestrates the p2-maven-plugin to generate an Eclipse update site.

## Git Workflow

- **Main Branch:** `develop`
- **Release Branch:** `master`
- **Versioning:** `${revision}` property (currently `1.0.1-SNAPSHOT`), resolved by flatten-maven-plugin
- **Branching Model:** GitFlow — see [CIFLOW.md](.github/CIFLOW.md) for details
- **Commit Rule:** Every commit must reference a JIRA ticket (`JNG-xxx`)

## Important Notes

1. This project has **no Java source code** — it is a packaging/aggregation project only
2. The `p2-maven-plugin` does the heavy lifting: resolving Maven artifacts, wrapping them as OSGi bundles, and generating P2 metadata
3. The `${revision}` property in `pom.xml` is the single source of truth for the version; CI pipelines manipulate it during releases
4. When modifying bundled artifacts, always test locally with `./mvnw clean package` and inspect `target/repository/` before pushing
5. The P2 site ZIP is the primary distributable artifact — it can be used as an Eclipse update site URL

## Related Documentation

- [README.md](README.md) — Project overview and usage instructions
- [CONTRIBUTING.md](CONTRIBUTING.md) — How to contribute
- [CIFLOW.md](.github/CIFLOW.md) — CI/CD workflow and branching strategy
- [CHANGELOG.md](CHANGELOG.md) — Release history

<!-- dox-doctrine -->
## Documentation Update Protocol (WRITE discipline)

Per-directory `AGENTS.md` files form a tree. Each directory `AGENTS.md` is the
per-file record for the files in that directory. This module-root `AGENTS.md`
holds doctrine + architecture pointers only — never a per-file index.

**Keep the root lean.** This file loads into every agent turn — every byte costs
tokens on every turn. A verbose root file buries the rules the model must follow
(signal dilution) and measurably degrades adherence; a lean file keeps doctrine
salient. Default assumption: your update does NOT belong in the root — route it
by the table below.

**Route every doc update by kind:**

| Kind of update | Goes in |
|---|---|
| New file in a directory, or its per-file detail / change history | Nearest directory `AGENTS.md`. Add a `` | `<basename>` | <purpose> | `` row, path-alphabetical. |
| Data flow, protocol, architecture rationale | `docs/architecture.md` or a `docs/<topic>.md` |
| End-user / developer setup | `README.md` |
| Cross-cutting rule every agent needs every turn (rare) | this module-root `AGENTS.md` |

**Read before editing (chain walk).** Before editing a file, read the nearest
`AGENTS.md` chain root→leaf so you know the file's recorded purpose, contracts,
and change history. Do not edit blind.

**Update after editing (closeout pass).** After changing a file, update its row
in the nearest directory `AGENTS.md`: find the file's row, update its purpose in
place; if absent, add it in path-alphabetical order. New directory → scaffold
its `AGENTS.md`. One row per file. The purpose carries a one-line summary, key
exported symbols, contracts/invariants, and `See change: <id>` history.

**Row style (caveman).** Short declarative fragments. Drop articles. Subject →
verb → object, present tense. One fact per row. Prefer concrete tokens (paths,
symbols, env vars) over prose. Keep identifiers verbatim.

**Size rule — split an over-large directory `AGENTS.md` file-based.** pi
auto-injects a directory `AGENTS.md` on every turn when cwd sits at/below it, so
an over-large directory `AGENTS.md` is not supported. Split it file-based: a row
exceeding the length threshold promotes to a per-file `<File>.AGENTS.md`
sidecar carrying that file's full detail (including every `See change:`). The
sidecar is pull-only — its name is not `AGENTS.md`, so pi never auto-injects it
— yet it stays search-indexed (`agents` doc_type). The directory `AGENTS.md`
keeps a one-line summary plus a `→ see `<File>.AGENTS.md`` pointer. Rows within
the threshold stay verbatim (lossless).

## Finding docs (READ discipline)

`kb_*` tools are faster and cheaper than raw search — they return a one-line
purpose + key exports per file, not raw bytes. **This fires on the ACTION, not
the intent** — before you `grep`/`rg` for a symbol, `cat`/read a file to learn
what it does, or chase an import, the kb call goes first. It fires **even
mid-task when you already know the file**; knowing the file does not exempt you.
When your reflex is the left column, run the right column instead:

| You're about to… | Do this FIRST instead |
|---|---|
| `grep -rn "SymbolName" src/` — find where a fn / type / const lives | `kb_search --doc-type agents "SymbolName"` — tree indexes key exports per file |
| `grep -rn "feature\|topic" src/` — how does X work / where's X handled | `kb_search "feature topic"` |
| `cat` / read a file just to learn its purpose before editing | `kb agents <path>` — one-line purpose + exports + change history |
| chase imports / callers across files | `kb_neighbors <path\|heading>` |
| read one doc section in full | `kb_get <path> <section>` |

**Fall-through (explicit):** if the kb call returns nothing relevant, `rg` /
source read is allowed — then add the missing directory `AGENTS.md` row per the
WRITE discipline. kb does NOT replace grep; it goes first.

<!-- dox-check -->
## Pull request check for `AGENTS.md` rows

`.github/workflows/dox.yml` reports on a pull request: a changed file whose row was not updated, a new file in
`src/` without a row, a new source directory in `src/` without an `AGENTS.md`, and a row that names a missing file.
Files in the repository root are not checked. With `--mode warn` in the workflow it only reports, with `--mode fail`
it fails the pull request. Run it before you push: `python3 .github/scripts/check-dox.py --base origin/develop`
(`origin/master` in a repository without `develop`).

Rows still right after the change? End a commit message with an empty line and then this line:
`Dox-Unchanged: <reason>`
It counts for every unchanged row of the pull request, so read them all first.
