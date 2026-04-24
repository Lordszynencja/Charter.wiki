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
  <summary><h2>Bends</h2></summary>

> Bends require the player to move the string up or down to increase its tension. In the game it's shown by the tail of the note moving up or down. The change of height determines the strength of the bend.  
> There can also be something called a prebend, which means that when picking the string, it's already bent.  
> In the editor, the value of the bend is number of full steps it bends by (for example 0.5 is a half step bend).  
>
> ## Examples
> ### Basic bend:  
> <img width="269" height="64" alt="basic bend 2D" src="https://github.com/user-attachments/assets/355e4293-c566-44c8-95d7-f89aaed8fa89" /><br/>
> <img width="136" height="230" alt="basic bend 3D" src="https://github.com/user-attachments/assets/9fbcd5e1-7943-4b51-9729-3528af0cc76d" />
> <img width="121" height="152" alt="basic bend mid 3D" src="https://github.com/user-attachments/assets/fd0a5b72-66ab-4182-bb1a-b44cd0d6172c" />
>
> ### Chord with bend on one note:  
> <img width="172" height="89" alt="chord bend 2D" src="https://github.com/user-attachments/assets/6e3dc43b-ee52-4417-b7a2-d891e20cd782" /><br/>
> <img width="307" height="283" alt="chord bend 3D" src="https://github.com/user-attachments/assets/ce2570a7-1e16-469f-b61d-170ffff27a2a" />
>
> ### Prebend:  
> <img width="181" height="62" alt="prebend 2D" src="https://github.com/user-attachments/assets/d005c79c-a6ab-424c-96cd-c7758188d299" /><br/>
> <img width="233" height="273" alt="prebend 3D" src="https://github.com/user-attachments/assets/ee721672-f043-4af5-8156-8a1e06d4234a" />
>
> ### Bend with more complex shape:  
> <img width="458" height="58" alt="complex bend 2D" src="https://github.com/user-attachments/assets/9324d246-f9a4-46e1-b26d-df396e285fe7" /><br/>
> <img width="224" height="286" alt="complex bend 3D" src="https://github.com/user-attachments/assets/596c0f8c-d45f-458a-8a8c-3cc3b9a9a0dc" />
</details>

<details>
  <summary><h2>Chords (TODO)</h2></summary>

> Chords are sets of notes played together. In music, a chord is at least 3 different sounds, but some double stops (for example power chords) are also called chords sometimes. In the editor, more than one note is called a chord (or a chord template).  
> Chords are closely related to the hand shapes. They show how long the chord should be held for, and in most cases the chord notes shouldn't have sustains. Repeating chords also show up as just a box instead of showing notes repeatedly.  
> Exception to not showing tails is when there's either a technique used on the chord sustain (vibrato, tremolo, slide) or in some cases for long double stops.  
> You can force the chord to not show notes with "Only box" option, relevant if the chord's template is different than hand shape's template. Usually though if the notes show on the repeats that means you should sync chord with the hand shape, you can use hand shape's `Set template on chords` button for that.  
> You can also force the notes to be shown and the chord box to disappear, making it look like few normal notes played togehter, by using the `Split` option. this is used for chords which are linked to (for example to make a slide) or specific techniques like pick scrapes.  
> Chords should be named accordingly, unless they are double stops that are used in solos or other places where they could make sightreading more difficult.
>
> ## Examples
> ### Simple chord held for a full measure:  
> <img width="851" height="279" alt="chord 2D" src="https://github.com/user-attachments/assets/52b2d3e4-d484-4344-8bcb-b1b396ae18ea" /><br/>
> <img width="300" height="275" alt="chord 3D" src="https://github.com/user-attachments/assets/b5788ec7-32a6-4740-a109-e7dd1ff2f908" />
>
> ### Repeated chords:  
> <img width="847" height="294" alt="repeated chord 2D" src="https://github.com/user-attachments/assets/80ff24c5-62cf-489a-84be-d65c7b40fdec" /><br/>
> <img width="281" height="261" alt="repeated chord 3D" src="https://github.com/user-attachments/assets/fca13cd5-27d3-48a1-a566-84899ed632c2" />
>
> ### Double stop with slide (notice that hand shape ends when the slide starts):  
> <img width="235" height="285" alt="chord slide 2D" src="https://github.com/user-attachments/assets/854bc13b-79ce-4a30-93d0-5238b486f52f" /><br/>
> <img width="316" height="284" alt="chord slide 3D" src="https://github.com/user-attachments/assets/a1a5a7c3-dbbb-4aa8-977b-c6333aa0cf64" />
>
> ### Chords between single notes (if notes are very close, you can use accent to higlight the chord box more):  
> <img width="782" height="292" alt="chords between notes 2D" src="https://github.com/user-attachments/assets/673085e2-c1ad-40ee-aca6-265ec25e4fd3" /><br/>
> <img width="242" height="313" alt="chords between notes 3D" src="https://github.com/user-attachments/assets/f919d3e6-ec71-4302-8e33-e24e9d1ac023" />
</details>

<details>
  <summary><h2>Fret hand mutes (TODO)</h2></summary>

> ## Examples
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
> Natural harmonics should have no tails.  
> Sometimes they are used to show that you are sliding while just touching the string and picking it, they should be then marked with `ignore`.
> 
> Pinch harmonics, which are artificial harmonics, are a bit more difficult as they are basically doing a harmonic while pressesing down a fret. Usually that's done by touching the string in a correct place with a picking hand's thumb as you pluck it with your pick, and usually, because of the position of the picking hand, it's a very high harmonic, x8-x10. You take the length of the string from fret to the sadddle, and divide it by the multiplier to get where the thumb should touch the string while you pick it.  
> In the game, pinch harmonics only show which fret should be held while playing it, so you don't have to find which harmonic it is exactly.  
> They are shown as notes with dark squished circles on them.  
> Pinch harmonics can have sustains with vibrato, bends or slides.
> 
> ## Examples
> ### Natural harmonics on 4th, 5th, 7th and 12th fret:  
> <img width="594" height="157" alt="natural harmonics 2D" src="https://github.com/user-attachments/assets/fae3842d-5894-4497-bda1-82df759e79ac" /><br/>
> <img width="475" height="310" alt="natural harmonics 3D" src="https://github.com/user-attachments/assets/0bf9e71b-2239-4897-97b5-6d055675d49a" />
>
> ### Part with a pinch harmonic on 4th fret:  
> <img width="402" height="70" alt="pinch harmonic 2D" src="https://github.com/user-attachments/assets/bd7ef902-cd40-402b-ad7e-dff0778412c6" /><br/>
> <img width="260" height="319" alt="pinch harmonic 3D" src="https://github.com/user-attachments/assets/fbfe2b69-f6bf-4e08-ae37-cebf2f2f954f" />
>
> ### Tremolo slide without pressing down on the string:  
> <img width="399" height="244" alt="tremolo harmonic slide 2D" src="https://github.com/user-attachments/assets/777bf405-6d22-4296-961e-e6b38ad75a78" /><br/>
> <img width="327" height="256" alt="tremolo harmonic slide 3D" src="https://github.com/user-attachments/assets/611a0cb3-70df-4409-9f23-79e915db5884" />
</details>

<details>
  <summary><h2>Hammer on/Pull off (TODO)</h2></summary>

> ## Examples
</details>

<details>
  <summary><h2>Palm mutes (TODO)</h2></summary>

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
  <summary><h2>Staccato (quickly muted sounds) (TODO)</h2></summary>

> ## Examples
</details>

<details>
  <summary><h2>Tap (TODO)</h2></summary>

> ## Examples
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