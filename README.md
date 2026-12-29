# pixlathe

[![CI](https://github.com/port1991/pixlathe/actions/workflows/ci.yml/badge.svg)](https://github.com/port1991/pixlathe/actions/workflows/ci.yml)

Resize, crop, rotate, flip, grayscale and convert images between PNG, JPEG, GIF, WebP, BMP, QOI, PPM, TGA and TIFF, from one small command-line tool.

pixlathe is an independent project by zatoshi.dev, built with the Blood programming language. It is not affiliated with or endorsed by the Blood project.

![Before and after](examples/before-after.png)

## Features

- Reads PNG, JPEG, GIF (first frame), WebP, BMP, QOI, PPM, TGA and TIFF.
- Writes PNG, JPEG, GIF, WebP (lossless), BMP, QOI, PPM, TGA and TIFF. The output format comes from the output file extension, or from `-f/--format`.
- `--resize WxH`, with `0` for one side to keep the aspect ratio (`--resize 320x0`).
- `--fit N` scales the image to fit inside an N x N box without upscaling, handy for thumbnails.
- Six resampling filters: `nearest`, `box`, `bilinear`, `hamming`, `bicubic`, `lanczos` (default).
- `--crop X,Y,W,H`, `--rotate 90|180|270`, `--flip h|v|both`, `--grayscale`, `--invert`.
- Operations run in a fixed order: crop, rotate, flip, resize, grayscale, invert.
- `--quality N` sets JPEG quality.
- `pixlathe info` prints format, size, channels, alpha and byte size, as text or `--json`.
- Batch mode: `--out-dir DIR` processes many files, with an optional `--suffix`.
- Reads standard input (`-`) and writes standard output.
- Transparent pixels are composited on white when writing JPEG or PPM.
- GIF output that has more than 256 colors is retried with a 216-color palette.

## Related Blood tools

[bffmpeg](https://github.com/ChargingTrex/bffmpeg) is a pure-Blood FFmpeg-style media toolkit that also transcodes and filters single images (`-i in.png -vf scale=640x480,grayscale -o out.jpg`). pixlathe is an image-only tool with plain verbs and flags (`--resize 320x0`, `--fit 200`, `--crop X,Y,W,H`), an `info` command with JSON output, batch output folders, PPM/TGA output, and aspect-ratio-preserving resizing. Other image-related Blood projects: [blxl](https://github.com/Kyza/blxl) (JPEG XL codec) and [bshrink](https://github.com/gonzalogjuka/bshrink) (JPEG folder compression on Windows).

## Install

Install Blood 0.0.26:

```sh
curl -fsSL https://blood-lang.org/install.sh | sh
```

Then build:

```sh
git clone https://github.com/port1991/pixlathe
cd pixlathe
blood pkg fetch
blood build pixlathe.main -o pixlathe
```

## Usage

```sh
pixlathe --resize 320x0 examples/landscape.png examples/landscape-320.png
pixlathe --grayscale examples/landscape.png examples/landscape-gray.png
pixlathe --rotate 90 --flip h examples/landscape.png examples/landscape-rot.png
pixlathe --crop 420,20,160,160 examples/landscape.png examples/sun.png
pixlathe examples/landscape.png examples/landscape.webp      # convert by extension
pixlathe --fit 256 --out-dir thumbs photos/*.jpg             # batch thumbnails
cat photo.png | pixlathe --resize 64x64 - - > thumb.png      # pipes
```

Inspect images:

```console
$ pixlathe info examples/landscape.png examples/landscape.jpg examples/landscape.webp
examples/landscape.png: png, 640x400, 3 channel(s), alpha: no, 9063 bytes
examples/landscape.jpg: jpeg, 640x400, 3 channel(s), alpha: no, 31656 bytes
examples/landscape.webp: webp, 640x400, 3 channel(s), alpha: no, 17270 bytes

$ pixlathe info --json examples/sun.png
[{"file": "examples/sun.png", "format": "png", "width": 160, "height": 160, "channels": 3, "alpha": false, "bytes": 1581}
]
```

Errors are reported and set a non-zero exit code:

```console
$ pixlathe --crop 600,300,100,100 examples/landscape.png out.png; echo $?
pixlathe: examples/landscape.png: crop 100x100+600+300 is outside the 640x400 image
1
```

Exit codes: 0 ok, 1 image or processing error, 2 usage or I/O error.

## Examples

[`examples/`](examples/) has the source image `landscape.png`, the outputs of the commands above, conversions to JPEG, WebP and PPM, and `before-after.png` shown at the top.

## Tests

```sh
blood check
blood lint
blood test
```

The suite has 17 unit tests covering crop and its bounds, flips, all three rotations, grayscale, invert, alpha detection, aspect-ratio resizing, fit sizing, extension detection, encoding and decoding every output format, lossless PNG round trips, flattening transparency for JPEG, GIF quantization, the operation pipeline and option parsing.

## Limits

- Animated GIF and WebP files use only the first frame.
- EXIF orientation is not applied.
- Output is 8 bits per channel.
- GIF output with many colors is reduced to a fixed 216-color palette, which can show banding.
- No text drawing, watermarks or color profiles.

## License

MIT. See [LICENSE](LICENSE).
