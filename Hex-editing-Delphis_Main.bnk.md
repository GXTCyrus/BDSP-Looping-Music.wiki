### Calculating the values

The game needs 10 pieces of data to play looping tracks properly. I'll show them as values relating to the 'sections' of the audio track that I talked about earlier. Here's the picture to refresh your memory:

![](https://user-images.githubusercontent.com/141517488/258608655-d7f48d58-7d50-45c3-afbd-ca2a06d22faa.png)

The values are:

* “Intro” 
    * {minus} Duration of A section 
    * Duration of A section 
    * {minus} Duration of C section + D section
    * Total duration of whole track
    * Duration of B section
* “Loop” 
    * {minus} Duration of A section + B section
    * Duration of A section + B section
    * {minus} Duration of D section 
    * Total duration of whole track
    * Duration of C section

Values 1 and 3 on both "Intro" and "Loop" **must always** be minus values, including 0.

### Example

I calculated some values from an audio track which, following this guide, has been edited in Audacity to remove the A and D sections.

These are the times I got from the audio track -
* A section: 0
* B section: 6763
* C section: 46917
* D section: 0
* Total duration of whole track: 53680

These are the final values to input into Delphis_Main.bnk:

* "Intro"
    * -0
    * 0
    * -46917
    * 53680
    * 6763
* "Loop" 
    * -6763
    * 6763
    * -0
    * 53680
    * 46917

> **Side note:** If you are replacing "Search for the Red Gyarados", you **will** have a D section, so make sure you remember to add this time to Value 3 in both "Intro" and "Loop".


### Inputting the values 

In your Hex Editor, open Delphis_Main.bnk. Input your Track ID in the Search function using Numeric Signed Int 32. This is what it should look like in a program like ImHex:

![](https://user-images.githubusercontent.com/141517488/258636960-1d75aa57-022b-433f-aeff-da9eb2515864.png)

For looping tracks it should find at least 4 results. 

Click on the first result; the data on the left should be showing 4 highlighted sets of 4 bytes each, all the same, located close together, like so: 

![](https://user-images.githubusercontent.com/141517488/258637075-b6f70286-6051-4aa2-9161-61da8ae26653.png)

If not, move on to the next result until you see that.

These 4 bytes seem to be the Track ID. The data we’re looking for are all 8 bytes each and will have "Double" values that are not "E" numbers. 

The example picture below shows the data for Battle VS Rival (Track ID: 355833616). I’ve used colored bookmarks to show the relevant bytes around the Track IDs (in orange):


![](https://user-images.githubusercontent.com/141517488/258608647-2037621d-18e1-4cb4-adfd-85c1cca5ee8c.png)


### Finding the correct bytes for each value

Because this data varies per track it can get confusing to find, I advise color bookmarking all the bytes as belonging to “Intro” or “Loop" (see below). My example bookmarks are:



* Track ID: Orange
* “Intro”: Light Blue, Dark Blue, Light Green, Dark Green, Yellow
* “Loop”: Pink, Purple, Light Brown, Dark Brown, Red

Thankfully most of the bytes are normally clustered together only separated from the Track IDs by a set of 4 "00" bytes.

Select the first set of bytes after the top Track ID (light blue in the example) and look at the Double value. If this number is smaller than the first set after the bottom Track ID (pink in the example), then the top section of data most likely corresponds to “Intro”, and the bottom to “Loop”. **If the number is bigger, then the top section is “Loop” and the bottom one is “Intro”.**

The ones in yellow and red are a bit trickier to find, but they should almost always be 8 bytes that end in “40” or "41", around the lines containing “H . . [“ (pictured on the right on the very bottom red line, and the bottom yellow line). There may also be an identical set of bytes two lines above it. 

If there are no sets that match yellow in the top section of data, they may be in the bottom section (usually two lines above the red ones). **Again, the ones with the smaller Double value in most cases correspond to “Intro” (yellow), and the larger ones to “Loop” (red).**

Once you’ve located all the data, select each one and enter the values into the "Double" section as shown below -



* "Intro” - 
    * Light Blue: {minus} Duration of A section
    * Dark Blue: Duration of A section
    * Light Green: {minus} Duration of C section + D section
    * Dark Green: Total duration of whole track
    * Yellow: Duration of B section
* "Loop” - 
    * Pink: {minus} Duration of A section + B section
    * Purple: Duration of A section + B section
    * Light Brown: {minus} Duration of D section
    * Dark Brown: Total duration of whole track
    * Red: Duration of C section

Once you’re confident that all the data is in the right place, save a copy of the edited .bnk file and exit.

Now get your new .wem file and the newly edited .bnk file and put them both into a copy of romfs\Data\StreamingAssets\Audio\GeneratedSoundBanks\Switch.



* If you’re playing with another mod, the files will go in the relevant folder in your mod instead, replacing any files (make sure you back up the original).



### Misc Notes

The above info applies to tracks that loop. For tracks that only play once (such as the Credits music), the Search will usually only come up with 2 results. 

There will be no looping C section for these types of tracks, so I label the song as B section. The .bnk usually only needs 5 pieces of data for them  - 


* {minus} Duration of A section
* Duration of A section
* {minus} Duration of D section
* Total duration of whole track
* Duration of B section

On occasion there is more than 1 copy of the data for your Track ID in the .bnk. If you get, for example, 4 Search results for a non-looping song, or 8 results for a looping song (ignoring any results that are not a pair of Track IDs together), it means there's a duplicate. You need to enter all the data into each duplicate until you find the copy that actually plays in the game.