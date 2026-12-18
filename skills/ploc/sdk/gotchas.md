# Gotchas

Mistakes to avoid when writing PLOC code.

## Collections

`getAll()`, `find()` and the model lists (`rack.rackItems`, `wine.orders`...) are a `Collection`: an **array with
helpers**. `length`, `[0]`, `reduce`, `slice`, `some` work as on any array; `count`, `isEmpty`, `first`, `last`,
`filterBy`, `sortBy` and `toArray()` are added.

- `map`, `filter` and `slice` return a **Collection**. Use `.toArray()` when you need a plain array.
- `sort`, `reverse` and `splice` change the list itself; `sortBy` returns a copy.
- A model list is `null` or `undefined` when there is none: `wine.orders ?? []`. An array you assign yourself
  (`rack.rackItems = [...]`) stays a plain array, without the helpers.
- Older app versions have a `Collection` without array access and plain arrays as model lists. For code that must run
  there, use `count`, `toArray()` on results, and only array methods on model lists.
- `find(param)` takes a string or an object, and returns a `Collection` (`findFirst` returns the first item or `null`).
  - `wine`, `tastingNotes` and `rack`: a string is a **search text**, matched like the app's search field
    (`find("grand")`: case-insensitive, `find("")` returns everything), and `{ query }` is the object form.
    `{ wineId }` restricts to one wine (see the catalog for which repositories take it). `{ name }` is still
    accepted.
  - Other repositories: a string searches by `name`.
  - An object is forwarded as is to the app, which ignores the keys it does not know: **they are silently ignored and
    every item is returned**. Only use the keys listed above.
  - Anything else than a text search: use `getAll()` then `filter` / `filterBy` in JavaScript.
  - Anything else than a string or an object throws an `SDKError` (`INVALID_PARAMS`).
- Useful helpers: `filterBy(prop, value, { ignoreCase, mode })`, `find(prop, value)` (or `find(fn)`),
  `sortBy(prop, "asc" | "desc")`.
  `prop` accepts a dotted path (`"color.name"`).

```js
const wines = await sdk.cellar.wine.getAll();
return wines.filter(w => w.bottles > 0).sortBy("vintage", "desc").map(w => w.name).toArray();
```

## Async

- Every `sdk.*` call returns a promise: `await` it.
- Relations are loaded lazily: `await wine.getCountry()`, `getRegion()`, `getColor()`... Inside a loop over many wines
  this is slow: load the data you need once, or keep a `Map` of ids.
- `Wine` also exposes `wine.country`, `wine.color`... getters: they only return what is already loaded and are
  `null` otherwise. Prefer the `getX()` methods.

## Return values

- Errors come in two forms, handle both:
  - invalid arguments (missing path or url, wrong type...) and errors reported by the app **throw an `SDKError`**
    (`error.code`, `error.message`): wrap risky calls (network, files, backup, restore) in `try/catch`;
  - methods that return a file or a result (`files.writeText`, `network.download`, `network.request`,
    `csv.createFiles`, `pdf.createFile`, `backup.createBackupFile`...) may also return `null` when the app returns
    nothing: always test the result before using it.
- `findFirst` returns `null` when nothing matches.
- `pdf.createFile(ids)` takes ids (or objects with an `id`). On older app versions a Collection prints
  everything: pass `wines.toArray().map(w => w.id)`.
- `ui.shareFiles` takes a path or an array of paths.
- `ui.openWine` takes an id or `{ id }`.

## Storage

`sdk.storage` is a key/value store **shared by all scripts and mini apps** and synchronized with the cellar:

- prefix keys with the name of your script or mini app (`"my-script.runs"`);
- prefer small separate keys over one big object;
- `get(key, defaultValue)`, `set`, `has`, `remove`.

## Dialogs and user interaction

- `sdk.dialog` has `alert`, `confirm`, `prompt`, `toast`, `pick` and `pickMany`: use them instead of `window.alert` or `prompt`.
- `prompt` returns `null`/empty when cancelled: handle it.
- Do not ask for confirmation for read-only actions.

## Dates

`Wine`, `Order` and `TastingNotes` expose `date` as a `Date` when read. Writes accept a `Date` or seconds since epoch
(not milliseconds).

## Persisting changes

Changing a model property does nothing until you call `await model.save()`. `await model.delete()` removes it.
Ask for confirmation before bulk edits or deletions, and never delete without the user asking for it.

## Reserved names

The app injects `sdk.js` and then `const auth` and `const sdk` before your code. Their names already exist in the
page (mini app) or in the function that wraps your code (script), and **redeclaring one is a `SyntaxError`**
("Identifier ... has already been declared"): the code does not run at all, and nothing warns you when you test in
a normal browser, where the SDK is not injected.

**Never declare** these names (`const`, `let`, `var`, `class`, `function`, or a function parameter at the top level):

- Always, in scripts and mini apps: `sdk`, `auth`.
- In a **mini app**, also every top-level name of `sdk.js`: the full, generated list is in
  [`reserved-names.txt`](reserved-names.txt). It contains the models (`Wine`, `Rack`, `RackItem`, `Order`, `Color`,
  `Region`, `Period`, `Document`, `Collection`...), the core classes (`SDK`, `Authorization`, `Logger`, `SDKError`),
  the services (`UIService`...), the timeout constants and the internal names starting with `_`.

Many of these are natural names in a wine app (`Order`, `Wine`, `Rack`, `Color`, `Region`, `Period`, `Document`):
do not use them for your own classes, variables or functions. Prefix your own names or use clearer ones
(`wineCard`, `RackView`, `period`).

How to stay safe:

- **Mini app**: put **all** the page code in an IIFE, `(() => { ... })();`, or in a `<script type="module">`.
  Names declared inside are local and may shadow the globals without error. Still never declare `sdk` or `auth`, not
  even inside, because that would hide the real object.
- **Script**: the code already runs inside a function; only `sdk` and `auth` are taken. Do not declare them.
- `sdk` is also available as `window.sdk` / `globalThis.sdk` (the app assigns it). Outside PLOC (normal browser) it
  is missing: test with `typeof sdk === "undefined"` (or `!window.sdk`) before using it.
- Do not load `sdk.js` yourself in a mini app: the app has already injected it and the page would fail.
- The SDK is injected in the main frame only, not in iframes.

`reserved-names.txt` is generated from `sdk.js` when the SDK changes, so it always matches this SDK version.

## Not available / not public

- `sdk.bridge`, `Authorization`, `Logger`, `SDKError` internals and anything starting with `_` are not public API.
- For network access from the SDK, use `sdk.network` (`request`, `download`, `upload`, `fetchBase64`).

## Compatibility

The SDK ships inside the app: the API available depends on the app version (SDK 1.0.0 = PLOC 7.0 and later).
When in doubt, check `SDK.versionCode` or `await sdk.app.getInfo()`.
