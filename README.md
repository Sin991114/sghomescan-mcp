# SG Home Scan MCP Server (`sg-home-scan`)

[![Website](https://img.shields.io/badge/Website-sghomescan.com-10b981)](https://sghomescan.com)
[![MCP](https://img.shields.io/badge/MCP-Streamable%20HTTP%202025--03--26-0f172a)](https://sghomescan.com/mcp-docs)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**Free, zero-auth Public Remote MCP Server for Singapore residential real estate due-diligence (HDB & Private Condominiums).**

Connect Claude Code, Gemini CLI, Cursor, Antigravity, or any MCP-compatible AI agent directly to authoritative Singapore government open data:

- **Live OneMap (SLA) Geocoding & 08:30 AM Peak Transit Routing** (CBD, Orchard, Marina Bay, one-north, Changi Business Park, Jurong East + custom workplace)
- **Official MOE Schools** (1km / 2km Primary 1 balloting distances with 900m–1080m borderline alerts, SAP/GEP badges, Secondary IP/AL COP, JC JAE COP)
- **URA Master Plan 2025 (500m radius)** (Reserve Sites, White Sites, high-density GPR plots, B2 heavy industrial, places of worship, parks)
- **Live URA Private Condo 5-Year Caveats & Quarterly Rental Yields** (PSF-normalized gross rental yield)
- **Live HDB Resale PSF & Block Lease Balance** (exact remaining lease years, block height, unit count)
- **3D Floor Sightline Blockage & Equatorial West Sun Simulation** (OSMBuildings + URA MP2025 height cross-enrichment, HDB Point vs Slab block privacy density, directional expressway noise shielding, 12-month Singapore solar exposure)
- **5/10/15-Minute Walkable Daily Amenities** (5,078 verified SG POIs: supermarkets with 24h tags, NEA hawker centres, food courts, malls, MOH CHAS clinics/polyclinics/hospitals, NParks/CCs/libraries, ECDA preschools)
- **Live NEA Dengue Active Clusters & Expressway / Elevated-Rail Noise Radar**

---

## Remote MCP Endpoint

- **Streamable HTTP Endpoint**: `https://sghomescan.com/mcp`
- **Authentication**: None required (public read-only, 30 calls/min/IP)
- **Discovery Card**: `https://sghomescan.com/.well-known/mcp/server-card.json`
- **Web App (Bilingual EN / ZH)**: https://sghomescan.com
- **Full Documentation**: https://sghomescan.com/mcp-docs

---

## Quick Setup

### Claude Code
```bash
claude mcp add --transport http sg-home-scan https://sghomescan.com/mcp
```

### Antigravity (`~/.gemini/config/mcp_config.json`)
```json
{
  "mcpServers": {
    "sg-home-scan": {
      "serverUrl": "https://sghomescan.com/mcp"
    }
  }
}
```

### Gemini CLI (`~/.gemini/settings.json`)
```json
{
  "mcpServers": {
    "sg-home-scan": {
      "httpUrl": "https://sghomescan.com/mcp"
    }
  }
}
```

### Cursor (`~/.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "sg-home-scan": {
      "url": "https://sghomescan.com/mcp"
    }
  }
}
```

---

## Included MCP Tools (6)

| Tool | Description |
| :--- | :--- |
| `find_sg_homes_by_criteria` | Reverse-discover matching HDB precincts & URA private condos islandwide (5,754 estates) by budget, flat type, PSF, freehold/lease, URA rental yield, specific 1km MOE primary school, MRT walk, workplace commute, quietness & walkability. |
| `search_sg_property` | Search any 6-digit Singapore postal code, HDB block, condo name, or street via live OneMap SLA geocoding. |
| `analyze_sg_property` | Full 6-dimension homebuyer scorecard (schools, URA MP2025, commutes, noise, walkable amenities, NEA dengue, live HDB/URA PSF & yield, optional 3D floor view). |
| `compare_sg_properties` | Side-by-side comparison of 2–3 Singapore properties with buyer personas (`balanced`, `family`, `commuter`, `investor`) and optional shared workplace commute. |
| `analyze_floor_view_and_sun` | 3D building blockage in a 60°×450m sightline cone, HDB Point vs Slab privacy density, future URA reserve-site blockage, directional noise shielding, and 12-month West Sun physics. |
| `check_walkable_amenities` | Detailed 5, 10, or 15-minute walkable supermarkets (24h), NEA hawker centres, food courts, malls, MOH CHAS clinics/polyclinics, parks/libraries, and ECDA preschools. |

## Included MCP Prompts (2)

- `sg_homebuyer_audit` — Candid homebuyer due-diligence memo (verdict, top 3 dealbreakers, valuation/yield check, 5 viewing questions).
- `sg_property_pk_advisor` — Side-by-side decision memo comparing 2–3 Singapore properties.

---

## Example Prompts

- *"Use sg-home-scan to compare 267953 (D'Leedon) and 573908 (Sky Habitat) for a family commuting to Raffles Place — evaluate 1km primary schools, URA 5-year PSF & rental yield, walkable amenities, and 5 viewing questions."*
- *"用 sg-home-scan 帮我分析大巴窑 311138 第 15 楼朝西南（240°）的 3D 视野遮挡、西晒风险以及步行 10 分钟内的超市和食阁。"*

---

## Official Data Sources

OneMap (SLA) · Urban Redevelopment Authority (URA) · Housing & Development Board (HDB) · Ministry of Education (MOE) · Land Transport Authority (LTA) · National Environment Agency (NEA) · NParks · Ministry of Health (MOH) · Early Childhood Development Agency (ECDA) · OpenStreetMap / OSMBuildings.

*Informational research tool only — not real estate brokerage or financial advice. Verify exact 1km Primary 1 balloting eligibility on OneMap SchoolQuery.*
