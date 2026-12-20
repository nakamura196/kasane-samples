# Sample data for IIIF Kasane

Large sample data for [IIIF Kasane](https://kasane.ldas.jp), kept out of the main repository ([iiif-kasane](https://github.com/nakamura196/iiif-kasane)) and served at https://kasane-samples.ldas.jp by GitHub Pages.

**Each folder has its own license. There is no license for the repository as a whole.**

| Folder | Content | Creator | License |
|---|---|---|---|
| `rotunde/` | Rotunde-Brunnen, 3D Tiles (64 MB) | [noe-3d.at](https://sketchfab.com/www.noe-3d.at) | [CC BY-NC 4.0](http://creativecommons.org/licenses/by-nc/4.0/) (no commercial use) |
| `gardos-tower/` | Gardoš tower, 3D Gaussian splats (21 MB) | Mladen Milić | [CC BY-NC 4.0](http://creativecommons.org/licenses/by-nc/4.0/) (no commercial use) |
| `utah-capitol/` | Utah State Capitol, Potree point cloud (54 MB) | State of Utah and partners, distributed by [OpenTopography](https://opentopography.org/) | [CC BY 4.0](http://creativecommons.org/licenses/by/4.0/) |

## rotunde

- Manifest: https://kasane-samples.ldas.jp/rotunde/manifest.json
- Source: [Rotunde-Brunnen on Sketchfab](https://sketchfab.com/3d-models/rotunde-brunnen-e41df9ccfb674238b06a0640567d6c2d) (creator and license checked on 2026-12-19 and 2026-12-20)
- Changes: converted to 3D Tiles (split into tiles, with simplified levels of detail)
- Known quirk: the bounding volumes are written Y-up, while the 3D Tiles specification is Z-up. Kasane detects and corrects this; other viewers may show the model lying on its side.

## gardos-tower

- Manifest: https://kasane-samples.ldas.jp/gardos-tower/manifest.json
- Source: [Gardoš tower, Zemun: drone Gaussian splat](https://doi.org/10.5281/zenodo.25243908) on Zenodo (creator and license checked on 2026-12-20)
- Changes: none to the file. The manifest turns the scene 180 degrees about the x axis, because the file is upside down in a y-up viewer

## utah-capitol

- Manifest: https://kasane-samples.ldas.jp/utah-capitol/manifest.json
- Source: [Utah_state_capitol.laz](https://object.cloud.sdsc.edu/v1/AUTH_opentopography/www/education/MatlabTopo/Utah_state_capitol.laz), published by OpenTopography
- Survey: probably [State of Utah Acquired Lidar Data - Wasatch Front](https://doi.org/10.5069/G9TH8JNQ) (2013-2014). The file does not name its survey; this is the only point cloud in the OpenTopography catalog at that place
- License: CC BY 4.0 according to the [data.gov record](https://catalog.data.gov/harvest_record/a45aaff5-5105-43c6-b74e-2cf7fd9c1c68/raw) of that survey (checked on 2026-12-20). The OpenTopography catalog itself leaves the license empty; its [terms](https://opentopography.org/usageterms) allow commercial and non-commercial use
- Changes: converted from LAZ to the Potree 1.7 format with PotreeConverter

## Adding a sample

- Check the creator and license on the original page, and write them in the manifest and the table above.
- GitHub Pages limits: 1 GB per site, about 100 GB of traffic per month, 100 MB per file.
- Keep published URLs stable. Manifest URLs are identifiers.
