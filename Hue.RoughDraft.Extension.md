
C:\Users\JamesBrundage\Documents\WindowsPowerShell\Modules\RoughDraft\Extension\Hue.RoughDraft.Extension.ps1
------------------------------------------------------------------------------------------------------------
### Synopsis
Hue Extension

---
### Description

Adjusts the Hue of a video source

---
### Related Links
* [](https://ffmpeg.org/ffmpeg-filters.html#hue)
---
### Parameters
#### **SetHue**

If set, will change hue levels.



|Type          |Requried|Postion|PipelineInput|
|--------------|--------|-------|-------------|
|```[Switch]```|true    |named  |false        |
---
#### **HueDegree**

The adjustment to the hue (in degrees).  Can include expressions.  Mutually exclusive with -HueRadian.



|Type          |Requried|Postion|PipelineInput|
|--------------|--------|-------|-------------|
|```[String]```|false   |1      |false        |
---
#### **HueRadian**

The adjustment to the hue (in radians).  Can include expressions.  Mutually exclusive with -HueDegree.



|Type          |Requried|Postion|PipelineInput|
|--------------|--------|-------|-------------|
|```[String]```|false   |2      |false        |
---
#### **Saturation**

The adjustment to the saturation.  Can include expressions.



|Type          |Requried|Postion|PipelineInput|
|--------------|--------|-------|-------------|
|```[String]```|false   |3      |false        |
---
#### **Brightness**

The adjustment to the brightness.  Can include expressions.



|Type          |Requried|Postion|PipelineInput|
|--------------|--------|-------|-------------|
|```[String]```|false   |4      |false        |
---
### Syntax
```PowerShell
C:\Users\JamesBrundage\Documents\WindowsPowerShell\Modules\RoughDraft\Extension\Hue.RoughDraft.Extension.ps1 -SetHue [[-HueDegree] <String>] [[-HueRadian] <String>] [[-Saturation] <String>] [[-Brightness] <String>] [<CommonParameters>]
```
---


