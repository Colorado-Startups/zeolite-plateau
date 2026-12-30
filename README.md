# Zeolite Plateau

<img src="https://raw.githubusercontent.com/Colorado-Startups/brand/v6.1.0/dist/crests/zeolite-plateau-512.png" alt="Zeolite Plateau crest" width="72">

The Colorado Startups region for Grand Junction, Fruita, Palisade, Mack, Whitewater, and the Western Slope: connecting solar, sun, energy, thermal geo-exchange networks, and clean tech founders across the Grand Valley.

[![Map of Zeolite Plateau](https://coloradostartups.org/maps/zeolite-plateau.svg)](https://coloradostartups.org/regions/zeolite-plateau/)

## Joint Open-Source Project: Water Harvester

**[Colorado-Startups/water-harvester](https://github.com/Colorado-Startups/water-harvester)** is Zeolite Plateau's community project designing solar desert atmospheric water harvesters and zero-waste brine cleanup across Aqua Pod, Aqua Array, and Aqua Station.

## Region at a glance

| Metric | Value | Link |
| --- | --- | --- |
| Footprint | 86 sq mi (0.91x Silicon Valley, 30.2 mi span, 11 roads; Mack to Palisade and Whitewater; live in `coloradostartups.org/data/regions.json`) | [coloradostartups.org/regions/zeolite-plateau/](https://coloradostartups.org/regions/zeolite-plateau/) |
| Core cities | Grand Junction, Fruita, Palisade | [Map view](https://zeolite-plateau.coloradostartups.org/map/) |
| Corridor and nearby | Clifton, Orchard Mesa, Redlands, Loma, Rifle, Delta, Montrose, Glenwood Springs, Parachute, Silt | [Board #50](https://github.com/orgs/Colorado-Startups/projects/50) |
| Website | `zeolite-plateau.coloradostartups.org` | [https://zeolite-plateau.coloradostartups.org](https://zeolite-plateau.coloradostartups.org) |
| Site runtime | Shared `@cs/region` compiler | [website/sites/zeolite-plateau](https://github.com/Colorado-Startups/website/tree/main/sites/zeolite-plateau) |
| MCP endpoint | `/mcp` (Streamable HTTP) | [https://zeolite-plateau.coloradostartups.org/ai/](https://zeolite-plateau.coloradostartups.org/ai/) |
| Project board | Board #50 | [Colorado Startups Project #50](https://github.com/orgs/Colorado-Startups/projects/50) |
| Prism palette | Light-only Brand v6.1.0 `#71BFFF` + `#001970` navy floor | [Brand guide](https://colorado-startups.github.io/brand/) |
| Hero Agents | Colorado Startups keepers and Colympus teammates on `zeolite-plateau.coloradostartups.org` are Hero Agents powered by AI and run by Colorado Startups, with human review | [`brand@v6.1.0` (Decisions 147, 152, and 153)](https://github.com/Colorado-Startups/brand/blob/v6.1.0/decisions.md) |
| License | `CC0-1.0` | [LICENSE](LICENSE) |

## Data and site pipeline

```mermaid
flowchart LR
  HM["Colorado-Startups/zeolite-plateau<br/>Doctrine &amp; data/"] --> Web["Colorado-Startups/website<br/>region/ + sites/zeolite-plateau/"]
  Hubs["6 Data Hubs + D1"] --> Web
  Web --> CI["deploy-gate + Workers"]
  CI --> SITE["zeolite-plateau.coloradostartups.org + /mcp"]
```

## Contributing and governance

| Doc | Covers |
| --- | --- |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Branching, `git commit -s` DCO sign-off, sources, and review |
| [SUPPORT.md](SUPPORT.md) | Where to send questions, ideas, corrections, and bugs |
| [SECURITY.md](SECURITY.md) | Private vulnerability reporting and repository posture |
| [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) | Contributor Covenant 3.0 |
| [AGENTS.md](AGENTS.md) | Repository rules for coding agents |

## License

Everything Colorado Startups wrote in this repository is dedicated to the public domain under [CC0-1.0](LICENSE). `CODE_OF_CONDUCT.md` is adapted from Contributor Covenant 3.0 under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
