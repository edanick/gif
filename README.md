# gif — pure-Silver GIF codec

A GIF **decoder and encoder** written entirely in [Silver](https://silver-lang.com/), for Silver projects. Builds to `build/gif.qs` (a QuickSilver library). No native grants, no `#on` regions, no sibling imports — file I/O uses the compiler's `fs` builtin.

The codec is lossless after palette quantization and covers GIF87a/GIF89a, LZW, animation with compositing, extensions, and incremental (streaming) decoding. See [`SPEC.md`](SPEC.md) for the normative, testable requirement list.

## Features

**Decode**
- GIF87a and GIF89a headers; clean rejection of anything else.
- Global and local color tables, partial/off-canvas frames with clipping.
- GIF-variant LZW: clear/EOI codes, KwKwK, variable code-width growth, deferred clear, LSB-first bit packing.
- 4-pass interlace de-interlacing; exact pixel-count validation and palette-index checks.
- Graphic Control Extension: disposal methods 0–3, raw delay, 1-bit transparency, user-input flag.
- Comment, Plain Text, and Application extensions (including `NETSCAPE2.0` loop count); unknown extensions are skipped cleanly, preserved raw, and exposed.
- Raw frames (`indices()`, `palette()`) and expanded/composited RGBA (`rgba()`, `compositedRgba(n)`).
- Full-canvas compositing with correct disposal order and background handling.

**Encode**
- RGBA → palette quantization (3-3-2) with optional Floyd–Steinberg dithering.
- Correct 87a/89a version selection, GCT or per-frame LCT palettes, matching LZW, trailer-last output.
- Per-frame GCE (delay, disposal, transparency), `NETSCAPE2.0` loop block, comments.
- Opt-in partial-frame optimisation (changed rectangle + offset, disposal-aware).

**Streaming**
- `GifStream` accepts arbitrary byte chunks (even split mid-code or mid-sub-block) and produces frames identical to whole-buffer decoding, without buffering a second copy of the file.

**Robustness**
- Malformed input never crashes: ten distinct error codes (`E_OK` … `E_TOO_LARGE`, see below).
- Resource caps: 16384×16384 dimensions, 64 Mi pixels, 10000 frames.
- Trailing bytes after the trailer are ignored; stray bytes between blocks are `E_BAD_BLOCK`.

The library is a **codec, not a player**: it exposes raw delay, user-input flag, text grid, and aspect ratio for the caller to interpret. It does not own timing loops, rendering, fonts, or input handling.

## Repository layout

| Path | Purpose |
|---|---|
| `gif.srp` | Library project manifest → builds `build/gif.qs` |
| `src/gif.sr` | Module root (`mod export gif;`) |
| `src/decode.sr` | `GifFrame`, `GifImage`, `gifDecode`, `gifDecodeBytes`, compositing, LZW decoder |
| `src/encode.sr` | Palette quantization, LZW encoder, `gifEncode*`, `gifWrite*` |
| `src/stream.sr` | `GifStream` and `gifNewStream()` |
| `examples/giftest/` | Proof/demo project — roundtrips, animation, extensions, corrupt inputs |
| `vectors/` | GIF fixtures (single, animated, interlaced, transparent, Pillow-generated, self-encoded) |
| `build/` | Built library (`gif.qs`) and demo executable (`giftest.exe`) |
| `SPEC.md` | Full codec specification and requirement checklist |

## Build and test

Build the library from `gif.srp` with the Silver toolchain; this produces `build/gif.qs`. The demo manifest `examples/giftest/demo.srp` imports that library (`../../build/gif.qs`), builds to `build/giftest.exe`, and runs the test suite in `examples/giftest/demo.sr`.

```text
gif.srp                  ->  build/gif.qs
examples/giftest/demo.srp ->  build/giftest.exe   (run to execute the tests)
```

Successful runs print `giftest: ok ...` lines; any failure exits non-zero.

## Quick start

```silver
import * from gif;

// Encode raw RGBA (4 bytes per pixel: R, G, B, A) to GIF bytes.
byte[] rgba = new byte[width * height * 4];
// ... fill rgba ...

GifImage src = new GifImage(width, height);
src.addFrame(gifNewFrame(width, height, rgba));
byte[] bytes = gifEncode(src);

// Decode bytes (or a path via gifDecode(path)) and read results.
GifImage img = gifDecodeBytes(bytes);
if (img.valid()) {
    int frames = img.frameCount();
    int loops  = img.loopCount();          // 0 = loop forever, -1 = no loop block
    byte[] picture = img.compositedRgba(0); // full canvas, frame 0

    GifFrame first = img.frame(0);
    int delay      = first.delay();         // hundredths of a second, raw
    int disposal   = first.disposal();
    bool transparent = first.hasTransparency();
} else {
    string why = gifErrorName(img.error());
}
```

### Streaming decode

```silver
import * from gif;

GifStream stream = gifNewStream();
for (int i = 0; i < chunks.length; i++) {
    stream.feed(chunks[i]);      // any chunk size, split anywhere
    GifFrame frame = stream.pollFrame();
    while (frame != null) {
        // use frame.rgba() / frame.indices()
        frame = stream.pollFrame();
    }
}
GifImage complete = stream.finish();   // non-destructive snapshot of all frames
if (stream.error() != 0) { /* handle gifErrorName(stream.error()) */ }
```

## API reference

### Decoding — `src/decode.sr`

| Function / member | Result |
|---|---|
| `gifDecode(string path)` | Decode a file into a `GifImage` |
| `gifDecodeBytes(byte[] data)` | Decode in-memory bytes; never throws |
| `GifImage.valid()`, `error()`, `errorMessage()`, `gifErrorName(code)` | Status and diagnostics |
| `width()`, `height()`, `version()`, `frameCount()`, `loopCount()` | Canvas and animation metadata |
| `frame(i)` | `GifFrame` with `indices()`, `palette()`, `paletteSize()`, `rgba()`, `left()`, `top()`, `delay()`, `disposal()`, `transparentIndex()`, `hasTransparency()`, `userInput()`, `interlace()` |
| `compositedRgba(n)`, `rgba()` | Full-canvas composite for frame `n` (or frame 0) |
| `globalPalette()`, `backgroundIndex()`, `aspectRatio()`, `colorResolution()` | Logical-screen metadata |
| `commentCount()`, `comment(i)`, `appExtensionCount()`, `appExtensionId/Auth/Data(i)`, `hasPlainText()`, `plainText()` | Extension data |
| `sourceRgba()`, `setSourceRgba()` | Per-frame RGBA backing store used when re-encoding |

### Encoding — `src/encode.sr`

| Function | Result |
|---|---|
| `gifEncode(GifImage image)` | Encode to GIF bytes (default: no optimisation, no dither) |
| `gifEncode(GifImage image, bool optimise)` | Opt-in partial-frame optimisation |
| `gifEncodeDither(GifImage image, bool optimise, int dither)` | `dither == 0` off (default); any nonzero enables Floyd–Steinberg |
| `gifEncode(int width, int height, byte[] rgba)` | Convenience single-frame encode |
| `gifWrite(string path, ...)` / `gifWriteDither(string path, ...)` | Write to disk; return `bool` success |

### Streaming — `src/stream.sr`

`gifNewStream()` returns a `GifStream` with `feed(byte[] chunk)`, `pollFrame()` (`null` when no frame is ready), `finish()`, `done()`, `error()`, `errorMessage()`, `width()`, `height()`.

### Error codes

| Code | Name | Code | Name |
|---|---|---|---|
| 0 | `E_OK` | 5 | `E_BAD_INDEX` |
| 1 | `E_BAD_HEADER` | 6 | `E_LZW` |
| 2 | `E_BAD_LSD` | 7 | `E_FILE_UNREADABLE` |
| 3 | `E_TRUNCATED` | 8 | `E_BAD_BLOCK` |
| 4 | `E_NO_PALETTE` | 9 | `E_TOO_LARGE` |

## Notes and limitations

- GIF supports only 1-bit transparency; semi-transparent input pixels are thresholded during quantization. Quantization is the only lossy step.
- Plain text is parsed and exposed, not rendered (cell rendering is the player's job).
- `NETSCAPE2.0` loop counting is supported; other application extensions are exposed and preserved byte-for-byte, but no extra semantics are applied.
- `gifWrite` returns `true` on some compiled builds without producing a file (toolchain `fs.write` binary behaviour). The verified paths are `gifEncode` (bytes out) with `gifDecode` / `gifDecodeBytes` (bytes/path in). See `SPEC.md` §14.9.
- `build/giftest.exe` and `build/gif.qs` are build artifacts included for convenience.

## Specification and copyright

Full normative spec, requirement IDs, and test plan: [`SPEC.md`](SPEC.md).

Package metadata: [`gif.srp`](gif.srp). Copyright 2026 Silver.
