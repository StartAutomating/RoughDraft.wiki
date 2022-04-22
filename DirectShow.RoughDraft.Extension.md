
C:\Users\JamesBrundage\Documents\WindowsPowerShell\Modules\RoughDraft\Extension\DirectShow.RoughDraft.Extension.ps1
-------------------------------------------------------------------------------------------------------------------
### Synopsis
DirectShow Extension

---
### Description

The DirectShow extension lets you used DirectShow input devices

---
### Parameters
#### **DirectShow**

If set, will use DirectShow as the input type



|Type          |Requried|Postion|PipelineInput|
|--------------|--------|-------|-------------|
|```[Switch]```|true    |named  |false        |
---
#### **VideoDevice**

The name of a DirectShow video device



|Type          |Requried|Postion|PipelineInput|
|--------------|--------|-------|-------------|
|```[String]```|false   |1      |false        |
---
#### **AudioDevice**

The name of a DirectShow audio device



|Type          |Requried|Postion|PipelineInput|
|--------------|--------|-------|-------------|
|```[String]```|false   |2      |false        |
---
### Syntax
```PowerShell
C:\Users\JamesBrundage\Documents\WindowsPowerShell\Modules\RoughDraft\Extension\DirectShow.RoughDraft.Extension.ps1 -DirectShow [[-VideoDevice] <String>] [[-AudioDevice] <String>] [<CommonParameters>]
```
---


