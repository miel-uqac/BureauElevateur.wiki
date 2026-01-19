# Planification du projet – Table élévatrice électronique (14 semaines)

## Objectif du projet
Transformer une table élévatrice mécanique (réglage manuel) en une table élévatrice électronique, permettant l’ajustement de la hauteur à l’aide d’un système motorisé contrôlé par un microcontrôleur programmable (Python), avec une interface simple composée de boutons monter et descendre.

### Technologies envisagées
- Microcontrôleur compatible Python (ex. CircuitPython – Adafruit)
- Composants électroniques pour le contrôle moteur
- Actionneur linéaire ou moteur électrique
- Boutons physiques pour l’interface utilisateur
- Alimentation sécurisée adaptée au système

### Résultat attendu
Un prototype fonctionnel permettant d’ajuster électroniquement la hauteur du bureau de façon fiable, sécuritaire et reproductible.

***

## Architecture technique probable
### Électronique
- Microcontrôleur (CircuitPython)
  - Adafruit Feather ESP32-S3
- Driver de moteur (H-Bridge ou contrôleur d’actionneur)
- Boutons :
- Monter
- Descendre
- Alimentation (12V ou 24V selon l’actionneur)
- Fins de course (optionnel mais très bon académiquement)

### Logiciel (Python)
- Lecture des boutons
- Gestion du moteur (sens + arrêt)
- Sécurité (éviter surcharge / mouvement continu)
- Tests unitaires simples

### Mécanique
- Fixation de l’actionneur
- Adaptation au mécanisme existant
- Tests de charge et de stabilité

---

## Calendrier de travail

### Semaine 1 – Analyse du projet et définition des besoins
**Objectif :**
Comprendre le problème et définir clairement le projet.

**Tâches :**
- Explorer des solutions appliqués à des projets similaires
- Identification des contraintes (charge, stabilité, sécurité)
- Définition des fonctionnalités attendues
- Rédaction d’un premier cahier des charges

**Livrables :**
- Description détaillée du projet
- Liste des fonctionnalités

---

### Semaine 2 – Assemblage et analyse du système existant
**Objectif :**
Comprendre le fonctionnement mécanique réel de la table élévatrice.

**Tâches :**
- Assemblage de la table élévatrice mécanique
- Observation détaillée du mécanisme de levage
- Identification des points de mouvement et des contraintes mécaniques
- Analyse des éléments pouvant être motorisés
- Documentation visuelle (photos, croquis)

**Livrables :**
- Description du mécanisme existant
- Liste des contraintes mécaniques
- Documentation visuelle intégrée au Wiki

---

### Semaine 3 – Introduction à l’électronique et aux microcontrôleurs
**Objectif :**
Acquérir les notions de base en électronique nécessaires au projet.

**Matériel nécessaire :**
La possession du microcontôleur et autres composants non obligatoire/nécessaire.
**Commande du microcontrôleur pour semaine 4**

**Tâches :**
- Apprentissage des notions fondamentales (tension, courant, alimentation)
- Compréhension du rôle d’un microcontrôleur dans un système embarqué
- Découverte de l’écosystème Adafruit
- Lecture de documentation et de tutoriels pour débutants

**Livrables :**
- Résumé des notions d’électronique apprises
- Glossaire des concepts clés utilisés dans le projet

---

### Semaine 4 – Prise en main de CircuitPython
**Objectif :**
Se familiariser avec la programmation embarquée en Python.

**Matériel nécessaire :**
- Microcontrôleur recommandé
- cable usb

**Tâches :**
- Installation de l’environnement CircuitPython
- Compréhension de la structure d’un programme embarqué
- Tests de scripts simples (lecture d’entrées, logique conditionnelle)
- Documentation des différences entre Python classique et CircuitPython

**Livrables :**
- Premiers scripts CircuitPython fonctionnels
- Documentation des apprentissages et difficultés rencontrées

---

### Semaine 5 – Interaction avec des composants simples
**Objectif :**
Interagir avec des composants électroniques de base.

**Matériel nécessaire :**
- Microcontrôleur
- Breadboard
- Fils (jumper wires)
- Boutons (push buttons)
- Résistances

**Tâches :**
- Utilisation de boutons physiques comme entrées
- Lecture d’états (appuyé / relâché)
- Mise en place d’une logique de contrôle simple
- Tests et débogage

**Livrables :**
- Code permettant de gérer des entrées physiques
- Schéma conceptuel des connexions

---

### Semaine 6 – Étude et choix du système de motorisation
**Objectif :**
Déterminer comment produire le mouvement vertical.

**Matériel nécessaire :**
Aucun matériel supplémentaire

**Tâches :**
- Recherche sur les actionneurs linéaires électriques
- Compréhension des besoins en alimentation et contrôle
- Étude des contraintes mécaniques observées lors de l’assemblage
- Choix du système de motorisation le plus adapté

**Livrables :**
- Justification du choix de l’actionneur
- Description du fonctionnement attendu

---

### Semaine 7 – Conception de l’architecture du système
**Objectif :**
Définir l’architecture globale du projet.

**Matériel nécessaire :**
Commander 
- actionneur linéaire
- driver moteur
- alimentation

