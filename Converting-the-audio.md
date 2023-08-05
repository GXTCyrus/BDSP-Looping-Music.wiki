# **Converting the audio**

Open Wwise and create a dummy project - don’t add any files or change anything, just instantly save it as a .wproj

Open RingingBloom. Set the Game to ‘None’ under ‘Mode’ at the top. Now open Wem Creator. 

Set ‘Wwise Path’ to \Wwise 2019.2.8.7432\Authoring\x64\Release\bin\WwiseCLI.exe, ‘Wwise Project Path’ to wherever you saved your dummy .wproj, and ‘Export Path’ to wherever you want the final .wem file to go. Now Import your .wav and click ‘Create Wems’.

Wait for a bit and you should see ‘*** External Source Conversion *** Process completed successfully’ in the box. Check that the .wem file was created (it should be in a new \Wems\Windows folder in your Export path).