# Lame MP3

The Lame MP3 extension provides encoding and metadata writing functionality for the [Lame MP3 Encoder](http://lame.sourceforge.net/). It is a front-end for the reference libmp3lame, and depends on the ID3 extension for metadata encoding. On Windows, AudioWorks includes 32-bit and 64-bit compiles of libmp3lame version 3.100.

Lame is considered the highest quality MP3 encoder available. MP3 is probably the most common and supported audio format in existence, but is technologically inferior to newer lossy formats such as AAC (which reaches acceptable quality at lower bit rates).

## Encoder settings
The default settings aim for [perceptual transparency](http://wiki.hydrogenaud.io/index.php?title=Transparency), rather than a specific compression ratio. These defaults therefore differ from the reference encoder (lame.exe on Windows), which uses a constant bitrate of 128 by default (largely for legacy reasons). The reference encoder also writes ID3 version 1 tags by default, while AudioWorks always writes a version 2 tag since support is nearly ubiquitous.

### BitRate
Default: 128 for 44.1 kHz stereo, 64 for mono (8 = smallest, 320 = largest)

Sets the desired bit rate, in kilobits per second. As MP3 is a lossy format, this affects both the resulting file size and the audio quality. By default this sets the average bit rate, which means that individual frames may be larger or smaller as needed. To force a constant bit rate, use the ForceCBR setting.

### ForceCBR
Default: false

Used in conjunction with BitRate, enabling this setting forces each and every frame to be encoded at the same bit rate. This almost always negatively affects sound quality, but may be necessary in certain specialized cases.

### TagVersion
Default: 2.3 (Accepted values: 2.3, 2.4)

The ID3 tag version to use. 2.3 is the most compatible. iTunes writes version 2.4 tags by default, but can read both. Windows Explorer supports version 2.4 tags as of Windows 10 version 1703.

### TagEncoding
Default: Latin1 (Accepted values: Latin1, UTF16)

The text encoding used within the ID3 tag. Latin1 is an 8-bit (extended ASCII) character set (more accurately [Windows-1252](https://en.wikipedia.org/wiki/Windows-1252)) suitable for metadata in the Latin alphabet. UTF16 is a 16-bit encoding that supports almost all characters, but may not be supported on all devices.

### TagPadding
Default: 0 (disabled)

The amount of padding (in bytes) added to the beginning of the file. Padding allows for the later addition of metadata without having the re-write the entire file.