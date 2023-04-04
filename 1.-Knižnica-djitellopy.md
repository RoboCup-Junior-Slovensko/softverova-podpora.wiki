Knižnica djitellopy je v podstate rozšírením oficiálnej SDK pre dron Tello v jazyku Python a obsahuje funkcie na ovládanie drona, získanie stavu drona, získanie obrazu z kamery drona a ďalšie užitočné funkcie. V tejto časti si ukážeme najdôležitejšie funkcionality drona Tello pre úspešné naprogramovanie úlohy. 


Dron Tello                 |  Držiak na zdrkadielko pre umožnenie skenovania zeme 
:-------------------------:|:-------------------------:
<img width="720" height="360" src="https://github.com/RoboCup-Junior-Slovensko/softverova-podpora/blob/master/wiki_assets/tello.jpg">  |  <img width="720" height="360" src="https://github.com/RoboCup-Junior-Slovensko/softverova-podpora/blob/master/wiki_assets/mirror_clip.jpg">


Pre úspešné splnenie úlohy budete potrebovať aj držiak na zrkadlo, ktorý si môžete vytlačiť na 3d tlačiarni. [Link na návrh](https://www.thingiverse.com/thing:4488454)

Na začiatku musíme naimportovať knižnicu pre prácu s dronom Tello : 
```
from djitellopy import tello
```

Následovne môžeme vytvoriť inštanciu Triedy pre drona : 
```
tello = tello.Tello()
```

Potom sa pripojíme na drona pomocou ```tello.connect()```, a sme pripravení na prácu s dronom. Ďalšie funkcie :

```takeoff()``` - vzlet drona Tello

```land()``` - pristátie drona Tello

```move_forward(distance)``` - pohyb drona dopredu o určitú vzdialenosť

```move_backward(distance)``` - pohyb drona dozadu o určitú vzdialenosť

```move_left(distance)``` - pohyb drona doľava o určitú vzdialenosť

```move_right(distance)``` - pohyb drona  doprava o určitú vzdialenosť

```move_up(distance)``` - pohyb drona nahor o určitú vzdialenosť

```move_down(distance)``` - pohyb drona nadol o určitú vzdialenosť

```rotate_cw(angle)``` - otočenie drona o určitý uhol v smere hodinových ručičiek

```rotate_ccw(angle)``` - otočenie drona o určitý uhol v protismere hodinových ručičiek

```get_height()``` - metóda, ktorá slúži na získanie informácií o výške dronu Tello

Ako ste si mohli všimnúť, predošle funkcie napevno zadávajú dronovi o akú vzialenosť sa má posúvať. Pohyb drona pri našom zadaní však silno odporúčam riešiť nasledovnou funkciou : 
```
tello.send_rc_control(left_right_velocity, forward_backward_velocity, up_down_velocity, yaw_velocity)
```

 - slúži na manuálne ovládanie dronu Tello pomocou diaľkového ovládača. Táto funkcia umožňuje poslať priamo do dronu Tello príkazy na ovládanie motora, rýchlosti, výšky a rotácie

Argumenty funkcie sú nasledovne : 

* left_right_velocity reprezentuje rýchlosť otočenia doľava alebo doprava, 
* forward_backward_velocity reprezentuje rýchlosť pohybu dopredu alebo dozadu, 
* up_down_velocity reprezentuje rýchlosť pohybu nahor alebo nadol, 
* yaw_velocity  reprezentuje rýchlosť rotácie v smere hodinových ručičiek alebo proti smeru hodinových ručičiek.

Každý parameter môže nadobúdať hodnotu v rozsahu od -100 po 100 (minusove hodnoty predstavujú smery dolava, dozadu a nadol, plusové opak). Táto funkcia sa dá použiť v kombinácii s volaním funkcie knižnice time - sleep(počet_sekund).


Jednoduchá ukážka, ktorú si môžete sami vyskúšať : 

```
from djitellopy import Tello
import time

# pripojenie sa na drona
tello = Tello()
tello.connect()

# vzlietnutie
tello.takeoff()

# pohyb drona spolu s volaním funkcie sleep(3), sposobí, že dron poletí vpred po dobu 3 sekúnd
tello.send_rc_control(0, 50, 0, 0)
time.sleep(3)

# zastavenie drona
tello.send_rc_control(0, 0, 0, 0)

# pristátie
tello.land()

``` 


