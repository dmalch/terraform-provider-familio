## 0.16.4

SECURITY:

* `golang.org/x/net` v0.58.0 → v0.63.0. govulncheck reports 0.16.3 as reachable by
  GO-2026-6603, GO-2026-6610, GO-2026-6611, GO-2026-6612 and GO-2026-6617. GO-2026-6860 and
  GO-2026-6866 are in the same module but never called.
* `golang.org/x/crypto` v0.55.0 → v0.59.0 (GO-2026-6354, GO-2026-6355, in `x/crypto/ssh`,
  never called) and `golang.org/x/mod` → v0.43.0 (GO-2026-6179, GO-2026-6180, `sumdb`
  verification).
* `google.golang.org/grpc` v1.83.2 → v1.85.0 and `github.com/hashicorp/go-plugin` v1.7.0 →
  v1.8.0, the plugin-protocol stack Terraform talks to.

ENHANCEMENTS:

* **A rejected request no longer reads as a version conflict.** familio answers some malformed
  requests (a missing required parameter, a malformed person uuid) with the same HTTP 409 it
  uses for a stale optimistic-lock token, and every 400 had no category at all. Diagnostics for
  these now say "invalid request" instead of suggesting someone else edited the record
  (go-familio v1.3.0). A stale write still reports a version conflict.

* **`browser = "firefox"` finds more Linux profiles**: Firefox installed through Snap, Flatpak
  or an XDG profile root. The existing profile order still wins (sweetcookie v0.1.0, via
  go-familio v1.4.2).

DEPENDENCIES:

* `github.com/dmalch/go-familio` v1.1.0 → **v1.4.2**. 1.2.0 and 1.4.0 add library surface
  (person search, catalog records) that the provider does not use yet; no provider code
  changed for the bump.
* Indirect dependencies brought to their latest minor versions, including
  `terraform-plugin-log` v0.11.0 and `terraform-registry-address` v0.5.1.
* CI pins golangci-lint v2.15.0.

## 0.16.3

BUG FIXES:

* **`familio_source` survives its person being deleted outside Terraform.** familio answers a
  missing person with HTTP 409 on its sources list. That is the optimistic-lock status, and
  the client read it as a version conflict. A refresh therefore failed with "version
  conflict (stale X-Base-Version)" instead of dropping the source from state, as the other
  resources do. The client now recognizes familio's not-found body and reports not-found
  (go-familio v1.0.2).

* **The `familio_person` data source reports a missing person as not found**, instead of the
  same misleading version conflict.

* **Error messages are readable.** familio's API escapes every Cyrillic letter, so a
  diagnostic showed `"message":"\u041f\u0435\u0440…"`. It now shows the text familio meant,
  for example «Персона не найдена».

## 0.16.2

SECURITY:

* `google.golang.org/grpc` v1.79.3 → v1.83.2 and `golang.org/x/text` v0.38.0 →
  v0.41.0. govulncheck reports 0.16.1 as reachable by GO-2026-6061, GO-2026-6348
  (HTTP/2 DATA-frame heap exhaustion), GO-2026-6443 (panic on a missing
  `:authority`/`Host`) and GO-2026-5970 (`x/text` infinite loop). The gRPC findings
  are in the server half Terraform talks to over a local plugin socket, so the
  practical exposure is small, but every scanner flags the binary until it moves.

BUG FIXES:

* **Reading credentials from a logged-in browser now works.** `browser` /
  `FAMILIO_BROWSER` was effectively broken, in a way that looked like an expired
  session: familio's `t` cookie holds a JSON object, and Go's `net/http` silently
  drops the `"` bytes that are illegal in a cookie value, so the credential arrived
  shredded and every call came back "not logged in". The underlying client now
  percent-encodes such values, as a browser does. If you worked around this by
  pasting `cookies` by hand, you no longer have to.

ENHANCEMENTS:

* **A version conflict is now distinguishable from a validation error.** familio
  guards the person, biography and source-comment writes with an optimistic-lock
  token; a stale one answers HTTP 409. The client previously flattened that into the
  same opaque string as a 400, so a genuine "someone else edited this" collided with
  "your input was rejected". Diagnostics for a stale write now say so.

* Fewer requests per apply: the client takes its bearer from the session cookie it
  already holds instead of fetching and scraping a familio.org HTML page on every
  token refresh.

DEPENDENCIES:

* `github.com/dmalch/go-familio` v0.6.0 → **v1.0.1**. The library's exported surface
  is now covered by semver; no provider code changed for the bump.
* Built with Go 1.27.

## 0.16.1

