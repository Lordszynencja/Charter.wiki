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

    Example chord:  
    <img width="553" height="197" alt="Chord" src="https://github.com/user-attachments/assets/0116d02f-c95c-4ef9-826e-8cdf1c641dff" />

    Example hand shape:  
    <img width="552" height="195" alt="Hand shape" src="https://github.com/user-attachments/assets/0b11900b-b60d-4de7-b10a-aba21af6e7e5" />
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
    <summary>Fret in sound is different than fret in hand shape under it on the same string</summary>

    This happens if you have different frets in the chord than in the hand shape.  
    To fix it, change the frets or use the `Set template on chords` button of the hand shape.

    Example chord:  
    <img width="557" height="201" alt="Chord" src="https://github.com/user-attachments/assets/d4cf0b62-3202-410a-9d83-74e0e52bc18b" />

    Example hand shape:  
    <img width="555" height="206" alt="Hand shape" src="https://github.com/user-attachments/assets/9124ccac-d741-45d2-9b5e-902e19186535" />
  </details>

When you think that everything is good in given place, check the preview to see how it will look in the game.

[Next step - Adding vocals](https://github.com/Lordszynencja/Charter/wiki/Adding-vocals)