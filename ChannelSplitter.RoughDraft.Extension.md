
C:\Users\JamesBrundage\Documents\WindowsPowerShell\Modules\RoughDraft\Extension\ChannelSplitter.RoughDraft.Extension.ps1
------------------------------------------------------------------------------------------------------------------------
### Synopsis
Splits audio into channels

---
### Description

Splits audio into channels, using the channelsplit filter.

---
### Related Links
* [](https://ffmpeg.org/ffmpeg-filters.html#channelsplit

It's an extension)
* [https://ffmpeg.org/ffmpeg-filters.html#channelsplit

It's an extension](https://ffmpeg.org/ffmpeg-filters.html#channelsplit

It's an extension)
---
### Parameters
#### **ChannelSplit**

If set, will split channels of audio into separate files.



|Type          |Requried|Postion|PipelineInput|
|--------------|--------|-------|-------------|
|```[Switch]```|true    |named  |false        |
---
#### **ChannelLayout**

The channel layout of the input stream. The default is "stereo".



|Type          |Requried|Postion|PipelineInput|
|--------------|--------|-------|-------------|
|```[String]```|false   |1      |false        |
---
#### **ChannelOutputFile**

|Type               |Requried|Postion|PipelineInput|
|-------------------|--------|-------|-------------|
|```[IDictionary]```|false   |2      |false        |
---
### Syntax
```PowerShell
C:\Users\JamesBrundage\Documents\WindowsPowerShell\Modules\RoughDraft\Extension\ChannelSplitter.RoughDraft.Extension.ps1 -ChannelSplit [[-ChannelLayout] <String>] [[-ChannelOutputFile] <IDictionary>] [<CommonParameters>]
```
---


