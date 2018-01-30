# FLAC

The FLAC extension provides encoding, decoding, and metadata writing functionality for the [Free Lossless Audio Codec](https://xiph.org/flac/). It is a front-end for the reference libFLAC. On Windows, AudioWorks includes 32-bit and 64-bit compiles of libFLAC version 1.3.2.

## Encoder settings
The encoder defaults mirror those of the reference command-line tool.

### CompressionLevel
Default: 5 (0 = fastest, 8 = highest)

Determines the trade-off between file size and compression time. Because FLAC is a lossless codec, there is never any impact on sound quality.

### SeekPointInterval
Default: 10 (0 = disabled)

The interval (in seconds) between seek points. Seek points facilitate fast seeking during playback.

### Padding
Default: 8192 (0 = disabled)

The amount of padding (in bytes) added to the beginning of the file. Padding allows for the later addition of metadata without having the re-write the entire file.
