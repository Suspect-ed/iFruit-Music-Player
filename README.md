# **You need these before running it:**

Windows 10 or 11.
VODKA, set up and able to run your game. It's best to launch the game once first.
Your GTA VI game folder, the one containing audio.rpf.
An internet connection for the downloads.
Several GB of free disk space. The exact amount depends on how many songs are copied.
Winget, only if you don't already have ffmpeg. It normally comes with Windows as "App Installer".

## **It installs or downloads these automatically**

ffmpeg (with ffprobe), if it's missing. This converts the songs.
ViceHook 0.30.0, the script loader that runs the app. Its package may also add other parts, such as its mod menu.
vicerpf, which reads the songs from your game. A copy is kept in %LOCALAPPDATA%\iFruitPlayer.
vicerpf_mods.dll, the file loader needed for the custom icon.
A public list of file names, so vicerpf can identify the songs.

# **To install: **

Make sure you have closed the game, double-click the file (not as administrator), type Y, and pick your game folder when asked. If Windows shows a blue warning, that's because it's an unsigned downloaded script.

It installs ffmpeg if needed, downloads ViceHook, installs the app, copies the radio songs and sets the icon. Allow several GB of free space.
After this you can open your game, get in any car and turn of the radio. Then select a station and song and it should play the selected song.
