## Objectif de l’exploration

Cette section vise à explorer des projets existants et des solutions similaires
afin de mieux comprendre les approches possibles pour la réalisation du projet.
L’objectif n’est pas de reproduire ces projets, mais d’en tirer des apprentissages
pertinents applicables au contexte du Projet.

---

## Types de projets explorés

Les projets explorés portent principalement sur :
- La motorisation de bureaux ou de tables ajustables
- L’utilisation d’actionneurs linéaires
- Le contrôle de moteurs à l’aide de microcontrôleurs
- L’automatisation simple de mouvements mécaniques

---

## Projet 1 – Construction de A à Z d'un bureau ajustable (YouTube)

**Source :** [DIY Stand up Desk](https://www.youtube.com/watch?v=GiV_JJyvJzY)  
**Type :** Vidéo YouTube

### Description du projet
Construction de A à Z d'un bureau élévateur à l'aide de deux actionneurs linéaires 12v et d'un power supply 12v.

### Éléments pertinents pour mon projet
L'important à retenir est ce qu'il utilise pour le mouvement vertical de la table : 
- Utilisation d’actionneurs linéaires pour le mouvement vertical.
- Utilisation d'un power supply 12v pour alimenter les actionneurs linéaires.
- Interface utilisateur simple : "Toggle Switch" pour activer les actionneurs linéaires. [Switch](https://www.ebay.ca/itm/284400431886)

### Apprentissages retenus
- Importance d'ajout de mesures de sécurité pour assurer la durabilité de la table élévatrice. (Il ne fixe pas les actionneurs directement à la table pour éviter de de la briser lors de la rétraction). 
<img width="1958" height="1011" alt="image" src="https://github.com/user-attachments/assets/98a3d6b1-4dac-439f-b186-ff5c89ee083d" />


---

## Projet 2 – Explication du fonctionnement d'un actionneur linéaire  (YouTube)

**Source :** [Linear actuator 101](https://youtu.be/hpZl77cYBxo?si=dqCQ5XHcWU0Z1o1I)  
**Type :** Vidéo YouTube

### Description du projet
Démonstration d'intrégration d'actionneur linéaires aux projet DIY

### Éléments pertinents pour mon projet
- L'utilisation d'une "Momentary rocker" switch permet d'augmenter la sécurité en évitant à l'interrupteur de rester coincé en mode monter ou descendre.
- S'assurer d'avoir un un power supply avec un ampérage suffisant pour alimenter l'actionneur linéaire.

---

## Projet 3 - Contrôle d'un actionneur linéaire avec microcontrôleur Arduino et un "Relay board". (Youtube)

**Source :** [Controlling a Linear Actuator with an Arduino and Relay](https://youtu.be/J1VMrT2P0Ac?si=FZLR9R_VHsuySgBT)  
**Type :** Vidéo YouTube

### Description du projet
Utilisation d'un microcontrôleur Arduino et d'une carte de relais pour contrôler un actionneur linéaire.

### Apprentissages retenus
Brancher l'actionneur directement sur le microcontrôleur ne fonctionnerais pas. 

**Un driver moteur est nécessaire afin de permettre au microcontrôleur,
qui fonctionne à faible tension et faible courant, de contrôler un
actionneur linéaire nécessitant une alimentation plus élevée.
Le driver assure l’interface entre la logique logicielle et la puissance
électrique requise par le moteur.**

---

## Tutoriel Circuit Python -  (Youtube)

**Source :** [CircuitPython Tutorial](https://youtu.be/opes_7Uf49U?si=heF6909gv5Zp5XID)  
**Type :** Vidéo YouTube

Le créateur fait un turotiel CircuitPyhton qui me sera utile quand je vais commencencer avec ce language. Circuit Python sera probablement utilisé pour programmer le micro-contrôleur Adafruit.
