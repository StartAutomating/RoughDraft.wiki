
C:\Users\JamesBrundage\Documents\WindowsPowerShell\Modules\RoughDraft\Extension\ShuffleFrames.RoughDraft.Extension.ps1
----------------------------------------------------------------------------------------------------------------------
### Synopsis
Shuffles frames in video

---
### Description

Shuffles frames in a video stream.

It's an extension

---
### Parameters
#### **ShuffleFrame**

Set the destination indexes of input frames. 
Number of indexes also sets maximal value that each index may have.
’-1’ index have special meaning and that is to drop frame.



|Type           |Requried|Postion|PipelineInput|
|---------------|--------|-------|-------------|
|```[Int32[]]```|true    |1      |false        |
---
### Syntax
```PowerShell
C:\Users\JamesBrundage\Documents\WindowsPowerShell\Modules\RoughDraft\Extension\ShuffleFrames.RoughDraft.Extension.ps1 [-ShuffleFrame] <Int32[]> [<CommonParameters>]
```
---


