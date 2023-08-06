### Getting the values from Loop Calculator

Open RingingBloom’s Loop Calculator and enter the 3 millisecond times you collected earlier in the left boxes, e.g:

![](https://user-images.githubusercontent.com/141517488/258636407-601097c8-977c-40d2-a3a4-219a83eb9fbc.png)

If you followed the guide, “Intro Start” should be 0. Do not change any of the settings or other values on the right boxes.

Click ‘Calculate’ and you should now see some numbers in the output box, e.g:

![](https://user-images.githubusercontent.com/141517488/258636410-be12c9a9-9e56-4775-9717-416d6d1abeb1.png)

Copy-paste these contents somewhere. If you followed the guide, some numbers will simply be “0” - this is OK, this is because we cut off the beginning and end of the track to simplify the data.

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

The ones in yellow and red are a bit trickier to find, but they should almost always be 8 bytes that end in “40”, around the lines containing “H . . [“ (pictured on the right on the very bottom red line, and the bottom yellow line). There may also be an identical set of bytes two lines above it. 

If there are no sets that match yellow in the top section of data, they may be in the bottom section (usually two lines above the red ones). **Again, the ones with the smaller Double value in most cases correspond to “Intro” (yellow), and the larger ones to “Loop” (red).**

Once you’ve located all the data, select each one and enter the values from RingingBloom Loop Calculator into the "Double" section as shown below -



* "Intro” - 
    * Light Blue: {minus} Value 1 
    * Dark Blue: Value 2
    * Light Green: {minus} Value 3 
    * Dark Green: Value 4
    * Yellow: Value 5
* "Loop” - 
    * Pink: {minus} Value 1 
    * Purple: Value 2
    * Light Brown: {minus} Value 3 
    * Dark Brown: Value 4
    * Red: Value 5

Once you’re confident that all the data is in the right place, save a copy of the edited .bnk file and exit.

Now get your new .wem file and the newly edited .bnk file and put them both into a copy of romfs\Data\StreamingAssets\Audio\GeneratedSoundBanks\Switch.



* If you’re playing with another mod, the files will go in the relevant folder in your mod instead, replacing any files (make sure you back up the original).


### Alternative (if you get incorrect looping)

RingingBloom’s Loop Calculator on occasion gets the numbers slightly off, so an alternative is to manually calculate all the required values. It helps to visualize your audio track as split into 4 parts like so:


![](https://user-images.githubusercontent.com/141517488/258608655-d7f48d58-7d50-45c3-afbd-ca2a06d22faa.png)


* A section – silent audio before B section starts (if you followed the guide and cut off this section, this value will always be 0)
* B section – the “Intro” section of the track that only plays once
* C section – the “Loop” section that will play indefinitely once the B section ends
* D section - remaining audio after C section ends (if you followed the guide and cut off this section, this value will always be 0, unless you’re replacing “Search for the Red Gyarados”)

The data you’ll need to enter into each set of bytes is as follows (in milliseconds only):



* “Intro” -
    * Light Blue: {minus} Duration of A section (if any)
    * Dark Blue: Duration of A section (if any)
    * Light Green: {minus} Duration of C section + D section (if any) 
    * Dark Green: Total duration of the whole track
    * Yellow: Duration of B section
* “Loop” -
    * Pink: {minus} Duration of A section (if any) + B section
    * Purple: Duration of A section (if any) + B section
    * Light Brown: {minus} Duration of D section (if any)
    * Dark Brown: Total duration of the whole track
    * Red: Duration of C section


### Misc Notes

The above info applies to tracks that loop. For tracks that only play once (such as the Credits music), the Search will usually only come up with 2 results. 

RingingBloom’s Loop Calculator won’t work so you will have to use the alternative method.

There will be no looping C section for these types of tracks, so I label the song as B section. The .bnk usually only needs 5 pieces of data for them  - 



* {minus} Duration of A section (if any)
* Duration of A section (if any)
* {minus} Duration of D section (if any) 
* Total duration of whole track
* Duration of B section

On occasion there is more than 1 copy of the data for your Track ID in the .bnk. If you get, for example, 4 Search results for a non-looping song, or 8 results for a looping song (ignoring any results that are not a pair of Track IDs together), it means there's a duplicate. You need to enter all the data into each duplicate until you find the copy that actually plays in the game.