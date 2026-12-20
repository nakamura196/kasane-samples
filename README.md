# Sample data for IIIF Kasane

Large sample data for [IIIF Kasane](https://kasane.ldas.jp), kept out of the main repository ([iiif-kasane](https://github.com/nakamura196/iiif-kasane)) and served at https://kasane-samples.ldas.jp by GitHub Pages.

**Each folder has its own license. There is no license for the repository as a whole.**

| Folder | Content | Creator | License |
|---|---|---|---|
| `rotunde/` | Rotunde-Brunnen, 3D Tiles (64 MB) | [noe-3d.at](https://sketchfab.com/www.noe-3d.at) | [CC BY-NC 4.0](http://creativecommons.org/licenses/by-nc/4.0/) (no commercial use) |

## rotunde

- Manifest: https://kasane-samples.ldas.jp/rotunde/manifest.json
- Source: [Rotunde-Brunnen on Sketchfab](https://sketchfab.com/3d-models/rotunde-brunnen-e41df9ccfb674238b06a0640567d6c2d) (creator and license checked on 2026-12-19 and 2026-12-20)
- Changes: converted to 3D Tiles (split into tiles, with simplified levels of detail)
- Known quirk: the bounding volumes are written Y-up, while the 3D Tiles specification is Z-up. Kasane detects and corrects this; other viewers may show the model lying on its side.

## Adding a sample

- Check the creator and license on the original page, and write them in the manifest and the table above.
- GitHub Pages limits: 1 GB per site, about 100 GB of traffic per month, 100 MB per file.
- Keep published URLs stable. Manifest URLs are identifiers.
