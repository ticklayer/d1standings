# D1Standings Public MCP & Agent Skill Export

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-ticklayer-d1standings-8b6f5be2/badge.svg)](https://www.tensorblock.co/mcp/servers/github-ticklayer-d1standings-8b6f5be2)

Official public metadata and AI agent skill package for **[D1Standings.com](https://www.d1standings.com)** — the independent Zero-JS US Division I college sports standings, weekly national polls, D1 Power Index, Quad-1–4 resume, SOS/SOR, Pythagorean luck delta, and 2004–present archive platform covering:

- **FBS Football** (`/football`)
- **FCS Football** (`/football/fcs`)
- **Men’s D1 Basketball** (`/mens-basketball`)
- **Women’s D1 Basketball** (`/womens-basketball`)
- **D1 Baseball** (`/baseball`)

## Remote MCP Server (`2025-03-26`)

- **Endpoint:** `POST https://www.d1standings.com/mcp`
- **Public Discovery:** `initialize`, `notifications/initialized`, `ping`, and `tools/list` (10 derived-only tools)
- **Tool Execution (`tools/call`):** Requires an active Commercial API subscription (`Authorization: Bearer d1sapi_v1.*`). Subscribe at https://www.d1standings.com/pro.

## Agent Skill

See [`skills/d1standings/SKILL.md`](./skills/d1standings/SKILL.md) (byte-identical to `https://www.d1standings.com/skill.md`).

## Disclaimer

D1Standings.com is an independent college sports standings, polls, and statistical analytics publication. It is not affiliated with, endorsed by, or sponsored by the NCAA, any university, athletic conference, poll organization, or bowl/tournament committee. All standings, derived resume metrics, Quad-1–4 records, strength-of-schedule ratings, and postseason cutline projections are provided for informational and research purposes only and do not constitute wagering, gambling, or betting advice.
