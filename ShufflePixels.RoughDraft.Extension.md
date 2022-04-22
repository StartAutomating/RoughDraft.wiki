
C:\Users\JamesBrundage\Documents\WindowsPowerShell\Modules\RoughDraft\Extension\ShufflePixels.RoughDraft.Extension.ps1
----------------------------------------------------------------------------------------------------------------------
### Synopsis
Shuffles pixels in video

---
### Description

Shuffles pixels in a video stream.

---
### Related Links
* [](https://ffmpeg.org/ffmpeg-filters.html#shufflepixels

It's an extension)
* [https://ffmpeg.org/ffmpeg-filters.html#shufflepixels

It's an extension](https://ffmpeg.org/ffmpeg-filters.html#shufflepixels

It's an extension)
---
### Parameters
#### **ShufflePixel**

If set, will shuffle pixels



|Type          |Requried|Postion|PipelineInput|
|--------------|--------|-------|-------------|
|```[Switch]```|true    |named  |false        |
---
#### **PixelShuffleDirection**

Set shuffle direction. Can be forward or inverse direction. Default direction is forward.



|Type          |Requried|Postion|PipelineInput|
|--------------|--------|-------|-------------|
|```[String]```|false   |1      |false        |
---
#### **PixelShuffleMode**

Set shuffle mode. Can be horizontal, vertical or block mode.



|Type          |Requried|Postion|PipelineInput|
|--------------|--------|-------|-------------|
|```[String]```|false   |2      |false        |
---
#### **PixelShuffleBlockWidth**

Set shuffle block_size. 
In case of horizontal shuffle mode only width part of size is used.



|Type          |Requried|Postion|PipelineInput|
|--------------|--------|-------|-------------|
|```[String]```|false   |3      |false        |
---
#### **PixelShuffleBlockHeight**

Set shuffle block_size. 
In case of vertical shuffle mode only height part of size is used.



|Type          |Requried|Postion|PipelineInput|
|--------------|--------|-------|-------------|
|```[String]```|false   |4      |false        |
---
#### **PixelShuffleSeed**

Set random seed used with shuffling pixels. 
Mainly useful to set to be able to reverse filtering process to get original input. 
For example, to reverse forward shuffle you need to use same parameters and exact same seed and to set direction to inverse.



|Type         |Requried|Postion|PipelineInput|
|-------------|--------|-------|-------------|
|```[Int32]```|false   |5      |false        |
---
### Syntax
```PowerShell
C:\Users\JamesBrundage\Documents\WindowsPowerShell\Modules\RoughDraft\Extension\ShufflePixels.RoughDraft.Extension.ps1 -ShufflePixel [[-PixelShuffleDirection] <String>] [[-PixelShuffleMode] <String>] [[-PixelShuffleBlockWidth] <String>] [[-PixelShuffleBlockHeight] <String>] [[-PixelShuffleSeed] <Int32>] [<CommonParameters>]
```
---


