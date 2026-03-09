### 1. Importing the base audio  
Use `File > New project > Empty project`, and select an audio file in one of the readable formats.  
<img width="503" height="358" alt="Selecting audio file" src="https://github.com/user-attachments/assets/55202745-b445-497a-8f62-986c81cc06bd" />

Next step will be to select where the folder with the project will be. The options are to use the same folder where the audio is or create folder in [charts directory](https://github.com/Lordszynencja/Charter/wiki/First-time-setup/_edit#General_settings). The folder name is made using artist and title read from the audio file if possible.  
<img width="702" height="172" alt="Project folder" src="https://github.com/user-attachments/assets/60a2bbdc-6f69-417d-910a-be1bf413aa81" />

After that an empty project will be created.  
<img width="960" height="520" alt="Project right after creation" src="https://github.com/user-attachments/assets/ab99d7da-6f1a-4e74-a80c-51751b2eaec6" />

### 1. Setting song data  
Use `File > Song options` to open the dialog with song information. All data read from the audio file will be filled, but if the file had no data or it couldn't be read, you will have to fill it in manually.  
<img width="502" height="222" alt="Song options" src="https://github.com/user-attachments/assets/f9a6094d-1be1-438c-9e1d-589259bbba5a" />

Currently available fields are:  
- Title - title that the song will have in game  
- Artist name - name of the artist that made the song  
- Artist name (sorting) - used if you want artist to be sorted using name without words like "the", "a" and such in the beginning (For example "The Beatles" would be put here as "Beatles, The")  
- Album - album that the song was on  
- Year - year when the song was made  

### 1. (Optional) Importing stems  
You can use `File > Add audio stem` to add stems to the song, they could contain any audio that would help you make the song for example separated instruments etc.  
If silence will be added or removed to the main audio later, the loaded stems will be offset by that amount.

[Next step - Preparing the tempo map](https://github.com/Lordszynencja/Charter/wiki/Preparing-the-tempo-map)