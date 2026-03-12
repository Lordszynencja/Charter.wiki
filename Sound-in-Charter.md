## Timed sound effects  
You can use buttons on the toolbar or shortcuts F2, F3 and F4 to turn on/off midi, claps and metronome  
<img width="239" height="34" alt="Sound effects" src="https://github.com/user-attachments/assets/1d33c871-3328-427a-9207-f82fc7a364cd" />  

### Midi  
On a guitar arrangement, you can turn on midi playback to have the notes be played along the music using midi.  
The midi instrument changes depending on tone and type of note played:  
- mute: uses `Muted Gt.` midi instrument  
- harmonic: uses `Gt.Harmonics` midi instrument  
- distortion: uses `DistortionGt` midi instrument if current tone contains `distortion` in the name  
- overdrive: uses `Overdrive Gt.` midi instrument if current tone contains `overdrive` in the name  
- clean: default, uses `Clean Gt.` midi instrument  

If any of the instruments is not available, first midi instrument is used.  
### Claps  
You can turn on claps to have them make a sound every time marker encounters an item in current edit mode, that is:  
- Tempo map: beat (same as metronome, but with different sound)  
- Showlights: showlight change  
- Vocals: vocal note  
- Guitar: any guitar note  
### Metronome  
You can turn on metronome to have it make a sound every time the marker reaches a beat.  

## Stems  
Stems can be added using `File > Add audio stem`. After adding, stem can be selected to be played instead of main audio.  
To see the list of stems, right click on the volume bar or use `Music > Audio stem settings` menu. In the menu stems can be selected, have offset changed or be removed from project. Stems also remember the volume they were played at. Currently one stem can be played at a time.  
<img width="457" height="147" alt="Stem settings" src="https://github.com/user-attachments/assets/52fa4641-d330-467c-b073-8f7c81fa4618" />  

## Volume  
You can change the volume of effects (midi, claps, metronome) and audio played using the bars on the toolbar.  
<img width="194" height="31" alt="Volume bars" src="https://github.com/user-attachments/assets/056f40d9-2e0d-469c-ad5e-fab1aec12d89" />  

## Audio speed  
You can change the speed of the playback using the input on toolbar or with shortcuts `+` and `-` (they change speed by 5% by default, with change of 1% when holding `control` or 25% when holding `shift`). [Rubberband library](https://github.com/breakfastquay/rubberband) is used to stretch the sound properly.  
<img width="122" height="26" alt="obraz" src="https://github.com/user-attachments/assets/1c0b5db7-885d-4980-b73c-23dac759366e" />  

## Filters  
You can apply Low, Band and High pass filters to the playing audio using buttons on the toolbar.  
<img width="139" height="36" alt="obraz" src="https://github.com/user-attachments/assets/78117a39-137d-4f2d-8164-5daabacb3f11" />  
You can right click on the specific filter to change its settings.  
<img width="302" height="222" alt="obraz" src="https://github.com/user-attachments/assets/0db6293d-88b2-42f0-8821-ccfc49a11ff8" />

## Repeater
You can set a repeater to repeat a section of the song. If both start and end point are set, when playback reaches the end, it will jump to the start of the repeated fragment.  
Fragment will also repeat in the preview.  
Marks of repeater set up:  
<img width="573" height="55" alt="obraz" src="https://github.com/user-attachments/assets/709be3b1-03c9-461a-9498-f3a87c8a44df" />
