# Rota interview forms

A small offline app for filling in the Rota interview forms on an iPhone, without a laptop. It is based on two Word forms: the interview form (Questionnaire_Rota_interview_NEW.docx) and the plant record form (Per plant form_NEW.docx). For each participant it saves one Word file, with the interview and photo booklet first and the plant records after it, one page per plant.

Fieldwork Rota, December 2026 to January 2027. Goffe Hoving, Naturalis / Leiden University.

## Files in this folder

| File | What it is |
|---|---|
| index.html | Opens the app when you go to the folder's web address |
| Rota_Interview_Forms.html | The app itself |
| sw.js | Keeps the app working offline |
| manifest.json | Name and icon for the Home Screen |
| icon-192.png, icon-512.png | App icon |

Keep all files together in the same folder.

## Putting it on the iPhone

1. Upload all files to one folder of the GitHub Pages repository. index.html makes the folder's address open the app; without it GitHub shows this README instead.
2. Open the page in Safari once while you have internet.
3. Share > Add to Home Screen.
4. Always open the app from the Home Screen icon. iOS can clear the saved data of a website you only open in Safari, but it keeps the data of a Home Screen app.

After the first visit the app works without internet.

## Using it

- Type your name under Interviewer on the start screen. Every new form gets it.
- New participant on the start screen, or + New at the top of a form, gives a blank form with the next code (ROT-001, ROT-002, ...). You can change the code.
- Each code is its own participant with its own answers and plant records. If you type a new code into a form that already has answers, the app asks: OK starts a new blank form for that code (the old form stays as it is), Cancel renames the form. If you type a code that already exists, the app offers to open that participant.
- The switch at the top goes between Interview form and Plant records. The plant records always belong to the participant you opened. Their code, name and interviewer are copied from the interview form and can only be changed there. A new participant starts with no plant records.
- Plant record adds a new plant record and opens it.
- Everything you type is saved in the app straight away. There is no save button for that.
- An orange bar in the list means the form has changed since the last .docx was saved.

## Saving the Word file

1. Tap Save .docx.
2. Choose Save to Files and open your interview folder (for example On My iPhone > Rota interviews).
3. The file is named after the participant code, for example ROT-001.docx, so names stay out of the file list.
4. When you save the same participant again later, pick the same folder and choose Replace.

Save all as .docx on the start screen saves every participant at once.

## Adding things later

- In the app: open the participant from the list, add your text and save the .docx again.
- In Word: you can edit the .docx in Word on the phone and then read it back with Open .docx. Type inside the answer boxes. Text typed outside them is not read back into the app.

## Backup

Make a backup at the end of every fieldwork day: Backup all (.json) on the start screen. It saves all participants in one small file. Restore backup reads it back in on any device and keeps the newest version of each participant.

## Photo booklet names

The 11 photos carry the plant names from the booklet "Lost and Forgotten Crops of CNMI", in the booklet's order: 1 Baba (Cyrtosperma merkusii), 2 Gabgab, 3 Dafaoe, 4 Dafao, 5 Hicamas, 6 Fandang, 7 Barra / Ti, 8 Aruru (arrowroot), 9 Pañgi, 10 Fa'i (rice), 11 Piga. They show on the photo cards in the app and in the first column of the photo table in the Word file. If the booklet order changes, change the list PHOTO_PLANTS at the top of the script.

## Link with Food_plants_by_origin.xlsx

The tap buttons use the same wording as the dropdown lists in the Interviews sheet of Food_plants_by_origin.xlsx (for example Wild / Cultivated / Both, Still done / Only remembered / Not known anymore, Last month ... Never). That way the answers can go into the spreadsheet without rewording. The spreadsheet stays one single file. The app does not make or change it.

## Changing the questions

The questions are near the top of the script in Rota_Interview_Forms.html, under "1. THE FORM":

- INTERVIEW: sections 1 and 2
- PHOTO_COUNT and PHOTO_COLS: the photo booklet
- PLANT: the plant record

Each question has an id. The id is also used inside the Word file to read answers back, so do not change the id of a question that already has answers in saved files. Changing the label (the text of the question) is safe.

## Problems

- Word asks whether to update fields when you open a file: that file was made with an old version of the app. Answering Nee or Ja does no harm. Files from the current version do not ask.
- The new buttons are missing: you have the old version. Close the app and open it again with internet. If that does not help, check that the new Rota_Interview_Forms.html and sw.js are on GitHub Pages.
- "This .docx was not made by this app": the app can only read Word files it made itself, because it looks for its own answer boxes.
