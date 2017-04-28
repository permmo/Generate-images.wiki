# Vitajte na wiki!
Vitajte na stránke wiki pre bakalársky projekt Generovanie syntetických obrazov tvárí. :sunglasses:

## O čom je téma?
Téma sa zoberá generovaním nových obrazov tvári, ktoré sa využívajú pri jednom z riešení problému jednej snímky. Problém jednej snímky je z oblasti biometrie, konkrétne detekcie tváre.
## Naimplementované riešenia
Navrhli sme generovanie týchto snímok tvárí:
1. Aplikovanie gauss filter
1. Aplikovanie salt-peper filter
1. Pridanie brady
1. Pridanie okuliarov
1. Natočenie obrázka
1. Prekrytie dvoch tvári

#### Aplikovanie gauss filter
<img src="https://github.com/permmo/Generate-images/blob/master/Images/gauss.png" width="500">

#### Aplikovanie salt-peper filter
<img src="https://github.com/permmo/Generate-images/blob/master/Images/saltpepper.png" width="500">

#### Pridanie brady
<img src="https://github.com/permmo/Generate-images/blob/master/Images/Brada.png" width="500">

#### Pridanie okuliarov
<img src="https://github.com/permmo/Generate-images/blob/master/Images/okuliare.png" width="500">

#### Natočenie obrázka
<img src="https://github.com/permmo/Generate-images/blob/master/Images/otocenie.png" width="500">

#### Prekrytie dvoch tvári
<img src="https://github.com/permmo/Generate-images/blob/master/Images/gauss.png" width="500">

## Prerekvizity

## Download
Stiahnuť program môžete [tu](https://github.com/permmo/Generate-images/zipball/master):<br/>
```
git clone https://github.com/permmo/Generate-images.git
```
## Príklady použitia
Program sa spúšta cez príkazoví riadok.
Choďte do prienčinka Scripts v stiahnutom priečinku. 
```
cd "C:\Users\Matus Lukac\Documents\Python\Project\Bakalarka\Scripts"
```
#### Povienné parametre
```
--filter
--infile
--outfile
```
#### Nepovienné parametre
```
--uhol
--gauss
--saltpepper
--prekrytie
```
**Help**
```
main.py -h
```
```
main.py -help
```
#### Pridanie brady
```
main.py --filter 1 
        --infile "C:\Users\Matus Lukac\Documents\Python\Project\Bakalarka\Vstup" 
        --outfile  "C:\Users\Matus Lukac\Documents\Python\Project\Bakalarka\Vystup" 
```
#### Pridanie okuliarov
```
main.py --filter 5 
        --infile "C:\Users\Matus Lukac\Documents\Python\Project\Bakalarka\Vstup" 
        --outfile  "C:\Users\Matus Lukac\Documents\Python\Project\Bakalarka\Vystup" 
```
#### Prekrytie obrazka
```
main.py --filter 6 
        --infile "C:\Users\Matus Lukac\Documents\Python\Project\Bakalarka\Vstup" 
        --outfile  "C:\Users\Matus Lukac\Documents\Python\Project\Bakalarka\Vystup" 
        --prekrytie 70
```
#### Gauss filter
```
main.py --filter 2 
        --infile "C:\Users\Matus Lukac\Documents\Python\Project\Bakalarka\Vstup" 
        --outfile  "C:\Users\Matus Lukac\Documents\Python\Project\Bakalarka\Vystup" 
        --gauss 199
```
#### Salt-pepper filter
```
main.py --filter 3 
        --infile "C:\Users\Matus Lukac\Documents\Python\Project\Bakalarka\Vstup" 
        --outfile  "C:\Users\Matus Lukac\Documents\Python\Project\Bakalarka\Vystup" 
        --saltpepper 20
```
#### Otočenie obrazka
```
main.py --filter 4 
        --infile "C:\Users\Matus Lukac\Documents\Python\Project\Bakalarka\Vstup" 
        --outfile  "C:\Users\Matus Lukac\Documents\Python\Project\Bakalarka\Vystup" 
        --uhol 120
```



