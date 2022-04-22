
C:\Users\JamesBrundage\Documents\WindowsPowerShell\Modules\RoughDraft\Extension\MixAudio.RoughDraft.Extension.ps1
-----------------------------------------------------------------------------------------------------------------
### Synopsis
Mixes multiple audio inputs

---
### Description

Mixes multiple audio inputs into a single output.

---
### Related Links
* [](https://ffmpeg.org/ffmpeg-filters.html#amix

It's an extension)
* [https://ffmpeg.org/ffmpeg-filters.html#amix

It's an extension](https://ffmpeg.org/ffmpeg-filters.html#amix

It's an extension)
---
### Parameters
#### **MixAudio**

If set, will mix audio



|Type          |Requried|Postion|PipelineInput|
|--------------|--------|-------|-------------|
|```[Switch]```|true    |named  |false        |
---
#### **MixAudioWithoutNormalizing**

If set, will mix audio without normalizing



|Type          |Requried|Postion|PipelineInput|
|--------------|--------|-------|-------------|
|```[Switch]```|false   |named  |false        |
---
#### **MixAudioEndAt**

How to determine the end of the stream.



|Type          |Requried|Postion|PipelineInput|
|--------------|--------|-------|-------------|
|```[String]```|false   |1      |false        |
---
#### **MixAudioWeight**

Specify weight of each input audio stream as sequence.



|Type            |Requried|Postion|PipelineInput|
|----------------|--------|-------|-------------|
|```[Double[]]```|false   |2      |false        |
---
#### **MixAudioDropOutTransition**

The transition time, in seconds, for volume renormalization when an input stream ends. 
The default value is 2 seconds.



|Type          |Requried|Postion|PipelineInput|
|--------------|--------|-------|-------------|
|```[Double]```|false   |3      |false        |
---
### Syntax
```PowerShell
C:\Users\JamesBrundage\Documents\WindowsPowerShell\Modules\RoughDraft\Extension\MixAudio.RoughDraft.Extension.ps1 -MixAudio [-MixAudioWithoutNormalizing] [[-MixAudioEndAt] <String>] [[-MixAudioWeight] <Double[]>] [[-MixAudioDropOutTransition] <Double>] [<CommonParameters>]
```
---


