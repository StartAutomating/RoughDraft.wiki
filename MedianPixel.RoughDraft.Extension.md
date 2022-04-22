
C:\Users\JamesBrundage\Documents\WindowsPowerShell\Modules\RoughDraft\Extension\MedianPixel.RoughDraft.Extension.ps1
--------------------------------------------------------------------------------------------------------------------
### Synopsis
Picks median pixels

---
### Description

Pick median pixel from certain rectangle defined by radius.

---
### Related Links
* [](https://ffmpeg.org/ffmpeg-filters.html#median)
* [https://ffmpeg.org/ffmpeg-filters.html#tmedian

It's an extension](https://ffmpeg.org/ffmpeg-filters.html#tmedian

It's an extension)
---
### Parameters
#### **MedianPixel**

The audio gain, either in decibals (i.e. 12db) or as a ratio (i.e. 1.5)



|Type          |Requried|Postion|PipelineInput|
|--------------|--------|-------|-------------|
|```[Switch]```|true    |named  |false        |
---
#### **MedianPixelTimeBlend**

If set, will pick median pixels from successive frames.  This will ignore -MediaPixelRadiusV.



|Type          |Requried|Postion|PipelineInput|
|--------------|--------|-------|-------------|
|```[Switch]```|true    |named  |false        |
---
#### **MedianPixelRadius**

Set horizontal radius size. Default value is 1. Allowed range is integer from 1 to 127.



|Type         |Requried|Postion|PipelineInput|
|-------------|--------|-------|-------------|
|```[Int32]```|false   |1      |false        |
---
#### **MedianPixelPlanes**

Set which planes to process. Default is 15, which is all available planes.



|Type          |Requried|Postion|PipelineInput|
|--------------|--------|-------|-------------|
|```[String]```|false   |2      |false        |
---
#### **MedianPixelRadiusV**

Set vertical radius size. Default value is 0. 
Allowed range is integer from 0 to 127. 
If it is 0, value will be picked from horizontal radius option.



|Type         |Requried|Postion|PipelineInput|
|-------------|--------|-------|-------------|
|```[Int32]```|false   |3      |false        |
---
#### **MedianPixelPercentile**

Set median percentile. 
Default value is 0.5.
Default value of 0.5  will pick always median values, 
while 0 will pick minimum values and 1 maximum values.



|Type          |Requried|Postion|PipelineInput|
|--------------|--------|-------|-------------|
|```[Double]```|false   |4      |false        |
---
### Syntax
```PowerShell
C:\Users\JamesBrundage\Documents\WindowsPowerShell\Modules\RoughDraft\Extension\MedianPixel.RoughDraft.Extension.ps1 -MedianPixel -MedianPixelTimeBlend [[-MedianPixelRadius] <Int32>] [[-MedianPixelPlanes] <String>] [[-MedianPixelRadiusV] <Int32>] [[-MedianPixelPercentile] <Double>] [<CommonParameters>]
```
---


