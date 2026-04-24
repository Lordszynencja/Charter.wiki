<details>
  <summary><h2>Accents</h2></summary>

> Accents are sounds that are played in a way that makes them stand out, for example by picking the strings harder. They are usually tied to the rhythm. Sometimes, instead of accenting main notes, the remaining notes are muted.  
> In the game, accents are shown as highlight around the note head for single notes or a highlighted top of the chord box for chords.
>
> ## Examples
> ### Accents on single notes:  
> <img width="578" height="78" alt="accents on single notes 2D" src="https://github.com/user-attachments/assets/5f163533-3151-4738-8cd5-437a7c442409" /><br/>
> <img width="226" height="323" alt="accents on single notes 3D" src="https://github.com/user-attachments/assets/85072740-01bc-452f-b9e6-94e15ba1afcd" />
> 
> ### Accents on chords:  
> <img width="470" height="282" alt="accents on chords 2D" src="https://github.com/user-attachments/assets/c431c1c1-0451-4b61-8d2e-f9ba4f7f0097" /><br/>
> <img width="328" height="281" alt="accents on chords 3D" src="https://github.com/user-attachments/assets/18ae5414-d14d-4869-a7f0-9ef262f184fa" />
>
> ### Accents at the end of fast strumming (power metal style), mostly used for better visibility of the chords:  
> <img width="436" height="282" alt="power metal accents 2D" src="https://github.com/user-attachments/assets/6d684296-837e-4376-8a21-d3df527e81a2" /><br/>
> <img width="347" height="332" alt="power metal accents 3D" src="https://github.com/user-attachments/assets/965b6f04-c9e4-4848-9741-8ecccac7d24f" />
>
> ### Staccato (sharply cut sounds, notice short hand shapes):  
> <img width="433" height="286" alt="staccato 2D" src="https://github.com/user-attachments/assets/a08d0092-cdf7-4770-a366-85ef77853bda" /><br/>
> <img width="308" height="305" alt="staccato 3D" src="https://github.com/user-attachments/assets/f47652df-0b16-4d84-8912-e8fa9f10dcd0" />
</details>

<details>
  <summary><h2>Arpeggio</h2></summary>

> Arpeggios are sounds played together but strummed one after another, like plucking each string separately while holding a chord.  
> They should be shown as hand shape under normal notes.
>
> ## Examples
> ### Basic arpeggio:  
> <img width="921" height="280" alt="arpeggio 2D" src="https://github.com/user-attachments/assets/d8a10ded-6c9b-485f-8f8b-664832fbb63b" /><br/>
> <img width="316" height="335" alt="arpeggio 3D" src="https://github.com/user-attachments/assets/3bb66c35-2c5e-4e80-a452-e37c7bebf76c" />
</details>

<details>
  <summary><h2>Bends</h2></summary>

> Bends require the player to move the string up or down to increase its tension. In the game it's shown by the tail of the note moving up or down. The change of height determines the strength of the bend.  
> There can also be a prebend, which means that when picking the string, it's already bent.  
> In the editor, the value of the bend is number of full steps it bends by (for example 0.5 is a half step bend).  
>
> ## Examples
> ### Basic bend:  
> <img width="165" height="64" alt="basic bend 2D" src="https://github.com/user-attachments/assets/7376d198-96af-43fe-a8ae-085448f04d2f" /><br/>
> <img width="247" height="256" alt="basic bend 3D" src="https://github.com/user-attachments/assets/563ac3a6-9167-4437-8d87-a8b7f964b680" />
>
> ### Chord with bend on one note:  
> <img width="152" height="272" alt="chord bend 2D" src="https://github.com/user-attachments/assets/857543be-805c-4edd-98b0-3bc279cc065d" /><br/>
> <img width="315" height="259" alt="chord bend 3D" src="https://github.com/user-attachments/assets/f905b3f3-40c8-4423-877d-5b478cd92e2d" />
>
> ### Prebend:  
> <img width="175" height="65" alt="prebend 2D" src="https://github.com/user-attachments/assets/6ad9fbcd-6af5-406a-920f-33767cf674af" /><br/>
> <img width="275" height="252" alt="prebend 3D" src="https://github.com/user-attachments/assets/af00be26-6ca9-460f-88a9-1bfd2474f822" />
>
> ### Bend with more complex shape:  
> <img width="470" height="57" alt="complex bend 2D" src="https://github.com/user-attachments/assets/ada25a2f-d89a-4570-819b-87cafb6604ff" /><br/>
> <img width="241" height="260" alt="complex bend 3D" src="https://github.com/user-attachments/assets/993f6202-b3c6-4056-ad3f-bd820e3e00f2" />
</details>

