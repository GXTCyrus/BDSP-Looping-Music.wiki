Before we edit loop points in Delphis_Main.bnk, we need to make some adjustments to our audio track in Audacity. 

Import the custom audio file you want to use.

Set the Project Sample rate at 48000 Hz and make sure ‘Start and Length of Selection’ is selected in the bottom drop-down box, and both time displays below it are set to ‘hh:mm:ss + milliseconds’

![](https://user-images.githubusercontent.com/141517488/258634033-9b8814c0-33b4-4de5-990f-127d70131dcd.png)  

To know what values we'll need for the game, it helps to visualize your audio track as split into 4 parts like so:


![](https://user-images.githubusercontent.com/141517488/258608655-d7f48d58-7d50-45c3-afbd-ca2a06d22faa.png)


* A section – silent audio before B section starts 
* B section – the intro section of the track that only plays once
* C section – the looping section that will play indefinitely once the B section ends
* D section - remaining audio after C section ends

We can simplify the final data we need by making a few edits here.

Click the Selection Tool ![](https://user-images.githubusercontent.com/141517488/258633694-d04fa631-b175-497a-8d51-0886eeb80c07.png)  to where the music starts, drag left to highlight all the silent audio before this point, and delete it, so your track starts playing on 00:00:00.000

This will reduce the value/duration of A section to 0.

Next, highlight the section you want to loop (use Shift+Space to play the loop back to help you achieve seamless looping). 

Once you’re happy with how it sounds, note both times under ‘Start and Length of Selection’ as “B Duration” and “C Duration”, as **milliseconds only** (so a time of 00:02:30.500 would be written as 150500).  

Hover over the start of the selection until a hand appears:

![](https://user-images.githubusercontent.com/141517488/258634895-813bb4fa-c4df-4c56-a83c-d2fb0d28fbc3.png) 

Now drag right to the end of the track, so now the remaining audio after your looping section is selected, and delete it. 

This will reduce the value/duration of D section to 0.

> **Side note:** The exception to this is “Search for the Red Gyarados”. This track has a section that plays **after** the loop, on an event cue. If you want to replace it with “Let’s Ask Prof. Rowan” or another track, **leave the audio after the loop point as D section**.  

Finally, quick-select the entire track and note down the time as “Total Duration”.  

Now lower the volume on the right: 

![](https://user-images.githubusercontent.com/141517488/258634900-fd8099ea-65b4-4cb6-90f6-e610581f7f60.png) 

You want to get it until the peak volume doesn't go above -12db (slightly over is okay). When the track is played back, the Peak volume will be indicated by a blue line like so: 

![](https://user-images.githubusercontent.com/141517488/258634898-127c4e04-dbf2-4006-8519-61b7c745edb7.png) 

Custom tracks appear to have the volume applied incorrectly in game, so a 0db track will play unreasonably loud, sounding terrible and possibly damaging your console’s speakers. -12db sounds decent in game; the absolute limit is -6db.  

Export your file as a WAV with Signed 32-bit PCM encoding (I have no idea about other encodings, but this worked for me). Save it with the same file name as the original game track.