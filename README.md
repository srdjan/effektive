# Effektive

Effektive is a friendly programming language that transpiles to [Effect-TS](https://effect.website), version 4. Inspired by https://forma-lang.com/effect. Each function contract names its result, its expected failures, and the services that it uses. The transpiler turns that contract into an `Effect.Effect<A, E, R>` type.

The transpiler targets selected `effect` core modules, including `Effect`, `Context`, `Layer`, `Option`, `Schema`, `Stream`, `Sink`, and `Schedule`. It also uses selected ecosystem modules through typed host adapters:

- `effect/http`, `FileSystem`, and the `@effect/platform-node`, `@effect/platform-bun`, and `@effect/platform-browser` runtimes
- `effect/sql` and the `@effect/sql-*` drivers, such as `@effect/sql-pg`
- `@effect/opentelemetry` for traces, metrics, and logs

Core 1 is specified in design draft 0.95 (with typed IR version 17). The effektive-lang repository implements the documented core 1 subset, including four-channel Schema composition, effectful optional-field getters and defaults, guarded required-encoded to optional-decoded fields, ordered general unions, `schemaNullable` wire codecs, default encoding strategies, missing-or-null defaults, encoded-value defaults, type-side construction, constructor metadata with separate make inputs, propagation through optional adapters and guarded recursive Schemas, guarded recursive data records, separate recursive decoded and encoded representations, constructor defaults on field descriptors with preserved presence flags, explicit retained, target-selected or reset defaults through adapter order, guarded recursive fields through wire-default and optional-bridge adapters, replayability modifiers (`readonly`/`idempotent`), reserved `Scope` in `with` and requirement clauses, `architecture` module boundaries (including `writtenContracts`, `forbidClock`, `forbidRandom`, `forbidDeclassify`, `forbidRedundantGuards`, `forbidUnknownInput`, `forbidSchemaDecode`, and `checkedExports`), opt-in `nominalBrands` TypeScript phantom branding, `effektive check --matrix` and `--audit-host`, `effektive interface` / `diff` SemVer contract classification, `effektive test` deterministic `TestClock` / `Random` / `Arbitrary` replay suites, Documented Defaults (unified `map`, auto-scoped `using`, thunkless control forms, direct `{ ... }` record arrow bodies, omitted-`else` void guards, explicit Schema runners, and N-ary `mergeLayers`), sound `dataOnly` structural `===`/`!==`, compile-time refinement proofs (stacked refinements, `declaration/023` satisfiability, custom violation messages, generalized monotone arithmetic, synchronous `parse`, `filterMap`, proof-carrying `first`/`last`/`reduce1`/`get`, `tryInt`, finite `number` (`Schema.Finite`) and exact binary64 float predicates, non-zero `/` proofs, tag/boolean-coupled `where` predicates, and proved `SafeInt` arithmetic and rounding `$int` elision), static `secret`/`declassify` information-flow non-interference (backed by Effect 4 `Redacted`), and statically verified `lifecycle` state machines with zero runtime code. The [Core 1 showcase](public/index.html#core1-showcase) pairs scoped concurrency, scheduled streams, and Schema field-presence source with Effect-TS translations; its [full Effektive source](public/effektive-examples/core1.eff) passes the compiler and strict emitted TypeScript check. The repository tracks the remaining parity gaps. Ecosystem packages require typed host adapters. The Effect-TS examples are manually written and pass strict TypeScript checks against Effect 4.1.2.

The accepted [application acceptance rule](public/effektive-spec.html#application-acceptance) bounds further additions. A service workflow, a scheduled worker, and a stream processor must compile with precise contracts and pass failure, cancellation, and cleanup checks.

The [scheduled worker](public/effektive-examples/scheduled-worker/README.md) now passes with existing source forms and ten compiled runtime checks. The [service workflow](public/effektive-examples/service-workflow/README.md) also passes with an atomic SQL adapter and fifteen compiled runtime checks. The [stream processor](public/effektive-examples/stream-processor/README.md) also passes with ordered concurrent mapping, backpressure, selective fallback and thirteen runtime cases.

The [Axiomatic Design + Hexagonal Architecture example](public/effektive-examples/axiomatic-hexagonal/README.md) demonstrates pure design-range `where` domain types ([domain.eff](public/effektive-examples/axiomatic-hexagonal/domain.eff)), `idempotent` service ports ([ports.eff](public/effektive-examples/axiomatic-hexagonal/ports.eff)), scoped `DbPool` and `Layer` composition ([storage.eff](public/effektive-examples/axiomatic-hexagonal/storage.eff)), decoupled workflow orchestration ([quote.eff](public/effektive-examples/axiomatic-hexagonal/quote.eff)), `effektive.json` architecture boundary checks, and `effektive check --matrix`.

All three application gates are complete. The accepted stopping rule selects no further automatic API additions; release acceptance remains separate work. Item 9 remains deferred. The [remaining and deferred gaps](public/effektive-spec.html#remaining-gaps) distinguish API boundaries, runtime limits and separate release acceptance.

[Compiler release 0.11.1](public/effektive-spec.html#compiler-reset) preserves the type definitions of retained program revisions across later edits. It also rejects unsafe playground build paths inside the compiler repository. These fixes preserve source forms and IR version 7. Compiler release 0.12.0 also adds no source form and keeps IR version 7. A Schema now keeps a sealed make input, and the validator accepts what the checker accepts in three more cases. Compiler release 0.12.1 repairs three defects. Release 0.12.2 removes the builtins that no application used, and moves the IR to version 8. Release 0.12.3 adds the command `effektive check --fix`, which adds the missing `fails` and `uses` entries to exported functions.

## This repository

This repository contains the Effektive mini book, the language specification, and their source files. The site files are in `public/`.

## Serve the site

To preview the site locally, run `deno task dev` and open `http://localhost:8787`.

## Check the site

Each Effektive example on the pages has an Effect-TS tab. Run `deno task typecheck` to check every Effect-TS translation against Effect 4.1.2 under strict settings. The check fails when an Effektive example has no Effect-TS tab. Run `deno task test` to test the server in `main.ts`.

## Publish a CSS or JavaScript change

The `deno task stamp` task copies the `version` from `deno.json` into the `site.css` and `site.js` links of the pages. The server caches these assets for one hour, so a new version gives returning readers new asset URLs. To publish a CSS or JavaScript change at once, increase the version in `deno.json` and then run `deno task stamp`. `deno task test` fails when a page link does not match `deno.json`.

The pre-commit hook in `.githooks/` runs `deno task stamp` when a commit changes the version, and stages the pages. Each clone activates the hooks once with `git config core.hooksPath .githooks`.

## Update the playground

The files in `public/playground/` are the build output of the playground in the effektive-lang repository. Do not edit them here. To update them, keep that repository beside this one as `../effektive-lang` and run `deno task playground`. The task replaces the directory.

## Deploy to Deno Deploy

The `deploy` section of `deno.json` sets the runtime: a dynamic app with `main.ts` as the entrypoint. Deno Deploy uses this section on every deploy.

To create the application, run this command in the repository root. Replace `<org>` with your Deno Deploy organization.

```sh
deno deploy create --org <org> --app effektive --source local --runtime-mode dynamic --entrypoint main.ts --region global
```

To deploy a new version, run `deno deploy --prod` in the repository root.
