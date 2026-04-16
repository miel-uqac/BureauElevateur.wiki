## 1. Objectif

L’objectif de cette phase du projet est de valider le fonctionnement complet du système de contrôle de l'actionneur linéaire à l’aide du microcontrôleur et du module H-bridge.

Le système doit permettre :
- le contrôle de la montée et de la descente de l’actionneur
- un arrêt immédiat lors du relâchement des boutons
- une logique de sécurité lorsque deux boutons sont pressés simultanément

## 2. Matériel utilisé

- Microcontrôleur : Raspberry Pi Pico
- Module de puissance : H-bridge MOT-L298-4
- Actionneur linéaire 12V
- Alimentation : Rigol DP831 (12V, 2A)
- Breadboard avec boutons intégrés
- Fils de connexion

## 3. Méthodologie

Les tests ont été réalisés de manière progressive afin d’isoler les différentes sources potentielles d’erreur :

1. Validation des entrées (boutons)
2. Validation de la logique logicielle
3. Ajout de l’alimentation moteur
4. Tests de commande du H-bridge
5. Analyse du comportement électrique
6. Identification et correction du problème

## 4. Tests réalisés

### 4.1 Test logique sans alimentation moteur

**Objectif :** valider le code de contrôle sans activer le moteur.

- Connexion du microcontrôleur au H-bridge (sans 12V)
- Vérification des états (extend, retract, stop)

**Résultat :**
- Le code fonctionne correctement
- Les transitions logiques sont valides

### 4.2 Test avec alimentation 12V (échec)

**Objectif :** activer l’actionneur via le H-bridge.

**Configuration :**
- Alimentation 12V connectée au H-bridge
- Pin 5V du H-bridge connecté au 5V du microcontrôleur

**Résultat :**
- Aucun mouvement de l’actionneur
- Courant mesuré très faible (environ 0.03 à 0.04 A)
- LED du module allumée

**Analyse :**
- Le module est alimenté
- La logique ne semble pas activer le pont en H

### 4.3 Analyse du courant

**Observation :**
- Courant stable à environ 0.04 A
- Aucun pic lors des commandes

**Conclusion :**
- Le moteur n’est pas alimenté

### 4.4 Identification du problème

**Modification apportée :**
- Connexion du pin "5V" du H-bridge au 3.3V du microcontrôleur
- Au lieu du 5V

**Résultat :**
- L’actionneur fonctionne correctement
- Réponse aux commandes du microcontrôleur
- Augmentation du courant lors du mouvement

## 6. Branchement final

<img width="1381" height="901" alt="image" src="https://github.com/user-attachments/assets/4891e232-6003-4623-b430-08a2127a0f92" />


### 6.1 Alimentation

- 12V → borne positive du H-bridge
- GND → borne négative du H-bridge

### 6.2 Actionneur

- Fil 1 → OUT1
- Fil 2 → OUT2

### 6.3 Connexions logiques

| Microcontrôleur | H-bridge |
|----------------|----------|
| 3.3V           | 5V       |
| GND            | GND      |
| GP16           | PWM1     |
| GP17           | IN1      |
| GP18           | IN2      |

### 6.4 Boutons

| Bouton | Pin Pico |
|--------|---------|
| UP     | GP13    |
| DOWN   | GP14    |

## 7. Code final

```python
from machine import Pin
import time

button_up = Pin(13, Pin.IN, Pin.PULL_UP)
button_down = Pin(14, Pin.IN, Pin.PULL_UP)

ena = Pin(16, Pin.OUT)
in1 = Pin(17, Pin.OUT)
in2 = Pin(18, Pin.OUT)

def stop():
    ena.value(0)
    in1.value(0)
    in2.value(0)

def extend():
    ena.value(1)
    in1.value(1)
    in2.value(0)

def retract():
    ena.value(1)
    in1.value(0)
    in2.value(1)

while True:
    up = not button_up.value()
    down = not button_down.value()

    if up and down:
        stop()
    elif up:
        extend()
    elif down:
        retract()
    else:
        stop()

    time.sleep(0.01)
```

## Tutoriel utile à la compréhension du branchement
[Linear Actuator Arduino Control using L298N Motor Control Board](https://youtu.be/qLltghqVrvI?si=mmsAY5aQR5qzQ5Yi)

- 

[Controlling a linear actuator with an Arduino and motor driver](https://youtu.be/qlKOU57Vi2M?si=m2_085aDVuJwMPWM)

- Ce tutoriel utilise un microcontrôleur Arduino mais les principes de branchement restent similaires à celles appliqué au projet