ENHANCEMENTS:

* **Creating a person with `tags` is now one request instead of three.** The create path was
  reusing the general reconciler, which reads the person's current tags, writes the diff, then
  reads the result back — but a person created moments earlier provably has no tags, and
  familio's assign endpoint already answers with the resulting tag list (its unassign
  counterpart is the one that returns 204 empty). So the before-read and the readback are both
  dead weight on create, and `tags = []` now issues no tag request at all. The client is
  rate-limited to 2 req/s, so this is roughly a second off each tagged person's create. No
  schema change, and update/refresh behaviour is unchanged.

## 0.16.0

FEATURES:

* **New `familio_tag` resource.** familio's «метки» — the coloured labels of the
  `/profile/my-tags` catalogue, used to group persons. `name`, `color` and `description` all
  edit in place. `color` is a palette **code** (`mint-mist`, `rose-mist`, …), not a hex, and is
  validated against the seven familio accepts; the computed `hex` exposes the fill the web UI
  paints it with for configs that render tags themselves.
* **`familio_person` gains an authoritative `tags` attribute.** A set of tag ids the provider
  makes familio match exactly — assigning the missing and unassigning the extra in at most two
  requests. It follows the same convention as `sources`: omit the attribute to leave a person's
  tags unmanaged, `[]` to remove them all. Removing an id only unassigns the tag; it never
  deletes it.
* **New `familio_tags` data source.** The account's tag catalogue, whose point is name → id
  resolution: `data.familio_tags.all.by_name["Проверить в архиве"]` yields the id that `tags`
  takes, so a config can reference tags it does not create without hardcoding an opaque number.
  Also exposes `ids` and the full `tags` records.

NOTES:

* **`familio_tag` is keyed by an integer, not a uuid.** Alone among familio resources, a tag's
  `id` is a small sequential number — so it is an `Int64` attribute, `familio_person.tags` is a
  set of numbers, and `terraform import familio_tag.x 2832` takes digits. Passing a uuid is
  rejected with a message saying so.
* **Tags are a Familio Plus feature.** Without a subscription only one tag is usable — the one
  familio flags via the computed `is_free`. The API returns the others regardless and Terraform
  can manage them, so the provider surfaces the flag rather than enforcing the limit.
* **No optimistic locking on tags.** Unlike `/basic`, `/biography` and source comments, the
  familio tags endpoints carry no `X-Base-Version` header, so a concurrent edit to a tag is
  last-write-wins rather than a 409 conflict.
* **Deleting a `familio_tag` detaches it from every person**, including persons this
  configuration does not manage.
* Bumped `go-familio` to v0.6.0, which adds the tags client surface.

## 0.15.0

FEATURES:

