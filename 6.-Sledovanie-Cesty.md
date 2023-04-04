Celý proces sledovania čiary dronom Tello pomocou počítačového videnia je zložitý a závisí na mnohých faktoroch, ako napríklad kvalite obrazu, osvetlení prostredia a rýchlosti pohybu drona.
Naprogramovanie pohybu drona po čiare môžeme rozdeliť na 4 hlavné časti.

1, Získanie obrazu z kamery drona : 
```
me = tello.Tello()
me.connect()
me.streamon()

while True:
    img = me.get_frame_read().frame
    img = cv2.resize(img, (480, 360))
    img = cv2.flip(img, 0) #obraz treba kvôli zrkadielku otočiť
```

2, Detekcia čiary : 

Keďže je čiara čiernej farby, využijeme [trackbar.py](https://github.com/RoboCup-Junior-Slovensko/softverova-podpora/blob/master/drone-robocup2023/trackbar-HSV/trackbar_tello_realtime.py) pre odhalenie hodnôt HSV potrebných na rozoznávanie čiary. Postup thresholdovania je taký ako pri ilustračnom kóde [color-threshold.py](https://github.com/RoboCup-Junior-Slovensko/softverova-podpora/blob/master/drone-robocup2023/color-recognition/color_threshold.py)


3, Pohyb drona - logika : 

Prvý dôležitý bod k úspechu je zistenie stredu čiary našej cestičky. Najprv si pomocou OpenCV funkcie ``cv2.findContours()`` uložíme kontúry aktuálneho frameu (na ktorom už máme aplikovaný threshold farby čiary). Teraz si zistíme kontúru s najväčšou plochou aktuálneho frameu, pomôcka : 
```
biggest = max(contours, key=cv2.contourArea)
```


Teraz sa nám hodí šikovná funkcia knižnice OpenCV : ``cv2.boundingRect()`` - ohraničujúci obdĺžnik kontúry. Ohraničujúci obdĺžnik je potom najmenší obdĺžnik, ktorý úplne obklopuje kontúru. Funkcia cv2.boundingRect() berie ako vstupný parameter kontúru, pre ktorú chceme ohraničujúci obdĺžnik vypočítať. Návratovou hodnotou funkcie je n-tica (x,y,w,h), kde (x,y) sú súradnice ľavého horného rohu ohraničujúceho obdĺžnika (w,h) sú jeho šírka a výška. Z poskytnutých informácií potom už jednoducho vieme vypočítať stred čiary.

<p align="center">Bounding rectangles</p>
<p align="center">
  <img width="460" height="280" src="https://github.com/RoboCup-Junior-Slovensko/softverova-podpora/blob/master/wiki_assets/bounding_rect.png">
</p>

Pre úspešný pohyb drona pozdĺž čiary sú dôležité dva princípy, a to sú translácia a rotácia.

3a, Pohyb drona - Translácia (pohyb vľavo/vpravo) : 

Výpočet hodnôt pre pohyb drona do strán je pomerne jednoduchý. Všetko čo potrebujeme zistiť je kde v obraze sa rozoznávaná kontúra nachádza. Na jednoduchý vzorec ktorým zistíme kladné alebo záporné číslo pre správny pohyb drona do strán už verím že prídete sami :). 
Pomôcka : výsledok ešte celočíselne vydelte nejakou konštantou (napr. 2) pre zjemnenie citlivosti pohybu do strán, nech dron nelieta kade tade. Taktiež asi bude vhodné nejakým spôsobom vytvoriť interval, z ktorého budú hodnoty pohybu do strán akceptované (aby dronovi neprišlo ako argument nejakým spôsobom priveľké číslo, napr -30, to by letel vľavo prirýchlo...)


3b, Pohyb drona - Rotácia 

Rotácia drona je zaujímavejšia. Možno poznáte princíp, na ktorom funguje klasický line-follower (vtipne vyzerajúce autíčko so senzormi), ale pre rýchle vysvetlenie : 

<p align="center">Line-follower</p>
<p align="center">
  <img width="720" height="280" src="https://github.com/RoboCup-Junior-Slovensko/softverova-podpora/blob/master/wiki_assets/line_follow.png">
</p>

Line-follower má vpredu zabudované senzory. Podľa toho ktorým senzorom line-follower cestičku deteguje, na tú stranu sa natáča. Na podobnom princípe bude fungovať aj náš dron. Ako prvý krok bude si nejak rozumne rozdeliť obraz na virtuálne "senzory". Na rozdelenie obrazu na menšie horizontálne segmenty sa nám hodí funkcia knižnice numpy : ``np.hsplit()``, ktorá berie ako argumenty frame a počet požadovaných segmentov. Následne bude treba vymyslieť nejaký algoritmus, ktorý bude vyhodnocovať v ktorom segmente sa nachádza značná časť cesty. Daný algoritmus môže vyzerať napríklad takto : 
```

segmenty = np.hsplit(aktualny_frame, počet_segmentov)
pixels_of_one_sensor = (šírka_frameu // počet_segmentov) * výška_frameu

for s in segmenty:
tu sa treba zamyslieť, aký by bol vhodný spôsob na zistenie, ktoré zo senzorov sú "aktivované",
teda v ktorej/ktorých častiach obrazu sa čiara nachádza. Pomôcka : na zistenie aktívnych pixelov
vo frame sa celkom hodí funkcia knižnice OpenCV cv2.countNonZero(chceny_frame) - funkcia vracia int.
S touto informáciou je potom už aktivácia senzorov jednoduchá. Už len treba doladiť, aby bol senzor
aktívny vtedy a len vtedy, keď je nenulových pixelov isté % daného segmentu.
```


Keď už budete mať získané hodnoty pohybu vľavo a vpravo aj rotácie, ostáva to už len nejakým spôsobom pekne spojiť. Majte taktiež na mysli, že je dôležité to s rýchlosťou letu drona neprehnať. Ak je uhol zákruty väčší, bude asi vhodné pohyb drona vpred zmierniť a taktiež hodnotu rotácie drona zvýšiť, hranie sa a nájdenie správnych hodnôt už však nechávam na Vás.

Good luck :).