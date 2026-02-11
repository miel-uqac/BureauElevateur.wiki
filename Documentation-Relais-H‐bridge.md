# Objectif de la page
Cette page à pour but de documenter les aspects importants pour le choix du H-bridge ou relais moteur qui sera utiliser comme lien entre le microcontrôleur et l'actionneur linéaire pour permettre d'inverser la polarité et de fournir la puissance nécessaire pour le bon fonctionnement de l'actionneur.

## Pourquoi on ne peut pas brancher l'actionneur directement au microcontrôleur PICO?

# Critères de sélection
## Tension moteur
 - Il est important de vérifier la tension moteur de l'actionneur (6v, 12v, 24v). Le H-bridge doit pouvoir supporter cette tension.

## Courant nominal
Regarder la fiche technique de l'actionneur :
- Courant nominal
- Courant max (stall current)

Toujours choisir un module capable de 1.5x à 2x le courant max

[Tutoriel BTS7960](https://www.youtube.com/watch?v=c7JtfogOsTQ&t=10s)

[BTS-7960](https://abra-electronics.com/electromechanical/motors/motor-controllers/mot-bts7960b-43a-h-bridge-bts7960b-pwm-via-microcontroller-logic.html)