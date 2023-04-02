Rozpoznávanie farieb v OpenCV môže byť použité v mnohých aplikáciách, ako napríklad v robotike, autonómnych vozidlách, alebo v medicínskych aplikáciách. OpenCV ponúka množstvo funkcií, ktoré umožňujú efektívne spracovanie obrazu a rozpoznávanie farieb, čo robí túto knižnicu významným nástrojom pre počítačové videnie. Pre konverziu farieb medzi rôznymi modelmi farieb sa používajú funkcie, ako napríklad cvtColor, ktorá umožňuje konvertovať obrazy z jedného farebného priestoru do iného. 

Postup získania žiadanej farby je nasledovný : 
1. Zadáme HSV hranice danej farby ktorú chceme rozoznávať (za využitia knižnice numpy) 

```
red_lower1 = np.array([0, 50, 50])
red_upper1 = np.array([10, 255, 255])
red_lower2 = np.array([170, 50, 50])
red_upper2 = np.array([180, 255, 255])  <- príklad hraníc pre červenú farbu
```

2. V cykle získavame obraz, či už sa jedná o obraz z drona alebo kamery : 
```
cap = cv2.VideoCapture(0)

while True:

    f, img = cap.read() <- vv premennej img máme aktuálne načítaný jeden frame ktorý môžeme ďalej spracovávať.
```

3. Využijeme konverziu farieb z RGB do HSV. Aby sme prekonvertovaný frame dostali, využijeme openCV funkciu cvtColor(). Táto funkcia má dva argumenty, prvý argument je frame ktorý chceme konvertovať, druhý je konkrétna forma konverzie ktorú požadujeme. Celý príklad konverzie : 

```
hsv = cv2.cvtColor(img, cv2.COLOR_BGR2HSV)
```

4. Vytvoríme masku/masky pre farbu ktorú chceme vyhľadávať v obraze, využijeme funkciu openCV inRange(). Táto funkcia má tri argumenty. Prvý argument je konverzia (v našom prípade to čo sme načítali do premennej hsv), druhý a tretí argument sú spodné a horné ohraničenie farby (thresholdy). Keďže ale ako si môžete všimnúť, červená farba pokrýva hue hodnoty 0-10 ale zároveň 170-180, takže nám treba vytvoriť dve masky ktoré spojíme do finálnej.

<p align="center">Thresholdovanie obrázku pre červenú farbu</p>
<p align="center">
  <img width="650" height="280" src="https://github.com/RoboCup-Junior-Slovensko/softverova-podpora/blob/master/wiki_assets/red_mask.png">
</p>

5. Dilatácia a erózia : 
Funkcia cv2.dilate() vykonáva dilatáciu obrazu. Dilatácia spočíva v tom, že každý pixel obrazu je nahradený maximálnou hodnotou z jeho susedov. Tento proces sa opakuje pre každý pixel v obraze. Dilatácia zväčšuje objekty v obraze a zvyšuje ich plochu.

Funkcia cv2.erode() na druhej strane vykonáva eróziu obrazu. Erózia spočíva v tom, že každý pixel obrazu je nahradený minimálnou hodnotou z jeho susedov. Tento proces sa opakuje pre každý pixel v obraze. Erózia zmenšuje objekty v obraze a znižuje ich plochu.

Obidve funkcie, cv2.dilate() aj cv2.erode(), sú základom pre mnohé ďalšie morfologické operácie, ktoré sa používajú v počítačovom videní. Napríklad, kombinácia dilatácie a erózie, nazývaná otvorenie a zatvorenie, môže byť použitá na odstránenie šumu z obrázka, oddelenie objektov a zvýraznenie hraníc. Prvý argument oboch funkcií je maska, druhý je kernel (malá matematická matica, ktorá sa používa na spracovanie obrazu, [viac o kernele](https://en.wikipedia.org/wiki/Kernel_(image_processing))), tretí argument je dobrovoľný, zadáva počet iterácií dilatácie alebo erózie - príklad využitia je v kóde [color_threshold.py](https://github.com/RoboCup-Junior-Slovensko/softverova-podpora/blob/master/drone-robocup2023/color-recognition/color_threshold.py).

<p align="center">Erózia a dilatácia</p>
<p align="center">
  <img width="650" height="280" src="https://github.com/RoboCup-Junior-Slovensko/softverova-podpora/blob/master/wiki_assets/erode_dilate.jpg">
</p>



6. Funkcia cv2.bitwise_and() aplikuje binárnu logickú operáciu "AND" na každý pixel frameu podľa našej masky.

7. cv2.imshow() -> Funkcia má dva argumenty: prvý argument je string ktorý predstavuje názov okna, ktoré bude zobrazené, a druhý argument je objekt obrázka, ktorý sa má zobraziť.

