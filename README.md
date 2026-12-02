# Nicolas Dréno

Solution architect, France. I love to build things around APIs.

CTO of [Barbacane](https://barbacane.dev/), consultant with Gluendo.

## Building

| Project | What it is |
| --- | --- |
| **[barbacane](https://github.com/barbacane-dev/barbacane)** | API gateway in Rust. OpenAPI and AsyncAPI specs are the only configuration, with no proprietary DSL: the spec is compiled into a signed artifact and enforced as a contract. WASM plugins, AGPL-3.0. |
| **[parapet](https://github.com/barbacane-dev/parapet)** | SecLang rule engine in pure Rust, compatible with the OWASP Core Rule Set. Apache-2.0. |
| **[typify](https://github.com/barbacane-dev/typify)** | Compiler from JSON Schema into idiomatic Rust types. Apache-2.0. |
| **[tofu-plan-comment](https://github.com/ndreno/tofu-plan-comment)** | Forgejo/GitHub Action that posts `tofu plan` output as a single, updated-in-place pull request comment. MIT. |

## How I work

I use LLM agents heavily, and I bound them on both sides. Intent lives outside the model, in versioned artifacts (specs, ADRs, LLDs, schemas as code), and blocking gates verify what has to be true (pre-commit hooks, CI, linters, coverage floors, supply chain checks). The agent gets a lot of freedom in between, and none at the edges.

On Barbacane that means 8 specs and 35 ADRs written before the code, 18 CI jobs on pull requests, `cargo deny` on a schedule, and keyless signing plus SBOM attestation on every image.

I write about this, and about platform architecture, on **[blog.gluendo.com](https://blog.gluendo.com)**.

## Recent open source contributions

- **[libinjection](https://github.com/libinjection/libinjection)**: an out-of-bounds read in `htmlencode_startswith`, fixed upstream.
- **[serde-saphyr](https://github.com/bourumir-wyngs/serde-saphyr)**: inference of signed `.nan` spellings, and five YAML scalar resolution bugs reported, all fixed.
- **[ironic-image](https://github.com/metal3-io/ironic-image)**: the certificate restart watcher fires on Kubernetes Secret updates and with watchdog 7.
- **[beerjson](https://github.com/beerjson/beerjson)**: migrated the format to JSON Schema 2020-12, fixed the doc and type generator, closed 9 of 13 `allOf` types to unknown keys, made the npm package usable, and prepared release 1.1.0.
- **[warpgate](https://github.com/warp-tech/warpgate)** and **[terraform-provider-warpgate](https://github.com/warp-tech/terraform-provider-warpgate)**: global parameters from Warpgate 0.27, acceptance tests for the parameters resource.

All of them, done and in progress: **[CONTRIBUTIONS.md](https://github.com/ndreno/ndreno/blob/main/CONTRIBUTIONS.md)**.

## Interests

Spec-driven systems, API and AI gateways, Kubernetes platform engineering, infrastructure as code, supply chain security. Rust, Go, OpenTofu, NetBox.

I also brew beer, which is the honest reason I contribute to BeerJSON and started [Werb](https://werb-dev.github.io/werb/), a brewing companion app.

## Elsewhere

- Blog: [blog.gluendo.com](https://blog.gluendo.com)
- Barbacane: [barbacane.dev](https://barbacane.dev/)
- Resume: [ndreno.github.io/public-cv](https://ndreno.github.io/public-cv/)
