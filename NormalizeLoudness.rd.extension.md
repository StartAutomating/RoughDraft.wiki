
C:\Users\JamesBrundage\Documents\WindowsPowerShell\Modules\RoughDraft\Extension\NormalizeLoudness.rd.extension.ps1
------------------------------------------------------------------------------------------------------------------
### Synopsis
Normalizes loudness

---
### Description

Normalizes loudness, using the loudnorm filter.

---
### Related Links
* [](https://ffmpeg.org/ffmpeg-filters.html#loudnorm

It's an extension)
* [https://ffmpeg.org/ffmpeg-filters.html#loudnorm

It's an extension](https://ffmpeg.org/ffmpeg-filters.html#loudnorm

It's an extension)
---
### Parameters
#### **NormalizeLoudness**

|Type          |Requried|Postion|PipelineInput|
|--------------|--------|-------|-------------|
|```[Switch]```|true    |named  |false        |
---
#### **IntegratedLoudness**

Set integrated loudness target. Range is -70.0 - -5.0. Default value is -24.0.



|Type          |Requried|Postion|PipelineInput|
|--------------|--------|-------|-------------|
|```[Double]```|false   |1      |false        |
---
#### **LoudnessRange**

Set loudness range target. Range is 1.0 - 20.0. Default value is 7.0.



|Type          |Requried|Postion|PipelineInput|
|--------------|--------|-------|-------------|
|```[Double]```|false   |2      |false        |
---
#### **TruePeakLoudness**

Set maximum true peak. Range is -9.0 - +0.0. Default value is -2.0.



|Type          |Requried|Postion|PipelineInput|
|--------------|--------|-------|-------------|
|```[Double]```|false   |3      |false        |
---
#### **LoudnessOffset**

Set offset gain. Gain is applied before the true-peak limiter. Range is -99.0 - +99.0. Default is +0.0.



|Type          |Requried|Postion|PipelineInput|
|--------------|--------|-------|-------------|
|```[Double]```|false   |4      |false        |
---
### Syntax
```PowerShell
C:\Users\JamesBrundage\Documents\WindowsPowerShell\Modules\RoughDraft\Extension\NormalizeLoudness.rd.extension.ps1 -NormalizeLoudness [[-IntegratedLoudness] <Double>] [[-LoudnessRange] <Double>] [[-TruePeakLoudness] <Double>] [[-LoudnessOffset] <Double>] [<CommonParameters>]
```
---


