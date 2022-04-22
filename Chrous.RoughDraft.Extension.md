
C:\Users\JamesBrundage\Documents\WindowsPowerShell\Modules\RoughDraft\Extension\Chrous.RoughDraft.Extension.ps1
---------------------------------------------------------------------------------------------------------------
### Synopsis
Adds chorus to audio

---
### Description

Add a chorus effect to the audio.

Chorus resembles an echo effect with a short delay. 

With echo the delay is constant, with chorus, it is varied using using sinusoidal or triangular modulation. 

The modulation depth defines the range the modulated delay is played before or after the delay.

Hence the delayed sound will sound slower or faster, 
that is the delayed sound tuned around the original one, 
like in a chorus where some vocals are slightly off key.

---
### Related Links
* [](https://ffmpeg.org/ffmpeg-filters.html#chorus

It's an extension)
* [https://ffmpeg.org/ffmpeg-filters.html#chorus

It's an extension](https://ffmpeg.org/ffmpeg-filters.html#chorus

It's an extension)
---
### Parameters
#### **Chorus**

If set, will remove a logo



|Type          |Requried|Postion|PipelineInput|
|--------------|--------|-------|-------------|
|```[Switch]```|true    |named  |false        |
---
#### **ChorusInputGain**

Set input gain of reflected signal. Default is 0.4.



|Type          |Requried|Postion|PipelineInput|
|--------------|--------|-------|-------------|
|```[Double]```|false   |1      |false        |
---
#### **ChorusOutputGain**

Set output gain of reflected signal. Default is 0.4.



|Type          |Requried|Postion|PipelineInput|
|--------------|--------|-------|-------------|
|```[Double]```|false   |2      |false        |
---
#### **ChorusDelay**

Set list of time intervals in milliseconds between original signal and reflections. Allowed range for each delay is (0 - 90000.0). Default is 1000



|Type            |Requried|Postion|PipelineInput|
|----------------|--------|-------|-------------|
|```[Double[]]```|false   |3      |false        |
---
#### **ChorusDecay**

Set list of loudness of reflected signal
Allowed range for each decay is (0 - 1.0)



|Type            |Requried|Postion|PipelineInput|
|----------------|--------|-------|-------------|
|```[Double[]]```|false   |4      |false        |
---
#### **ChorusSpeed**

Set chorus speeds



|Type            |Requried|Postion|PipelineInput|
|----------------|--------|-------|-------------|
|```[Double[]]```|false   |5      |false        |
---
#### **ChorusDepth**

Set chorus depths



|Type            |Requried|Postion|PipelineInput|
|----------------|--------|-------|-------------|
|```[Double[]]```|false   |6      |false        |
---
### Syntax
```PowerShell
C:\Users\JamesBrundage\Documents\WindowsPowerShell\Modules\RoughDraft\Extension\Chrous.RoughDraft.Extension.ps1 -Chorus [[-ChorusInputGain] <Double>] [[-ChorusOutputGain] <Double>] [[-ChorusDelay] <Double[]>] [[-ChorusDecay] <Double[]>] [[-ChorusSpeed] <Double[]>] [[-ChorusDepth] <Double[]>] [<CommonParameters>]
```
---


