# Model URI

A sane, canonical URI for any AI model, and a moratorium on opaque model names.

```text
model:openai/text/core
model:google/text/core
model:anthropic/text/core
```

Each line is that publisher's everyday default — today and after the next launch. Add a version to pin a release, a suffix for specialisation, access or licence, and `@host` for where it runs:

```text
model:anthropic/text/core:5.5@bedrock
model:alibaba/text/core-open/35b-a3b/mxfp4@local
```

- **Site:** [modeluri.org](https://modeluri.org)
- **MCP server (remote, no auth):** `https://modeluri.org/mcp`
- **Specification:** [working draft 0.3.0](https://github.com/modeluri/spec/blob/main/SPEC.md)
- **Updates:** [@modeluri](https://x.com/modeluri) · `admin@modeluri.org`

## Repository

### [`modeluri/spec`](https://github.com/modeluri/spec)

Everything that makes up the working draft:

- [`SPEC.md`](https://github.com/modeluri/spec/blob/main/SPEC.md) — grammar, reference regex, tier scale, rules and open questions
- [`registry.json`](https://github.com/modeluri/spec/blob/main/registry.json) — seed registry built from [models.dev](https://models.dev) and a local supplement (761 models across 100 publishers)
- [`incompatible.json`](https://github.com/modeluri/spec/blob/main/incompatible.json) — catalogue entries that do not fit the standard, with reasons
- [`cli/model-uri.mjs`](https://github.com/modeluri/spec/blob/main/cli/model-uri.mjs) & [`cli/mcp.mjs`](https://github.com/modeluri/spec/blob/main/cli/mcp.mjs) — zero-dependency Node/Bun resolver, local MCP server and test suite
- [`aliases/litellm.yaml`](https://github.com/modeluri/spec/blob/main/aliases/litellm.yaml) — generated [LiteLLM](https://docs.litellm.ai) proxy aliases
- [`SIGNATORIES.md`](https://github.com/modeluri/spec/blob/main/SIGNATORIES.md) — people and organisations backing the moratorium

## Sign, or break it

This is a working draft, not a finished standard. It gets better when people attack it.

- **Sign the appeal:** add one line to [`SIGNATORIES.md`](https://github.com/modeluri/spec/edit/main/SIGNATORIES.md) and open a pull request.
- **Object:** [open an issue](https://github.com/modeluri/spec/issues) — a real model the grammar cannot express, a slot collision, or a tier the price-list rule gets wrong.

## Licences

Specification under [CC BY 4.0](https://github.com/modeluri/spec/blob/main/LICENSE), registry data and aliases under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/), code under [MIT](https://github.com/modeluri/spec/blob/main/LICENSE-CODE).

Initiated by [Franz Mozzi](https://franzmozzi.github.io/) ([ORCID 0009-0000-5937-0899](https://orcid.org/0009-0000-5937-0899)).
