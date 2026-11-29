# GIF — Codec Specification (`gif.qs`)

> Audience: AI coding agents and human developers implementing the GIF codec.
> Status: Draft v1. Source of truth for what `gif.qs` MUST implement.
> Deliverable: GIF codec (encoder + decoder) written in Silver, for projects
> written in Silver — `gif.qs`, a `.qs` (QuickSilver library), in this folder.
> It MUST provide **all functionality GIF has to offer** (checklist in §13 is
> normative: an item is done only when its `GIF-*` ID is implemented + tested).
> Project model: same library pattern as `png-codec/png.qs` — pure Silver,
> no native grants, no `#on` regions, no sibling imports; `fs` file IO is a
> compiler builtin (see `../REQUIRED_CODE_STYLE.md`, `../png-codec/SPEC.md`).
> Convention: `MUST` = required, `SHOULD` = recommended, `MAY` = optional,
> `OPEN` = needs owner decision (§14). Do not guess an `OPEN` item.

## 1. Normative references

| Ref | What it defines | Used for |
|---|---|---|
| `GIF87a` spec (CompuServe, 1987) | Base format: header, logical screen, color tables, image descriptor, LZW image data, trailer | Decoder + encoder baseline |
| `GIF89a` spec (CompuServe, 1990; W3C mirror `w3.org/Graphics/GIF/spec-gif89a.txt`) | Superset of 87a + Graphic Control, Plain Text, Comment, Application extensions | Decoder + encoder target |
| `NETSCAPE2.0` application extension (de facto, **not** in 89a spec) | Animation loop count | Animation (§8) |
| Appendix F of GIF89a | Variable-length-code LZW (GIF variant) | Compression (§9) |
| Appendix E of GIF89a | 4-pass interlace row order | Interlace (§10) |

Rules:

- `GIF-REF-1`: The decoder MUST accept both `GIF87a` and `GIF89a` headers.
- `GIF-REF-2`: The encoder MUST write `GIF89a` if any 89a feature is used
  (animation, transparency, disposal, extensions, plain text); otherwise it
  SHOULD write `GIF87a`. Never write `GIF89a` with no 89a feature in use.
- `GIF-REF-3`: A version string other than `87a`/`89a` MUST be rejected with
  a clean error (§12), never parsed as if valid.

## 2. Format summary — bytes on the wire

```
Header (6)            "GIF" + "87a" | "89a"
Logical Screen Descriptor (7)
Global Color Table    optional, 3 * 2^(n+1) bytes
Block*                any number, in any order allowed by §4–§6:
  Extension (0x21, label, sub-blocks)   — §5–§6
  Image Descriptor (0x2C) + [Local Color Table] + Image Data (LZW) — §4
Trailer (1)           0x3B  — MUST be last byte
```

- `GIF-WIRE-1`: All multi-byte integers are **little-endian** (unsigned).
- `GIF-WIRE-2`: Color table entries are 3 bytes each: `R, G, B`.
- `GIF-WIRE-3`: Image data is always LZW-compressed (§9). GIF has **no**
  uncompressed or alternative-compression image data. GIF is **lossless**
  only — there is no GIF quality parameter (contrast JPEG).
- `GIF-WIRE-4`: Every data stream ends with exactly one Trailer `0x3B`.
  Bytes after the Trailer MUST be ignored by the decoder (or reported as
  trailing-data warning — `OPEN`, §14), never treated as a block.

### Block quick reference

| Block | Introducer / label | Version | Required? |
|---|---|---|---|
| Header | — (`GIF87a`/`GIF89a`) | 87a | Required, exactly once, first |
| Logical Screen Descriptor | — | 87a | Required, exactly once, second |
| Global Color Table | — | 87a | Optional, at most once |
| Image Descriptor | `0x2C` | 87a | Optional, any number (≥1 for a picture) |
| Local Color Table | — | 87a | Optional, at most once per image |
| Trailer | `0x3B` | 87a | Required, exactly once, last |
| Graphic Control Extension | `0x21 0xF9` | 89a | Optional, at most once per graphic block |
| Plain Text Extension | `0x21 0x01` | 89a | Optional, any number |
| Comment Extension | `0x21 0xFE` | 89a | Optional, any number |
| Application Extension | `0x21 0xFF` | 89a | Optional, any number |

Extension label ranges (for scope/skipping): `0x00–0x7F` graphic-rendering,
`0x80–0xF9` control, `0xFA–0xFF` special-purpose. `GIF-WIRE-5`: The decoder
MUST skip any unknown extension block by walking its sub-blocks (see §6.5)
without failing and without letting it affect decoding.

