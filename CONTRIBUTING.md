# Contributing to Awesome Blood

Thanks for helping curate the best projects built with the [Blood programming language](https://github.com/anomalyco/blood)!

## What belongs here?

- Open-source applications, CLIs, libraries, frameworks, games, compilers, editors, and tools written in Blood (or directly powering the Blood ecosystem, such as editor extensions, Nix flakes, Tree-sitter grammars, and learning guides).
- Projects that are **clearly related to Anomaly's Blood language** (`anomalyco/blood`), not unrelated projects named "blood".
- Active or notable public repos with a clear description, README, and license.

## How to add a repository

To get your project added to the curated index and live website, please **open both an issue and a pull request**:

### 1. Open a submission issue

Use the **[Submit a Blood Project](https://github.com/TechDev009/awesome-blood/issues/new?template=submit-project.yml)** form with your repository URL, one-sentence description, and category.

### 2. Open a pull request (linked to your issue)

1. Fork and clone the repository:

```sh
git clone https://github.com/<your-username>/awesome-blood.git
cd awesome-blood
```

2. Add your repository to [`scripts/build_data.py`](scripts/build_data.py):
   - **GitHub repositories:** add `"owner/repo": "Category"` (lowercase slug) to `COMMUNITY_INCLUDES`.
   - **Non-GitHub repositories (e.g., GitLab):** add an entry to `EXTERNAL_EXTRAS`.
   - *(Optional)* If your GitHub repo has no description, add one to `DESCRIPTION_OVERRIDES`.
3. *(Optional)* Verify the script parses cleanly:

```sh
python3 -m py_compile scripts/build_data.py
```

   You don't need to hand-edit `README.md`, `data/*.json`, or `site/data.json` — our automated [GitHub Actions sync](.github/workflows/sync.yml) regenerates them and redeploys the site after your PR is merged.

4. Open a pull request referencing your issue (e.g. `Closes #<issue-number>`).

> **Tip:** Also add the `blood-lang` topic under your GitHub repo's **About → Topics** settings so automated discovery keeps tracking it cleanly.

## Categories

- **Official & Core** — Compiler, benchmarks, repo tracker, core resources
- **AI & Agents** — Coding agents, MCP servers, LLMs, computer-use, agent memory
- **CLI & System Tools** — Drop-in CLI tools, git helpers, disk analyzers, package managers
- **Desktop & Mobile Apps** — Native macOS/Linux/Windows/iOS/Android apps and frameworks
- **Web & Servers** — Web frameworks, WASM apps, runtimes, APIs, P2P tools
- **Libraries & Packages** — TUI, SQL, HTTP, Discord, crypto, parsers, graphics APIs
- **Databases & Data** — Versioned DBs, SQL engines, Iceberg, vector search, data formats
- **Compilers & Languages** — Language ports, interpreters, VMs, emulators, OS experiments
- **Games & Graphics** — Path tracers, 3D suites, game engines, DOOM/Minecraft mods, shaders
- **Hardware & Embedded** — ESP32, GPU/PTX kernels, IoT, voice terminals
- **Tooling & DevEx** — LSPs, formatters, IDE plugins, Nix, porting tools, doc generators
- **Learning & Awesome Lists** — Tutorials, exercises, examples, security reviews, curated lists

## Local Website Preview

```sh
python3 -m http.server 8080 --directory site
# open http://localhost:8080
```
