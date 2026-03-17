# Objectif
La semaine dernière j'ai fait plusieurs exercices de programmation du microcontrôleur. Cette page vise maintenant à créer la logique de contrôle et la structure du code pour la table élévatrice. Il sera ainsi plus rapide de mettre le système en place quand j'aurai les pièces hardware.

# Logique de contrôle
Le système lit les entrées des boutons et active l'actionneur en respectant les limites de sécurité (limit switch)

Règles : 
- Button UP --> Élévation du bureau
- Button DOWN --> abaissement du bureau
- Boutons relâchés --> arrêt du moteur
- Limit switches activées --> mouvement bloqué

# PIN mapping

| Function | Pico Pin |
|---|---|
| Button UP | GP14 |
| Button DOWN | GP13 |
| Motor UP | GP15 |
| Motor DOWN | GP16 |
| Limit switch top | GP17 |
| Limit switch bottom | GP18 |

# Code
Ce code simule l’utilisation de deux boutons pour commander le moteur en montée ou en descente. Les variables up_pressed et down_pressed servent à arrêter le moteur si les deux boutons sont appuyés en même temps.

```python
from machine import Pin
import time

button_up = Pin(14, Pin.IN, Pin.PULL_UP)
button_down = Pin(13, Pin.IN, Pin.PULL_UP)

motor_up = Pin(15, Pin.OUT)
motor_down = Pin(16, Pin.OUT)

while True:
    up_pressed = button_up.value()
    down_pressed = button_down.value()

    if up_pressed and down_pressed:
        motor_up.value(0)
        motor_down.value(0)

    elif up_pressed:
        motor_up.value(1)
        motor_down.value(0)

    elif down_pressed:
        motor_up.value(0)
        motor_down.value(1)

    else:
        motor_up.value(0)
        motor_down.value(0)
    time.sleep(0.01)
```
## Comportement attendu

| Situation | Résultat |
|---|---|
| Button UP pressé | Le moteur monte |
| Button DOWN pressé | Le moteur descend |
| Aucun bouton pressé | Le moteur s’arrête |
| Deux boutons pressés | Le moteur s’arrête |

# Simulation de ce code avec les LED du breadboard
J'utilise le code de la semaine dernière et ajoute les variables up_pressed et down_pressed pour empêcher la LED d'augmenter ou diminuer d'intensité quand les deux boutons sont appuyés

## Logique de sécurité

Avant d'exécuter une action, le programme vérifie l'état des deux boutons.

Règles :
- si les deux boutons sont activés en même temps, aucune action n'est exécutée
- si un seul bouton est activé, l'action correspondante est exécutée
- cela permet d'éviter les commandes contradictoires

