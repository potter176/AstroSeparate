# Sources of the sample photographs

`python samples/fetch.py` downloads them from Wikimedia Commons, where each file page gives its
licence. They are not part of the repository or of the packages.

| File | Work and author | Licence | Use |
|---|---|---|---|
| test/milkyway_dense_malin.tiff | Milky Way stars, ESO/C. Malin | CC BY 4.0 | test |
| test/landscape_residencia.tiff | Milky Way over La Residencia, ESO/J. Colosimo | CC BY 4.0 | test |
| test/dust_uhd4010.tiff | Milky Way stretches across the Chilean night sky, ESO/B. Tafreshi | CC BY 4.0 | test |
| test/deepsky_m78.jpg | M78 Wide Field HaLRGB, Eric A. Smith | CC BY-SA 2.0 | test |
| train/colosimo_004.tiff, colosimo_pano.jpg | Paranal beneath the Milky Way; Milky Way, ESO/J. Colosimo | CC BY 4.0 | training |
| train/fugate.tiff | The Milky Way Shines on Paranal, ESO | CC BY 4.0 | training |
| train/heyer.tiff | Milky Way over Paranal, ESO | CC BY 4.0 | training, validation (ground) |
| train/potw1517a.tiff | Milky Way emerges as Sun sets over Paranal, ESO | CC BY 4.0 | validation |
| train/summer_mosaic.jpg | 5 panel mosaic of the northern summer Milky Way, Brainandforce | CC BY 4.0 | training (stars and sky) |
| train/deepsky_eagle_nox.png, neb_*.png | Starless examples of the [Nox](https://github.com/charvey2718/nox) repository, © 2023 charvey2718 | MIT | training (stars and sky); neb_tadpoles: validation |

The test photographs were never used for training.

## Sequences for stacking

`python samples/fetch_frames.py NAME FIRST COUNT` downloads frames of time-lapses by ESO/Y. Beletsky (CC BY 4.0) from
eso.org to `samples/stack/`. They are full-dome JPEG frames of 4096 × 4096 px from a fixed camera.

| Sequence | Frames | Use |
|---|---|---|
| lasilla-timelapse-danish-beletsky | 250 to 263 | test: stars, building, railing, clouds |
| alma-timelapse-1-beletsky | 285 to 296 | test: an antenna that moves |
| lasilla-timelapse-sest-beletsky | 330 to 341 | test |

## Photographs for the sky model

Open Images V7 (images under CC BY 2.0). `training/nightsky_attribution.csv` (`photographs-sky-model.csv` in the
packages) lists the author, the licence and the address of each photo. The sky model also learned from
`summer_mosaic.jpg` and from the starless examples of Nox in the first table, reduced in size. The photos are not
distributed; only the trained weights are.
