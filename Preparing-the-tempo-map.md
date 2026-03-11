### Basic edit
You can click and drag the beats to put them in proper places. When you do that, the beat becomes anchored, which means it won't be moved unless you move it specifically. It's denoted by a little arrow on the top of the beat line, as well as it showing the BPM. <img width="85" height="23" alt="beat anchor" src="https://github.com/user-attachments/assets/7627b7aa-cbd2-437c-8010-c2d631508014" />  
When dragging the beat, every beat between dragged one and last anchored and next anchored will also be spread evenly between anchored beats. First beat is always counted as anchored. If there is no anchored beat after the one you drag, it will use the bpm calculated for the previous beats.  
The only exception is dragging first beat, which moves the whole chart, setting an offset.  
To deanchor a beat, press `A` while hovering mouse over it. It doesn't move the beat yet, only when another beat will be moved and will change position of the deanchored one in the process.  

### Beat operation shortcuts
There are a few shortcuts that can be useful in editing tempo map (They are visible in the `Edit` menu), used when hovering mouse over a beat:  
- Add beat (`Insert`): pushes all beats after it one beat further and places a new beat in the spot right after. Moves all items on arrangements.  
- Remove beat (`Delete`): Like previous operation except pushes beats back and removes all content of the deleted beat.  
- Double BPM (`,`): doubles the BPM of the selected beat and all beats after it without moving items.  
- Halve BPM (`.`): halves the BPM of the selected beat and all beats after it without moving items. Can only be used on a first beat in a measure.  

### Other shortcuts
Other quick actions you can do:  
- Right click on the beat to open its options where you can set BPM and time signature.
<img width="252" height="172" alt="beat options" src="https://github.com/user-attachments/assets/f654e115-bea9-4273-a3eb-168d23afc798" />  

- Type numbers while hovering over a beat to set the time signature, slash changes from numerator (number of beats in a measure) to denominator (type of note each beat represents). Time signature information is partially lost when exporting to RS as it doesn't have a note denumerator values. If you use tempo instead of BPM, denumerator other than 4 will influence the tempo value accordingly.  

### Waveform graph
You can see a waveform graph in the chart area, it can help you with placing the beats. It depends on the music you chart and quality of the audio, but usually the kick drum and accents will happen on beat, causing a spike that can help you put the beat in right place. It's advised to then check with claps if the audio matches. You can also turn on RMS which will highlight places on the waveform that have high [RMS](https://en.wikipedia.org/wiki/Root_mean_square) values which usually happen on accents.  
<img width="691" height="440" alt="beats placed using waveform" src="https://github.com/user-attachments/assets/ad2ebee9-23e5-42aa-862b-af9451a955fb" />  

### Other helpful features
Claps/metronome, changing speed and using stems can be useful when estimating if the beats land in the right spots, you can find more information about them in [Sound options](https://github.com/Lordszynencja/Charter/wiki/Sound-in-Charter).

### Leading silence  
When you are done with the tempo map, you should add a leading silence to your chart. Standard requires first beat in the song to be at least 10 seconds in, with that time being silence. To quickly set it, use `Edit > Add default silence with empty bars`.  
You want to have one empty measure for the COUNT phrase, so set the number of bars added accordingly, if you put first beat at the start of the song then add just 1, but if you put the first beat after a non-guitar intro, you need to fill that with bars and then add one. You can add leading silence multiple times if you add less than enough though so don't worry.  
Before:  
<img width="602" height="435" alt="tempo map before leading silence added" src="https://github.com/user-attachments/assets/ed7a8b6d-cecb-4278-8450-cf1c436b2d9e" />

<img width="302" height="147" alt="popup for creating default silence" src="https://github.com/user-attachments/assets/ad1d27ba-b11c-441d-adcc-f69f1759ff83" />

After adding default silence and 1 empty bar (notice that the first beat is at 10 seconds and the non-silent audio now starts at second bar):  
<img width="730" height="218" alt="tempo map after leading silence added" src="https://github.com/user-attachments/assets/97bd11ba-ae5f-466f-a5a7-b198ba674e08" />

If you forget to do it, it can be done at any point in the process as it moves everything properly.

[Next step - Adding an arrangement](https://github.com/Lordszynencja/Charter/wiki/Adding-an-arrangement)