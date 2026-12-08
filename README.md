# Armanet Taxonomy v0.1

Released 2026-12-08.

The Armanet Taxonomy gives product categories, brands and cartridges in the 2A market stable IDs.

| File | Contents | Items | Schema |
| --- | --- | --- | --- |
| `categories.json` | The product category tree | 543 | `categories.schema.json` |
| `brands.json` | Manufacturers and product brands | 1077 | `brands.schema.json` |
| `cartridges.json` | Calibers with their dimensions and SAAMI and C.I.P. names | 517 | `cartridges.schema.json` |

## IDs

Each item has a UUID in the `id` field. The ID of an item does not change when its name or other fields change. Armanet does not give the ID of an item to a different item. Store the ID in your catalog, not the name.

Each category has a `parentId`. A top-level category has a `parentId` of `null`. The `path` field holds the names from the top-level category down to the category.

A cartridge can have a `brandId` that refers to an item in `brands.json`, and `compatibleCartridgeIds` that refer to items in `cartridges.json`.

## Versions

Each release has a version, such as `v1` or `v1.1`. Each file holds the version in the `version` field and the release date in the `released` field.

Armanet increments the major version only for a breaking change to the format of the files, such as a removed or renamed field. Armanet increments the minor version for all other changes, such as added, changed or deactivated items and new fields. The ID of an item is the same in all versions. A release does not hold deactivated items. See https://developer.armanet.ai/taxonomy/versioning.

## Contributing

To propose a change, open an issue in this repository. Armanet generates the data files from its own system and does not merge pull requests that change them. See https://developer.armanet.ai/taxonomy/contribute.

## Matching

To find the ID for a name from your catalog, such as `9mm Parabellum` or `S&W`, use the Armanet match endpoints. The match endpoints need an API token. See https://developer.armanet.ai/taxonomy/matching.

## License

Armanet licenses this data under the Creative Commons Attribution 4.0 International License (CC BY 4.0). See https://creativecommons.org/licenses/by/4.0/.

You can share and change the data for any purpose, commercial use included, as long as you give us some attribution.
