Now that you have an arrangement ready, you can go voer it one more time, fixing stuff you might have missed before you had notes in place, like:
- Sections and phrases
- Tone changes
- FHPs
- Hand shapes
- Techniques that depend on other notes like HOPO, taps and slides

You can use the errors tab to check a list of errors in the chart. Any error can be clicked to go to where the error appears. If you are unsure what an error means, ask other charters.

## Some common issues:
- <details>
    <summary>I have the same chord as the hand shape but every repeat shows notes</summary>

    <img width="824" height="828" alt="repeating chord notes" src="https://github.com/user-attachments/assets/f26958f0-da9e-4db4-bb49-fa3b149c9110" />

    This usually happens because the template on the chords and the hand shape is not actually the same. In the example above, you can notice that the template id of the chords (number on the bottom of the fretboard, under the chord) is not the same as template id of the hand shape (number on the left side of the hand shape).  
    The easiest way to fix it is to use the `Set template on chords` button of the hand shape.  
    For template to be the same it needs to satisfy the following checks:  
    - Fingering is the same
    - Frets are the same
    - Chord name is the same
  </details>

## Error explanations

- <details>
    <summary>Finger in sound is different than finger in hand shape under it on the same string</summary>

    This happens if you have different finger in the chord than in the hand shape.  
    To fix it, change the fingering or use the `Set template on chords` button of the hand shape.
  </details>
- <details>
    <summary>First beat is set before 10 seconds have passed</summary>

    This happens if you didn't add proper leading silence.  
    To fix it, use `Edit > Add default starting silence with empty bars` option.
  </details>
- <details>
    <summary>First finger set on fret that's not lowest non-open fret in template [X] - string Y</summary>

    This happens if you set the first finger on a chord that doesn't fit the FHP, for example by setting first finger to hold 5th fret when the FHP is starting at 3rd.
    To fix it, change the fingering or FHP.
  </details>
- <details>
    <summary>Fret Hand Position change inside a Hand Shape</summary>

    This happens if your FHPs is inside a hand shape, which means player would have to move their hand while holding a shape.  
    To fix it, either remove the FHP or split the hand shape.
  </details>
- <details>
    <summary>Fret Hand Position too close to next one (<5 ms)</summary>

    This happens if your FHPs are too close to each other, which means the player would have to almost instantly shift their hand. Usually that's a result of importing arrangement that wasn't properly synchronized to grid.  
    To fix it, move or remove one of the FHPs.
  </details>
- <details>
    <summary>Fret Hand Position starts on fret below or equal to capo/0</summary>

    This happens if your arrangement is bugged (for example imported arrangement with error) or you use capo and set the FHP to below it in some place.  
    To fix it, change the wrong FHP.
  </details>
- <details>
    <summary>Fret in sound is different than fret in hand shape under it on the same string</summary>

    This happens if you have different frets in the chord than in the hand shape.  
    To fix it, change the frets or use the `Set template on chords` button of the hand shape.
  </details>
- <details>
    <summary>Note fret is below capo, for open string it should be equal</summary>

    This happens if you have a note that has fret below the capo, which is incorrect.  
    To fix it, change the fret to either capo fret (for open string) or other value.
  </details>
- <details>
    <summary>Note in wrong FHP</summary>

    Note is outside of the FHP range.  
    Change the FHP accordingly.
  </details>
- <details>
    <summary>Slide starts on open string</summary>

    This happens if you have a slide that starts from open string, which is not allowed in the game.  
    To fix it, remove the slide or change the fret to first.
  </details>

When you think that everything is good in given place, check the preview to see how it will look in the game.

[Next step - Adding vocals](https://github.com/Lordszynencja/Charter/wiki/Adding-vocals)