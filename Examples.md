# This repo also includes a skin which can be used as an example, it can be found [here](https://github.com/tjhrulz/GPMDP-Plugin/tree/GPMDP/GPMDPSkin)
**Note any bold in the code is a comment and not code**  

## Bangs
#### Note replace AnyGPMDPPluginMeasure these bangs with any of the the measures in your rainmeter skin that are a GPMDPPlugin measure
### Go to beginning of current song/go to previous song
[!CommandMeasure AnyGPMDPPluginMeasure "Previous"]  
### Toggle playing and pausing
[!CommandMeasure AnyGPMDPPluginMeasure "PlayPause"]  
### Go to next song
[!CommandMeasure AnyGPMDPPluginMeasure "Next"]  
### Toggle repeat order is No repeat -> Repeat all -> Repeat one
[!CommandMeasure AnyGPMDPPluginMeasure "Repeat"]  
### Toggle shuffle
[!CommandMeasure AnyGPMDPPluginMeasure "Shuffle"]  
### Toggle thumbs up
[!CommandMeasure AnyGPMDPPluginMeasure "ToggleThumbsUp"] 
### Toggle thumbs down
[!CommandMeasure AnyGPMDPPluginMeasure "ToggleThumbsDown"] 
### Set the rating to a specific state, 1 is up, 0 is no rating, -1 is thumbs down
[!CommandMeasure AnyGPMDPPluginMeasure "SetRating -1"] 
### Set the song to a specific time (in percent)
[!CommandMeasure AnyGPMDPPluginMeasure "SetPosition 50"]  
### Set the song to a relative time (in percent)
[!CommandMeasure AnyGPMDPPluginMeasure "SetPosition +5"] 
### Set volume to a specific percent
[!CommandMeasure AnyGPMDPPluginMeasure "SetVolume 50"]  
### Set volume to a relative percent
[!CommandMeasure AnyGPMDPPluginMeasure "SetVolume -5"]  
### Open GPMDP
[!CommandMeasure AnyGPMDPPluginMeasure "OpenPlayer"]  
### Close GPMDP
[!CommandMeasure AnyGPMDPPluginMeasure "ClosePlayer"]  
### Toggle GPMDP
[!CommandMeasure AnyGPMDPPluginMeasure "TogglePlayer"]  
  

## Measures
### Example of how to get the title of the current song, if GPMDP has no song selected or it is closed it will be a blank string.  
[MeasureTitle]  
Measure=Plugin  
Plugin=GPMDPPlugin  
PlayerInfo=Title  
UpdateDivider = 10  
Substitute="":"N/A"  
  
### Example of how to get the artist of the current song, if GPMDP has no song selected or it is closed it will be a blank string.  
[MeasureArtist]  
Measure=Plugin  
Plugin=GPMDPPlugin  
PlayerInfo=Artist  
UpdateDivider = 10  
Substitute="":"N/A"  
  
### Example of how to get the album of the current song, if GPMDP has no song selected or it is closed it will be a blank string.  
[MeasureAlbum]  
Measure=Plugin  
Plugin=GPMDPPlugin  
PlayerInfo=Album  
UpdateDivider = 10  
Substitute="":"N/A"  
  
### Example of how to get the album art of the current song, if GPMDP has no song selected or it is closed it will be a blank string.  
**Note: You should not put and onChange event on this measure as it will change twice for each song instead use** CoverWebAddress  
[MeasureAlbumArt]  
Measure=Plugin  
Plugin=GPMDPPlugin  
PlayerInfo=Cover
**#This will be displayed when the album art is downloading, in this example I have downloaded from GPM the placeholder image but it could be any image**
DefaultPath=#@#Images\nocover.png
**#This is where the album art will be downloaded to, note if the album does not have album art set it will still download the GPM placeholder album art to here**
CoverPath=#@#Images\cover.png  
UpdateDivider = 10  
  
### This gets how far into the song you are formated in MM:SS  
**In the future I will add support to define padded zeros or not**  
[MeasurePosition]  
Measure=Plugin  
Plugin=GPMDPPlugin  
PlayerInfo=Position  
UpdateDivider = 10  
Substitute="":"N/A"  
  
### This gets how long the song is formated in MM:SS  
**In the future I will add support to define padded zeros or not**  
[MeasureDuration]  
Measure=Plugin  
Plugin=GPMDPPlugin  
PlayerInfo=Duration  
UpdateDivider = 10  
Substitute="":"N/A"  
  
### This is what percent of the way through the song you are, it is a double  
#### In the future I will add support to define how many decimals you would like  
**MaxValue=100** 
[MeasureProgress]  
Measure=Plugin  
Plugin=GPMDPPlugin  
PlayerInfo=Progress  
UpdateDivider = 1  
Substitute="":"N/A"  
OnChangeAction=[!SetOptionGroup PositionCircle DynamicVariables 0]  
  
### This is what percent the volume is, it is an integer  
**MaxValue=100**  
[MeasureVolume]  
Measure=Plugin  
Plugin=GPMDPPlugin  
PlayerInfo=Volume  
UpdateDivider = 2  
Substitute="":"N/A"  
OnChangeAction=[!SetOptionGroup VolumeCircle DynamicVariables 0]  
  