## 3. Header + Logical Screen Descriptor

### 3.1 Header (6 bytes)

| Bytes | Content |
|---|---|
| 0–2 | ASCII `GIF` |
| 3–5 | ASCII `87a` or `89a` |

- `GIF-DEC-1`: Validate byte-for-byte; on mismatch return error `E_BAD_HEADER`,
  never crash, never guess a version.

### 3.2 Logical Screen Descriptor (7 bytes)

| Field | Size | Meaning |
|---|---|---|
| Logical Screen Width | u16 LE | Canvas width in pixels (> 0) |
| Logical Screen Height | u16 LE | Canvas height in pixels (> 0) |
| Packed Fields | u8 | See below |
| Background Color Index | u8 | Index into Global Color Table for the canvas background |
| Pixel Aspect Ratio | u8 | `0` = unspecified/square; else `aspect = (value + 15) / 64` (display hint only) |

Packed Fields (bits 7→0):

| Bit | Meaning |
|---|---|
| 7 | Global Color Table Flag (1 = GCT present) |
| 6–4 | Color Resolution — bits per primary color minus 1 (decoder SHOULD preserve/expose, MUST NOT reject on it) |
| 3 | Sort Flag (1 = GCT sorted by luminance; informational only) |
| 2–0 | Size of Global Color Table: `size = 2^(value + 1)` entries (2–256) |

- `GIF-DEC-2`: Width/height of 0 MUST be rejected (`E_BAD_LSD`).
- `GIF-DEC-3`: If GCT flag is 1, the decoder MUST read exactly
  `3 * 2^(n+1)` bytes as the GCT immediately after the LSD.
- `GIF-DEC-4`: Background Color Index is only meaningful when a GCT exists.
  With no GCT, the decoder MUST treat the background as transparent/black
  (`OPEN`, §14), never read out of bounds.
- `GIF-DEC-5`: If an image has no Local Color Table, it uses the GCT.
  If neither exists, the image MUST be rejected (`E_NO_PALETTE`) — GIF is
  palette-indexed only; there is no truecolor GIF.

## 4. Image Descriptor + Local Color Table + Image Data

### 4.1 Image Descriptor (10 bytes)

Introducer `0x2C`, then 9 bytes:

| Field | Size | Meaning |
|---|---|---|
| Image Left | u16 LE | X offset of this frame on the canvas |
| Image Top | u16 LE | Y offset of this frame on the canvas |
| Image Width | u16 LE | Frame width in pixels (> 0) |
| Image Height | u16 LE | Frame height in pixels (> 0) |
| Packed Fields | u8 | See below |

Packed Fields (bits 7→0): `7` Local Color Table Flag, `6` Interlace Flag,
`5` Sort Flag (informational), `4–3` reserved (MUST be ignored, MUST be
written as 0), `2–0` LCT size (`size = 2^(n+1)`, 2–256).

- `GIF-DEC-6`: Frame width/height of 0 MUST be rejected.
- `GIF-DEC-7`: If LCT flag is 1, read `3 * 2^(n+1)` bytes as the LCT exactly
  as for the GCT. The LCT overrides the GCT for this image only.
- `GIF-DEC-8`: Frames MAY extend beyond the canvas edges (left+width or
  top+height > logical screen size). The decoder MUST clip on compositing
  (§8), never crash or write out of bounds. Whether to also expose the raw
  unclipped frame is an API choice (`OPEN`, §14) — compositing MUST clip.
- `GIF-DEC-9`: Frames MAY be smaller than the canvas, at any offset
  (partial-frame optimisation, §8). Offsets are absolute canvas coordinates,
  not relative to the previous frame.

### 4.2 Image Data (LZW sub-block stream)

| Field | Meaning |
|---|---|
| LZW Minimum Code Size | u8, 2–8. Bits per pixel index; also the LZW starting code width minus 1 (§9) |
| Data Sub-Blocks | Sequence of: size byte (1–255) + that many compressed bytes, terminated by a size byte of 0 |

- `GIF-DEC-10`: Concatenate all sub-block payloads into one compressed byte
  stream, then LZW-decode it (§9). The decoded output MUST be exactly
  `width * height` pixel indices, in raster order (left→right, top→bottom),
  unless interlaced (§10).
- `GIF-DEC-11`: Fewer pixels than expected = `E_TRUNCATED`. More pixels than
  expected: decoder MUST stop at `width * height` and ignore the rest of the
  stream (do not fail — real-world encoders pad).
