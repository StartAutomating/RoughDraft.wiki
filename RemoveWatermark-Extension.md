
C:\Users\JamesBrundage\Documents\WindowsPowerShell\Modules\RoughDraft\Extension\RemoveWatermark.RoughDraft.Extension.ps1
------------------------------------------------------------------------------------------------------------------------
### Synopsis
Removes logos from video

---
### Description

Suppress a TV station logo by a simple interpolation of the surrounding pixels. 
Just set a rectangle covering the logo and watch it disappear (and sometimes something even uglier appear - your mileage may vary).

---
### Related Links
* [](https://ffmpeg.org/ffmpeg-filters.html#delogo

It's an extension)
* [https://ffmpeg.org/ffmpeg-filters.html#delogo

It's an extension](https://ffmpeg.org/ffmpeg-filters.html#delogo

It's an extension)
---
### Parameters
#### **RemoveWatermark**

If set, will remove a logo



|Type          |Requried|Postion|PipelineInput|
|--------------|--------|-------|-------------|
|```[Switch]```|true    |named  |false        |
---
#### **RemoveWaterMarkX**

Sets the left corner of the logo.



|Type          |Requried|Postion|PipelineInput|
|--------------|--------|-------|-------------|
|```[String]```|true    |1      |false        |
---
#### **RemoveWaterMarkY**

Sets the top corner of the logo.



|Type          |Requried|Postion|PipelineInput|
|--------------|--------|-------|-------------|
|```[String]```|true    |2      |false        |
---
#### **RemoveWaterMarkWidth**

Sets the width of the logo to remove.



|Type          |Requried|Postion|PipelineInput|
|--------------|--------|-------|-------------|
|```[String]```|true    |3      |false        |
---
#### **RemoveWaterMarkHeight**

Sets the height of the logo to remove.



|Type          |Requried|Postion|PipelineInput|
|--------------|--------|-------|-------------|
|```[String]```|true    |4      |false        |
---
#### **ReplaceWaterMarkWithGreenBlock**

When set, a green rectangle is drawn on the screen to simplify finding the right x, y, w, and h parameters.
The rectangle is drawn on the outermost pixels which will be (partly) replaced with interpolated values. 
The values of the next pixels immediately outside this rectangle in each direction will be used to compute the interpolated pixel values inside the rectangle.



|Type          |Requried|Postion|PipelineInput|
|--------------|--------|-------|-------------|
|```[Switch]```|false   |named  |false        |
---
### Syntax
```PowerShell
C:\Users\JamesBrundage\Documents\WindowsPowerShell\Modules\RoughDraft\Extension\RemoveWatermark.RoughDraft.Extension.ps1 -RemoveWatermark [-RemoveWaterMarkX] <String> [-RemoveWaterMarkY] <String> [-RemoveWaterMarkWidth] <String> [-RemoveWaterMarkHeight] <String> [-ReplaceWaterMarkWithGreenBlock] [<CommonParameters>]
```
---