<details>
  <summary><h2>Chords</h2></summary>

> Chords are sets of notes played together. In music, a chord is at least 3 different sounds, but some double stops (for example power chords) are also called chords. In the editor, more than one note is called a chord (or a chord template).  
> Chords are closely related to the hand shapes. Hand shapes show how long the chord should be held for, and the chord notes shouldn't have sustains. Repeating chords also show up as a box instead of showing notes repeatedly.  
> Exception to not having sustain is when there's either a technique used on the chord sustain (vibrato, tremolo, slide) or in some cases for long double stops.  
> You can force the chord to not show notes with "Only box" option, relevant if the chord's template is different than hand shape's template. Usually though if the notes show on the repeats that means you should sync chord with the hand shape, you can use hand shape's `Set template on chords` button for that. Example exception is when you want to make a muted version of the chord to have less notes, while still being shown on the same hand shape.  
> You can also force the notes to be shown and the chord box to disappear, making it look like few normal notes played togehter, by using the `Split` option. this is used for chords which are linked to (for example to make a slide) or specific techniques like multi string pick scrapes.  
> Chords should usually be named, unless they are double stops that are used in solos or other places where they could make sightreading more difficult.
>
> ## Examples
> ### Simple chord held for a full measure and then strummed few more times:  
> <img width="1382" height="284" alt="chord 2D" src="https://github.com/user-attachments/assets/a5a72943-cb20-40d1-86f7-069c22f0e433" /><br/>
> <img width="324" height="336" alt="chord 3D" src="https://github.com/user-attachments/assets/6a9084b1-5b82-43ec-92cc-46f1dee163>
>
> ### Chords between single notes (if notes are very close, you can use accent to higlight the chord box more):  
> <img width="782" height="292" alt="chords between notes 2D" src="https://github.com/user-attachments/assets/673085e2-c1ad-40ee-aca6-265ec25e4fd3" /><br/>
> <img width="242" height="313" alt="chords between notes 3D" src="https://github.com/user-attachments/assets/f919d3e6-ec71-4302-8e33-e24e9d1ac023" />
>
> ### Chords with mutes with box only:  
> <img width="940" height="276" alt="box only example 2D" src="https://github.com/user-attachments/assets/a4262bb1-5a99-4182-b99d-cdcf5c34a5f2" /><br/>
> <img width="297" height="311" alt="box only example 3D" src="https://github.com/user-attachments/assets/a3a97959-2fe1-4bf4-9c5a-c22747f840a1" />
</details>

<details>
  <summary><h2>Harmonics</h2></summary>

