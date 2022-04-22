
C:\Users\JamesBrundage\Documents\WindowsPowerShell\Modules\RoughDraft\Extension\Rate.rd.ext.ps1
-----------------------------------------------------------------------------------------------
### Synopsis
Adjusts the rate of media.

---
### Description

Adjusts the playback rate of media, making it slower or faster.

---
### Parameters
#### **Rate**

|Type          |Requried|Postion|PipelineInput|
|--------------|--------|-------|-------------|
|```[Double]```|true    |1      |false        |
---
### Syntax
```PowerShell
C:\Users\JamesBrundage\Documents\WindowsPowerShell\Modules\RoughDraft\Extension\Rate.rd.ext.ps1 [-Rate] <Double> [<CommonParameters>]
```
---
### Notes
This uses a variety of filters:

* setpts
* atempo
* asetpts

It's an extension



