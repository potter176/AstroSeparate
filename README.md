# AstroSeparate

*[English below](#english)*

Programa gratuito para editar fotos de astrofotografía en tu ordenador: separa las estrellas del cielo con inteligencia
artificial, edita el cielo y el suelo por separado y apila series de fotos. Ninguna foto sale de tu ordenador.

**Creado por Sergio Uruñuela Vergara.** © 2026. Todos los derechos reservados.

![Apilado de un paisaje nocturno](images/stacking.jpg)

## Descargar

Descárgalo solo de la sección [Releases](https://github.com/potter176/AstroSeparate/releases/latest) de esta página.

| Sistema | Archivo |
|---|---|
| Windows de 64 bits | `AstroSeparate-2.0.1-setup.exe` |
| Mac con Apple Silicon (M1 o posterior), macOS 14 o posterior (**preliminar**) | `AstroSeparate-2.0.1-macos-arm64.dmg` |
| Linux de 64 bits (Ubuntu 22.04 o posterior) | `AstroSeparate-2.0.1-linux-x86_64-cpu.tar.gz` |

Estas versiones usan el procesador, no la tarjeta gráfica. Se recomiendan 16 GB de memoria.

**Windows.** Abre el archivo y sigue los pasos. No hace falta ser administrador. El programa no está firmado, así que
Windows puede mostrar un aviso: pulsa *Más información* y *Ejecutar de todas formas*. Para quitarlo, ve a
*Configuración → Aplicaciones*.

**Mac (versión preliminar).** Pasa las pruebas automáticas en un Mac, pero todavía no se ha probado a mano. Si algo falla,
cuéntalo en [Issues](https://github.com/potter176/AstroSeparate/issues). Abre el archivo y arrastra AstroSeparate a *Aplicaciones*. No está firmado con una cuenta de Apple, así que la
primera vez macOS lo bloquea. Intenta abrirlo, cierra el aviso y ve a *Ajustes del Sistema → Privacidad y seguridad*;
baja hasta *Seguridad*, pulsa *Abrir igualmente* y confirma. Solo hace falta una vez. No hay versión para Mac con
procesador Intel, porque PyTorch, la biblioteca de inteligencia artificial, ya no los admite.

**Linux.** Descomprime el archivo y ejecuta `./AstroSeparate`, o `./install.sh` para añadirlo al menú
(`uninstall.sh` lo quita). Si no se abre, instala `libxcb-cursor0`.

Para comprobar la descarga, compara su SHA-256 con el de `SHA256SUMS.txt`.

## Qué hace

- Separa las estrellas y deja intactos árboles, montañas y edificios.
- Reduce, colorea o quita las estrellas y edita el fondo sin tocar la foto original.
- Encuentra el cielo, y puedes corregir la máscara con un pincel.
- Apila fotos de trípode alineando el cielo y el suelo por separado.
- Abre JPEG, PNG, TIFF y RAW. Exporta TIFF de 8, 16 y 32 bits, PNG y JPEG.

La interfaz está en inglés.

## Límites conocidos

- La detección del cielo se equivoca a veces, sobre todo con agua o espejos que lo reflejan. Revisa el borde.
- La montura de seguimiento y la calibración con darks, flats y bias solo se han probado con series sintéticas.

## Licencia

Es gratis para uso personal y profesional, y tus imágenes son tuyas. No se puede redistribuir, revender ni publicar
modificado: para compartirlo, comparte esta página. Lee la [licencia](LICENSE). Las bibliotecas y los modelos de otras
personas conservan sus licencias: [THIRD_PARTY.md](THIRD_PARTY.md).

¿Un problema o una pregunta? Escribe en [Issues](https://github.com/potter176/AstroSeparate/issues).

---

## English

Free program to edit astrophotography on your computer: it separates the stars from the sky with artificial
intelligence, edits sky and foreground apart, and stacks sequences of photos. No photo leaves your computer.

**Created by Sergio Uruñuela Vergara.** © 2026. All rights reserved.

**Download** it only from the [Releases](https://github.com/potter176/AstroSeparate/releases/latest) of this page: the
`setup.exe` file for 64-bit Windows, the `dmg` file for Macs with Apple silicon (M1 or newer, macOS 14 or newer), or the
`tar.gz` file for 64-bit Linux (Ubuntu 22.04 or newer). They use the processor, not the graphics card. 16 GB of memory are recommended.

**Windows.** Open the file and follow the steps; administrator rights are not needed. The program is not signed, so
Windows may show a warning: choose *More info*, then *Run anyway*.

**Mac (preliminary version).** It passes the automatic tests on a Mac, but nobody has tried it by hand yet. If something fails,
please report it in [Issues](https://github.com/potter176/AstroSeparate/issues). Open the file and drag AstroSeparate to *Applications*. It is not signed with an Apple account, so macOS blocks it
the first time. Try to open it, close the warning, and go to *System Settings → Privacy & Security*; scroll down to
*Security*, click *Open Anyway* and confirm. This is needed only once. There is no version for Intel Macs, because
PyTorch, the artificial-intelligence library, no longer supports them.

**Linux.** Unpack the file and run `./AstroSeparate`, or `./install.sh` to add it to the menu. If it does not open,
install `libxcb-cursor0`.

**Known limitations.** The sky detection makes mistakes, above all with water or mirrors that reflect the sky. The
tracking-mount mode and the calibration with darks, flats and bias were tested on synthetic sequences only.

**Licence.** Free for personal and professional use, and your images are yours. It may not be redistributed, resold or
published in modified form: to share it, share this page. See the [licence](LICENSE) and
[THIRD_PARTY.md](THIRD_PARTY.md). Questions and problems: [Issues](https://github.com/potter176/AstroSeparate/issues).

---

Foto de la captura / Photograph in the screenshot: ESO/Y. Beletsky, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/),
apilada con el programa / stacked with the program.
