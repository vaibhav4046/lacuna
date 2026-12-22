<p align="center">
  <img src="web/public/mark-256.png" width="96" alt="Lacuna mark">
</p>

<h1 align="center">Lacuna</h1>

<p align="center"><strong>Memory that knows what changed, what remains true, and what was never known.</strong></p>

<p align="center">
  <a href="https://lacuna-five.vercel.app/explore"><strong>Try the live workspace</strong></a>
  · <a href="#60-second-demo">60-second demo</a>
  · <a href="#quickstart">Quickstart</a>
  · <a href="docs/EVIDENCE_INDEX.md">Evidence</a>
  · <a href="docs/MCP.md">MCP</a>
  · <a href="CONTRIBUTING.md">Contribute</a>
</p>

![Lacuna social preview](web/public/social.png)

Lacuna is a temporal, provenance-first memory layer for AI agents, built on
[HydraDB](https://github.com/hydra-db/hydradb). It keeps every claim tied to the
sentence it came from, preserves corrections instead of silently overwriting
history, exposes unresolved conflicts, and abstains when the evidence cannot
support an answer.

The project is open source under Apache-2.0.

## The problem

Most agent memory stacks reduce history to nearby text chunks. That helps recall.
But similarity does not tell you if a memory is safe to use:

- Is this claim still current?
- Did a later statement replace it?
- Do two sources disagree?
- Which exact sentence supports the answer?
- Did anyone ever state the fact?

Lacuna stores an immutable evidence graph. A correction adds a `SUPERSEDES`
relationship and does not delete the old claim. Retrieval applies a bounded
temporal and relationship policy. It returns the proof path, or a typed
abstention when the graph cannot justify an answer.

## 60-second demo

No account is necessary. The public workspace is read-only.

1. Open [the Ask screen](https://lacuna-five.vercel.app/explore/ask).
2. Select the sample questions below the input, one at a time.

| Sample question | What the screen shows |
| --- | --- |
| `token-forge · depends on` | `ANSWERED`, with the supporting sources |
| `Foxglove · beta partner` | `ANSWERED` with the current value. The old value stays in history |
| `billing-gate · runbook owner` | `CONFLICT`. The sources disagree, so Lacuna does not choose |
| `Lowbank · launch date` | `NO EVIDENCE`. The [judge view](https://lacuna-five.vercel.app/judge) shows that the statement was withdrawn |
| `Foxglove · connection pool size` | `NO EVIDENCE`. Nobody stated it |

The [six-outcome judge view](https://lacuna-five.vercel.app/judge) computes the
answers when the page loads and shows them together.

## Architecture

```mermaid
flowchart LR
    A[Sources and transcripts] --> B[Bounded extractor]
    B --> C[Immutable claims + evidence spans]
    C --> D[HydraDB persistence]
    D --> E[Temporal and relationship resolver]
    E --> F[Answer + proof path]
    E --> G[Typed abstention]
    F --> H[Web]
    F --> I[CLI]
    F --> J[MCP]
    G --> H
    G --> I
    G --> J
```

The production Cloud adapter and the self-hosted graph adapter do real but
different work. The Cloud answer path fetches deterministic records and applies
Lacuna's temporal policy in application code. The self-hosted adapter executes
bounded Cypher over native nodes and edges. They are deliberately documented as
separate evidence boundaries.

Read the complete architecture in
[ARCHITECTURE_FINAL.md](docs/ARCHITECTURE_FINAL.md) and its invariants in
[ARCHITECTURE_INVARIANTS.md](docs/ARCHITECTURE_INVARIANTS.md).

## Measured results

Measured on 2026-12-22. Each row names the command that gives the result.

| Command | Result |
| --- | --- |
| `npm run verify` (fresh clone, Windows 11, Node 24) | Typecheck and web build passed. 2408 of 2408 unit tests passed, 128 of 128 files reported |
| `npm run smoke:demo -- https://lacuna-five.vercel.app` | 32 of 32 gates passed |
| `npm run smoke:mcp -- https://lacuna-five.vercel.app` | 21 of 21 gates passed |

The smoke commands test the live deployment from outside. Retrieval benchmarks
need a live HydraDB node and were not run again for this table. See the committed
[benchmark report](docs/BENCHMARKS.md) and its limits.

## Limits

- The production extractor reads a bounded set of sentence frames, not arbitrary English.
- A sentence outside those frames produces no claim rather than a guess.
- The public preview is read-only. Authenticated workspace writes have separate auth and CSRF boundaries.
- The Cloud and self-hosted HydraDB adapters are different execution paths.
- `npm run verify` and CI do not run the contract tests. Those need a live HydraDB node.
- On the Ask screen, a withdrawn statement shows as `NO EVIDENCE`. It does not say that the statement was withdrawn. The judge view does.
- On 2026-12-22, `npm audit --omit=dev` at the root reports 10 vulnerabilities (2 critical, 4 high,
  4 moderate). The same command in `web/` reports 2 more (1 high, 1 moderate).
- [V10_RELEASE_STATUS.md](docs/V10_RELEASE_STATUS.md) records the dated release status, with a worker-thread parser flake seen on some serial runs.

## What ships

| Surface | Current role |
| --- | --- |
| **Web** | Ask, memory table, interactive graph, provenance paths, timelines and public judge flows |
| **CLI** | Nine commands over the same read contract; see [CLI.md](docs/CLI.md) |
| **MCP** | Seven verified public read-only tools over Streamable HTTP and local stdio; see [MCP.md](docs/MCP.md) |
| **HydraDB Cloud** | Production persistence, deterministic record reads, query and relation inspection |
| **Self-hosted HydraDB** | Native nodes, edges and bounded Cypher traversal |
| **Agents and Work** | Governed Researcher and Reviewer runs with bounded Context Packs and inspectable lifecycle evidence |

The fastest verified path is the
[public workspace](https://lacuna-five.vercel.app/explore). The precise release
boundary and all current caveats live in
[V10_RELEASE_STATUS.md](docs/V10_RELEASE_STATUS.md).

## Quickstart

### Reproduce the resolver without a database

This path uses the checked-in HydraDB response snapshot. It needs Node.js 20.19
or a later 20 release, or Node.js 22.12 or newer. Vite sets this minimum. It does not need a token
or an external service after the install.

```bash
git clone https://github.com/vaibhav4046/lacuna.git
cd lacuna
npm run verify
npm run serve:snapshot
```

`npm run verify` installs the root and `web/` dependencies. Then it runs the
typecheck, the web build and the unit suite. It fails if a test file reports no
result.

Open <http://127.0.0.1:3015>.

### Run the full self-hosted stack

Requirements:

- Node.js 20.19 or a later 20 release, or 22.12 or newer
- a HydraDB node built from the upstream revision pinned in
  [SOURCE_LOG.md](docs/SOURCE_LOG.md)

```bash
cp .env.example .env.local
scripts/hydra-node.sh start
npm run ingest
npm run census
npm run serve
```

Open <http://127.0.0.1:3014>. Keep `.env.local` untracked and never commit a
HydraDB token. Full ingestion mechanics are documented in
[INGEST.md](docs/INGEST.md).

## MCP

The public production endpoint is:

```text
https://lacuna-five.vercel.app/mcp
```

A local client can spawn the stdio server:

```json
{
  "mcpServers": {
    "lacuna": {
      "command": "npm",
      "args": ["run", "mcp", "--", "--stdio"],
      "cwd": "/absolute/path/to/lacuna"
    }
  }
}
```

Exact ChatGPT, Claude, Claude Code, Cursor, Grok Bot, REST and CLI instructions are in
[CONNECT_CLIENTS.md](docs/CONNECT_CLIENTS.md). Named-client instructions are not
claims that every client has completed an external verification run; the
release-status document records what has actually been proven.

## Evidence, not benchmark theatre

Start with these documents:

- [Evidence index](docs/EVIDENCE_INDEX.md): dated proof artifacts and commands
- [V10 release status](docs/V10_RELEASE_STATUS.md): what the current production build proves and what remains open
- [LongMemEval boundary](docs/BENCHMARK_LONGMEMEVAL.md): official dataset adapter scope without inventing an official score
- [Benchmarks](docs/BENCHMARKS.md): measured repository checks and their limitations
- [Reproduction record](artifacts/repro/README.md): fresh-clone execution evidence

The generated 64-question evaluation is a deterministic repository correctness
check. It is **not** an official LongMemEval score. Lacuna currently has no
official LongMemEval answer/judge score.

## Background

Lacuna was built for **Hack Hydra 2026, Track 03: Memory and Context Retrieval**.
The hackathon-era working notes are kept in [docs/history/](docs/history/).

## Contributing

Useful contributions are welcome, especially:

- high-precision extraction fixtures that preserve abstention;
- reproducible failure cases and regression tests;
- clearer installation, MCP and connector documentation;
- accessibility and responsive-product fixes;
- benchmark adapters that keep ground truth isolated.

Read [CONTRIBUTING.md](CONTRIBUTING.md), choose an item from the
[public roadmap](docs/ROADMAP.md), or open a scoped issue. Claims in code,
documentation and launch material must point to reproducible evidence.

## Security

Do not publish credentials, private workspace data or working exploits in an
issue. Follow [SECURITY.md](SECURITY.md) for private reporting and supported
versions.

## License

Apache-2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).

Built by [Vaibhav Lalwani](https://github.com/vaibhav4046).

If Lacuna solves a real problem for you, starring the repository helps other
agent builders find it. A failure case, issue or contribution is even more
useful.