### This gets the status of the websocket that connects this plugin to GPMDP  
**-1 is the plugin just got initialized, it will become on of the other values in a moment**  
**0 is the websocket closed, (GPMDP's websocket API is not enabled or GPMDP is closed**)  
**1 is the websocket it open but commands like play and pause wont work, note the plugin will be in this state for a split second while the websocket remote is still authenticating**   
**2 is the websocket is open and has remote access, so things like play pause and skip will work**  
[MeasureGPMDPConnectionStatus]  
Measure=Plugin  
Plugin=GPMDPPlugin  
PlayerInfo=Status  
UpdateDivider = 10  
Substitute="":"N/A"  
DynamicVariables=1  
IfCondition=MeasureGPMDPConnectionStatus = 0 && #SeenGPMDPOpen# = 0  
IfTrueAction=[!ShowMeter GPMDPAttenention]  
IfCondition2=MeasureGPMDPConnectionStatus = 0 && #SeenGPMDPOpen# = 1  
IfTrueAction2=[!ShowMeter GPMDPLauncher]  
IfCondition3=MeasureGPMDPConnectionStatus = 1  
IfTrueAction3=[!ActivateConfig "#ROOTCONFIG#\auth"][!HideMeter GPMDPLauncher]  
IfCondition4=MeasureGPMDPConnectionStatus = 2  
IfTrueAction4=[!SetVariable SeenGPMDPOpen 1][!DeactivateConfig "#ROOTCONFIG#\auth"][!HideMeter GPMDPAttenention][!HideMeter GPMDPLauncher]  
  
### The play state of the player  
**0 is no song is selected**  
**1 is playing**  
**2 is paused**  
[MeasurePlayPause]  
Measure=Plugin  
Plugin=GPMDPPlugin  
PlayerInfo=State  
**#Example of setting the measure to an image**  
Substitute="0":"#@#Images\playCircle.png","1":"#@#Images\pauseCircle.png","2":"#@#Images\playCircle.png"  
UpdateDivider = 2  
  
### The repeat state of the player  
**0 repeat is off**  
**1 repeat is on repeat only one song**  
**2 repeat all songs**  
[MeasureRepeat]  
Measure=Plugin  
Plugin=GPMDPPlugin  
PlayerInfo=Repeat  
**#An example of how to change and color the icon based on the repeat state, note it sets the ImageTint to the literal MeasureThemeColor**  
IfCondition=MeasureRepeat = 0  
IfTrueAction=[!SetOption MeterRepeat ImageTint "#*ItemColor*#"][!SetOption MeterRepeat ImageName "#@#Images\repeat.png"]  
IfCondition2=MeasureRepeat = 1  
IfTrueAction2=[!SetOption MeterRepeat ImageTint "[*MeasureThemeColor*]"][!SetOption MeterRepeat ImageName "#@#Images\repeatOne.png"]  
IfCondition3=MeasureRepeat = 2  
IfTrueAction3=[!SetOption MeterRepeat ImageTint "[*MeasureThemeColor*]"][!SetOption MeterRepeat ImageName "#@#Images\repeat.png"]  
UpdateDivider = 2  
Group=DynamicColors  
  
### The shuffle state of the player  
**0 shuffle is off**  
**1 shuffle is on**  
[MeasureShuffle]  
Measure=Plugin  
Plugin=GPMDPPlugin  
PlayerInfo=Shuffle  
#An example of how to color the shuffle icon based on the shuffle state, note it sets the ImageTint to the literal MeasureThemeColor  
IfCondition=MeasureShuffle = 0  
IfTrueAction=[!SetOption MeterShuffle ImageTint "#*ItemColor*#"]  
IfCondition2=MeasureShuffle = 1  
IfTrueAction2=[!SetOption MeterShuffle ImageTint "[*MeasureThemeColor*]"]  
UpdateDivider = 2  
Group=DynamicColors  
  
### The rating of the current song  
**-1 is thumbs down**  
**0 is no rating**  
**1 is thumbs up**  
[MeasureRating]  
Measure=Plugin  
Plugin=GPMDPPlugin  
PlayerInfo=Rating  
**#An example of how to color two rating icons based on the rating**  
IfCondition=MeasureRating = -1  
IfTrueAction=[!SetOption MeterThumbsUp ImageTint "#*ItemColor*#"][!SetOption MeterThumbsDown ImageTint "[*MeasureThemeColor*]"]  
IfCondition2=MeasureRating = 0  
IfTrueAction2=[!SetOption MeterThumbsUp ImageTint "#*ItemColor*#"][!SetOption MeterThumbsDown ImageTint "#*ItemColor*#"]  
IfCondition3=MeasureRating = 1  
IfTrueAction3=[!SetOption MeterThumbsUp ImageTint "[*MeasureThemeColor*]"][!SetOption MeterThumbsDown ImageTint "#*ItemColor*#"]  
UpdateDivider = 2  
Group=DynamicColors  
  
### Get if GPMDP is using a light or dark theme  
**0 is light/no theme**  
**1 is dark theme**  
[MeasureThemeType]  
Measure=Plugin  
Plugin=GPMDPPlugin  
PlayerInfo=ThemeType  
UpdateDivider = 2  
**A quick example of updating variables to reflect the color state of GPMDP**  
IfCondition=MeasureThemeType = 0  
IfTrueAction=[!SetVariable BGColor 255,255,255][!SetVariable ItemColor 34,35,38][!SetOptionGroup DynamicColors DynamicVariables 0]  
IfCondition2=MeasureThemeType = 1  
IfTrueAction2=[!SetVariable BGColor 34,35,38][!SetVariable ItemColor 255,255,255][!SetOptionGroup DynamicColors DynamicVariables 0]  
  
### And RGB value from GPMDP of what color it is using, this is safe to use as an RGB value in rainmeter  
**Unfortunately if you are using a custom color GPMDP does not send it, if you would like that added please ask them to.**  
[MeasureThemeColor]  
Measure=Plugin  
Plugin=GPMDPPlugin  
PlayerInfo=ThemeColor    
UpdateDivider = 2