> There are two types of harmonics you can set, normal and pinch.  
> Normal harmonics are just natural harmonics, played by touching the string at the right place while plucking the string, without pressing it down to the fret. That causes the string to vibrate at a multiple of base frequency.  
> Usual natural harmonics (on a 24 fret guitar):
> - x2 - 12th fret (1/2 of the string length)
> - x3 - 7th (1/3), 19th (2/3)
> - x4 - 5th (1/4), 24th (3/4)
> - x5 - 4th (1/5), 9th (2/5), 16th (3/5)
> In the game, natural harmonics are shown on the fret where you should touch the string without pressing it down.
> They are shown as notes with white circles on them.  
> Natural harmonics should have no sustain.
> 
> Pinch harmonics, which are artificial harmonics, are a bit more difficult as they are basically doing a harmonic while pressesing down a fret. Usually that's done by touching the string in a correct place with a picking hand's thumb as you pluck it with your pick, and usually, because of the position of the picking hand, it's a very high harmonic, x8-x10. You take the length of the string from fret to the sadddle, and divide it by the multiplier to get where the thumb should touch the string while you pick it.  
> In the game, pinch harmonics only show which fret should be held while playing it, so you don't have to find which harmonic it is exactly.  
> They are shown as notes with dark squished circles on them.  
> Pinch harmonics can have sustains with vibrato, bends or slides.
> 
> ## Examples
> ### Natural harmonics:  
> <img width="733" height="271" alt="natural harmonics 2D" src="https://github.com/user-attachments/assets/8ea6fa2e-8135-4277-8cdb-baa303a4602e" /><br/>
> <img width="274" height="275" alt="natural harmonics 3D" src="https://github.com/user-attachments/assets/78c7d58a-5261-4944-a3a1-35521b2dc455" />
>
> ### Pinch harmonics with bend on last one:  
> <img width="936" height="59" alt="pinch harmonics 2D" src="https://github.com/user-attachments/assets/3ff76e9d-9bf2-4c5b-85e1-8fd07811c76b" /><br/>
> <img width="221" height="291" alt="pinch harmonics 3D" src="https://github.com/user-attachments/assets/701a9842-bc58-4b41-87e3-7b8b805b9df8" />
</details>

<details>
  <summary><h2>Hammer on/Pull off/Tap</h2></summary>

> Hammer ons are played by playing one sound and then pressing the string on a higher fret with your fretting hand in a way to keep it ringing.  
> In the game they are shown with white arrow pointing down.
>
> Pull offs are played by releasing string onto a lower fret while plucking the string with the finger that releases.  
> In the game they are shown with white arrow pointing up.
>
> Trills are series of hammer ons and pulls offs played fast.
>
> Taps are played by striking the string at specific fret hard enough to make it ring.  
> In the game they are shown with dark, wide arrow pointing down.  
> When a tap is used, if it's tapped with picking hand, the FHP should be extended instead of moved.
>
> ## Examples
> ### Hammer on:  
> <img width="189" height="65" alt="hammer on 2D" src="https://github.com/user-attachments/assets/3eb8aca3-c717-49b1-9dc8-c153d38aaf84" /><br/>
> <img width="267" height="240" alt="hammer on 3D" src="https://github.com/user-attachments/assets/eb1297df-eefe-4bcd-b868-6efe29b3c694" />
>
> ### Pull off:  
> <img width="183" height="60" alt="pull off 2D" src="https://github.com/user-attachments/assets/335f5156-fbc5-4b10-abc1-31745fc2d888" /><br/>
> <img width="265" height="222" alt="pull off 3D" src="https://github.com/user-attachments/assets/e4063f37-e71d-4d90-b546-1f19dddb9ba1" />
>
> ### Trill:  
> <img width="453" height="52" alt="trill 2D" src="https://github.com/user-attachments/assets/658a2f13-9541-4a6e-8d4a-f07ee1f06df9" /><br/>
> <img width="241" height="229" alt="trill 3D" src="https://github.com/user-attachments/assets/bc2ba3c4-2241-46f7-b600-4f19c184cac5" />
>
> ### Tapping section:  
> <img width="884" height="58" alt="tapping 2D" src="https://github.com/user-attachments/assets/e3a8e2bc-81a2-4292-b7d1-2c122fb04804" />
> <img width="362" height="286" alt="tapping 3D" src="https://github.com/user-attachments/assets/05c310e2-89bf-4976-870a-1776ff2eea01" />
</details>

<details>
  <summary><h2>Mutes (TODO)</h2></summary>

> ## Examples
</details>

<details>
  <summary><h2>Pick scrapes</h2></summary>

