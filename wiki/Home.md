<img src="https://raw.githubusercontent.com/Colorado-Startups/brand/v6.1.0/dist/crests/zeolite-plateau-512.png" alt="Zeolite Plateau crest" width="96">

# Zeolite Plateau Wiki

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#EBF5FE","primaryTextColor":"#001970","primaryBorderColor":"#001970","lineColor":"#001970","textColor":"#001970"}}}%%
flowchart LR
  COR["Grand Junction, Fruita, Palisade<br/>Mack, Whitewater &amp; Western Slope"] --> WEB["Colorado-Startups/website<br/>@cs/region"]
  WEB --> LIVE["zeolite-plateau.coloradostartups.org<br/>+ /mcp"]
  LIVE --> WH["Colorado-Startups/water-harvester<br/>Project #71"]
```

[![Map of Zeolite Plateau](https://coloradostartups.org/maps/zeolite-plateau.svg)](https://coloradostartups.org/regions/zeolite-plateau/)

## Live KPIs

| Metric | Value | Source |
| --- | --- | --- |
| Live domain | [`zeolite-plateau.coloradostartups.org`](https://zeolite-plateau.coloradostartups.org) (`HTTP/2 200`, `/mcp`) | Cloudflare Worker (`helios-mesa-site`) |
| Footprint | `86 sq mi` (`0.91x` SV, `30.2 mi` span, `11` roads; Mack to Palisade and Whitewater) | [`coloradostartups.org/data/regions.json`](https://coloradostartups.org/data/regions.json) |
| Core cities | Grand Junction, Fruita, Palisade | [`README.md`](https://github.com/Colorado-Startups/zeolite-plateau#readme) |
| Network | One of `7` Colorado Startups regions | [`coloradostartups.org/regions/zeolite-plateau/`](https://coloradostartups.org/regions/zeolite-plateau/) |
| Joint moonshot | [`Colorado-Startups/water-harvester`](https://github.com/Colorado-Startups/water-harvester) ([Project #71](https://github.com/orgs/Colorado-Startups/projects/71), [Wiki](https://github.com/Colorado-Startups/water-harvester/wiki)) | Open-source repo |
| Brand & Hero Agents | [`brand@v6.1.0`](https://github.com/Colorado-Startups/brand/releases/tag/v6.1.0) (Decisions 147, 152, and 153); `#71BFFF` + `#001970` Navy floor | [Brand guide](https://colorado-startups.github.io/brand/) |
| Project tracking | [Project #50](https://github.com/orgs/Colorado-Startups/projects/50) · [Issues](https://github.com/Colorado-Startups/zeolite-plateau/issues) · [Discussions](https://github.com/Colorado-Startups/zeolite-plateau/discussions) | Live trackers |

## How to edit this wiki

| Step | Detail |
| --- | --- |
| Source | Edit Markdown under [`wiki/`](https://github.com/Colorado-Startups/zeolite-plateau/tree/main/wiki) via pull request |
| Publish | [`.github/workflows/wiki.yml`](https://github.com/Colorado-Startups/zeolite-plateau/blob/main/.github/workflows/wiki.yml) mirrors `wiki/` on merge to `main` |
| Direct edits | Restricted to collaborators; PRs keep pages versioned and linted |

## Canonical docs

- [`README.md`](https://github.com/Colorado-Startups/zeolite-plateau#readme)
- [`CONTRIBUTING.md`](https://github.com/Colorado-Startups/zeolite-plateau/blob/main/CONTRIBUTING.md)
- [`SUPPORT.md`](https://github.com/Colorado-Startups/zeolite-plateau/blob/main/SUPPORT.md)
- [`SECURITY.md`](https://github.com/Colorado-Startups/zeolite-plateau/blob/main/SECURITY.md)
- [`AGENTS.md`](https://github.com/Colorado-Startups/zeolite-plateau/blob/main/AGENTS.md)
