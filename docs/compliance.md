# ezaudio compliance

[LAWS.bend](../LAWS.bend) lists what `ezaudio` guarantees: one file under [laws/](../laws/) each, proved by the file of the same name under [proofs/](../proofs/) (`bend PROOF.bend`). File-level fixture checks live in [tests/fixtures.bend](../tests/fixtures.bend) and are compared against `ffmpeg` and Python's `wave` under `nix flake check`.

## RIFF WAVE

- `encode_wav` emits `RIFF`, `WAVE`, `fmt `, and `data` chunks for every valid clip (format tag 1 for mono/stereo signed 16-bit PCM; format tag 3 with 18-byte `fmt` + `fact` chunk for `f32`), rejecting invalid frame alignment, zero sample rate, out-of-range s16 samples, or U32 overflows.
- `decode_wav` stops at `data`, skips unknown chunks, handles `WAVE_FORMAT_EXTENSIBLE`, accepts streamed/truncated `0xFFFFFFFF` data chunks cut to whole frames, and returns `None` when `RIFF` is missing or `data` precedes `fmt`.
- Frame helpers: `fill` allocates `n * channels` samples, `trim` bounds-checks using natural numbers (no U32 wrap), and `concat` joins clips with matching rate, channels, and format.

## MPEG-1 Layer III (ISO/IEC 11172-3)

- `encode_mp3` encodes mono/stereo clips at `32000`, `44100`, or `48000` Hz into 320 kbit/s frames (LAME-matching padding cadence at 44100 Hz, Huffman coding within the 4095-bit granule budget, `f32` samples clamped to `[-1, 1]` with NaN → 0).
- `decode_mp3` skips leading ID3v2 tags, non-Layer-III bytes, and leading Xing/Info frames, drops trailing truncated frames, and decodes long-block streams without bit reservoir or scale-factor bits (such as `shine` and `ezaudio`'s own output).
- Not yet claimed: full arbitrary MP3 / LAME bit-reservoir, window-switching, scale-factor, or joint-stereo decoding, and resampling.
