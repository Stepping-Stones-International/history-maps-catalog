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
- `package_type`, currently `history-maps-topic`
- stable `id`
- display `name`
- `publisher`
- semantic `version`
- compatible `history_maps_version`
- `license` and `license_url`
- `status`
- one or more topic paths

## Versioning and compatibility

Three versions are kept distinct:

- **History Maps application version** — the installed application, currently
  `0.1.0`.
- **Topic package version** — the content release, currently `0.1.0` for the
  Second Temple draft. Increment this when the topic’s content changes.
- **Package schema version** — the JSON structure, currently `1.0.0`.

Package versions use semantic versioning:

- patch: corrections that do not change the package structure;
- minor: backward-compatible content or field additions; and
- major: breaking changes requiring importer changes.

The importer must reject unsupported schema versions before writing anything to
the user’s database. It should ignore unknown optional fields, preserve stable
node IDs, and never silently discard fields during an update. An update should
be validated and previewed before it changes an existing imported topic.

The catalog pins an exact repository commit. Existing users remain on their
installed package version until they explicitly approve an update.

## Contributor index repositories

Each contributor or institution may maintain one index repository containing
one or more exported topic packages:

```text
history-maps-index-contributor/
├── index.json
└── exports/
    └── topic-name/
        ├── manifest.json
        ├── topic.json
        ├── SOURCES.md
        └── ATTRIBUTION.md
```

The root `index.json` identifies the contributor for the catalog:

```json
{
  "schema_version": "1.0.0",
  "index_type": "history-maps-contributor-index",
  "id": "stepping-stones",
  "name": "Stepping Stones International",
  "kind": "organization",
  "website": "https://steppingstonesinternational.org",
  "github": "Stepping-Stones-International",
  "description": "Historical teaching topics maintained by Stepping Stones International.",
  "exports": [
    {
      "id": "second-temple",
      "name": "Second Temple Jewish Context",
      "path": "exports/second-temple/manifest.json"
    }
  ]
}
```

Index metadata must not contain passwords, access tokens, private keys, or
private contact information. Each export retains its own version, license,
source, attribution, and compatibility metadata. The catalog review pins the
index repository to an exact commit and approves individual export paths from
that commit.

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
