## Workspecific training
### About
A mostly pre-trained model is trained to generate a output, which match the project requirements. 

The three main reasons for workspecific training are:
* gain lower overall / specific character CER (character error rate)
* recognize new character eg. currency symbols, astronomical and mathematical symbole etc.
* apply new mappings eg. locked font handling, normalization

### Workflow

#### Tesseract
1. Find a suitable base model
The base model should already recognize the 
* [tessdata-best](https://github.com/tesseract-ocr/tessdata_best)
* Good fraktur base models from UB-Mannheim
  * [frak2021](https://ub-backup.bib.uni-mannheim.de/~stweil/tesstrain/frak2021/tessdata_best/)
  * [GT4HistOCR](https://ub-backup.bib.uni-mannheim.de/~stweil/tesstrain/GT4HistOCR/tessdata_best/)
2. Generate ground truth data (see section: Approaches)
3. Train the model
* [tesstrain](https://github.com/tesseract-ocr/tesstrain)
4. Validate models
* [Dinglehopper](https://github.com/qurator-spk/dinglehopper)
* [OCReval](https://github.com/eddieantonio/ocreval)

### Approaches for ground truth data 
#### Synthetic ground truth
#### Real-world ground truth
#### Mixing with base model data


