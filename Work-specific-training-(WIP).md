## About
On this page you will find information about different work-specific workflows based on the `charlottenburger-amtsschriftum dataset` with the ocr-engine tesseract.

## Workflow

### Create Real-world GT data
##### 1. Extract GT lines from PAGE-XML and images via [PAGETools]()
`python3.8 extract.py `
##### 2. Normalize GT textfiles

### Create Synthetic GT data
##### 1. Extract fulltext from PAGE-XML
##### 2. Render GT lines
##### 3. Normalize GT textfiles

### Finetune and Evaluate
#### 1. Re-train the base model with tesstrain 
#### 2. Evaluate the re-trained models
Due to the overfitting and other effects, you shouldn't be to sure that the model with the 

## Training results
### Real-world data
### The source material and it font


### Training with synthetic data (Gruenderkrach-Font)
#### The font
The Gruenderkrach font was created by ©Philipp Poll in 2021 and licensed under the SIL Open Font License. `Gründerkrach` refers to the stock market crash of 1873, an event that shaped the decades to come. The font claims to reproduce the everyday life Frakturfont from that period, which was often used in official reports like the `charlottenburger amtsschriftum`. So the font was designed to be identical to the source material. It contains 314 glyphs including `script capital m` and `section sign`, which we would like to retrain in later trainings. Also it has a lot of additional features as alternate glyphs, contextual alternates, contextual ligatures, fractions, standard ligatures, randomize alternates, scientific inferiors, superscript, kerning and Mark positioning. 
At this point we would like to thank Mr. Poll again for the great cooperation.   

Currently there is no download option for the font.

#### Extract fulltext from PAGE-XML
#### Render GT lines
#### Normalize GT textfiles

### Training with synthetic data (BertholdMainzerFraktur-Font)
#### The font
The Berthold Mainzer Fraktur font was published by ©Peter Wiegel in 2019 and licensed under OFL. 
It is a fraktur / blackletter font and contains 264 glyphs including `script capital m` and `section sign`, which we would like to retrain in later trainings. The font only resembles the source material and thus represents more the real situation when you want to do a work-specific training based on synthetic data. 

You can download the font on the official homepage: [http://www.peter-wiegel.de/MainzerFraktur.html](http://www.peter-wiegel.de/MainzerFraktur.html)
#### Extract fulltext from PAGE-XML
#### Render GT lines
#### Normalize GT textfiles


