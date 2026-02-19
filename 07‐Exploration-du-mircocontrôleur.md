# Objectif de la page
Cette page vise à documenter l’exploration progressive du microcontrôleur utilisé dans le projet
(installation, programmation, tests matériels et apprentissages).
Elle servira de référence tout au long du projet.

# Pages associés : 
- [[07‐ MicroPython – Termes importants pour la programmation du microcontrôleur]]
- [[07 ‐ Exercices microcontrôleur Breadboard Github]]  


# Caractéristiques du microcontrôleur
- Modèle : Raspberry Pi Pico W 2022
- Microcontrôleur: RP2040 (Dual-core ARM Cortex M0+ @ 133MHz)
- Alimentation : Micro USB B (5V)
- Voltage d'opération :  Operating voltage 3.3V 
- Bluetooth : 2.4 GHz 802.11n Wi-Fi, Bluetooth 5.2

## Environnement de déploiement
- Thonny IDE

# Étape 1 – Tutoriel installation de l’environnement (Thonny + MicroPython)

**Lien Youtube : **
[tutoriel](https://www.youtube.com/watch?v=JmL2aGEfzuw)

## Résultat du tutoriel
- Installation de Thonny IDE
- Déploiement de MicroPython sur la carte
- Test de fonctionnement avec un clignotement de LED (LED onboard)

## Observations
- La carte est reconnue automatiquement par Thonny
- Le code est exécuté directement sur le microcontrôleur

## Le code utilisé pout clignotement de la LED
<img width="651" height="375" alt="Capture d’écran 2026-02-09 142757" src="https://github.com/user-attachments/assets/003b29ce-0c5d-46a1-b06a-8f481902f18d" />

# Étape 2 - Comprendre le fonctionnement d'un Breadboard
Le breadboard ne sera pas utilisé pour le projet mais comprendre son fonctionnement est probablement important pour tester et comprendre le fonctionnement du microcontrôleur.

## Voici le diagrame de connexion des différente partie du breadboard

<img width="511" height="337" alt="Capture d’écran 2026-02-09 153232" src="https://github.com/user-attachments/assets/627984b3-992b-4563-85d3-b799c14e8244" />

## Détails tu breadboard
- Push buttons : Not pressed = Logic 0 , Pressed = Logic 1 (INPUT)
- Led : LED On = 1, LED Off = 0 (OUTPUT)
- Buzzer : Buzzer On = 1, Buzzer Off = 0 (OUTPUT)

**Source :** [Guide breadboard SB components](https://shop.sb-components.co.uk/blogs/posts/complete-guide-to-use-raspberry-pi-pico-breadboard-kit?srsltid=AfmBOooxbQjv1SurTI7wWYVB2mJ5I3BupdwOOTXgPgyvlkK9YBHGRVut)