> Pick scrapes are shown in game by marking them as `taps`, `slides down`, `tremolo` and `ignore`.  
> The FHP should be set like for the taps, with top of it being where the picks crape starts. It's fine to use default width FHP.  
> If you are charting a multistring slide, set the chord as `split`, remove the fingering and make sure that the hand shape is very short.
>
> ## Examples
> ### Single string:  
> <img width="267" height="267" alt="obraz" src="https://github.com/user-attachments/assets/4d74b8c4-04b2-43cc-ad82-454f9bb736e8" />
> <img width="341" height="242" alt="obraz" src="https://github.com/user-attachments/assets/d9054745-94c4-47cd-9926-40bf62bda1fc" />
>
> ### Multi string:  
> <img width="288" height="294" alt="obraz" src="https://github.com/user-attachments/assets/c3b876b0-cf47-4288-9f1c-57ba91427f06" />
> <img width="347" height="237" alt="obraz" src="https://github.com/user-attachments/assets/2bd59d05-aaaf-475c-aafd-726cdef2629c" />
>
> ## Bad examples
> ### Wrong FHP:  
> <img width="364" height="244" alt="obraz" src="https://github.com/user-attachments/assets/cda3a3bd-9776-43b0-98b8-578bc4accdb5" />  
> <img width="548" height="258" alt="obraz" src="https://github.com/user-attachments/assets/a3c94f36-2a60-4444-aa37-d9af5d7d83a4" />
>
> ### Hand shape too long:  
> <img width="356" height="213" alt="obraz" src="https://github.com/user-attachments/assets/4c3a31e2-795a-4dca-82b5-4fba7eab1b8b" />
>
> ### No split on chord:  
> <img width="354" height="231" alt="obraz" src="https://github.com/user-attachments/assets/0051f87b-d009-482c-8e70-8c5142125375" />
>
> ### No tap:  
> <img width="370" height="243" alt="obraz" src="https://github.com/user-attachments/assets/a4f1f8bc-14d8-4212-afec-bd82a05185e7" />
>
> ### No tremolo:  
> <img width="308" height="108" alt="obraz" src="https://github.com/user-attachments/assets/30f41aef-7407-469b-8cc5-78cb68ee92bd" />
</details>

<details>
  <summary><h2>Sections and phrases (TODO)</h2></summary>

> ## Examples
> ### Section:  
> ### Phrase:  
</details>

<details>
  <summary><h2>Slap/pop(TODO)</h2></summary>

> ## Examples
> ### Slap:  
> ### Pop:  
</details>

<details>
  <summary><h2>Slides (TODO)</h2></summary>

> ## Examples
> ### Pitched slide:  
> ### Unpitched slide:  
> ### Slide in:  
> ### Chord slide:  
</details>

<details>
  <summary><h2>Tone changes (TODO)</h2></summary>

> ## Examples
</details>

<details>
  <summary><h2>Tremolo (TODO)</h2></summary>

> ## Examples
> ### Basic tremolo:  
> ### Tremolo slide:  
</details>

<details>
  <summary><h2>Vibrato</h2></summary>

> Vibrato is a slight bending and releasing of the string.  
> In the game it's denoted as note tail being wavy, going up and down like a sinusoid.  
> Vibrato shouldn't be used for open string except for special cases like whammy bar or behind the nut bending.
>
> ## Example
> <img width="766" height="45" alt="obraz" src="https://github.com/user-attachments/assets/2215a65e-884d-4321-903a-bc8e2ee8c6a0" /><br/>
> <img width="330" height="321" alt="vibrato 3D" src="https://github.com/user-attachments/assets/49d20650-7f8a-437f-bf58-83fe63b0274e" />
</details>

<details>
  <summary><h2>Whammy bar</h2></summary>

> The game doesn't have any support of whammy bar, so every note that needs it to be used should be marked as ignored.  
> It's fine to not describe it in any way, and remove the tail from the note so that Rocksmith doesn't try to interpret it while player is using whammy.  
> If you want to show a whammy bar being used, you can do it by adding vibrato and a bend or a slide on it.
</details>