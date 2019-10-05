This extension provides Opus encoding, reading and metadata functionality.

## Dependencies
TBD

## Release Notes
### 1.7.0
* Upgraded bundled libopus to version 1.3.1

### 1.6.0
* Recompiled bundled binaries with latest Visual C++ runtime

### 1.5.0
* API changes for -beta6

### 1.4.0
* API changes for -beta5
* Changed licensing from LGPL to AGPL
* Publish link to release notes in the NuGet package

### 1.3.0
* Add an `ApplyGain` setting to optionally set the global gain
* Read REPLAYGAIN* fields (but convert them to proper R128* fields when saving)

### 1.2.0
* Indicate the input bit depth during encoding to better identify silence
* Read and write R128_TRACK_GAIN and R128_ALBUM_GAIN fields (converting to/from ReplayGain values)

### 1.1.0
* Pre-allocation of the entire file to avoid fragmentation and improve performance

### 1.0.0
* Initial public release