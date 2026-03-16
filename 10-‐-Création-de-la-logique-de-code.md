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
# Comportement attendu

| Situation | Résultat |
|---|---|
| Button UP pressé | Le moteur monte |
| Button DOWN pressé | Le moteur descend |
| Aucun bouton pressé | Le moteur s’arrête |
| Deux boutons pressés | Le moteur s’arrête |

## Simulation de ce code avec les LED du breadboard
J'utilise le code de la semaine dernière et ajoute les variables up_pressed et down_pressed pour empêcher la LED d'augmenter ou diminuer d'intensité quand les deux boutons sont appuyés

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



