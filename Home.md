# Welcome to the WindowsOTK-Steam-Deck guide!

A big problem I had when using Windows on the steam deck was the steamOS on-screen-keyboard (OSK) as Steam does not allow you to change guide button chord config (It allows you to change but it doesn't save)

After trying to find a work around I found no answers and decided to make a guide myself to show you how to do it.

This tutorial will teach you how to change the on-screen-keyboard brought up by pressing the "steam" + "x" buttons

## Creating the Chord Config

### Step 1
First I would recommend changing your OSK to the touch keyboard, you can find a quick guide over at [baldsealion's Steamdeck Ultimate Windows11 Guide](https://github.com/baldsealion/Steamdeck-Ultimate-Windows11-Guide/wiki/1.2-Windows-OS-Tweaks#replace-on-screen-keyboard-with-touch-keyboard)

### Step 2
Next you want to make a controller config for a steam game, this will replace the guide button chord config, if you want a base config to use, [here you go](https://github.com/prey-io/WindowsOTK-Steam-Deck/archive/refs/heads/main.zip)

### Step 3
Apply this config to a game so you can edit, an easy way of doing this is adding Notepad as a non-steam game, then clicking "Controller Layout" and changing any command on it, this should then create a file in the steam directory that we can use later

### Step 4
Type "Steam" in Windows Search, Right Click and "Open File Location" this should bring you to a Shortcut for steam in Start Menu folder, Right click this shortcut and again click "Open File Location" From here we want to click into "steamapps" -> "common" -> "Steam Controller Configs" then open the folder with your profile id -> "config" you should then find a folder named "notepad" open this folder and replace "controller_neptune.vdf" with the base config i have provided above.

### Step 5
Open up steam and click