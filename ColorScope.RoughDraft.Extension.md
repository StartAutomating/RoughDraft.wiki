
C:\Users\JamesBrundage\Documents\WindowsPowerShell\Modules\RoughDraft\Extension\ColorScope.RoughDraft.Extension.ps1
-------------------------------------------------------------------------------------------------------------------
### Synopsis
Colorscope extension

---
### Description

Display CIE color diagram with pixels overlaid onto it.

---
### Related Links
* [](https://ffmpeg.org/ffmpeg-filters.html#ciescope)
---
### Parameters
#### **ColorScope**

If set, will display a video ColorScope



|Type          |Requried|Postion|PipelineInput|
|--------------|--------|-------|-------------|
|```[Switch]```|true    |named  |false        |
---
#### **ColorScopeColorSystem**

Set color system for the ColorScope



|Type          |Requried|Postion|PipelineInput|
|--------------|--------|-------|-------------|
|```[String]```|false   |1      |false        |
---
#### **ColorScopeColorGamut**

Sets the gamut for the ColorScope



|Type          |Requried|Postion|PipelineInput|
|--------------|--------|-------|-------------|
|```[String]```|false   |2      |false        |
---
#### **ColorScopeCIESystem**

Set CIE system for the ColorScope



|Type          |Requried|Postion|PipelineInput|
|--------------|--------|-------|-------------|
|```[String]```|false   |3      |false        |
---
#### **ColorScopeSize**

Set ciescope size, by default set to 512.



|Type         |Requried|Postion|PipelineInput|
|-------------|--------|-------|-------------|
|```[Int32]```|false   |4      |false        |
---
#### **ColorScopeIntensity**

Set intensity used to map input pixel values to CIE diagram.



|Type          |Requried|Postion|PipelineInput|
|--------------|--------|-------|-------------|
|```[String]```|false   |5      |false        |
---
#### **ColorScopeContrast**

Set contrast used to draw tongue colors that are out of active color system gamut.



|Type          |Requried|Postion|PipelineInput|
|--------------|--------|-------|-------------|
|```[String]```|false   |6      |false        |
---
#### **ColorScopeNoGamutCorrection**

Correct gamma displayed on scope, by default enabled.



|Type          |Requried|Postion|PipelineInput|
|--------------|--------|-------|-------------|
|```[Switch]```|false   |named  |false        |
---
#### **ColorScopeShowWhitePoint**

Show white point on CIE diagram, by default disabled.



|Type          |Requried|Postion|PipelineInput|
|--------------|--------|-------|-------------|
|```[Switch]```|false   |named  |false        |
---
#### **ColorScopeInputGamma**

Set input gamma. Used only with XYZ input color space



|Type          |Requried|Postion|PipelineInput|
|--------------|--------|-------|-------------|
|```[String]```|false   |7      |false        |
---
### Syntax
```PowerShell
C:\Users\JamesBrundage\Documents\WindowsPowerShell\Modules\RoughDraft\Extension\ColorScope.RoughDraft.Extension.ps1 -ColorScope [[-ColorScopeColorSystem] <String>] [[-ColorScopeColorGamut] <String>] [[-ColorScopeCIESystem] <String>] [[-ColorScopeSize] <Int32>] [[-ColorScopeIntensity] <String>] [[-ColorScopeContrast] <String>] [-ColorScopeNoGamutCorrection] [-ColorScopeShowWhitePoint] [[-ColorScopeInputGamma] <String>] [<CommonParameters>]
```
---


