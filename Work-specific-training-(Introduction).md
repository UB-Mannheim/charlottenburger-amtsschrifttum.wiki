## About
A work-specific training builds on a pre-trained model that is re-trained with additional ground truth data to optimize text recognition results.

Three main reasons for work-specific trainings:
* improve text recognition accuracy (gain lower overall / specific character CER (character error rate))
* expand the character set to be recognized → historical currency symbols, astronomical or mathematical signs, etc.
* specific mappings → for example: normalization of characters (long ſ → s)

## Workflow

### Tesseract
1. Find a decent base model (only "best" models can be re-trained with Tesseract!)   
The base model should already recognize the majority of the characters of the chosen text (for example: choose a fraktur / blackletter model to recognize a text printed in fraktur / blackletter)
* Official Tesseract model repository:
  * [tessdata-best](https://github.com/tesseract-ocr/tessdata_best)
* Good fraktur / blackletter / old Antiqua models from UB-Mannheim:
  * [frak2021](https://ub-backup.bib.uni-mannheim.de/~stweil/tesstrain/frak2021/tessdata_best/)
  * [GT4HistOCR](https://ub-backup.bib.uni-mannheim.de/~stweil/tesstrain/GT4HistOCR/tessdata_best/)
2. Generate ground truth data (see section: [Approaches](#Approaches-for-ground-truth-data-production))
3. Augment ground truth data
4. Re-train the base model:
* [tesstrain](https://github.com/tesseract-ocr/tesstrain)
5. Validate models:
* [Dinglehopper](https://github.com/qurator-spk/dinglehopper)
* [OCReval](https://github.com/eddieantonio/ocreval)

## Approaches for ground truth data production
### Synthetic ground truth
1. Select a suitable text input containing the special characters that are missing in your base model and should be trained
2. Select a font that resembles the material (work or collection of works) you want to recognize    
(Make sure the font you are using contains all necessary characters and the font encoding is consistent) 
3. Render your text input using the selected font (and e.g. Tesseract's Text2Image)
4. Create line pairs (text / image)
5. Normalize text if needed (e.g. Roman numerals → Latin characters)
### Real-world ground truth
1. Select a suitable text input containing the special characters that are missing in your base model and should be trained
2. Create a transcription of your text input (e.g. by using Transkribus, Aletheia, LAREX or eScriptorium)
3. Create line pairs (text / image)