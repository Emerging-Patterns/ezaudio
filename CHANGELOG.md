# Changelog

## [0.8.0](https://github.com/Emerging-Patterns/ezaudio/compare/v0.7.0...v0.8.0) (2026-12-25)


### Bug Fixes

* **lint:** bolt 1.88.0, shorter ez.toml ([#67](https://github.com/Emerging-Patterns/ezaudio/issues/67)) ([e082b76](https://github.com/Emerging-Patterns/ezaudio/commit/e082b764eb09b6d06d832a226eab2a7040dfe57e))

## [0.7.0](https://github.com/Emerging-Patterns/ezaudio/compare/v0.6.0...v0.7.0) (2026-11-16)


### Bug Fixes

* **lint:** ez 1.16.0, bolt 1.65.0; clear bolt findings ([#62](https://github.com/Emerging-Patterns/ezaudio/issues/62)) ([a115954](https://github.com/Emerging-Patterns/ezaudio/commit/a11595413604aca20a9af49c157a2b9520546427))

## [0.6.0](https://github.com/Emerging-Patterns/ezaudio/compare/v0.5.0...v0.6.0) (2026-11-06)


### ⚠ BREAKING CHANGES

* the released guarantee mp3_pair is withdrawn, not weakened: its frame bytes and its decoded words were the special cases themselves. encode_mp3 of one mono s16 sample of magnitude 1..15 now writes a filterbank frame, and decode_mp3 of such a frame returns its synthesized samples.

### Bug Fixes

* WAV and MP3 decisions that passed the proof gate ([#57](https://github.com/Emerging-Patterns/ezaudio/issues/57)) ([dfff576](https://github.com/Emerging-Patterns/ezaudio/commit/dfff57625c5383aaabb64f0e32b4418654c355c6))

## [0.5.0](https://github.com/Emerging-Patterns/ezaudio/compare/v0.4.0...v0.5.0) (2026-10-25)


### Features

* **nix:** build and check on x86_64-linux, aarch64-linux and aarch64-darwin ([#54](https://github.com/Emerging-Patterns/ezaudio/issues/54)) ([9d5089a](https://github.com/Emerging-Patterns/ezaudio/commit/9d5089ac6d1f279de9f5be6de535dd71b0aaacbd))

## [0.4.0](https://github.com/Emerging-Patterns/ezaudio/compare/v0.3.0...v0.4.0) (2026-09-30)


### ⚠ BREAKING CHANGES

* ezaudio's internal modules moved from ezaudio/ to src/, and the entry from ezaudio/main.bend to main.bend. Importers of main.bend by the package's hub name are unaffected; importers of any other module update the path, e.g. <hash>/wav.bend becomes <hash>/src/wav.bend. The package now carries its MIT LICENSE (it was published as MIT-0).

### Features

* ez init's layout, main.bend at the root and modules under src/ ([#43](https://github.com/Emerging-Patterns/ezaudio/issues/43)) ([99ff44a](https://github.com/Emerging-Patterns/ezaudio/commit/99ff44a169d42bb3af48aa4c28fd20217aebe1d5))

## [0.3.0](https://github.com/Emerging-Patterns/ezaudio/compare/v0.2.9...v0.3.0) (2026-09-30)


### Bug Fixes

* a one-line package description on the hub ([#41](https://github.com/Emerging-Patterns/ezaudio/issues/41)) ([4bdac06](https://github.com/Emerging-Patterns/ezaudio/commit/4bdac060b864f41f05dc9840d4f73d2349990831))

## [0.2.9](https://github.com/Emerging-Patterns/ezaudio/compare/v0.2.8...v0.2.9) (2026-09-22)


### Performance Improvements

* keep the MP3 DCT rows in an Array ([#31](https://github.com/Emerging-Patterns/ezaudio/issues/31)) ([6520d5d](https://github.com/Emerging-Patterns/ezaudio/commit/6520d5dec04a3deee514fc92e5a6477b14ad64bc))

## [0.2.8](https://github.com/Emerging-Patterns/ezaudio/compare/v0.2.7...v0.2.8) (2026-09-22)


### Performance Improvements

* keep the MP3 polyphase tail in an Array ([#29](https://github.com/Emerging-Patterns/ezaudio/issues/29)) ([555e12b](https://github.com/Emerging-Patterns/ezaudio/commit/555e12be63d2183d8db6871a1cf83bae0d365aa0))

## [0.2.7](https://github.com/Emerging-Patterns/ezaudio/compare/v0.2.6...v0.2.7) (2026-09-22)


### Performance Improvements

* keep the MP3 IMDCT spectrum in an Array ([#27](https://github.com/Emerging-Patterns/ezaudio/issues/27)) ([18abe45](https://github.com/Emerging-Patterns/ezaudio/commit/18abe45c21e4f0eca33230c3dca26ffd9602209d))

## [0.2.6](https://github.com/Emerging-Patterns/ezaudio/compare/v0.2.5...v0.2.6) (2026-09-22)


### Performance Improvements

* keep the MP3 DCT spectrum in an Array ([#25](https://github.com/Emerging-Patterns/ezaudio/issues/25)) ([c6a7764](https://github.com/Emerging-Patterns/ezaudio/commit/c6a776473da421da2a959b2212bb8b6a9ee425c2))

## [0.2.5](https://github.com/Emerging-Patterns/ezaudio/compare/v0.2.4...v0.2.5) (2026-09-22)


### Performance Improvements

* keep the MP3 synthesis window in an Array ([#23](https://github.com/Emerging-Patterns/ezaudio/issues/23)) ([2350eb5](https://github.com/Emerging-Patterns/ezaudio/commit/2350eb5a38d843fbf6efc6cc46d0512244ba6fcd))

## [0.2.4](https://github.com/Emerging-Patterns/ezaudio/compare/v0.2.3...v0.2.4) (2026-09-22)


### Performance Improvements

* keep the MP3 granule spectrum in an Array ([#21](https://github.com/Emerging-Patterns/ezaudio/issues/21)) ([d109db1](https://github.com/Emerging-Patterns/ezaudio/commit/d109db1f0bc1ceb877168e4591ecc828a0921c0b))

## [0.2.3](https://github.com/Emerging-Patterns/ezaudio/compare/v0.2.2...v0.2.3) (2026-09-22)


### Performance Improvements

* keep MP3 polyphase PCM in an Array ([#19](https://github.com/Emerging-Patterns/ezaudio/issues/19)) ([11b6788](https://github.com/Emerging-Patterns/ezaudio/commit/11b67880798fa01cebd8adb9456d79a7beeac574))

## [0.2.2](https://github.com/Emerging-Patterns/ezaudio/compare/v0.2.1...v0.2.2) (2026-09-22)


### Performance Improvements

* keep the MP3 polyphase delay in an Array ([#17](https://github.com/Emerging-Patterns/ezaudio/issues/17)) ([124df33](https://github.com/Emerging-Patterns/ezaudio/commit/124df33eec3db5e314bb9d009ab972dc70a0cf87))

## [0.2.1](https://github.com/Emerging-Patterns/ezaudio/compare/v0.2.0...v0.2.1) (2026-09-22)


### Bug Fixes

* make wave bench speed ratios apples-to-apples ([#14](https://github.com/Emerging-Patterns/ezaudio/issues/14)) ([e88ef4e](https://github.com/Emerging-Patterns/ezaudio/commit/e88ef4ef7e539dfd2caf42d5573f26f1a52638f4))


### Performance Improvements

* dedupe MP3 Enc.enc.run work in proofs ([#13](https://github.com/Emerging-Patterns/ezaudio/issues/13)) ([7388275](https://github.com/Emerging-Patterns/ezaudio/commit/738827528dfec136984247ed274370ea8a511dfd))

## [0.2.0](https://github.com/Emerging-Patterns/ezaudio/compare/v0.1.0...v0.2.0) (2026-09-22)


### Features

* add Nix wave/ffmpeg vs ezaudio bench check ([#12](https://github.com/Emerging-Patterns/ezaudio/issues/12)) ([39d7017](https://github.com/Emerging-Patterns/ezaudio/commit/39d701705e0f8c337c2e26576570d688ea4d50c5))
* scaffold ezaudio with WAV and MP3 decode+encode ([#1](https://github.com/Emerging-Patterns/ezaudio/issues/1)) ([a580612](https://github.com/Emerging-Patterns/ezaudio/commit/a580612682854e543c8a673fc0fd40b5daa8cdef))
