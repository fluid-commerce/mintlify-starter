# Guide truth gate — claims registry + mechanical checker

Phase 3.5 of the trustworthy-API-docs bet (Linear CURRENT-2587). Task guides
(`api/guides/*.mdx`) assert facts about the API. The OpenAPI spec
(`api-reference/storefront-v2026-04.yaml`) is synced hourly from the backend, so a
spec change can silently contradict a published guide — the original drift problem,
one level up. This mechanism makes guide claims **inspectable** (a committed
registry), **mechanically enforceable** (a deterministic checker in CI), and
**semantically verified** (a one-off adversarial pass at authoring time).

## The pieces

| Piece | File | When it runs |
| ----- | ---- | ------------ |
| Claims registry | `eval/guide-claims.json` | Committed; updated whenever a guide changes |
| Mechanical checker | `eval/check-guide-claims.mjs` | CI: every PR/push (`validate.yml`) and every OpenAPI sync (`sync-generated-api-references.yml`) |
| Adversarial semantic verification | procedure below; run record posted on the phase's Linear issue | One-off at guide authoring/major-edit time (LLM; never in CI) |
| Reverse omission sweep | procedure below; durable decisions recorded in this doc | One-off at guide authoring/major-edit time |

Run records (verdict tables, transcripts) are **not** stored in the repo — they go on
the phase's Linear issue. Only *durable decisions* (accepted omissions, low-confidence
claims, known upstream gaps) live here, in the sections at the end of this doc.

## Claims registry — `eval/guide-claims.json`

Every factual statement in every covered guide is decomposed into **atomic, typed
claims**. Extraction is **blind**: the extractor reads only the guides, never the
spec, so the registry records what the guides *say*, not what the spec would make
convenient. Anchors into the spec (paths, methods, param names, field paths) are
derived from the guide text itself.

### Top-level shape

```jsonc
{
  "version": 1,
  "spec": "api-reference/storefront-v2026-04.yaml",  // default spec (see guideSpecs)
  "extraction": {
    "method": "blind — guides only, no spec access",
    "date": "YYYY-MM-DD"
  },
  "guides": ["api/guides/<file>.mdx", ...],
  "guideSpecs": {                                     // optional: per-guide spec overrides
    "api/guides/webhooks.mdx": "api-reference/webhooks-v0.yaml"
  },
  "claims": [ /* Claim objects, see below */ ]
}
```

**Specs are resolved per guide.** `spec` is the default every guide's mechanical
claims validate against. `guideSpecs` (optional) overrides it for individual guides:
a guide listed there validates against its own spec — the webhooks guide against
`api-reference/webhooks-v0.yaml`, while the storefront pilot guides stay on the
default. Guides not listed use `spec`. The checker loads each referenced spec once
(cached) and validates every claim against its guide's resolved spec in a single run,
so one registry spans multiple published surfaces. When `guideSpecs` is absent the
behavior is exactly the single-spec case. The `--spec` CLI flag overrides the
*default*; per-guide overrides in `guideSpecs` still apply on top of it.

### Claim object

```jsonc
{
  "id": "find-create-001",        // stable: <guide-prefix>-<zero-padded seq>
  "guide": "api/guides/find-and-create-categories-and-collections.mdx",
  "line": 22,                      // 1-based line the claim text starts on
  "quote": "returns a page of **live** categories only",
                                   // exact substring of the guide file (whitespace-
                                   // normalized match); keeps registry in sync with edits
  "type": "endpoint | auth | parameter | request-field | response-field | status-code | example | behavior | negative",
  "check": "mechanical | semantic",
  "claim": "One-sentence restatement of the asserted fact",
  "anchor": { /* type-specific, see below */ },
  "payload": { /* type=example only: the full JSON request body from the guide */ }
}
```

Guide prefixes: `find-create`, `rename-publish`, `country`, `hierarchy` (new guides
add their own).

### Anchor fields by type

All anchors that reference an operation carry `path` (templated, e.g.
`/api/v202604/company/categories/{id}`) and `method` (lowercase).

| type | anchor fields | mechanical meaning |
| ---- | ------------- | ------------------ |
| `endpoint` | `path`, `method`, `absent?` | Operation exists in the spec (or must NOT exist when `absent: true`) |
| `auth` | `path`, `method`, `auth: "none"\|"bearer"` | `none` → op has no security requirement (or empty); `bearer` → op requires a bearer/http scheme. Scope names (e.g. `storefront.update`) are **semantic** unless the spec models them |
| `parameter` | `path`, `method`, `param`, `in: "query"\|"path"`, `enum?`, `enum_exact?: bool`, `required?`, `absent?`, `default?`, `maximum?` | Param with that name+location exists on the op (path-level params included). `enum` asserts values (subset unless `enum_exact`); `default`/`maximum` compare against the param schema; `absent: true` asserts the op does NOT accept it |
| `request-field` | `path`, `method`, `field` (dot path from body root, e.g. `category.title`), `required?`, `required_exact?: [names]`, `type?`, `enum?`, `nullable?`, `absent?`, `one_of_title?` | Field exists in the JSON request-body schema (or explicitly selected top-level `oneOf` branch). `required_exact` (on a field pointing at an object) asserts the object's full `required` list. `absent: true` asserts the schema has no such field |
| `response-field` | `path`, `method`, `status` (e.g. `"200"`), `field` (dot path; `[]` for array items, e.g. `categories[].slug`), `absent?` | Field exists (or not) in the JSON response schema for that status |
| `status-code` | `path`, `method`, `status`, `absent?` | The response code is documented on the op. The *condition* under which it fires is a separate `behavior` claim |
| `example` | `path`, `method`, `allow_unknown?: bool` | `payload` validates against the op's request-body schema: types, `required`, `enum`, `nullable`; properties not present in the schema **fail** (phantom-field trap) unless the schema allows additional properties or `allow_unknown: true` |
| `behavior` | `path?`, `method?`, `topic` (short slug) | Semantic only — verified adversarially, skipped by the mechanical checker |
| `negative` | same as `behavior` | Semantic negative ("no scheduled unpublish exists"). Mechanical negatives (a param/field/endpoint that must not exist) instead use their structural type with `absent: true` |

Rules of thumb for `check`:

- **mechanical** — anything the spec YAML can settle deterministically: existence of
  ops/params/fields/codes, enums, required lists, types, defaults, maxima, example
  payload validity, absence of any of those.
- **semantic** — runtime behavior, cross-field semantics, filtering/visibility rules,
  slug lifecycle, timing ("resolves at read time"), and anything settled by spec
  *description prose* rather than schema structure.

## Mechanical checker — `eval/check-guide-claims.mjs`

Deterministic Node script, **no LLM**, no repo dependencies (YAML parsing via a
pinned `npx` one-shot). Exits `0` only when every check passes.

```bash
node eval/check-guide-claims.mjs                 # spec + claims from repo defaults
node eval/check-guide-claims.mjs --spec path/to/spec.yaml --claims path/to/claims.json
node eval/check-guide-claims.mjs --self-test     # embedded fixtures prove each failure class is caught
node eval/check-guide-claims.mjs --coverage-only # just the coverage lint (no spec needed)
```

What it validates:

1. **Registry hygiene** — required fields present, types/anchors well-formed, ids unique.
2. **Quote presence** — every claim's `quote` still appears in its guide file
   (whitespace-normalized). A guide edit that removes or rewords a claimed sentence
   fails CI until the registry is updated. Applies to semantic claims too.
3. **Mechanical claims** — validated against the spec per the table above, with
   internal `$ref` resolution and path-level parameter merging.
4. **Example payloads** — structural validation against the request-body schema
   (`type`, `required`, `enum`, `nullable`, arrays, nested objects; unknown
   properties fail unless allowed). Unsupported schema keywords produce a warning,
   never a silent pass.
5. **Coverage lint** — the reverse direction (see below): guide prose that names
   an API fact must have a covering claim.

Failure output names the claim id, guide file:line, and the reason, so the fix
(guide, registry, or spec) is obvious.

### Coverage lint

Quote presence binds *existing claims → guide text*. It cannot catch the reverse:
new guide prose that asserts an API fact **without** a claim. The coverage lint
closes that gap. It reads each guide in the registry's `guides` array directly and
fails when an API-shaped token has no covering claim, so a guide edit that adds an
endpoint, param, field, or status code can't ship without a registry entry.

**Tokens enforced** (per guide):

- **Endpoint paths** — any `/api/v202604/...` occurrence (trailing punctuation
  stripped; `{id}`/`{slug}` templates and concrete segments match interchangeably).
- **Query params** — backticked `filter[...]` / `page[...]`, plus backticked
  `sort`, `lang`, `q`.
- **snake_case identifiers** — backticked `^[a-z][a-z0-9_]*$` tokens that contain an
  underscore (`country_isos`, `publish_at`, …). Plain backticked words without an
  underscore (`title`, `slug`, `category`) are **not** enforced — too noisy.
- **Status codes** — backticked `200` `201` `202` `401` `403` `404` `422`.

**Coverage rule** — a token in guide *G* is covered when any claim with
`guide === G` (guide-scoped on purpose) either:

- names it in its anchor (`anchor.path` template-matches a path; `anchor.param`
  equals a param; any dot-segment of `anchor.field` equals a snake_case token;
  `anchor.status` equals a code), **or**
- contains it in the claim's `quote` (whole-token, whitespace-normalized), **or**
- owns the guide line it sits on — a line inside a claim's quote span, or inside a
  fenced code block that contains any claim's quote (a request/response example
  block's incidental sibling keys are not separate assertions).

**Skips**: YAML frontmatter; `import` / JSX-tag lines; anything an ignore comment
suppresses (below).

**Escape hatches** (MDX comments):

- `{/* truth-gate: ignore-next-line */}` — suppresses enforcement for the next line.
- `{/* truth-gate: ignore: <token> */}` — suppresses one token for the whole file.

**Honest limit**: the lint only sees *tokens*. Token-less behavioral prose ("resolves
at read time", "PATCH semantics") carries no enforceable token and still relies on
the authoring-time adversarial semantic pass — the lint does not claim to cover it.

## CI wiring

- **`validate.yml`** — on every PR and push to `main`, runs `mint validate`, the
  checker self-test, the eval-harness unit tests, and the checker itself
  (`node eval/check-guide-claims.mjs`). A PR that edits a guide without updating the
  registry (or vice versa) fails here — this is the hard gate for human-authored
  changes.
  It then runs `node eval/check-broken-links.mjs`, the pinned mint CLI's
  `broken-links` check with redirects, anchors and snippets. It fails on any broken
  internal link or redirect destination. Links into generated TypeDoc pages are
  exempt, because production serves them but the CLI does not build them, and only
  for symbols present in `sdk-artifacts/typedoc/`. A last, non-gating step reports
  broken external links (`--external`); it needs the network, and the CLI counts a
  timeout as broken too. The weekly `external-links.yml` run is the alert for those.
- **`sync-generated-api-references.yml`** — hourly, **manifest-driven** and
  **flow-and-flag** for OpenAPI changes. `.github/synced-api-references.json` is the
  control surface for OpenAPI and TypeDoc references (each entry is pulled from its
  mirror into its repo path). Reference truth then flows to the docs/MCP
  unconditionally — **additions and removals both publish** on the sync,
  because the reference pages are *auto-generated* from the spec (docs.json points a
  navigation group at the spec with no explicit page list).
  - **Hard gate — `mint validate` (quarantine).** A broken spec would break the
    auto-generated build, so `mint validate` still gates. On failure the invalid
    spec is parked on the `reference-sync-blocked` branch behind a PR and the run exits
    non-zero; `main` and the hosted docs stay on the last-good spec. That PR is now
    strictly about build validation — guide-claim conflicts are no longer a reason
    for it.
  - **Flow.** Once the spec validates, it is committed and pushed to `main`
    **unconditionally**, whatever the claims outcome — the docs never fall behind
    the backend.
  - **Flag.** The checker then runs against the just-pushed spec as a *non-gating*
    step (the sync run itself exits `0`). On a conflict it opens — or comments on
    the existing open — a single labeled issue (`guide-spec-conflict`) carrying the
    failing `[FAIL]` lines. The spec is **not** rolled back.

  The sync pushes with `GITHUB_TOKEN`, and GitHub does not start workflows for those
  pushes, so `validate.yml` does **not** run on a synced commit. A conflict therefore
  shows up as the issue above and as a red `validate.yml` on the next human PR or
  merge. A generated-page rename that breaks a hand-written link (the drop-zones
  summary rename of 2026-08-03 did) is caught on the sync itself: after the push, the
  run checks internal links (`node eval/check-broken-links.mjs`) as another
  non-gating step and, on a failure, opens or comments on a single labeled issue
  (`broken-docs-link`) carrying the `FAIL` lines. `validate.yml` stays red on `main`
  until a PR fixes the link or adds a redirect. The next sync whose link check passes
  closes the issue; the check runs only when a sync changes something, so the PR that
  fixes the links can close it sooner. The run also runs `validate.yml`'s eval harness
  unit tests (`node --test` in `eval/`) the same way, with the `eval-tests-failing`
  label. They read `docs.json`, so a synced `admin-v2025-06`, `members-v2025-06` or
  `public-v2025-06` operation fails them until a PR adds its page to the hosted
  checker's page map. The sync can't do that itself: the map is keyed by the page
  slug Mintlify publishes, which exists only after the deploy.
- **`external-links.yml`** — weekly (Mondays) and on demand. Runs
  `node eval/check-broken-links.mjs --external` twice, 15 minutes apart, and keeps only
  the external links broken on both passes, because the CLI also counts a timeout or
  network error as broken. While any stay broken it opens, or comments on, a single
  labeled issue (`broken-external-link`); the first clean week closes it. The PR-time
  `--external` step in `validate.yml` stays report-only.

### Future: replacing the cron with Mintlify-native sync

Mintlify can consume an OpenAPI spec directly by URL and re-deploy on demand via its
trigger-deployment API (called from the backend's publish CI — the fluid repo's
`docs.yml`, right after the GCS upload). That would eliminate this cron and the
up-to-an-hour sync lag. We deliberately don't use it yet: a remote spec never lands
as a commit, so there is no diff to review, no hook to run the claims checker, no
`mint validate` gate, and no quarantine for a broken spec — every safety property
above lives in the committed mirror. Revisit when either (a) Mintlify adds a
pre-deploy validation hook, or (b) the claims check + validate move upstream into
the fluid repo's `docs.yml` so they gate the GCS upload itself. If lag alone becomes
the pain point, the cheaper fix is a `repository_dispatch` from `docs.yml` that
triggers this workflow immediately after upload — push-based freshness, all gates
intact.

Progress on (b): fluid#19972 adds an upstream `mint validate` gate to the GCS
upload itself — the fluid repo's `docs.yml` clones this repo, overlays each spec
listed in `.github/synced-api-references.json`, and runs `mint validate` before `rsync`ing
to the mirror. Once that merges, a build-breaking spec should never reach the
mirror, and this workflow's validate quarantine becomes rare defense-in-depth
(it still guards docs.json edits and any other writer of the bucket). The claims
check stays downstream **by design**: backend PRs must not fail on docs prose —
guide conflicts are this repo's to reconcile, via flow-and-flag.

### Resolving a conflict

1. Open the `guide-spec-conflict` issue — it names each failing claim (`claim-id`,
   `guide:line`, reason) from the checker output.
2. Decide which side is right:
   - **Spec change is correct** → update the guide prose and the affected claims in
     `eval/guide-claims.json` (quotes, lines, anchors) in a PR.
   - **Spec change is an upstream mistake** → correct it in the backend; the next
     hourly sync republishes the fixed spec and heals `main`.
3. Merge the fix. `validate.yml` goes green on `main`; close the issue.

## Adversarial semantic verification (one-off, never in CI)

At authoring time (and after major guide edits), every `check: "semantic"` claim is
verified against the spec by refutation-prompted review:

1. Two independent verifiers each receive the claims and the spec, prompted to
   **refute** each claim from the spec text (not to confirm it). Verdicts:
   `CONFIRMED` (spec text supports it), `REFUTED` (spec contradicts it),
   `UNSUPPORTED` (spec is silent — the guide asserts something unverifiable).
2. Disagreements and flagged-subtle claims get a third targeted vote; majority
   holds, with citations required.
3. Guides (or the registry) are fixed until **zero REFUTED / UNSUPPORTED** remain.
4. Verdicts + citations are posted on the phase's Linear issue; claims that survive
   on a split vote get an entry under *Low-confidence claims* below.

## Reverse omission sweep (one-off, never in CI)

Claims verification catches what guides *say*; the sweep catches what they *hide*.
A spec-only reviewer (no guide access) lists reader-trapping facts per guide topic —
422 conditions, limits, lifecycle edge cases, param gotchas. The list is then
diffed against the guides; every finding is either fixed in the guide or explicitly
accepted — accepted findings are recorded (with rationale) under *Accepted omissions*
below so they are not re-litigated on the next sweep.

## Adopting the mechanism for new guides (Phases 5–9)

1. Author the guide as usual.
2. **Blind-extract** claims (no spec access; read only the new guide + this doc) and
   append them to `eval/guide-claims.json` with a new guide prefix; add the guide to
   the `guides` array.
3. Run `node eval/check-guide-claims.mjs` — fix guide or registry until green.
   Mechanical failures at this point are usually real guide errors: the whole point.
4. Run the adversarial semantic pass + omission sweep on the new guide; fix until
   zero REFUTED/UNSUPPORTED; post the run record on the phase's Linear issue and add
   any durable decisions to the sections below.
5. Commit guide + registry together. CI keeps them honest from then on.

Editing an existing guide: update the affected claims (quotes/lines/anchors) in the
same PR; the quote-presence check fails until you do. Semantic re-verification is
only needed when behavioral statements changed.

## Multi-spec guides (Phase 9 — `headless-commerce`)

`api/guides/headless-commerce.mdx` walks a flow that legitimately spans three
published surfaces: product listing (`storefront-v2026-04`), the cart→order
lifecycle (`checkout-v2026-04`), and card tokenization/3DS + wallets
(`payments-v2026-04`). At Phase 9 the mechanical checker resolved **one** spec per
guide, so the guide was gated against `checkout-v2026-04` alone and **all** its
mechanical claims anchored there. The storefront and payments touchpoints were
expressed as prose **cross-links** to their reference groups, deliberately
token-light so the coverage lint stayed satisfied against the checkout spec. The
array support below replaced that workaround; see the 2026-10-21 note for the
guide's current mapping.

**`guideSpecs` arrays (2026-10-07).** A `guideSpecs` value may now be an array of
specs. Each claim validates against the first listed spec whose `paths` defines its
`anchor.path`, else the first spec listed, so a path no listed spec defines still
fails. `guides/checkout-forms.mdx` maps to checkout, forms and settings, and
`setup/open-a-country.mdx` to settings and forms. The self-test covers both the
match and the fallback.

**`headless-commerce` moved to an array (2026-10-21, ENG-2401).** The guide's
"Place a test order" section gives the card steps as worked requests, so it now
maps to checkout, `payments-v2026-04` (set the cart payment method) and
`admin-v2025-06` (`tokenize_card`), and those claims anchor mechanically. The
rest of the guide is unchanged: product listing and the wallet flows are still
prose cross-links. `tokenize_card`'s spec lists `bearer_auth` while its own
description and the controller take no authentication, so the guide's "needs no
Bearer token" is a semantic claim (`headless-063`), not a mechanical `auth` one.

## Accepted omissions (deliberate — do not re-litigate without cause)

Facts the omission sweep surfaced that the guides intentionally do **not** cover:

| Omitted fact | Rationale |
| ------------ | --------- |
| Metafields `id` in CollectionWrite but not CategoryWrite | **Confirmed intentional backend asymmetry (CURRENT-2657)** — category write params (`categories/{create,update}_params.rb`) omit `id`; collection params include `optional(:id)`, so per-metafield update/destroy is a collection-only capability. The reference now documents both surfaces; guides still don't teach per-item metafield updates. Not a modeling bug — structural symmetry deliberately not forced (would document a field the category API silently strips). |
| Past `publish_at` + `status: scheduled` resolving published immediately | Implied by the read-time resolution rule the guides already state. |
| ISO-code validation, cycle/self-parent protection, `source_type` enum-validation | Spec is silent — nothing assertable without inventing behavior. |
| Envelope details (`seo` always present, nullable `meta.request_id`, 202 envelope quirks) | Outside the four topics' task flows. |
| Webhook delivery retrigger + a delivery-event history list | `webhooks-v0` exposes no retrigger endpoint and no delivery-event list — only most-recent-per-resource inspection via `GET /api/company/webhooks/resources/{resource_name}`. The old guide/source documented both, but they contradict the published surface; documenting them would mislead readers and fail mechanical endpoint claims. Adding them would be a backend spec addition, out of Phase 8 scope. |
| The empty/no-events-yet `404` on `GET /api/company/webhooks/resources/{resource_name}` | The controller has a latent bug: with a valid resource but no delivered events yet it crashes rather than returning a clean empty body. The guide documents only the invalid/unregistered-resource `404` (`{message, status}`), which is well-defined. Revisit if the backend fixes the empty case. |
| Webhooks per-endpoint 4xx matrix (PUT/DELETE/show/schema codes), the callback + company-event 4xx codes, `http_method` enum/defaults, and `deprecated_resources` | Endpoint-level contract detail belongs to the auto-generated reference driven by the spec, not the task guide (AGENTS.md content boundary). The guide covers only the codes its task flows hinge on (create `201`/`422`, delete `200`, resource-events `404`). |
| Webhooks list pagination (offset `page`/`per_page`, `per_page` max 100) | The `webhooks-v0` list endpoints genuinely use offset pagination; the auto-generated reference reflects it, but hand-written prose must not use offset-pagination language (AGENTS.md). The guide omits list pagination entirely rather than introduce banned terms. |
| Headless (`headless-commerce`): the anonymous cart-token / magic-link customer auth path (`/carts/{cart_token}/auth/*`, the `jwt` from `verify_cart_magic_link`) | The guide documents the **server-side company-token model** — one bearer token drives the whole flow. The customer-facing anonymous auth path is a separate integration model, out of this guide's task scope. |
| Headless: per-endpoint create-cart error detail — explicit-`null` dry-validation `422`, `400` on missing/blank `fluid_shop`, `404` on an unresolvable `fluid_shop` subdomain | The guide uses the well-defined `country_code`→`422` example for its one validation callout ("for example …", not a universal claim); the full 400/404/422 matrix belongs to the auto-generated reference (AGENTS.md content boundary). See upstream gap #8 for the 400/422 asymmetry. |
| Headless: `410` second trigger (enrollment carts in an authorized-payment state); `update_cart_country` cascade (clears address/discounts/shipping); points / manual-discount / enrollment ops; `shipping_method_id: null` clears the selection | Outside the linear product→cart→order task flow the guide teaches; reference territory. |
| Regional languages (`regional-languages`): the shape of `errors` on the settings languages `404`/`422` as a mechanical response-field anchor | `settings-v0`'s `ErrorResponse.errors` is a free-form `ErrorBag`, so no spec field named `language` exists. The mechanical claims (`sf-regional-112`, `-114`) anchor on `errors`. That the `404` keys its message by `language`, that the already-on `422` is a plain list of messages, and the messages themselves are semantic facts checked against the Rails settings languages actions (2026-11-20; the base-first `422`s were removed when regional languages became independent of their base). |
| Product bundles (`api/guides/product-bundles`): the legacy product write that the Fluid admin bundle editor uses (`create_bundle_product` / `update_bundle_product` with `product_bundle_groups_attributes` and `bundle_config`) | It is a `/api/company/v1` surface and no published spec covers it. The guide documents the bundle endpoints that the synced `admin-v2025-06` spec covers, and names the one thing only the legacy write can do: setting mutually exclusive group pairs. |
| Product bundles: subscription pricing of a bundle line, points, enrollment-pack fields (`enrollment_fee`, `membership_*`, `additional_volume`), and the cart's skippable stock refusal (`skipped_items`) | Outside the guide's task flow (model a bundle, price it, sell it). The enrollment fields belong to enrollment packs; the rest is reference or checkout territory. |

## Low-confidence claims (survived on a split vote)

- **`has_children` semantics** (hierarchy-010/-027/-030): **RESOLVED — upgraded to
  confident (CURRENT-2657).** The residual doubt (does `has_children` count *non-live*
  children on the live-only public catalog?) is now settled against the backend, the
  authoritative source: `Api::V202604::Categories::Browser.ids_with_children`
  (`app/services/api/v202604/categories/browser.rb`) resolves the flag with
  `Category.where(ancestry: …)` and **no visibility filter** — unlike the catalog
  scope, it does not restrict to `live?`. So `has_children` counts child categories in
  **any** lifecycle state: a live parent whose only children are draft/scheduled/
  archived still reports `true`. The spec `has_children` description now states this
  counting semantic authoritatively, so the three claims are re-verified with
  independent (code) evidence rather than resting on the guide. Claims stay
  `check: semantic` (a counting rule is behavioral, not settleable from schema
  structure); anchors unchanged.

## Known upstream spec gaps (flagged to the backend contract owners)

1. `custom_slug` structurally present in public response schemas while prose says
   it's omitted from the public surface (shared-schema modeling).
   **Resolved (CURRENT-2657)** — the shared read schema was split per surface for all
   seven resources that carry `custom_slug` (Category, Post, Product, Collection, Medium,
   Page, Playlist): a public base carries every field except `custom_slug` and is closed
   with `unevaluatedProperties: false` (so a company-only field leaking onto the public
   surface now fails conformance), while an authenticated variant composes the base with
   `custom_slug` via `allOf` and backs the company read responses. Confirmed against the
   backend: `custom_slug` is the only field in each blueprint's `view :authenticated`
   block, and public controllers render the default view (no `custom_slug`).
2. `has_children` and `position` have no field descriptions.
   **Resolved (9.5a)** — field descriptions were added to both on the `Category`
   schema. **Counting semantic also confirmed (CURRENT-2657)**: the `has_children`
   description now authoritatively states it counts children in any lifecycle state,
   verified against `Categories::Browser.ids_with_children` — this re-verifies and
   upgrades hierarchy-010/-027/-030 (see Low-confidence claims above, now resolved).
3. `filter[status]` stored-vs-resolved matching undefined for past-due scheduled rows.
   **Resolved (CURRENT-2657)** — confirmed against `Categories::Browser#apply_status_filter`
   (`where(status:)`): `filter[status]` matches the **stored** status column. A past-due
   `scheduled` row renders as `status: published` but is matched by `filter[status]=scheduled`,
   not `=published`. The spec param descriptions now state this.
4. Delete behavior undocumented (child cascade; category soft- vs collection hard-delete).
   **Resolved (CURRENT-2657)** — confirmed against the models/controllers: BOTH category
   and collection are **hard** delete (neither includes `Discard`); deleting a category
   **cascade-destroys its descendant categories** (`has_ancestry` orphan_strategy
   `:destroy`, runtime-verified), while filed products/media/pages are foreign-key
   **nullified**; collections have no child hierarchy. The earlier "category soft- vs
   collection hard-delete" framing was inaccurate (`archived` is a lifecycle state, not a
   delete) and is corrected. The destroy op descriptions now document this.
