Open Wwise and create a dummy project - don’t add any files or change anything, just instantly save it as a .wproj

Open RingingBloom. Set the Game to ‘None’ under ‘Mode’ at the top

![](https://user-images.githubusercontent.com/141517488/258635990-0333d47b-eb82-4aa8-bae3-87a6d87ba985.png) 

Now open Wem Creator. 

Set ‘Wwise Path’ to \Wwise 2019.2.8.7432\Authoring\x64\Release\bin\WwiseCLI.exe, ‘Wwise Project Path’ to wherever you saved your dummy .wproj, and ‘Export Path’ to wherever you want the final .wem file to go. 

Now Import your .wav and click ‘Create Wems’.

Wait for a bit and you should see some text appear in the output box. Scroll down and you should see this:

![](https://user-images.githubusercontent.com/141517488/258635992-375f1a92-6632-4268-9e86-4d999c7cd95e.png) 

This means the .wem file was created. It should now be in a new \Wems\Windows folder in your Export path.