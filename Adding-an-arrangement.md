Now comes the most important part, putting the notes in the song.

## Creating arrangement
First, you need to make an arrangement. To do that, use `Arrangement > New Arrangement...` menu item.  
You will see the new arrangement settings:  
<img width="402" height="322" alt="obraz" src="https://github.com/user-attachments/assets/5682a326-0749-4b77-bcc4-f3161dc41dea" />

Visible options are:
- Arrangement type and subtype: decides how the path will be visible in the game
- Starting tone: name of the tone that the song starts on
- Tuning pitch: For songs not in A=440Hz you want to change this value, though you can also use special tools to transpose the song into standard pitch
- Tuning: tuning required on the instrument
- Strings: number of strings that the instrument needs to play this arrangement (Rocksmith doesn't support more than 6 strings)
- Capo: Which fret should the capo be on (leave at 0 for no capo)
- Tuning values: For custom tunings, you can use the values to change the tuning, the number represents distance in half steps from E standard on given string

If you make a 5-strings bass arrangement, you need to set the type to one of the normal types, and set the tuning pitch to 220 (one octave lower)

***
<details>
  <summary><h2>Editor parts</h2></summary>

Editing the arrangement mostly consists of putting notes and related info on it.  
Let's first look at what parts of the editor are important here.

### 2D fretboard
The central part of the screen is taken by the 2D fretboard, where you can place, move and remove notes and other items.


On the left side you can see labels of section, phrase, tone and FHP that are active on the left edge of the screen.  
You can click on section, phrase and tone to quickly jump to them.  
Just below, on the left edge, you can also see the sound that open strings make, as a reminder.


On the right edge of the screen there are similar labels for next section, phrase and tone change, also clickable.


In the middle you can see all the current items. From the top, you can see:
- sections (vertical lines with label on top)
- phrases (like sections)
- events (like sections)
- tone changes (like sections)
- FHPs (vertical lines with number representing the starting fret, and also the ending fret if the width is different than 4 frets)
- notes (round heads with number representing the fret, and tail for sustain, they might have different shapes or markings to represent techniques)
- hand shapes (rectangles below the note area)
- time scale

### Chart map
<img width="960" height="15" alt="obraz" src="https://github.com/user-attachments/assets/c8e4ae98-a0d2-4f98-be37-8509a910e942" />

Just below the 2D fretboard there is a chart map that you can use to move around the chart quickly. The area you can currently see is highlighted.

### Quick edit
This tab changes content depending on what you have selected. You can edit anything that you select using it. Details will be described in corresponding arrangement parts placement description.

### Chord templates
List of chord templates used in a song, can be used to quickly change a template in the whole song, for example to give it name or fingering.

### Errors
Contains list of errors that the validation finds. You can see the position of the error and its description.  
You can double click on the items to go to the place where the error occurs.

### 3D preview
You can use the preview to see how the chart will look like in the game or play along to test if the chart feels right.
</details>

***
<details>
  <summary><h2>Parts of arrangement and how to place them</h2></summary>

  <details>
<summary><h3>Sections, phrases and events</h3></summary>

> To place sections, phrases or events, right click in the area where they appear above the notes. You will see a menu with options that let you set various values:
> - Section: Section you want to place here, can be left empty
> - Phrase name: name of the phrase you want to put, cannot be empty if there is a section set
> - Level: maximum difficulty of this phrase
> - Solo: mark the phrase as solo phrase
> - Add/Remove event: edit the list of events
> <img width="402" height="297" alt="obraz" src="https://github.com/user-attachments/assets/c352e64a-ff12-4958-8471-d51cd147b5cf" />
>
> When you save it, the position gets added with specified values.  
> You can move the values around by clicking and dragging.  
> Quick edit tab shows the same information as the popup for selected sections, phrases and events.
  </details>

  <details>
<summary><h3>Tone changes</h3></summary>

> Like sections, right click in the area where they appear above the notes to place them. You will see an autocomplete input that lets you set the name of the tone label to be changed to at this position.  
> <img width="402" height="137" alt="obraz" src="https://github.com/user-attachments/assets/9400f598-d165-4fdf-8e4c-78641f95bac4" />
>
> When you save it, the position gets added with the specified value.  
> You can move the values around by clicking and dragging.  
> Quick edit tab shows input with tone name for selected tone changes.
  </details>

  <details>
<summary><h3>FHP</h3></summary>

> Like above, right click in the area where they appear above the notes to place them. You can set the fret on which the FHP starts (usually the fret where your index finger will rest), and width (needs to be bigger than 4 for stretches or taps).  
> <img width="252" height="122" alt="obraz" src="https://github.com/user-attachments/assets/86e762b4-1ca6-4acc-8503-8272df3b7c28" />
>
> When you save it, the position gets added with the specified values.  
> You can move the values around by clicking and dragging.  
> You can quickly edit the fret of the FHP by selecting it and typing the new value.  
> You can also change the top fret by pressing `/` (slash) and then typing it.
> Quick edit tab shows the same inputs as the popup.
  </details>

  <details>
<summary><h3>Notes</h3></summary>

> Notes have a few more ways of editing than other things.  
> Basic adding and removing of notes is done by right clicking in the desired spot. You can also click and drag to add/remove a string of notes.  
> When selected, you can change the frets of the notes by typing a new fret. This also moves the chords.  
> You can also change the slide of the note by pressing `/` (slash) and then typing the destination fret.
> 
> Using a scroll wheel you can change the length of the note tail, which is sustain.
> 
> Using up and down arrow, together with some modifier keys, can move the notes to other strings or increase/decrease their frets. List of available operations is in the `Guitar` menu.
>
> You can move the notes around by clicking and dragging.
>
> There are shortcuts for setting different techniques on the selected notes, list is in the `Guitar > Note status operations` menu.
>
> Quick edit tab for notes is a bit more robust than for other things, consisting of multiple parts:
> - Note flags
>> List of different values you can set for the notes.
>> <img width="320" height="393" alt="obraz" src="https://github.com/user-attachments/assets/f9b52222-2660-4276-b98e-ca11135816e8" />
>> 
>> Values specific to charting:
>> - Link next: flag used to set the note to have tail extending until next note and joining with it.
>> - Split: only for chords, it will prevent the chord box from being placed and instead places the chord as only a set of notes.
>> - No notes: only for chords, flag forces the notes to not show even if the chord is appearing first time in the hand shape or is different than the hand shape.
>> - Ignore: Makes the RS engine skip the note when checking for accuracy.
>> - Pass other notes: Lets you extend the tail of the note past other notes.
> - Chord template editor
>> Allows you to change the name and the shape of the chord. To the right of it is selection of specific strings for editing (if you want to, for example, set slide or some status on a specific note in a chord).  
>> <img width="707" height="360" alt="obraz" src="https://github.com/user-attachments/assets/f3ae6183-7319-49b6-933a-b59e187b20f3" />
>>
>> You can change name by typing it or clicking a button to have some suggestions to pick from.  
>> If you want to reuse previous chord template, you can type the name or frets of it to get a list you can pick from.  
>> You can change the shape by clicking on the visible frets.  
>> Pressing 1, 2, 3, 4 or T while hovering over a string let's you set the finger for that string.
> - Bend editor
>> Lets you set the bend for the note.  
>> <img width="469" height="148" alt="obraz" src="https://github.com/user-attachments/assets/3f87e978-b10b-4acc-b080-d7925b81631e" />
>>
>> You place bends with left click and remove them with right click.  
>> For chords, you can pick a string to place bends on.
  </details>

  <details>
<summary><h3>Hand shapes</h3></summary>

> You can press right click to place a hand shape, and they are also added automatically under chords when you save.  
> You can move the values around by clicking and dragging.  
> You can edit the name and shape of the hand shape just like in chord template editor for notes.  
> If you make changes to the hand shape, you can use the `Set template on chords` button to use the same template for all chords that it spans.
> You can set the hand shape as arpeggio, and if you also select the `in RS` option, it will be exported as arpeggio to RS XML, but that's discouraged, instead arpeggios should be marked with normal hand shapes.
  </details>
</details>

That's how you can edit the arrangement, for details on how to properly set different techniques, visit [Styling guide](https://github.com/Lordszynencja/Charter/wiki/Styling-guide).

[Next step - Validating and fixing issues](https://github.com/Lordszynencja/Charter/wiki/Validating-and-fixing-issues)