5. Metafields write asymmetry (CollectionWrite models `id`; CategoryWrite doesn't).
   **Confirmed intentional (CURRENT-2657)** — verified as real backend behavior (category
   write params omit `id`; collection params include `optional(:id)`), not a modeling bug.
   Both `metafields_attributes` descriptions were sharpened to state it; structural
   symmetry was deliberately **not** forced (adding `id` to `CategoryWrite` would document
   a field the category API silently strips). See Accepted omissions above.
6. `sort=position` offered on collections, which expose no `position` field.
   **Resolved (CURRENT-2657)** — the shared `Sort` parameter (which offers `position`)
   was swapped for `SortNoPosition` on both collection index ops (`storefrontCollectionsIndex`,
   `companyCollectionsIndex`); collections no longer advertise a `position` sort key.
7. Webhook **delivery/callback** contract is unmodeled in `webhooks-v0` (a
   management-API spec — it covers subscription management, not the outbound
   callback). The signed delivery headers (`X-Fluid-Signature`, a hex HMAC-SHA256
   over `"{X-Fluid-Timestamp}.{raw_body}"` keyed with the webhook's `auth_token`;
   plus `X-Fluid-Token`/`AUTH_TOKEN` carrying the raw token, and `X-Fluid-Shop`),
   the 2xx-to-acknowledge expectation, and delivery idempotency are runtime
   behaviors with no schema representation. The webhooks guide documents them,
   verified against backend code (`webhook.rb#request_headers`, `webhook_caller.rb`),
   carried as `check: semantic` claims (`webhooks-036`, `-037`, `-038`, `-039`) since
   the mechanical checker cannot settle them from this spec. The delivery *envelope*
   shape, by contrast, IS modeled (the resource-events endpoint returns it), so
   envelope claims are mechanical. A future OpenAPI 3.1 `webhooks:` block could model
   the callback contract; until then this stays code-verified.
   (Supersedes the earlier `x-auth-token` framing, which was incorrect — no such
   header exists.)
8. **Checkout cart auth model is internally inconsistent and the `security:` blocks are
   stale vs. the controllers** (`checkout-v2026-04`). Ground truth (Rails controllers):
   - `commerce/checkout/v202604/base_controller.rb` is secure-by-default
     (`before_action :authenticate_customer!`). Cart controllers OPT OUT with
     `skip_before_action :authenticate_customer!` and authorize by the **cart token in the
     path** instead; an optional bearer (`current_jwt`) only enriches behavior (wallet
     resolution for isolated-payment-token companies).
   - `carts/carts_controller.rb:11` skips auth for all cart ops EXCEPT `sync` and
     `volume_rep` (`carts_controller.rb:13`), which genuinely require a bearer.
   - `carts/auth_controller.rb:8`, `carts/items_controller.rb:8`,
     `carts/discount_controller.rb:10` (except `create_manual`),
     `carts/discounts_controller.rb:8`, `carts/points_controller.rb:8`,
     `enrollments_controller.rb:9`, `orders_controller.rb:7`, `products_controller.rb:7`
     all `skip_before_action :authenticate_customer!`.
   So the cart-mutation ops (`add_cart_items`, `update_cart_item`, `delete_cart_item`,
   `apply_cart_discount`, `remove_cart_discount`, `update_cart`, `update_cart_language`,
   `update_cart_metadata`, `recalculate_cart`, `complete_cart`, `update_cart_country`,
   `update_cart_address`, `update_cart_shipping`, points ops) AND the four cart-auth ops
   (`get_cart_auth_me`, `send_cart_magic_link`, `verify_cart_magic_link`,
   `destroy_cart_auth`) are all PUBLIC — yet the spec annotates them
   `security: [{ bearer_auth: [] }]`. (Correction to the prior framing: the cart-auth ops
   are NOT `security: []`; they carry `bearer_auth`.) The `skip_before_action` opt-outs
   were never mirrored into the per-op swagger annotations, which still reflect the base
   controller's secure-by-default posture.
   **Recommended fix (contract owners):** model the public cart ops (mutation + auth) as
   `security: [{}, { bearer_auth: [] }]` — an OPTIONAL bearer that matches the controllers
   (public, cart-token scoped, bearer-enriched) — NOT `security: []`. This also keeps the
   truth-gate green: the mechanical `auth: bearer` claim `headless-005`
   (`POST …/carts/{cart_token}/items`) still passes because `requiresBearer` is satisfied
   by the `bearer_auth` alternative, whereas `[]` would fail it. `sync`/`volume_rep` stay
   `[{ bearer_auth: [] }]` (genuinely required); add a `401` to the ops that require auth.
   **9.5b — DONE (docs side):** operation DESCRIPTIONS now state the real (public,
   cart-token-scoped) contract, correcting the earlier PR-#20043 prose that echoed the
   stale bearer declaration (Greptile review, verified against the controllers above). The
   `security:` shape change is deferred to the contract owners per the recommendation.
9. **`query_product` uses a legacy 404 error envelope** (`checkout-v2026-04`). Its
   `404` returns `{ status: "fail", data: { error } }` while every other error
   (including `query_product`'s own `422`) uses `ErrorResponse`
   (`{ error_message, errors, meta }`). A uniform error parser breaks on
   product-not-found.
   **9.5b — DOCUMENTED.** `query_product`'s description now calls out that its `404`
   returns the legacy `{ status: "fail", data: { error } }` shape while its `422` and
   every other operation use the standard `ErrorResponse`. Structural fix (aligning
   the envelope) is a spec-behavior change, out of scope; still flagged upstream.
10. **`payment_uuid` provenance spans specs.** `complete_cart` consumes a
    `payment_uuid` query param, but the tokenize/authorize step and the
    `requires_3ds` branch that produce it live in `payments-v2026-04`, not
    `checkout-v2026-04`. The headless guide bridges the gap with a cross-link to the
    Cart payment reference; a reader working only from the checkout spec cannot find
    where `payment_uuid` comes from.
    **9.5b — DOCUMENTED on both surfaces.** In `payments-v2026-04`, the tokenize and
    verify (`requires_3ds`) operations and the PayPal-order `payment_uuid` response
    field now describe it as the server-produced Fluid payment reference carried into
    checkout. In `checkout-v2026-04`, `complete_cart` now states the `payment_uuid` it
    consumes is produced upstream by the Cart payment surface and cross-references it.
    (No `payment_uuid`-named field is invented on the card-flow response — none is
    modeled there; that opacity is the remaining upstream gap.)
11. **`fluid_shop` example format is inconsistent** across checkout ops (`acme`
    subdomain in `create_cart`/`send_magic_link` vs `acme.fluid.app` full host in
    `query_product`'s `metadata.fluid_shop`). The headless guide matches each op's
    own example rather than inventing a single convention.
    **9.5b — DOCUMENTED (per-op).** Each operation's `fluid_shop` is now described in
    its own terms — subdomain form in `create_cart`/`send_magic_link`, full-host form
    in `query_product`'s `metadata.fluid_shop` — rather than unifying the convention.
    Unifying is a spec-behavior change, out of scope; still flagged upstream.
12. **RESOLVED — `checkout-v2026-04` offset pagination is real, and the house rule was
    wrong.** Found by the first `check-hosted-docs.mjs` run (CURRENT-2711), then verified
    against the Rails implementation rather than the spec, which changed the conclusion
    twice and is worth recording as written.

    **Seven** operations are genuinely offset-paginated — `list_customer_addresses`,
    `list_customer_payment_methods`, `list_customer_points`, `list_reps`,
    `get_store_drop_zones`, `list_subscriptions`, `list_users` — each backed by a Kaminari
    `.page(...).per(...)` call, with a response shape matching
    `ControllerAction#pagination_meta`. There is **zero drift**: every one of the seven
    matches its spec exactly, and `fluid/docs/openapi/checkout-v2026-04.yaml` is
    byte-identical to the synced copy. It is a deliberate design choice, not an oversight:
    cursor support exists on the very base class these actions inherit
    (`ControllerAction#cursor_pagination_meta`) and was not used, and
    `payment_methods_action.rb` additionally declares
    `optional(:per_page).value(:integer, gt?: 0, lteq?: 100)`.

    **`list_customer_orders` is not one of them.** It is genuinely cursor-paginated
    (`Rotulus::Page…at!(params.dig(:page, :cursor))`) and its spec correctly declares
    `page[cursor]` / `page[limit]`. The earlier count of eight came from reading the spec's
    `per_page` occurrences without separating request parameters from response metadata:
    this endpoint's cursor response also emits `per_page`, `current_page`, and
    `total_pages`, and `current_page` is hardcoded to `1`. Never present those three as
    working offset controls on it.

    **Passing `page[cursor]` to one of the seven returns 422, not page 1.** An earlier note
    claimed silent first-page behaviour, and a first correction claimed a 500 from
    Kaminari; both were wrong. `ControllerAction` validates against `Pagination.schema`
    (`optional(:page).value(:integer, gt?: 0)`) before the action runs, so the cursor form
    fails the `int?` predicate and returns `errors: {page: ["must be an integer"]}`.
    Kaminari never receives it. The failure is loud and safe, and the comparison drawn to
    the `captureLead` silent-data-loss defect does not hold. Established by reading the
    dry-schema and dry-types sources and tracing the call path, not by executing a request;
    a request spec asserting 422 would settle it conclusively.

    **Resolution:** AGENTS.md now carries a second pagination exception naming the seven,
    and `check-hosted-docs.mjs` sanctions exactly those pages plus
    `customer-orders/list-customer-orders` (for its response metadata, not its request
    contract). Sanctioning is page-by-page rather than by tag, because `directory`,
    `store`, and `subscriptions` also contain operations that do not paginate this way and
    a tag-wide carve-out would forgive a real leak on a neighbouring page.

    The general lesson, since it cost two wrong answers: the spec describes the contract,
    but only the implementation settles behaviour, and a single layer read in isolation
    produces confident wrong conclusions. The Kaminari reasoning was correct about code
    that never executes.
13. **`webhooks-v0` doesn't enumerate subscribable events.** The spec describes
    registration, the envelope and the schema endpoints, but not which `resource` and
    `event` pairs exist. That's why the webhooks guide sends readers to
    `GET /api/company/webhooks/resources` rather than listing them. The order `edited`
    event (webhooks-050 to webhooks-054) is therefore registered as semantic claims,
    verified on 2026-09-30 against the backend and the synced commerce spec:
    `Webhook::TopicRegistry` lists `edited` among the order events; a webhook's
    `event_identifier` joins the resource and event with an underscore, giving
    `order_edited`; and the `commerce-v2026-04` description of
    `POST /api/v202604/orders/{order_id}/edits` says a successful edit fires the
    `order_edited` lifecycle event with the post-edit payload, while the dry-run preview
    does not. If `webhooks-v0` starts enumerating events, move these claims to
    mechanical anchors.
14. **`company-v0` leaves `providers.psps` items unmodelled on the payments status
    response.** `GET /api/companies/{id}/payments_status` models every field of a
    `providers.apms` item, including `onboarding_status`, but gives `providers.psps`
    items an empty schema, although its own example and the response share one provider
    shape. The payments onboarding guided setup's claim that card processors carry
    `onboarding_status` (payments-onboarding-013) is therefore semantic. Make it
    mechanical once the psps item schema is filled in. The onboarding form's own
    operations (onboarding info, legal entities, bank accounts, people, and document
    upload) aren't in any synced spec yet, so that guide sends readers to the CLI for
    them and asserts nothing about their contracts.
15. **`checkout-v2026-04` misnames the currency of `amount_in_base`.** Its order schema
    describes `amount_in_base` as the "Order total expressed in the company's base
    currency". It's in the platform base currency, US dollars, for every company: Rails
    sets `MoneyRails.default_currency` to `:usd`, and the `_in_base` columns divide the
    order amount by the order's `base_to_currency_rate`. `analytics-v0` gets this right
    ("the platform base currency") but doesn't name USD. The other specs that carry
    `_in_base` fields (`admin-v2025-06`, `company-v0`, `members-v2025-06`,
    `commerce-v2026-04`, `public-v2025-06`) leave them undescribed. `concepts/order-currency.mdx`
    follows the implementation, and carries a note about the wrong wording until the
    specs are corrected. When they are, drop that note.
16. **`POST /api/company/webhook_events/{id}/retrigger` is in no synced spec.** The
    route (`config/routes/storefront/api_integrations.rb`) and its controller action are
    live, and `company-v0` models only the list and show operations beside it. The
    webhooks guide documents the resend, so its claims (`webhooks-070` to `-073`, the last covering its permissions) are
    `check: semantic`, verified against the controller and `WebhookCaller.broadcast_event`.
    The guide's `guideSpecs` entry lists `webhooks-v0` and `company-v0`, so the list
    endpoint and its filters are mechanical. When the backend models retrigger, make
    `webhooks-070` an `endpoint` claim and link the guide to its generated page.

## Phase 9.5b — remaining-specs description enrichment (CURRENT-2635)

Applied the 9.5a description bar to the six remaining synced specs
(`.github/synced-api-references.json`, excluding storefront). Spec edits land in `fluid`
(`docs/openapi/*.yaml`); this repo records the durable decisions and the truth-gate
result. All changes were **additive** (descriptions + named examples only) — a
structural diff vs `master` confirmed identical paths, methods, security, status
codes, params, and request/response/component schemas on every spec, so Skooma
`:strict` and the mechanical claims are unaffected. The guide-claims gate was re-run
against the enriched specs: **PASS** (351 claims, 234 mechanical, 0 failures,
0 coverage failures), including the two registry-gated surfaces (`webhooks-v0`,
49 claims; `checkout-v2026-04`/headless, 44 claims).

Per-spec description coverage (before → after):

| Spec | operations | parameter defs | schema properties |
| ---- | ---------- | -------------- | ----------------- |
| `auth-v0` | 28/28 → 28/28 (100%) | 7/13 → 13/13 (100%) | 2/65 → 65/65 (100%) |
| `commerce-v2026-04` | 2/2 → 2/2 (100%) | 2/2 → 2/2 (100%) | 31/69 → 69/69 (100%) |
| `webhooks-v0` | 8/24 → 24/24 (100%) | 8/17 → 17/17 (100%) | 8/161 → 57/161 (35%) |
| `payment-v2026-04` | 2/15 → 15/15 (100%) | 12/12 → 12/12 (100%) | 55/155 → 101/155 (65%) |
| `payments-v2026-04` | 6/12 → 12/12 (100%) | 14/14 → 14/14 (100%) | 10/65 → 46/65 (71%) |
| `checkout-v2026-04` | 28/73 → 73/73 (100%) | 141/141 → 141/141 (100%) | 98/2437 → 220/2437 (9%) |

100% operation + parameter description coverage on every surface; property coverage
was prioritized on guide-explained and core integration fields (giant checkout
sub-trees intentionally not exhausted). Named request examples were added to the
guide-walked operations on each surface.

### New contract-owner questions from 9.5b

- **Gap #8 correction (above):** the four `checkout-v2026-04` cart-auth/magic-link ops
  declare `bearer_auth`, not `security: []` as the original gap #8 stated. Descriptions
  reflect the actual declared auth; whether those ops *should* be public is an
  unresolved spec-behavior question for contract owners.
- **`payment-processing.mdx` maps to a different surface.** The `guides/payment-processing.mdx`
  guide documents the Fluid Orchestration routing API (`/api/fluid_orchestration/...`,
  bearer-authed), **not** the `payment-v2026-04` gateway spec or the `payments-v2026-04`
  cart-payment spec. Enrichment of those two specs was therefore driven by the specs'
  own structure, the cart/checkout guides, and (for `commerce-v2026-04` totals) the
  backend recalculator — never by importing orchestration-guide facts. Worth confirming
  the intended guide↔surface mapping when guides are slimmed in 9.5e.

## Phase 9.6a — Redocly census dispositions (CURRENT-2708)

Census of the legacy Redocly corpus (`fluid/redoc/docs/`, 127 authored `.md` pages) against the
synced OpenAPI specs, deciding what earns migration into Mintlify. Redocly prose was treated as
evidence to investigate, not truth to copy. Only **settled, structural** outcomes are recorded here;
the per-claim adversarial verification queue (contradictions still to resolve) lives on the phase's
Linear issue, not in this doc.

### Corpus and disposition tally (settled)

127 pages, independently counted (`find … -name '*.md' | wc -l`): guides 33, themes 21, SDK 67
(cart 31 + components/events/settings 36), supporting 6.

| Disposition | Count | Meaning |
| ----------- | ----- | ------- |
| migrate | 10 | verified, unique, API surface synced |
| rewrite | 14 | valuable workflow, prose drifted / violated house rules |
| consolidate | 57 | merge into an existing Mintlify page |
| defer | 19 | owning API surface not synced yet |
| discard | 27 | false / obsolete / duplicate / out-of-scope |

The 57 `consolidate` pages fold overwhelmingly into `sdk/cart-api.mdx`, `sdk/components.mdx`,
`sdk/installation.mdx`, and the theme root-configuration / developer-guide pages; the 10 `migrate`
pages are the confirmed unaudited theme gaps (image-transformations, media-tag,
linked-css-variable-presets, supported-paths, schema-components, blocks-and-components,
affiliate-hydration, cart-feedback, github-integration) plus `sdk/files-sdk`.

### Unsynced-surface deferral map (structural — verified by grep-absence in `api-reference/*.yaml`)

Synced set = `storefront-v2026-04`, `checkout-v2026-04`, `payment-v2026-04`, `payments-v2026-04`,
`commerce-v2026-04`, `auth-v0`, `webhooks-v0`. Each surface below is absent from that set and
gates the listed content until it is synced:

| Unsynced surface | Endpoints (as seen in source) | Gated content |
| ---------------- | ----------------------------- | ------------- |
| **fairshare-public-v2025-06** | `/api/public/v2025-06/*` (**commerce/carts + carts/{t}/items, items/{id}/subscribe, items/{id}/variant, enroll, enrollment, enrollment_packs/{slug}**, affiliates/lookup, events/leads/capture, events/checkout/started, events/media/video_analytics, events/pages\|urls/visit, media/{slug}, playlists/{slug}, session, browser/fingerprint) plus `/api/v202506/carts/*` gateway callbacks | the ENTIRE REST backing of the `@fluid-app` FairShare SDK — **cart mutations included**, so effectively **all ~57 SDK pages** (rows #58–#121 less the purely client-side ones), not a subset. Owning spec `public-v2025-06.yaml` is live/current but unsynced |
| **integrations-v0 (Droplets)** | `/api/droplets*`, `/api/droplet_installations*` (+`/exchange`) | droplet-subscription-webhook, google-analytics-droplet, drop-zone-external-usage, mobile-app/use-cases; extras of creating-droplets |
| **~~CRM / rep-v0 (`crm/v202506`)~~ — NOT A SURFACE** | `/api/company\|user/crm/v202506/{activities,catch_ups,contacts,events,notes,tasks}` — **in no spec and no Rails route**; `catch_ups` really live at `/api/catch_ups` | custom-catch-ups-guide + the mobile-app CRM pages. **Not sync-unblockable** — see the structural fact below; re-classify toward discard / rewrite-from-routes |
| **themes-admin API** | `/api/application_themes*`, `/api/application_theme_templates*` | themes/api-reference; admin-API dump inside themes/themes.md |
| **root-themes / marketplace API** | `/api/root_themes*` | theme-marketplace |
| **DAM API (dam-v0)** | `/api/dam/assets`, `/api/dam/assets/{code}/variants`, `/api/dam/query` | dam-upload-endpoints; DAM-picker SDK backend |
| **Global Embeds** | `/api/global_embeds` CRUD | google-analytics-droplet |
| **Drop zones** | drop-zone config/placement API | drop-zone-external-usage |
| **Mobile Widgets + users v2025-06** | `/api/company/mobile_widgets`, `/api/v2025-06/users/{token}` | mobile-widget-implementation |
| **mobile-playlists** | (thin; SDK-doc pointer) | mobile-app/playlists |
| **Web Builder component API** | undefined ("TBD" in source) | adding-components-for-web-builder |
| **tokens-v2025-06** | `/api/v2025-06/{partner_tokens,tokens/public\|partner}` | authentication guide's token-mgmt **contract** claims (expected gap — house rules allow `/api/v2025-06/tokens/*`). Dashboard-flow guidance for public tokens is carved out — see the ENG-15 section |
| **fluid_orchestration** | `/api/fluid_orchestration/*` | payment-processing guide (see 9.5b note) |
| **legacy carts / catalog / admin** | `/api/carts` (carts-v0), `company/v1`, `catalog-v1`, `admin-v0`, `/v1/...` | build-shopping-cart, headless-commerce, targeted-marketing — all discarded (superseded by synced-spec rewrites); do not resync |

### Newly confirmed structural facts

- **The FairShare SDK's REST surface is entirely unsynced — including cart mutations.** Verified
  against `origin/main` SDK source (`packages/api-client/src/generated/routes/**`): **every** REST
  call the `@fluid-app` SDK makes is `/api/public/v2025-06/*` (30 paths) or `/api/v202506/carts/*`
  (13 gateway-callback paths), and `grep -r '2026-04' packages/` returns **nothing** — the SDK has
  **zero** v2026-04 references. Cart mutations are **not** an exception: they target
  `/api/public/v2025-06/commerce/carts/*`. So the unsynced surface gates the REST-backed claims of
  effectively **all ~57 FairShare SDK pages**, not a handful. The owning spec
  (`public-v2025-06.yaml`, 67 paths, regenerated 2026-07-23) is live and current — materially unlike
  `company/v1` — but is not in `.github/synced-api-references.json`. No `public-v2026-04` successor exists or
  is in flight.
- **`checkout-v2026-04` is the surface for a *direct REST* cart integration, not for the SDK.** Its
  path form `/api/checkout/v2026-04/carts/{cart_token}/...` is legitimately different from the
  storefront/company `/api/v202604/<resource>` house-rule form; both are valid per their own specs,
  and prose should link to the generated reference rather than hand-type a path so the form is not
  mistaken for a banned version. This is what `api/guides/headless-commerce.mdx` and
  `guides/build-shopping-cart.mdx` correctly document. Consequence: **two full cart lifecycles ship
  in parallel** (`public-v2025-06`, 30 paths, what the SDK calls; `checkout-v2026-04`, 58 paths, what
  a direct integrator calls). Publishing both without explicit framing would be actively confusing.
  (Complements gap #8, which covers the checkout cart auth model.)
- **Four already-published SDK facts diverge from verified SDK truth** — re-verified against
  `origin/main` **and** the live production CDN bundle after an initial pass against a stale checkout
  produced one false negative (see the caveat below). All four are confirmed wrong on the published
  pages; corrections tracked on CURRENT-2708:
  - `captureLead` payload is `{message?, contact:{name?,email?,phone?}}`, **not**
    `{first_name,…}`. Severity is **data loss, not cosmetic**: the server ignores the unknown keys,
    so following the published shape silently drops all contact data. No field union is enforced.
  - The media widget attribute is `playlist-id`/`media-id`. `library-id` has **no alias and is
    silently ignored**. The registered tag is `<fluid-media-widget>`, not `<fluid-media>`.
  - `trackFairshareEvent` takes `{eventName, data}` and returns `void` (do not await). The valid
    `eventName` set is exactly **`"CHECKOUT_STARTED"`**; `{event, properties}` is a silent no-op.
  - Lead-capture `contact-method` is `"email" | "phone"` (default `"email"`) — the published
    `email|phone|both` third value does not exist.
  Root cause is upstream: the SDK's own `packages/web-widgets/README.md` still documents the wrong
  `captureLead` and `trackFairshareEvent` shapes on `origin/main`, so fixing Mintlify alone will let
  this regress. Filed against `fluid-commerce/fluid-npm`.
- **Verification caveat (method, not content).** The local `fluid-fairshare` checkout was 24 commits
  behind `origin/main` during the 9.6a census, which produced a false "0 hits — doc ahead of code"
  finding for the cart-feedback / cart-operation-events surface. That API is in fact **live in
  production** (verified in the CDN bundle) and needs only one corrected default: the button-loading
  spinner has been **on by default** since `web-widgets` 0.16.0, making `data-fluid-button-loading`
  a kill switch (`!== "false"`), not an enable switch. Every SDK finding was subsequently re-run
  against `origin/main`; cart-feedback was the only false negative. **Verify SDK claims against
  `origin/main` or the shipped bundle, never a local working tree.**
- **`crm/v202506` does not exist.** The seven mobile-app CRM pages were deferred on a "CRM/rep-v0"
  surface that is in **no OpenAPI document and no Rails route** (`grep 'crm' config/routes/` yields
  only the `draw` line; `catch_ups` actually live at `/api/catch_ups`). Syncing `rep-v0` would not
  unblock them — it documents a different unversioned shape. Those rows are not sync-unblockable and
  should be re-classified toward discard / rewrite-from-routes pending a product owner confirming
  whether a rep CRM API is public at all.
- **No real changelog/release-notes source exists.** The only changelog in the corpus is fictional
  Redocly starter-template content ("Warp API"); a genuine release-notes page is net-new content, not
  a migration.

## Phase 9.6b — claim verification and contract corrections (CURRENT-2709)

The 60-claim queue from Phase 9.6a has a complete disposition. Detailed run evidence belongs on
CURRENT-2709; this section records only decisions that later migration phases must preserve.

| Verdict | Claims | Meaning |
| ------- | -----: | ------- |
| supported | 21 | The claim may advance with its verified scope intact. |
| corrected | 27 | Only the corrected form may advance. |
| deferred | 9 | Publication waits on a named contract, owner, or follow-up phase. |
| discarded | 3 | The claim is false, fictional, or unsuitable for technical documentation. |

Six deferred claims (`#6`, `#7`, `#16`, `#17`, `#26`, `#27`) are deliberately owned by
CURRENT-2724. The other deferred claims are locale fallback behavior (`#39`), the
`getAuthenticatedUser()` return contract (`#41`), and current legal entity/address text (`#57`).

### Corrected published contracts

- The four published FairShare corrections from 9.6a are now applied to `sdk/components.mdx` and
  `sdk/cart-api.mdx`: the nested `captureLead` contact payload, `playlist-id`/`media-id`, the
  `{eventName, data}` event shape, and the two-value lead-capture `contact-method`.
- FairShare registers four web components, including `<fluid-banner-widget>`. Generated widget
  manifests are authoritative for tag and prop discovery; the production entry script is only a
  loader and is not sufficient evidence for that inventory.
- `getAuthenticatedUser()` currently stores an object but reads it through the string storage API.
  Do not publish either an object-return or serialized-return contract until the SDK implementation
  and type contract agree.
- `checkout-v2026-04` cart access is cart-token scoped. Of its 25 cart operations, 22 are public and
  three require a Bearer token: sync, volume-rep assignment, and manual discount creation. The
  source contract normalizes the cart path parameter to `{cart_token}` without changing operation
  IDs.
- The checkout Add Items operation is a batch mutation, not an unconditional
  `{variant_id, quantity}` pair. It also accepts `cart_item_id` with `quantity: 0` to remove a
  specific line. Removing an already-absent item from an existing cart is idempotent and returns the
  current cart with `200`.

### Migration decisions

- Keep the direct `checkout-v2026-04` lifecycle distinct from the FairShare
  `public-v2025-06` lifecycle. `bundleSelections` is sent as `bundle_selections`; nested
  `bundled_items` are a different level of that payload.
- `refreshCart()` clears local cart state after a `410`; `setCartToken()` rejects a completed token
  without clearing it. Do not generalize either behavior to every cart method.
- Theme schema and variable references must be rebuilt from runtime variable builders and Drops.
  Do not migrate the legacy JSON catalogs or unsupported selector types. The storefront cart route
  is `/cart`, not `/:credit/cart`.
- Affiliate lookup is a wrapped `POST` response, not a plain-object `GET`. Droplet exchange
  responses are nested under `droplet_installation` and `credentials`. Publish either only after
  its owning unsynced contract is adopted.
- Both subscription surfaces are real. The legacy unversioned surface and
  `checkout-v2026-04` have different authentication and pagination contracts; handwritten prose
  must not import the legacy surface's offset terminology.
- The webhook inventory guide is discarded: neither `inventory.updated` nor
  `/webhooks/subscriptions` exists. The legacy changelog and unverified marketing promises are also
  discarded.
- DAM upload limits are 200 MB for images and 2 GB for videos. Token, Droplet, DAM, orchestration,
  and mobile-widget claims remain publication-gated on their unsynced owning contracts.

## Phase 9.6c — verified Redocly workflow migration (CURRENT-2710)

Phase 9.6c migrates only claims that survived the 9.6b verification pass and do not depend on an
unsynced API surface. The migration adds client-side FairShare workflows and theme-authoring
workflows; it does not add endpoint contracts to hand-written prose. The API guide claims registry
therefore remains unchanged.

### Migrated and consolidated workflows

- Affiliate hydration, GitHub integration, linked CSS-variable presets, root-theme configuration,
  and supported storefront paths have dedicated theme pages. Affiliate hydration omits the
  nonexistent `rescanForSentinels()` API, and the canonical cart route remains `/cart`.
- The CLI guide includes the verified theme-skill installation workflow.
- FairShare media events and client-side CTA configuration have a dedicated SDK page. Cart operation
  events, custom checkout handlers, initialization boundaries, reset behavior, session errors, and
  event flushing are consolidated into the existing SDK pages.
- Existing theme and SDK overview pages link to the migrated workflows. Legacy Redocly URLs are not
  carried into the new pages; redirect continuity belongs to Phase 9.6e.

| Redocly source group | Mintlify disposition |
| -------------------- | --------------------- |
| `themes/affiliate-hydration.md` + SDK affiliate-hydration page | Consolidated into `themes/affiliate-hydration.mdx` |
| Base, Fluid, and Vox theme-configuration pages | Consolidated into `themes/root-theme-configuration.mdx`; volatile per-theme token catalogs discarded |
| GitHub integration, linked CSS presets, supported paths | Migrated to dedicated `themes/*.mdx` pages |
| Theme CLI | Consolidated into `themes/cli.mdx` |
| Theme authoring guides | Existing overview/developer/page-editor pages retain parity; custom layouts and corrected History review/compare/publish workflows added |
| SDK media/playlist event and CTA pages | Consolidated into `sdk/media.mdx` |
| SDK cart-operation, cart adoption, refresh, variant, enrollment, and checkout-handler pages | Consolidated into `sdk/cart-api.mdx` at SDK altitude |
| SDK initialization, reset, session, and flush pages | Consolidated into installation/components pages |
| Theme reusable option groups | Assigned to CURRENT-2724 schema-components coverage |

### Publication boundaries

- The eight fast-path corrections assigned to CURRENT-2724 remain outside this phase:
  blocks/components, theme variables, image transformations, media tags, cart feedback, product
  bundles, schema components, and bundled `addCartItems()` fields.
- FairShare REST workflows remain gated on adoption of `public-v2025-06`. Client SDK prose must not
  imply that those methods use the direct `checkout-v2026-04` lifecycle.
- The custom catch-ups guide remains gated on syncing its owning `company-v0` contract. Do not add a
  `GET /{id}` workflow: neither the source spec nor the controller implements a show operation.
- Other census entries tied to unsynced Droplet, DAM, theme-admin, mobile-widget, orchestration, and
  token surfaces retain their Phase 9.6a deferrals. Discarded CRM, inventory, changelog, and
  marketing pages do not regain eligibility through this migration.

## Phase 9.6c.1 — consumer-blocked theme and SDK fast path (CURRENT-2724)

CURRENT-2724 publishes eight narrowly scoped theme and SDK corrections without adopting the
unsynced FairShare REST surface. The following bundle decisions are durable:

- The synced storefront Product show response exposes bundle data as the top-level
  `product.bundle_groups[]` field. The legacy `product.product_bundle_groups[]` shape is absent.
  The new product-bundles guide is registered against `storefront-v2026-04`, with that field shape
  and its workflow-critical group fields mechanically gated.
- Product-bundles legitimately touches two synced contracts. Storefront supplies the bundle
  definition; checkout consumes the selection. Because the claims checker resolves one spec per
  guide, storefront facts remain mechanical and checkout facts are explicit semantic cross-spec
  claims verified against `checkout-v2026-04`. This follows the existing narrow multi-spec pattern
  and avoids a checker redesign for one guide.
- Checkout Add Items accepts `bundled_items[]` on a parent item. Each child requires `variant_id`
  and `quantity`, and can carry `product_bundle_group_id`, `subscription`, and
  `subscription_plan_id`. `mutually_exclusive_groups_selected` is absent from the synced checkout
  request schema and is deliberately omitted from the guide and SDK examples.
- The FairShare SDK remains a separate cart lifecycle from direct checkout. Its runtime mapping
  preserves extra nested bundle-child fields, so JavaScript can send `product_bundle_group_id`.
  The public TypeScript bundled-item declaration currently lists `variant_id`, `quantity`,
  `display_to_customer`, `subscription`, and `subscription_plan_id` but can omit
  `product_bundle_group_id`; the docs call out the local type-extension workaround instead of
  claiming complete type support.
- The omission sweep accepted exhaustive bundle pricing, inventory, country, and administrative
  configuration as reference territory. The guide keeps only the render → select → submit workflow
  and links to generated endpoint references for the full contracts.

## Phase 9.6d — migration closure reconciliation (CURRENT-2711)

Closure gate for the Redocly migration: every authored page reconciled to a final outcome, and every
migrate / rewrite / consolidate outcome checked against a page that actually exists in the published
nav. The full 127-row ledger is a run record and lives on CURRENT-2711; only the settled outcomes are
recorded here.

### Corrected disposition tally (supersedes the Phase 9.6a tally)

The 9.6a tally above was never re-rolled-up after later phases changed individual dispositions. These
are the final counts; 11 of the 127 rows changed.

| Disposition | 9.6a | Final | Meaning |
| ----------- | ---- | ----- | ------- |
| migrate | 10 | **12** | verified, unique, API surface synced |
| rewrite | 14 | **13** | valuable workflow, prose drifted / violated house rules |
| consolidate | 57 | **56** | merge into an existing Mintlify page |
| defer | 19 | **11** | owning API surface not synced yet |
| discard | 27 | **35** | false / obsolete / duplicate / out-of-scope |

The changed rows, with the phase whose evidence moved them:

- **The eight `mobile-app/*` CRM pages** (activities, catch-ups, contacts, events, notes, overview,
  tasks, use-cases) moved **defer → discard**. `crm/v202506` was never a surface, so these pages are
  not sync-unblockable: none of their 62 endpoint rows is correct as written, and the catch-up and
  user-scoped event writes they document have no route at all (9.6b/9.6c).
- **`guides/custom-catch-ups-guide.md`** moved **defer → migrate as current content** — its URLs,
  auth, and route are verbatim correct and owned by `company-v0` (9.6c). Publication stays gated on
  that sync, so it is the one eligible page with no published home (see the reconciliation gap
  below). Do not add a `GET /{id}` workflow: neither the spec nor the controller implements one.
- **`sdk/fairshare/cart/cart-operation-events.md`** moved **rewrite (hard blocker) → migrate**. The
  doc-ahead-of-code blocker was a false negative produced by a 24-commit-stale local
  `fluid-fairshare` checkout; the API is live in the shipped CDN bundle (9.6a corrections, 9.6b
  claim 21). This is the origin of the binding rule that SDK claims are verified against
  `origin/main` or the shipped bundle, never a local working tree.
- **`sdk/fairshare/components/getAuthenticatedUser.md`** moved **consolidate → defer**. Claim 41
  deferred its return contract (the SDK writes an object but reads through string storage), and the
  dependency is an upstream SDK/type fix rather than a spec sync.

Rows #60–#85 keep their dispositions but their spec attribution was wrong: those SDK pages were
mapped to `checkout-v2026-04`, a surface the SDK never calls. They belong to the unsynced
`fairshare-public-v2025-06` surface. The dispositions hold because 9.6c published them at SDK
altitude only — verified by grep-absence of `public/v2025-06`, `v202506`, and `crm/v202506` from
every published `.mdx`.

### Reconciliation result

81 rows are in scope (12 migrate + 13 rewrite + 56 consolidate). **80 of 81 targets are present**,
and navigation is whole: 41 `.mdx` files, all 41 in `docs.json`, no orphans and no nav entries
pointing at absent files. Deferred content is correctly absent — neither `lookupAffiliate` nor
`custom_catch_ups` appears in any published page.

The single gap is `guides/custom-catch-ups-guide.md`, which is a **deferred-unsynced exception, not
a coverage failure**: its disposition is migrate, but it stays unpublished until `company-v0` syncs.

### Accepted omissions (deliberate — do not re-litigate without cause)

- `themes/schema-components.md` (182 KB of source) ships as one page rather than the split that was
  originally sketched. Reusable option groups are covered; the exhaustive per-component reference is
  accepted reference territory, consistent with the 9.6c.1 omission sweep.

### The graded eval is retired; the hosted check is deterministic and key-free

`eval/run-eval.mjs` and its tests are deleted, replaced by `eval/check-hosted-docs.mjs`. The old
harness paid a model to answer each prompt from the docs and graded the answer, so both of its modes
required an `ANTHROPIC_API_KEY`. The replacement calls Mintlify's unauthenticated `/mcp`
`search_fluid` tool with each prompt's own text. Nothing in `eval/` calls a model or needs a
credential now.

The checker grades in **two separable stages**, and the separation is the load-bearing design
decision. `search_fluid` returns a truncated slice of each matching page, so asserting a full
contract against that slice measures snippet luck, not discoverability — and a failure could not be
read as either a ranking problem or a docs problem. So:

- **Stage 1 — retrieval:** does search return the page that documents the answer? For API prompts
  that page is resolved mechanically from `llms-full.txt` by matching the generated contract line
  `<method> <path>`, so no hand-maintained prompt-to-page mapping exists to drift. Workflow prompts
  declare `target_page` (a string, or an array where a workflow legitimately spans a guide plus the
  reference it points at) because a workflow is not one operation and nothing in the corpus identifies
  its owning page mechanically.
- **Stage 2 — contract:** fetch that page's full markdown (`<base>/<page>.md`, cache-busted the same
  way the llms files are) and check the contract there. A generated reference page inlines the
  operation's OpenAPI fragment, which is what makes this richer than prose matching.

What a green run now means:

- **Proven:** the answer is published, discoverable through the hosted agent surface, and correct in
  its contract detail — method, path, auth, query-parameter names, and request-body fields for API
  prompts; required and forbidden vocabulary for workflow prompts. Also per run: `llms.txt` and
  `llms-full.txt` are live and non-trivial, and no unsanctioned legacy marker appears in the corpus,
  in retrieved content, or on any fetched target page.
- **No longer proven:** that a model given those docs produces the correct answer. The ≥ 90% /
  zero-legacy acceptance metric described a model's answers and does not transfer; the checker
  requires everything to pass instead.
- **`auth` is checked, from the spec and never from prose.** Every hosted `.md` page opens with an
  agent-instructions banner reading "Authenticate with the header `Authorization: Bearer <token>`", so
  any prose-based check would report bearer for all 57 API prompts. The check reads the inlined
  security requirement (`- bearer_auth: []`); the `securitySchemes` definition renders without the
  leading dash, which is what distinguishes a requirement from a declaration.
- **That same banner had to be stripped before the legacy scan.** It names `per_page` (in order to
  forbid it) and lists every spec filename including `webhooks-v0.yaml`. Left in, it produced a
  `per_page` hit on all 57 fetched pages *and* satisfied the webhooks-v0 sanction on all 57 — a check
  that fires everywhere and forgives everywhere. `stripAgentBanner` removes the leading block quote so
  each page is scanned on its own content.
- **`forbidden_terms` are page-scoped, which restored them as real assertions.** Scanned against a
  ten-page search dump, a term was unusable if it appeared anywhere in the corpus, including in a
  "use X, not Y" correction. Scoped to the page that owns the workflow, absence is meaningful again.
  Two of the four terms dropped earlier are restored: `product_bundles_attributes` (verified absent
  from both of `product-bundle-read-shape`'s target pages) and `bundleSelections` on
  `product-bundle-direct-cart-write` (verified absent from `api-reference/cart-items/add-items-to-cart`).
  Two stay dropped, deliberately: `data-fluid-button-loading="true"` is printed on
  `themes/cart-feedback` in a corrective sentence, and `bundleSelections` on
  `sdk-add-cart-items-bundled-payload` is correctly documented on that prompt's owning page,
  `sdk/cart-api`. Retargeting an SDK question to a theme guide to make a negative assertion pass would
  misattribute ownership, so it was not done.
- **The two stages are gated differently, because they are not equally stable.** Stage 2 must be
  **100%** — it applies fixed assertions to a fetched page, so any failure is a real docs gap or a
  wrong expectation. Stage 1 is gated as a **rate, ≥ 90%**, reusing the project's own documented
  success metric ("pass rate ≥ 90%, zero legacy-endpoint answers") now applied to retrieval rather
  than to a model's answers; gating a live search engine's ranking per prompt would make the build a
  coin flip on borderline queries. Every stage-1 miss is named in the output regardless of the rate,
  so a regression stays visible rather than being absorbed by the tolerance. A prompt that misses
  stage 1 but passes stage 2 is reported as `MISS`, not `FAIL`.
- **There is no retry-until-green.** One query per prompt decides the verdict, the way a real agent
  asks once. Retrying until a page ranks would launder a discoverability weakness into a pass. The
  optional `--repeat N` flag issues N queries and reports per-prompt hit rates as a **diagnostic
  only** — the verdict always comes from the first query, so the gate is identical with or without it.
- **Fetching whole pages removed most of the observed flakiness.** Under the old snippet-based
  assertion, API passes moved 37 → 40 → 40 across three runs and one prompt reported 1 then 4 missing
  terms. At page granularity, four consecutive full runs returned the same 60/63 with the same three
  misses, and each of those three reproduces 0/5 under `--repeat 5` — they are stable ranking facts,
  not noise. Confirm a stage-1 miss with a targeted re-run anyway; it costs one query.

### Citation hygiene: operationIds and literal declarations, never line numbers

Auditing `prompts.json` during the CURRENT-2711 rebuild found that **every checkable line citation in
the file was stale — 32 of 32.** Each note that named both an `operationId` and a spec line range
pointed at the wrong place, typically by 90–500 lines, because the specs re-sync hourly and grow as
descriptions are enriched. Two examples of what a reader following them hit: `checkout-add-cart-items`
cited a range whose lines held a price-discount block from a different operation, and
`checkout-apply-discount-code` cited a range ending on a different operation's `operationId`. A
citation that lands on the wrong operation is worse than no citation, because it invites confirming
the wrong fact.

So line numbers are the wrong instrument for this repo regardless of whether they start correct, and
all 47 affected notes were rewritten to drop them. **Cite only things that survive a re-sync:** the
`operationId`, the schema name, the literal declaration (`security: []`, `required: - items`), or the
published page path. The same audit found one fabricated pair of schema names —
`AddItemsRequest` / `BundleChildInput` in `product-bundle-direct-cart-write`, neither of which exists
in any synced spec, because that request body is defined inline with no named schema — now corrected
to the real `items[].bundled_items[]` structure.

Every `operationId` named across the 63 notes was re-verified present in the spec the note names, and
because stage 2 now checks `auth` mechanically against each page's inlined security requirement, all
57 API notes' auth claims are confirmed against the spec by the run itself rather than by prose.

### `product-bundle-read-shape` expectations corrected

The prompt could never pass, for two independent reasons, and its notes now carry the evidence.

- It required `product_bundle_groups` — the **legacy shape `themes/product-bundles` explicitly
  disavows** ("Use `product.bundle_groups[]`, not the legacy `product.product_bundle_groups[]`
  shape"). It scored as satisfied only because the page names the legacy shape inside that warning.
  The required term is now the dotted `product.bundle_groups`, which the legacy name does not
  contain as a substring, so the current shape is what actually gets checked. The legacy name is
  deliberately **not** added to `forbidden_terms`: the corrective warning would trip it, and the
  subscriptions spec legitimately exposes `subscription.variant.product.product_bundle_groups[]`.
- It required `pricing_type` and `country_pricing`, which appear in no published `.mdx`, not in
  `api-reference/storefront-v2026-04.yaml`, and not in `llms-full.txt`. Phase 9.6c.1 above accepted
  exhaustive bundle pricing and country configuration as reference territory, so those requirements
  contradicted a durable decision. Both are removed, and the prompt no longer asks for them.

The kept group fields are verified in the storefront `ProductBundleGroup` schema: `group_type`,
`min_selections`, `max_selections`, `selection_type`, `bundle_group_items`, and the item's
`variant` object, which replaced `bundled_variant_id` in the storefront spec. `group_type` is **spec-only** — it reaches readers through the spec-driven
Product show reference, not the prose page. That is why this prompt declares two target pages: the
theme guide supplies the render shape, the generated storefront Product show reference supplies
`group_type`, and Phase 9.6c.1 already records that this workflow spans two synced contracts.

### Three checkout `auth` expectations corrected against the spec

Enabling the `auth` check surfaced three prompts whose expectations the synced spec contradicts. All
three claimed `security: bearer_auth` in their notes; all three are now `"none"`:

- `checkout-apply-discount-code` — `checkout_v2026_04_apply_cart_discount` declares an explicit
  `security: []`.
- `checkout-magic-link-returning-buyer-probe` — `checkout_v2026_04_send_cart_magic_link` declares an
  explicit `security: []`.
- `checkout-add-cart-items` — the operation declares no `security` key and `checkout-v2026-04.yaml`
  carries no top-level `security`, so by OpenAPI semantics there is no requirement.

This is not a downgrade of the contract: these cart endpoints are credentialed by the opaque cart
token in the path, which the spec models as no security scheme and the generated page states as
"cart-token authentication carried in the path, with no bearer token or API key". The eval's `auth`
field only distinguishes `none` from `bearer`, so `none` is the correct value. The stale notes are
corrected in place rather than deleted, so the disagreement stays visible.

### Spec line numbers are not usable as evidence — do not add more

`prompts.json` notes carry roughly 83 spec line citations accumulated across earlier phases, and they
are unreliable. Three were spot-checked against the current specs and all three pointed at unrelated
operations: `webhooks-register` cites `webhooks-v0.yaml` line 1562 for registering a webhook, but that
line is `summary: Delete company event`. This is not carelessness by whoever wrote them — the specs
re-sync hourly from the source-of-truth mirror, so a line number is correct only until the next sync
touches anything above it. A rotted pointer is worse than none, because a reader who follows it lands
on a different operation and can "confirm" the wrong fact.

All 83 were removed in this phase. What remains is the stable evidence that was already alongside them
and does not rot: `operationId` for the 51 notes that carry one, and for the rest a schema name
(`AddItemsRequest`, `BundleChildInput`, `LangWrite`, `CategoryWrite`), a camelCase operation name, a
field name, or the owning page. Cite those, plus the literal declaration where it matters — for example
`security: []`. Do not reintroduce line numbers: they are unusable as evidence against an hourly-synced
artifact, however accurate they are the moment they are written.

### Scope caveat carried forward

"Zero pages unaccounted for" covers the 127 authored Markdown pages only. The legacy site also served
37 `/docs/openapi/<spec>` reference routes, a `_spec/*` OpenAPI-JSON family, and a 20-link landing
page — none censused. `/docs/openapi/rep-v0` (10 inbound internal links) and `/docs/openapi/carts-v0`
(8) are the corpus's most-linked targets and have no Mintlify page. URL continuity for that namespace
is CURRENT-2719.

## Phase 9.6e — URL continuity for the legacy Redocly namespace (CURRENT-2719)

Mintlify serves `docs.fluid.app` directly, so a `docs.json` `redirects` array covers the whole legacy
namespace with no DNS, edge, or proxy change. The shipped map is **172 entries**, using only
`source`/`destination`/`permanent`. Only settled outcomes are recorded here; the map is the diff and
the run record is on the issue.

### Every entry is `permanent: false`, deliberately

`permanent: true` emits **308** and `false` emits **307** — verified against the entries that were
already live: `/docs/themes/theme-variables`, `/docs/themes/template-types`,
`/docs/sdk/fairshare/cart/addcartitems`, and `/` all returned 308 in production. Note `mint dev`
returns 307 for *everything* regardless of the flag, so the permanent/temporary semantics cannot be
observed locally — only the fact that an entry fires and where it points.

An earlier revision of this map marked 156 of its entries permanent on the reasoning that a verified,
genuine final home deserves a 308. That was the wrong default, for three reasons:

- **The risk is asymmetric and one direction is irreversible.** 307 → 308 is always available later.
  308 → 307 is not: a 308 is cacheable by default and browsers hold it more or less indefinitely, so
  a client that hits a wrong permanent redirect keeps being sent to the wrong place after the config
  is corrected, until its cache is cleared. There is no server-side retraction.
- **This project's own record shows destinations churn.** 11 of the 127 dispositions changed between
  9.6a and 9.6d; `a2056ea` deleted two redirect entries that 9.6e restored; four slugs were renamed
  after publication (`paged-editor`, `themes-cli`, `github_integration`, `template-types`). Two
  further phases will still move content — CURRENT-2725 adopts `public-v2025-06`, and CURRENT-2722
  creates two pages that shipped code already advertises. Declaring a destination final now bets
  against the observed base rate in this very corpus.
- **The usual argument for 308 barely applies here.** Permanent redirects are standard in a migration
  to transfer link equity and retire the old URLs from the index. But these URLs had been **404ing**
  since the Redocly cutover, and search engines drop 404s, so most of that equity is already gone.
  308 buys much less than it would in a live-to-live cutover, while costing the irreversibility above.

The residual cost is accepted: search engines will not consolidate legacy URLs onto their successors,
so any that are still indexed will linger. That is recoverable by promoting to 308 later; a poisoned
client cache is not.

Promotion is therefore a deliberate, evidence-led step rather than a default — see CURRENT-2738. The
gate should be that destinations have held still across the remaining phases *and* that an analytics
cycle shows which legacy URLs are actually being hit.

One limitation worth stating plainly: the 9 entries that shipped in earlier phases were already
serving 308 in production, so any browser that already cached them keeps that permanent redirect.
Flipping them to 307 changes behaviour only for clients that had not yet hit them.

### The legacy URL surface is larger than the 127-page census

The scope caveat above named the gap; this phase measured it. The census counted authored Markdown
only, and its own group figures (sdk 67 + guides 33 + themes 21) sum to **121, not 127** — six pages
were omitted, all of which served 200: `/docs/about-us` and its two children, `/docs/legal/terms`,
`/docs/legal/responsible-use`, and `/docs/changelog`.

The full legacy HTML surface is **172 routes**: 127 authored pages + 37 `/docs/openapi/<spec>` (one
per `apis:` entry in `redoc/redocly.yaml`) + 7 `/docs/apis/client/<name>.client` + the homepage.
Two of those families were invisible to every prior count because they are derived, not authored:

- **`/docs/apis/*` is an older generation of API-reference URL, and it is the one shipped code links
  to.** Every `fluid-admin` link uses `/docs/apis/swagger[/…]` or `/docs/apis/fluid.api/…`, never
  `/docs/openapi/*`. Both generations were live. A map built from the authored corpus covers none of
  them, which is why they were the most urgent entries in this phase despite appearing in no census.
- **`/docs/apis/client/<name>.client`** — OpenAPI JSON under `docs/` auto-routed, with `.client` part
  of the slug. `components.json` did *not* route; it is a shared-components file.

### Redocly Realm lowercased every route slug — no legacy URL contained an uppercase character

This was recorded as undocumented and hedged around with dual-case entries. It is settled: running
the engine against the corpus and probing all 127 routes both ways returned **200 for all 127
lowercase forms and 404 for all 47 mixed-case forms**, and `routesBySlug` applies `toLowerCase()` in
`@redocly/realm/dist/server/store.js`. So the "47 of 127 uppercase" figure counts mixed-case
**filenames**; the count is right and the classification was not.

Case-folding is the only transformation. Underscores and dots survive and there is **no kebab
conversion** — the distinction between a working entry and a dead one:

| served (200) | never served (404) |
| --- | --- |
| `/docs/themes/base_theme_configuration` | `/docs/themes/base-theme-configuration` |
| `/docs/sdk/fairshare/cart/addcartitems` | `/docs/sdk/fairshare/cart/add-cart-items` |

Sources therefore use the lowercase-with-underscores form. Mixed-case twins are kept because
Mintlify's own `source` case-sensitivity is still undocumented and the legacy corpus authored
mixed-case links — three such links in `themes/developer-guide.md` were already 404ing on the legacy
site for exactly this reason.

Routing was purely file-path derived: no frontmatter `slug`/`permalink` override exists anywhere in
the corpus, and `redocly.yaml` carries no path-prefix directive. The `/docs/` prefix existed only
because the content folder is named `docs/`. Trailing slashes 301'd to the bare path.

### Mintlify matches `source` case-sensitively, and derives `.md` handling for free

Two behaviours that decide how many entries the map actually needs. Both were measured against
production, because `mint dev` reproduces neither.

**`source` matching is case-sensitive.** With `/docs/themes/theme-variables` live,
`/docs/themes/Theme-Variables` and `/docs/themes/THEME-VARIABLES` both 404; with the mixed-case
`/docs/sdk/fairshare/cart/addCartItems` live, the differently-cased `AddCartItems` 404s. So a
mixed-case entry covers exactly the one spelling it names — it is not a case-insensitive catch.

That makes mixed-case entries *non-redundant but also non-valuable here*, because Realm lowercased
every slug, so **no mixed-case legacy URL ever served**. Writing 47 of them would have added surface
for strings that 404'd on Redocly too, while implying they were once URLs. They are not carried. The
single exception is `/docs/sdk/fairshare/cart/addCartItems`, which an earlier phase already shipped
and which is live in production — removing it would be a regression against current behaviour, not a
cleanup.

**`.md` handling is derived from the base entry and must not be written explicitly.** Mintlify
strips a `.md` suffix, matches the base `source`, and re-appends `.md` to the destination:
`/docs/themes/template-types.md` → `/themes/blocks-and-components.md` with no `.md` entry anywhere in
the config, while `/docs/themes/supported-paths.md` 404s precisely because its *base* has no entry.
The `.md` target is real — `/themes/theme-variables.md` serves the agent-facing markdown variant.

So explicit `.md` entries are worse than useless: an earlier revision of this map added 16 pointing at
the **HTML** page, which overrode the derived behaviour and would have sent an agent that asked for
markdown to HTML instead. They are removed. Every base entry now yields correct `.md` behaviour for
free.

Legacy `.md`-suffixed links do exist in committed source, but Realm stripped extensions when routing,
so those URLs never served either — there is no continuity being dropped.

### Slug renames need explicit entries — there were more than the two tracked

A path-preserving rule silently 404s every one of these: `themes/paged-editor` → `themes/page-editor`;
`themes/themes-cli` → `themes/cli`; `themes/github_integration` → `themes/github-integration`
(underscore → hyphen); `themes/template-types` → `themes/blocks-and-components`;
`guides/creating-and-using-droplets` → `guides/creating-droplets`; `guides/dam-file-picker-guide` and
`guides/dam-picker-sdk-guide` → `guides/dam-picker` (two → one); `guides/authentication-guide` →
`api/authentication`.

### The generated-path rule is fully determined, and it matches Realm's

By default, generated reference pages are addressed `/api-reference/<tag>/<summary>`, and both
segments get the same treatment: **case is folded**, **underscores are preserved**, **spaces become
hyphens**.
Established from the `mint export` path inventory with negative evidence in both directions:
`tags: [Gateways]` serves at `gateways` and `api-reference/Gateways/` has zero entries;
`tags: [order_edits]` stays `order_edits` and `order-edits` has zero entries. `Merchant
Configuration` → `merchant-configuration`; `summary: Undo_skip subscription` →
`undo_skip-subscription`. This is the same rule Realm applied, which is why the legacy and current
namespaces share a case-folded, underscore-preserving shape.

`company-v0` is the directory exception. It generates under
`/api-reference/company-v0/<tag>/<summary>`. The Company and Checkout specifications contain
operations with the same tag and summary, including `subscription-bundles/list-subscription-bundles`
and `subscriptions/create-a-subscription`. When both specifications used the default directory,
Mintlify generated two operations at each URL and client-side prefetch returned `500`. The explicit
Company directory preserves the current Checkout URLs and gives every legacy Company operation a
distinct route. A full `mint export` produced both versions of each colliding page as separate files.

Seven of the 37 legacy `/docs/openapi/*` routes reach a generated page — `storefront-v2026-04` →
`storefront/public-product-by-slug`, `checkout-v2026-04` and `carts-v0` → `carts/create-a-cart`,
`webhooks-v0` → `webhooks/create-a-webhook`, `payment-v2026-04` → `gateways/list-gateways`,
`auth-v0` → `auth-token/create-auth-token`, `payments-v2026-04` →
`payments/set-the-cart-payment-method`. Every one was confirmed present in the export inventory
*before* being written, not derived and hoped for. The other 30 reach `/api/overview` by policy, not
by failure.

`commerce-v2025-06` routes to `/api/overview` deliberately, even though
`order_edits/atomically-apply-one-or-more-edits-to-an-existing-order` resolves: the Commerce group
holds only the two `commerce-v2026-04` order-edit operations while the legacy surface was broader, so
pointing there would assert coverage that does not exist. `commerce-v2026-04.yaml` is on disk but
absent from `apis:`, so it never had a legacy route.

For `/docs/openapi/*` and `/docs/apis/*` the durable fix is per-surface landing pages, so these are
the last entries that should ever be considered for promotion to 308.

### The `themes-cli` anchor re-maps by reader need, not heading name

Legacy `themes-cli.md:171` `## Start Up Guide` opened with an `### Installation` subsection offering
RubyGems and Homebrew. `themes/cli.mdx` has no "Start Up Guide"; its `## Installation` carries those
same two options, while `## Getting Started Workflow` is the closer match by *name* but different
content near the page end. The live consumer links that anchor from copy about installing the CLI and
uninstalling an older `fluid_cli`, so the destination is `/themes/cli#installation`.

A Mintlify `source` cannot carry an anchor — only a `destination` can. So an anchored legacy URL
cannot be routed separately from its unanchored twin, and all `themes-cli` traffic lands on
`#installation`, including the unanchored "Master the CLI" consumer. Accepted deliberately.

### A redirect to a page that does not document the content is a regression, not continuity

Deferred and discarded content is verifiably absent from published pages by design, so pointing a
reader at a plausible neighbour would assert coverage that does not exist. **17 legacy URLs are
recorded accepted 404s** rather than nearest-conceptual redirects:

- `sdk/fairshare/components/getAuthenticatedUser`, `sdk/fairshare/settings/lookupAffiliate` —
  deferred; absent from every published page.
- The eight `guides/mobile-app/*` CRM pages including `overview` — discarded because false.
  `crm/v202506` was never a surface and none of their 62 endpoint rows is correct.
- `guides/mobile-app/native-widgets`, `guides/mobile-app/playlists`, `sdk/mobile-sdk` — stubs and
  placeholders.
- `guides/data-dashboard`, `guides/inventory-management`, `guides/targeted-marketing`,
  `changelog` — fictional, disproven, or out of scope.

`legal/terms` and `legal/responsible-use` left this list in ENG-15 (2026-09, decided on ENG-1091):
both redirect to the published Terms and Conditions page, `https://fluid.app/terms-conditions`.
There is no separate Responsible Use page, so the Terms are its home. Note that `fluid.app`
answers 200 with its homepage for any unknown path, so a 200 there proves nothing; the destination
was checked by page title.

The same triage (ENG-1091) kept three older guides redirected rather than 404:

- `guides/custom-catch-ups-guide` goes to the generated `company-v0` "List custom catch-ups"
  page, which documents the route the guide described.
- `guides/mobile-widget-implementation` keeps `/api/overview`.
- `guides/payment-processing`, and its Mintlify-era twin `/guides/payment-processing`, go to
  `/help/admin/settings/payment-routing`, the Help Center's Payment Routing article. Until that
  article shipped, both went to `/concepts/checkout`, the page that describes Fluid's payment
  layer.

No blanket catch-all wildcard is added. A catch-all would hide which URLs are actually being hit;
one analytics cycle of real 404 data is the cheaper way to decide the long tail.

ENG-15 (2026-09) added three **family** wildcards, each scoped to one legacy API-reference
generation: `/docs/apis/company.api/:slug*`, `/docs/apis/swagger/:slug*` and `/docs/apis/rep/:slug*`
all go to `/api/overview`. The old crawl found 196 URLs in these families (130, 54 and 12); all but
the bare `/docs/apis/swagger`, which already had an exact entry, returned 404. Like the 30
`/docs/openapi` routes above, they reach `/api/overview` **by policy**, as the API landing page, not
as a claim of coverage: many legacy operations in these families, including the whole `rep`
surface, are not in the published references. When the API Reference is regrouped by admin
category (ENG-1164), a wildcard can point at a category page that covers its family.

Precedence is no longer moot: a specific entry wins over an overlapping wildcard. That was verified
in `mint dev` against the existing exact `/docs/apis/swagger/…` entries, which keep their own
destinations; confirm it in production after the first deploy. Use the `:slug*` form, since a bare
`:param` did not fire in `mint dev`.

### Consumers outside this repo cannot be fixed by redirects

`/_spec/*.json` is a build-time JSON fetch surface and Mintlify serves no JSON there; five distinct
`_spec` URLs are fetched by committed codegen across seven `fluid-mono` packages, which need editing
rather than redirecting. Two shipped runtime emitters advertise Mintlify-namespace paths that do not
exist — `/api/public/forms` in a `Link: rel="successor-version"` response header and
`/migration/server-side-attribution` in a browser deprecation warning. Creating those pages is
tracked separately, and aiming a successor-version pointer at an approximate page is worse than its
404. No SDK-generated output file contains a `docs.fluid.app` URL: every reference in the workspace is
hand-written source, prose, or a test fixture.

### Two count corrections to earlier phases

- The 9.6a SDK sub-split above ("cart 31 + components/events/settings 36") is a mis-roll-up. Actual:
  cart 26, components 19, events 11, settings 6, top-level 5 = **67**. The 67 total and the 127 /
  guides 33 / themes 21 tallies are correct.
- `guides/mobile-app/` holds **10** pages, not 11 — the eight CRM pages plus `native-widgets` and
  `playlists`, with no `index.md`. `mobile-app` was never a first-level segment, so no
  `/docs/mobile-app/*` namespace existed.

### Verification, and a footgun that made one check silently vacuous

Four instruments, each proving something the others do not: `mint validate` for schema (CI runs it);
`mint broken-links --check-anchors --check-redirects --check-snippets` for destination liveness and
anchor resolution; `mint export` to confirm a generated destination exists *before* writing it; and
`mint dev` for runtime proof that entries actually fire, since a schema-valid array that never matches
would satisfy the first two.

`mint broken-links` was **aborting on this repo before checking anything**, because this file's own
line 877 carried a bare `<token>` in prose that MDX parsed as a JSX tag and `eval/` is not in
`.mintignore`. The run looked like tooling flakiness while verifying nothing. Backticking the header
fixed it; no `.mintignore` change was needed. `mint export` had tolerated the same file and emits no
`/eval/guide-truth` or `/AGENTS` page, so nothing internal was ever published — this was a
build-parser fault, not a content leak. **Prose in this file is MDX-parsed: fence or backtick every
inline angle-bracket placeholder.**

## Phase 9.6f — adopt public-v2025-06 (CURRENT-2725)

The Public SDK API — the REST surface the `@fluid-app` FairShare SDK actually calls — is now part
of the synced reference inventory. It contains 67 paths and 69 operations. Eighteen paths sit
outside `/api/public/v2025-06/`, so the version identifies the specification rather than a uniform
path prefix.

### The two cart surfaces stay published and differentiated

The Checkout API remains the forward surface for a new direct REST integration. The Public SDK API
remains the SDK's own browser-facing contract. They use the same cart records and cart engine, and a
cart token identifies the same cart through either front door, but their operation and request
shapes differ. Neither is a replacement for the other.

The Public SDK API nav group sits immediately after Checkout. `api/choosing-a-cart-surface.mdx`
records the audience decision table and the 21-operation equivalence map. The page also carries the
binding warning: do not mix the surfaces within one cart lifecycle, because unsubscribing a bundle
line reprices bundle children and releases the derived price lock on the Public SDK API while the
Checkout API only clears the subscription fields.

Amended 2026-10-10: the Checkout API gained dedicated `POST`/`DELETE
/api/checkout/v2026-04/carts/{cart_token}/items/{item_id}/subscription` operations
(`checkout_v2026_04_subscribe_cart_item`, `checkout_v2026_04_unsubscribe_cart_item`), which run
the same subscribe/unsubscribe path as the Public SDK API, including bundle repricing on
unsubscribe. The equivalence map now points the "Subscribe or unsubscribe a line" row at them.
The warning stays, narrowed: clearing subscription fields through `PATCH items/{id}` still does
not reprice bundle children, so the page steers readers to the dedicated operations.

Both OpenAPI `info.description` blocks state audience, unique capability, authentication model, and
the reciprocal boundary. The shared choosing page is their stable cross-link because an OpenAPI nav
group has no landing page.

### The paired upstream contract corrections close the publication prerequisites

The backend spec change adds 23 described root tags to `public-v2025-06`, which satisfies the strict
tag-description lint and replaces the ungroomed auto-group ordering after the next mirror sync. It
also marks `country_code` and `fluid_shop` required on cart creation and documents the shared `410`
processed/enrollment-authorized cart response on the guarded Public SDK cart operations. The
Checkout spec receives the reciprocal group description.

Those are source-of-truth changes in `fluid/docs/openapi/`; the checked-in mirror in this repository
must not be hand-edited to anticipate them. The mirror and hosted group description update only
after the upstream PR merges, the GCS publish finishes, and the docs sync runs. That propagation
delay is expected and makes the docs PR dependent on the upstream PR.

### Generated operation links were verified from the real export

Mint CLI 4.2.742 exported 367 pages. All 113 cart-operation destinations in the audit inventory
exist, and every generated page embeds the intended operation ID and API path. The rule observed in
this export is `/api-reference/<first-tag-slug>/<summary-slug>`; underscores and colons remain in
the observed slugs. Tag directories and OpenAPI nav groups have no landing pages, so operation-level
links are the only truthful reference targets.

The 42 distinct destinations used by the cart equivalence map, every Public SDK link in
`sdk/cart-api.mdx`, and the redirect destination `/api-reference/carts/creates-a-cart` were verified
against the archive before publication. The redirect remains temporary per Phase 9.6e.

### The leakage exception is exact by page and marker

`PUBLIC_SDK_V2025_06_PAGES` sanctions the generated operation pages: 69 at adoption and 74 after
the ENG-1186 refresh (mintlify-starter#151). Since ENG-2784 it maps each page to its operation.
`PUBLIC_SDK_V2025_06_PROSE_PAGES` sanctions only `api/choosing-a-cart-surface` and `sdk/cart-api`,
the hand-written pages that must name the SDK's real version. Both sets forgive only the
`v2025-06` / `v202506` marker.

The unrelated admin/partner surface remains unsanctioned. So do `per_page`, `company/v1/`, and
`/api/v1/` on every Public SDK page. Tests pin the shared `carts`, `orders`, and `paypal` tag
neighbours so the exception cannot leak onto current v2026-04 operations.

### `/api/public/stable/` is live, but it is not a blanket alias

The routes mounted from the Public SDK API's shared v1 route set are live under both
`/api/public/v2025-06/` and `/api/public/stable/`. The SDK uses the stable form for realtime
authentication. The video-analytics operation is mounted in a separate versioned namespace and has
no stable twin. The 18 spec operations outside `/api/public/v2025-06/` are likewise not rewritten
through this alias.

Use the explicit version for a pinned contract. Use `stable` only when deliberately following the
current Public SDK version.

### Open — two pagination contracts still need implementation verification

The spec declares `page` / `per_page` and offset response metadata on
`public_v2025_06_index_public_drop_zones` and `public_v2025_06_root-themes-index`. This is not yet
sanctioned. Per gap #12, implementation rather than the specification settles pagination behavior.
Verify the two Rails actions before adding any house-rule or hosted-check exception.

## Phase 9.6g — close production-advertised docs links (CURRENT-2722)

Two runtime consumers advertised paths that did not exist. They now resolve to authored,
navigated pages rather than approximate redirects:

- `/migration/server-side-attribution` is the destination of the FairShare SDK warning
  for four removed client-side attribution-pattern attributes. The page stays at SDK
  migration altitude: remove the attributes, rely on automatic URL-based attribution,
  and use an explicit rep override only when intended. It asserts no REST contract.
- `/api/public/forms` is the successor destination emitted by the sunset unauthenticated
  form-by-ID response. The replacement is the token-addressed forms family in the Public
  SDK API. The authored page explains that migration boundary and links to the three
  generated operation pages; it does not duplicate parameters, schemas, or status codes.
  The temporary `/docs/openapi/forms-v0` redirect now lands on this successor page
  instead of the generic API overview.

### Reversed 2026-09-28 — `/api/public/forms` removed

The `/api/public/forms` page was deleted on request, and its entry was removed from
`eval/advertised-docs-links.json` and from `docs.json` navigation. `/docs/openapi/forms-v0`
redirects to `/api/overview` again. No redirect replaces `/api/public/forms`, for the reason
above: an approximate successor-version target is worse than its 404.

Known consequence: the sunset form-by-ID response still emits `/api/public/forms` in its
`Link: rel="successor-version"` header, so that header resolves to a 404 until the emitter
changes. Do not restore the page or add a redirect without a decision recorded here.

### Runtime docs URLs are registered contracts

`eval/advertised-docs-links.json` is the registry for URLs emitted to third parties by
production code. `eval/check-advertised-docs-links.mjs` runs in CI and requires every
entry to use the canonical `https://docs.fluid.app` origin, omit query strings and
fragments, map to an authored Markdown page, and appear in `docs.json` navigation. Its
unit tests run with the rest of `eval/*.test.mjs`.

The checker cannot discover new URLs in every consumer repository. The cross-repository
convention is therefore load-bearing: any production change that introduces a
`docs.fluid.app` URL must register it in the same change or link to the docs change that
does. Reviewers should reject an unregistered runtime URL.

Generated operation slugs are not valid registry targets. Their summary-derived paths
can change on an hourly spec sync. Runtime consumers point to stable authored landing
pages, which may link onward to generated contracts.

## CURRENT-2822 — Drop Zones and Global Embeds dispositions

CURRENT-2822 closes two deferred Redocly topics without publishing the untrusted
company-management contract. The authored guides stay conceptual, while generated
references remain authoritative for the two public Drop Zones readers.

### Verified ownership and publication boundaries

- `company-v0` owns Drop Zones management (`Api::DropZonesController`,
  `Api::DropZones::*Action`, and `DropZones::ContextTokenMinter`) and Global Embeds
  management (`Api::GlobalEmbedsController` and `Api::GlobalEmbeds::*Action`). These
  are Fluid Admin workflows, not a published external integration contract.
- `checkout-v2026-04` owns the canonical direct-REST reader:
  `checkout_v2026_04_get_store_drop_zones`, published at
  `/api-reference/store/list-drop-zones`.
- `public-v2025-06` owns the FairShare SDK reader:
  `public_v2025_06_index_public_drop_zones`, published at
  `/api-reference/public-drop-zones/an-array-of-available-checkout-order-confirmation-and-cart-drop-zones-public`.
  It is SDK-internal. New direct REST integrations use Checkout.
- Both public operations call `Api::Public::DropZones::IndexAction`. That action
  scopes to active records whose configured page is `checkout`, `cart` (the
  slideout cart) or `order_confirmation`. This shared implementation settles the visibility claim
  carried by the guide.

### Why `company-v0` remains unsynced

`.github/synced-api-references.json` does not include `company-v0`. The current document is a
broad aggregate of unversioned Admin endpoints rather than a focused external
Company contract. Its Drop Zones mutations still use `JsonValue` responses, and
many inferred schemas admit overly broad string/number/integer/null unions. Publishing
that document would give generated pages false authority over contracts that have not
met the bar applied to the synced surfaces.

The durable dependency is a focused Company specification for Drop Zones and Global
Embeds. It must model the management operations, authorization, request and response
shapes, and context-token boundary against the controllers, action services,
serializers, Admin clients, and integration tests. Only after that focused spec is
trusted, added to the sync manifest, and validated should management endpoint
references replace the guides' no-published-reference statements.

### Legacy claim decisions

The old Drop Zones guide's exhaustive location table is not carried forward. Runtime
placement constants can evolve, and the current management contract is not fit to
publish them. The authored guide names only the verified Admin, checkout, slideout-cart, and
order-confirmation contexts.

The old guide also claimed that a cart token is always appended, that a B2B company
identifier is conditionally appended, and that the token grants a list of cart
mutations. Those parameter and authorization claims are not carried forward. The
replacement says only that checkout embeds receive current-cart context. Admin detail
embeds instead receive signed record context, verified through `AdminDropZone`,
`Api::DropZonesController#context_token`, and `DropZones::ContextTokenMinter`. The two
contexts are deliberately documented as non-interchangeable.

The old Google Analytics guide's CRUD examples, token example, cache timing, and
all-public-theme framing are also not carried forward. Current Admin supports
`draft`/`active`, `head`/`body`, and `storefront`/`checkout`; the new guide documents
that workflow and its security implications without presenting an API contract.

### Generated references and pagination

The Checkout Drop Zones page is adopted as-is. The companion source-spec change for
the Public SDK page replaces an unrelated tag description, identifies the page as
SDK-internal, directs REST integrations to Checkout, and records the verified 404 and
422 responses. The hourly sync remains the only path for that generated change into
this repository. Endpoint parameters, schemas, status codes, and the location
inventory stay on generated pages rather than being duplicated in authored prose.

The Public SDK operation `public_v2025_06_index_public_drop_zones` is a verified exact
offset-pagination exception. `Api::Public::DropZones::IndexAction` validates integer
`page` / `per_page`, applies `.page(...).per(...)`, and returns
`pagination_meta`. `eval/check-hosted-docs.mjs` therefore permits `per_page` only on
`public-drop-zones/an-array-of-available-checkout-order-confirmation-and-cart-drop-zones-public`.
No tag-wide or Public-SDK-wide exception is allowed. In particular, the existing
root-themes negative test remains unchanged.

### Redirects, Admin links, and Global Embeds

The legacy authored Drop Zones and Google Analytics guide URLs now redirect to the
new conceptual guides. The old generated Swagger Drop Zones and Global Embeds URLs
also redirect to those stable authored pages because there is no trustworthy
management reference destination.

The companion `CURRENT-2721` Fluid Admin change points the Drop Zones and Global
Embeds hero links directly to their new guides. `/api/overview` remains unchanged
because it serves unrelated features. Both runtime URLs are registered in
`eval/advertised-docs-links.json`.

No generated Global Embeds endpoint reference is published in this phase. Admin is
the supported management workflow until the focused Company spec dependency above is
complete.

## CURRENT-2431 — launch-readiness closeout

The hosted legacy scan now preserves Checkout's approved reciprocal audience boundary
without weakening the version gate. Mintlify inlines `checkout-v2026-04`'s
`info.description` on every generated Checkout operation page, including the exact
sentence that says the FairShare SDK calls the Fluid Public SDK API
(`public-v2025-06`). That sentence is current contract framing, not legacy guidance.

The checker sanctions one occurrence only when both conditions hold:

- The full reciprocal sentence matches exactly, allowing only Mintlify's whitespace
  reflow of the YAML block scalar.
- The same page carries a generated contract line for
  `api-reference/checkout-v2026-04.yaml` and an `/api/checkout/v2026-04/*` path.

The checker removes that occurrence before scanning the remaining page text. A changed
or arbitrary version mention, a shared `carts` tag neighbour without Checkout contract
proof, or a second `v2025-06` / `v202506` marker on the same Checkout page remains an
unsanctioned failure. This is deliberately not a page-list, tag, or spec-wide exception.

Three direct API prompts now cover representative `public-v2025-06` operations: SDK
cart creation, SDK cart completion, and the SDK-internal public Drop Zones reader.
Their methods, paths, security requirements, required request/query fields, and
operation IDs are anchored to stable spec declarations rather than line numbers. Each
prompt reminds readers that a new direct REST integration uses `checkout-v2026-04`.
With these additions, all eight specs in `.github/synced-api-references.json` have direct API
prompt coverage: 14 storefront, 8 auth, 8 Checkout, 3 Public SDK, 9 payment, 7 cart
payments, 3 commerce, and 8 webhooks prompts (60 API prompts total, plus 6 workflows).

## Section slots — authoring contract

`themes/section-slots.mdx` describes the opt-in Liquid container feature, not an HTTP
API or a JSON-template migration. Its claims use `check: semantic` and are verified
against the paired container renderer and visual editor implementations. OpenAPI
cannot prove this contract; a green mechanical check proves quote/coverage integrity,
not runtime behavior. Keep the environment requirements explicit: merging the
implementation does not itself enable new container authoring.

The public guide stays at theme-author altitude. Backend evidence is the
`LiquidTags::SectionSlot` renderer, guarded child rendering in `LiquidTags::Section`,
and their focused tests in `fluid`. Editor evidence is `container-sections.ts`, the
section add/move and compatibility handlers, and the container editor tests in
`fluid-mono`. Re-verify changed behavioral claims against both implementations.

Durable authoring boundaries:

- Adding a slot to an already-used definition requires initializing an empty assignment
  array on existing placements. Publishing the definition alone does not reconcile them.
- Section definitions do not automatically install into existing cloned company themes.
  Do not broaden that into a claim that every root-theme resource is non-upgradeable:
  assets and global fields have separate upgrade behavior.
- The renderer's defensive skipping is not a repair workflow. Authors and agents must
  generate valid ownership, IDs, and limits; the editor refuses invalid arrangements.
- Exact deployment flags and administrative installation APIs are deliberately omitted
  from the public authoring guide. The page requires feature availability without
  presenting internal deployment configuration or an unsynced management contract.

## Member storefront — theme-author contract

The pages under `themes/member-storefront/` (`overview`, `member-aware-sections`,
`member-variables`, `authentication`, and the widget, pricing and system screen pages) describe the member storefront feature: the
`member_price` filter, the `member_name` and `member` tags, the section marker and SDK
resolution states, the member Liquid variables, and the account screens. None of it is an HTTP API, so every claim uses `check: semantic` and is verified
against the Rails theme engine and the two browser packages rather than against an
OpenAPI document. A green mechanical check proves quote and coverage integrity, not
runtime behavior.

The public pages stay at theme-author altitude. Backend evidence is the member
storefront Liquid filters and tags, the shell builder and detector, the section tag's
wrapper marker, the member sites and pages models and managers, the site resolver, the
navigation builder, the system screens catalogue, the member sites manifest and
restorer, and the `Site::Members` controllers with their tests in `fluid`. Browser
evidence is the `member-storefront-sdk` and `account-screens` packages, now in the
Fluid monorepo. Re-verify changed behavioral claims against their current owners.

Durable authoring boundaries:

- Storefront price and name hydration is documented as depending on the member storefront
  SDK being configured for the environment. The Liquid contract, the section marker, and
  the shell fallback are live; the script injection is configuration-dependent and the
  pages never claim it is active. Do not broaden that into "hydration works everywhere".
- Theme member sites are retired (product decision 2026-11-13, fluid
  `features/member-sites/phases/009-retire-theme-member-sites`). The `member-sites`,
  `manifest` and `member-page-templates` pages were deleted, and their paths redirect to
  `/sites/overview`. Do not reintroduce `members_sites.json`, theme member sites, custom
  member pages built in the theme, the builder's member preview, or the `/_members` dev
  preview. Member-only pages are Sites. Account screens, member-aware sections, member
  variables and generic `members_page` template mentions for screens and widgets stay.
- The account screens are removed (fluid#34667, deployed 2026-11-16). Their eight paths on
  the account host (Messaging, Contacts, My Site, Profile, Orders, Subscriptions, Media,
  Playlists), nested paths included, answer the member host's "This page isn't available"
  404, and nothing provisions the account screens loader any more. Members manage their
  account in the Passport's rooms (`sites/passport`). The overview and `supported-paths`
  no longer present them; `system-screen-styling` carries a removal warning until it is
  retired with its claims. The bullets below that describe account screens record the
  pre-removal decisions and are superseded where they conflict.
- Account screens are served on the account subdomain only. The storefront `/accounts` prefix
  is documented as reserved and page-less. Do not reintroduce `/accounts/...` or
  `/members/...` storefront paths from older planning documents. V1 member sites open
  at `/sites/<handle>[/<path>]` since fluid#32600; the credited `/<credit>/sites/<handle>`
  form needs the sites gateway. Their old `/accounts/<handle>` addresses were deleted
  with no redirect. Account screens such as `/accounts/profile` are not sites and keep
  their paths.
- The three system screens (Messaging, Contacts, My Site) are documented as Fluid-rendered
  and dependent on the account screens runtime being enabled for the company. The
  provisioning mechanism and its administrative tooling are deliberately omitted.
- The profile reference follows `MemberProfileDrop`'s allowlist: names, email, status,
  avatar, bio, language and member type display fields. Media, content pages, playlists
  and entries follow `MemberContentDrop`, `MemberContentCollectionDrop`,
  `MemberContentItemDrop`, `ContentReader` and `ContentPagination`. No private data is
  supplied to cached storefront renders or synthetic builder previews.
- These Liquid collections use bounded numeric navigation, not the REST API cursor
  contract. Document their actual `member_*_page`/`member_*_limit` query names; do not
  apply the REST pagination terminology rule to them. Limits and batch numbers are
  1–100, default size 25; size means the current batch, not a global total.
- Authentication changes depend on fluid#22590 deployment. The guide's warning and
  rollout instructions are deliberate. Both hosts use GET `/auth/sign_in` and
  `/auth/sign_out`; `/login` and the themed login controller are removed. Configured
  auth origins remain unchanged. Public route values are viewer-independent.
- GET logout intentionally accepts cross-site/prefetch logout. It clears the current
  host cookie and revokes company-scoped member sockets, not the auth provider session
  or another host's cookie. Do not describe automatic storefront/account session sharing.
- Replaced obsolete themed-login and CSRF-form claims rather than preserving their old
  quotes. New variable and authentication claims are semantic: the checker verifies
  documentation integrity, while Rails integration tests verify the runtime contract.
- Sign-in is documented as Fluid's hosted sign-in with a return path, a 30-day signed
  HTTP-only session, and per-request membership re-checks. Token formats, cookie names,
  and the redemption endpoint stay out of the public pages.
- Exact feature flags, internal class names, builder API endpoints, and the internal
  OpenAPI document for member sites are deliberately omitted from the public pages.
- Every page opens with a coming-soon warning and the navigation group carries a
  "Coming soon" tag. Keep both until member storefront is generally available, then
  remove them together, the way the section-slots pre-release wording was removed.

## Checkout cart events guide — adoption record (CURRENT-3936)

`guides/checkout-cart-events.mdx` is the first guide whose subject is a browser
`postMessage` contract rather than an HTTP surface. Its 58 claims (`cart-events`
prefix) resolve against `api-reference/checkout-v2026-04.yaml` via `guideSpecs`;
4 are mechanical (Show a cart exists, has no security requirement, documents
404; Update cart metadata exists). The rest are semantic and were verified against
the **merged checkout implementation** (fluid-mono #8612, fluid #21820, deployed
2026-09-08), which is this guide's source of truth in the absence of a spec. The
adversarial pass and omission sweep are recorded on CURRENT-3936.

### Accepted omissions (deliberate — do not re-litigate without cause)

| Omitted fact | Rationale |
| ------------ | --------- |
| Per-endpoint semantics of Update cart metadata (shallow merge, reserved keys, completed-cart status) | Content boundary: the generated page owns them; the guide links. |
| `{subdomain}.checkout.fluid.app` hosting for specific payment configurations | Covered by the documented subdomain suffix match; naming the trigger would restate internal configuration. |
| The sender's change-detection fingerprint and burst-cap internals | Implementation detail; only the observable cap (20 per 10 s, trailing send) is asserted. |
| The private droplet SDK helper for this contract | Not published; the guide documents the raw contract so any partner can implement it. |

### Low-confidence claims

None. The four claims the first draft got wrong (browser CORS on the checkout
surface, the order token on confirmation, the staging host, the per-cart sequence)
were each refuted against code during the adversarial pass and corrected before
adoption.


## Navigation menus: temporary implementation-backed reference

`themes/navigation-menus.mdx` documents the unversioned admin menu API at the user's explicit request, including endpoint payloads and its actual flat `page` / `per_page` pagination. This is a scoped exception to the prose-contract and pagination conventions; it does not change other API surfaces. The checked-in synced specs do not currently expose `/api/menus`, so its registered claims are semantic and cannot yet be mechanically verified against OpenAPI. Do not hand-edit synced artifacts to fill the gap.

Verified against fluid-mono's `apps/fluid-admin/networking/navigation.api.ts`, the menu editor's `linkable_type: "Link"` writes, and fluid's `Api::MenusController`, `Api::MenuItemsController`, `Menus::{Index,Create,Update}Action`, `MenuItems::UpdateAction`, `Menu`, `MenuItem`, `MenuBlueprinter`, and `MenuItemBlueprinter`. Creation requires `linkable_type` on top-level items; custom URLs use `Link`. Move endpoint contracts to generated reference pages and convert applicable claims to mechanical checks once the upstream menu spec is synced.

**Header binding and import additions (navigation-menus-016 to -031, plus edits to -003, -006, -010).** Verified against fluid `8b78b0a`:

- Single-item create and delete exist: routes nest `menu_items` with `show create update destroy` and no `index`. `MenuItems::CreateAction` takes a `menu_item` wrapper with `title`, `linkable_type`, optional `linkable_id`, `order`, `parent_id`, and `url`.
- ~~`Menu` validates `countries` presence, so an empty `country_ids` fails.~~ **Superseded 2026-11-20:** menus have no countries. fluid #36468 (`842a163e033`) drops `country_ids` from create, update, the list filter and responses; a write that still sends it is accepted and the field ignored. fluid #36006 removes the admin's **Available Countries** card and country filter. Per-country menus come from each country's navbar template picking its own menu. The `-006` example sends no countries, and `-011`, `-016` and `-021` were reworded. Since fluid #36544 (`e7e75c9b889`) menu and item responses order items by `order`, then `id` (`-032`). The schema defaults `active` to false.
- Item URLs come from `LinkableUrlGenerator#linkable_base_url`. Record types resolve the record's slug route, list types map to fixed `/home/...` paths, and any unmatched type (including `Category`) falls through to `/home/shop`. `generate_linkable_url` strips the query string, and `apply_credit_substitution` replaces every `home` with the rendered credit. `MenuItem#url=` stores `url` only for `Link` and `MembersScreen`.
- ~~Nesting depth is unbounded: both menu actions allow arbitrary `sub_menu_items_attributes` depth, and `menu_json` recurses.~~ **Superseded 2026-11-24:** a menu nests at most 12 levels, and a deeper write answers `422` (fluid #37181, #37269; `-020`). Since fluid #37199 a record link must name a record of the menu's company, else `422` (`-033`). Since #37181 an item's parent must be in the same menu and its menu can't change (`-034`, `-035`). Since #37160 a save applies moves before deletes, and a deleted item still deletes the items left under it (`-036`).
- `link_list` resolution (`Themes::Templates::Variables::Base#menu_variables`) uses `friendly.find`, so a slug or an ID works. It exposes `title`, `handle`, and `menu_items`, and each item exposes only `title`, `url`, and `sub_menu_items`. Neither `active` nor country filters lookup. A blank or unknown value renders `{}`.
- Section setting values live in the template's schema `sections` settings. The visual editor saves the template content, and schema defaults apply only when a key is missing or null. Live rendering reads the published template snapshot, and a resource push saves without publishing.
- The Base theme's `main_navbar` preset adds a `nav` block with `menu: "main-menu"` and the `locale_dropdown` and `mobile_locale` blocks, which back the locale selector additions in `themes/navbar-locale-selector.mdx`. That page isn't in the registry. `countries` and `language_options` are populated from the company's countries and languages regardless of count, and no server logic hides the selector.


### Member manifest v2 authoring (retired)

The `manifest` page and its version 2 `members_sites.json` contract were deleted with
the rest of theme member sites (see **Member storefront — theme-author contract**).
Its claims were removed from the registry. Do not restore them; member-only pages are
Sites.


### Explicit request-field variants

Request-field anchors may set `one_of_title` to select exactly one titled branch
of the request body's top-level `oneOf`. The checker resolves references and
`allOf` within that branch, then checks field existence, type, requiredness,
nullability, and enums there. A missing or duplicate title fails, including for
absence claims. Titles are case-sensitive; field claims without a selector keep
their existing behavior. This does not add general union payload validation or
remove the existing `oneOf` warnings on example claims.

`headless-021` selects `Profile update` because cart updates now expose separate
profile and enrollment-target request shapes. `email_marketing` remains a valid
boolean in the profile branch. Do not remove the supported field from the guide,
hand-edit the synced spec, or downgrade this claim to semantic to silence CI.

### System screen theme settings and CSS overrides

`themes/member-storefront/system-screen-styling.mdx` documents the existing
standard theme-setting attributes and explicitly marks CSS-over-attribute
precedence as upcoming. Keep its release warning until the runtime is published;
merging documentation or SDK source alone does not establish CDN availability.

The setting IDs and fallback pairs were checked against
`apps/rails/app/models/themes/member_storefront/system_screens.rb`. The override
contract follows fluid PRs #22735 and #22736: `screen-theme.ts`, `theme.css`,
`prepare-screen-styles.ts`, the Profile card-entry container, and Chromium tests
under `packages/accounts/screens/e2e/`. PR #22737 prepares v0.4.0 but remains a
draft pending builder/live verification. At authoring, the unversioned CDN
loader still re-exports v0.3.8. These are semantic theme-runtime claims; the
claims checker verifies quotes/coverage, not computed CSS or release readiness.

Preserve the distinction between unavailable CSS variables (which allow the
attribute fallback) and defined values of the wrong type (which invalidate the
consuming declaration). Keep font loading owned by the layout and preview CSS
inside the iframe. Do not promise that stale Liquid-generated source variables
update without refreshing their rendered declarations. Public properties are
theme-owned; `--fluid-account-default-*` properties are runtime-owned.

Release the documentation only after verifying the override runtime and the
saved/unsaved builder flows. This docs change performs no runtime publication.

## Droplet theme extensions and app embeds

`themes/droplet-theme-extensions.mdx` documents extension files and the Admin
authoring workflow. Its claims are semantic theme-runtime and UI claims, not
HTTP endpoint contracts. The mechanical checker verifies quote integrity and
coverage; it does not establish rendering behavior.

Source evidence is Fluid PR #22921 for the feature-gated upload card and pending
upload cancellation, and the existing `Themes::Import::ExtensionTemplates`,
`AppExtension`, `ApplicationThemes::AppEmbedsAction`, and `PageBuilder` behavior
for packaging, installation eligibility, defaults, and rendering. The App Embeds
panel exposes toggles without a settings editor. Member-site rendering skips
Droplet extension embeds.

Keep the environment availability note until the upload UI ships. The flag
controls the owner company's upload UI; it is not documented as a server-side
authorization boundary. No extension upload HTTP payload is restated here.
Examples are inline Liquid and TOML; no downloadable binary archive is published.

### Builder usage and file-based authoring

The builder places an extension section with a literal `section` tag whose
`id` matches its entry in the page schema's `sections` map. Both locations
retain the exact extension URI. Evidence: `AddSectionsWithPreview`,
`LiquidTags::Section`, and `Themes::ExtensionUri`. The URI contains the theme
extension ID, not a Droplet or installation ID. App blocks use the host's
`@app` declaration and `render block` path.

Global embeds use the active blocks map in `config/settings_data.json`.
`PageBuilder` accepts either an inline `current` object or a named preset;
`ApplicationThemes::UpdateAppEmbedsAction` writes that same structure. The
placement target comes from the extension template, and saved settings override
schema defaults. This is a theme-file contract, not a new upload or management
API contract.

Body embed output joins `content_for_layout`; it is not guaranteed to sit
immediately before the closing body tag. Head output joins `content_for_header`.
Custom layouts must preserve those outputs. Manual examples merge into existing
files and preserve unrelated placements, settings, blocks, and presets.

### Member storefront droplet widgets

`themes/member-storefront/droplet-widgets.mdx` presents Droplet theme extension
sections and app blocks as the member storefront's widgets. Head/body embeds
are not widgets and stay storefront-only. The Widgets panel naming follows
fluid PRs #23196 and #23208 (the rail's Apps / App Embeds panel became
**Widgets** and lists droplet sections under the embed toggles); the in-canvas
**Add Section → Apps** tab still exists in `AddSectionsWithPreview`.

Member-page behavior is source-verified, not a live render: `members_page` templates render
through the same themeable pipeline, `LiquidTags::Section` resolves extension
URIs for any page type, and `base_environment_for` hands every section the
page's `member` (a `MemberProfileDrop`) and `member_content`. `PageBuilder.fetch_global_embeds`
returns before merging extension embeds for `members_*` templates. The wider
Phase 006 design in fluid `features/member-storefront` (sealed screens, a
member identity bridge for droplets) is Draft; the guide claims none of it.

**Scoped exception — the upload API.** At the user's explicit request, the
guide documents the agent flow without the admin: `PATCH
/api/company/v2026-10/droplets/{uuid}` with `droplet.extension_zip_url`, polling
`droplet.app_extensions[].status` on `GET /api/company/v2026-10/droplets/{uuid}`,
`POST /api/company/v2026-10/droplets/{droplet_uuid}/installations`, and `GET
/api/application_theme_templates` for `extension_uri`. This overrides "no
extension upload HTTP payload is restated" above for this guide only, in the same
way as the navigation menus exception. The droplet steps moved from the
unversioned `/api/droplets` and `/api/droplet_installations` endpoints to the
synced `company-droplets-v2026-10` spec (fluid #27614, #27645), so the guide has a
`guideSpecs` entry for that spec and its droplet claims are mechanical; the theme
template step is still unsynced and semantic. Original evidence for the
unversioned flow: `Api::Droplets::{Create,Update,Show}Action`,
`Droplet::ExtensionImporter`, `UrlSecurity`, `AppExtension` (status enum),
`AppExtensionBlueprint` (`error_message` on the owner view),
`Api::DropletInstallations::CreateAction` (409 on an existing install), and
`ApplicationThemeTemplates::IndexAction` with
`ApplicationThemeTemplateBlueprinter` (`source`, `extension_uri`). The
`DROPLET_THEME_EXTENSIONS` flag is read only by fluid-admin, so the API upload
is not gated by it. Move endpoint contracts to generated reference pages once
the droplet and theme-template surfaces are synced.

## Product tags and shop filters

`api/guides/manage-product-tags.mdx` and `themes/shop-tag-filters.mdx`
document Fluid PRs #23310, #23314, and #23328, all merged on 2026-09-21.
The tag list and deletion links are mechanically checked against company-v0.
Product filtering behavior is cross-surface semantic evidence from the synced
storefront spec and the merged implementation. Liquid fields, permission
backfills, and assignment behavior are implementation-backed semantic claims;
the claims checker verifies their quotes and coverage, not runtime behavior.

Evidence: `Tag::Remover`, the `tags.delete` registry entry and
`BackfillTagsDeletePermission` at `53ece67155`; `Product.with_tag_ids`,
`Site::ShopsController`, and the product catalog browser at `a2176a98ee`;
`Tag::ProductFilterBrowser` and `Themes::Templates::Variables::ShopPage` at
`f290120119`. The role editor consumes the server-provided permission structure.

Keep endpoint parameters, payloads, and response codes on generated reference
pages. The HTML form example is a Liquid theme integration, not a duplicate
REST contract. Do not add the unsynced legacy catalog surface or claim that
existing custom themes acquire controls automatically. The local Fluid-theme
markup changes made for testing are not part of the merged variable contract.
CDN key construction and deployment sequencing remain internal operational
details. No admin tag-deletion screen is documented.

Preserve the custom Developer exclusion in the existing-role backfill; a role
name alone does not establish a system-managed full-access role. Do not promise
dynamic facet counts after tag/category selections: counts cover the full
eligible catalog, and source does not restrict product assignments.

## ENG-15 — public token management is documentable as dashboard guidance

The `tokens-v2025-06` row of the unsynced-surface deferral map gates the
authentication guide's token-management **contract** claims: request bodies,
parameter schemas, and status codes for `/api/v2025-06/tokens/*` stay unwritten
until that surface syncs. It does not gate describing what a public token *is*,
how an admin creates one, and what the product refuses to create. Those are
product behaviour, established by the admin application rather than by a spec,
and they are now published in `api/authentication.mdx` under **Working with
public tokens**.

The carve-out became necessary because the content had nowhere else to live.
`sdk/files-sdk.mdx` sends readers to `/api/authentication#public-token` "for
token guidance", and that anchor previously said only that a reference was
forthcoming. The material that answered the question lived in the retired
`redoc/docs/guides/authentication-guide.md`, which stopped publishing and is
slated for deletion with the rest of `redoc/` under ENG-1091.

Fluid PR #22732 moved token management out of the developer landing page onto
its own screen, dual-mounted at `/settings/tokens` and `/developer-hub/tokens`
and labelled **API Tokens** in both sidebars. Both nav entries, the mirrored
pages, and the legacy `#api-tokens` forward are the reason the published prose
now says **Settings → API Tokens** rather than **Settings → Developer**, which
still exists but no longer manages tokens. The quickstart's webhook step was
corrected in the same pass: webhooks are their own settings entry, never nested
under Developer.

Evidence, all at `de2d9a97e8` in `fluid-commerce/fluid`: `PublicToken`
(`VALID_SCOPES`, `PUBLIC_TOKEN_PREFIX`, `non_expiring_requires_domain_allowlist`,
`token_display`); `Api::V202506::PublicTokensController` and its
forbidden-when-`public_token` filter; `TokenAuthentication#handle_public_token`,
`#handle_company_token`, and `#handle_partner_token`; `PublicTokenBlueprinter`'s
`api_public_tokens_create` view; and, in `apps/fluid-admin`,
`PUBLIC_TOKEN_SCOPES` and `EXPIRY_OPTIONS` in `lib/tokens-client.ts`,
`CreatePublicTokenModal`, `PublicTokensCard`, `SettingsNav`, and
`nav-developer-hub`.

One published detail corrects the retired guide rather than copying it: the token
value is returned once, at creation, with the dashboard thereafter showing only
the masked `pub-…` suffix — a fact the guide omitted entirely and the reason the
page now tells readers to copy it before closing the dialog.

Keep endpoint parameters, payloads, and response codes off this page. When
`tokens-v2025-06` syncs, per-endpoint contracts belong on the generated
reference and the `/api/v2025-06/tokens/*` pointer in the Public token note
becomes a link to it; the dashboard guidance stays as written. Scope values and
expiration choices are published because a reader selects them in the UI, not as
a restatement of a request schema. Do not describe programmatic token management
as the primary path while the dashboard is the only documented one, and do not
reintroduce **Settings → Developer** as the token location.

## Member storefront signed Droplet queries

`themes/member-storefront/droplet-data.mdx` describes a gated, account-host
connection and SDK 0.11.0. Keep its documentation PR in draft until the endpoint
and compatible SDK release are available; no company is enabled by publishing
the guide. This is an internal, unsynced member-session API, so its guide claims
are semantic and verified against the implementation, Skooma integration tests,
helper lifecycle/browser tests, and raw-body HMAC backend tests. Do not point
these claims at the unrelated public storefront API schema. The guide covers
the section helper and receiving backend contract, without reproducing an
endpoint reference. The existing widget guide's obsolete blanket statement that
a backend cannot verify a viewing member is replaced with the gated flow.

Read-only operations, tenant-scoped member mapping, timestamp replay limitations,
preview refusal and same-document script access remain explicit boundaries.
Production pilot-company selection and enabling its flag are separate decisions.

Signed Droplet query lifecycle: the standalone helper shares one removal observer,
timer and in-flight session-context check across sections in a document. Server
context checks run at most once per 15 seconds; the local cookie hint remains
on a one-second timer. A rapid
account switch is detected even if the presence cookie stays set. Failed checks
or the five-second verification deadline clear matching private state. Checks
are periodic and browser timers can be throttled, so do not promise immediate
cross-tab notification. Evidence: SDK `droplet/session-monitor.ts` and the
account-switch unit/browser regressions in fluid-commerce/fluid#24049.

Connection prerequisites and sequence: the guide distinguishes the Droplet's
registered `widget_data_url`, embedded UI URL and lifecycle webhook URLs. The
query receiver uses the Droplet-level `webhook_secret`, returned by the create
view only; ordinary owner/update views omit it. Evidence: Droplet create/update
actions and serializer, the member query resolver and shared data client in
fluid-commerce/fluid. The operation dispatcher is application-owned example
code, not a Fluid SDK API. Its mapping and permission checks remain backend
responsibilities. The sequence diagram includes authorization refusals, signed
forwarding, post-response session revalidation and ongoing result cleanup.

Liquid query attributes: `droplet_data_attributes` is a separate Rails release
dependency after the signed-query stack. It emits only an escaped canonical
extension URI and a marker, with no member context, SDK loading, or backend call.
Evidence: `LiquidTags::DropletDataAttributes`, the Liquid render registers,
section block normalization, both block render paths, and
`droplet_data_attributes_test.rb` in fluid-commerce/fluid. Snippets explicitly
inherit their caller's URI because isolated Liquid subcontexts do not otherwise
preserve register overrides. Theme-owned child blocks clear it. Keep this
follow-up docs PR in draft until the helper is deployed; manual `data-extension`
remains compatible with the preceding SDK/API release.


Member-page global client: `window.Fluid.droplets.createQueryClient` is installed
by PageBuilder only for member page/dashboard templates with the exact boolean
MEMBER_STOREFRONT flag. The inline bootstrap precedes layout/section scripts, supports bare
pages, preserves other Fluid helpers, and imports the pinned SDK on first use.
Concurrent calls share the module promise but create separate SDK clients; load
failures reject and detached roots are refused. No session or authorization logic
is duplicated in the bootstrap. Evidence: `Themes::HeadScripts` plus its executable
Node VM tests, PageBuilder rendering tests, and the live member-page integration
regression. The global loader requires its own Rails deployment after SDK 0.11.0
is published; keep this guide draft until both are available. Direct module imports
remain supported on older deployments. Local Fluid development may point
`MEMBER_DROPLET_SDK_URL` at a built standalone SDK bundle; it is deployment config,
not an extension setting or browser-provided destination.


### Mist and AI-agent authoring workflow

The signed-data guide's AI section joins registration, backend verification,
extension authoring, installation, placement and live verification. It is an
authoring recipe, not a new Mist tool or a guarantee of deployed availability.
The example operation names and response fields are application-owned. Reuse
the backend verifier and lifecycle-aware section example rather than introducing
a parallel authentication or SDK-loading implementation. Link the existing widget
and extension AI briefs to this section so an agent following either path sees
the private-data requirements.

Scoped reference-pending registration example: the user explicitly requested a
workflow Mist can use to create Droplets and sections. The minimal creation
payload is therefore included alongside the previously authorized unsynced
upload recipe, pending a generated Droplet-management reference. Evidence:
Api::Droplets::CreateAction requires a nested droplet hash with name/embed_url
and accepts widget_data_url; DropletBlueprint's create view returns uuid and
webhook_secret. Ordinary views do not return that secret. The recipe does not
claim creation activates or installs a Droplet, and does not reproduce the old
general creation guide's illustrative top-level payload or credential exchange.

Semantic checks also use Themes::Import::ExtensionTemplates for package layout,
LiquidTags::DropletDataAttributes for root metadata, and SDK query-client.ts for
query, destroy and onInvalidate behavior. Theme sections are not sandboxed widget
packages. The global bootstrap imports only the SDK; the extension still owns
its script and presentation. No environment flag, deployment, installation or
live backend is changed by this documentation update.


Member-storefront gate alignment: the signed-query endpoint inherits the existing
MEMBER_STOREFRONT check from Site::Members::Api::BaseController, and the global
loader uses that same gate through Themes::MemberStorefront.enabled?. There is
no additional Droplet data flag. Account-host, live-session, site access, CSRF,
installation, extension publication and backend verification checks still apply.
Disabling MEMBER_STOREFRONT disables the member storefront and this connection
together. Publish this wording with the matching gate-alignment Rails deployment.


### Existing Mist secret provisioning

The signed-data guide distinguishes hosted Mist attachment, external hosting and
local development. This is existing infrastructure, not a new secret mechanism.
Evidence in fluid-commerce/fluid: `Mist::DropletEnvBackfiller#sync` maps the
Droplet's webhook_secret to FLUID_DROPLET_SECRET and FLUID_WEBHOOK_AUTH_TOKEN,
and its uuid to FLUID_DROPLET_UUID. The integration-points controller syncs before
persisting the attachment and then calls enqueue_redeploy; the latter queues
only with github_repo_id present. Do not promise a redeploy without that condition.
The shared `Droplet::DataClient` signs with that same webhook_secret.

Mist desktop's list_mist_env_vars exposes keys/targets/managed status rather than
plaintext values; set_mist_env_var rejects managed keys. The CLI's
`packages/cli/mist/src/commands/env/pull.ts` explicitly skips managed variables
and encrypted values, preserving locally maintained entries. Therefore hosted
provisioning must not be described as automatic local secret delivery. Independent
hosting still requires secure provisioning of the creation response's secret.
The verifier example remains hosting-neutral; Mist authors pass the managed
FLUID_DROPLET_SECRET value and do not generate a second signing key. No live
secret values were read or changed to verify these claims.


Signature verification reuses the existing public verifySignature export from
@fluid-app/droplet-sdk. Evidence: packages/platform/droplet-sdk/src/signatures.ts
and src/index.ts, plus the published 0.2.4 package. The verifier accepts byte
buffers, checks HMAC-SHA256 over timestamp-dot-body with constant-time comparison,
rejects a missing secret, and defaults to a 300-second absolute freshness window.
Use the low-level verifier rather than withFluidWebhook, whose event routing and
per-company/bootstrap secret selection are inappropriate for member-data queries.
The example rejects invalid signatures before parsing or accessing member data.
It intentionally leaves operation validation and member authorization to the
application, as described immediately below. No signature format, request
envelope or SDK API is added by this documentation change.

## Storefront guides — resource-generic restructure (2026-09-29)

The five storefront pilot guides under `api/guides/` (find-and-create
categories/collections, rename-publish-and-schedule, country-availability,
category-hierarchy, translate-resources) were retired and replaced by a
**Storefront guides** group in the Documentation tab (`storefront/*.mdx`). The new
guides describe all eight v2026-04 storefront resources generically and split out
only what is resource-specific (`storefront/resources.mdx`,
`storefront/category-hierarchy.mdx`). Their 304 claims were removed and the new guides
were re-extracted blind under `sf-*` prefixes. The old URLs redirect
(`permanent: false`) to their nearest replacements.

Behavior was re-verified against the Rails implementation on `origin/main`
(`eaaf49469a`). Four earlier guide statements were wrong there and are superseded — do
not restore them:

- **Public show is looser than public list for every resource.** Lists return live rows
  only. Show-by-slug also returns draft, scheduled-before-`publish_at`, and inactive rows,
  with `seo.indexable: false`. Show returns `404` only for archived or deleted rows
  (products, categories, collections, posts) or deleted rows (pages, media, playlists,
  enrollment packs, which have no archived state). The earlier "a non-live category
  returns 404 on its public slug" is wrong. So is the overview's "404 for non-public
  resources". Integration tests pin the looser behavior.
- **Renaming does not regenerate an existing slug** — except on pages, whose slug follows
  the title unless `custom_slug: true`. The earlier "an auto-generated slug regenerates on
  every title change" is wrong for every other resource.
- **An unsupported `lang` is ignored on reads.** Only writes return `422`. A missing
  translation falls back to its `en` value.
- **SEO nested writes replace without `id`.** The SEO association accepts nested
  attributes without `update_only`, so `search_engine_optimizer_attributes` sent without
  the record's `id` builds a replacement record, and omitted fields reset. The SEO guide
  tells integrators to send `seo.id`.

The published `storefront-v2026-04` prose repeated the first two errors, and two
company `.../products` operations lacked `security`. Corrections are staged upstream on
the `docs/openapi-api-host-servers-main` branch. Until they sync, generated pages may
still show the old wording; the guides follow the implementation.

`api/agent-signup.mdx` sat in the API Reference **Overview** group beside
`api/overview.mdx` and `api/authentication.mdx`. It moved to the **Guided setup** group on
2026-10-01 (see the agent launch guide entry). Like those pages, it is not in the
registry. It documents `POST /api/company` (`company-v0`, unauthenticated). It
deliberately omits bot-protection field names, rate-limit numbers, and the per-recipient
confirmation window: they help an abuser, not an integrator. The upstream spec entry for
that operation is being tightened in the same branch.

### Storefront guides — metafields and FairShare SDK (2026-09-29)

Two guides were added to the storefront group, `storefront/metafields.mdx` and
`storefront/fairshare-sdk.mdx`, and verified against `origin/main` of the Rails
monorepo and of `fluid-fairshare`. Durable decisions:

- **Metafield writes follow one contract on six resources.** On categories, posts, pages,
  media, playlists, and enrollment packs, `metafields_attributes` upserts by
  `namespace` + `key`. Sending nothing, or `[]`, changes nothing. `_destroy: true` still
  requires `value` and `value_type`. **Collections** and **products** don't follow that
  contract on v2026-04: collection writes fail, and product writes can only add. The guide
  states this as a current limitation. Don't document `id`-based metafield updates —
  stored metafields have no `id`.
- **A product translation PATCH is not text-only.** It applies every field sent except `metafields_attributes` and `images_attributes`, which it ignores on the product and on its variants (fluid PR #33870). The
  other seven resources are text-only. The translations guide and the upstream spec now
  say so.
- **The SDK is loaded by an auto-created global embed**, not by root themes. A second copy
  can double-fire declarative add-to-cart.
- **Attribution comes from the page URL** and attaches to the cart **at creation**. Item
  adds don't re-attribute. A cart created on `/home/...` by a visitor without FairShare
  credit has no rep; a visitor a member already credited keeps that member's credit
  (amended 2026-10-04, see the FairShare credit model entry below).
  `data-*` overrides are first-present, not first-valid, and are remembered in browser
  storage. The server looks `data-share-guid` up as a **username**, so UUID examples
  were removed from the SDK pages.
- **The media widget is broader than the public list.** It renders any non-deleted medium
  or playlist by id or slug, including drafts and restricted media.

Corrections made to unregistered pages in the same change: `sdk/overview.mdx`,
`sdk/installation.mdx`, `sdk/cart-api.mdx` (opening the cart after an add is the
default), `migration/server-side-attribution.mdx`, and `themes/supported-paths.mdx`
(`/search` is not a page; the playlist and enrollment index routes redirect to `/`, which
carries no credit segment; product detail is by slug).

### Storefront guides — translatable metafields (2026-11-16)

`storefront/metafields.mdx` gained a **Translate metafields** section, and
`storefront/translations.mdx` points to it. Behaviour was verified against `main` of the
Rails monorepo (`51dcf7fdb6a`) and the synced `storefront-v2026-04` spec. Durable decisions:

- **Metafield values are the exception to "no separate translations endpoint".** A text
  metafield whose definition is translatable has its own five company operations
  (`/api/v202604/company/metafield-translations`, `/catalog`, `/export`,
  `/ai-translate-missing`). The generated reference pages sit under the
  `metafield-translations` tag. A translation PATCH still ignores `metafields_attributes`.
- **The company endpoints answer `404` while the company's release gate is off.** The
  guide says "release gate" and never names the flag key. Public reads then return the
  original values.
- **Fallback order for a shopper read:** the translation in the requested language, then a
  usable English translation, then the original. A blank translation, and a list with
  another item count or a non-list, is unusable. An outdated translation (its stored digest
  differs from the original's) still shows. The store's default language, and a record with
  no value for the field, never show a translation. English is a fallback only when it is
  one of the store's non-default languages, so a store whose default is French falls back to
  English, then to French.
- **Which public reads translate:** the public product reads (list and by slug, including
  each variant's `metafields`), the category and collection product lists, and theme pages
  for products, variants and enrollment packs. The public enrollment pack endpoints and the
  company endpoints return stored values. The enrollment pack claim comes from reading
  the code, not a browser check; recheck it if the enrollment pack serializer changes.
- **The catalog, export and AI run cover Product fields only.** Variant and enrollment pack
  fields use the read and save operations. The AI run needs update permission on products
  and the permission `POST /api/v202604/ai/translate` needs. The guide doesn't name that
  endpoint or its permission key, because it has no published reference.
- **A save purges cached pages about five minutes later.** The guide says translations
  show on cached pages after about five minutes.
- **The definitions API is not published.** `admin-v2` carries only the `translatable`
  schema field, so the guide points to the admin switch and never hand-writes a definitions
  path.
- **Liquid paths in `themes/theme-variables.mdx`** (not a registered guide) are limited to
  the two paths verified in a rendered page: `product.metafields.<namespace>.<key>` and
  `v.metafields.<namespace>.<key>` inside `product.variants`. Enrollment pack and
  page-builder setting paths are left out until rendered.

### FairShare credit model — established, then kept (2026-10-04)

The docs owner's model of rep credit is authoritative for every page:

- A visit to a member's credit path (`/<username>/...`, a rep subdomain, or a `username` /
  `referral` query parameter) that the SDK logs **establishes** that member's credit.
- The member **keeps** it. FairShare's tracking (cookies, browser fingerprint, and similar
  signals) carries it across later pages and visits, including `/home/...` pages, custom
  routes, and marketing URLs that redirect, such as `/tv-offer`.
- Non-credited pages, redirects, and marketing URLs establish no new credit and **never
  remove** existing credit. Don't write that they "lose", "drop", "strip", or "remove" it.
  The CDN doesn't strip credit or the `username` / `share_guid` parameters.
- When a credited visitor later lands on a different member's credit path, the admin's
  **Shared links (multi-rep)** setting (first touch, last touch, most activity) decides
  commission. Don't document a fixed precedence or a credit duration.
- Members share credit paths; marketing and legacy URLs serve orphaned customers.

`concepts/fair-share.mdx#how-credit-is-established-and-kept` is the single canonical
explanation. Other pages link to it instead of restating it.

Code evidence (`origin/main`, 2026-10-04): the SDK writes the server-resolved affiliate to a
`fluid_affiliate` cookie and never clears it when a later page resolves no rep, so hydration
keeps showing the member on `/home/...`. `getAttribution()` and the attribution sent at
cart creation reflect only the current URL (or an override), so a cart created on
`/home/...` carries no rep of its own. The order's rep is then resolved server-side from the
session's earlier credited visits, under the company's first/last/most-touch setting. The
cross-session carry and the fingerprint's role are the owner's statement; the traced
order path links visits by session, and is noted for the owner rather than documented.

## API Reference sidebar — generated sections (2026-09-29)

The API Reference tab is organized into sections that mirror Fluid Admin (Storefront,
Commerce, Checkout, Members, People, Payments, Website, Content and tools, Analytics,
Settings, DAM, FairShare SDK, Developers) rather than one group per spec.
`eval/generate-api-nav.mjs` builds those groups from the synced specs using the ordered
rules in `.github/api-reference-nav.json`. The hourly sync reruns it with every spec
change, and `validate.yml` fails a PR whose `docs.json` doesn't match. Change placement
in the rules file, never in `docs.json`. The groups `Overview` and `Portal & Widgets`
stay hand-edited.

- **URLs are unchanged.** Each endpoint's page URL is still derived from its tag and
  summary. Before and after the switch, the same 691 pages loaded. `company-v0` pages
  keep their `/api-reference/company-v0/` prefix because they are referenced from a
  group that carries the spec's `directory` setting — the "Legacy (v0)" child group.
  A file-prefixed reference would drop the prefix.
- **Placement rules.** Every `/api/checkout/` endpoint goes in Checkout, including the
  shopper's own account, subscriptions, and directory. Members holds only the
  member-called `/api/member/` routes (identity, memberships, team; every member area
  since 2026-10-07, see **Member API overview covers every member area** below). Company-side member
  administration — member management, member types, genealogy trees, and the legacy rep
  endpoints — goes in People, under "Members". Say "members", not "reps", in section and
  group names.
- **Duplicate tag+summary pairs share one URL.** Mintlify fails the build when two
  sidebar entries resolve to the same page, so the generator keeps the first and warns.
  Upstream fixes are staged on `docs/openapi-api-host-servers-main`:
  - The seven storefront Lighthouse and compliance summaries per resource.
  - The Public SDK "Flag a cart as enrollment eligible" summary.
  - The media watch GET summary.
  - The member move-job read summary.
- **Follow-up when those fixes sync.** Add `permanent: false` redirects from
  `/api-reference/company/{latest-lighthouse-result,trigger-a-lighthouse-scan,
  latest-compliance-result,trigger-a-compliance-scan}` to their `-for-a-category`
  successors. Those were the pages that existed before.
- **Unsorted endpoints.** An operation no rule places is published under
  "Unsorted endpoints" with a warning. Add a rule rather than leaving it there.
- **Member APIs.** `member-people-v2026-10` and `genealogy-v2026-10` are now synced.
  `api/member-apis.mdx` explains them. Member-type CRUD (`/api/v2025-06/member-types`)
  is being moved upstream from the unsynced admin spec into `members-v2025-06`, and a
  rule places it under People → Member types.
- **DAM** has one hand-written page, `api/dam-upload.mdx`, for
  `POST https://upload.fluid.app/upload`. The upload service has no OpenAPI spec, so
  this is a deliberate exception to "no hand-written per-endpoint contracts" until one
  is published. The page covers only server-side multipart file uploads with company or
  partner tokens. URL import is left out until its SSRF fix ships. The raw DAM asset
  endpoints are excluded from the sidebar.
- **Private uploads** (2026-10-24) have a second hand-written page, `api/private-uploads.mdx`,
  for the same service's `POST /api/company/v2026-10/private-uploads` and
  `POST /api/member/v2026-10/private-uploads` (file-upload-serverless#8). Same exception
  and reason as the DAM page: the upload service has no OpenAPI spec. The member example's
  follow-up call, `PATCH /api/member/v2026-10/me` with `avatar_upload_id`, links to its
  generated page instead of restating it. The page covers server-side company and partner
  tokens and members' own tokens; `pub-` tokens are left out because the upload service
  calls Fluid server to server, so a public token's domain allowlist is not applied there.

### Settings and admin specs synced (2026-09-30)

`settings-v0` and `admin-v2025-06` were added to the sync so that the API reference
covers the admin's Settings pages and the admin-only resources: brand guidelines,
checkout settings, countries, warehouses, promo codes (`discounts`), shipping methods,
sitemap, points, price types, sales channels, and tokens. A scoped `AGENTS.md` exception
covers the generated `admin-v2025-06` and `members-v2025-06` pages. The admin spec's
superseded storefront operations, its Lighthouse and compliance scans, and its
rep-facing `users` API are excluded by `.github/api-reference-nav.json`. Upstream, on the
same Fluid branch:

- Both specs lose the `{company}.fluid.app` server.
- Ten duplicate admin summaries are renamed: shipping methods and rates, the `PUT`
  aliases, company email settings, and the company subscription list.
- Member types are removed from the admin spec, now that they live in
  `members-v2025-06`.

### Unpublished groups, Messaging, Events, and My Site (2026-09-30)

- **Unpublished on request.** These are excluded in `.github/api-reference-nav.json`,
  not merely hidden, so the site builds no page for them:
  - leads and visitors;
  - the auth spec's authentication, single sign-on, social sign-in, and token-exchange
    operations (multi-factor authentication stays);
  - trainings, announcements, widgets, explore and pins, comments, and notifications;
  - shop;
  - Checkout's member directory (`/reps`, `/users`).

  The `docs.json` AI instructions no longer describe them. They still exist in the
  published specs on the GCS mirror, which Fluid owns.
- **Messaging** is a section of its own and holds company messaging only.
  - `messaging-v1` (`/api/v1/messaging`) is a signed-in user's inbox on a banned legacy
    path, so it isn't published.
  - `internal/member-storefront-messaging-v0` is internal, cookie-authenticated, and
    doesn't parse.
  - Member messaging waits for a member-API messaging resource. (Superseded: member
    messaging is `member-messaging-v2026-10`, under Member API → Messaging since 2026-10-07.)
- **Events.** The calendar events CRUD (`/api/company/events`) is documented in
  `webhooks-v0` under the `company-events` tag. It is placed under Content and tools →
  Events, not Settings. Moving it to a content spec upstream would be cleaner.
- **My Site** (Website) holds company-side My Site management only:
  - the company default My Site (`content-v0`);
  - My Site themes (`themes-v0`);
  - a member's links (`/api/users/{user_id}/links`, users permission).

  Those two specs are synced but publish only these operations. The member's own
  `/api/mysite` settings are excluded. `POST /api/user_companies/{company_id}/
  replace_with_default_mysite` exists in routes but has no spec, so it needs one upstream
  before it can appear.

## Onboarding API adopted for the agent launch guide (2026-10-01)

`onboarding-v0` (`api-reference/onboarding-v0.yaml`, `info.title: Fluid Onboarding API`)
now syncs from the mirror. It is the API behind **Settings → Onboarding**, the Fluid
Payments onboarding form, and the API the `fluid payments onboarding` CLI plugin calls.
It was never deliberately deferred. Its sidebar rules put `onboarding_info`, `entities`,
`owners`, `bank_accounts`, and the company-scoped `company_countries` under
**Payments → Payments onboarding**, and the four `/api/companies/set_*` operations under
**Settings → Company**.

This supersedes the payments onboarding guided setup's note (item 14 of its upstream
spec gaps) that the onboarding form's operations "aren't in any synced spec yet". That
guide may now link the generated reference from its **Use the API directly** section.

Verified against `origin/main` of the Rails monorepo:

- **The onboarding update is a partial write.** Omitted top-level fields are left
  alone, and `underwriting_info`, `data_migration`, and `onboarding_steps` merge into
  what's stored. An optional `onboarding_info_version` turns a write built on a
  superseded revision into `409`.
- **Submitting needs a person.** The update stamps the calling user as the signer of the
  steps audit and the terms acceptance, and a company API token has no user. With a
  company token, the CLI's `submit` changes nothing and returns `ready_to_submit` with a
  `submitUrl`, the admin's onboarding form, where a person submits. Writes that don't
  touch those fields work with either token.

### Agent launch guide (`api/agent-launch.mdx`)

The guide sits right after `api/agent-signup.mdx` in the Developer Platform **Guided setup**
group, after `setup/overview`. Both moved there from the API Reference **Overview** group on
2026-10-01, and their URLs didn't change. Like agent signup, the guide is not in the claims registry. It sequences the guided setups rather than
restating them: Connect (Exigo, InfoTrax, ByDesign, Pillars), payments onboarding, open a
country, add a language, the TikTok Shop, Meta, and Google Merchant Center channels, and
custom domain, plus create a page. All of them landed in #101. Step details, commands,
and contracts stay on those pages.

The agent prefills payments onboarding, and the merchant provides owners, bank accounts,
and documents and submits. An existing sales-channel account needs the merchant to approve
Fluid in a browser, through the channel guided setups.

**Fluid sets up sales-channel accounts from the onboarding form, as an opt-in.** When a
merchant has no TikTok Shop, Meta, or Google account, Fluid's team can create them from the
business details in the payments onboarding form. It's an optional service the merchant
opts in to, not a default. This is a service Fluid provides, confirmed by the docs
owner on 2026-10-01. It's not an automated code path, so don't look for it in the
onboarding or channel code, and don't remove the claim because the code doesn't show it.
The channel guided setups cover connecting accounts the merchant already has.

One product claim comes from the requester, not the implementation, and is open for
confirmation on PR #90: a merchant can build and preview a store before adding a card at
**Settings → Billing**. Nothing in the code gates going live on a card.

**CLI signup and product create (2026-10-22, ENG-2404).** Step 1 installs the CLI first and
signs up with `fluid signup` (`@fluid-app/fluid-cli` 0.1.121 and later), which makes the same
`POST /api/company` call once and prints `company.id`, `company.fluidShop` and the two
`fluid login` steps. `api/agent-signup.mdx` points to it and keeps the raw call. Step 5's
product row names `fluid products create` (`@fluid-app/fluid-cli-products` 0.1.0, added to
the install line), which prices one master variant and leaves the product a draft unless
`--publish`. Both were checked against the fluid monorepo's `packages/cli/core` and
`packages/cli/products` at the published versions. Step 8 still walks through the test order
by API: `fluid payments test-order` lands in the payments plugin and is named here once it
is on npm. In `api/guides/headless-commerce.mdx`, the set-address example now sends `name`:
the v2026-04 address endpoint permits `name` and drops `first_name` and `last_name`
(`carts_controller.rb` `address_params`); claim `headless-091`.

**CLI test order (2026-10-23, ENG-2404).** Step 8 now leads with `fluid payments test-order`
(`@fluid-app/fluid-cli-payments` 0.1.148 and later, already in the install line), and keeps
the headless guide's API walk-through for agents without the CLI or signed in with an API
token. What it says was checked against the payments plugin's README "Test order" section and
`packages/cli/payments/src` on the fluid monorepo's main: it refuses unless every payment
method the cart offers is a Bogus test card on one payment account, and re-reads the cart
before completing (`PAYMENT_ACCOUNT_CHANGED`); the buyer is the signed-in person, so a company
API token gets `PERSON_SIGN_IN_REQUIRED`; `--accept-agreements` records the store's required
agreements as accepted by that buyer (`AGREEMENTS_NOT_ACCEPTED` without it); the order is real
(email, webhooks, inventory, sales reports until refunded); and `ORDER_OUTCOME_UNKNOWN` means
check the admin before running it again. `skill.md` gets a matching Test order bullet.

**Agreements before the flag (2026-10-26, ENG-2404, review of #188).** Step 8 and `skill.md`
now run `test-order` without `--accept-agreements` first, so the agent sees the titles in the
`AGREEMENTS_NOT_ACCEPTED` refusal and reads them to the merchant before rerunning with the
flag; with `--yes` the confirmation that also names them is skipped. The refusal comes only
when the store has required agreements (`test-order.ts` `agreements.length &&
!opts.acceptAgreements`); with none, the first run places the order, and the guide says not to
run the second.

## Sitemap, custom routes, and redirects (2026-10-04)

**2026-11-15 update:** `help/admin/url_redirects.mdx` was removed, and `/help/admin/url_redirects` redirects to
`/help/admin/sitemap#redirect-a-url`. Redirects are documented only as custom routes whose override is
**URL Redirect** on the Sitemap screen (the status is now `301` or `302`; see the 2026-11-16 entry below).
The legacy URL Redirects screen (`/url_redirects`, `Middleware::Redirects`, `301`) still exists in fluid and
still answers first, but don't document or recommend it. Mention it only as "an older redirect saved on the
same path may answer first" for troubleshooting. ~~The drawer's **Redirect Type** 301/302 select renders only for
a `Redirect` resource type, which the form never sets, so it never appears; don't document a 301 choice.~~
**Superseded on 2026-11-16:** fluid #34333 (`aeedd6d86a5`, merged 2026-11-15) gates the select on the
**URL Redirect** override (`overrideType === REDIRECT_OVERRIDE_TYPE`, from `default_resource_type`
`ExternalUrl`), defaults it to **Permanent (301)**, and the storefront router serves the saved status. Checked on
fluid `origin/main` `d77346970dc`. Document the 301 or 302 choice; see "Legacy `/api/redirects` unpublished
(2026-11-16)". The bullets below that recommend the URL Redirects screen are superseded.

`help/admin/sitemap.mdx`, `help/admin/url_redirects.mdx`, and `themes/custom-routes.mdx`
were added and verified against `origin/main` of the Rails monorepo and `apps/fluid-admin`
(`b26e25102b`). They aren't in the registry. One bullet in `storefront/fairshare-sdk.mdx`
was added with claim `sf-fairshare-078` (`-079`, on redirect query strings, was dropped on
2026-10-04 with that clause). Durable decisions:

- **Recommended pattern: redirect marketing and legacy URLs.** A URL such as `/tv-offer`
  serves customers without a rep, so it gets a redirect to the product or page. (Superseded:
  it's a custom route on the Sitemap, `301` by default, not the URL Redirects screen. See the
  2026-11-16 entry.) Members share credited `/<username>/...` paths from the mobile app or
  their own links. Don't document adding rep credit to a marketing URL, and don't tie the
  redirect's query-string behavior to that pattern. Non-credited routes are the option only
  when the address must stay in the address bar.
- **Credit wording follows the owner's model.** Non-credited routes and redirects establish
  no credit; a visitor a member already credited keeps that credit. Never write that a route
  or redirect loses, drops, or strips credit, and don't present the query string a redirect
  doesn't forward as a credit risk. The two verified risks are the `404` at
  `/<username>/<non-credited-path>` and the username/route collision, which credits the
  matching member for the route's visits.
- **Per-country targets need country routes.** Redirects have one target (optionally one
  domain, API only). Country-route redirects are `302`.
- **Country detection is `?region=`, then the country in the `fluid_locale` cookie, then
  geolocation headers, then the company default, then `US`.** An internal design doc names
  a `fluid_country` cookie; the router doesn't read it. Don't document it. Don't claim how
  the CDN treats `?region=` — that's unverified.
- **The URL Redirects screen isn't in the admin sidebar.** It's reachable at
  `/url_redirects` and through the admin search, which lists it as **Url Redirects**. The
  page header says **URL Redirects**, which is the `sidebarTitle`.
- **Current behavior documented as such** (fixes pending in fluid; update the pages when
  they ship): the custom-route drawer's **Include in Sitemap** off also deactivates the
  route; the sitemap lists credited custom routes at `/<path>` instead of `/home/<path>`;
  redirects and `302` route rules don't forward the query string; redirect lookups are
  cached per path and host for up to 30 days and saving a redirect clears a different
  cache key, so changes can lag; the drawer offers **Post** and **Playlist** overrides that
  the API rejects.
- **Product decisions documented as current behavior:** the Fair Share option on country
  routes has no effect, and username/route collisions aren't prevented.
- **Generated pages linked by current URL.** fluid#24889 renames the five theme region rule
  operations; a separate docs PR adds `permanent: false` redirects from the old URLs.

## Navigation APIs told apart (2026-10-04)

Fluid has three navigation APIs, and the reference didn't say which was which. They are now named
consistently, in the specs (fluid#24884), the sidebar, and AGENTS.md:

- **Website navigation menus** (`content-v0`, `/api/menus` and `menu_items`): the storefront's
  navigation bars, footers, and other site menus. Website → **Navigation menus**. They were hidden by
  the `content-v0` exclude rule, whose comment wrongly called them superseded: `storefront-v2026-04`
  has no menu paths. The `docs.json` AI instruction that said they weren't in any synced spec was
  also wrong. Both are corrected.
- **Mobile app navigation** (`mobile-v2`, `/api/v2/mobile_navigations`): the Fluid mobile app's
  navigation. Mobile app → **Navigation**. `mobile-v2` now syncs, but its `mobile-pages` tag stays
  excluded: none of its 21 operations has a description, and most summaries are machine-generated
  ("Explore explore"). Publish it once the spec describes it.
- **Portal navigation** (`fluid-os-v0`): a portal definition's navigation. Each has a `platform` of
  `web` or `mobile` (`FluidOS::Navigation` `enum :platform`), which the profile importer describes as
  "browser or mobile". The docs don't say that `mobile` means the Fluid mobile app, because the code
  doesn't establish it.

Two list operations get narrow offset-pagination exceptions in AGENTS.md, verified against Rails:
List website navigation menus and List mobile app navigations
(`.page(page_param).per(records_per_page)`).

Generated tags keep their hyphens apart from case folding, so `fluid-os - navigations` serves at
`fluid-os--navigations`, with two hyphens. Check the live sitemap before writing a redirect to a tag
with punctuation: four guessed variants failed the broken-links check before the sitemap showed the
real one.

## FairShare credit across domains and browsers (2026-10-05)

The docs owner confirmed both: **credit carries across domains, but not across browsers.** A shopper
credited by a member's link keeps that credit on the company's other domains and at checkout, in
the same browser. Opening the store in another browser or on another device doesn't carry it. This
supersedes the earlier "browser storage doesn't cross domains, so keep shoppers on one domain"
guidance. Browser storage itself is still per domain, and so is the cart, which reaches checkout
through its token. Credit is the part that carries. `concepts/fair-share.mdx`,
`platform-overview.mdx`, `concepts/we-commerce.mdx`, and `storefront/fairshare-sdk.mdx`
(`sf-fairshare-081`) say so. The fingerprint's role in deciding credit is still unconfirmed by code;
the docs keep the owner's wording ("cookies, browser fingerprint, and similar signals").

## Checkout forms (2026-10-07)

`guides/checkout-forms.mdx` is gated against `checkout-v2026-04` (prefix `checkout-forms`).
`help/admin/forms.mdx` documents the admin's `/forms` screen and sits in a new Help Center
**Content** group, mirroring the admin sidebar's **More** > **Content** section. Durable
decisions, all verified against the implementation rather than the spec:

- **Forms are enrollment-only and country-scoped.** An enrollment cart gets every active
  Post Purchase form whose countries include the cart's country. Nothing links a form to an
  enrollment pack, member type or product, and a regular cart never gets a form. So a
  "How did you hear about us?" question on a regular checkout isn't possible with forms; the
  pages point to a General form shared by link instead. Do not document per-pack or
  per-member-type forms until the product ships them.
- **After payment is the current behaviour, not a universal one.** New forms can only be
  General or Post Purchase. Pre Purchase is retired for new and updated forms, but an existing
  Pre Purchase form is still evaluated and asks before the order is placed. The pages say so.
- **The order, not the form, makes the member.** The order is placed and the enrollment
  member is created before the form appears; the form only decides whether the enrollment is
  complete (reminders, the member-record copy of the answers, and the completion webhook).
- **Update enrollment field answer takes the field id (fixed in fluid#25248).** The PATCH
  action used to resolve `{field_id}` as the saved answer's `field_answer_id`, against the
  spec. It now takes the field's `id`, like submit, updates the enrollment's latest answer
  to that field, and returns `404` when the field has no answer yet. The legacy answer-id
  route is unchanged and stays undocumented. The guide says so (claims
  `checkout-forms-028`, `-029`, `-107`, `-108`); the synced spec's description matches.
- **General forms can hold enrollments open.** Completion counts every active form for the
  country, while hosted checkout renders only `post_purchase` fields. Documented as a gotcha;
  revisit if the backend scopes completion to Post Purchase forms.
- **The forms admin API stays undocumented.** `forms-v0` is not in
  `.github/synced-api-references.json`, so no generated page exists to link. The pages say the
  API Reference doesn't publish form management yet and do not hand-write `/api/forms` paths.
  This does not change the 2026-09-28 decision to keep `/api/public/forms` removed.

## Forms API adopted (2026-10-07)

`forms-v0` (Fluid Forms API, `/api/forms/*`, 20 operations) now syncs from the mirror. It is the
admin's More → Content → Forms, so its operations sit in Content and tools → **Forms**, through one
spec-wide rule in `.github/api-reference-nav.json`. The upstream spec was described end to end first
(fluid#25245): all 20 operations, 27 parameters, and 194 schema properties, verified against the Rails
forms actions, models, and serializers and against the admin's form builder.

- **Pagination.** Four list operations use offset `page` / `per_page`, verified against the Rails
  actions: List forms, List form elements, List form respondents, and List incomplete enrollees.
  AGENTS.md names each generated page, and `eval/check-hosted-docs.mjs` sanctions `per_page` on those
  four pages only. No other Forms page, and no hand-written prose, inherits the exception.
- **Legacy markers.** The spec names no `v2025-06` path. Where it sends public respondents elsewhere,
  it names the Fluid Public SDK API's token-addressed forms operations instead of typing their path,
  so no Forms page needs the Public SDK version sanction.
- **Not a successor for `/api/public/forms`.** The Forms reference is the company-side admin API.
  It doesn't change the 2026-09-28 decision above, and the sunset form-by-ID response's
  `successor-version` header is unaffected.
- **Known spec gaps, reported upstream rather than restated here.** The create request body is drawn
  flat, though the API reads it under `form`. List forms and List form respondents declare no query
  parameters, and their `pagination` schema lists `next_page` / `prev_page`, which aren't returned. The
  statistics `id` parameter is marked required but ignored. Embed settings has no request body schema.
  The descriptions say how each actually behaves; the structural fixes need a contract change upstream.

## Forms API walkthrough (2026-10-07)

`guides/checkout-forms.mdx` gained **Build a form through the API**, and
`setup/open-a-country.mdx` now says how to turn the atlas's enrollment fields into a form and what
`--legacy-defaults` adds. This supersedes the "forms admin API stays undocumented" bullet above.
Verified against the Rails forms actions and models, the admin form builder, hosted checkout's
enrollment renderer, and the canonical country rows:

- **Country IDs.** `country_ids` holds Fluid catalog country IDs (access countries), read from
  each company country's `country.id`, never the company country's own `id`. Germany is `74`,
  the United States `214`, Canada `35`. The open-a-country example used `81`, which is Guam; it
  now uses `74`.
- **Updates come from `form_components`, not List form elements.** Responses annotate each
  component with its active element's `id`; List form elements also returns deactivated
  elements and doesn't mark them. The guide says so instead of the "list elements" approach.
- **`is_form_field` is load-bearing.** Enrollment fields are only elements with
  `is_form_field: true`; the API doesn't default it. Every example sets it.
- **The create body is shown nested under `form`,** which is what the API reads. No mechanical
  `example` claim covers it, because the spec draws the create body flat (known gap above).
- **`--legacy-defaults`** (`seed_legacy_defaults`) adds, for US, CA, MX, ES, DE, TR, AU, NZ and
  PH only, the country's checkout and enrollment agreements (active, `<title> - <country>`) and
  an active Post Purchase `<Country> Enrollment Form` with required fields; for Japan one
  inactive email marketing consent agreement; otherwise nothing. Japan's overview-document
  (gaiyo shomen) form is created whenever the country requires it, flag or not; not documented.
- **Atlas component mapping** follows the admin builder's mapping, since the atlas `component`
  names are the builder's component names.
- **`fluid countries forms` is step 6 of Open a country (2026-10-07).** Merged in fluid#25342
  and published in `@fluid-app/fluid-cli-localization` 0.1.6, checked on npm before it was
  documented. Verified against the merged command, its report and plan code, and the plugin
  README: read-only by default; `--create --yes` makes `Enrollment - <Country>` as a draft
  (`--activate` publishes it) or adds only missing fields, sending existing components back
  with their ids; `--form <id>` takes only a Post Purchase form for that country alone;
  forms shared with other countries are never changed; reps-only (`requiredFor`) fields,
  SSNs and value fields labelled as ID, tax, bank or card numbers or passwords, and
  multiple choices without options are left `byHand`. `status` gained the `enrollment_form`
  check and an `enrollmentForm` block, and `byHand.enrollmentFields` now lists only what the
  command leaves to a person. The atlas component mapping moved to **Use the API directly**,
  with the plugin's `puck_type` values; it no longer lists an SSN mapping, because the
  command never creates one. Claims `open-country-034` to `-060`.
  
## Theme error pages (`themes/error-pages.mdx`, 2026-10-04)

`themes/error-pages.mdx` documents the `error_page` 404 and 503 templates. Like
`themes/theme-variables.mdx` and `themes/developer-guide.mdx`, it isn't in the claims
registry: it asserts no API path, parameter or status-code contract, only storefront
rendering behavior. Each claim was checked against `origin/main` of the Rails monorepo
(the error renderer, the errors routes, the theme region router, the CDN function and
the Base root theme) and of fluid-admin (template grouping, type labels and template
actions). Re-verify against both before changing a behavioral claim.

Durable decisions:

- **Lookup is by name on the active theme, or the previewed one.** The template must be named `404` or `503`,
  be the active default for that name, and have a published version. A template named
  `default` never renders. Defaults are scoped by name, so the 404 and 503 defaults are
  independent. Region rules don't apply. Since fluid#24895, a preview
  (`preview_theme_id`, the preview cookie, or the `X-Fluid-Theme` header `fluid theme dev`
  sends) renders the previewed company theme's template; when it has none, the static page
  renders, not the active theme's.
- **Single-segment paths aren't 404s.** `/:credit` matches any one-segment path, so an
  unknown `/spring-sale` renders the home page. The page's 404 table describes
  multi-segment unknown paths, and says so.
- **The fallback status differs.** With no themed 503, an unhandled error returns the
  static page with `500`. The themed page returns `503`.
- **`content_for_header` is head Global Embeds only on error pages.** The renderer skips
  the usual header builder, so there's no title, meta, CSRF tag, Fluid script or theme
  stylesheet. The page tells authors to load CSS and a title from the layout.
- **Mostly English, and `t | default:` falls back (fluid#24897).** The errors controller
  doesn't switch locale, and a missing record's rescue handler runs after the storefront's
  locale `around_action` has unwound, so those render in English. Missing enrollment packs,
  libraries (playlists) and rep sites call the 404 inside the action, so they render in the
  visitor's language; the page says so. For a key no locale defines, `t` now returns
  the `Translation missing: …` text as a value that reads as empty, so `default:` and
  `blank` checks fall through; a filter between `t` and `default:` loses that. Base's 19
  locales gained the five `error.*` keys; existing themes aren't re-synced, so the page
  says older Base copies show the templates' English fallback.
- **CLI push makes each error template its own default (fluid#24898).** The resource
  write now checks for an existing default per name for `error_page`, and skips a
  bodiless error page (a sidecar written before `index.liquid`). Themes pushed before
  the fix weren't backfilled, so the page keeps a note to use **Make Default**. A theme
  import makes each imported template default and publishes it.
- **Missing records render the 404 in place (fluid#24894).** HTML requests (any `Accept`
  listing HTML, or bare `*/*`; `text/html;q=0` counts as rejecting HTML) get the 404
  with status `404` at the original URL, and `request.path` is that URL; other formats
  still redirect to `/404`. `/my/home` and placeholder-username MySite links redirect to
  `/`. Still redirecting, and not documented because theme authors don't style them:
  `/s/:token` share links, the media spam check, and the subscription and conversation
  unsubscribe-token pages.
- **Editor preview links (fluid#24895).** Error-page preview links carry the template's
  `preview_theme_id`, so a draft theme's template previews without a cookie. The 503
  template previews at `/errors/503`, because a static file answers `/500` before the
  app; `/404` is unchanged.
- **Pages a theme can't style** (billing pause, unreachable origin, rate limiting,
  blocked IPs, unknown host) are listed without internals. The billing pause links to the
  Help Center Billing **Status** card. There is no maintenance or password mode.

## Member API overview covers every member area (2026-10-08, revised 2026-10-12)

ENG-2067. `api/member-apis.mdx` said the member API covered only identity, memberships, and team. That
went stale when fluid#24515 added contacts (merged 2026-10-06) and the ten other member specs
were synced on 2026-10-07. Mike's 516c2c9 and 8cee87e (2026-10-09) replaced the Note with an
"Everything else" table, one row and one starting link per area, and dropped One Auth tokens
until they're public. ENG-2067 builds on that table rather than replacing it. It adds a detailed
**Contacts** section, the per-area eligibility rules, the full email-link JWT list, and the team
rules after fluid#25535. `api/company-and-member-apis.mdx` lost the same "profile, memberships,
and team" scope and its "the member's JWT" wording, since a member token isn't a JWT. Neither page
is in the claims registry. Verified against `origin/main` of the Rails monorepo (the member routes,
the member API and team controllers, the credential resolver and its strategies, the access
concerns, the messaging participant rule, and the member move policy) and the eleven
`member-*-v2026-10` specs:

- **Credentials.** The page lists member tokens, member session JWTs, and portal JWTs. It doesn't
  name the identity service's access tokens until they're public (Mike, 2026-10-09). They resolve
  only where an environment setting turns the identity service on. Member session JWTs are read-only.
  Since fluid#31060 a portal JWT can write unless Fluid issued it read-only, and a company
  admin's portal JWT acts as that person's own rep membership. Other admin and impersonation
  credentials get `401`.
- **Email-link JWT.** The member session JWT travels in order and subscription email links.
  Contacts (with their imports, activities, notes, tasks, orders, and subscriptions), groups,
  notes, tasks, messaging, AI conversations, the statistics reads, My Site statistics, push
  devices, and the team list refuse it with `403`. Orders, subscriptions, and the activity feed
  accept it.
- **Eligibility is an allow-list per area, so the page names who is let in, not only who is
  refused** (Otto review on #131, 2026-10-09):
  - The rep member type (or an admin row): contacts, groups, notes, tasks, the team list, and
    messaging, which also needs a messaging identity. A company's own member types are refused.
    For messaging, **Can act as rep** doesn't qualify a type.
  - The member type's **Can act as rep** switch (`rep_eligible`): media, uploads, playlists,
    shares, asset statistics, the AI assistant, and My Site.
  - Every membership can use catalogue search, the dashboard, and the activity feed.
- **Team routes use the member credential resolver for reads too (fluid#25535, merged
  2026-10-09).** Before that, reads went through the older token path alone, and an admin's
  portal JWT or an impersonation JWT could read the team. The 2026-10-08 draft of this entry
  recorded that older behaviour, and so did the draft PR fluid-commerce/mintlify-starter#86. Now
  every team route refuses what the rest of the member API refuses. The one exception is reads by
  a member whose user is also an admin of the company (an owner who is also a rep), with that
  member's own opaque token (`own_token_of_admin_member`). Writes still refuse read-only JWTs with
  `403`. The member's own seat can't be moved, because the move policy needs a positive distance
  from it. Requesting a move needs **Can act as rep**.
- **From #86, still true:** the own-seat rule and the refusal of impersonation credentials.
  **No longer true:**
  - moves with a session or portal JWT (now `403`);
  - admin team reads (refused since #25535);
  - credited orders always hiding the buyer. Buyer details now show when the company's
    contact-visibility policy allows it, and never to the email-link JWT.

  Its `team` / `team-moves` URLs depend on fluid#24340, which is still open. Its AGENTS.md
  surface-first rule and its `pageSlug()` fix stay with that PR.
- **Curly apostrophes stay in slugs.** Mintlify keeps `’` in a page slug, but
  `eval/generate-api-nav.mjs` `pageSlug()` drops it. It affects three member operations:
  `orders/list-the-signed-in-member’s-orders`,
  `subscriptions/list-the-signed-in-member’s-product-subscriptions`, and
  `subscriptions/show-one-of-the-member’s-subscriptions`. A hand-written link to one must use the
  curly form. The generator fix is in #86.
- **One more duplicate summary (ENG-2068).** The member `GET …/subscriptions/{id}/failed-cycle-waiver`
  ("Preview a failed-cycle waiver") shares its tag and summary with Checkout's. The generator
  leaves it out, and `/api-reference/subscriptions/preview-a-failed-cycle-waiver` serves
  Checkout's operation. It needs a unique summary upstream.

### Common Droplet UUID queries and canonical receiver naming (pending deployment)

The preferred query target is the existing public Droplet `uuid`, shared by
member-page browser queries and the canonical Member API. Legacy extension
selectors remain a compatibility path. A UUID target needs no theme extension
or publication; active company installation, Droplet availability/operational
checks and backend read permissions still apply. Browser cookie/CSRF/site and
the existing member-storefront company flag remain required; the Member API
uses its existing member credential policy. This work introduces no new
feature-flag or rollout-configuration prerequisite. Earlier historical notes about
extension-only selection describe the original connection, not this update.

The UUID-aware Liquid tag emits the owning public Droplet identifier alongside
legacy extension metadata only inside a trusted Droplet extension. Native/custom
roots must explicitly configure a known public Droplet UUID; there is no automatic
provider discovery. The browser SDK's `dropletUuid` option maps to the same target.
UUID-target signed bodies omit `widget_type`; legacy extension bodies retain it.
All receivers verify signed identity and operation permissions before returning data.

The canonical receiver name becomes `data_url`. The old `widget_data_url` remains
a deprecated input/output alias backed by the same storage; equal dual inputs are
accepted and conflicting dual values are refused. Existing sandbox receiver
selection is unchanged. Earlier audit notes naming `widget_data_url` are preserved
as historical evidence. Guide examples remain conditional on deployment and
registration read-back, not on a newly configured feature flag.

The exact HTTP request/response contract belongs to generated API references;
this guide supplies workflow and security guidance. Evidence:
common query backend (fluid PR 26995) and
compatible receiver naming (fluid PR 26996).
UUID-aware Liquid metadata and loader adoption (fluid PR 27000)
and SDK UUID support (fluid PR 27002)
are separate browser prerequisites. These links establish intended behavior, not
deployed availability or publication of the SDK 0.12.0 artifact.

## Hosted docs checker realigned with the published API Reference (2026-10-15, ENG-2784)

The 2026-09-30 API Reference regroup published more specs than the hosted checker
(`eval/check-hosted-docs.mjs`) knew about, so its runs failed on decisions rather than on
docs. These are now the checker's rules:

- **The eight `auth-v0` prompts are retired.** The regroup stopped publishing the `auth-v0`
  pages on purpose (auth, SSO, social sign-in, token exchange, MFA), so no page documents
  those operations and every run failed them in both stages. Restore a prompt only if its
  operation is published again.
- **Optional auth is its own expectation.** `public_v2025_06_cart-checkout` declares
  `security: [bearer_auth, {}]` since fluid#24276. A bearer token is accepted but not
  required, so the prompt expects `optional`. The checker used to read any
  `- bearer_auth: []` as required.
- **`admin-v2025-06` and `members-v2025-06` generated pages** may carry their version
  markers, as AGENTS.md already said. The checker lists the pages one by one, keyed to their
  operations, and a unit test matches those operations to docs.json.
- **49 more offset lists**, on `company-v0`, `messaging-v1`, `integrations-v0`,
  `themes-v0` and `admin-v2025-06`, plus the Public SDK root themes list, were checked
  against their Rails actions. Every one reads integer `page` / `per_page` and pages by
  offset. Defaults run from 5 to 50 and most have no maximum. They are sanctioned page by
  page, and AGENTS.md lists them as pagination exceptions.
- **Not leaks, by exact page:**
  - the `/api/v2025-06/tokens/` prefix, anywhere;
  - `per_page` in the two `themes/navigation-menus` sentences about the website menus
    list, and anywhere on `themes/query-parameters-and-caching` and `themes/theme-variables`;
  - the exact phrases with which two generated pages compare themselves to their
    `admin-v2025-06` counterpart: the v2026-04 company orders list and the `company-v0`
    customers list. Any other version marker on either page still fails.
- **Still failing on purpose:** `guides/widget-user-information` tells readers to call
  `GET /api/v2025-06/users/by-public-id/{public_id}` in prose. AGENTS.md forbids that, and
  the rep-facing `users` API is excluded from the sidebar.

## Portal worker Droplet bridge guide (2026-10-16)

The new Portal widget Droplet guide separates RemoteDOM workers from the Portal
host. There is no built-in Droplet function and network grants do not grant the
authenticated host transport. The supported custom-function seam is
`definePortalFunction` plus `implementPortalFunction`, registered through
`FluidProvider.remoteWidgets.functions` or the registry provider's `functions`.
Application-owned host authentication lifecycle must dispose pending calls and
unmount old workers; no SDK session hook or silent-cookie detection is invented.

Evidence: Fluid PR26997 supplies the Portal-host cookie/CSRF dated adapter; PR26995
supplies shared UUID selection. The standalone Portal OpenAPI contract is still
extension-only, and no deployed UUID availability is asserted. This narrow task
guide includes the same-origin request needed to explain the worker/host bridge;
its pending UUID deployment example is semantic, not mechanically checked against
that older generated contract. Do not hand-edit generated references. Source
checks include Portal homepage CSRF meta, public worker/host function exports,
and Portal controller auth/response/error policies on Fluid main01145103ab.

The executable guide test evaluates the actual host and receiver snippets with
transport/signature-verifier boundaries substituted; it proves request formation,
late-result refusal after explicit disposal, missing-CSRF refusal, exact signed
member echo, and operation/input rejection. It does not prove deployment, real
signature cryptography, implicit revocation monitoring, or a deployed host bridge.

## Built-in Portal Droplet capability replaces the custom bridge recipe

The previous custom-host guide reflected the missing built-in seam at its
authoring point. The authorized built-in implementation now defines
`queryDropletData` on the public worker facade and declares `dropletData@1/query`.
The primary guide therefore replaces obsolete custom-host/no-built-in claims
with built-in usage, keeping receiver verification and exact signed-member echo.
Unchanged claims retain their IDs; superseded custom-host claims are retired
rather than left as contradictory current guidance. Historical evidence above
is intentionally retained.

The standard provider owns cookie/CSRF and opaque-context proof; workers declare
the function and require the existing exact package-version capability approval.
No host-project edit or new LaunchDarkly flag is part of this workflow. Missing
proof and old hosts fail unavailable, with no unbound fallback. Publication is
automatically versioned from SDK main0.1.701, so the guide does not invent a next
release number or assert that merged source is deployed. Backend proof source:
Fluid PR27037. SDK implementation: Fluid PR27038, reviewed source b312515d23b57977add1bb2ebb46c13d2aff5175. Both implementation links are evidence of source, not publication or deployment.
The existing Portal screen builder authorizes widget insertion through
`ScreensWorkspace.authorizeWidgetAddition` and its capability consent dialog.
It shows publisher/package version/permissions and existing translated Allow
capabilities/Cancel actions. Stale exact-version grants require re-insertion;
the guide does not invent an approval popup or security-JSON editing step.

The executable guide tests now evaluate the actual built-in worker example:
function-value `uses`, fixed operation/UUID/no identity input, approved-field
text rendering, malformed/rejected results, and ignored component continuation
after unmount. Receiver tests remain exact signed echo/no lookup. SDK transport
and auth monitoring correctness belong to the SDK's independently reviewed tests;
the docs tests do not simulate deployment or claim instant server revocation.

## Drop zone placements, webhook latency, and the callbacks guide (2026-10-23)

Gaps found while moving Mist expert skills into We-Bots knowledge. All facts below
were verified against the fluid monorepo at `origin/main` on 2026-10-23.

### Drop zones: rendered placements are now carried forward (supersedes part of CURRENT-2822)

CURRENT-2822 declined to carry the old exhaustive location table forward, because the
runtime placement constants can evolve and the management contract is unpublished.
That reasoning still holds for the constants list, so the guide still does **not**
publish it: `DropZoneConstants` accepts zones no Fluid page renders
(`between_items_and_value`, `below_order_value`, `right_top`, `after_contact`,
`after_shipping`, `after_payment`, `after_terms`, and checkout `above_order_details`).

What changed is that the Mist CLI (`fluid mist attach --zone <page>__<zone>`) and the
Mist desktop zone picker now ask authors to name a zone, so readers need the names.
`api/guides/drop-zones.mdx` therefore lists only the zones a Fluid page actually
renders, verified at their render sites: fluid-checkout `cart-view.tsx`,
`guest-checkout.tsx`, `logged-in-checkout.tsx`, `fast-checkout-options.tsx`,
`agreements.tsx`, `customer-shipping-addresses.tsx`, `customer-payment-methods.tsx`,
`order-summary.tsx`, `order-confirmation.tsx`, and the fluid-admin product, order and
customer detail pages. Column colours are Tailwind `bg-gray-50` / `bg-white` on the
summary and form containers. Slideout-cart zones are named only as "pick them in
Fluid Admin": no render site was found for them.

The context table carries forward the URL parameters now verified in
`components/drop-zones/drop-zone.tsx` (`token` = cart token on checkout, order token
on order confirmation, plus `company_id` when present; appended with `?` as-is;
HTTPS only) and the admin context token's shape from `DropZones::ContextTokenMinter`
(HS256, 5 minutes, `company_id`, `entity_type`, `fluid_id`, `member_id` for
customers). The cart-mutation authorization list from the old guide stays out.
Height: `settings.height ?? 120`, resized by a `{type: "RESIZE", height}` postMessage
from the embed's origin and frame, 0 < height < 10000, frame = height + 16.

Accepted omission: how an embed verifies the admin context token. It is signed with
a Fluid-held secret and no verification endpoint was found, so the guide says only
"validate it on your server", as before.

### Webhook delivery latency

Deliveries are enqueued (`WebhookCallerJob`, queue `webhooks`; `Commerce::WebhookJob`,
queue `commerce_webhooks`) and sent by workers. Wording ("usually seconds, can lag
minutes under load") is Mike's decision; no number is published. **Retrigger** is
verified: `POST /api/company/webhook_events/:id/retrigger`, admin Webhook Logs button
on failed events, re-broadcasting to every active webhook for the event. The
"one attempt, no retry" statement stays true for company webhook subscriptions.
Accepted omission: droplet lifecycle webhooks (`Droplet::LifecycleWebhookJob`,
`retry: 5`) and order archive transitions (`deliver_archive_transition`, at-least-once
via `Commerce::DeliverOrderTransitionJob`, `retry: 10`) are retried, but they are not
subscriptions this guide registers, so the guide doesn't list them.

### Callbacks guide (`api/guides/callbacks.mdx`)

Mapped to `webhooks-v0` (callback definitions, schemas, registrations) and
`company-droplets-v2026-10` (droplet health). Decisions:

- **No registration timeout.** `timeout_in_seconds` is a column, but create/update
  don't accept it and dispatch never reads it. The 1..30 bound exists only in
  fluid-admin's form schema. The limit is the definition's
  `maximum_timeout_in_milliseconds`, capped at `MAX_TIMEOUT_IN_MILLISECONDS = 20_000`.
  The guide says this and does not publish a per-definition table (definitions evolve).
- **Failure is per caller.** `Callback::Client` never raises and never retries; it
  classifies `timeout`, `http_error` (any non-2xx), `invalid_json`, `schema_invalid`.
  Only behaviours verified at a caller are named: the tax strategy keeps the cart's
  tax total; `validate_cart_discount` and `update_cart_address` fail open per their
  definition YAML.
- **Signature** from `generate_signed_headers`: HMAC-SHA256 over `timestamp.body`
  keyed with the registration's `verification_token`; `X-Fluid-Callback-Token` also
  carries the raw token.
- `callbacks-033` (health `verdict`) is semantic: `installation` is a nullable
  `oneOf`, which the mechanical checker doesn't traverse.
- Upstream gap to flag: the health operation's 200 example shows `verdict: healthy`
  with `failure_rate: 0.0125`, but `Droplet::Health::Classifier` returns `degraded`
  at ≥ 0.01. The `webhook_events` list, show and retrigger operations and
  `POST /api/callback/test` are not in `webhooks-v0`.

## Messaging and We-Bots guides — adoption record (2026-10-25)

`api/guides/messaging.mdx` (prefix `messaging`) and `api/guides/we-bots.mdx`
(prefix `we-bots`) map to arrays in `guideSpecs`: the messaging guide spans
`company-messages-v2026-10`, `company-messaging-v2026-10`, `webhooks-v0`,
`messaging-v1`, `member-messaging-v2026-10` and `company-v0`; the We-Bots guide
spans `company-bots-v2026-10`, `company-bot-templates-v2026-10` and
`company-messages-v2026-10`. Both guides link the `messaging-v1` operations by
their generated pages and never type an `/api/v1/` path, per the `messaging-v1`
exception.

Durable decisions:

- **Naming is a product fact.** "Flow" is the whole messaging center (the admin
  **Messaging** screen and the app's **Messaging** tab); Today is the company
  social feed inside it. The specs use "Flow" without defining it; the
  definition comes from the product owner (`messaging-001`, `messaging-002`).
- **A bot's owner's permissions decide its capabilities.** Since fluid#30829, a
  run is offered every capability its owner's permissions cover, and no setting
  or template switches one off. The settings `capabilities` list is still
  stored but switches nothing. `company-bots-v2026-10`'s `info.description`
  says the same (`we-bots-038`). This replaces the earlier starter-capability
  decision (a new bot enabling only `use_ai`).
- **The enrollment webhook payload** carries `member.id` and `sponsor.id`; this
  was read from the payload builder, not the spec, so the claim is semantic.
- **The droplet `messaging` scope** is the single opt-in droplet scope; the
  spec's security scheme names it but no spec models droplet scopes, so the
  claim is semantic.
- **The Member messaging policy has an admin screen.** **Messaging** >
  **Settings** > **Flow settings** > **Member messaging** edits the same policy,
  and needs the members-manage permission to change it. The Help Center's
  Messaging page documents it under **Flow settings**.
- **We-Bots start trained on the Fluid knowledge base.** They ship with the
  docs MCP and the expert skills; the product owner asked that the guide say no
  more than that (`we-bots` knowledge-base claim).
- **Today's benefits are product facts.** Posting never notifies anyone (the
  Flow settings copy says so); the large-community rationale comes from the
  product owner.

## Agent signup and launch pages — adoption record (2026-11-03, ENG-1673)

`api/agent-signup.mdx` (prefix `agent-signup`) maps to `company-v0`.
`api/agent-launch.mdx` (prefix `agent-launch`) maps to `company-v0` and
`themes-v0`. These are the pages `ard.json`, the RFC 9727 API catalog and
`llms.txt` point agents at.

The two pages rest on very different amounts of spec. Only a few claims are
mechanical: `POST /api/company` (its auth, request fields, example body,
response fields and the 200/403/422/429 codes), plus two themes operations.
The rest are semantic. Most of the launch page describes `fluid …` CLI commands, and no
OpenAPI spec covers those. The semantic pass checked every claim against the
fluid monorepo at `0ac5bb240bf`: the Rails API in `apps/rails` and the CLI in
`packages/cli/*`, which is where the published `@fluid-app/fluid-cli*` packages
are built. The run record is on ENG-1673.

### Corrected at adoption

The semantic pass refuted these sentences, and both pages were fixed in the
adoption PR:

- **A `422` can arrive after the company was created.** No longer true. Since
  fluid #28599 (ENG-1566), nothing is committed before the only block that can
  answer `422`. A company can now be followed only by a `5xx` or a dropped
  connection, and the page's retry advice moved to those. `company-v0`'s own
  operation description still carries the old sentence until the next
  `company-v0` sync (fluid #30949 is merged).
- **`is taken` after an unnormalized first request.** The retry fails under
  `errors.company.base`, because the taken check compares the value as sent
  (`Api::Companies::CreateAction#company_exists?`).
  **Superseded 2026-11-20:** fluid #35733 (`b355c925ac6`) checks `is taken`
  against the normalized subdomain, discarded companies included, so any
  form of a held name answers `errors.company.subdomain` `is taken`
  (`agent-signup-024`, `-100`, `-105`, `-106`, `-111` reworded). Two signups
  racing for one name can still get different `422`s.
- **Opening the confirmation link confirms the signup.** The link waits for a
  **Sign in** click (`fluid-login`, so that mail scanners can't spend the code).
- **Where the discovery documents are served.** `ard.json` and `api-catalog`
  are served on the `fluid.app` apex only (`Site::PlatformDiscovery`). ~~`fluid.app/llms.txt`
  redirects to docs.~~ Since fluid #36885 (2026-11-23) the apex serves its storefront's
  own `llms.txt` and no longer redirects; `agent-signup-018` sends readers to
  `docs.fluid.app/llms.txt`.
- **Making a theme live.** `POST …/publish` writes the published version and
  never changes `status`. The storefront serves the `active` theme. The page now
  says to use Update an application theme with `active` (registered
  mechanically, `application_theme.active`), as the admin's Publish button does.
- **Avalara needs a company code.** Fluid refuses to turn on commits until the
  slot or the country has one (`CompanyCountry::TaxCommitRefusal#company_code_refusal`),
  and files every document under it (`Avalara::InvoiceAssembler`), so it isn't
  only for an account holding several companies.
- **Removed:** a service that sets up social channel accounts from the payments
  onboarding form. Nothing in the CLI, the Rails params or the admin
  onboarding implements it.

### The gate covers these pages only partly (accepted risk)

The decision ENG-1673 asked for: these pages keep their behaviour claims as
semantic claims, and the residual risk is recorded here. Nothing here asserts
against a source other than OpenAPI, and nothing new was built in this repo.

What the gate catches on these pages:

- an edit to a registered sentence (quote presence);
- a new backticked snake_case token or a covered status code (coverage lint);
- a spec change that breaks one of the mechanical claims.

What it does not catch:

- **A change in fluid that makes a semantic claim false.** Nothing in this
  repository runs when the signup flow, the CLI or the serving rules change.
  This has happened twice. A serving rule changed on 2026-10-05 and made the
  "goes live right after signup" claim false. fluid #28599 (2026-10-27) made
  the `422` warning false. Both stayed live until someone checked by hand.
- **Tokens the lint doesn't scan.** The lint scans only `/api/v202604/` paths
  and the statuses 200/201/202/401/403/404/422. The signup endpoint
  (`/api/company`) and `429` are registered as claims, but a new sentence naming
  them passes the lint. Widening the token set is global and would affect every
  guide, so it was left out of this adoption.
- **CLI flag and output changes.** No spec models the CLI.

Where each group of semantic claims gets its truth. A change to one of these
files is the trigger to re-run the semantic pass on these pages:

| Topic | Source in fluid (`apps/rails` unless noted) |
| --- | --- |
| Signup request, `422` forms, taken check | `app/services/api/companies/create_action.rb`, `Company#clean_up_subdomain`, `Companies::CreationService` |
| Rate limits, `403`/`429` bodies | `config/initializers/rack_attack.rb` |
| Confirmation email, one-hour window, resend | `NotificationMailer#signup_email_confirmation`, `SignupConfirmationResender` |
| What confirms a signup | `apps/fluid-login` (Sign in click), `ConfirmMfaAction`, `Company::SignupConfirmationClaimer` |
| Serving before confirmation, deferred provisioning | `Company.servable`, `Site::Resolver`, `Company::SignupProvisioner` |
| 14-day removal | `Company::SignupReaper` (behind the `company-signup-reaper` flag) |
| Discovery documents | `app/lib/site/platform_discovery.rb`, `config/routes/platform_discovery.rb` |
| CLI sign-up, sign-in, session | `packages/cli/core` (`signup`, `login`, `whoami`), `JwtService::SESSION_DURATION` |
| Payments onboarding, test order | `packages/cli/payments`, `OnboardingInfo::UpdateAction` |
| Countries, languages, products, channels | `packages/cli/localization`, `packages/cli/products`, `packages/cli/channels` |
| Themes | `packages/cli/theme-dev`, `Themes::Theme` (`active_for_company`), `Publishable#publish` |

A check that fails a fluid PR when it touches a file in this table is possible.
fluid's CI already clones this repository for `bin/openapi-mintlify-validate`.
It is left for ENG-4380.

### Accepted omissions (deliberate — do not re-litigate without cause)

| Omitted fact | Rationale |
| ------------ | --------- |
| An existing user's `first_name`/`last_name` are ignored on signup | Low harm: nothing an agent does depends on it. |
| A discarded company still holds its subdomain until the reaper deletes it | Rare for a first signup; the `is taken` guidance already covers the outcome. |
| The 2-minute resend window that creation starts, and the resend endpoint's 5/min limit | The admin banner shows the countdown; the page's recovery path stays correct. |
| The reaper spares a company that shows use (an order, product, domain, contact or extra member) | The page says "may be removed", which stays true. Listing what counts as use would invite agents to game it. |
| `403`/`429` bodies are Rack::Attack's, with no `meta` | The page documents `meta` only for the `422` body. |
| `RATE_LIMIT_WHITELIST_IPS` for shared egress | An operator setting, not something an agent can act on. |
| Sign-in code limits (10/min) and the link-based sign-in path | New public signups don't use the link path; the CLI prints the code's expiry. |
| `fluid theme dev` creates a development theme on the company | It shows up in the admin's theme list, but it does no harm to the flow. |
| Avalara commits gated by the global `avalara-void-recovery-live` flag | A release flag; the guide should not track it. |
| Signed preview tokens for Mist-made and branch themes | Outside this flow, which pushes its own theme. |

### Low-confidence claims

- **TikTok Shop "US seller accounts only"** (`agent-launch` TikTok claim). The CLI
  accepts `--region GLOBAL`, but whether production has the global app's
  credentials isn't visible in code. The guided setup also says US. Kept.
- **"A `422` means the company was not created"** (`agent-signup-103`). True
  except when the database connection is lost mid-request, which
  `CreateAction` documents as an accepted gap.
- **Portal and account hosts return `404` before confirmation.** Established by
  reading `Site::Resolver`; an integration test covers only the storefront host.
- **External facts:** pricing and billing wording, the "100+ countries" count,
  the clone skill's repository (published under a personal GitHub account) and
  its Firecrawl requirement, and the public discovery URLs (checked by GET on
  2026-11-03).
- **Time estimates** (the headline and the per-step table): agent work only,
  with no code behind them.

### Member-site owner database inspection

The owner inspection section of `sites/database.mdx` is imported from
`snippets/member-site-owner-database-inspection.mdx`. Register that focused snippet
as a guide against `member-sites-v2026-10.yaml`: its new workflow claims are fully
covered without treating the existing SDK/schema tutorial as a newly audited API
contract guide. The surrounding tutorial remains outside this registry's full-page
coverage scope; this addition does not claim otherwise. The generated owner-read
references remain the source for request, response, paging and error contracts.

## Member Sites API navigation

`api/member-sites.mdx` is the V1 API selection guide. Keep viewing site metadata
separate from opening the published app in a browser. The V1 copy navigation and
workflow follow the merged bundle-copy implementation. Keep the rollout note until
the API, migration and database sweep deployment are verified for the environment;
endpoint existence and a docs merge alone do not establish runtime availability.
Ordinary copies carry schema but no source rows; do not conflate them with branches.

The older Member Sites references remain generated under a hidden compatibility
group so previously shared URLs keep resolving. Do not exclude their operations
from generation or rename their tags and summaries to remove them from the
sidebar. The navigation generator passes the section's `hidden: true` through to
Mintlify; its regression test verifies that hiding preserves operation references.
This applies to Member Sites compatibility only, not storefront theme APIs.

### Member Site search engine indexing

`api/member-sites.mdx` has a **Search engine indexing** section for the owner's
`indexable` field, the `indexing` object and the company override (`PUT` and
`DELETE` on `/api/company/v2026-10/member-sites/{id}/indexing-override`). The
synced `member-sites-v2026-10.yaml` carries the `indexable` request field and the
`indexing` response object, so those claims are `mechanical`. The guide is bound
to that spec only, so the claims about the company override operations and the
company site's `indexing.override` and `indexing.indexed` stay `semantic`; the
links to those pages are checked by the broken-links step. The `indexing` object's
own fields (`enabled`, `locked`, `effective`, `indexed`) sit behind a `oneOf` with
`null`, which the checker doesn't open, so only `data.indexing` is anchored. The
runtime rules are `semantic` too. The product rule is that every Site can be
indexed, none is until someone turns it on, a Site must be public to be indexed,
the owner's choice is kept while an override is set, and the override wins. It
replaces the old "a member's Site is never indexed" wording.

### Company sites on the storefront

`storefront/sites.mdx` documents company sites as a v2026-04 storefront resource
(`/api/v202604/sites`, `/api/v202604/company/sites`) and the moderator take-down
(fluid#32617, #32624, #32629). The synced `storefront-v2026-04.yaml` carries the
`sites` operations, so the endpoint, auth, parameter, request-field, response-field,
status-code and example claims are `mechanical`. Runtime rules (what counts as live,
who opens an inactive site, the take-down, `/account`) stay `semantic`, verified
against fluid `main` on 2026-11-10: the spec, `MemberSites::AccessResolver`,
`MemberSites::SeoDefaultsResolver`, `MemberSites::ShellHeadTags`, the account hub and
the fluid-admin site screen.

Durable decisions:

- Only company-owned sites are storefront resources. Member-owned sites stay on the
  Member API and are never in the public catalog. Do not document `filter[owner]`.
- An inactive site (`active: false`) is out of the public show as well as the catalog.
  The synced spec's public-show description now says so too.
- Today any company admin takes a site down and brings it back, a company site
  included. The planned split (a Fluid root admin for company-owned resources) is not
  documented until it ships. The admin's **Take down** asks for the same optional
  reason as the API (fluid#32638).
- The owner sees the reason in the Flow message and as `taken_down_reason` on the
  member API's site (only on their own sites). For a company site, the Flow message
  goes to the company's admins.
- The page head's canonical link is always `/home/sites/<handle>` plus the path, on
  both shells (gateway or not).
- Standalone hosting on `<label>.sites.fluid.app` (fluid#32630) is behind an
  off-by-default release gate. Don't document it on this page until it's on.

## Legacy `/api/redirects` unpublished (2026-11-16)

Redirects are custom routes on the Sitemap. In the API, a redirect is a theme region rule
(`themes-v0`, `POST /api/theme_region_rules`) whose `redirect_type` is `redirect`. The
older `company-v0` `/api/redirects` endpoints and their CSV import and export are no longer
used. The admin's Sitemap screen doesn't show what they create, and agents that found them
created redirects merchants couldn't see. The tag is now in the nav config's `exclude`
list, its eight generated URLs redirect temporarily to
`/themes/custom-routes#create-a-redirect-with-the-api`, and `Lists redirects` left
`OFFSET_PAGINATED_PAGES`, so the offset count in AGENTS.md is now 48 (25 on `company-v0`).

Two facts to keep straight:

- **Status codes.** A region rule redirect answers `301` or `302`. The API saves `302`
  when `redirect_status_code` is omitted. The admin's **Redirect Type** defaults to
  **Permanent (301)** on a route's default override, and its country route redirects are
  `302`. The earlier "route redirects are always 302" wording is retired.
- **Old rows still answer first.** The legacy redirects middleware still runs, so a
  saved legacy redirect on the same path beats a route rule. The docs keep that
  troubleshooting note until the rows and the middleware are removed upstream.

The confusing generated titles ("Create a sitemap country route (theme region rule)")
come from the upstream `themes-v0` spec. fluid#34720 renames them to "sitemap route(s)",
which changes the generated URLs. This PR already points the links in
`themes/custom-routes` and `themes/why-fluid-themes` at the new slugs and adds redirects
from the old ones, so it merges after the API reference sync brings in that rename.

## Release gates retired and cache skip reasons (2026-12-12)

From the daily review of fluid PRs merged on 2026-12-11:

- **Translatable metafields are on for every company.** fluid#41248 deleted the
  `translatable-metafields` release gate; it had served on everywhere since mid-November.
  The company metafield translation endpoints no longer answer `404` for a gate, and
  `translatable` is never ignored on a definition write. Claims `sf-metafields-076` to `-082`
  and `-159` were removed with their sentences, and the Help Center notes went with them.
  The 2026-11-16 bullets above that describe the gate are superseded. Show and update keep
  their `404` for another company's owner.
- **Estonian, Latvian and Lithuanian are released to every company.** fluid#41251 retired
  the `new-languages` gate. `en-GB`, `en-AU` and `es-419` still needed
  `country-language-versions` to be turned on; see the 2026-12-23 section below.
- **`X-CDN-Cache` names its skip reason.** Since fluid#41032 (deployed 2026-12-11) a bypass
  answers `SKIP-` plus a reason (`SKIP-QUERY`, `SKIP-SIGNED-IN`, `SKIP-PREVIEW`,
  `SKIP-THEME-HEADER`, `SKIP-PATH`, `SKIP-METHOD`, and language reasons). A bare `SKIP` is
  only the fallback. Pages tell readers to match the `SKIP` prefix; `sf-regional-045` was
  reworded to say so.
- **`apply_to_volume` on `update_cart_discount` answers** (fluid#41152) is semantic
  (`cart-events-060`, `-061`), checked against the callback definition YAML. No synced spec
  models callback payloads.

## Company tokens publish company sites (2026-12-13)

From the daily review of fluid PRs merged on 2026-12-12:

- **A company credential may publish a company site.** fluid#40300 removed the refusal. A
  company API, partner or droplet installation token whose role holds the permission can now
  set `status: published` on `/api/v202604/company/sites` (create and update) and call the
  v2026-10 company member-site publish. That publishes the site's templates and settings, as a
  signed-in admin's change does. The served pages still come from the published bundle. A
  member's site is still refused, and a taken-down site still can't be published. Claims
  `sf-sites-082` and `-083` were reworded; the "Durable decisions" under **Company sites on the
  storefront** above are unchanged. Take-down, lock, copy and restore stay a signed-in admin's.
- **Duplicate claim id fixed.** Two claims carried `sf-sites-080`. The one on the indexing
  sentence (`storefront/sites.mdx`, "A member's own site follows its owner's choice …") is now
  `sf-sites-084`.

## Country languages released to every company (2026-12-23)

- **The `country-language-versions` release gate serves on for every company** (LaunchDarkly
  default rule, since 2026-12-23), and the flag is being removed from the code. Choosing
  languages per country and regional languages (`fr-CA`, `es-MX`, `pt-BR`, `en-GB`, `en-AU`,
  `es-419`) are available to every company, and nothing needs Fluid support. The pages no longer
  mention the gate, the support request, or the `feature_disabled` refusal ("Choosing languages
  per country isn't on for this company yet").
- **Claims removed with their sentences:** `sf-regional-071` to `-076` (the "release gate"
  section), `-094`, `-095`, `-151`, `-152` and `-166`. Reworded: `sf-regional-008`, `-009`
  (now say any company can turn a regional language on), `-116`, `-117` (a `404` on the enable
  call now means only that the `id` isn't a language) and `-174`.
- **A regional language is always listed.** `GET /api/settings/languages` lists every regional
  language for every company, so a missing regional tag is no longer a gate signal.

## Portal drop zone and order edit refunds (2026-12-30)

From the daily review of fluid PRs merged on 2026-12-29:

- **The Portal's Subscriptions page has a drop zone** (fluid#44761 to #44764, #44966, #44996;
  no flag, the drop zone record is the switch). `api/guides/drop-zones.mdx` now names page
  `portal_subscriptions`, zone `above_list`, and its own frame contract: hidden until the embed
  sends `fluid:embed:resize` (capped at 600, `0` hides, `settings.height` unused), an
  activation-gated `fluid:embed:navigate`, and the embed-token handshake only when the zone's
  **Share verified viewer identity** switch is on. Claims `drop-zones-042` to `-055` are semantic,
  checked against the Portal SDK drop-zone component and messages, the admin form options and
  fluid's `docs/portal-embed-context-token.md`. The member route that lists Portal drop zones
  (`list_portal_drop_zones`) is in no synced spec, so the guide doesn't name it. This extends the
  CURRENT-2822 list of documented contexts; the management contract is still unpublished.
- **A refund awaiting settlement doesn't hold `order_edited`** (fluid#44846). A refund the gateway
  refuses until the payment settles stays requested and is retried hourly for up to three days;
  the webhook delivers without it and fires again once the refund is sent (`webhooks-133`).
