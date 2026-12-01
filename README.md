# Goalie IP Trademark MCP Server (USPTO, Canada, UK, Australia)

[![MCP Badge](https://lobehub.com/badge/mcp-full/goalieip-trademark-mcp?theme=light)](https://lobehub.com/mcp/goalieip-trademark-mcp)

A hosted trademark MCP server for Claude, ChatGPT, Cursor, or any MCP client. One endpoint lets an
agent search the U.S., Canadian, UK, and Australian trademark registers, screen a proposed name,
retrieve full records, check upcoming deadlines, find acceptable goods and services wording, look up
Trademark Trial and Appeal Board (TTAB) proceedings, and trace a U.S. mark's recorded assignments and
security interests. It can also search and retrieve the USPTO Trademark Manual of Examining Procedure
(TMEP), including unnumbered appendices, forewords, chapter introductions, and indexes.

Goalie IP searches its own copies of the registers: a daily-refreshed copy of 14M+ USPTO
applications and registrations, a weekly-refreshed copy of 2.2M+ Canadian (CIPO) filings, a
daily-refreshed copy of 3.8M+ UK IPO filings, a weekly-refreshed copy of IP Australia's register,
and daily-refreshed copies of USPTO TTAB proceedings
and USPTO trademark assignment recordations. The server is ready to use: no package to install,
integration code to write, or database to run.

- **Screen a proposed name in one call.** Find exact matches, spelling variants, sound-alikes
  (`KWIK` vs. `QUICK`), and the USPTO's own pseudo-mark readings (`EZ` as `EASY`), in the U.S.,
  Canada, the UK, or Australia.
- **Search the register, not just known serial numbers.** Filter by mark, owner, goods/services,
  class, status, dates, attorney, and more.
- **Get deadline answers from a purpose-built tool.** Check one serial number or upcoming dates
  across an owner's marks or an attorney's docket.
- **Draft the goods and services.** Look up pre-approved wording and classes in the USPTO ID Manual.
- **Research examination procedure.** Search the TMEP by topic or citation and read long sections in parts without truncation.
- **Check disputes.** Find oppositions, cancellations, extensions of time to oppose, and ex parte
  appeals by party, attorney, or mark.
- **Trace ownership.** See a U.S. mark's recorded assignments, security interests, and releases, or
  what a company has bought, sold, or pledged.
- **Let agents work without babysitting.** All twelve tools are declared read-only.

> **Connect:** `https://www.goalieip.com/api/mcp`<br>
> **[Start free](https://www.goalieip.com/signup)** · **[Setup guide](https://www.goalieip.com/docs#mcp)** · **[Example prompts](examples/prompts.md)**

---

## More than a TSDR lookup

TSDR returns a record when you already know its serial or registration number. Goalie IP lets an
agent begin with the question the user actually has: *Is this name taken? What has this owner filed?
Which marks cover these goods? What is due next? How should I describe my goods?*

| Capability | TSDR-based MCP | Goalie IP MCP |
|---|:---:|:---:|
| Retrieve a known record | ✅ | ✅ |
| Search and filter the full U.S. federal register | ❌ | ✅ |
| Screen a proposed name for similar marks and sound-alikes | ❌ | ✅ |
| Search by owner, goods/services, class, status, and dates | ❌ | ✅ |
| Compute upcoming U.S. federal trademark deadlines | ❌ | ✅ |
| Search Canada's (CIPO), the UK's (UK IPO), and Australia's (IP Australia) registers | ❌ | ✅ |
| Look up acceptable goods/services wording (USPTO ID Manual) | ❌ | ✅ |
| Search TTAB proceedings by party, attorney, or mark | ❌ | ✅ |
| Trace recorded assignments, security interests, and releases | ❌ | ✅ |

---

## Connect in a minute

### Claude and ChatGPT directories

Goalie IP is listed in the [Claude Connectors Directory](https://claude.ai/directory/goalie-trademark-search)
and the [ChatGPT plugins directory](https://chatgpt.com/plugins) (search for **Goalie**). Install it
there and sign in with your Goalie IP account.

### Claude plugin with fifteen trademark skills

This repository is also a Claude plugin marketplace. The [Goalie plugin](plugins/goalie/) bundles the
server with fifteen skills (name screening, mark strength, office actions, Section 2(d), portfolio
and ownership reviews, deadlines, and more). In Claude, open **Customize → Plugins → Add → Add
marketplace** and enter `goalie-mcp/trademark-mcp`. In Claude Code:

```
/plugin marketplace add goalie-mcp/trademark-mcp
/plugin install goalie@goalie-ip
```

### Claude Code

```bash
claude mcp add --transport http goalieip https://www.goalieip.com/api/mcp
```

Claude opens a browser for OAuth sign-in. No API key is required.

### Claude Desktop and claude.ai (custom connector)

Open **Settings → Connectors → Add custom connector**, then paste:

```
https://www.goalieip.com/api/mcp
```

### Cursor, scripts, and CI

For clients without OAuth, create an API key in the
[Goalie IP portal](https://www.goalieip.com/portal/api-keys). Drop-in configurations are in
[`examples/`](examples/), with complete setup and troubleshooting at
[goalieip.com/docs#mcp](https://www.goalieip.com/docs#mcp).

Always use the `www` host. Some clients drop authorization headers when following the redirect from
`goalieip.com` to `www.goalieip.com`.

---

## Twelve read-only tools

| Tool | What it does |
|---|---|
| `find_similar_marks` | Screen a proposed name for exact matches, spelling variants, sound-alikes, and USPTO pseudo-mark readings, ranked by match strength and related classes. Set `register: "CA"`, `"UK"`, or `"AU"` to screen Canada, the UK, or Australia. |
| `search_trademarks` | Search and filter the U.S. federal register by mark, owner, goods/services, class, status, dates, attorney, and more, or Canada's, the UK's, or Australia's with `register: "CA"`, `"UK"`, or `"AU"`. Its `fuzzy` mode is a typo-tolerant spelling lookup, not a sound-alike search. |
| `get_trademark` | Retrieve the full record for one USPTO serial number, or a Canadian, UK, or Australian application number. A U.S. record also lists the TTAB proceedings naming the mark and summarizes its recorded assignments. |
| `get_deadlines` | Compute U.S. federal trademark deadlines for one serial number, or upcoming deadlines across an owner's marks or an attorney's docket. Dates should be confirmed with the USPTO. |
| `search_id_manual` | Search the USPTO Trademark ID Manual (~72,000 active entries) for pre-approved goods and services wording and its class. |
| `search_ttab_proceedings` | Search USPTO TTAB proceedings (oppositions, cancellations, extensions of time to oppose, ex parte appeals) by party, attorney or firm, mark, number, type, status, and filing date; a proceeding number returns its docket history. Outcomes are docket entries, not the Board's opinion. |
| `get_assignments` | Recorded U.S. assignments, security interests, releases, name changes, and mergers: a mark's history with the register owner beside the latest recorded ownership change and each security interest marked with whether a release was found, a party's recordations, or one recordation by reel/frame. Recording is voluntary, so a recorded conveyance is not proof of title. |
| `search_tmep` | Search the versioned USPTO TMEP by topic or citation; sparse all-words searches add labeled broader matches. |
| `get_tmep_section` | Retrieve a numbered TMEP section or an unnumbered document by its returned `documentKey`, with long text paged without truncation. |
| `get_tmep_status` | Report the current and available TMEP editions. Never billed. |
| `get_data_status` | Report how current and complete the data is: latest file loaded, missing days, verification results, and known limitations. Never billed. |
| `get_account` | Check the connected account, plan, authentication method, usage, and reset date. Never billed. |

All twelve tools are annotated `readOnlyHint: true`. The nine search, lookup, screening, deadline, proceeding, assignment, and guidance tools are metered;
`get_tmep_status`, `get_data_status`, and `get_account` are not. For complete descriptions and input schemas, see the
[live server card](https://www.goalieip.com/.well-known/mcp/server-card.json).

`find_similar_marks` is a screening aid, not a clearance search or legal opinion. It returns strong
matches—more when the field is crowded—with dead marks listed separately. For register research by
owner, goods, dates, or other fields, use `search_trademarks`.

---

## Try asking

```text
Is LILAH taken for coffee in class 30?

Is LILAH taken for coffee in Canada?

Is LILAH taken for coffee in the UK?

Has anyone opposed or tried to cancel registration [USPTO registration number]?

Who owns serial number [USPTO serial number] now, and is there a lien on it?

What trademarks has Acme Example Corp acquired since 2024?

Find every U.S. federal trademark owned by Acme Example Corp.

Show live class 9 marks whose goods mention password management.

What is the next deadline for serial number [USPTO serial number]?

Which deadlines are coming up across Example Company's marks this year?

What class are scented candles in, and how should I word them?

What does TMEP §1207.01 say about likelihood of confusion?

Search the TMEP for mobile-app specimen requirements.
```

See [`examples/prompts.md`](examples/prompts.md) for longer examples and the shape of the results.

---

## Server details

| | |
|---|---|
| **Endpoint** | `https://www.goalieip.com/api/mcp` |
| **Official MCP Registry name** | `com.goalieip/trademark` |
| **Transport** | Streamable HTTP |
| **Authentication** | OAuth 2.1 or Bearer API key |
| **Coverage** | U.S. (USPTO), Canadian (CIPO), and Australian (IP Australia) federal and UK (UK IPO) trademark applications and registrations; USPTO TTAB proceedings and trademark assignment recordations; USPTO ID Manual and versioned TMEP |
| **Data source** | Goalie IP's own copies: USPTO register, TTAB, assignment, and UK IPO data refreshed daily; CIPO and IP Australia refreshed weekly |
| **Data health** | [goalieip.com/data-status](https://www.goalieip.com/data-status) |

The server is published under a `goalieip.com`-verified namespace in the
[official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=com.goalieip/trademark).

---

## Pricing

MCP access is included with every Goalie IP API plan and uses the same monthly allowance. The free
tier includes 200 calls per month with no credit card. [Compare plans](https://www.goalieip.com/trademark-api#pricing).

---

## Coverage and trust

- **U.S., Canadian, UK, and Australian records only.** The tools cover USPTO, CIPO, UK IPO, and IP
  Australia applications and registrations, one register per call. The UK register includes the
  comparable UK marks created from EU trade marks at the end of the Brexit transition period, but not
  the EU register itself or EU member-state registers. They do not search state or
  provincial registrations, unregistered common-law use, other trademark offices, the web,
  marketplaces, social media, or domain names. Deadlines, TTAB proceedings, assignments, the ID
  Manual, and the TMEP are U.S. only.
- **Goalie IP's copy of the data.** U.S. and UK data is refreshed daily and Canadian and Australian
  data weekly, so a very recent filing may not appear yet. This is not a live connection to USPTO,
  CIPO, UK IPO, or IP Australia systems, and UK results are not official IPO output. Goalie IP is not
  affiliated with or endorsed by the USPTO, CIPO, the UK IPO, or IP Australia.
- **Recorded assignments are not proof of title.** Recording a conveyance with the USPTO is
  voluntary: a transfer, security interest, or release can exist without being recorded, and a
  security interest with no release found is not necessarily still in force.
- **TTAB outcomes are docket entries.** Results show the docket entry recording a decision, not the
  Board's written opinion, and the Board's trial schedule is not in the data.
- **Canadian attribution.** Canadian results carry CIPO's attribution statement: *Contains data
  licensed by Her Majesty the Queen in right of Canada, as represented by the Minister of Industry,
  the minister responsible for the administration of the Canadian Intellectual Property Office.*
- **UK attribution.** UK results carry the IPO's attribution statement: *Contains public sector
  information provided by the Intellectual Property Office and licensed under the Open Government
  Licence v3.0.*
- **Australian attribution and goods.** Australian results carry IP Australia's attribution: *Source:
  IP Australia, IP RAPID (https://data.gov.au/data/dataset/iprapid), licensed under CC BY 4.0
  (https://creativecommons.org/licenses/by/4.0/). Restructured by Goalie IP.* IP Australia's open data
  lists each mark's Nice classes but no goods/services wording; each result links the record on
  Australian Trade Mark Search, where the full specification is.
- **Data, not legal advice.** Results do not decide registrability, likelihood of confusion, or
  infringement, and using the tools does not create an attorney-client relationship. The TMEP is
  examination guidance and does not have the force and effect of law.
- **Public-record text is untrusted input.** Mark text, owner and party names, goods/services
  descriptions, docket text, and conveyance text come from public filings. Tool responses fence and label record content, but builders should apply
  their own checks before allowing it to drive privileged actions.

For an attorney-led opinion or enforcement work, [contact the Goalie IP team](https://www.goalieip.com/contact).

---

## Privacy

The server records one usage row per metered call—the credential identifier, tool, status code, and
timestamp—for allowance enforcement, billing, and abuse detection. **Query contents are not stored,**
and conversation prompts and files do not reach the server. OAuth tokens are stored only as hashes
and can be revoked from the account portal.

Read the full [Privacy Policy](https://www.goalieip.com/legal/privacy).

---

## Links

- [Product overview](https://www.goalieip.com/mcp)
- [Setup and troubleshooting](https://www.goalieip.com/docs#mcp)
- [Example prompts](examples/prompts.md)
- [Live tool descriptions and schemas](https://www.goalieip.com/.well-known/mcp/server-card.json)
- [Data status](https://www.goalieip.com/data-status)
- [Claude Connectors Directory listing](https://claude.ai/directory/goalie-trademark-search)
- [Official MCP Registry listing](https://registry.modelcontextprotocol.io/v0/servers?search=com.goalieip/trademark)
- [API key portal](https://www.goalieip.com/portal/api-keys)
- [Support](mailto:reid@goalieip.com)

## License

[MIT](LICENSE) © Goalie IP Inc., including the skills in [`plugins/goalie/`](plugins/goalie/). This
repository documents how to connect to the hosted Goalie IP trademark MCP server; the server and
underlying data are operated by Goalie IP.
