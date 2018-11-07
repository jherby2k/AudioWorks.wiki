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

## Improvements
* Runs on PowerShell Core 6.1+ (Windows, MacOS and Linux), in addition to Windows PowerShell 5.1
* Faster Wave decoding

## Bug Fixes
* Corrected ReplayGain 2.0 album results