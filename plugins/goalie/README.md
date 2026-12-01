# Goalie for Claude

Trademark search and research workflows for Claude, from [Goalie IP](https://www.goalieip.com).

This plugin connects Claude to the Goalie trademark MCP server and adds fifteen skills that turn its
tools into step-by-step research workflows. Requires a Goalie IP account; you sign in when you connect.

## What it covers

The Goalie tools search Goalie IP's own copies of trademark data, not a live connection to any office:

- **United States** — the USPTO federal register (refreshed daily), TTAB proceedings, recorded
  assignments and security interests, deadlines, the USPTO ID Manual, and a versioned copy of the TMEP.
- **Canada** — the CIPO federal register (refreshed weekly). Results carry CIPO's attribution statement.
- **United Kingdom** — the UK IPO register (refreshed daily), including the comparable UK marks created
  from EU trade marks at Brexit. Results carry the IPO's Open Government Licence attribution and are
  not official IPO output. A UK search does not cover the EU trade mark register or EU member states.
- **Australia** — the IP Australia register (refreshed weekly). Records list Nice classes but no goods
  or services wording.

It does not cover state or provincial registrations, other countries, common-law use, domain names,
social handles, or marketplaces. The online-use skill uses Claude's own web search, not Goalie data.

## Skills

| Skill | Use it for |
|---|---|
| `goalie-name-screening` | Is this name taken? Screening and comparing proposed names |
| `goalie-mark-strength` | Descriptiveness, surname, geographic, and other registrability issues |
| `goalie-crowded-field` | Third-party weakness evidence for a shared term |
| `goalie-design-search` | Design-code and mark-description searches |
| `goalie-identification-class` | Goods and services wording and classes |
| `goalie-application-prep` | Reviewing a U.S. application before filing |
| `goalie-office-action-response` | Inventorying and planning an office action response |
| `goalie-section-2d-relatedness` | Section 2(d) likelihood-of-confusion research |
| `goalie-docket-deadlines` | What is due on a U.S. mark or portfolio |
| `goalie-portfolio-review` | Portfolio health and reporting |
| `goalie-ownership-transactions` | Owner names, chain of title, security interests |
| `goalie-watch-opposition` | Triage of watch notices and potential oppositions |
| `goalie-conflict-coexistence` | Conflict-intake memos, consent, and coexistence |
| `goalie-tmep-research` | Exact TMEP provisions |
| `trademark-online-use-research` | Web research on whether a name is in use |

The skills organize research for a professional's review. They do not give legal opinions, and
results are research aids, not legal advice.

## What the plugin runs and sends

The plugin contains no executable code. The skills are Markdown instructions, and `.mcp.json`
declares one remote MCP server, `https://www.goalieip.com/api/mcp`, over HTTPS. When you use a Goalie
tool, Claude sends that tool's inputs (for example a proposed mark, owner name, goods wording, or
serial number) to that server, which returns trademark records. All twelve tools are read-only. The
server signs you in with OAuth; no API key is stored in this plugin. Use is subject to the Goalie IP
[Terms](https://www.goalieip.com/legal/terms) and [Privacy Policy](https://www.goalieip.com/legal/privacy).

## Install

- **Claude (web and desktop):** Customize → Plugins → Add → Add marketplace, enter
  `goalie-mcp/trademark-mcp`, then install **Goalie** and connect the Goalie connector.
- **Claude Code:**

  ```
  /plugin marketplace add goalie-mcp/trademark-mcp
  /plugin install goalie@goalie-ip
  ```

Goalie IP Inc. is not affiliated with or endorsed by the USPTO, CIPO, the UK IPO, IP Australia, or
Anthropic.
