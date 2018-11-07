This is a list of API changes and improvements versus PowerShell Audio.

## Cmdlet Changes
We reduced the number of cmdlets by focusing on those that consume and emit audiofile objects.

### Removed or Replaced Cmdlets
* `Clear-AudioFileMetadata` (replaced with `Clear-AudioMetadata`)
* `Convert-AudioCoverArt`
* `Convert-AudioFileCoverArt`
* `Copy-AudioFile`
* `Export-AudioFileCoverArt`
* `Get-AudioFileCoverArt`
* `Get-AudioFileMetadata` (replaced with `Get-AudioMetadata`)
* `Save-AudioFileMetadata`
* `Set-AudioFileCoverArt`
* `Set-AudioFileMetadata` (replaced with `Set-AudioMetadata`)

### API Changes
* Replaced `Export-AudioFile`'s `-Settings` parameter with encoder-specific dynamic parameters
* Replaced `Save-AudioMetadata`'s `-Settings' parameter with dynamic parameters you can access by setting the `-Format` switch
* `Measure-AudioFile` now does ReplayGain 2.0 (EBU R.128-based) by default; ReplayGain 1.0 is no longer available.
* Bitmap cover art is now automatically converted to lossless (PNG) format.
* Cover art is automatically converted to lossy (JPEG) when exporting to a lossy audio format.

## General Improvements
* Runs on PowerShell Core 6.1+ (Windows, MacOS and Linux), in addition to Windows PowerShell 5.1
* Simpler installation and updates via PowerShellGet
  * No dependency on Microsoft Visual C++ Runtime
  * Extensions are [automatically updated at runtime](../Managing-Extensions)
* Fine-grained progress reporting
* Uses less memory
* Faster encoding:

from|to Wave|to FLAC|to ALAC|to MP3|to AAC|to Vorbis
-|-|-|-|-|-|-
Wave|558%|51%|30%|26%|18%|53%
FLAC|94%|-37%|4%|18%|8%|38%
ALAC|63%|-31%|4%|34%|12%|41%

* Faster analysis:

from|ReplayGain 2.0
-|-
Wave|396%
FLAC|38%
ALAC|43%

## Bug Fixes
* Corrected ReplayGain 2.0 album results