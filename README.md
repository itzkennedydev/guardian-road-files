# Guardian road files

The roads and posted speed limits of the United States, in the small files the Guardian app uses to draw a drive along its roads and to show a road's speed limit.

They are made from [OpenStreetMap](https://www.openstreetmap.org/copyright) and hold public roads only. Nothing in them is about any person or family.

**Download:** see [Releases](../../releases). Each release is one month's files.

## What is in a release

| | |
|---|---|
| `10/<x>/<y>.grd` | One file for each map square (zoom 10, about 30 km across) that has roads |
| `tiles.jsonl` | One line for each file: its square, and how many junctions, roads and speed limits it holds |
| `build.json` | Which copy of OpenStreetMap it was made from, with totals |
| `NOTICE.txt` | The license and credit |

A file holds each road's line, its class, whether it is one way, and its speed limit where OpenStreetMap has one. A limit is never guessed. Roads and limits can be missing or wrong. Follow the posted sign.

The first release covers all 50 states and Washington, DC. Puerto Rico is not in it.

## How they are made

The program that makes them, and what every byte of a file means, is free at [guardiansystems.co/open-data](https://www.guardiansystems.co/open-data).

## License

Road files: © OpenStreetMap contributors, available under the [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/). You may copy, share and change them as it says: keep the credit, and share what you make from them under the same license.
