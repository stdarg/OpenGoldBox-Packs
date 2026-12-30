# OpenGoldBox asset packs

[Download the current packs](https://github.com/stdarg/OpenGoldBox-Packs/releases/latest) for [OpenGoldBox](https://github.com/stdarg/OpenGoldBox).

## Play

Open **Options → Interface → Manage asset packs** and choose your game. In **Browse**, select a pack and choose **Download and install**. For offline use, download the ZIP from Releases and choose **Add local pack**. The automatic source archives on GitHub contain catalog metadata only.

**Load order** lists enabled packs from first to last. Priority 1 wins for each portrait, complete wall set, monster pose pair, projectile or close-up. Select a pack to see its credits and compare overlapping images. You can move or disable it without deleting your files. A category set to **Original** ignores all packs.

## Contribute art

Use the [creator guide and pack format](https://github.com/stdarg/OpenGoldBox/blob/main/dev_tools/replacement_art_creator/README.md#asset-pack-readme) and the [packaging tool](https://github.com/stdarg/OpenGoldBox/blob/main/tools/asset_packs.py). Submit a pull request with the generated catalog entry in `catalog/` and a link to the versioned ZIP and its source for review. Include the creators’ chosen credits, license and redistribution permission. Only submit art you are entitled to distribute. Keep commercial game assets, code and secrets out of packs.

The first pack contains [replacement artwork](https://github.com/stdarg/OpenGoldBox/tree/9096c9dfefd726bf4c5ceabfbbb706805a953d95/asset-pack) generated for OpenGoldBox using OpenAI’s image generation tools. OpenGoldBox contributors distribute this collection under the [Mozilla Public License 2.0](LICENSE). Each additional pack lists its own terms and credits.

## Release format

Each JSON file in `catalog/` describes one current pack. The release contains a signed `catalog-v1.json` and the changed ZIPs. Each entry specifies a fixed release tag, version, game IDs, coverage, credited previews, byte counts and a SHA-256 digest. Earlier ZIPs remain at their versioned URLs.

The catalog envelope carries a base64 payload and an RSA-SHA256 signature over the decoded payload bytes. OpenGoldBox verifies that signature with the public key in the game. A copy of the public key is included here for independent verification. No signing credentials belong in this repository.

## Publishing

Maintainers upload new packs to a draft release. The [publishing workflow](.github/workflows/publish.yml) then signs the catalog and makes the release public, once the owner approves the run. The [release steps](https://github.com/stdarg/OpenGoldBox/blob/main/docs/ASSET-PACKS.md#asset-packs-releasing) work from any computer and do not need the signing key.
