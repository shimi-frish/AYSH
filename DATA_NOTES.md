# Data notes and limitations

- Settlement locations are general place-centre points derived from OpenStreetMap (`place=*`) objects exported through Overpass Turbo.
- The curated dataset contains 49 matched settlement records. Seven entries in the settlement inventory did not receive a match in this export; see `osm_match_audit.csv`.
- Population values are carried over from the user-provided settlement database and have not been independently validated against an authoritative statistical source.
- Name matching may use transliteration and aliases; verify the audit table before formal use.
- This publication intentionally excludes the original source document and detailed narrative fields. It contains only settlement-level names, general population values, place type and general settlement coordinates. It excludes facility locations, access routes, security information, personal/family names and infrastructure coordinates.
- OSM data is available under the Open Database License (ODbL); attribution is required. See https://www.openstreetmap.org/copyright.
