# Item Catalog Sync Investigation (Foundry → Demiplane)

Status: investigation notes / not yet implemented
Date captured: 2026-09-03
Goal: Synchronize inventory additions from Foundry VTT to a Demiplane
Pathfinder 2e character sheet.

## Summary

Adding an item on the Demiplane character sheet requires appending a
`DemiplaneEngine` entry (referencing the item's engine by slug/name) to the
character's `engines[]` array and persisting it. Persisting is already solved by
the existing `updateCharacterV2` GraphQL mutation in `src/client.ts`. The open
problem is **resolving a Foundry item to the correct Demiplane engine entry**,
which requires a Demiplane item slug + engine id. This document records what was
learned by capturing live network traffic and probing endpoints, plus a proposed
approach for building a local item index to power that resolution.

## Captured network flow (Demiplane web app)

Observed by clearing the network log, then searching for and adding a
"Wand of Purification (6th-Rank Sound Body)" in the equipment drawer.

### 1. Item search (the drawer "type wand" step) — CLIENT-SIDE (confirmed)

Definitive: item search performs **no network request of any kind**. Filtering
happens entirely client-side over a dataset already held in memory.

Evidence (instrumented the live page, then searched "wand of purification" and
watched the filtered results narrow to the Wand of Purification variants):

- Hooked `window.fetch`, `XMLHttpRequest`, and `navigator.sendBeacon` (log
  `window.__netlog`). During typing, the only captured calls were periodic
  `nexusBySlug` (config) and `updateLastAccess` (session keepalive) to
  `apiv4.demiplane.com` — **no search-shaped request**, and none correlated with
  keystrokes.
- Hooked the GraphQL layer separately (`window.__gqllog`): same result — only
  `nexusBySlug` and `updateLastAccess`, never a search operation.
- Ruled out the blind spots for a `fetch` hook: `navigator.serviceWorker`
  reported **no registrations and no controller**; installed `WebSocket` and
  `EventSource` constructor hooks (`window.__wslog`) and observed **no WS/SSE**
  connections. So there is no alternate transport carrying a hidden search call.
- The results list narrows correctly (search box shows `wand of purification`,
  results filter to Sound Body / Clear Mind / Cleanse Affliction across 4 pages)
  while `__netlog` gains zero new entries.
- No dedicated search host (Algolia / Elastic / Typesense / etc.) ever appears.

Why typing feels laggy despite being client-side: the lag is the cost of
filtering and re-rendering a large in-memory list per keystroke, not network
round-trips. Heap inspection during search showed ~99 MB used JS heap, consistent
with a large preloaded dataset resident in memory.

Conclusion: the equipment picker loads the catalog once (bulk load at
drawer/sheet init) and filters it client-side. The earlier suspicion of a
"debounced GraphQL search" was the coincidental `nexusBySlug`/keepalive traffic,
not search.

Implication for sync: there is **no search API to call**. Item resolution must be
done by the singular `/engine?name=...eng` resolver (§2) against a slug we derive
ourselves — i.e. via the locally built index described below.

### 2. Item definition fetch (on SELECT) — USABLE, PRECISE

```
GET https://utils-api.demiplane.com/engine?nexus=pathfinder2e-v2&name=tabula/item/<slug>.eng
Header: authorization: 5JkavXMAdBeGipY22znF   (static app token, NOT the user JWT)
CORS:   access-control-allow-origin: https://app.demiplane.com
```

- Example slug: `wand-of-purification-6th-rank-sound-body`
- Response shape: `{ success, items: [{ id, data: { nodes: {...} } }] }`
  - `items[0].id` is the engine id (e.g. `284a9f5d-ef4a-481b-b3da-e691b569f38d`).
  - `items[0].data.nodes["1"].data.string` is a JSON string containing the item
    payload (name, level, price, bulk, traits, itemCategory, rarity, sources,
    engineModifiers, elementCategory, slug, ...).
- Fast, single-item. This is the precise per-item resolver.

### 3. Save / write path — NOT USABLE EXTERNALLY

```
POST https://app.demiplane.com/api/magic-missile
Body: { "functionName": "UPDATE_CHARACTER_LAMBDA_NAME",
        "payload": { id, data: { engines: [...] }, ... } }
```

- This is a Next.js same-origin proxy (CORS-locked); unusable from outside the
  browser.
- The equivalent already implemented in this repo is the `updateCharacterV2`
  GraphQL mutation against `https://apiv4.demiplane.com/v1/graphql`
  (see `DemiplaneClient.updateCharacter` in `src/client.ts`).

### Engine entry shape appended on add (from captured save payload)

```json
{
  "id": "<new-uuid>",
  "demiplaneEngineId": "<engine-uuid>",
  "name": "tabula/item/wand-of-purification-6th-rank-sound-body.eng",
  "type": "DemiplaneEngine",
  "saveType": "CharacterSheet",
  "args": { "id": null }
}
```

To build this from a Foundry item we need the Demiplane **slug** and the
**demiplaneEngineId**; both come from the singular `/engine?name=...eng`
response (`items[0].id` is the engine id).

### Supporting endpoints (context, not needed for sync)

- `POST https://character.demiplane.com/stream-engines` — streams engine module
  definitions by id with a `versionMap` (ND-JSON). Useful for version tracking:
  observed `versionMap` included `pathfinder2e-v2: 0.2393092.0` (plus `common`,
  `shared`, `pathfinder2e`).
- `apiv4.demiplane.com/v1/graphql` — Hasura. Operations already modeled in the
  client: `character_version`, `character_data`, `getCharacterAttributeMapping`,
  `nexusBySlug`.

## The bulk catalog endpoint

```
GET https://utils-api.demiplane.com/engines?nexus=pathfinder2e-v2&category=item
Header: authorization: 5JkavXMAdBeGipY22znF
```

- Returns `{ success, message, items: [...] }`, each item a full engine graph.
- ~198 MB uncompressed; ~22s server-side query time (per the `message` field's
  `queryStartTime`/`queryEndTime`).
- The `search` / `name` / `q` query params are **ignored** — it always returns
  the whole catalog. Not viable for live lookups.
- Contents are mixed: ~60k slugs including items, spells, feats, creatures, and
  `*-item-action-*` pseudo-entries. Real items are the minority.
- `itemCategory` is the real type discriminator. Observed buckets included:
  Wands 269, Weapons 783, Consumables 1392, Worn Items 774, Armor 261,
  Adventuring Gear 419, Alchemical Items 798, Staves 241, Runes 274,
  Held Items 372, Shields 209, Relics 163, and more.
- `-rm` suffix: many Demiplane slugs are remaster variants ending in `-rm`
  (e.g. `blowgun-rm` vs Foundry `blowgun`).

## The core matching problem

Foundry item → Demiplane engine requires resolving a slug + engineId, but the
slug namespaces diverge:

- Foundry: `wand-of-purification-6th-rank-spell` (generic; the spell is chosen
  separately by the player and lives in the item description as UUID refs to
  Cleanse Affliction / Clear Mind / Sound Body).
- Demiplane: `wand-of-purification-6th-rank-sound-body` (spell baked into the
  slug; three distinct slugs per rank).
- Plus the `-rm` remaster suffix Foundry usually omits.

So exact slug equality is insufficient; multi-signal matching is required.
Useful cross-check signals that exist on both sides: name, level, price,
traits, item category, and (critically) the granted spell — Demiplane encodes it
in `engineModifiers[].spell` (e.g. `sound-body-rm`), Foundry references it in the
item description UUIDs.

Foundry pf2e system data lives in a local checkout of the pf2e system, under `pf2e/packs/pf2e/`
(one JSON per item under `equipment/`, ~5739 equipment files). Example item file
carries `_id`, `name`, `system.level`, `system.price`, `system.bulk`,
`system.traits`, `system.publication` (with `remaster: true/false`).

## Proposed approach: build a local item index

Treat the catalog as "download once, process offline," not a live query.

1. **Fetch + stream-filter.** Stream the 198 MB response (do not buffer whole).
   For each entry, parse `data.nodes["1"].data.string` and keep only entries with
   `elementCategory === "item"`; drop spells, feats, creatures, and
   `*-item-action-*` pseudo-entries. This reduces ~60k to ~5–6k real items.

2. **Extract a normalized record per item**, e.g.:

   ```json
   {
     "slug": "wand-of-purification-6th-rank-sound-body",
     "engineId": "284a9f5d-ef4a-481b-b3da-e691b569f38d",
     "engineName": "tabula/item/wand-of-purification-6th-rank-sound-body.eng",
     "name": "Wand of Purification (6th-Rank Sound Body)",
     "level": 14,
     "price": [4500],
     "bulk": ["L"],
     "traits": ["magical", "wand"],
     "itemCategory": "Wands",
     "rarity": "common",
     "sources": [334],
     "engineModifiers": [{ "spell": "sound-body-rm", "rank": "6" }]
   }
   ```

3. **Persist the index as a local artifact** (JSON/JSONL, or SQLite for indexed
   queries). Key structures:
   - exact slug map (`slug -> record`)
   - normalized-slug map (strip `-rm`, strip `-spell`/rank qualifiers, canonical
     form) to bridge the naming gap
   - name map (lowercased, punctuation-stripped) for name fallback

4. **Ranked, multi-signal matching** for a Foundry item:
   - exact slug -> normalized slug
   - name match within the same `itemCategory`
   - disambiguate variant collisions (sound-body / clear-mind /
     cleanse-affliction) using level + price + granted spell
   - return a confidence score; auto-apply high confidence, flag the rest

### Where it would live in this repo

- `fetchItemCatalog()` on `DemiplaneClient` (streaming) + a `buildItemIndex()`
  transform.
- Index artifact cached/committed under e.g. `data/pf2e-item-index.json`,
  regenerated by a script (`npm run build-index`), never built in a request path.
- A `resolveItem(foundryItem)` function performing the ranked match.

## Foundry-side storage design (module, v14)

There is no drop-in SQL/embedded database for a Foundry module. Foundry itself is
the persistence layer (server-side document DB — NeDB in older versions, LevelDB
since v11); modules store data _through_ Foundry's document/settings APIs, not by
shipping their own DB engine into the browser client. Options, lightest → heaviest:

1. **Settings (`game.settings`)** — key/value JSON store.
   - `game.settings.register(moduleId, key, { scope, ... })` + `get`/`set`.
   - `scope: "world"` → shared, GM-writable, in the world DB; `scope: "client"` →
     per-user browser localStorage; v13+ `scope: "user"` → per-user server-side.
   - Best for config and small blobs. Loaded/saved as a unit; not queryable.
   - Use for: the static `search-authorization` token, refresh cadence, and the
     index `versionMap` stamp.

2. **Document flags (`setFlag`/`getFlag`)** — arbitrary data attached to an
   existing document under `flags[moduleId]`.
   - `item.setFlag("<module-id>", "demiplane", { slug, engineId })`.
   - Travels with the document, respects permissions, auto-syncs to clients.
   - Use for: the per-item Foundry→Demiplane mapping (store the resolved slug +
     engineId on each equipment Item), so the mapping rides along with the item.

3. **Compendium packs owned by the module** — the closest thing to a queryable
   "database for module use," and the right home for the item index.
   - Declared in the module manifest; each pack is a LevelDB-backed
     `CompendiumCollection` with an `index` plus `getDocuments()`,
     `getDocument(id)`, and CRUD.
   - Ship the Demiplane index as a **bundled read-only pack**, or generate a
     **world-scoped pack at runtime** and write into it. Scales to thousands of
     entries far better than a single settings blob, and the pack `index` gives
     cheap lookups.
   - v11+ **module sub-types** let the module define a custom `system` DataModel
     schema on Documents, so index entries can be strongly-typed + validated.
   - Community reference: the [Data Storage](https://foundryvtt.com/packages/data-storage)
     module wraps this into a `DataStorage.store({...})` helper backed by a
     `world.data-storage` pack — useful as a pattern reference, but prefer using
     `CompendiumCollection` directly over taking the dependency. (Content
     rephrased for compliance with licensing restrictions.)

4. **External companion service** — the escape hatch for a real relational/NoSQL
   DB. The module makes HTTP/socket calls to a small backend you host
   (SQLite/Postgres behind it) and caches results via flags/settings. Reach for
   this only if the index grows very large or needs server-side fuzzy/relational
   matching that the compendium index can't do.

Recommended mapping for this project:

- Item index (slug → engineId → normalized fields): **bundled or world compendium
  pack** (replaces the "JSON vs SQLite artifact" question — inside Foundry the
  compendium _is_ the indexed store).
- Per-item resolved mapping + manual overrides: **flags** on equipment Items (or
  one `world` settings object if a central override table is preferred).
- Token / config / index version: **client or world settings**.

Sources: Foundry VTT v14 API and articles —
[Data Models](https://www.foundryvtt.com/api/modules/foundry.data.html),
[Documents](https://foundryvtt.com/api/modules/foundry.documents.html),
[Module Sub-Types](https://foundryvtt.com/article/module-sub-types/),
[Compendium](https://foundryvtt.com/article/compendium/).

## Caveats / open questions

- **Size/time:** 198 MB / ~22s fetch — needs streaming and generous timeouts;
  keep out of the request path.
- **Staleness:** content is added over time; regenerate periodically and version
  the index using the `stream-engines` `versionMap`
  (e.g. `pathfinder2e-v2: 0.2393092.0`).
- **Coverage < 100%:** remaster divergence, Foundry-only / Demiplane-only items,
  and variant-spell items mean a manual override table will be needed for
  stragglers.
- **Static token (verified not user-based):** `authorization: 5JkavXMAdBeGipY22znF`
  is a fixed application/API key baked into the frontend, identical for every
  user — **not** a per-user JWT. Verified against
  `utils-api.demiplane.com/engine`: the static token returns 200 with the item;
  a missing or invalid token returns 500. It is not JWT-shaped (short, no
  `header.payload.signature` segments), confirming it is not user-scoped. The
  `utils-api` catalog endpoints gate on "is this the app," not "who is the user,"
  because they serve public game content. Only the user-scoped paths need the
  per-user JWT (`apiv4.demiplane.com/v1/graphql` for character data /
  `updateCharacterV2`) or same-origin session (`app.demiplane.com/api/magic-missile`).
  Practical impact: item resolution and bulk catalog fetch need no login. Caveat:
  it is a hardcoded frontend constant Demiplane can rotate at any time, so treat
  it as configurable/refreshable (re-scrape from the app bundle) rather than
  permanently hardcoded; a sudden run of 500s likely means it rotated.

  Where it lives (verified): NOT in the character page HTML (checked Ezren's
  live DOM and the 669 KB server-rendered HTML — absent). It is compiled into the
  shared `_next/static/chunks/*.js` bundles, identical for all users/characters.
  Found in three chunks; the defining one is a helper of the form:

  ```js
  function g(e) {
    return e
      ? { authorization: e.startsWith("Bearer ") ? e : "Bearer ".concat(e) }
      : { "search-authorization": "5JkavXMAdBeGipY22znF" };
  }
  ```

  i.e. use the user's `Bearer` token when present, else fall back to the static
  key for anonymous public-content reads. The `/engine` resolver call sends it
  directly as `Authorization: 5JkavXMAdBeGipY22znF`.

  Scrape strategy (resilient to rotation): fetch `https://app.demiplane.com/`,
  enumerate `_next/static/chunks/*.js`, and grep for the literal `search-authorization`
  or the `utils-api.demiplane.com/engine` call site; extract the adjacent ~20-char
  token. Do NOT pin chunk filenames — they change every redeploy.

## Next steps

- Prototype `fetchItemCatalog` (streaming) + `buildItemIndex`.
- Sketch `resolveItem` ranked matching and a confidence threshold.
- Decide on index storage format (JSON vs SQLite) and refresh cadence.
- Build a small manual override table format for unmatched items.
- (Minor, optional) Confirm exactly _how_ the client preloads the in-memory item
  dataset. Since search fires no request, the catalog must arrive earlier — most
  likely a one-time bulk load at sheet/equipment-drawer init. To pin it down:
  reload the sheet with the network log preserved and look for a single large
  payload (candidates: the `/engines?...category=item` bulk endpoint, or a
  `stream-engines` batch). This does not block the sync design — the local index
  approach (§"Proposed approach") replaces any dependency on that client path —
  but it would confirm the catalog source and its refresh cadence.
