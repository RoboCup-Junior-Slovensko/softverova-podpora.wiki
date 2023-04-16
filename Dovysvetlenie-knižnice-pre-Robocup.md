# [Action.py](https://github.com/RoboCup-Junior-Slovensko/softverova-podpora/blob/master/drone-robocup2023/drone-library-v1/Action.py)
- Súbor s triedami ktoré majú všetky spoločnú metódu vykonaj(). Niektoré už sú ready to go, zvyšné musíte doprogramovať vy :). Navrhnuté 
SÚBOR S TRIEDAMI KTORÉ MAJÚ VŠETKY SPOLOČNÚ FUNKCIU vykonaj(). NIEKTORÉ UŽ SÚ NAPROGRAMOVANÉ, ZVYŠOK JE NA VÁS.
- Implementáciu nájdete v súbore [PathFollower.py](https://github.com/RoboCup-Junior-Slovensko/softverova-podpora/blob/master/drone-robocup2023/drone-library-v1/PathFollower.py)

# [Altitude.py](https://github.com/RoboCup-Junior-Slovensko/softverova-podpora/blob/master/drone-robocup2023/drone-library-v1/Altitude.py)
- Obsahuje triedu Altitude
- Pomocná enumeračná trieda, slúži na zadefinovanie výšok v ktorých má dron letieť.

# [Maskmaker.py](https://github.com/RoboCup-Junior-Slovensko/softverova-podpora/blob/master/drone-robocup2023/drone-library-v1/MaskMaker.py)
- Obsahuje triedu MaskMaker
- Trieda so statickými metódami na vytváranie masiek. 
- HSV intervaly pre farby si treba pozisťovať pomocou [skriptu hsv_trackbar_tello_realtime.py](https://github.com/RoboCup-Junior-Slovensko/softverova-podpora/blob/master/drone-robocup2023/drone-library-v1/hsv_trackbar_tello_realtime.py)

# [Movement.py](https://github.com/RoboCup-Junior-Slovensko/softverova-podpora/blob/master/drone-robocup2023/drone-library-v1/Movement.py)
- Obsahuje triedu Movement
- Trieda ktorá má na starosti držanie aktuálnych dát o pohybe drona/špeciálnych úkonoch drona

# [Pathfollower.py](https://github.com/RoboCup-Junior-Slovensko/softverova-podpora/blob/master/drone-robocup2023/drone-library-v1/PathFollower.py)
- Obsahuje triedu PathFollower
- "Hlavná trieda" kostry. Slúži na komunikáciu s dronom, posielanie potrebných commandov atd. Obsahuje inštanciu [Shaperecognizera](https://github.com/RoboCup-Junior-Slovensko/softverova-podpora/blob/master/drone-robocup2023/drone-library-v1/ShapeRecognizer.py), [Pathrecordera](https://github.com/RoboCup-Junior-Slovensko/softverova-podpora/blob/master/drone-robocup2023/drone-library-v1/PathRecorder.py) a [triedy ktora drží aktuálne dáta o pohybe - Movement](https://github.com/RoboCup-Junior-Slovensko/softverova-podpora/blob/master/drone-robocup2023/drone-library-v1/Movement.py). 
- Predprogramovaná je metóda  ```check_recognized_shapes(self)```, ktorá v inštancii Recognizera skontroluje koľkokrát bol ktorý geometrický útvar rozoznaný, podľa čoho ak je nejaká podmienka splnená, tak zavolá metódu vykonaj() prislúchajúcej aktivite. 
- Metóda ```send_commands(self)``` odošle dronovi informácie o pohybe uložené v inštancii triedy Movement. 
- Metóda ```set_movement(self, orig)``` nie je naprogramovaná, je to na Vás. Parameter orig predstavuje aktuálny frame ktorý dron dostal. 

# [PathRecorder.py](https://github.com/RoboCup-Junior-Slovensko/softverova-podpora/blob/master/drone-robocup2023/drone-library-v1/PathRecorder.py)
- Obsahuje triedu PathRecorder
- Trieda slúžiaca na ukladanie videa zo steamu (obraz je už aj správe flipovaný). Metódy start a stop spustia/ukončia paralelný thread pre ukladanie frameov. Tu netreba nič programovať, len správne využiť :)

# [Shape.py](https://github.com/RoboCup-Junior-Slovensko/softverova-podpora/blob/master/drone-robocup2023/drone-library-v1/Shape.py)
- Obsahuje triedy Shape, Quadriliteral, Triangle, Circle
- Abstraktná trieda Shape : obsahuje preprogramovanú metódu ```is_in_frame(masked_frame)```, ktorá vyhodnotí pre daný útvar podľa počtu uhlov, či sa v danom frame nachádza. masked_frame atribút je daný frame s už aplikovanou maskou pre nejakú farbu. Z triedy Shape dedia geometrické útvary Quadriliteral, Triangle a Circle. 

# [ShapeRecognizer.py](https://github.com/RoboCup-Junior-Slovensko/softverova-podpora/edit/master/drone-robocup2023/drone-library-v1/ShapeRecognizer.py)
- Obsahuje triedu ShapeRecognizer
- Trieda má predpripravené atribúty, ktoré môžete využívať (napríklad pole útvarov self.shapes, ktorým môžeme cykliť a volať nejakú metódu každého útvaru ;) ...)
- self.recognized_shapes_counters je slovník, kde kľúče predstavujú Farbu + o aký útvar ide, a hodnota je počítadlo. Toto sa bude hodiť pri vyhodnocovaní, kedy sa má zavolať aká akcia drona. 
- Metóda ```clear_recog_shapes(self)``` vynuluje aktuálne počítadla v slovníku. 
- Doprogramovanie metódy ```evaluate_frame(self, frame)``` je už na Vás. Popis čo by asi metóda mohla robiť nájdete v kóde.

# [skript na odhalenie potrebných HSV hodnôt](https://github.com/RoboCup-Junior-Slovensko/softverova-podpora/blob/master/drone-robocup2023/drone-library-v1/hsv_trackbar_tello_realtime.py)
- po spustení skriptu sa Vám zobrazia dve dialogové okná. Jedno obsahuje trackbary na úpravy hodnôt HSV, druhé aktuálny obraz ktorý sa v cykle dostáva z drona Tello

# [main.py](https://github.com/RoboCup-Junior-Slovensko/softverova-podpora/blob/master/drone-robocup2023/drone-library-v1/main.py)
- Python súbor, ktorý budete spúšťať

# [utils.py](https://github.com/RoboCup-Junior-Slovensko/softverova-podpora/blob/master/drone-robocup2023/drone-library-v1/utils.py)
- Súbor so šikovnými pomocnými funkciami, ktoré sa Vám pri programovaní budú určite hodiť.



