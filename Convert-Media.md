### Examples

~~~PowerShell
# Converts a Movie.mkv to MP4
Convert-Media .\Movie.mkv mp4 
~~~

~~~PowerShell
# Converts an .mp4 file to an .mp3
Convert-Media .\Movie.mp4 .\Soundtrack.mp3 
~~~

~~~PowerShell
# Get rid of flac files
Convert-Media .\Song.flac .mp3
~~~

~~~PowerShell
# Convert all .flac files to .mp3
Get-ChildItem -Path $home\Music -Recurse |
    Where-Object Extension -eq '.flac' |
    Convert-Media .mp3
~~~