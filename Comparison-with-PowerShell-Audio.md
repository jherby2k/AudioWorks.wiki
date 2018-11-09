This is a list of API changes and improvements versus PowerShell Audio.

## Cmdlet Changes
We reduced the number of cmdlets by focusing on those that consume and emit AudioFile objects.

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
Wave|368%|118%|37%|29%|20%|54%
FLAC|67%|-31%|8%|20%|15%|45%
ALAC|62%|-28%|1%|38%|17%|45%

* Faster analysis:

from|ReplayGain 2.0
-|-
Wave|379%
FLAC|36%
ALAC|21%

(Performance comparisons done on 64-bit Windows 10 build 17763, with an Intel Core i7-4770, 16 GB of RAM and SSD storage)

## Bug Fixes
* Corrected ReplayGain 2.0 album results