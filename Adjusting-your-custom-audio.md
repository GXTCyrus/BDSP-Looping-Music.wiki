# **Adjusting your custom audio**

Import the custom audio file you want to use into Audacity.

First, ensure that ‘Start and Length of Selection’ is selected in the bottom drop-down box and that both time displays below it are set to ‘hh:mm:ss + milliseconds’.

Click the Selection Tool to where the music starts, drag left to highlight all the silent audio before this point, and delete it, so your track starts playing on 00:00:00.000

Next, use the Selection Tool to highlight the section you want to loop (use Shift+Space to play the loop back to help you achieve seamless looping). 

Once you’re happy with how it sounds, note both times under ‘Start and Length of Selection’ as “Loop Start” and “Loop Length”. Note them down as **milliseconds only** (so a time of 00:02:30.500 would be written as 150500).

Move the Selection Tool over the start of the selection until a hand appears. Drag to the end of the track, so now the remaining audio after your looping section is selected, and delete it.

**Side note:** The exception to this is “Search for the Red Gyarados”. This track has a section that plays **after** the loop, on an event cue. If you want to replace it with “Let’s Ask Prof. Rowan” or another track, **leave the audio after the loop point**.

Finally, quick-select the entire track and note the total duration as “Song Length”.

Now lower the volume until the peak volume doesn’t go above -12db (slightly over is okay). Custom tracks appear to have the volume applied incorrectly in game, so a 0db track will play unreasonably loud, sounding terrible and possibly damaging your console’s speakers. -12db sounds decent in game; the absolute limit is -6db.

Export your file as a .wav with Signed 32-bit PCM encoding, Sample rate 48000 Hz (I have no idea about other encodings, but this worked for me). Save it with the same file name as the original game track.