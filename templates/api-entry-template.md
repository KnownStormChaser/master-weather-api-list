# API entry template

Copy the block below for each new provider. Keep the fields in the same order so entries stay comparable at a glance. Omit any field that genuinely doesn't apply (e.g. leave out **Built on** when the provider doesn't disclose it) rather than writing "unknown".

```markdown
### Provider Name

One-line summary of what the service is and who it's for.

- **Based in:** city, state/province, country — or at minimum the country (where known)
- **Access model:** instant self-serve / paid account / no key required / approval required / sales contact
- **Pricing model:** free / freemium / paid / custom
- **Coverage / data types:** forecast, current, historical, alerts, radar, air quality, marine, etc.
- **Free tier:** specifics, or "none"
- **Paid tiers:** key price points, or "custom / contact for pricing"
- **Rate limits:** if published
- **Output formats:** JSON, CSV, XML, etc.
- **Geographic strength:** where it's strongest / global
- **Notable limitations:** attribution rules, missing data types, SLA caveats, commercial-use restrictions
- **Built on:** underlying model(s) / data source(s) — *only if the provider discloses it*
- **MCP server:** official / none published, with the address, how you sign in, and a setup link (checked YYYY-MM) — *only if you've checked*
- **Docs:** link
- **Last verified:** YYYY-MM
```

---

## Field definitions

### Based in — where the provider is from
The provider's home country, and the city and state/province where known. List as much as you can confirm (e.g. `Cupertino, California, USA`); fall back to country alone (e.g. `Germany`) when the rest isn't documented, and omit the field entirely if even the country is unclear.

This is the operator's origin, **not** where its forecasts are most accurate — that's the separate **Geographic strength** field. A provider based in one country often forecasts best for another (or globally), so the two are kept distinct.

### Access model — how you get in the door
This is recorded separately from price because it's usually the most decision-relevant detail and changes far less often than dollar figures.

| Value | Meaning |
|---|---|
| **Instant self-serve** | Sign up, get a key, start in minutes. |
| **Paid account, instant** | Self-serve, but behind a paid membership/account. |
| **No key required** | Public endpoint, no signup (may still require an identifying User-Agent). |
| **Approval required** | Application or vetting before access is granted. |
| **Sales contact** | No public signup; you email someone and wait. |

### Pricing model
- **Free** — no cost (note any licensing/attribution requirements).
- **Freemium** — usable free tier plus published paid tiers.
- **Paid** — no usable free tier.
- **Custom / contact for pricing** — usage- or volume-negotiated, or enterprise-only with no public numbers.

### Built on (optional)
Record the underlying model or data feed **only when the provider documents it**. Many APIs don't, blend several sources, or run proprietary models — in those cases leave the field out rather than guessing. Where it maps cleanly to an entry in [master-weather-model-list](https://github.com/KnownStormChaser/master-weather-model-list), a link is a nice touch, but it is not expected for every provider.

### MCP server (optional)
Whether the provider runs its own [Model Context Protocol](https://modelcontextprotocol.io) server, which lets AI assistants such as Claude query the API directly. Record:
- **Type** — `official, hosted` (a web address you connect to) or `official, runs locally` (a package you install). Note if it's in beta, or a separate product from the main API.
- **Address** — the endpoint or package name, never with a real API key in it.
- **Sign-in and cost** — the same API key, a separate key, OAuth, or none; and whether calls use the normal plan quota, where documented.
- **Gaps** — plans or data types it leaves out.
- **Setup link and check date** — the provider's own page, then `(checked YYYY-MM)`. This date is separate from **Last verified**, which covers pricing and limits.

List only servers the provider publishes itself. Many community-made servers wrap these APIs, but they aren't the provider's and don't belong here. Write `none published` when you've looked and found nothing, and leave the field out if you haven't checked.

### Last verified
Set to the month you confirmed the pricing, free tier, and rate-limit figures against the provider's own documentation. These churn constantly; the date tells a reader how much to trust the numbers.
