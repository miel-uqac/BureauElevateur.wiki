## GPIO (General Purpose Input Output)

Les GPIO sont les broches physiques du microcontrôleur permettant de lire ou envoyer un signal.

## Création d’un Pin

```python
from machine import Pin

led = Pin(18, Pin.OUT)      # Sortie
button = Pin(16, Pin.IN)    # Entrée

Pin.PULL_UP  # résistance interne vers 3.3V
Pin.PULL_DOWN # résistance interne vers GND
```

## Value
Lire ou écrire l'état logique d'un pin

```python
led.value(1)   # Allumer
led.value(0)   # Éteindre

button.value() # Retourne 0 ou 1
```

## Toggle
Inverse l’état actuel d’un pin.

```python
led.toggle()
```

## PWM (Pulse Width Modulation)
Permet de contrôler :
- Intensité d’une LED
- Vitesse d’un moteur
- Simulation d’un signal analogique

```python
from machine import PWM

pwm = PWM(Pin(18))
pwm.freq(1000) # fréquence du signal
pwm.duty_u16(32768)  # Rapport cyclique : valeur entre 0 et 65535
```

## Gestion du temps
sleep() bloque l’exécution du programme.
```python
import utime

utime.sleep(1)       # Pause en secondes
utime.sleep_ms(100)  # Pause en millisecondes
```

## Boucle infini
Un microcontrôleur exécute généralement un programme en continu.

```python
while True:
    pass

```

## ADC (Analog to Digital Converter)
L’ADC permet de lire une tension analogique (entre 0V et 3.3V) et de la convertir en valeur numérique.

**Cas d'utilisation probable :** Potentiomètre

```python
from machine import ADC

adc = ADC(26)
valeur = adc.read_u16()

```