```python
from machine import Pin, PWM
import time

button_up = Pin(14, Pin.IN, Pin.PULL_UP) # On attribue la Pin 14
button_down = Pin(13, Pin.IN, Pin.PULL_UP) # On attribue la Pin 13 au bouton down 

led = PWM(Pin(16))
led.freq(1000)

brightness = 0
step = 3000

while True:
    up_pressed = button_up.value()
    down_pressed = button_down.value()
    
    if up_pressed and down_pressed:
        pass
    # bouton pour augmenter
    elif up_pressed:
        brightness += step
        if brightness > 65535:
            brightness = 65535
        led.duty_u16(brightness)
        print("button_up activé, Luminosité :", brightness)
        time.sleep(0.2)   # anti-rebond simple + évite d'aller trop vite

    # bouton pour diminuer
    elif down_pressed:
        brightness -= step
        if brightness < 0:
            brightness = 0
        led.duty_u16(brightness)
        print("button_down activé, Luminosité :", brightness)
        time.sleep(0.2)

    time.sleep(0.01)
```
## Résultat
- LED augmente en appuyant sur button_up
- LED diminue en appuyant sur button_down
- LED conserve son intensité actuel quand les deux boutons sont appuyés
![20260316_102458](https://github.com/user-attachments/assets/6abb6bc8-173b-4203-bf05-f3069d1df1d8)

# Version structurée du code

Afin de rendre le programme plus clair et plus facile à modifier, les actions principales ont été séparées dans des fonctions.

Fonctions utilisées :
- `increase_brightness()` : augmente la luminosité de la LED
- `decrease_brightness()` : diminue la luminosité de la LED
- `no_action()` : n’exécute aucune action lorsque les deux boutons sont activés en même temps

Cette structure sera utile plus tard pour remplacer les fonctions de test par de vraies commandes de moteur :
- `increase_brightness()` pourra devenir `move_up()`
- `decrease_brightness()` pourra devenir `move_down()`
- `no_action()` pourra devenir `stop_motor()`

```python
from machine import Pin, PWM
import time

button_up = Pin(14, Pin.IN, Pin.PULL_UP) # On attribue la Pin 14
button_down = Pin(13, Pin.IN, Pin.PULL_UP) # On attribue la Pin 13 au bouton down 

led = PWM(Pin(16))
led.freq(1000)

brightness = 0
max_brightness = 65535
min_brightness = 0
step = 3000

def increase_brightness():
    global brightness
    brightness += step
    
    if brightness > max_brightness:
        brightness = max_brightness
    
    led.duty_u16(brightness)
    print("Luminosité augmentée :", brightness)
    
def decrease_brightness():
    global brightness
    brightness -= step

    if brightness < min_brightness:
        brightness = min_brightness

    led.duty_u16(brightness)
    print("Luminosité diminuée :", brightness)
    
def no_action():
    time.sleep(0.5)
    pass
    

while True:
    up_pressed = button_up.value()
    down_pressed = button_down.value()
    
    if up_pressed and down_pressed:
        no_action()
        
    
    elif up_pressed:
        increase_brightness()
        time.sleep(0.2)

    elif down_pressed:
        decrease_brightness()
        time.sleep(0.2)

    time.sleep(0.01)
```
# Version moteur

Après une première simulation avec la luminosité d’une LED, le code a été restructuré pour représenter plus clairement le comportement réel du système.

Les fonctions principales sont maintenant :
- `move_up()` : active le mouvement de montée
- `move_down()` : active le mouvement de descente
- `stop_motor()` : arrête le moteur

Cette structure est plus proche de l’architecture finale du projet, elle permettra plus tard de remplacer facilement les sorties simulées par les vraies connexions au H-bridge et à l’actionneur linéaire.

```python
from machine import Pin
import time

# Boutons
button_up = Pin(14, Pin.IN, Pin.PULL_UP)
button_down = Pin(13, Pin.IN, Pin.PULL_UP)

# Sorties simulant le moteur
motor_up = Pin(15, Pin.OUT)
motor_down = Pin(16, Pin.OUT)


def move_up():
    motor_up.value(1)
    motor_down.value(0)
    print("Moteur : montée")


def move_down():
    motor_up.value(0)
    motor_down.value(1)
    print("Moteur : descente")


def stop_motor():
    motor_up.value(0)
    motor_down.value(0)
    print("Moteur : arrêt")


while True:
    up_pressed = button_up.value()
    down_pressed = button_down.value()

    if up_pressed and down_pressed:
        stop_motor()

    elif up_pressed:
        move_up()

    elif down_pressed:
        move_down()

    else:
        stop_motor()

    time.sleep(0.01)
```

## Comportement attendu

| Bouton UP | Bouton DOWN | Action |
|---|---|---|
| 0 | 0 | arrêt |
| 1 | 0 | montée |
| 0 | 1 | descente |
| 1 | 1 | arrêt de sécurité |

# Ajout de limit switches

Règles :
- si le limit switch du haut est activé, le mouvement de montée est bloqué
- si le limit switch du bas est activé, le mouvement de descente est bloqué

## Pin mapping

| Function | Pico Pin |
|---|---|
| Button UP | GP14 |
| Button DOWN | GP13 |
| Motor UP | GP15 |
| Motor DOWN | GP16 |
| Limit switch top | GP17 |
| Limit switch bottom | GP18 |

## Logique de sécurité

| Condition | Action |
|---|---|
| Button UP + limit top inactif | monter |
| Button UP + limit top actif | arrêt |
| Button DOWN + limit bottom inactif | descendre |
| Button DOWN + limit bottom actif | arrêt |
| Deux boutons pressés | arrêt |
| Aucun bouton pressé | arrêt |

## Table de décision

| Button UP | Button DOWN | Limit top | Limit bottom | Action |
|---|---|---|---|---|
| 1 | 0 | 0 | X | montée |
| 1 | 0 | 1 | X | arrêt |
| 0 | 1 | X | 0 | descente |
| 0 | 1 | X | 1 | arrêt |
| 1 | 1 | X | X | arrêt |
| 0 | 0 | X | X | arrêt |

## Ajout de variable d'état "state"
Permet d'afficher un message que lorsque l'état change et donc éviter les actions répétés

## Code
```python
from machine import Pin
import time

button_up = Pin(14, Pin.IN, Pin.PULL_UP)
button_down = Pin(13, Pin.IN, Pin.PULL_UP)

limit_top = Pin(17, Pin.IN, Pin.PULL_UP)
limit_bottom = Pin(18, Pin.IN, Pin.PULL_UP)

motor_up = Pin(15, Pin.OUT)
motor_down = Pin(16, Pin.OUT)

state = "STOP"


def move_up():
    motor_up.value(1)
    motor_down.value(0)


def move_down():
    motor_up.value(0)
    motor_down.value(1)


def stop_motor():
    motor_up.value(0)
    motor_down.value(0)


while True:
    up_pressed = button_up.value()
    down_pressed = button_down.value()
    top_limit_active = limit_top.value()
    bottom_limit_active = limit_bottom.value()

    if up_pressed and down_pressed:
        new_state = "STOP"

    elif up_pressed and not top_limit_active:
        new_state = "UP"

    elif down_pressed and not bottom_limit_active:
        new_state = "DOWN"

    else:
        new_state = "STOP"

    if new_state != state:
        state = new_state

        if state == "UP":
            move_up()
            print("Moteur : montée")

        elif state == "DOWN":
            move_down()
            print("Moteur : descente")

        else:
            stop_motor()
            print("Moteur : arrêt")

    time.sleep(0.01)
```



