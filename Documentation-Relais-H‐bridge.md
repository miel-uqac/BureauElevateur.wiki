# Objectif de la page
Cette page à pour but de documenter les aspects importants pour le choix du H-bridge ou relais moteur qui sera utiliser comme lien entre le microcontrôleur et l'actionneur linéaire pour permettre d'inverser la polarité et de fournir la puissance nécessaire pour le bon fonctionnement de l'actionneur.


# Caractéristiques d'un H-Bridge
- GND (Ground) : La référence 0V du circuit.
  - Le GND du H-bridge doit être connecté au GND du Raspberry Pi Pico
- Direction : Il permet d'inverser le sens de rotation d'un moteur DC.
- Vitesse : La vitesse peut être contrôlée en utilisant la modulation de largeur d'impulsion (PWM).

# Fonctionnement d'un H-Bridge

[Source](https://www.modularcircuits.com/blog/articles/h-bridge-secrets/h-bridges-the-basics/)

Le mode de fonctionnement de base d’un pont en H est assez simple : si Q1 et Q4 sont activés, la borne gauche du moteur sera connectée à l’alimentation, tandis que la borne droite sera connectée au "ground". Le courant commence alors à circuler à travers le moteur, ce qui l’alimente dans (disons) le sens avant et l’arbre du moteur commence à tourner.

<img width="886" height="373" alt="Capture d’écran 2026-02-12 092803" src="https://github.com/user-attachments/assets/0708c837-2a26-4f04-afc7-9eb38e8b8d46" />

Si Q2 et Q3 sont activés, l’inverse se produit : le moteur est alimenté dans le sens opposé et l’arbre commence à tourner en marche arrière.

<img width="1067" height="376" alt="Capture d’écran 2026-02-12 092823" src="https://github.com/user-attachments/assets/e46bde25-a204-440a-b3bb-9f0d477e0774" />

Dans un pont en H, il ne faut jamais activer simultanément Q1 et Q2 (ou Q3 et Q4).
Si on le fait, on crée un chemin à très faible résistance entre l’alimentation et le ground (GND), ce qui revient à court-circuiter la source d’alimentation.

Cette condition s’appelle le « shoot-through » et constitue presque une manière garantie de détruire rapidement le pont en H ou un autre composant du circuit.
<img width="992" height="367" alt="Capture d’écran 2026-02-12 093628" src="https://github.com/user-attachments/assets/a2e7d2bd-cc24-4664-a1b4-454b64ba6d09" />

# Critères de sélection
## Tension moteur
 - Le H-Bridge doit supporter au minimum la tension nominale de l’actionneur (ex : 12V).

## Courant maximal
Regarder la fiche technique de l'actionneur :
- Courant nominal
- Courant max (stall current)

Toujours choisir un module capable de 1.5x à 2x le courant max


## Compatibilité logique
Le microcontrôleur utilisé dans ce projet (Raspberry Pi Pico W) fonctionne en 3.3V.
Le H-Bridge doit accepter un signal logique 3.3V.

## Fonctionnalités nécessaires
- Inversion de direction → H-Bridge obligatoire
- Contrôle de vitesse (PWM) → H-Bridge compatible PWM
  - Si l'actionneur est "DC", il supporte PMW



[BTS-7960](https://abra-electronics.com/electromechanical/motors/motor-controllers/mot-bts7960b-43a-h-bridge-bts7960b-pwm-via-microcontroller-logic.html)

# Tutoriel Youtube Utilisation d'un relais avec actionneur linéaire
**Lien vidéo : **
[Tutoriel BTS7960](https://www.youtube.com/watch?v=c7JtfogOsTQ&t=10s)

## Apprentissages Retenus
### 1. Les actionneurs linéaires de 5 fils en utilisent 3 pour le potentiomètre qui permet de savoir la longueure de course en direct.
<img width="1167" height="537" alt="Capture d’écran 2026-02-11 193103" src="https://github.com/user-attachments/assets/84e38da4-748c-4aa3-bfe1-f7eb9a86aaae" />

### 2. Contrôle moteur nécessaire pour le fonctionnement de l'actionneur

Suggestions de contrôle moteur : 
- L9110
- DRV8871
- L298N
- BTS7980 (Recommandé par ChatGPT pour le projet)

### 3. Chaque driver moteur à une certaine capacité de puissance (calculé en ampère)
- Par exemple, un actionneur linéaire peut tirer 1 ampère sans charge et 12 ampères lorsque chargé.
  - Le driver moteur doit donc pouvoir supporter 12 ampères dans cette situation.

[[Documentation – Meilleurs choix d'actionneurs linéaires]]


### 4. Voici le schéma électrique en utilisant le H-Bridge BTS7960 (pourrait être utile)

**_Le schéma considère l'utilisation d'un microcontôleur Arduino et d'un actionneur à 5 fils_**
<img width="946" height="722" alt="Capture d’écran 2026-02-11 194642" src="https://github.com/user-attachments/assets/2c6e6fa3-ded4-4559-b0dd-32096b103246" />

---

# Choix du H-Bridge
Le choix du H-Bridge va dépendre de l'actionneur linéaire choisi. Voici tout de même ceux disponibles en ligne.

## BTS7980B
**Lien produit :**

[H-Bridge BTS7960b](https://abra-electronics.com/electromechanical/motors/motor-controllers/mot-bts7960b-43a-h-bridge-bts7960b-pwm-via-microcontroller-logic.html?sl=fr) 

[L298N](https://abra-electronics.com/electromechanical/motors/motor-controllers/7a-dual-channel-dc-motor-driver-pwm-module-160w-12v-24v-h-bridge-l298n.html)

### Caractéristiques
- 43 ampères
- Tension d'entrée pour moteur: 5.5V à 27V



