TODO explain the program configuration

## Config
You can access this by using `File > Config` menu. Values that you might want to set on first use will be markked with an asterisk (*)

### General
You can set some basic settings for the proogram here, including:
- *Music folder - The folder that will be open to search for music when you create new project (default is your Music folder)
- *Songs folder - The folder where chart folders will be created by default (default is your Documents folder)
- *GP files folder - The folder that will be open to search for music when you create new project based on GP import (default is your Documents folder)
- Base audio format - The format in which the audio files will be stored in projects (default is wav, which has no compression and is the fastest, other options are flac which saves and loads longer but is compressed losslessly and ogg which is compresed with loss)
- Minimal space between notes - Space left between end of a note's tail and next note at minimum (except for special cases like slides, which give a minimum length of the tail of half the distance between notes)
- Minimal note length - Minimum length of a note tail
- Select notes by tails - Allows you to select notes by clicking on their tails
- Backup delay - How often a project gets backed up, in seconds (each project is backed up in the `backups` folder of its folder)

<img width="637" height="397" alt="General" src="https://github.com/user-attachments/assets/b3f737e4-7f84-4be6-930e-bf155a420c3f" />

### Audio
You can set the audio settinngs for the program here:
- Audio output - Allows you to select the output for the audio, currently the options are default system audio output or any of your ASIO devices (on Windows)
- Audio buffer size to fill - How much audio will be sent to buffer ahead of time, increase if you get audio cracking
- *Sound delay - Change to synchronize audio and video
- *Midi sound delay - Change to synchronize midi playback with audio

<img width="637" height="397" alt="Audio" src="https://github.com/user-attachments/assets/24211eae-511d-4107-9687-0235e6c74f18" />

### Instrument
You can change settings for the aarrangemments:
- Left handed - Changes if various places should show information right-handed or left-handed
- Max strings - Maximum number of strings that you want to use when charting. Remember that RS doesn't work with more than 6 strings, and DLCB throws an error if you give it a chart with more strings.
- Frets - How many frets should be allowed when charting
- Max bend value - Maximum value you can set a bend to, in half steps

<img width="637" height="397" alt="Instrument" src="https://github.com/user-attachments/assets/f476251c-4c01-4fb8-8155-3d3bf1d1dd81" />

### Display
You can change various settings of how the program shows thiings:
- Marker position - Position on screen of the marker that marks current time
- Invert strings - Use if you want the strings to be inverted, with low E on top and high e on the bottom
- Invert strings in preview - Use if you want strings to be inverted in the 3D view
- Show tempo instead of BPM - Changes the logic of showing tempo on beats to counting quarter notes per second instead of beats per second
- Show chord ids - Changes if chord ids are shown on the chart
- Show grid - Shows/hides grid
- FPS - Frame rate that the program will target, program tries to get refresh rate of main screen on first start for default value, or 60

<img width="637" height="397" alt="Display" src="https://github.com/user-attachments/assets/4573680c-d680-402d-9ef6-a87ed1657814" />

## Shortcut config
Used to change the shortcuts for various actions, with buttons to use defaults, defaults from EoF and reset to currently used.

<img width="422" height="635" alt="Shortcut config" src="https://github.com/user-attachments/assets/f43385f7-2ba2-4e4c-8a66-05648783d482" />

## Graphic options
Various settings that influence sizing and look of the program.

### Theme
Options for the 2D chart editor:
- Theme - Main theme of the graphics, only Modern supports all features, others are mostly historic
- Note height/width - Changes size of the notes, influences a few dependent things like 2D editor size
- Events/Tone/FHP info/Chord/Hand shapes/Timing height - Changes heights of the various parts of the 2D editor
- Preview scroll speed - Value that mimics scroll speed from the charts

<img width="372" height="297" alt="Theme" src="https://github.com/user-attachments/assets/319cfcfe-9735-4060-9134-a37db1d76478" />

### Textures
Allows to set the texture set used for 3D view:
- Inlay - Inlay used for fretboard
- Texture pack - textures for notes and techs

<img width="372" height="297" alt="Textures" src="https://github.com/user-attachments/assets/6bab5b27-6c92-44fa-8188-87c6260d8f40" />

### Chart map
Allows the change of chart map height multiplier.

<img width="372" height="297" alt="Chart map" src="https://github.com/user-attachments/assets/1aff8743-4e87-4682-a5c4-1fec413a65b4" />

## Color options
Allows to change the colors of the program, needs a restart for some values.

<img width="387" height="547" alt="Color options" src="https://github.com/user-attachments/assets/9c55fe2e-9b02-4d99-9730-90e05070679c" />