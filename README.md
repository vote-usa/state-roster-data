# state-roster-data

Published U.S. state ballot roster snapshots produced by
[vote-usa/state-roster-pipeline](https://github.com/vote-usa/state-roster-pipeline).

Layout:

```
<state>/          # two-letter lowercase code, e.g. ca/, wa/
  elections.json|csv
  candidates.json|csv
  measures.json|csv
  county_directory.json
  county_ballots.json|csv
```

Inputs (`state_catalog.json`, `county_fips.json`, `sources.json`) stay in the
pipeline repo under `data/input/`. The pipeline records the published commit in
`data/input/snapshot.json`.