- `GIF-DEC-12`: Every pixel index MUST be `< active palette size`.
  An out-of-range index MUST be rejected (`E_BAD_INDEX`), never wrapped.

## 5. Graphic Control Extension (GCE) — animation & transparency

`0x21 0xF9 0x04` + 4 bytes + `0x00` terminator. Applies to the **next**
graphic-rendering block only (image or plain text). At most one GCE before
each graphic block.

| Byte | Field | Meaning |
|---|---|---|
| 0 | Packed Fields | Bits 7–5 reserved (0), bits 4–2 Disposal Method, bit 1 User Input Flag, bit 0 Transparency Flag |
| 1–2 | Delay Time | u16 LE, hundredths of a second (1/100 s) to show this frame; 0 = no delay |
| 3 | Transparent Color Index | Palette index treated as transparent; present only if Transparency Flag = 1 |

Disposal Method (applied **after** the frame's delay, before the next frame):

| Value | Name | Effect |
|---|---|---|
| 0 | No disposal specified | Decoder does nothing (unspecified). This library SHOULD treat it as 1 (do not dispose) for playback (§8) |
| 1 | Do not dispose | Leave frame in place; next frame draws on top |
| 2 | Restore to background | Clear frame's rectangle to the background color (or transparent if no GCT — `OPEN`, §14) |
| 3 | Restore to previous | Restore the canvas area to what it was **before this frame** was drawn |
| 4–7 | Reserved | MUST be treated as 0 |

Other flags:

- **Transparency Flag (bit 0):** 1-bit transparency only. The transparent
  index is fully transparent; every other index is fully opaque. GIF has no
  alpha gradient / per-pixel alpha. Pixels with the transparent index MUST
  leave the canvas untouched.
- **User Input Flag (bit 1):** pause for user input before continuing.
  `GIF-DEC-13`: The decoder MUST parse and expose it. Playback behaviour
  (wait for input vs ignore) is a player concern; most players ignore it.
- **Delay Time:** 0 means "as fast as possible" per spec. Browsers clamp
  0–1 (i.e. 0–10 ms) up to 100 ms. `GIF-DEC-14`: The decoder MUST report
  the **raw** delay value. Any clamping is the playback layer's choice,
  not the codec's (`OPEN`, §14).

Immediate rules:

- `GIF-DEC-15`: A GCE with no following graphic block before the Trailer
  MUST be ignored, not cause an error.
- `GIF-ENC-1`: The encoder MUST emit at most one GCE per frame, placed
  immediately before that frame's Image Descriptor, and MUST set
  Transparency Flag only when a transparent index is actually used.

## 6. Extensions

All extensions: introducer `0x21` + 1 label byte + body. Most bodies are
sub-block streams: repeated `(size byte 1–255, payload)`, ended by a `0`
size byte.

### 6.1 Plain Text Extension — `0x21 0x01`

- Block Size byte = 12, then: Text Grid Left (u16), Text Grid Top (u16),
  Text Grid Width (u16), Text Grid Height (u16), Character Cell Width (u8),
  Character Cell Height (u8), Text Foreground Color Index (u8),
  Text Background Color Index (u8), then sub-blocks of 7-bit ASCII text.
- Renders monospace text, one character per cell, left→right then
  top→bottom, until data ends or grid fills. Colors come from the **GCT**
  (must exist). It is a graphic-rendering block (a preceding GCE applies).
- `GIF-DEC-16`: The decoder MUST parse it and expose the text + grid +
  colors. Full text rendering (font, cell drawing) is a player concern;
  the codec MUST NOT silently drop the text data.
- `GIF-ENC-2`: The encoder MAY emit plain text. If it does not, it MUST
  still decode it (`GIF-DEC-16` is independent of `GIF-ENC-2`).

### 6.2 Comment Extension — `0x21 0xFE`

- Body is sub-blocks of text (≤255 bytes each). So a comment / description /
  credit / any non-graphic data.
- `GIF-DEC-17`: The decoder MUST parse and expose comments, and MUST never
  let a comment block interrupt or alter graphic decoding.
- `GIF-ENC-3`: The encoder SHOULD support writing comments (optional input).

### 6.3 Application Extension — `0x21 0xFF`

- Block Size byte = 11, then 11 bytes: 8-byte Application Identifier +
  3-byte Authentication Code, then sub-blocks of application data.
- Contains application-specific data only the reading application understands.
  The decoder MUST parse the identifier/auth code, MUST expose unknown
  application data as opaque bytes (or at minimum MUST skip it cleanly),
  and MUST implement the known ones below.
- **Loops — `NETSCAPE2.0`** (de facto standard, MUST support):
  identifier `NETSCAPE`, auth `2.0`, one sub-block `03 01 <loopCount u16 LE>`,
  terminator `00`. `loopCount = 0` means loop forever; `N` means play `N`
  additional times. No such block = play once. (`GIF-DEC-18`)
- Other known identifiers the decoder SHOULD recognise and expose/skip
  cleanly (never fail on them): `ANIMEXTS1.0`, `ANIMBOUNDS`, `XMP Data`
  (XMP metadata in 89a-era files). Full semantics for these are `OPEN` (§14).
- `GIF-ENC-4`: The encoder MUST write `NETSCAPE2.0` when a loop count is
  requested (including 0 = forever). No loop request = no block.

### 6.4 Unknown extensions

- `GIF-DEC-19`: Any extension with an unrecognised label MUST be skipped
  via sub-block walk. Skipping MUST stop exactly at the `0` terminator
  byte, then resume at the next block. Never require extensions to be
  understood to decode the image.

### 6.5 Sub-block walk (shared rule)

- `GIF-DEC-20`: Read size byte → if 0, the extension/data stream ends; else
  consume that many bytes and repeat. A size byte that runs past the end
  of input = `E_TRUNCATED`. Do not confuse the `0` terminator with a
  zero-length payload.

## 7. Codec vs player boundary (what `gif.qs` does NOT do)

- `GIF-BOUND-1`: The codec MUST decode/encode the byte stream and MAY
  produce composited frames (§8). It is NOT a player: it MUST NOT own
  timing loops, rendering to screen, fonts, or user-input handling.
- `GIF-BOUND-2`: Raw values that players interpret (delay, user-input
  flag, plain-text grid, aspect ratio) MUST be exposed raw; player-level
  interpretation (clamping delays, waiting for input, drawing text cells)
  belongs to the caller.
- `GIF-BOUND-3`: A caller that only needs the final displayed image for
  frame N MUST be able to get it from composited output (§8) without
  re-implementing disposal logic themselves.

## 8. Animation + compositing model

An animated GIF is multiple Image Descriptors (frames) in one file, each
usually preceded by its own GCE.

- `GIF-ANIM-1`: The decoder MUST return frames in file order, each with its
  own: offset, size, palette (local or global), pixel indices, delay,
  disposal method, transparent index (or none), interlace flag, and any
  preceding GCE values.
- `GIF-ANIM-2`: Raw frames and composited frames are different things.
  The codec MUST be able to produce a full-canvas composited image for
  frame N by: start from a canvas filled with the background, then for
  each frame 0..N draw it (clipped, transparent index skipped), applying
  each frame's disposal **after its delay, before the next frame**.
- `GIF-ANIM-3`: Disposal 3 (restore to previous) requires saving the
  affected canvas region **before** drawing the frame. The snapshot MUST
  be taken before the frame draws, not after.
- `GIF-ANIM-4`: Disposal 1 (do not dispose) + partial frames is how
  optimised animations store only changed pixels. Compositing MUST
  accumulate (draw on top), never clear between frames unless disposal says so.
- `GIF-ANIM-5`: Loop count comes only from `NETSCAPE2.0` (§6.3). It is not
  part of core GIF. Default (no block) = play once.
- `GIF-ANIM-6`: A single-frame GIF is a valid animation of length 1
  (no GCE required, no loop block).

## 9. LZW compression (GIF variant — Appendix F of GIF89a)

Image data (§4.2) after sub-block concatenation is LZW-coded with
variable-length codes.

Definitions: let `m` = LZW Minimum Code Size (2–8). Then:

- **Clear code** = `2^m`. Resets the code table to startup state. May appear
  anywhere in the stream. Encoders MUST emit it as the first code of each
  image data stream.
- **End of Information (EOI) code** = `2^m + 1`. Must be the last code;
  decoding stops here.
- **First free code** = `2^m + 2`.
- **Code width:** starts at `m + 1` bits, grows by 1 up to a maximum of
  **12 bits** (max code value 4095). Codes are packed LSB-first into bytes.
- **Table:** up to 4096 entries (0–4095). When the table is full (next code
  would be 4096), the encoder MUST emit a Clear code (deferred clear) and
  restart the table; it MUST NOT silently stop compressing.

Decoder algorithm (must handle all of):

- `GIF-LZW-1`: The **KwKwK** case — a code whose string is not yet in the
  table because it equals "previous string + first char of previous string".
  This is the #1 GIF LZW bug; test it explicitly (§15).
- `GIF-LZW-2`: Clear code mid-stream resets code width to `m + 1` and
  empties the table (next code = `2^m + 2`).
- `GIF-LZW-3`: Code-width growth timing: increase the width as soon as the
  next code to be **added** no longer fits in the current width. Encoder
  and decoder MUST agree on this point or streams corrupt — this edge is
  the second #1 bug; test it explicitly (§15).
- `GIF-LZW-4`: A code value above the current maximum or a corrupt code
  stream MUST be rejected (`E_LZW`), never crash.
- `GIF-LZW-5`: Codes are read LSB-first across byte boundaries. A bit
  reader that consumes MSB-first is wrong for GIF.

Replace this paragraph with the encoder mirror:

- `GIF-ENC-5`: The encoder MUST implement matching LZW: start with Clear,
  add strings to the table as encountered, grow code width at the same
  point the decoder expects (`GIF-LZW-3`), emit EOI last, emit Clear
  before the table overflows (deferred clear).
- `GIF-ENC-6`: LZW Minimum Code Size written by the encoder MUST reflect
  the palette: `max(2, bits needed for palette size)` — e.g. a 16-color
  palette → `max(2, 4) = 4`. A palette of 2 colors still uses code size 2
  (the spec minimum), never 1.

## 10. Interlace

- `GIF-DEC-21`: If the Interlace Flag is set, pixel rows in the LZW-decoded
  stream are **not** in top-to-bottom order. They MUST be reordered into
  raster order before use, in this 4-pass order (Appendix E):
  - Pass 1: rows 0, 8, 16, 24, … (every 8th, starting at 0)
  - Pass 2: rows 4, 12, 20, … (every 8th, starting at 4)
  - Pass 3: rows 2, 6, 10, 14, … (every 4th, starting at 2)
  - Pass 4: rows 1, 3, 5, 7, … (every 2nd, starting at 1)
- `GIF-DEC-22`: Without the flag, rows are plain top-to-bottom.
- `GIF-ENC-7`: The encoder MAY write interlaced output (progressive
  display). If it does, it MUST use the same 4-pass order and set the
  flag. Non-interlaced output MUST clear the flag. Decoder support
  (`GIF-DEC-21`) is mandatory regardless of encoder choice.

## 11. Encoder requirements (output side)

### 11.1 Quantization (RGB/RGBA → palette)

GIF stores only palette indices. The encoder MUST convert input pixels to
a palette of at most 256 colors:

- `GIF-ENC-8`: At most 256 colors per frame. If the input has more, the
  encoder MUST quantize and provide a quality/dither control. Implemented:
  3-3-2 palette with optional Floyd–Steinberg (dither 0 off/default,
  nonzero on; any nonzero is identical to 1) via `gifEncodeDither(image,
  optimise, dither)` and `gifWriteDither(path, image, optimise, dither)`.
  Existing signatures keep dither off. Dithering applies only when
  quantization is required, is deterministic, skips transparent pixels
  (alpha < 128), and is a fixed point on re-encode. GIF itself is lossless
  **after** quantization; quantization is the only lossy step.
- `GIF-ENC-9`: If input has alpha (RGBA), the encoder MUST map transparent
  pixels to a single transparent palette index (1-bit transparency only)
  and set the GCE Transparency Flag for that frame. Semi-transparent
  pixels MUST be thresholded to opaque/transparent (GIF cannot represent
  partial alpha).
- `GIF-ENC-10`: Palette choice per file: one Global Color Table shared by
  all frames, OR per-frame Local Color Tables (local overrides global for
  that frame). The encoder SHOULD use a GCT when frames share colors and
  LCTs when frames differ greatly. Either is valid; the decoder MUST
  handle both (§3–§4).

### 11.2 Writing

- `GIF-ENC-11`: Header version per `GIF-REF-2`.
- `GIF-ENC-12`: Logical Screen Descriptor: canvas size = full animation
  size (not per-frame size); GCT flag/size and Color Resolution and
  Background Color Index MUST be written consistently with the palette
  actually emitted.
- `GIF-ENC-13`: Each frame: Image Descriptor (offset + frame size) +
  optional LCT + Image Data (LZW, §9) with correct LZW Minimum Code Size
  (`GIF-ENC-6`). Interlace flag/text per §10.
- `GIF-ENC-14`: Animation extras: per-frame GCE with delay (hundredths of a
  second) + disposal + optional transparent index; `NETSCAPE2.0` loop
  block if looping requested (`GIF-ENC-4`); optional Comment / Application
  blocks (`GIF-ENC-3`).
- `GIF-ENC-15`: Trailer `0x3B` MUST be the final byte written.
- `GIF-ENC-16`: Reserved bits (packed fields, GCE reserved bits, Image
  Descriptor bits 4–3) MUST be written as 0.
- `GIF-ENC-17`: The encoder MAY optimise partial frames (emit only the
  changed rectangle + offset, with disposal 1/2/3) but MUST NOT emit a
  partial frame without the correct offset + disposal semantics so a
  compliant decoder shows the same animation. Implemented (opt-in,
  off by default): the changed rectangle is computed against the composited
  previous canvas, disposal 1 is emitted by default, source disposal 2/3 is
  preserved uncropped only when needed, and a fully unchanged frame emits a
  1×1 no-op frame so frame count and delays are preserved.

## 12. Error handling & robustness

- `GIF-ERR-1`: The decoder MUST never crash, throw, or loop forever on
  malformed input. Every failure returns a clean error code + message
  (exact names `OPEN`, §14 — provisional set below, `png.qs`-style).
- `GIF-ERR-2`: Provisional error codes (adapt to `gif.qs` conventions, keep
  them distinct): `E_OK`, `E_BAD_HEADER`, `E_BAD_LSD`, `E_TRUNCATED`,
  `E_NO_PALETTE`, `E_BAD_INDEX`, `E_LZW`, `E_FILE_UNREADABLE`,
  `E_BAD_BLOCK` (unknown/misplaced block).
- `GIF-ERR-3`: The decoder MUST accept and cleanly skip: unknown
  extensions (§6.4), comments, application data it does not understand,
  user-input flags, reserved disposal values 4–7, sort flags.
- `GIF-ERR-4`: Resource caps (provisional, `png.qs`-style): canvas and
  frame dimensions capped (e.g. 16384×16384), total pixels capped
  (e.g. 64M), frame count capped; exceeding a cap = clean error, not
  unbounded allocation. Exact caps: `OPEN`, §14.
- `GIF-ERR-5`: Trailing bytes after the Trailer and bytes between blocks
  that are not `0x21`/`0x2C`/`0x3B` = `E_BAD_BLOCK` (strict) — or ignored
  (lenient). Pick one and document it (`OPEN`, §14). Never silently parse
  garbage as an image.

## 13. Full-functionality checklist (traceability — every `GIF-*` ID)

| ID(s) | Functionality | Side |
|---|---|---|
| `GIF-REF-1..3` | 87a + 89a headers, correct version on write, reject others | both |
| `GIF-WIRE-1..5` | Little-endian, RGB triples, LZW-only, trailer-last, skip unknowns | both |
| `GIF-DEC-1..5` | Header + LSD + GCT (+ bg index, aspect, color resolution) | decode |
| `GIF-DEC-6..12` | Image Descriptor + LCT + LZW image data, clipping, exact pixel count | decode |
| `GIF-DEC-13..15` | GCE: disposal, delay (raw), transparency, user-input; dangling GCE ignored | decode |
| `GIF-DEC-16` | Plain Text Extension parse + expose | decode |
| `GIF-DEC-17` | Comment Extension parse + expose | decode |
| `GIF-DEC-18` | Application Extension parse + expose; `NETSCAPE2.0` loop count | decode |
| `GIF-DEC-19..20` | Unknown-extension skipping; sub-block walk | decode |
| `GIF-BOUND-1..3` | Codec vs player boundary; raw values exposed, no player duties | both |
| `GIF-ANIM-1..6` | Multi-frame order, raw + composited frames, all 4 disposal methods | decode |
| `GIF-LZW-1..5` | LZW: clear/EOI, KwKwK, width growth, deferred clear, LSB-first packing | both |
| `GIF-DEC-21..22` | Interlace 4-pass de-interlace | decode |
| `GIF-ENC-1..17` | GCE on write, plain text (optional), comments, loop block, quantization, palette (GCT/LCT), LZW min code size, version choice, trailer, reserved-zero, partial-frame optimisation | encode |
| `GIF-ERR-1..5` | Clean errors, never crash, resource caps, skip-tolerantly | decode |
| `GIF-STREAM-1..4` | Streaming/incremental decode (`GifStream`, §18) | decode |

This table is the definition of "all functionality GIF has to offer" for
this project. A future amendment MUST add new IDs here, not just prose.

## 14. Open questions (`OPEN` — do not guess)

1. **API shape & names** — implemented as the provisional shape:
   types `GifImage` / `GifFrame` with `width()`, `height()`,
   `frameCount()`, `loopCount()`; `gifDecode(path)`, `gifDecodeBytes(data)`
   (bytes in, never throw); `gifEncode(...)`, `gifWrite(path, ...)`
   (full bytes out). Both raw-index access (`frame(i).indices()`,
   `frame(i).palette()`) and expanded RGBA (`frame(i).rgba()`,
   `compositedRgba(n)`, alpha materialised as 4th channel) are provided,
   plus the composited-frame helper `compositedRgba(n)`.
2. **Background with no GCT** (§3, `GIF-DEC-4`) and **disposal-2 target
   with no GCT** (§5) — implemented as transparent black: background
   RGB = (0, 0, 0) with alpha 0, used for both cases, and never read
   out of bounds (tested: LCT-only file, untouched canvas alpha 0).
3. **Delay clamping** (§5, `GIF-DEC-14`) — implemented as report raw;
   no codec-side clamping (tested: raw delays exposed unchanged).
4. **Quantization + dither algorithm** (§11.1): done — 3-3-2 palette with
   optional Floyd–Steinberg via `gifEncodeDither(image, optimise, dither)`
   (`dither` 0 off/default, nonzero on; encoder-only, GIF has no native
   quality). Distinct name avoids overloading the 3-arg
   `(width, height, rgba)` encode.
5. **Resource caps** (§12, `GIF-ERR-4`) — implemented: canvas and frame
   dimensions capped at 16384, total pixels capped at 67108864 (64 Mi),
   frame count capped at 10000; exceeding a cap returns error 9
   (`E_TOO_LARGE`) in both whole-buffer and streaming decode (all caps
   tested).
6. **Trailing garbage policy** (§12, `GIF-ERR-5`) — implemented as:
   bytes after the Trailer are ignored; a byte between blocks that is
   not `0x21`/`0x2C`/`0x3B` is `E_BAD_BLOCK` (strict), never parsed as
   an image (both tested).
7. **Unknown app extensions to honour** (§6.3) — partially implemented:
   all application extensions are exposed as raw header + payload and
   preserved byte-identically on re-encode (incl. XMP, tested); no
   `ANIMEXTS1.0`-specific semantics are applied beyond expose/skip
   (remains OPEN for semantics, not for preservation).
8. **Partial-frame optimisation on encode** (§11.2, `GIF-ENC-17`): done —
   implemented as opt-in `gifEncode(image, optimise)` (default off via
   `gifEncode(image)`); unchanged frames emit a 1×1 no-op, disposal 1 is the
   default, and source disposal 2/3 is kept (uncropped) only when dropping it
   would change the composited result.
9. **Toolchain limits** (genuinely OPEN, not a codec gap): `fs.write`
   binary behaviour in a compiled exe is toolchain behaviour — in the
   final clean run `gifWrite` returned true but no file appeared on
   disk (`giftest: disk roundtrip skipped`), so the disk roundtrip
   remains unverifiable in compiled exes; `gifEncode` (bytes out) plus
   `gifDecode`/`gifDecodeBytes` (bytes/path in) are the verified paths.
10. **Plain text rendering** (§6.1) — implemented as expose only:
    `gif.qs` parses and exposes text + grid + colors; cell rendering
    remains the player's job (tested, incl. long/truncated text).

## 15. Test plan

Each test maps to IDs above; any failure = spec violation, exit non-zero.

1. **Roundtrip** (`GIF-LZW-1..5`, `GIF-ENC-5..6`): encode known pixel data
   → decode → byte-compare indices. Then decode → encode → decode →
   byte-compare again. Include: solid color, gradient, random noise
   (stresses LZW table growth + deferred clear), KwKwK-heavy pattern
   (e.g. `AAAA…` / `ABABAB…` — directly targets `GIF-LZW-1`).
2. **Code-width edge** (`GIF-LZW-3`): craft frames that cross 9→10, 10→11,
   11→12-bit boundaries and a table-full clear. A mismatch here corrupts
   everything after it — test must fail loudly.
3. **87a vs 89a** (`GIF-REF-1..2`): decode a pure 87a file; decode a file
   using each 89a feature separately (transparency, disposal, comment,
   plain text, application/loop); verify encoder picks the right version
   string for each case.
4. **Transparency + disposal** (`GIF-DEC-13..15`, `GIF-ANIM-2..4`): 3-frame
   animation exercising disposal 1, 2, 3 + transparent index over a
   partial frame. Verify composited output pixel-for-pixel against an
   independently computed expected canvas.
5. **Loop count** (`GIF-DEC-18`, `GIF-ENC-4`): loop 0 (forever), loop N,
   and no loop block (once).
6. **Interlace** (`GIF-DEC-21..22`): interlaced vs non-interlaced encode
   of the same image; decode both; compare raster output.
7. **Local vs global palette** (`GIF-DEC-5..7`, `GIF-ENC-10`): GCT-only,
   LCT-only, and mixed (GCT + per-frame LCT) files.
8. **Extensions tolerance** (`GIF-DEC-16..20`): comment, plain text,
   unknown application extension, unknown extension label — decode must
   succeed and expose/skip correctly.
9. **Corrupt inputs** (`GIF-ERR-1..5`): bad header, version `GIF86a`,
   zero width/height, truncated sub-block, bad LZW code, out-of-range
   pixel index, missing trailer, garbage after trailer, empty file.
   Each MUST return a clean error, never crash.
10. **Real-world vectors**: decode known-good GIFs from other tools
    (e.g. ImageMagick / Pillow / browser exports) and verify against
    their frame/pixel output. Do not special-case test files.

## 16. Glossary (for AI implementers)

- **Palette / color table (GCT/LCT):** the 2–256 RGB colors frames index into.
- **Pixel index:** a palette position (0 .. palette size − 1), not a color.
- **Frame:** one Image Descriptor + its data. A frame may be smaller than
  the canvas and placed at an offset.
- **Canvas:** the full Logical Screen (width × height all frames share).
- **Compositing:** drawing frames 0..N onto the canvas per disposal rules
  to get the displayed image for frame N.
- **Disposal:** what happens to a frame's pixels after its delay, before
  the next frame (keep / clear to background / restore previous).
- **Sub-block:** `size byte + payload` chunk; a `0` size byte ends a stream.
- **LZW:** Lempel–Ziv–Welch compression, GIF's variable-length-code variant (§9).
- **KwKwK:** the LZW case where a code's string isn't in the table yet (§9).
- **De-facto (NETSCAPE2.0):** universally used, but not in the 89a spec.

## 17. What changed vs the original 3-line stub

- The stub said "all functionality GIF has to offer" without listing any.
  This spec enumerates it as testable `GIF-*` IDs (§13) + per-block
  field tables (§2–§6) so an AI can implement/verify without re-reading
  the full 89a spec.
- Split decoder vs encoder requirements (`GIF-DEC-*` / `GIF-ENC-*`) and
  made compositing, LZW edge cases, interlace, and loop count explicit —
  the four areas where GIF implementations most commonly diverge.
- Flagged every ambiguous choice as `OPEN` (§14) instead of letting an
  implementer silently pick one.

## 18. Streaming / incremental decode (`GIF-STREAM-1..4`)

- `GIF-STREAM-1`: `class GifStream` (`src/stream.sr`, `gifNewStream()` factory)
  with `construct()`, `void feed(byte[] chunk)`, `GifFrame pollFrame()`
  (`null` when no complete frame is ready), `GifImage finish()`,
  `bool done()`, `int error()`, `string errorMessage()`, `int width()`,
  `int height()`. `feed` accepts arbitrary chunks — 1 byte, mid-sub-block,
  mid-LZW-code, mid-extension, header/LSD/GCT split across feeds — and the
  resulting frames are identical to `gifDecodeBytes` on the whole stream.
  `finish()` is a non-destructive snapshot: it returns the full `GifImage`
  (all frames, including already-polled ones) once the trailer is seen.
- `GIF-STREAM-2` (chunk-boundary design): parser state, the sub-block
  counter, and the LZW bit reader (`bitBuffer`/`bitCount`, code width,
  dictionary, previous code) persist as `GifStream` fields, so the LZW
  bitstream resumes mid-code across chunk boundaries. Compressed bytes are
  decoded as they arrive and never buffered; the caller never re-feeds.
- `GIF-STREAM-3` (memory): no second copy of the whole file is kept. Retained
  while streaming: the decoded indices of the frame in progress, finished
  frames (needed for `finish()`), palettes, and comment/app/plain-text
  payloads — the same data the whole-buffer decode returns. Fed chunks are
  consumed byte-by-byte and discarded.
- `GIF-STREAM-4` (errors): same codes as whole-buffer (`GIF-ERR-1..5`,
  incl. 9 `E_TOO_LARGE`). An incomplete stream is not an error mid-feed;
  truncation is reported only by `finish()` (error 3) or a non-`done()`
  stream at EOF. The first deterministic error is sticky; trailing bytes
  after the trailer are ignored exactly as in whole-buffer decode.
  `gifDecodeBytes`/`gifDecode` are unchanged.