**Tâches :**
- Définition des entrées et sorties du système
- Conception du schéma fonctionnel (logiciel + matériel) 
-> Shéma à la main, ou Draw.io
- Définition de la logique de contrôle monter / descendre (pseudoCode)
- Identification des risques techniques : moteur trop puissant, alimentation mal adaptée, blocage mécanique, bouton coincé
- Proposer des solutions aux risques techniques : arrêt logiciel, fin de course(limit switch).

**Livrables :**
- Diagramme d’architecture du système
- Liste des risques et solutions envisagées

---

### Semaine 8 – Prototypage électronique initial
**Objectif :**
Assembler un premier prototype électronique sans charge mécanique.

**Matériel nécessaire :**
- Microcontrôleur
- Breadboard
- Fils
- Driver moteur
- Alimentation adaptée
- (moteur ou actionneur, sans charge)

**Tâches :**
- Connexion du microcontrôleur aux composants
- Tests de communication entre logiciel et matériel
- Validation du contrôle du mouvement (sans la table)
- Résolution des problèmes techniques rencontrés

**Livrables :**
- Prototype électronique fonctionnel
- Notes de tests et ajustements

---

### Semaine 9 – Programmation du contrôle de mouvement
**Objectif :**
Implémenter la logique complète de montée et de descente.

**Matériel nécessaire :**
- Tout le matériel électronique
- Actionneur linéaire ou moteur

**Tâches :**
- Programmation des boutons monter / descendre
- Gestion du sens de mouvement
- Implémentation des arrêts logiques
- Structuration et nettoyage du code

**Livrables :**
- Code fonctionnel et commenté
- Description de la logique de contrôle

---

### Semaine 10 – Intégration mécanique du système
**Objectif :**
Relier le système électronique à la table élévatrice.

**Matériel nécessaire :**
- Actionneur linéaire
- Supports mécaniques
- Vis, boulons
- Outils (clé, perceuse si nécessaire)

**Tâches :**
- Installation de l’actionneur sur la table
- Adaptation mécanique si nécessaire
- Tests de mouvement à faible charge
- Ajustements mécaniques et logiciels

**Livrables :**
- Table partiellement fonctionnelle
- Documentation des modifications apportées

---

### Semaine 11 – Tests en conditions réelles
**Objectif :**
Valider le comportement du système avec charge.

**Matériel nécessaire :**
- Système complet
- Charge réelle
- Matériel de fixation final

**Tâches :**
- Tests complets de montée et descente
- Observation des limites du système
- Détection de comportements anormaux
- Corrections logicielles et mécaniques

**Livrables :**
- Résultats de tests documentés
- Liste des améliorations nécessaires

---

### Semaine 12 – Stabilisation, sécurité et validation du prototype
**Objectif :**
S’assurer que le prototype de base est fiable, sécuritaire et conforme aux objectifs initiaux.

**Tâches :**
- Validation complète du fonctionnement monter / descendre
- Vérification du comportement en conditions normales d’utilisation
- Ajout de protections logicielles (arrêts, limites, états invalides)
- Correction des problèmes identifiés lors des tests
- Évaluation de la stabilité globale du système

**Livrables :**
- Prototype stable et fonctionnel
- Documentation des mesures de sécurité et de fiabilité


---

### Semaine 13 – Exploration de fonctionnalités optionnelles
**Objectif :**
Explorer des fonctionnalités supplémentaires si le prototype de base est entièrement fonctionnel.

**Tâches :**
- Analyse de fonctionnalités optionnelles possibles
- Sélection d’une ou deux fonctionnalités réalisables dans le temps restant
- Conception logicielle des fonctionnalités retenues
- Implémentation expérimentale (si jugée réaliste)
- Tests et ajustements

**Exemples de fonctionnalités explorées :**
- Ajout d’un temporisateur logiciel permettant au bureau de se relever
  automatiquement après une période prolongée en position basse
- Paramétrage du temps avant déclenchement automatique
- Activation ou désactivation de la fonctionnalité automatique

**Livrables :**
- Fonctionnalité optionnelle implémentée ou prototype logiciel
- Documentation des choix et limites rencontrées

---

### Semaine 14 – Bilan, documentation finale et perspectives
**Objectif :**
Analyser le projet dans son ensemble et proposer des pistes d’évolution.

**Tâches :**
- Rédaction du bilan final du projet
- Analyse critique des résultats obtenus
- Présentation des fonctionnalités optionnelles explorées
- Discussion des limites techniques et temporelles
- Proposition d’améliorations futures

**Livrables :**
- Bilan final documenté
- Section "Perspectives et améliorations futures" dans la Wiki

---

## Planification du matériel

Le matériel est commandé de façon progressive afin de soutenir la courbe
d’apprentissage et de limiter les risques liés aux erreurs de conception.
Chaque composant est acquis seulement lorsque son utilité est clairement définie.

---

## Fonctionnalités optionnelles (extension du projet - Semaine 13)

Si l’avancement du projet le permet, certaines fonctionnalités supplémentaires
pourraient être explorées afin d’enrichir le prototype et approfondir les aspects
logiciels du projet.

Ces fonctionnalités ne font pas partie des objectifs principaux et seront
implémentées uniquement si le prototype de base est entièrement fonctionnel.

### Exemples de fonctionnalités optionnelles

- Ajout d’un temporisateur logiciel permettant au bureau de se relever
  automatiquement après une période prolongée en position basse
  (ex. 30 minutes), afin d’encourager de meilleures habitudes de travail.

- Personnalisation du comportement du système (temps, seuils, activation ou non
  de la fonctionnalité automatique).






