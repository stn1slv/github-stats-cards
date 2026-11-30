# GitHub Stats Card

A Python-based GitHub Action and CLI tool that generates beautiful, high-quality SVG statistics cards for your GitHub profile README.

[![GitHub Marketplace](https://img.shields.io/badge/Marketplace-GitHub_Action-blue.svg?logo=github&style=flat)](https://github.com/marketplace/actions/github-stats-cards)
[![Python 3.13+](https://img.shields.io/badge/python-3.13+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![CI](https://github.com/stn1slv/github-stats-cards/actions/workflows/ci.yml/badge.svg)](https://github.com/stn1slv/github-stats-cards/actions/workflows/ci.yml)

## 🚀 Get Started (GitHub Action)

The easiest way to use this tool is as a **GitHub Action**. It runs automatically on a schedule and updates your profile SVG files.

### 1. Add to your workflow

> [!IMPORTANT]
> The `user-stats` and `contrib` cards read your contribution data (`contributionsCollection`), which the default `secrets.GITHUB_TOKEN` **cannot** access — it fails with `Resource not accessible by integration`. Create a **Personal Access Token (classic) with the `read:user` scope**, save it as a repository secret (e.g. `PAT_TOKEN`), and pass it via the `token` input. The `top-langs` card works with either token, but counts only the repositories that the token can read. To include your private repositories, use a classic PAT with the `repo` scope, or a fine-grained PAT with access to all repositories and the `Metadata: read` permission. The default `GITHUB_TOKEN` reads only the repository that runs the workflow, and a `read:user` PAT reads no private repositories.

Create or update `.github/workflows/update-stats.yml`:

```yaml
name: Update GitHub Stats

on:
  schedule:
    - cron: '0 0 * * *'  # Daily at midnight UTC
  workflow_dispatch:      # Allow manual trigger

jobs:
  update-stats:
    runs-on: ubuntu-latest
    permissions:
      contents: write
    steps:
      - uses: actions/checkout@v7
      
      - name: Generate GitHub Stats Card (dark)
        uses: stn1slv/github-stats-cards@v1.5.1
        with:
          card-type: user-stats
          username: ${{ github.repository_owner }}
          token: ${{ secrets.PAT_TOKEN }}  # PAT with read:user scope (see note above)
          output: img/github-stats-dark.svg
          theme: vue-dark
          show-icons: true

      - name: Generate GitHub Stats Card (light)
        uses: stn1slv/github-stats-cards@v1.5.1
        with:
          card-type: user-stats
          username: ${{ github.repository_owner }}
          token: ${{ secrets.PAT_TOKEN }}
          output: img/github-stats-light.svg
          theme: vue
          show-icons: true
      
      - name: Commit and push if changed
        run: |
          git config --local user.email "github-actions[bot]@users.noreply.github.com"
          git config --local user.name "github-actions[bot]"
          git add img/*.svg
          git diff --staged --quiet || git commit -m "Update GitHub stats [skip ci]"
          git push
```

### 2. Display in your README

Use the `<picture>` tag to support both **Dark** and **Light** modes automatically:

```markdown
<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="img/github-stats-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="img/github-stats-light.svg">
    <img alt="GitHub Stats" src="img/github-stats-dark.svg">
  </picture>
</div>
```

### 🔗 See it in Action
- **Demo Profile:** [stn1slv/stn1slv](https://github.com/stn1slv/stn1slv)
- **Example Workflow:** [refresh-stats.yml](https://github.com/stn1slv/stn1slv/blob/main/.github/workflows/refresh-stats.yml)

---

## ✨ Features

- 🎨 **70+ Built-in Themes** - Choose from a variety of beautiful color schemes
- 📊 **Comprehensive Stats** - Stars, commits, PRs, issues, reviews, and more
- 🔤 **Top Languages Card** - Show your most used programming languages with 5 layouts
- 🚀 **Top Contributions Card** - Show your impact on external repositories with rank levels
- ⚖️ **Smart Weighting** - Preset rankings (balanced, expertise, diversity) for language stats
- 📐 **Aligned Layouts** - Compact top-langs card matches stats card width (467px)
- 🔧 **Highly Customizable** - Customize colors, layout, and content
- 🚀 **GitHub Actions Ready** - Perfect for automated daily/weekly updates
- 🎯 **Local Generation** - No external service dependencies

## 🎨 Available Themes

Choose from 70+ themes like `default`, `dark`, `radical`, `vue`, `tokyonight`, `dracula`, `monokai`, and more.

> **Note:** `vue-github-dark` has a fully transparent background so the card blends into any dark GitHub surface (web dark mode, dark dimmed, the mobile app). Its near-white text is hard to read in light mode, so embed it for dark-mode viewers only, for example with a `<picture>` element and `prefers-color-scheme`.

[**View all themes →**](src/rendering/themes.py)

---

## ⚙️ Configuration (GitHub Action)

### Common Inputs
| Input | Description | Default |
| :--- | :--- | :--- |
| `card-type` | Type of card: `user-stats` (alias: `stats`), `top-langs`, or `contrib` | **Required** |
| `username` | Your GitHub username | **Required** |
| `token` | GitHub PAT with `read:user` scope. For private repositories in `top-langs`, use the `repo` scope | **Required** |
| `output` | Output SVG file path | **Required** |
| `theme` | Theme name | `default` |
| `hide-border` | Hide card border | `false` |
| `card-width` | Card width in pixels. Widened automatically when the content would not fit | Varies |
| `hide-title` | Hide card title | `false` |
| `custom-title` | Custom card title | |
| `title-color` | Title color, hex without `#` | Theme |
| `text-color` | Text color, hex without `#` | Theme |
| `bg-color` | Background color, hex without `#`, or a gradient such as `90,ff0000,00ff00` (angle, then colors) | Theme |
| `border-color` | Border color, hex without `#` | Theme |
| `border-radius` | Border radius | `4.5` |
| `disable-animations` | Disable CSS animations | `false` |

### User Stats Card (`user-stats`)
| Input | Description | Default |
| :--- | :--- | :--- |
| `show-icons` | Show icons next to stats | `false` |
| `include-all-commits` | Count all commits, not just the last 12 months | `false` |
| `hide` | Comma-separated stats to hide: `stars`, `commits`, `prs`, `issues`, `contribs` | |
| `show` | Comma-separated optional stats to add: `repos` (total owned repositories), `reviews`, `prs_merged`, `prs_merged_percentage`, `discussions_started`, `discussions_answered` | |
| `hide-rank` | Hide the rank circle | `false` |
| `rank-icon` | Rank circle content: `default` (letter grade), `github` (logo above the grade) or `percentile` | `default` |

### Top Languages Card (`top-langs`)
| Input | Description | Default |
| :--- | :--- | :--- |
| `layout` | `normal`, `compact`, `donut`, `donut-vertical` or `pie` | `normal` |
| `langs-count` | Number of languages to show, from 1 to 20 | `5` |
| `hide` | Comma-separated language names to hide | |
| `hide-progress` | Hide progress bars | `false` |
| `weighting` | Ranking preset: `size-only`, `balanced`, `expertise` or `diversity` | `size-only` |
| `exclude-repo` | Comma-separated repositories to exclude. Accepts `repo`, `owner/repo` and wildcards such as `awesome-*` | |

### Top Contributions Card (`contrib`)
| Input | Description | Default |
| :--- | :--- | :--- |
| `limit` | Number of repositories to show | `10` |
| `contrib-types` | Comma-separated contribution types: `commits`, `prs`, `issues`, `reviews` | `commits,prs` |
| `exclude-repo` | Comma-separated repositories to exclude. Accepts `repo`, `owner/repo` and wildcards such as `awesome-*` | |

---

## 💻 CLI Usage

For local generation or manual usage, you can run the tool as a CLI. The package is not published to PyPI, so clone this repository first and run the commands below from its root.

### Installation

```bash
# Using uv (recommended)
uv pip install -e .

# Using pip
pip install -e .
```

### Quick Run (without installing)
```bash
export GITHUB_TOKEN=ghp_your_token
uv run github-stats-card user-stats -u your-username -o stats.svg
```

### Filtering Contribution Types (`contrib` card)

The `contrib` card counts only your commits and pull requests by default, so repositories where you merely opened an issue do not crowd out your code contributions. Use `--types` (or its alias `--contrib-types`) to change that. It takes a comma-separated list of `commits`, `prs`, `issues` and `reviews`, and an unrecognised value fails before any network request is made.

```bash
# Default behaviour: commits and pull requests
uv run github-stats-card contrib -u your-username -o contrib.svg

# Only direct commits
uv run github-stats-card contrib -u your-username -o contrib.svg --types commits

# Everything, including issues and code reviews
uv run github-stats-card contrib -u your-username -o contrib.svg --types commits,prs,issues,reviews
```

Pull requests are counted only when they are open or merged; closed unmerged pull requests are ignored. In a GitHub Actions workflow the same setting is the `contrib-types` input.

The card covers your five most recent contribution years. For each year, GitHub returns at most 100 repositories per contribution type and at most 100 pull requests per repository, so a very active account can be undercounted.

---

## 🌐 GitHub Enterprise Server Support

This tool is compatible with GitHub Enterprise Server. The API endpoints come from the `GITHUB_API_URL` and `GITHUB_GRAPHQL_URL` environment variables. A runner attached to your GitHub Enterprise Server instance already sets both to that instance, so the action needs no extra configuration there:

```yaml
- name: Generate GitHub Stats Card
  uses: stn1slv/github-stats-cards@v1.5.1
  with:
    card-type: user-stats
    username: your-username
    token: ${{ secrets.GHE_TOKEN }}
    output: stats.svg
```

A workflow cannot override `GITHUB_*` variables, so a runner on github.com cannot target a GitHub Enterprise Server instance. For the CLI, set the variables yourself, for example `export GITHUB_API_URL=https://github.example.com/api/v3`. When `GITHUB_GRAPHQL_URL` is not set, GraphQL requests go to `https://github.example.com/api/graphql`.

---

## 📚 Documentation & Contributing

- **[Contributing Guide](CONTRIBUTING.md)** - How to help improve this project
- **[Architecture](AGENTS.md)** - Overview of the codebase structure and design decisions

## Credits
Inspired by [github-readme-stats](https://github.com/anuraghazra/github-readme-stats). This project is a Python CLI/Action reimplementation designed for reliability and privacy.

## License
MIT License - see [LICENSE](LICENSE) file for details.
