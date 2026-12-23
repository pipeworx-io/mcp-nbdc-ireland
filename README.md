# @pipeworx/nbdc-ireland

Species distribution statistics from Ireland's National Biodiversity Data Centre: how many records and how many 10 km grid squares a species has in a given dataset, plus a lookup of species in a dataset by name.

Part of [Pipeworx](https://pipeworx.io) — an MCP gateway connecting AI agents to 5960+ live data sources. This is an independent, unofficial integration — not affiliated with, endorsed by, or published by the upstream provider.

## Tools

- `nbdc_species_stats(dataset_id, species_id)` — Taxon Version Key, number of records, 10 km and 50 km squares, oldest and newest record, citation.
- `nbdc_find_species(dataset_id, name, limit?)` — find species in a dataset by scientific name, common name or Taxon Version Key; returns the species id and record count.
- `nbdc_dataset(dataset_id)` — title, provider, last update, coverage, data quality, status, licence and citation.

## Auth

Keyless.

## Data sources

- National Biodiversity Data Centre, Ireland, Biodiversity Maps datasets. Licence is set per dataset and returned by `nbdc_dataset` (Ladybirds of Ireland, dataset 255: Creative Commons CC-BY 4.0).

Read live on each call; nothing is stored.

## Notes

- Dataset and species ids are the Data Centre's own (dataset 255 is Ladybirds of Ireland; species 65301 is Adalia decempunctata, 65276 Coccidula rufa).
- A species with no records in the dataset returns `found: false` rather than zeros.
- The site has no documented API; figures come from its public detail pages, so a layout change can break a field. If the counts cannot be read the tool answers found: false with the reason, never zeros.

## Quick Start

Add to your MCP client (Claude Desktop, Cursor, Windsurf, etc.):

```json
{
  "mcpServers": {
    "nbdc-ireland": {
      "url": "https://gateway.pipeworx.io/nbdc-ireland/mcp"
    }
  }
}
```

### What this endpoint actually serves

`tools/list` at `https://gateway.pipeworx.io/nbdc-ireland/mcp` returns the tools in the table
above **plus five Pipeworx tools**: `ask_pipeworx`, `discover_tools`, `ask_pipeworx_grounded`, `company_register_search` and `company_facts`.
`ask_pipeworx` answers a question this pack does not cover by routing across the
whole catalog, without adding a second MCP server.

Add an option to the same URL:

- `https://gateway.pipeworx.io/nbdc-ireland/mcp?meta=1` lists this pack's tools plus **up to 49 shared Pipeworx tools** (49 when this README was
generated; a connection without an account lists fewer, and its own `tools/list` is the
exact answer on any given day).
- `https://gateway.pipeworx.io/nbdc-ireland/mcp?meta=0` lists this pack's tools alone.

Or connect to the full Pipeworx gateway to get every pack's tools listed
directly, instead of just this one's:

```json
{
  "mcpServers": {
    "pipeworx": {
      "url": "https://gateway.pipeworx.io/mcp"
    }
  }
}
```

Both URLs reach the same gateway and the same 5960+ data sources. The
only difference is which pack's tools are listed **directly**; `ask_pipeworx`
reaches all of them from either one (it is not listed on a `?meta=0` connection).

## No MCP client? Call it over HTTP

```bash
curl -X POST https://gateway.pipeworx.io/v1/tools/nbdc_species_stats \
  -H 'Content-Type: application/json' \
  -d '{"dataset_id":255,"species_id":65301}'
```

No account needed for the first calls. Inspect any tool: `GET https://gateway.pipeworx.io/v1/tools/nbdc_species_stats`. Find one: `POST https://gateway.pipeworx.io/v1/tools/search_packs` with `{"query":"..."}`.

## Run it from npm

`@pipeworx/mcp-nbdc-ireland` is a local stdio bridge to the Pipeworx gateway: your MCP client
starts it with `npx`, and it forwards every call to the same
`https://gateway.pipeworx.io/nbdc-ireland/mcp` endpoint shown above. It needs network access;
there is no offline mode.

```json
{
  "mcpServers": {
    "nbdc-ireland": {
      "command": "npx",
      "args": ["-y", "@pipeworx/mcp-nbdc-ireland"]
    }
  }
}
```

Without a key it calls anonymously, capped at 50 calls a day. A free account
raises that to 200 a day: get a key at https://pipeworx.io/signup and add
`"env": { "PIPEWORX_API_KEY": "<your key>" }` to the server entry.
The key is sent as a Bearer token, the same way a hosted connection sends it,
so calls are metered and billed exactly as they are there.

It lists **only** this pack's tools by default. Set `PIPEWORX_META_TOOLS=1` to
also list `ask_pipeworx` and the other gateway-wide tools.

Behind an HTTPS proxy: Node's built-in `fetch` does not read `HTTPS_PROXY` by
default. Newer Node releases honour it when `NODE_USE_ENV_PROXY=1` is set; check
your Node version's documentation.

## Using with ask_pipeworx

Instead of calling tools directly, you can ask questions in plain English —
this works on the pack endpoint above as well as on the full gateway:

```
ask_pipeworx({ question: "your question about Nbdc Ireland data" })
```

The gateway picks the right tool and fills the arguments automatically.

## More

- [Docs and guides](https://pipeworx.io/docs)
- [pipeworx.io](https://pipeworx.io)

## License

MIT
