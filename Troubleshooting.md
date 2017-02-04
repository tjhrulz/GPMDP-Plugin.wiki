Q: The controls are not working but everything else is.  
A: In order to use the controls the plugin needs a special code from GPMDP. If you skin did not include an authentication skin then please download the one found under the releases tab. You should only need to enter the code once, after that a permanent code is granted and stored in your rainmeter.data file. Note if you are not getting any info entering the code will not help.  
  
Q: Nothing is working, neither the controls nor am I getting any info from GPMDP  
A: Take a look at the [Setting up GPMDP](https://github.com/tjhrulz/GPMDP-Plugin/wiki/Setting-up-GPMDP) page on the wiki for how to enable support for the plugin. If it still is not working check to make sure that GPMDP is allowed through your firewall and check your rainmeter log to see what it say.
  
Q: Do I need to keep any of the skins included in the installer open?  
A: No this is a legit rainmeter plugin, not a lua script. It functions similar to the NowPlaying and Spotify plugins. In fact it should be pretty easy to and feel free to modify any skins that use them those plugins to use this one.  

Q: I am a skin author am I allowed to include the .dll files in my skin?  
A: Sure, look under the releases tab and you will find the latest x86-32 and x86-64 release. Remember you will need to rename them to them same name before you include them in your installer. I also recommend including the authentication skin or making your own if you are going to be redistributing the .dll files. Also you can monitor for if status = 1 and if it is have it automatically open, and automatically close when status = 2.  