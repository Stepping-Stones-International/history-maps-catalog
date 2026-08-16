# History Maps Catalog Standards

The catalog is a curated allowlist of reviewed topic snapshots. A topic
repository may be updated by its owner at any time, but the catalog points to
an exact reviewed commit and does not follow a branch automatically.

## Required package files

Every topic package must include:

```text
manifest.json
README.md
SOURCES.md
ATTRIBUTION.md
topics/
```

## Required manifest fields

The manifest must provide:

- `schema_version`
- stable `id`
- display `name`
- `publisher`
- semantic `version`
- compatible `history_maps_version`
- `license` and `license_url`
- `status`
- one or more topic paths

Original topic data must use `CC-BY-4.0` unless the catalog maintainers have
approved another compatible license. A `TBD` license is not publishable.

## Content requirements

Topics must document their scope, dates, sources, attribution, geographic
uncertainty, and the distinction between mapped places, reconstructed regions,
and notes. Polygon coordinates use `[longitude, latitude]` pairs and must form
valid closed rings.

Topic packages must not contain executable application code, secrets, or
unlicensed third-party material.

## Review states

```text
draft → review → approved → published
```

Only `approved` packages may be presented as official catalog content. Every
catalog update must be made through a pull request that changes the submodule
to a specific commit. The submitting repository owner cannot approve its own
catalog update.
