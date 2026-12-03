# Axiomatic Design and Hexagonal Architecture example

This reference application combines Axiomatic Design (`Independence` and
`Information` axioms), Hexagonal Architecture (`service` ports and `Layer`
adapters), scoped resource management (`using ... finally`), and structured
concurrency (`map(..., { concurrency: "unbounded" })` + `forkScoped`).

Files in this directory:

- [domain.eff](domain.eff): pure domain types with `where` design-range
  predicates (`Sku`, `Cents`, `Qty`, `QuoteId`), `LineItem`, `Quote`, typed
  errors, and pure `calcSubtotal`.
- [ports.eff](ports.eff): hexagonal ports (`InventoryPort`, `QuoteRepoPort`,
  `AuditPort`, `DbPool`) with `idempotent` replayability contracts.
- [storage.eff](storage.eff): scoped `DbPool` adapter (`using ... finally`),
  checked `layer(QuoteRepoPort, { ... })` implementation, and vertical
  `wireQuoteRepo` composition.
- [quote.eff](quote.eff): decoupled quote creation workflow (`map` concurrency,
  thunkless `retry`, `forkScoped`, and contextual 1-arg `schemaDecode`).
- [main.ts](main.ts): runnable Effect 4 host entry point exercising happy path
  retry + connection release, sibling interruption, schema rejection, and an
  in-memory double.
- [effektive.json](effektive.json): module import boundaries and `architecture`
  rules (`pure`, `forbidServices`, `allowServices`, `forbidScope`).
- [deno.json](deno.json): pinned Effect 4.1.2 imports and strict TypeScript
  checking options.

Download these files together. Use the `effektive-lang` CLI to verify the
axioms and design matrix, build the modules, and run `main.ts`:

```sh
deno task effektive check . --matrix
deno task effektive build . --tsc
deno check --config deno.json main.ts
deno run --config deno.json main.ts
```

Notice what the compiler proves statically before any code runs:

- `domain.eff` satisfies `"pure": true` (`calcSubtotal` emits plain sync JS).
- `quote.eff` cannot bypass ports to touch `storage` or `DbPool` (`module/005`,
  `requirement-contract/002`, `requirement-contract/004`).
- `retry` accepts idempotent `QuoteRepoPort.save` and rejects non-idempotent
  `InventoryPort.reserve` (`requirement-contract/003`).
- `QuoteRepoFromPool` verifies its `idempotent` `save` method against `DbPool.acquire`.
- `effektive check . --matrix` confirms the checked-contract FR x DP matrix is
  `decoupled`.
