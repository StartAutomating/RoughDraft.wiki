
C:\Users\JamesBrundage\Documents\WindowsPowerShell\Modules\RoughDraft\Extension\Sierpinski.rd.ext.ps1
-----------------------------------------------------------------------------------------------------
### Synopsis
Generates a Sierpinski fractal

---
### Description

Generates a Sierpinski fractal, using the sierpinski filter

---
### Related Links
* [](https://ffmpeg.org/ffmpeg-filters.html#sierpinski

It's an extension)
* [https://ffmpeg.org/ffmpeg-filters.html#sierpinski

It's an extension](https://ffmpeg.org/ffmpeg-filters.html#sierpinski

It's an extension)
---
### Parameters
#### **Sierpinski**

If set, will generate a Sierpinksi fractal



|Type          |Requried|Postion|PipelineInput|
|--------------|--------|-------|-------------|
|```[Switch]```|true    |named  |false        |
---
#### **SierpinksiSeed**

Set seed which is used for random panning



|Type         |Requried|Postion|PipelineInput|
|-------------|--------|-------|-------------|
|```[Int32]```|false   |1      |false        |
---
#### **SierpinksiJump**

Set max jump for single pan destination. Allowed range is from 1 to 10000.



|Type          |Requried|Postion|PipelineInput|
|--------------|--------|-------|-------------|
|```[Double]```|false   |2      |false        |
---
#### **SierpinksiType**

Set fractal type, can be default carpet or triangle



|Type          |Requried|Postion|PipelineInput|
|--------------|--------|-------|-------------|
|```[String]```|false   |3      |false        |
---
### Syntax
```PowerShell
C:\Users\JamesBrundage\Documents\WindowsPowerShell\Modules\RoughDraft\Extension\Sierpinski.rd.ext.ps1 -Sierpinski [[-SierpinksiSeed] <Int32>] [[-SierpinksiJump] <Double>] [[-SierpinksiType] <String>] [<CommonParameters>]
```
---


