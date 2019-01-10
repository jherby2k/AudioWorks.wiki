A managed wrapper for the [Opus Encoder](https://opus-codec.org/). On Windows, AudioWorks includes libopus 1.3 and libopusenc 0.2.1. This extension specifically works with Opus audio streams stored in an Ogg container (.opus files).

Opus is a royalty-free open-source lossy codec maintained by the [Xiph.Org Foundation](http://xiph.org) and partly developed by Skype (now Microsoft). It is well supported by modern web browsers, although hardware and player support is limited. Opus achieves very high quality at surprisingly low bitrates, and is considered technologically superior to most other codecs for both voice and music.

## Encoder settings
The default settings are similar to the reference encoder (opusenc.exe on Windows).

### BitRate
Default: varies by input (6 = lowest quality / smallest files, 510 = highest quality / largest files)

Sets a desired bit rate, in kilobits per second. This bitrate varies over time, by default.

### SerialNumber
Default: random (Accepted values: any 32-bit number)

Ogg files contain a randomly-generated serial number by default. This option allows you to override the serial number with a known value. This is usually only useful for testing purposes.
