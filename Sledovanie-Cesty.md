Celý proces sledovania čiary dronom Tello pomocou počítačového videnia je zložitý a závisí na mnohých faktoroch, ako napríklad kvalite obrazu, osvetlení prostredia a rýchlosti pohybu drona.
Naprogramovanie pohybu drona po čiare môžeme rozdeliť na 4 hlavné časti.
1, Získanie obrazu z kamery drona 
```
me = tello.Tello()
me.connect()
me.streamon()

while True:
    img = me.get_frame_read().frame
    img = cv2.resize(img, (480, 360))
    img = cv2.flip(img, 0) #obraz treba kvoli zrkadielku otocit
```

2, Detekcia čiary
Keďže je čiara čiernej farby, využijeme [trackbar.py](https://github.com/RoboCup-Junior-Slovensko/softverova-podpora/blob/master/drone-robocup2023/trackbar-HSV/trackbar_tello_realtime.py) pre odhalenie hodnôt HSV potrebných na rozoznávanie čiary. Postup thresholdovania je taký ako pri ilustračnom kóde [color-threshold.py](https://github.com/RoboCup-Junior-Slovensko/softverova-podpora/blob/master/drone-robocup2023/color-recognition/color_threshold.py)



3, Pohyb drona : Translácia (pohyb vľavo/vpravo)