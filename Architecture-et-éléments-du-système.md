# Objectif de la page

Cette page décrit l’architecture générale du système déjà existant (Charge accepté, système de montée/descente, ressort à gaz) et celui qui sera développé dans le cadre
du projet. Elle présente les différents composants matériels et logiciels,
ainsi que leurs interactions, de l’ordinateur jusqu’à l’actionneur linéaire.

_**Ceci est une version préliminaire qui pourra être modifié au cours du projet et des apprentissages fait par l'étudiant.**_

# Description du mécanisme existant
## Brève description de la table avant les modifications :
- Table à hauteur réglable
- Mécanisme de ressort à gas
- Usage pour matériel de bureau (ordinateur, livres, etc.)
- Poignée utilisée pour activer le ressort à gas
Le système fonctionne comme ceci : 
 - le ressort à gaz (800 N) fournit l’assistance
 - le levier sert à déverrouiller (sinon la table ne bouge pas)
 - quand tu relâches le levier, la table se verrouille à la hauteur

![daf202b5-35d8-4350-a8be-38f82b362d68](https://github.com/user-attachments/assets/23917ace-90c1-4ba1-b36e-c326f4d890b9)

# Mesures et contraintes
- La table d'origine supporte 33 livres de charge
- Plateau du clavier peut supporter 4.4 livres
- Au total la table doit pouvoir supporter 37.4 livres 

## Ressort à gas (modèle : KQ10/27-75-304-800n)
- longueure totale : 12″ (304mm de trou à trou)
- longueure rétracté : 9 1/4" (235mm)
- Course du ressort : 3" (75mm)
- Force de 800N (Newton)

Selon mes observations et les informations retrouvées sur le web. La hauteur possible de la table est limité à la longueure d'extension du ressort et non à un limiteur/arrêt de sécurité quelconque.

<img width="771" height="917" alt="Capture d’écran 2026-01-29 084046" src="https://github.com/user-attachments/assets/d893d5aa-921e-486d-9f13-8cae953ed7af" />

# Solutions à adopter

## Actioneur linéaire
Pour cette solution, il faut accepter la possibilité de devoir créer de nouveaux point d'ancrage pour fixer l'actionneur linéaire puisqu'il pourrais être difficile d'en trouver un qui fit parfaitement dans les ancrages actuels.

Critères de l'actionneur linéaire : 
- Capacité de soutenir une charge de 37.4 livres pour conserver le standard du système d'origine.
- 12v
- Force de 800 Newton (force actuelle du ressort à gaz)
- Course(longueure d'extension) entre 75-100mm
- Longueure totale d'environ 304 mm
- Fin de course interne (optionnel)

_**Il est également nécessaire que l'actionneur qui sera utilisé possède la force requise pour abaisser la table**_. La version d'origine dépend de la pression appliqué sur la table par l'utilisateur pour l'abaisser.

### Enjeu possible
Important de vérifier la taille de l'actionneur, est-ce que celui-ci peut **physiquement** rentrer? Il doit avoir assez de place lorsque la table est complètement abaissé. Dépendaemment de l'actionneur, ceux-ci peuvent avoir une tête (moteur) plus grosse.

Le vrai défi est d’avoir en même temps :
- course courte ET
- longueure rétracté très courte (~235 mm) ET
- force élevée (≥ 1000 N)

## Motoriser le déverrouillage + traction pour la descente
Cette solution consiste à conserver le ressort existant et à motoriser le mécanisme de déverrouillage à l’aide d’un actionneur de faible puissance. Le ressort aurait ainsi continué à fournir l’assistance nécessaire à la montée de la table. Un système supplémentaire aurait été requis afin de permettre la descente sans charge et de contrôler la vitesse du mouvement. Par exemple l'intégration d'un mini-treuil et d'un système de poulie.

Bien que cette solution présente des avantages en termes d’intégration mécanique, la complexité supplémentaire liée au contrôle du câble et à la synchronisation des sous-systèmes rend cette un option moins favorable.

# Nouveau système : Technologies envisagées
- Microcontrôleur compatible Python (ex. CircuitPython – Adafruit)
- Composants électroniques pour le contrôle moteur
- Actionneur linéaire ou moteur électrique
- Boutons physiques pour l’interface utilisateur
- Alimentation sécurisée adaptée au système

# Résultat attendu
Un prototype fonctionnel permettant d’ajuster électroniquement la hauteur du bureau de façon fiable, sécuritaire et reproductible.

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

# Vue d’ensemble du système

Le système est conçu autour d’un microcontrôleur programmable en Python,
qui agit comme élément central de décision. Les commandes de l’utilisateur
sont transmises via des boutons physiques, et le microcontrôleur contrôle
le mouvement de la table à l’aide d’un driver moteur et d’un actionneur
linéaire.

# Schéma de fonctionnement global
Le schéma suivant illustre les interactions entre l’ordinateur, le
microcontrôleur, le driver moteur et l’actionneur linéaire.
<img width="697" height="733" alt="Schéma table-01-22 092702" src="https://github.com/user-attachments/assets/f850f61d-aeb7-40c8-abb2-e70191fb85b6" />

# Description des composants

## Ordinateur
L’ordinateur est utilisé pour développer, modifier et transférer le code vers le microcontrôleur.

## Microcontrôleur
Le microcontrôleur constitue le cœur du système. Il exécute le programme
développé en CircuitPython, lit les entrées utilisateur (boutons, fins de
course) et génère les signaux de commande envoyés au driver moteur.

## Driver moteur
un driver moteur de type pont en H
représente une solution adaptée pour le contrôle d’un actionneur linéaire,
car il permet de gérer le sens du mouvement et la puissance requise tout en
séparant la logique logicielle de la partie puissance.

## Actionneur linéaire
L’actionneur linéaire est le composant responsable du mouvement mécanique. Il transforme un mouvement de rotation interne en un mouvement linéaire permettant de lever ou d’abaisser la table.

## Interface utilisateur (boutons ou Switch)
Permet à l’utilisateur de commander la montée ou la descente de la table.

## fin de course (Optionnelle)
Interrupteur mécanique utilisé pour détecter lorsque la table atteint une position extrême (haut ou bas).

Utilité : 

- Empêcher un mouvement au-delà des limites mécaniques
- Améliorer la sécurité du système
- Réduire les risques de dommages mécaniques
