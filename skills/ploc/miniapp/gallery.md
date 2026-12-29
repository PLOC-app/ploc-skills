# Sharing a mini app in the community gallery

Only when the user wants to publish in <https://github.com/PLOC-app/ploc-miniapps>. Its `CONTRIBUTING.md` is the
reference: read it if you can, as it may be newer than this page.

## Submit

Add `miniapps/<slug>/index.html` (slug: lowercase words separated by dashes, such as `wine-quiz`) and open a pull
request. A maintainer reviews the code. Once merged, the gallery publishes it at
`https://ploc-app.github.io/ploc-miniapps/<slug>/`.

## Header

All these `<meta>` tags go in the `<head>`, with the viewport tag and `<html lang="...">` (**required**, see below):

```html
<meta name="ploc:name" content="Wine quiz">                <!-- 40 characters max -->
<meta name="ploc:icon" content="quiz">                     <!-- a name from icons.md -->
<meta name="description" content="One sentence.">          <!-- 200 characters max -->
<meta name="author" content="github-username">             <!-- ask the user -->
<meta name="ploc:version" content="1.0.0">                 <!-- increase on every change -->
<meta name="ploc:category" content="fun">                  <!-- dashboard, cellar, tasting, discovery, organization, tools, fun, misc -->
<meta name="ploc:permissions" content="read">              <!-- write if it saves, deletes, consumes, restores... -->
```

### Language

The gallery shows the languages of each mini app, and its checks reject a missing or invalid code.

- `<html lang="fr">`: the language the page is written in. The template says `en`: change it to match the UI.
- Only if the mini app is translated, add every language it supports, including the one of `<html lang>`:

```html
<meta name="ploc:languages" content="fr, en, de">
```

This tag only feeds the gallery. The page chooses the language to display itself: see
[`ui-guidelines.md`](ui-guidelines.md#language).

## Rules

- Plain readable code: nothing minified or obfuscated, no `eval` / `new Function`, no iframes, trackers or ads.
- Each script is wrapped in an IIFE (or is a module); never load `sdk.js`.
- Ask with `sdk.dialog.confirm`, saying what will change, before changing or deleting anything.
- All gallery mini apps share one web origin: prefix `sdk.storage` and `localStorage` keys with the slug
  (`wine-quiz.score`).
- Handle a refused access (see [`structure.md`](structure.md#refused-access)).
- Network access only when the mini app is about it, only to the services named in its description, and never to send
  cellar data to a third party.
- No secrets or personal data. Pin the exact version of any library loaded from a CDN, and prefer local files.
- Without `sdk` (normal browser), say so clearly, ideally with demo data.
- No build step; 2 MB maximum for the folder; optional `preview.png` (300 KB max).