* **`familio_marriage` gains an optional `place` (#30).** The wedding's settlement UUID —
  familio's «Место» on the wedding event — expressed the same way `familio_person`'s birth/
  death/christening places are. Edited in place like `comment` (though, as with any date/
  comment edit, familio has no event edit, so the underlying wedding event is recreated and
  its read-only `uuid` rolls).

## 0.14.1

BUG FIXES:

* **Source comments work again.** Creating or editing a `familio_source` (or a `sources` entry
  on `familio_person`) with a `comment` failed against the live API with HTTP 409 «Не указана
  дата-время последнего обновления источника». familio now guards the source comment edit with
  the `X-Base-Version` optimistic-lock header; the fix ships in `go-familio` v0.3.1
  (`UpdateSourceComment` sends the source's `updatedAt`). Bumped `go-familio` to v0.3.1.

## 0.14.0

FEATURES:

* **New `familio_tree` data source (#24).** Breadth-first crawls the persons connected to a
  root person and returns each with normalized relations — `parents`, `spouses`, `children` —
  in the terraform graph, replacing the out-of-band BFS crawl every tree onboarding needed to
  harvest the UUIDs to import against. Bound the walk with `direction` (up / down / component),
  `surname` (keep married-in branches out), and `depth`. Each spouse carries `marriage_uuid`,
  so the crawl also yields ready-made `familio_marriage` import ids. Backed by `go-familio`
  v0.3.0's `CrawlTree`.
* **`familio_person` data source now exposes `marriages` (#23, #24).** A list of the person's
  unions — `{ spouse_uuid, marriage_uuid }` — where `marriage_uuid` is the underlying wedding
  event's uuid. This makes an existing union discoverable from terraform: pair it with the
  person's uuid to `terraform import` a `familio_marriage` (`"<person_uuid>:<marriage_uuid>"`).
  (Importing `familio_marriage` was already supported; the union uuid was just not discoverable
  declaratively before.) Backed by `go-familio` v0.3.0's `DeriveRelations`.

ENHANCEMENTS:

* The provider's `browser` credential option now falls back to the **`FAMILIO_BROWSER`** env
  var, matching how `cookie`/`session_token` fall back to `FAMILIO_COOKIES`/`FAMILIO_SESSION`.
  This lets `FAMILIO_BROWSER=chrome make testacc` (and scripted runs) use the built-in
  browser-cookie extraction with no HCL. (macOS may require Full Disk Access.)

MAINTENANCE:

* Bumped `go-familio` to v0.3.0.

BUG FIXES:

* **`familio_person` life events are now preserve-on-omit (#22).** Importing a person to enrich
  it no longer clobbers curated data the config does not carry. Two levels of preservation:
  * **Whole block** — omitting the `birth`, `death` or `christening` block leaves that event
    **unmanaged and untouched** on familio (same contract as the `sources` block): the provider
    neither reads it into state nor overwrites it. Declaring the block opts back in to managing
    it. (As a result, `terraform import` brings life-event blocks in as unmanaged/null — you
    declare the ones you want to manage.)
  * **Within a managed block** — an omitted `comment`, `place` or `parents` is **preserved by
    merging from the person's current event**, so setting a birth `date` no longer strips its
    comment or parent links. These fields are `Optional + Computed` (`UseStateForUnknown`);
    clear them explicitly with `""` / `[]`. `date` is authoritative within a managed block
    (declare it when you manage the block).

  To remove an event entirely, delete it in the familio UI. (A `Computed` nested-object
  attribute triggers a perpetual "known after apply" plan in terraform-plugin-framework, so
  whole-block/date preservation is handled in the resource's Read/Update rather than the schema.)

## 0.13.0

FEATURES:

* **`familio_person` now manages the person's biography** — the free-text «tab=2» life
  description — via a new optional `biography` attribute. It is set at create time and edited
  **in place** (a `~ update`, never a replacement), backed by familio's `/biography`
  sub-resource (`PUT` with its own `X-Base-Version` optimistic-lock token, distinct from
  `/basic`). Requires `go-familio` v0.2.0.

## 0.12.1

MAINTENANCE:

* **HTTP client extracted to a standalone module.** The reverse-engineered familio.org client,
  previously vendored under `internal/familio/`, now lives in its own repo and Go module
  [`github.com/dmalch/go-familio`](https://github.com/dmalch/go-familio) (pinned in `go.mod`), so
  the same HTTP layer is reusable from CLIs and scripts. No user-facing behavior change: the
  provider's schema, resources, and data sources are unchanged. The Terraform-specific bridges
  (`internal/tfdate`, `internal/tfsource`, `internal/config`) stay in this repo.

## 0.12.0

BUG FIXES:

* **`familio_source` decodes the catalog as an object `{key, hidden}`** rather than a plain string,
  matching the familio.org API response shape.

## 0.11.0

FEATURES:

* **New data source `familio_settlement`** — look up a settlement (place) by UUID and get its
  canonical `name`, administrative requisites (`region`/`district`/`as_of_year`), `type`, `status`,
  `additional_names` and `latitude`/`longitude`. Resolves and validates the settlement UUIDs that
  `familio_person`'s birth/death/christening places and `familio_source` reference, and makes
  configs self-documenting. Backed by `GET /api/v2/settlements/<uuid>`.

## 0.10.0

ENHANCEMENTS:

* **`familio_marriage` now edits the marriage date and comment in place** instead of forcing a
  destroy/recreate ([#15](https://github.com/dmalch/terraform-provider-familio/issues/15)).
  Changing `marriage_date` or `comment` plans as a `~ update`, not a `-/+ replacement`. familio has
  no event edit and wedding events don't upsert, so under the hood the provider rebuilds the wedding
  event (delete + create) — exactly as it already does for a person's christening — which means the
  computed `uuid` (and `created_at`/`updated_at`) is regenerated on such an edit and shows as
  "known after apply". Changing `partners` still forces replacement: the partner pair is the
  marriage's identity, so a different pair is a different marriage.

## 0.9.0

FEATURES:

* **New resource `familio_source`** — manage a person's source citations (the «Источники» tab).
  A source references a catalogued entity (an archival document — `case`/дело — or a
  `catalog_person` index record) via `reference_uuid` + `type` (+ `catalog_key` for
  catalog-person records); the reference is immutable while `comment` edits in place.
  `name`/`requisites`/`years`/`catalog` are read back from familio. Imported by
  `"<person_uuid>:<reference_uuid>"`.
* **`familio_person` gains a `sources` block** — the same citations managed inline as an
  authoritative list (the provider makes familio match it exactly; `sources = []` removes all,
  an omitted block leaves them unmanaged).

NOTES:

* A given person's sources should be managed through **one** surface — the inline
  `familio_person.sources` block **or** standalone `familio_source` resources — not both (like
  `aws_security_group` inline rules vs. `aws_security_group_rule`). `catalog_key` is write-only at
  the familio API, so it is not recovered on import/refresh.

## 0.8.0

BREAKING CHANGES:

* **`familio_person` life events are now nested blocks.** The flat `*_date` / `*_place` /
  `*_comment` attributes and the top-level `parents` set are replaced by three blocks —
  `birth`, `death`, `christening` — each grouping that event's `date`, `place` and `comment`
  (and, for `birth`, `parents`):

  ```hcl
  # before (≤ 0.7.0)                # after (0.8.0)
  birth_date  = { year = 1880 }     birth = {
  birth_place = "<uuid>"              date    = { year = 1880 }
  parents     = [a.uuid, b.uuid]      place   = "<uuid>"
                                      comment = "..."
                                      parents = [a.uuid, b.uuid]
                                    }
  ```

  This mirrors familio's own model (a date, place, comment and parents are all facets of one
  event) and keeps the resource flat-free as more event fields are added. Update configs and
  re-`import` / refresh state. The `date` block's contents (year/month/day, circa, range,
  end_*, calendar) and all behaviour (in-place editing, no permadiff, a place/comment recorded
  even with an unknown date) are unchanged.

## 0.7.0

FEATURES:

* **`familio_person` can now record where a life event happened** — three new optional
  attributes take a familio settlement UUID (the same id `familio_settlement_persons` / the
  `familio_person` data source return):
  * `birth_place` — familio's «Место рождения», recorded on the birth event.
  * `death_place` — «Место смерти», on the death event.
  * `christening_place` — on the «Крещение» (baptism) event.

  Places edit **in place** (no resource replacement), ride the same event upsert as the date,
  and read back without a permadiff. A place set without its date still records the event (e.g.
  a known `death_place` with an unknown death date), so a known place is never silently dropped.
  Internally the provider sends familio's required structured settlement object
  (`{"uuid": …}`); a bare UUID string is rejected by the API, which is why this previously could
  not be expressed.

* **Event comments.** familio events carry a free-text comment (примечание); it is now
  exposed everywhere the provider manages an event:
  * `familio_person` — `birth_comment`, `death_comment`, `christening_comment` (edited in
    place alongside the date/place).
  * `familio_marriage` — `comment` on the wedding event (changing it forces replacement, like
    the partners/date, until wedding events can be edited in place).

  (`familio_event` already had `comment`.)

## 0.6.0

FEATURES:

* **New data source `familio_person`** — look up a single person by UUID. It surfaces the
  owning account (`owner_id`, which is absent from the settlement list and previously needed a
  raw API call) plus names, gender, privacy, the formatted birth/death/christening dates, and
  the person's relationships as UUID sets: `parents`, `spouses` and `children`. This makes
  importable tree nodes discoverable declaratively — e.g. walk a person's `parents` to adopt
  ancestors that aren't tagged to a settlement — and lets configs tell your own tree from other
  researchers' profiles or catalog rows by filtering on `owner_id`.

## 0.5.0

FEATURES:

* **Date blocks now express familio's full complex-date model.** Every date attribute
  (`familio_person` birth/death/christening, `familio_marriage.marriage_date`,
  `familio_event.date`) gains optional fields, mirroring the sibling
  `dmalch/terraform-provider-genealogy` date model:
  * `circa` — an approximate date (familio's `about` type), e.g. `{ year = 1846, circa = true }`.
  * `range` — an open bound or span: `before`, `after`, or `between`. `between` takes a
    second endpoint via `end_year`/`end_month`/`end_day`, e.g.
    `{ year = 1846, range = "between", end_year = 1850 }`.
  * `calendar` — `gregorian` (default) or `julian`, for pre-1918 records.

  Plain `{ year = 1846 }` keeps working unchanged. familio carries a single whole-date type,
  so `circa` and `range` are mutually exclusive (and per-endpoint `end_circa` is not
  supported); combining them is rejected at plan time rather than silently writing a wrong date.

BREAKING CHANGES:

* **`familio_event` no longer has a separate `end_date` block.** A date span is now expressed
  within the single `date` block via `range = "between"` and `end_year`/`end_month`/`end_day`
  (e.g. `date = { year = 1878, range = "between", end_year = 1890 }`), so the same date model
  is used across every resource. Update any `familio_event` using `end_date`.

## 0.4.2

BUG FIXES:

* **Fixed `terraform import familio_person` silently overwriting an existing person's
  birth date.** When a person is also a parent, familio returns their children's birth events
  on the same `/events` list (where the person holds the `parent` role), so the read picked
  the wrong (or an empty) birth event and imported `birth_date` as `null` — the next `apply`
  then re-asserted the config value with no diff, clobbering the real date (e.g. a known
  b.1889 became b.1890). The birth date is now read from the person's *own* birth event (the
  one where they are the `child`), matching how `parents` is already read.
* **A failed read of a person's events is now a hard error instead of a silent warning**, so
  managed dates and parents can no longer drift to `null` when the events sub-resource is
  unreachable.

## 0.4.1

ENHANCEMENTS:

* `familio_event` now accepts the `godparent` (Восприемник) and `warranter` (Поручитель) event
  types. Per familio's own data model (confirmed by their team) these are single-subject events
  recorded on the godparent/witness — familio does not link them to the godchild/party, so name
  that person in `comment`.

## 0.4.0

FEATURES:

* **New resource `familio_event`** — a single-subject life-fact event on a person, covering the
  long tail of familio's ~50-type event catalogue (residence/`location`, `profession`,
  `education`, `militaryService`, `militaryAward`, `award`, `citizenship`, `emigration`,
  `burial`, …). Attributes: `person`, `type` (validated against the catalogue), `date`, optional
  `end_date` (making the event a date range), and a free-text `comment`. Imported by
  `"<person_uuid>:<event_uuid>"`. birth/death/baptism (on `familio_person`), marriages
  (`familio_marriage`) and the two-participant godparent/warranter events are intentionally not
  handled here, so resources never contend for the same event.

NOTES:

* `familio` has no in-place event edit, so changing any `familio_event` attribute forces
  replacement (Terraform deletes and recreates the underlying event).

## 0.3.0

FEATURES:

* **`familio_person` gains `christening_date`** — a person's baptism (familio's «Крещение»)
  event, as a nested `{year, month, day}` block. Set it to record the christening, remove it
  to delete the event. Edited in place (unlike birth/death, a baptism event does not upsert, so
  a change deletes and recreates it).

## 0.2.0

FEATURES:

* **`familio_person` now manages parents:** a new `parents` set (0–2 person UUIDs) links a
  person to their parents via the child's birth event. familio stores parents as
  gender-agnostic participants, so the set mirrors `familio_marriage.partners` — order does
  not matter and each parent's father/mother role is inferred from their own gender.

ENHANCEMENTS:

* **`familio_person` life-event dates and parents are now edited in place.** Changing
  `birth_date`, `death_date`, or `parents` updates the person without recreating it (the birth
  event is upserted; a removed `death_date` deletes the death event). These no longer force
  replacement.

BUG FIXES:

* **Fixed `familio_person` updates of name / gender / privacy**, which previously failed with
  HTTP 400 «Не указана дата последнего обновления информации». The optimistic-lock token is
  sent in the `X-Base-Version` header (= the last-read `updatedAt`), not a request-body field.
* Added `UseStateForUnknown` plan modifiers to the computed name/privacy attributes, removing
  spurious "known after apply" diffs on unrelated updates.

## 0.1.0

FEATURES:

* **New data source:** `familio_settlement_persons` — list every person linked to a
  familio.org settlement, with an optional client-side `catalog_key` filter.
* **New resource:** `familio_person` — full create / read / update / delete + import for a
  family-tree person: names (first / last / patronymic / maiden), gender, privacy, and
  birth/death dates (nested `{year, month, day}` blocks). Imported by person UUID.
* **New resource:** `familio_marriage` — a marriage between two persons, modelled as the
  underlying `wedding` event that links them (an association resource). Full CRUD + import.
  Imported by `"<partner_person_uuid>:<wedding_event_uuid>"`.
* **Authentication:** familio.org session via a raw `cookie` header, a bare `session_token`,
  or `browser` extraction — each with `FAMILIO_COOKIES` / `FAMILIO_SESSION` env fallbacks. The
  session cookie is exchanged for the API's JWT bearer automatically.

NOTES:

* Editing an existing event's date in place is not yet supported, so changing a
  birth/death/marriage date forces resource replacement.
* Unofficial — not affiliated with, endorsed, or sponsored by Familio.
