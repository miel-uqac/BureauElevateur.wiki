## Objectif de la page

Cette page décrit l’architecture générale du système développé dans le cadre
du projet. Elle présente les différents composants matériels et logiciels,
ainsi que leurs interactions, de l’ordinateur jusqu’à l’actionneur linéaire.

_**Ceci est une version préliminaire qui pourra être modifié au cours du projet et des apprentissages fait par l'étudiant.**_

---

## Technologies envisagées
- Microcontrôleur compatible Python (ex. CircuitPython – Adafruit)
- Composants électroniques pour le contrôle moteur
- Actionneur linéaire ou moteur électrique
- Boutons physiques pour l’interface utilisateur
- Alimentation sécurisée adaptée au système

## Résultat attendu
Un prototype fonctionnel permettant d’ajuster électroniquement la hauteur du bureau de façon fiable, sécuritaire et reproductible.

***

# Architecture technique probable
## Électronique
- Microcontrôleur (CircuitPython)
  - Adafruit Feather ESP32-S3
- Driver de moteur (H-Bridge ou contrôleur d’actionneur)
- Boutons :
- Monter
- Descendre
- Alimentation (12V ou 24V selon l’actionneur)
- Fins de course (optionnel)

## Logiciel (Python)
- Lecture des boutons
- Gestion du moteur (sens + arrêt)
- Sécurité (éviter surcharge / mouvement continu)
- Tests unitaires simples

## Mécanique
- Fixation de l’actionneur
- Adaptation au mécanisme existant
- Tests de charge et de stabilité

---

## Vue d’ensemble du système

Le système est conçu autour d’un microcontrôleur programmable en Python,
qui agit comme élément central de décision. Les commandes de l’utilisateur
sont transmises via des boutons physiques, et le microcontrôleur contrôle
le mouvement de la table à l’aide d’un driver moteur et d’un actionneur
linéaire.

---

## Schéma de fonctionnement global
Le schéma suivant illustre les interactions entre l’ordinateur, le
microcontrôleur, le driver moteur et l’actionneur linéaire.
<img width="697" height="733" alt="Schéma table-01-22 092702" src="https://github.com/user-attachments/assets/f850f61d-aeb7-40c8-abb2-e70191fb85b6" />

---

## Description des composants

### Ordinateur
L’ordinateur est utilisé pour développer, modifier et transférer le code vers le microcontrôleur.

### Microcontrôleur
Le microcontrôleur constitue le cœur du système. Il exécute le programme
développé en CircuitPython, lit les entrées utilisateur (boutons, fins de
course) et génère les signaux de commande envoyés au driver moteur.

### Driver moteur
un driver moteur de type pont en H
représente une solution adaptée pour le contrôle d’un actionneur linéaire,
car il permet de gérer le sens du mouvement et la puissance requise tout en
séparant la logique logicielle de la partie puissance.

### Actionneur linéaire
L’actionneur linéaire est le composant responsable du mouvement mécanique. Il transforme un mouvement de rotation interne en un mouvement linéaire permettant de lever ou d’abaisser la table.

### Interface utilisateur (boutons ou Switch)
Permet à l’utilisateur de commander la montée ou la descente de la table.

### fin de course (Optionnelle)
Interrupteur mécanique utilisé pour détecter lorsque la table atteint une position extrême (haut ou bas).

Utilité : 

- Empêcher un mouvement au-delà des limites mécaniques
- Améliorer la sécurité du système
- Réduire les risques de dommages mécaniques

