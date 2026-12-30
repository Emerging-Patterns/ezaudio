![ezaudio](https://raw.githubusercontent.com/Emerging-Patterns/.github/main/assets/banners/ezaudio.png)

# ezaudio

Audio encoding, decoding, and frame helpers for [Bend 2](https://github.com/bendlang/bend), supporting WAV and MP3.

See [docs/compliance.md](docs/compliance.md) for codec scope and format details.

## Install

### Bend (without ez)

Import directly from the Bend hub (`bend` fetches it on first run):

<!-- x-release-please-start-version -->
```bend
import emerging-ezaudio@0.8.0.0/main.bend as Au
```
<!-- x-release-please-end -->

<!-- x-release-please-start-version -->
Or pin by content hash using <https://hub.bend-lang.com/name/emerging-ezaudio@0.8.0.0>.
<!-- x-release-please-end -->

### With ez

Easily install with [`ez`](https://github.com/Emerging-Patterns/ez):

```bash
ez add Emerging-Patterns/ezaudio
```

## Usage

<!-- x-release-please-start-version -->
```bend
import emerging-ezaudio@0.8.0.0/main.bend as Au

def main() -> U32:
  Au.rate(Au.clip(8000, 1, Au.s16(), [0, 1]))
```
<!-- x-release-please-end -->
