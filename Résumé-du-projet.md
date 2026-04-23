# 🚀 Projet : Conversion d’une table ajustable en système motorisé intelligent

## 📌 Contexte du projet
Ce projet vise à automatiser une table ajustable manuelle afin de permettre un contrôle simple et efficace du mouvement vertical. L’objectif principal est de transformer un mécanisme manuel en un système motorisé contrôlé électroniquement.


## 🎯 Objectifs
- Automatiser le mouvement vertical de la table  
- Permettre un contrôle via des boutons (monter / descendre)  
- Assurer un fonctionnement sécuritaire et fiable  
- Intégrer un système électronique simple et reproductible  


## ⚙️ Architecture du système

Le système est composé de deux parties principales :

### 🔹 Partie contrôle
- Microcontrôleur (Raspberry Pi Pico)  
- Boutons utilisateur (monter / descendre)  
- Logique de contrôle du mouvement  

### 🔹 Partie puissance
- Alimentation 12V  
- Driver moteur (H-bridge)  
- Actionneur linéaire 12V  

### 🔄 Fonctionnement global
1. L’utilisateur appuie sur un bouton (monter ou descendre)  
2. Le microcontrôleur interprète l’entrée  
3. Un signal est envoyé au H-bridge  
4. Le H-bridge alimente l’actionneur dans le bon sens  
5. L’actionneur produit le mouvement vertical de la table  

## 🧪 Tests réalisés

Plusieurs tests ont été effectués afin de valider le système :

- Vérification du fonctionnement de l’actionneur  
- Tests du H-bridge (changement de direction du moteur)  
- Validation du contrôle via le microcontrôleur  
- Tests d’intégration des composantes sur breadboard  

👉 Résultat :  
Le système de contrôle fonctionne correctement et permet de piloter l’actionneur de manière fiable.

## 🔧 Intégration mécanique

- Installation de l’actionneur sur la structure de la table  
- Ajustement de l’alignement pour assurer un mouvement stable  
- Validation du fonctionnement mécanique de base  


## ⚠️ Limitations actuelles

- Intégration complète du système électronique non finalisée sur la table  
- Absence de limites de course (limit switch) pour la sécurité  
- Câblage encore en phase de prototype  


## 🚀 Prochaines étapes

- Intégration complète du microcontrôleur et du H-bridge sur la table  
- Ajout de limites de course pour éviter les dépassements  
- Tests complets en conditions réelles  
- Optimisation du câblage et du montage  
- Stabilisation du système pour une utilisation à long terme  


## 🧠 Apprentissages

Ce projet a permis de développer plusieurs compétences :

- Compréhension des systèmes embarqués  
- Utilisation d’un microcontrôleur pour contrôler un système physique  
- Gestion d’un circuit de puissance (H-bridge)  
- Intégration matériel + logiciel  
- Résolution de problèmes en contexte réel  


## 🏁 Conclusion

Ce projet démontre la faisabilité de convertir une table ajustable manuelle en un système motorisé contrôlé électroniquement. Les tests réalisés ont permis de valider les composantes principales du système. Bien que certaines étapes restent à compléter, les bases du système sont fonctionnelles et ouvrent la voie à une intégration complète et sécuritaire.


## 🔗 Ressources

- Microcontrôleur : Raspberry Pi Pico  
- Langage : MicroPython  
- Environnement : Thonny IDE  


## 👤 Auteur
Thomas Tremblay  
Université du Québec à Chicoutimi (UQAC)