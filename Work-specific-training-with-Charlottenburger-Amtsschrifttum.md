## About
On this page you will find information about different work-specific workflows based on the `charlottenburger-amtsschriftum dataset` with the ocr-engine [Tesseract](https://github.com/tesseract-ocr/tesseract). For many steps there are plenty of alternative tools. Feel free to adapt the workflow with your favorite ones. 

The base models already perform very well on the source material, but among other things the currency symbols like the mark symbol (ℳ) are not recognized. This circumstance, as well as the opportunity to have a synthetic font that exactly matches the source material, makes it possible to perform and compare different work-specific training workflows.

We recommend the use of [Python's virtual environments](https://docs.python.org/3/library/venv.html). In the following code examples we will therefore not explicitly mention this point again or how to install them.

## Workflow

### Create real-world GT data
##### 1. Normalize GT text files
Either the normalization is performed on the PAGE-XML data before extracting ground truth line pairs or afterwards on the ground truth text lines. The dataset contains roman numerals, which are mostly used in the latin normalized form.
For ground truth text line normalization see [synthetic data](#3-Normalize-GT-textfiles).  

Normalize the PAGE-XML file via [PAGETools](https://github.com/uniwue-zpd/PAGETools):   
```
pagetools regularize -nd -r roman_digits path/to/input-folder
```  
##### 2. Extract GT lines from PAGE-XML and images via [PAGETools](https://github.com/uniwue-zpd/PAGETools)
  
```
# First copy the image files in the page-xml folder or vice versa.
pagetools extract --exclude TableRegion -ie tif  --background-mode median -padding (15,15,15,15) --output path/to/output-folder path/to/input-folder
```  
Tip: At this point you could also modify the padding method. Instead of adding an additional color area you could pad the cutting area.    

##### 3. Augment data
Real-world data is already good input data, but you can increase the training success by a small adaption. If grayscale images are used, either binarized or normalized versions can serve as additional input.

Non-linear normalization with [nlbin](https://raw.githubusercontent.com/ocropus/ocropus4/main/ocropus/nlbin.py) and
[fdfind](https://github.com/sharkdp/fd):
```
fdfind -e 'image-extension' -p '' -x python3.8 nlbin.py binarize1 {} --output {.}.bin.png 
``` 

### Create synthetic GT data
##### 1. Extract fulltext from PAGE-XML
Extract fulltext with [dinglehopper](https://github.com/qurator-spk/dinglehopper) and [fdfind](https://github.com/sharkdp/fd):
```
# Run this cmd in the page-xml folder
fdfind -e xml -x  sh -c "dinglehopper-extract --textequiv-level line {} | tee {.}.txt"
```
##### 2. Render GT and create line pairs
We wrote a font2gt script, which uses tesseract's text2image to render the font with the full text and then crops the image line by line and extracts the rendered text to produce GT line pairs. It is also possible to manually do these steps.

Render GT line pairs with Gruenderkrach-Font:
```
python3.8 font2gt.py path/to/input-folder --output-dir path/to/output-folder --fonts-dir path/to/font --font Gruenderkrach
```
##### 3. Normalize GT text files
Since we want to recognize the roman numerals in their latin normalized form (e.g. Ⅰ (U+2160) → I (U+0049)), we need to normalize the ground-truth textlines.
Normalize text lines with [ripgrep](https://github.com/BurntSushi/ripgrep) and [fdfind](https://github.com/sharkdp/fd):
```
wget https://raw.githubusercontent.com/uniwue-zpd/PAGETools/f39921f8ae61f9142b6f123440fb6bc57d44f39f/pagetools/resources/rulesets/roman_digits.json
cat roman_digits.json
grep -o '"rule": .*' roman_digits.json | grep -o -P '(?<=rule": \[").*(?="], "type)' | while read -r line ; do fdfind -e txt -x sed -i "s/${line%\",*}/${line#* \"}/g" {}; done
```
##### 4. Augment data
The synthetic GT data is too clean, so it needs some adjustments in order to make our finetuned model perform well on real data.
The degrading_image script is based on [ocrodeg](https://github.com/NVlabs/ocrodeg) and uses random values based on a thresholded gaussian distribution.

Augment data with the [degrade_image](https://github.com/UB-Mannheim/charlottenburger-amtsschrifttum/tree/main/scripts/degrade_images/degrade_images.py) script:
```
python3.8 degrade_images.py --speckle all --random-function gauss path/to/gt-linepairs-folder
```
### Finetuning and evaluation
#### 1. Re-train the base model with tesstrain
[Tesstrain](https://github.com/tesseract-ocr/tesstrain) is an official tesseract repository and provides a makefile-based workflow to ease the training process for tesseract models. For our tests we chose the following base model, which we want to finetune: [frak2021-0.905](https://ub-backup.bib.uni-mannheim.de/~stweil/tesstrain/frak2021/tessdata_best/frak2021-0.905.traineddata)   

Start a training with (max.) 50 epochs based on frak2021 model with nohup and some timings:
```
cd path/to/tesstrain-mainfolder
# The standard TARGET_ERROR_RATE stops the training automatically if a model reaches an CER of 0.01% 
nohup time make training MODEL_NAME=Gruenderkrach-Font START_MODEL=frak2021-0.905 TESSDATA=path/to/base-model GROUND_TRUTH_DIR=path/to/gt-folder EPOCHS=50 > Gruenderkrach-Font-Training.log &
```   
After reaching the max epochs or target error rate, the *.checkpoints files must be converted into traineddata models.
Converting checkpoint-files to traineddata:  
```
cd path/to/tesstrain-mainfolder
make traineddata MODEL_NAME=Gruenderkrach-Font CHECKPOINT_FILES="$(find ./data/Gruenderkrach-Font -name '*.checkpoint')"
```

#### 2. Evaluate the re-trained models
Due to overfitting and other impacts, you shouldn't be to sure that the model with the lowest CER is really the best performing one. 
Create a model ranking with the evaluate_models script:
```
# The input folder should contain images [*.png/jpg/] and corresponding *.gt.txt files
python3.8 evaluate_models.py --skip -j 3 -m Gruenderkrach-Font/* --summarized-report path/to/report-folder/Gruenderkrach-Font.ranking path/to/input-folder
```

## Training
We used different workflow approaches to test how they perform and to confirm, that work-specific training can be a useful tool to improve OCR results.  

### Real-world data
#### The source material and it's font
The source material dates from 1879 to 1919 and includes reports on political events, budget allocations, legislative changes, and public votes from the region of Charlottenburg (a district of Berlin). Typically for this period, these reports were written in quite modern Fraktur / Blackletter and some parts in Antiqua.

### Training with synthetic data (Gruenderkrach-Font)
#### The font
The Gruenderkrach font was created by ©Philipp Poll in 2021 and licensed under the SIL Open Font License. `Gründerkrach` refers to the stock market crash of 1873, an event that shaped the decades to come. The font claims to reproduce the everyday life Frakturfont from that period, which was often used in official reports like the `charlottenburger amtsschriftum`. So the font was designed to be identical to the source material. It contains 314 glyphs including `script capital m` and `section sign`, which we would like to retrain in later trainings. Also it has a lot of additional features as alternate glyphs, contextual alternates, contextual ligatures, fractions, standard ligatures, randomized alternates, scientific inferiors, superscript, kerning and Mark positioning. At this point we would like to thank Mr. Poll again for the great cooperation.   

Currently there is no download option for the Gruenderkach-Font.

### Training with synthetic data (BertholdMainzerFraktur-Font)
#### The font
The Berthold Mainzer Fraktur font was published by ©Peter Wiegel in 2019 and licensed under OFL. 
It is a fraktur / blackletter font and contains 264 glyphs including `script capital m` and `section sign`, which we would like to retrain in later trainings. The font only resembles the source material and thus represents more the real situation when you want to do a work-specific training based on synthetic data. 

You can download the font on the official homepage: [http://www.peter-wiegel.de/MainzerFraktur.html](http://www.peter-wiegel.de/MainzerFraktur.html)

## Results
To gain comparable data we split the GT lines into the following data sets: 

### Ground truth data sets
* SMALL (100 lines): containing 100 lines with Mark symbols in each line
* MEDIUM (1000 lines): containing 1000 lines with Mark symbols in each line
* LARGE (3000 lines): containing 3000 lines with 1500 lines with Mark symbols

##### Table 
| **Dataset** | **CER (%)** | **M-CER (%)** | 
|---|---:|---:|
| **Basemodel** | | |
| frak2021 | 1.91 | 100 |
| **Real-world** | | |
| Small+ (100 Lines) | 1.10 | 25.40 |
| Medium+  (1000 Lines) |  1.02  | 0.00 | 
| Large+ (3000 Lines) | 0.61  | 0.00  |
| **Gruenderkrach** | | |
| Small+ (100 Lines) | 1.63  | 9.00 | 
| Medium+  (1000 Lines) |   1.30  | 3.25 |
| Large+ (3000 Lines) |  1.53  | 6.00 |
| **BertholdMainzerFraktur** | | |
| Small+ (100 Lines) | 1.98  | 97.20  |
| Medium+  (1000 Lines) |  1.57  | 11.06 |
| Large+ (3000 Lines) | 1.61  | 22.60 |

#### CER (overall)
Real-world data  
<img src="https://github.com/UB-Mannheim/charlottenburger-amtsschrifttum/blob/main/assets/images/results/RealData_CER_100_1000_3000_normal_sets.png" width="300">   
Gruenderkrach   
<img src="https://github.com/UB-Mannheim/charlottenburger-amtsschrifttum/blob/main/assets/images/results/Gruenderkrach_CER_100_1000_3000_normal_sets.png" width="300">   
BertholdMainzerFraktur   
<img src="https://github.com/UB-Mannheim/charlottenburger-amtsschrifttum/blob/main/assets/images/results/MainzerFraktur_CER_100_1000_3000_normal_sets.png" width="300">

#### CER (ℳ)
Real-world data  
<img src="https://github.com/UB-Mannheim/charlottenburger-amtsschrifttum/blob/main/assets/images/results/RealData_M-CER_100_1000_3000_normal_sets.png" width="300">   
Gruenderkrach   
<img src="https://github.com/UB-Mannheim/charlottenburger-amtsschrifttum/blob/main/assets/images/results/Gruenderkrach_M-CER_100_1000_3000_normal_sets.png" width="300">   
BertholdMainzerFraktur   
<img src="https://github.com/UB-Mannheim/charlottenburger-amtsschrifttum/blob/main/assets/images/results/MainzerFraktur_M-CER_100_1000_3000_normal_sets.png" width="300">

### Additional training sets & results
In addition to the data sets mentioned above we created more sets to further compare our training results.

#### 1. ZeroMark data set (1000 lines) (WIP) 
* Containing 1000 lines without any Mark symbol (Base model: GT4HistOCR)

##### Table 
| **Dataset** | **CER (%)** | **M-CER (%)** | 
|---|---:|---:|
| **Basemodel** | | |
| GT4HistOCR | 7.75 | 100 |
| **Zeromark datasets** | | |
| Only-Bin-Zeromark (1000 Lines) | 2.37 | 100 |
| Only-Nrm-Zeromark (1000 Lines) | 2.07 | 100 |
| GT-Zeromark (1000 Lines) | 2.00 | 100 |
| GT-Bin-Zeromark (2000 Lines) | 1.77 | 100 |
| GT-Nrm-Zeromark (2000 Lines) | 1.95 | 100 |
| GT-Bin-Nrm-Zeromark (3000 Lines)| 1.97 | 100 |


##### CER  
Zeromark data with different data augmentation modifications (Binarized, grayscale normalized or nothing)   
<img src="https://github.com/UB-Mannheim/charlottenburger-amtsschrifttum/blob/main/assets/images/results/RealData_Zeromark_CER.png" width="400">  

#### 2. Hybrid data sets (2000 lines)
* RealDataGruenderkrach: containing 1000 lines of real-world data and 1000 lines of synthetic Gruenderkrach-Font
* RealDataMainzer: containing 1000 lines of real-world data and 1000 lines of synthetic BertholdMainzerFraktur-Font
* GruenderkrachMainzer: containing 1000 lines of synthetic Gruenderkrach-Font and 1000 lines of synthetic BertholdMainzerFraktur-Font

##### Table 
| **Dataset** | **CER (%)** | **M-CER (%)** | 
|---|---:|---:|
| **Basemodel** | | |
| frak2021 | 1.91 | 100 |
| **Hybrid datasets** | | |
| Reale&GruendkrachFontGT (2000 Lines) | 1.08 | 0 |
| Reale&MainzerFrakturFontGT (2000 Lines | 0.91 | 0 |
| GruenderkrachFont&MainzerFrakturFont (2000 Lines)  | 1.27 | 1.0 |


##### CER (overall)
<img src="https://github.com/UB-Mannheim/charlottenburger-amtsschrifttum/blob/main/assets/images/results/HybridDatasets_CER.png" width="400">  

##### CER (ℳ)
<img src="https://github.com/UB-Mannheim/charlottenburger-amtsschrifttum/blob/main/assets/images/results/HybridDatasets_M-CER.png" width="400">

#### 3. Enhanced GT (mixed with ground truth data from our base model)
* SMALL+ (200 lines):  containing 100 GT lines with Mark symbols in each line + 100 GT lines of our base model
* MEDIUM+ (2000 lines): containing 1000 GT lines with Mark symbols in each line + 1000 GT lines of our base model
* LARGE+ (3000 lines): containing 1500 GT lines with Mark symbols in each line + 1500 GT lines of our base model

##### Table 
| **Dataset** | **CER (%)** | **M-CER (%)** | 
|---|---:|---:|
| **Basemodel** | | |
| frak2021 | 1.91 | 100 |
| **Real-world** | | |
| Small+ (200 Lines) | 1.08 | 1.92 |
| Medium+  (2000 Lines) |  0.83  | 0.00 | 
| Large+ (3000 Lines) | 0.72  | 0.00  |
| **Gruenderkrach** | | |
| Small+ (200 Lines) | 1.68 | 63.40 |
| Medium+  (2000 Lines) |   1.06  | 7.70 |
| Large+ (3000 Lines) |  1.21  | 21.90 |
| **BertholdMainzerFraktur** | | |
| Small+ (200 Lines) | 1.76 | 62.99 |
| Medium+  (2000 Lines) |  0.97  |16.80 |
| Large+ (3000 Lines) | 0.74  | 8.66 |

##### CER (overall)
Real-world data  
<img src="https://github.com/UB-Mannheim/charlottenburger-amtsschrifttum/blob/main/assets/images/results/Real&BasemodelData_CER.png" width="300">   
Gruenderkrach  
<img src="https://github.com/UB-Mannheim/charlottenburger-amtsschrifttum/blob/main/assets/images/results/Gruenderkrach&BasemodelData_CER.png" width="300">   
BertholdMainzerFraktur  
<img src="https://github.com/UB-Mannheim/charlottenburger-amtsschrifttum/blob/main/assets/images/results/MainzerFraktur&BasemodelData_CER.png" width="300">

##### CER (ℳ)
Real-world data  
<img src="https://github.com/UB-Mannheim/charlottenburger-amtsschrifttum/blob/main/assets/images/results/Real&BasemodelData_M-CER.png" width="300">   
Gruenderkrach  
<img src="https://github.com/UB-Mannheim/charlottenburger-amtsschrifttum/blob/main/assets/images/results/Gruenderkrach&BasemodelData_M-CER.png" width="300">   
BertholdMainzerFraktur  
<img src="https://github.com/UB-Mannheim/charlottenburger-amtsschrifttum/blob/main/assets/images/results/MainzerFraktur&BasemodelData_M-CER.png" width="300">