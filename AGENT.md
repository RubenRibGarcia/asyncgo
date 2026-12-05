# asyncgo — AGENT.md

## Project Summary

A Go library that **generates** an
[AsyncAPI v3.1.0](https://www.asyncapi.com/docs/reference/specification/v3.1.0)
specification document from Go code — the *code → spec* direction that most Go
AsyncAPI tooling (which goes *spec → code*) leaves unserved.

`asyncgo` is a **documentation generator**, not a messaging framework. It does
not route messaging; it derives a committed AsyncAPI document — `asyncapi.yaml`,
or `asyncapi.json` with `generate --format json` — from two touchpoints:

1. **Structs** (data contracts) — message payload schemas are derived via
   reflection.
2. **A typed, declarative catalog** (topology) — channels, operations, servers,
   and bindings declared once through a fluent DSL.

The CLI (`asyncgo generate` / `asyncgo check`) discovers catalogs across the
module's packages, materializes them, and emits (or verifies) the committed
artifact.

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                      User code                          │
│   structs (schema source) + asyncgo.Spec(...) catalog   │
└───────────────────────┬─────────────────────────────────┘
                        │
┌───────────────────────▼─────────────────────────────────┐
│               asyncgo (fluent DSL, root pkg)            │
│  Spec, Info, Server, Channel, Operation, MessageOf,     │
│  typed binding helpers for all 20 protocols.            │
└───────┬─────────────────────────────────┬───────────────┘
        │ builds                         │ references structs
┌───────▼───────────────┐   ┌─────────────▼───────────────┐
│   spec (object model) │   │ schema (struct → JSON Schema)│
│  AsyncAPI 3.1.0 types │   │ FromType(reflect.Type)       │
│  + codecs   │   │ fully-qualified, hoisted     │
└───────┬───────────────┘   └─────────────────────────────┘
        │
┌───────▼─────────────────────────────────────────────────┐
│         internal/discovery + internal/cli               │
│  1. go/packages: find *spec.AsyncAPI vars across the    │
│     module's packages (static, no execution)            │
│  2. Generate a harness that imports catalog packages    │
│     and prints them as YAML (runs init only)            │
│  3. Merge catalogs       │
│  4. Emit YAML (generate) or diff (check)                │
└─────────────────────────────────────────────────────────┘
```

### Key Design Decisions

1. **Hybrid approach** — schemas derive from real structs via reflection (no
   duplication); topology is declared once in a typed, compiler-checked catalog
   (no magic-string comments).

2. **Fully-qualified schema names** — a hoisted schema is keyed by the type's
   fully-qualified name with the import path sanitized into a components key:
   every character the specification's key pattern rejects becomes `_`, so
   `example.com/orders/orders.OrderPlaced` is keyed
   `example.com_orders_orders.OrderPlaced` (`schema.Name`, `schema.ComponentKey`).
   The pattern admits no `/`, and a key that misses it is not one a components
   map may carry. `$ref` carries the key verbatim.

3. **Optional by default** — a field is required only when tagged
   `asyncapi:"required"`. Field descriptions are read from the field's doc
   comment by the discovery pass, not from the tag. Presence is not nullability:
   a nilable position — pointer, slice, map, interface, `chan`, `func` — derives
   `oneOf: [<schema>, {type: "null"}]`, because `encoding/json` emits `null` for
   a nil value and accepts it on unmarshal. `omitempty` does not enter into it
   (it governs only what asyncgo writes), a tag keyword is applied to the payload
   branch so `enum=` cannot exclude `null`, and `components.schemas` entries stay
   non-nullable so `*T` and `T` share one component — see
   [ADR 0015](docs/adr/0015-nilable-null-derivation.md).

4. **Always hoist** — named struct types go into `components.schemas` and are
   referenced via `$ref`; only anonymous inline types are inlined. Messages are
   hoisted the same way into `components.messages`: a channel's `messages` entry
   is a `$ref` to the hoisted message, keyed by the authored name or, when
   `MessageOf` leaves it unset, by the components key of the payload type's name.
   Operations and replies still point at `#/channels/<id>/messages/<key>` —
   the specification requires their `messages` to be a subset of the messages
   defined in the referenced channel, not of `components.messages`.

5. **Static discovery + harness materialization** — catalogs are located
   statically via `go/packages`; their values are materialized by running a
   generated harness (which executes only the catalog packages' `init`, never
   `main`). This avoids executing user code while still giving `schema/` a real
   `reflect.Type`. The harness is written to a transient `_asyncgo-harness-*`
   directory inside the catalog's own directory; the leading underscore is
   load-bearing, because the static pass matches packages with `./...` and the go
   tool ignores directories starting with `_`. Without it a concurrent discovery
   run can enumerate a harness that is being removed and fail with
   `error(s) loading packages`.

6. **One documented internal→root edge** — `internal/discovery` imports the root
   package for exactly one symbol: `reflect.TypeFor[asyncgo.SpecResult]()`, which
   is how a catalog variable is recognised. It is deliberate rather than a layer
   leak: a `SpecResult` living in `spec/` with a root alias would make catalog
   recognition depend on an alias staying in step with the DSL's real return type.
   Keep the edge, keep it here, and keep it the only one.

7. **Scope is the module, not the import graph** — every package under `./...` is
   scanned, minus package `main` itself (a program cannot be imported by the
   harness). A catalog does **not** have to be imported by a `main` package: the
   document describes the module, and narrowing on the import graph meant that
   adding a `cmd/` directory could silently delete catalogs from the artifact.
   When a `main` package exists but imports no catalog, `Build` warns and
   generates anyway. A module with several catalogs merges them all by default,
   and a key two catalogs both define is reported as a collision (first catalog
   wins). Pointing `-o` at a directory writes one document per catalog instead,
   each with its own `info` — see docs/adr/0011.

## Public API

| Area | Symbols |
| ---- | ------- |
| DSL | `asyncgo.Spec`, `SpecResult.Named`, `Info`, `DefaultContentType`, `Servers`, `Server`, `SecuritySchemes`, `SecurityScheme`, `Replies`, `Reply`, `ReplyAddresses`, `ReplyAddress`, `OperationTraits`, `OperationTrait`, `MessageTraits`, `MessageTrait`, `CorrelationIDs`, `CorrelationID`, `Channels`, `Channel`, `Operation`, `MessageOf`, `MessageFrom`, `Schemas`, `Schema`, one typed binding helper per protocol (20) plus `Binding` |
| Spec model | `spec.AsyncAPI`, `Info`, `Server`, `SecurityScheme`, `OAuthFlows`, `OAuthFlow`, `Channel`, `Parameter`, `Operation`, `OperationTrait`, `OperationReply`, `OperationReplyAddress`, `Message`, `MessageTrait`, `CorrelationID`, `Schema`, `MultiFormat`, `Components`, `*Bindings`, protocol binding structs |
| Schema | `schema.FromType(reflect.Type, defs)`, `schema.Name`, `schema.Ref` |
| CLI | `asyncgo generate [dir] [-o output|dir/] [--format yaml|json] [--config path]`, `asyncgo check [dir] [-o output|dir/] [--format yaml|json] [--config path] [--diff]` |

## Directory Structure

```
asyncgo/
├── AGENT.md                    # This file — project plan & conventions
├── README.md                   # User-facing docs
├── go.mod / go.sum
├── go.work                     # multi-module workspace (root + test/data/* + test/integration + tools)
├── cliff.toml                  # changelog rules: conventional commits → release notes
├── .github/workflows/          # CI (test.yaml) + release (release.yml) + site (docs.yml)├── site/                       # MkDocs Material project site, published to GitHub Pages
├── spec/                       # Typed AsyncAPI 3.1.0 object model + codecs
├── schema/                     # struct → JSON Schema (the "data contract" half)
├── cmd/asyncgo/                # thin main: build metadata + cli.Execute
├── docs/                       # development process (see "Development Workflow")
│   ├── adr/                    #   Architecture Decision Records (MADR format)
│   ├── designdoc/              #   design docs (proposal → review → ADR)
│   └── templates/              #   adr/design-doc templates
├── internal/cli/               # Cobra command tree: generate | check | version
├── internal/docdiff/           # value diff behind `check --diff` (not public API)
├── internal/discovery/         # catalog discovery + materialization (not public API)
├── test/data/                  # discovery test fixtures (simple, allof, oneof, anyof, provider, security, parameters, reply, traits, multiformat, derived, bindings, bindings-unlisted, bytes, mappings, nullable — each its own Go module)
└── test/integration/           # end-to-end test (own Go module): golden comparison + AsyncAPI CLI validation
```

The root package (top-level `.go` files) is the fluent DSL. See
[Public API](#public-api) for the symbols each area exposes.

## Development Workflow

Major features and significant changes follow a documented design process. The
process exists to give the repo a durable, in-repo memory of *why* decisions
were made, and is defined in two canonical files:

- **[docs/designdoc/README.md](docs/designdoc/README.md)** — design docs. A
  major feature is proposed *before* it is built from
  `docs/templates/design-doc-template.md`, then reviewed and accepted.
- **[docs/adr/README.md](docs/adr/README.md)** — Architecture Decision Records
  (MADR format). Accepted decisions are distilled into a numbered
  `docs/adr/NNNN-kebab-case-title.md`.

When a change warrants it, the workflow is:

1. **Propose** — copy `docs/templates/design-doc-template.md` into
   `docs/designdoc/`, fill it in with `Status: Proposed`.
2. **Review & accept** — discuss and revise, then flip the design doc to
   `Status: Accepted`.
3. **Record** — distill the accepted decisions into a new ADR under
   `docs/adr/` (from `docs/templates/adr-template.md`), linking back to the
   design doc.
4. **Implement** — build the change with the design doc and ADR as the
   contract.

This process applies to major features and big changes. Small, routine changes
(e.g. bug fixes, minor refactors) don't require a design doc or ADR — use
judgment, and refer to the canonical files above when unsure.

### Keep the site in sync with the public API

The project site at https://rubenribgarcia.github.io/asyncgo/ (sources in
`site/content/`, built by `.github/workflows/docs.yml`) *is* public
interface documentation. Whenever the public interface changes — exported
symbols in the root `asyncgo` package or in `spec/`, CLI commands and flags, or
the generated AsyncAPI output — check the site and bring it up to date in the
same change:

- Update the affected pages: `getting-started.md`, `concepts.md`, `schema.md`,
  `custom-types.md`, `bindings.md`, `features.md`, `cli.md`, and the
  `reference/index.md` symbol index.
- A new page must also be added to `nav:` in `site/mkdocs.yml`;
  `mkdocs build --strict` fails on a page missing from the nav.
- ADRs and design docs need no site edit: `site/hooks/assemble.py` copies
  `docs/` into the Project section on every build.
- Verify with `make site-build` (one build of your checkout, exactly what a pull
  request runs) and `make site-versions` (the full published tree — every stable
  tag in its own directory, plus `latest/` and `dev/`).

The site is versioned, so "update the site" means two things at once:

- `latest/` and `dev/` are rebuilt on every push to master, and a release
  rebuilds everything so the new tag gets its own directory. Nothing is written
  to an old version's directory from master: those pages come from the tag that
  released them.
- Because old content is built by today's `mkdocs.yml`, `nav:` and hooks, a page
  added to the nav *now* must not be one that a previously tagged release does
  not have — that version's `--strict` build would fail. Content differences are
  expected; nav references to pages a tag never had are not.

A merged public-API change with stale site pages is an incomplete change.

## Release

Releases follow [semantic versioning](https://semver.org/). A release is one
`workflow_dispatch` run of `.github/workflows/release.yml`:

1. Actions → **Release** → *Run workflow*, with `version: X.Y.Z` (no leading
   `v`). Dispatch `dry_run: true` first when the notes matter — it validates and
   renders the changelog without tagging anything.
2. The workflow refuses to run unless `HEAD` is `origin/master` and the newest
   `Test & Coverage` run succeeded for exactly that commit.
3. It renders the release notes with [git-cliff](https://git-cliff.org) from
   `cliff.toml`, creates the annotated tag `vX.Y.Z`, and publishes the GitHub
   release with those notes as its body.
4. It then dispatches the docs workflow, so the site's Changelog page
   (`site/hooks/changelog.py`) renders the new release.

There are no build artifacts. GitHub attaches the source archives to the tag,
and the CLI is installed with
`go install github.com/RubenRibGarcia/asyncgo/cmd/asyncgo@vX.Y.Z`. That install
reports the module version, because the toolchain records it; `devel` only comes
from a `go build` in a working tree. The version is the git tag — never stored in
source.

GitHub Releases is the changelog's single source of truth, so a commit that ships
a user-visible change must be `feat:`, `fix:`, `perf:`, `refactor:`, `revert:`
or `chore:` — `chore:` under **Maintenance**, for dependency bumps and repo
config. `docs:`, `test:`, `ci:`, `build:` and `style:` never reach a release, and
any other type is dropped by the catch-all parser rather than surfacing under a
generated heading. Correct published notes with
`gh release edit vX.Y.Z --notes-file <file>`; there is no second changelog file
in the repository to keep in step.

Preview what a release would say before dispatching:

```bash
make release-notes VERSION=0.1.0
```

## Conventions

- **Go version**: 1.26+
- **Dependencies**: `github.com/goccy/go-yaml` for YAML,
  `github.com/stretchr/testify` for test assertions,
  `golang.org/x/tools/go/packages` for discovery, `github.com/spf13/cobra`
  for the CLI command tree, standard library for JSON. `test/integration` is its
  own module and owns `github.com/testcontainers/testcontainers-go`, used to run
  the AsyncAPI CLI in a container, so the library's `go.mod` stays free of
  test-only dependencies. Avoid heavy frameworks in the library itself — the
  CLI uses Cobra (see docs/adr/0003). No code generation — the DSL and model are
  hand-written.
- **Testing**: `make test` must pass. The `test/integration` test is end-to-end
  and asserts three independent things for each `test/data/` fixture (`simple`,
  `allof`, `oneof`, `anyof`, `provider`, `security`, `parameters`, `reply`,
  `traits`, `multiformat`, `derived`, `bindings`, `bindings-unlisted`, `bytes`,
  `mappings`, `nullable`):

  1. **Golden** — the generator output reproduces the committed `asyncapi.yaml`
     exactly.
  2. **Codec equivalence** — the JSON encoding denotes the same document as the
     committed YAML. The comparison canonicalizes both sides through
     `encoding/json`, because comparing the decoded documents directly is a
     false negative: decoding YAML yields `uint64(3)` where decoding JSON yields
     `float64(3)` for the same any-valued binding number.
  3. **Spec validity** — the freshly generated document is accepted by the real
     `asyncapi validate` from the AsyncAPI CLI, run in a container — for the YAML
     *and* the JSON encoding, since the CLI picks its parser from the extension.

  All three matter: the golden check cannot see a document that is regenerated
  *wrongly*, since it would match a wrongly committed artifact, whereas the CLI
  check validates the document against the specification itself; and the codec
  check is the only one that would catch YAML and JSON drifting apart. This makes
  Docker a hard requirement of `make test` — the test fails rather than skips
  without a daemon. The image is pinned (`asyncapi/cli:6.1.0`) so a new CLI
  release cannot break the build without a deliberate version bump.

  A container that runs to completion must be checked for its exit code
  explicitly: `wait.ForExit()` only waits for the container to stop and ignores
  the status, so an invalid document would otherwise pass silently. Assert on
  `container.State(ctx).ExitCode` and surface the CLI's own diagnostics.

  Because the test is its own module, it is invisible to a root-level `./...` —
  a directory pattern does not cross workspace modules, and a bare
  `golangci-lint run` stops at the root module the same way. `make test`,
  `make pipeline-test` and `make lint` therefore all pass
  `./... ./test/integration/...`. Any new workspace module has to be added to
  those patterns explicitly.

  **Table-driven tests** — when a single test function covers multiple cases,
  use a table-driven test with `t.Run` subtests:

  ```go
  tt := []struct {
      name string
      in   any
      want string
  }{
      {name: "should_return_string_for_string", in: "x", want: "string"},
  }
  for _, tc := range tt {
      t.Run(tc.name, func(t *testing.T) {
          // ...
      })
  }
  ```

  **Subtest names** — use `snake_case` and start with `should_`:
  - `should_return_X` for success paths
  - `should_return_error` / `should_return_nil` for error and boundary cases

  `test/integration` is the one exception: its subtests are named after the
  fixture under test (`simple`, `allof`, …), because the fixture — not the
  assertion — is what distinguishes them.

  **Assertions** — use `testify/assert` and `testify/require` for all
  assertions. Never call `t.Error`/`t.Errorf`/`t.Fatal`/`t.Fatalf` directly.

  - `assert.*` for soft failures (continue on failure)
  - `require.*` for hard failures (stop immediately)

  ```go
  doc, err := buildDocument()
  require.NoError(t, err)
  require.NotNil(t, doc)

  assert.Equal(t, "kafka", server.Protocol)
  assert.Equal(t, 3, len(channels))
  assert.Contains(t, channels, "order-placed")
  assert.Len(t, schemas, 5)
  assert.Empty(t, tags)
  assert.Error(t, err)
  ```

- **Lint & format**: `make lint` must pass. It runs `golangci-lint` (pinned in the
  `tools` module and invoked via `go tool golangci-lint`), executing both
  `golangci-lint run` (linter) and `golangci-lint fmt` (formatter).
- **Error handling**: wrap errors with context using `fmt.Errorf("...: %w", err)`.
- **Naming**:
  - Files: `snake_case.go`
  - Packages: single word, lowercase
  - Types: PascalCase
  - Receiver: single letter (e.g. `func (c *channel) apply(b *builder)`)
- **No panics in library code**: all errors are returned. The generated harness
  is the one exception — it may `panic` on unrecoverable write errors since it
  has no caller to return to.
- **Module layout**: the root package is the public DSL (`asyncgo`); `spec` and
  `schema` are public subpackages; `internal/discovery`, `internal/cli`, and
  `cmd/asyncgo` are not part of the public API. `test/data/*` are separate
  modules joined via `go.work`, holding discovery test fixtures;
  `test/integration` is a separate module too, holding the end-to-end test and
  its testcontainers dependency.

  That module's path is `github.com/RubenRibGarcia/asyncgo/test/integration` —
  nested under the root module deliberately. Go resolves the internal rule on
  import path, not on module boundaries, so a module under this prefix may still
  import `asyncgo/internal/...`; a module named anything else could not, and the
  test would have to reach the generator some other way. It consumes the library
  source through a `replace` directive (`=> ../..`) rather than a published
  version, so it always tests the working tree.

## Commit Conventions

All commits must follow the
[Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) spec.

### Format

```
<type>(<scope>): <description>

[optional body]

[optional footer(s)]
```

### Types

| Type       | When to use                                                   |
| ---------- | ------------------------------------------------------------- |
| `feat`     | New feature or public API                                      |
| `fix`      | Bug fix                                                       |
| `docs`     | Documentation only (README, AGENT.md, godoc comments)         |
| `style`    | Formatting, gofmt — no logic change                           |
| `refactor` | Code restructuring without changing behavior                  |
| `test`     | Adding or updating tests (no production code change)          |
| `chore`    | Maintenance: deps updates, `.gitignore`, tooling config       |
| `ci`       | CI/CD pipeline changes                                        |
| `perf`     | Performance improvement                                       |
| `revert`   | Revert a previous commit                                      |

### Scopes (project-specific)

| Scope      | Applies to                                                |
| ---------- | --------------------------------------------------------- |
| `spec`     | `spec/` — object model, codecs, bindings                |
| `schema`   | `schema/` — struct → JSON Schema reflection               |
| `dsl`      | root package — fluent DSL (one file per builder, plus `doc.go` and `validation.go`) |
| `cmd`      | `cmd/asyncgo/` CLI                                        |
| `internal` | `internal/discovery/`, `internal/cli/`                    |
| `test`     | `test/data/` fixtures and `test/integration/` tests       |
| `docs`     | Project-level docs (README, AGENT.md, docs/)              |
| `site`     | `site/` — MkDocs project site (mkdocs.yml, content/)       |
| `deps`     | Dependency changes (`go.mod`, `go.sum`)                   |

### Examples

```
feat(dsl): add NATS and MQTT binding helpers
fix(spec): preserve integer bindings through materialization
refactor(internal): extract catalog materialization into discovery
test(schema): add table-driven tests for scalar derivation
chore(deps): switch yaml.v3 to goccy/go-yaml
docs: document schema derivation rules in README
```

### Breaking changes

Append `!` after the type/scope or add a `BREAKING CHANGE:` footer:

```
feat(dsl)!: remove deprecated MessageOf alias

BREAKING CHANGE: MessageOf now requires an explicit name argument.
```
