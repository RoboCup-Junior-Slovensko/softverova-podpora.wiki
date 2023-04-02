Logika za zisťovaním kontúr z obrazu je nasledovná : 
Podobne ako pri získavaní konkrétnej farby z obrazu thresholdami, v cykle získavame aktuálny frame obrazu a pracujeme s ním : 
```
cap = cv2.VideoCapture(0)
while True:

    f, img = cap.read() #v premennej img je načítaný aktuálny frame
```

Nasledujú dôležité tri kroky úprav obrazu. Najprv sa farebný obrázok prevedie na obraz v odtieňoch šedi pomocou funkcie cv2.cvtColor() s parametrom cv2.COLOR_BGR2GRAY.
```
cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
```

<p align="center">Grayscaling obrázku </p>
<p align="center">
  <img width="460" height="280" src="https://github.com/RoboCup-Junior-Slovensko/softverova-podpora/blob/master/wiki_assets/grayscale.png">
</p>

Následne sa na tento obraz sa aplikuje jemné rozmazanie pomocou funkcie cv2.GaussianBlur() s veľkosťou [kernelu](https://en.wikipedia.org/wiki/Kernel_(image_processing)) (x,y) a hodnotou sigmaX = z. #čím väčšia hodnota sigmaX a čim väčší kernel zadefinujeme, tým je rozmazanie nášho transformovaného obrazu výraznejšie. GaussianBlur sa využíva ako sme už spomenuli na rozmazanie obrazu z dôvodu odstránenia mnohých nepotrebných detailov obrazu pre uľahčenie nasledujúcich úprav.

<p align="center">Rozmazanie obrázku </p>
<p align="center">
  <img width="460" height="280" src="https://github.com/RoboCup-Junior-Slovensko/softverova-podpora/blob/master/wiki_assets/gauss.png">
</p>

Funkcia cv2.Canny sa aplikuje na obrázok s predspracovaním pomocou funkcie cv2.GaussianBlur. Následne funkcia aplikuje Canny edge detection algoritmus na takto upravený obraz. (viac info tu : https://en.wikipedia.org/wiki/Canny_edge_detector)

<p align="center">Canny edge detection </p>
<p align="center">
  <img width="460" height="280" src="https://github.com/RoboCup-Junior-Slovensko/softverova-podpora/blob/master/wiki_assets/canny_edge.png">
</p>

potrebné 3 parametre cv2.Canny() sú : 
* img: vstupný obrázok
* threshold1: dolná hranica hodnotenia hrán
* threshold2: horná hranica hodnotenia hrán

Funkcia cv2.Canny vracia binárny obrázok, v ktorom sú biele pixely na miestach detegovaných hrán a čierne pixely inde. Tento výstupný obrázok sa následne používa na detekciu a zakresľovanie kontúr v pôvodnom obrázku.

V ďalšom kroku sa použije funkcia cv2.findContours() na nájdenie kontúr v obraze. 
Táto funkcia berie tri hlavné argumenty a to : 

* image: binárny obrázok, v ktorom sa hľadajú kontúry (Canny verzia obrazu)
* mode: režim hľadania kontúr. Môže byť cv2.RETR_EXTERNAL, cv2.RETR_LIST, cv2.RETR_CCOMP, alebo cv2.RETR_TREE.
* method: metóda aproximácie kontúr. Môže byť cv2.CHAIN_APPROX_NONE, cv2.CHAIN_APPROX_SIMPLE, cv2.CHAIN_APPROX_TC89_L1, alebo cv2.CHAIN_APPROX_TC89_KCOS. (odporúčam RETR_EXTERNAL a CHAIN_APPROX_NONE)
Funkcia cv2.findContours() vracia list kontúr a hierarchiu, ktorá určuje vzťahy medzi kontúrami. Každá kontúra je reprezentovaná ako list bodov a každý bod je reprezentovaný ako dvojica súradníc.

Po nájdení kontúr sa môžu ďalej použiť na rôzne účely, ako napríklad na zakreslenie hraničnej čiary objektu alebo na výpočet jeho vlastností, ako je plocha, stred útvaru alebo obvod.

Výpočet plochy je veľmi praktická vec. Funkcia cv2.contourArea() vracia hodnotu vypočítanej plochy kontúry v pixeloch. Nejakými podmienkami vieme za pomoci tejto funkcie docieliť, že náš program na rozoznávanie objektov sa ozaj bude venovať len tým, ktoré majú istú plochu a nie sú to len malé nedokonalosti spracovávania obrazu.

Veľmi dôležitá funkcia knižnice OpenCV je funkcia cv2.approxPolyDP(). Funkcia slúži na aproximáciu polygonálnej krivky, ktorá je reprezentovaná ako séria bodov.

Parametre funkcie cv2.approxPolyDP() sú vstupná krivka (zvyčajne kontúra), presnosť aproximácie a boolean hodnota, ktorá určuje, či výsledok aproximácie má byť uzatvorený polygón. (Pre lepšiu predstavu odporúčam si pozrie ukážku [color-recognition/color_threshold.py](https://github.com/RoboCup-Junior-Slovensko/softverova-podpora/blob/master/drone-robocup2023/color-recognition/color_threshold.py)). Táto nová kontúra, ktorú funkcia vracia môže mať menej bodov ako tá pôvodná, pretože funkcia odstraňuje zbytočné body, pričom zachováva celkový tvar krivky. Keďže je výstup tejto funkcie pole bodov, vieme ju veľmi prakticky využiť na zistenie o aký n-uholník sa jedná.

<p align="center">Rozoznávanie konkrétnych farebných objektov -> kombinácia thresholdovania farieb a kontúrovania</p>
<p align="center">
  <img width="1000" height="400" src="https://github.com/RoboCup-Junior-Slovensko/softverova-podpora/blob/master/drone-robocup2023/ukazka_rozoznavaniefarbenychobj.png">
</p>