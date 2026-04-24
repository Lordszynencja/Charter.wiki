## Arrangement
Single path that contains notes, hand shapes, chord templates, sections, phrases, events, tone changes, FHPs, type, tuning and capo. In game it will appear as a single path to play.
Arrangement types are Lead, Rhythm, Combo and Bass.  
Arrangement subtypes are Main, Bonus and Alternate.  

<details>
  <summary>Example</summary>

  Arrangement options for Main Lead arrangement with E standard tuning, A=440Hz and starting tone being `lead_distortion`:  
  <img width="402" height="347" alt="obraz" src="https://github.com/user-attachments/assets/0374494e-e0f1-4a85-95ae-f408122e014f" />
</details>

## Bookmark
Point in the chart that you want to have quick access to.

## Chart
The whole information related to a song. It contains tempo map, all the arrangements, vocal paths, showlights, song information and some metadata for the editor.

## Chord
Set of notes hat should be played together. The name, fretting and fingering is decided by the template.

## Chord box
The rectangle that shows in the game to show that the set of notes is a chord.

## Chord template
Name, frets and fingering of a chord. Chord templates are used for chords and hand shapes.

<details>
  <summary>Example</summary>

  Example of a power chord:  
  <img width="575" height="295" alt="chord template" src="https://github.com/user-attachments/assets/38f90821-d517-4dce-9eb7-baa014781a20" />
</details>

## Event
Special trigger for ingame event like people clapping or making noise.

## FHP/Fret Hand Position
Position of the fretting hand on the fretboard. The lower number is where the first finger should be placed and the higher number is how far the player should reach from that position (including tapping).  
Default width of the FHP is 4, it should never go below 4. Higher number is not shown if FHP is of default width.

<details>
  <summary>Examples</summary>

  Empty FHP 2 in the 3D preview (notice the blue highlight under lanes in FHP on the chart board while other lanes are black):  
  <img width="396" height="371" alt="obraz" src="https://github.com/user-attachments/assets/0af16598-55b3-4a42-b4f1-dbacfb43bf2d" />

  FHP 7 with width 4 in the 2D editor:  
  <img width="1152" height="316" alt="FHP_7_10_2D" src="https://github.com/user-attachments/assets/57f1e567-c894-450f-bdd8-52368dc8626c" />  
  The same in the 3D preview:  
  <img width="211" height="157" alt="FHP_7_10_3D" src="https://github.com/user-attachments/assets/3d72a3d1-a0fc-4f2c-b675-2e666369a12d" />

  Wide FHP for tapping in the 2D editor:  
  <img width="1209" height="294" alt="FHP_tap_2D" src="https://github.com/user-attachments/assets/a25acb5b-0617-477e-89c4-e7e2ca2cb2a8" />  
  The same in the 3D preview:  
  <img width="327" height="231" alt="FHP_tap_3D" src="https://github.com/user-attachments/assets/f8f9161c-9cbb-4b88-a0f8-795f1f71c3a7" />
</details>

## Hand Shape
Shape that you should hold with your fretting hand for as long as the shape stays.  
In the 2D editor, it shows as blue higlight and a line under the chart board.  
In the game and 3D preview, hand shapes are shown as fingers on the fretboard, as well as a highlight around the FHP lanes. They are used under chords and arpeggios.

<details>
  <summary>Examples</summary>

  Hand shape in the editor:  
  <img width="723" height="290" alt="hand shape 2D" src="https://github.com/user-attachments/assets/4eb868f2-43e1-4755-9431-e19182e9f5b3" />  
  Same in the 3D view:  
  <img width="382" height="327" alt="hand shape 3D" src="https://github.com/user-attachments/assets/7347a6e5-6194-44a9-970a-b605d9979661" />
</details>

## Level
A level in an arrangement contains notes for phrases played on that level.  
Usually levels are created by the tools, and charter only makes one level containing notes for top difficulty.  
When a phrase has max difficulty of N, it will use levels from 0 to N as versions of the phrase for dynamic difficulty. Notes on levels higher than max phrase difficulty will not be used.  
Unless you want to make difficulties manually, you never need to work with levels.

## Note
Single note with fret, string and flags for different techniques. Can have a tail which describes sustain.

## Phrase
Part of the song used for practice and difficulty selection. In the game, it shows as the orange(non-max difficulty)/purple(max difficulty) blocks on the difficulty graph.  
There are 2 special sections for the start and end of the song, `COUNT`, that should be set one bar before the first bar where notes exist, and `END`, which should be placed after last note.  
Similar phrases level up together in dynamic difficulty.  
Phrases have max difficulty, which is used for setting difficulties, though because it's done by a tool, in the editor it can be left at 0.  
Phrases can be set as solos, which changes how game suggests tasks for the song.

<details>
  <summary>Examples</summary>

  Phrase with section:  
  <img width="88" height="51" alt="Phrase with section" src="https://github.com/user-attachments/assets/43afe602-da4c-46f4-b3f7-6512735e1dc5" />

  Phrase without section:  
  <img width="96" height="56" alt="Phrase without section" src="https://github.com/user-attachments/assets/bc50dae7-2ce8-416f-8295-9bc4e4fa93ed" />

  Repeating phrase:  
  <img width="971" height="367" alt="Repeating phrase" src="https://github.com/user-attachments/assets/31e634f7-b6e8-473e-8a3e-bb81cc45dac4" />
</details>

## Section
Part of the song, like Verse, Chorus or Solo. Can only be set to one of the values from the list. In the game, it shows as orange bar under the difficulty graph.  
Section can be partioned into multiple phrases.  
Each arrangement needs at least one section.  
When you set a section, you must set a phrase at the same point.  
`No guitar` section should be used for parts of the arrangement where there are no notes.

<details>
  <summary>Example</summary>

  <img width="110" height="79" alt="section" src="https://github.com/user-attachments/assets/d9d8b222-6159-449a-b463-6649e303a169" />
</details>

## Showlights
List of changes of fog and beam colors throughout the song. Visual only.  

## Stem
Single audio file. Stems can be used to quickly change between different versions of the song.

## Tempo map
List of positions of beats in the song. Everything else in the chart is positioned based on it.

## Tone change
Point in the song when the tone changes. When the song starts, default arrangement tone is set.  
Depending if the tone name has `distortion` or `overdrive` in the name, it will change the MIDI instrument for playback.

<details>
  <summary>Example</summary>

  <img width="121" height="291" alt="tone_change" src="https://github.com/user-attachments/assets/f52e561b-d7f3-4691-a76a-89323dd7f138" />
</details>

## Vocals/Vocal path
A path for lyrics of the song. Each vocal is usually one word or syllable, with flags for connecting it to next vocal or ending the lyric line.

<details>
  <summary>Example</summary>

  Vocal line:  
  <img width="561" height="121" alt="vocal line" src="https://github.com/user-attachments/assets/d67e9bd5-1a9c-488b-9059-9fc03af59b1f" />
</details>