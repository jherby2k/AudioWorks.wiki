A managed wrapper for the [Ogg Vorbis Encoder](https://xiph.org/vorbis/doc/). On Windows, AudioWorks includes libvorbis 1.3.7, with the aoTuV beta6.03 (2020) quality enhancements as well as the Lancer performance patch. On MacOS, this encoder currently uses the official (unpatched) libvorbis 1.3.7. On Linux, the system-installed library is used.

Ogg Vorbis is an open-source lossy codec managed by the [Xiph.Org Foundation](http://xiph.org). It is fairly well supported by players, although hardware support is limited. Comparable to MP3, it is now considered technologically inferior to Xiph.Org's own newer Opus codec, which can achieve better quality at lower bit rates. Integrated Windows support is available via the [Web Media Extensions app](https://www.microsoft.com/en-us/p/web-media-extensions/9n5tdp8vcmhs) from Microsoft.

## Encoder settings
The default settings aim for [perceptual transparency](http://wiki.hydrogenaud.io/index.php?title=Transparency). The default quality level (5) differs from the reference encoder (oggenc.exe on Windows), which uses a default quality of 3.

### Quality
Default: 5 (-1 = lowest quality / smallest files, 10 = highest quality / largest files)

Sets the desired quality level. 5 is generally considered transparent to most listeners, on all but the most problematic samples. Ignored if BitRate is also specified.

### BitRate
Default: none (45 = lowest quality / smallest files, 500 = highest quality / largest files)

Sets a desired bit rate (in kilobits per second) rather than a quality level. The bit rate can still vary over time in response to the audio's complexity. To force a constant bit rate, also set ForceCBR to true.

### ForceCBR
Default: false (Accepted values: true, false)

This setting prevents the bit rate from varying over time. This almost always negatively affects sound quality, but may be necessary in certain specialized cases. Only valid when used in conjunction with BitRate.

### ApplyGain
Default: none (Accepted values: Track, Album)

Applies ReplayGain adjustments directly to the encoded audio, attenuating or amplifying as necessary. Useful when you want to affect playback on a device that is not directly ReplayGain-compatible. When amplifying, the gain will never be increased beyond digital full scale, to avoid clipping. Ignored if ReplayGain metadata is not present.

### SerialNumber
Default: random (Accepted values: any 32-bit number)

Ogg files contain a randomly-generated serial number by default. This option allows you to override the serial number with a known value. This is usually only useful for testing purposes, to produce consistent results.
