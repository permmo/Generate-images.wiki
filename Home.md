# Vitajte na wiki!
Vitajte na stránke wiki pre bakalársky projekt _Generovanie syntetických obrazov tvárí_. 

## O čom je téma?
Téma sa zaoberá generovaním nových obrazov tvári, ktoré sa využívajú pri jednom z riešení problému jednej snímky. Problém jednej snímky je z oblasti biometrie, konkrétne detekcie tváre.
## Naimplementované riešenia
Navrhli sme generovanie týchto snímok tvárí:
1. Aplikovanie gauss filter
1. Aplikovanie salt-peper filter
1. Pridanie brady
1. Pridanie okuliarov
1. Natočenie obrázka
1. Prekrytie dvoch tvári

#### Aplikovanie gauss filter
<img src="https://github.com/permmo/Generate-images/blob/master/Images/wiki/gauss.png" width="500">

#### Aplikovanie salt-peper filter
<img src="https://github.com/permmo/Generate-images/blob/master/Images/wiki/saltpepper.png" width="500">

#### Pridanie brady
<img src="https://github.com/permmo/Generate-images/blob/master/Images/wiki/Brada.png" width="500">

#### Pridanie okuliarov
<img src="https://github.com/permmo/Generate-images/blob/master/Images/wiki/okuliare.png" width="500">

#### Natočenie obrázka
<img src="https://github.com/permmo/Generate-images/blob/master/Images/wiki/otocenie.png" width="500">

#### Prekrytie dvoch tvári
<img src="https://github.com/permmo/Generate-images/blob/master/Images/wiki/prekrytie.png" width="500">

## Prerekvizity
**OpenCv 3.1.0** <br/>
**Python 2.7**

Návod pre Windows [tu](https://www.youtube.com/watch?v=3xAslL8htuQ).<br/>
Návod pre Mac OS [tu](http://seeb0h.github.io/howto/howto-install-homebrew-python-opencv-osx-el-capitan/).
## Download
Stiahnuť program môžete [tu](https://github.com/permmo/Generate-images/zipball/master):<br/>
```
git clone https://github.com/permmo/Generate-images.git
```
## Príklady použitia
Program sa spúšta cez príkazoví riadok.
Choďte do prienčinka Scripts v stiahnutom priečinku. 
```
cd "C:\adresar\kde\supython\skripty\Scripts"
```
#### Povinné parametre
```
--filter
```
Zvolte čislo filtra ktorý sa ma aplikovať: <br/>
1. Pridanie brady <br/>
2. Gaussov filter <br/>
3. Salt-pepper filter <br/>
4. Otočenie <br/>
5. Pridanie okuliarov <br/>
6. Prekrytie obrázkov<br/>
___
```
--infile
```
Zadaje cestu k priečinku, s ktorého sa budú čerpať obrázky. <br/>
___
```
--outfile
```
Zadaje cestu k priečinku, do ktorého sa budú zapisovať výsledky.
#### Nepovinné parametre
```
--uhol
```
Voliteľný pri filtry **4**, týmto parametrom zvolíme uhol otočenia, defaultna hodnota je **60** stupňov.
___
```
--gauss
```
Voliteľný pri filtry **2**, týmto parametrom zvolíme použitú maticu pri gaussovom filtry, defaultna hodnota je **99**. Pozor čislo musí byť nepárne.
___
```
--saltpepper
```
Voliteľný pri filtry **3**, týmto parametrom zvolíme hustotu salt-pepper filtra, defaultna hodnota je **5** tzn. 5%. 
___
```
--prekrytie
```
Voliteľný pri filtry **6**, týmto parametrom zvolíme percentuálne prekrytie, defaultna hodnota je **50** tzn. 50%. 

**Help**
```
main.py -h
```
```
main.py -help
```
Príklad výstupu:  
<img src="https://github.com/permmo/Generate-images/blob/master/Images/wiki/priklad.png" width="600">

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



