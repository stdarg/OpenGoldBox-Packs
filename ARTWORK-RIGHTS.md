# First-party artwork provenance and rights

The first-party asset packs contain optional OpenGoldBox replacement art. Their
earlier catalog gave every pack the same contributor credit and MPL label.
The revised metadata directs readers here for the applicable information. It
makes no blanket copyright or licensing claim for the artwork.

The U.S. Copyright Office distinguishes images generated without sufficient
human authorship from creative human changes and creative selection or
arrangement. The pack review applies that distinction to the distributed
contents. It does not determine the rights status of every image in every
jurisdiction. See the [Copyright Office report on AI-generated output](https://www.copyright.gov/ai/Copyright-and-Artificial-Intelligence-Part-2-Copyrightability-Report.pdf).

## Released files reviewed

The five packs below were inventoried from the ZIPs in the signed
[packs-005 catalog](https://github.com/stdarg/OpenGoldBox-Packs/releases/tag/packs-005).
The ZIPs contain the listed images and generated manifests. The Fantasy
Character Portraits ZIP also contains a portrait index. The review found no
bundled game executable, original game data file, generation prompt, or
separate third-party notice.

| Pack | Distributed artwork | Evidence and scope |
| --- | --- | --- |
| Fantasy Character Portraits | 972 PNGs and the portrait index | The source identifies the replacement art as generated. The [category builder](https://github.com/stdarg/OpenGoldBox/blob/main/tools/build_art_packs.py) applies a fixed crop and resize and retains the race, class and gender index. Individual images carry no named credit. Any creative contribution in selecting or arranging the collection is unverified. |
| Pool of Radiance NPC Portraits | 56 NPC and shop PNGs | The [source tree](https://github.com/stdarg/OpenGoldBox/tree/main/asset-pack/portraits) records the replacement-image catalog and prompts. The release applies the category builder’s resize. Links to named characters and shops identify what the images replace. They do not establish ownership of the original characters. |
| Pool of Radiance First-Person Walls | 1,680 PNGs in 168 wall sets | The [wall creation guide](https://github.com/stdarg/OpenGoldBox/blob/main/dev_tools/replacement_art_creator/README.md) describes creating a replacement wall and deriving its perspective views. The release retains the PNGs as supplied. Creative edits or contributions for individual source images have not been independently attributed. |
| Pool of Radiance Monster Combat Sprites | 440 ready and action PNGs | The [sprite creation and review guide](https://github.com/stdarg/OpenGoldBox/blob/main/dev_tools/combat_sprite_catalog/README.md) records generation, selection, review, and deterministic repairs used for some poses. The published entries carry no named artist credits. Rights in individual edits and curation remain unverified. |
| Pool of Radiance Projectiles and Misc | One boulder PNG | The [source change](https://github.com/stdarg/OpenGoldBox/commit/020ae9015) identifies the projectile as the boulder extracted from the replacement hill giant’s ready pose. Its source is replacement art. The pose and extraction do not establish a separate rights grant for that sprite. |

Earlier archives remain available. The metadata revision preserves each art
file and the portrait index byte for byte, and it preserves any named image
credits. The MPL notice still applies to covered source in the repositories.
The actual terms of any identified human contribution or third-party work take
precedence over this inventory. See the [repository license](LICENSE) and the
[Mozilla Public License](https://www.mozilla.org/en-US/MPL/2.0/).
