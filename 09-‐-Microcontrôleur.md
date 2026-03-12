# Objectif
Cette page contient les exercices et apprentissages sur le microcontrôleur durant la semaine 9.

# Informations de base
## GPIO (General Purpose Input Output)
- Pin OUT → envoyer un signal
- Pin IN → lire un signal

## 3.3V vs 5V
Pico fonctionne en 3.3V logique

## GND
- référence commune
- tous les composants doivent partager le même GND

## Breadboard
- rails d'alimentation
- connexions internes

## Entrée vs sortie
- LED = sortie
- bouton = entrée

# Exercices GitHub SB Components
La compagnie SB components nous donne accès au respository Github permettant de se familiariser avec le breadboard et microcontrôleur.

## Fichier PicoBreadBoard.py
Ce fichier est fournit et il doit être transféré dans le microcontrôleur Pico W. Il sert surtout à simplifier l’utilisation du hardware (LED, buzzer, boutons).
Au lieu d’écrire le code bas niveau avec Pin() à chaque fois, ils ont créé des classes qui rendent le code plus propre et plus facile à utiliser. Ce qui permet aussi d'utiliser les exemples de codes qu'il fournissent.

### Se baser sur PicoBreadboard.py pour le projet
Le principe de ce fichier sera pratique dans le contexte de la table élévatrice. Je pourrais créer une classe : 
- Class Actuator()
  - extend()
  - retract()
  - stop()
Exemple : Desk.extend() ou  Desk.stop()

## Fichier Main.py
<img width="1035" height="622" alt="image" src="https://github.com/user-attachments/assets/59569a18-4937-4b25-b1a6-1179c54f972b" />

Ce code crée un objet de classe LED, BUTTON et BUZZER. Grâce aux bonne connexions sur le breadboard, la LED1 et le buzzer sont activée en appuyant sur le bouton 1. Sinon le terminal affiche : "Press Button 1".

## Comprendre comment utiliser les boutons
- Disons qu'on connecte Button1 à GP14 et on à ceci dans le code : button = Pin(14, Pin.IN, Pin.PULL_UP)
- Pin(numéro_pin, mode, résistance)
  - Pin.IN : Cela signifie que la pin est configurée en entrée (Input). Le microcontrôleur lit un signal au lieu d’en envoyer un.
  - Pin.PULL_UP : Cela active une résistance interne pull-up. La résistance sert à donner une valeur stable par défaut.

### Application pour les limit switches
limit_switch = Pin(12, Pin.IN, Pin.PULL_UP)

# Exercice utilisant PWM
Cet exercice permet d'expérimenter avec PWM en augmentant et baissant l'intensité d'une LED du breadboard.
```python
from machine import Pin, PWM
import time

led = PWM(Pin(15))
led.freq(1000) #1000 cycles par seconde, La pin va commuter ON / OFF 1000 fois par seconde

while True:

    for i in range(0,65025,500):
        led.duty_u16(i)
        time.sleep(0.01) #permet de voir la transition progressive sinon le changement serait instantané

    for i in range(65025,0,-500):
        led.duty_u16(i)
        time.sleep(0.01) 
```
## Résulat
La LED augmente graduellement en intensité j'usqu'à atteindre le maximum et ensuite réduit graduellement en intensité j'usqu'à être éteinte.

Fonctionnement : 
- Le mode PWM est activée sur la Pin 15, Pin15-> signal PWM, pas seulement 0 ou 1
- La PIN va passer de ON à OFF 1000 fois par seconde donnant l'impression que la LED augmente graduellement en luminosité
- La LED va incrémenter de 0 à 65025 par bonds de 500.
- led.duty_u16(i) -> (pico utilise 16 bits)

