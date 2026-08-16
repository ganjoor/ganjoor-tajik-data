# ganjoor-tajik-data — static API

Same static-API-via-jsDelivr approach as [ganjoor-data](https://github.com/ganjoor/ganjoor-data) — no server,
every "endpoint" below is a plain HTTPS file fetch:

    https://cdn.jsdelivr.net/gh/ganjoor/ganjoor-tajik-data@main/

## Content

- `GET poets/{poetSlug}/poet.json` — Tajik nickname/description for a poet
- `GET poets/{poetSlug}/{catPath}/_cat.json` — Tajik title/description for a category, plus only the children that
  themselves have Tajik content
- `GET poets/{poetSlug}/{catPath}/{poemSlug}.json` — Tajik title and per-verse text (`vOrder` + `tajikText` only)

## This repo does not stand alone

A poem file here has no metre, rhyme, or verse-position/section data — those live in
[ganjoor-data](https://github.com/ganjoor/ganjoor-data) under the *same* id and path. To render a Tajik poem
fully: fetch this repo's poem file for the Tajik text, fetch `ganjoor-data`'s poem file (same
`poets/{poetSlug}/{catPath}/{poemSlug}.json` path) for structure, and merge the two verse lists by `vOrder`.

## Resolving a numeric id

Same scheme as `ganjoor-data`: `index/poets-by-id.json` (flat), `index/cats-by-id/{bucket}.json` /
`index/poems-by-id/{bucket}.json` (bucketed, `bucket = id / 2000`). A missing id here
just means that poet/category/poem has no Tajik content yet — check `ganjoor-data`'s own id index
to confirm the id is valid at all.

## Not included

No comments, bookmarks, reading history, edit/correction history, or any other data linked to a
user account — same allowlist-only approach as `ganjoor-data`.
