# Third-party components

AstroSeparate is freeware, © 2026 Sergio Uruñuela Vergara (see `LICENSE`). It contains the works below, which belong
to their authors and keep their own licences. The full texts are in the `licenses` folder of the program
(`packaging/licenses` and the installed libraries in the source tree).

## AI models

| Weights | Origin | Licence of the origin |
|---|---|---|
| `nox_color.pt` | [Nox](https://github.com/charvey2718/nox) by Christopher Harvey, converted from Keras to PyTorch without changes | MIT, © 2023 charvey2718. These weights stay under MIT |
| `milkyway.pt` | The same weights, fine-tuned for AstroSeparate on synthetic stars over photographs | MIT, © 2023 charvey2718 |
| `nightsky.pt` | [openmmlab/upernet-convnext-tiny](https://huggingface.co/openmmlab/upernet-convnext-tiny), fine-tuned for AstroSeparate to find the sky at night, with an edge refiner trained from nothing | MIT, © OpenMMLab; backbone ConvNeXt, MIT, © Meta Platforms, Inc. and affiliates |

The architecture of the star models follows Nox, whose generator derives from StarNet, © 2018-2019 Nikita Misiura, used
under the MIT licence. The StarNet++ weights, which exclude commercial use, are not included.

### Photographs used for training

They are not distributed with the program. Their authors are credited in `licenses/photographs.md` (photographs of
ESO/J. Colosimo, ESO/B. Fugate (FASORtronics), ESO/H.H. Heyer and Brainandforce, CC BY 4.0, and examples of Nox, MIT)
and in `licenses/photographs-sky-model.csv` ([Open Images V7](https://storage.googleapis.com/openimages/web/index.html),
2959 photographs, CC BY 2.0). They were cropped, resized, recoloured and combined with synthetic stars and noise.
The starting weights of `nightsky.pt` were made with ADE20K, whose images are for non-commercial research; the weights
are published under MIT.

### MIT licence of Nox, StarNet, UperNet and ConvNeXt

> Copyright (c) 2023 charvey2718. Sections of code are Copyright (c) 2018-2019 Nikita Misiura and are used under the
> same MIT License. Copyright (c) OpenMMLab. Copyright (c) Meta Platforms, Inc. and affiliates.
>
> Permission is hereby granted, free of charge, to any person obtaining a copy of this software
> and associated documentation files (the "Software"), to deal in the Software without
> restriction, including without limitation the rights to use, copy, modify, merge, publish,
> distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the
> Software is furnished to do so, subject to the following conditions:
>
> The above copyright notice and this permission notice shall be included in all copies or
> substantial portions of the Software.
>
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT
> NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
> NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM,
> DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT
> OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

## Libraries under the GNU LGPL

| Library | Licence |
|---|---|
| Qt 6, PySide6 and Shiboken, © The Qt Company Ltd. and other contributors | LGPL-3.0 |
| LibRaw, © LibRaw LLC (through rawpy, MIT), without its GPL demosaic packs | LGPL-2.1 or CDDL-1.0 |
| FFmpeg, © the FFmpeg developers (part of OpenCV), built without its GPL parts. Not in the Mac version | LGPL-2.1 or later |
| libquadmath, © Free Software Foundation (Linux package) | LGPL-2.1 or later |

They are used without changes and loaded from separate files in the folder of the program. You can replace any of them
with your own compatible build under the same file name. `licenses/VERSIONS.txt` gives the exact versions and the
address of their source code. If an address stops working, ask for the source code at
<https://github.com/potter176/AstroSeparate/issues>.

Qt also contains third-party code: <https://doc.qt.io/qt-6/licenses-used-in-qt.html>.

## Other libraries

| Library | Licence |
|---|---|
| Python | PSF-2.0 |
| PyTorch | BSD-3-Clause and others |
| Intel oneAPI Math Kernel Library (inside PyTorch; not in the Mac version) | Intel Simplified Software License. Not open source |
| NumPy, SciPy (with OpenBLAS) | BSD-3-Clause |
| OpenCV | Apache-2.0 |
| Pillow | MIT-CMU |
| tifffile, imagecodecs | BSD-3-Clause. Codecs: zlib, libdeflate, XZ, Zstandard, libjpeg-turbo, liblj92, OpenJPEG, Little CMS, jxrlib, libjxl (Highway, Brotli), libwebp, libpng, LERC |
| JasPer, Little CMS, libjpeg (inside LibRaw) | JasPer licence, MIT, IJG |
| ICU (inside Qt) | Unicode licence |
| GCC runtime libraries: libgomp, libgfortran (Windows and Linux) | GPL-3.0 with the GCC Runtime Library Exception, which allows their use in any program |
| psutil | BSD-3-Clause |
| PyInstaller (starts the packaged program) | GPL-2.0 with an exception that allows its use with any program |

This software is based in part on the work of the Independent JPEG Group.

A package built with CUDA also contains NVIDIA's libraries under the NVIDIA CUDA Toolkit licence. The official
packages use the processor and do not contain them.
