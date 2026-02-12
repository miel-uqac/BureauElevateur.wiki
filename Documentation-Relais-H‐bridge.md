# Objectif de la page
Cette page à pour but de documenter les aspects importants pour le choix du H-bridge ou relais moteur qui sera utiliser comme lien entre le microcontrôleur et l'actionneur linéaire pour permettre d'inverser la polarité et de fournir la puissance nécessaire pour le bon fonctionnement de l'actionneur.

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
  - Le driver moteur doit donc pouvoir supporter 12 ampères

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

### Caractéristiques
- 43 ampères
- Tension d'entrée pour moteur: 5.5V à 27V



