# game-catalog

Video game records split out of [TechAPI](https://github.com/GetTechAPI/TechAPI): one JSON file per game, open data under CC BY-SA 4.0.

**962,384 game records** · no tagged release yet · [site](https://gettechapi.github.io/game-catalog/)

![release](https://img.shields.io/github/release-date/GetTechAPI/game-catalog?label=last%20release)
[![validate-data](https://github.com/GetTechAPI/game-catalog/actions/workflows/validate-data.yml/badge.svg)](https://github.com/GetTechAPI/game-catalog/actions/workflows/validate-data.yml)

## Quick start

```bash
curl -s https://gettechapi.github.io/game-catalog/summary.json
```

returns the record count, the data version and the release it was built from.
One record, straight from the repository:

```bash
curl -s https://raw.githubusercontent.com/GetTechAPI/game-catalog/main/data/game/th/the-legend-of-zelda-breath-of-the-wild.json
```

```json
{
  "slug": "the-legend-of-zelda-breath-of-the-wild",
  "name": "The Legend of Zelda: Breath of the Wild",
  "verified": false,
  "source_urls": ["https://www.wikidata.org/wiki/Q17185964"],
  "release_date": "2017-03-03",
  "platforms": ["Wii U"],
  "genres": ["action-adventure game", "role-playing video game", "post-apocalyptic video game"],
  "developers": ["Nintendo Entertainment Planning & Development", "Monolith Soft Inc."],
  "publishers": ["Nintendo"]
}
```

For everything, clone the repository:

```bash
git clone --depth 1 https://github.com/GetTechAPI/game-catalog.git && cd game-catalog
ls data/game/
```

No key is needed. Please cache responses.

## What is in it

One JSON file per game, at `data/game/<bucket>/<slug>.json`, where the bucket
is the first two characters of the slug. A record needs `slug`, `name`,
`source_urls` and `verified`. Optional fields follow TechEngine's game model:
`release_date`, `rating` (0-5), `rating_count`, `metacritic` (0-100),
`playtime_hours`, `platforms`, `genres`, `stores`, `developers`, `publishers`,
`tags`, `esrb_rating`, `background_image`. An unknown value is `null` or left out.

| Belongs here | Belongs in TechAPI |
|---|---|
| Video game titles | Phones, tablets, watches, PDAs |
| Release dates, ratings, platforms, genres | CPUs, GPUs, SoCs, laptops, monitors |
| Developers and publishers (free text) | Brands, and anything scored or verified |

Games are unscored and are not part of the verification layer. They were not
in TechEngine's scoring or verify categories before the split either. Records
do not refer to TechAPI records: `platforms` and `stores` are free text, not
TechAPI slugs.

## Downloads

There is no single bulk file. All records as one JSON Lines file would be
about 370 MB (70 MB gzipped), too large to keep in git. Instead:

- the repository at a release tag: `git clone`, or download
  `https://github.com/GetTechAPI/game-catalog/archive/refs/tags/<tag>.zip`;
- one record at a fixed release:
  `https://raw.githubusercontent.com/GetTechAPI/game-catalog/<tag>/data/game/<bucket>/<slug>.json`.

Each release's notes give the record counts.

## Stability and versioning

Releases are tagged `data-YYYY.MM.DD` on `main`. The `v1` shape and every slug
stay; a removed slug is listed in the release that removes it, and a field
changes meaning only in a new major version. Details: [VERSIONING.md](VERSIONING.md).

## Found a mistake?

[Report a data correction](https://github.com/GetTechAPI/game-catalog/issues/new?template=data_correction.yml)
with a source URL, or [suggest a missing record](https://github.com/GetTechAPI/game-catalog/issues/new?template=data_addition.yml).

## Projects using the data

Using this data in a project? Open an issue to be listed here. A project is
listed only when its owner asks.

## Licence

Code is MIT ([LICENSE](LICENSE)); the records under `data/` are CC BY-SA 4.0
([DATA_LICENSE.md](DATA_LICENSE.md)). Attribution line:

```text
Data from GetTechAPI / game-catalog (https://github.com/GetTechAPI/game-catalog), CC BY-SA 4.0
```

## Contributing

Read the [organisation's contributing guide](https://github.com/GetTechAPI/.github/blob/main/CONTRIBUTING.md).
In this repository, every record cites at least one public reference in
`source_urls`, and pull requests target `develop`.

### Self-check

```bash
python -m app.validate                           # every record
python -m app.validate --changed-since develop   # only records your branch touched
python -m pytest -q
```

The validator reads records one at a time, so the full run fits in a runner's
memory; on a CI runner it took 3 minutes for 962,384 records on 2026-10-31.

CI runs the scoped check on pull requests and the full check on pushes to
`develop` and `main`. `validate-data` and `deploy-pages` use `GITHUB_TOKEN`
only. No workflow runs on a schedule, opens pull requests or issues, or pushes
to a repository. The one other secret is `TECHENGINEBOT_TOKEN`, which only the
comment job of the final check sees.

### Final check

A maintainer adds the `final-check` label to an important PR. The
`final-check` workflow runs the whole-catalog validator, the tests and the
site build on the PR merged into its base. **TechEngineBot** then leaves one
comment with the verdict, and adding the label again edits that comment.
Only the comment job sees `TECHENGINEBOT_TOKEN`, a fine-grained TechEngineBot
token with Pull requests: read and write. Without it, the verdict appears
only in the job summary. Pull requests from forks never get a comment.

### Layout

| Path | What it is |
|---|---|
| `data/game/<bucket>/<slug>.json` | One record per file; the bucket is the first two characters of the slug |
| `app/validate.py` | Validator: required fields, slug, filename and bucket, duplicate slugs, date and rating ranges |
| `site/build.py` | Writes `site/summary.json` and `site/history.json` (generated, not committed) |
| `site/index.html` | The Pages landing page; shows the count from `summary.json` |
| `site/llms.txt`, `site/robots.txt` | A plain-text guide for language models, and crawler rules |
| `tests/` | pytest tests for the validator |
| `.github/workflows/validate-data.yml` | Validator and tests on pull requests and on pushes to `develop` and `main` |
| `.github/workflows/final-check.yml` | Label-triggered full check of a pull request (see [Final check](#final-check)) |
| `.github/workflows/deploy-pages.yml` | Builds `site/` and deploys it to GitHub Pages on pushes to `main` |

### Site

`python site/build.py` writes two files into `site/`. They are not committed;
`deploy-pages` rebuilds and publishes them on every push to `main`. The TechAPI
site reads `summary.json`, so the count still appears there:

- `summary.json`: `{"count", "version", "release", "generated_at"}`. `version`
  is `v1`; `release` is the newest `data-YYYY.MM.DD` tag the build contains, or
  `null`. A tag is made after the release merge, so run `deploy-pages` by hand
  once after tagging to publish it.
- `history.json`: `{"points": [{"sha", "date", "count"}]}`, one point per
  commit that added or removed records.

There is no `catalog.json` listing every record, and the page does not render
one: a million rows cannot be fetched or drawn in a browser.

### Why this repository exists

Games were 962,384 of TechAPI's 1.11M records, 86% of the dataset, for a
category that no other category references. Carrying them made the dump take
over five hours and produced pull requests GitHub could not render or merge.
Hardware stays in TechAPI; games live here.

The records moved out of TechAPI on 2026-09-17. TechAPI keeps a pointer to this
repository at `site/public/v1/games/index.json`, and its site reads this
repository's `summary.json` for the game count.

### Branching (git-flow)

`develop` is the default branch and the integration branch; `main` is the
released state and deploys the site. Work branches are cut from `develop` and
their pull requests target `develop`. A release is a PR from `develop` to
`main`. Pull requests are opened by hand. Nothing here runs on a schedule, and
no workflow opens, approves or merges one.
