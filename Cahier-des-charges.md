# Cahier des charges – Table élévatrice électronique

## 1. Contexte du projet

Dans le cadre du cours 8INF309-01, ce projet vise à transformer une table
élévatrice mécanique à ajustement manuel en une table à ajustement électronique.
Le projet est réalisé de manière autonome sur une période de 14 semaines et est
suivi par l'enseignant Damien Brun.

Le projet met l’accent sur la démarche, la planification, l’apprentissage de
nouvelles technologies et la documentation, tout en aboutissant à un prototype
fonctionnel.

---

## 2. Objectif général

L’objectif principal du projet est de concevoir, réaliser et documenter un
prototype permettant d’ajuster électroniquement la hauteur d’une table élévatrice
à l’aide d’un système de contrôle programmé en Python, dans un cadre expérimental
et académique.


---

## 3. Hypothèses de départ

- La table élévatrice mécanique est fonctionnelle avant modification.
- Le mécanisme existant peut supporter une motorisation adaptée.
- Les composants électroniques utilisés sont disponibles et compatibles.
- Le projet est réalisé dans un cadre expérimental et académique.

---

## 4. Objectifs spécifiques

Les objectifs spécifiques du projet sont les suivants :

- Comprendre le fonctionnement mécanique d’une table élévatrice existante.
- Apprendre les bases de l’électronique nécessaires à un projet embarqué.
- Concevoir un système de contrôle basé sur un microcontrôleur programmable en Python.
- Implémenter une interface utilisateur simple permettant la montée et la descente
  de la table à l’aide de boutons physiques.
- Intégrer un système de motorisation adapté au mécanisme existant.
- Tester le système en conditions réelles et assurer un fonctionnement fiable.
- Documenter l’ensemble de la démarche, des choix techniques et des résultats obtenus.

---

## 5. Fonctionnalités obligatoires

Le prototype final doit obligatoirement inclure les fonctionnalités suivantes :

- Ajustement électronique de la hauteur de la table.
- Deux commandes physiques distinctes :
  - un bouton pour la montée
  - un bouton pour la descente
- Arrêt du mouvement lorsque les commandes ne sont plus activées.
- Fonctionnement stable et répétable du système.
- Sécurité de base pour éviter les mouvements non désirés.

---

## 6. Fonctionnalités optionnelles (si le temps le permet)

Les fonctionnalités suivantes sont considérées comme des extensions du projet.
Elles seront explorées uniquement si le prototype de base est entièrement
fonctionnel.

- Ajout d’un temporisateur logiciel permettant à la table de se relever
  automatiquement après une période prolongée en position basse
  (ex. 30 minutes), afin d’encourager de meilleures habitudes de travail.
- Permettre le contrôle de la table à distance à l’aide d’une interface logicielle, par exemple via une connexion Wi-Fi. Cette fonctionnalité permettrait d’envoyer des commandes de montée ou de descente depuis un ordinateur, en complément des boutons physiques.
- Possibilité de configurer le comportement automatique du système, notamment
  la durée avant déclenchement de la montée automatique et l’activation ou la
  désactivation de cette fonctionnalité.
- Amélioration de l’interface utilisateur par l’ajout de retours indiquant l’état
  du système (repos, mouvement, mode automatique), par exemple à l’aide de
  signaux visuels ou de messages lors des phases de test.

---

## 7. Utilisateurs visés

Le système est destiné à être utilisé par un utilisateur unique,
dans un contexte personnel (poste de travail).
Aucune connaissance technique particulière n’est requise pour
l’utilisation normale du système.


---

## 8. Contraintes du projet

Le projet doit respecter les contraintes suivantes :

- Utilisation d’un microcontrôleur compatible avec la programmation en Python.
- Réalisation du projet par une seule personne.
- Budget limité et matériel accessible.
- Niveau débutant en électronique pris en compte dans la conception.
- Mise en place de mesures de sécurité de base afin de réduire les risques
  évidents lors des phases de test et d’utilisation du prototype.

---

## 9. Sécurité et précautions

Le projet étant un prototype expérimental, aucune certification
industrielle n’est visée. Toutefois, des précautions de base seront
appliquées afin de réduire les risques évidents lors des tests et de
l’utilisation du système.

Cette section complète les contraintes du projet en précisant les précautions
prises lors de l’expérimentation du prototype.

---

## 10. Hors-portée du projet

Les éléments suivants ne font pas partie du périmètre du projet :

- Certification industrielle ou commerciale du prototype.
- Interface utilisateur avancée (écran tactile, application mobile).
- Optimisation industrielle du design mécanique.
- Production en série.

---

## 11. Critères de réussite

Le projet sera considéré comme réussi si :

- La table peut être montée et descendue électroniquement de manière fiable.
- Le système répond correctement aux commandes de l’utilisateur.
- Le prototype a été testé de manière progressive, d’abord sans charge, puis en
  conditions réelles d’utilisation.
- Le prototype fonctionne de manière sécuritaire en conditions réelles.
- La démarche, les choix techniques et les apprentissages sont clairement documentés.
- Le calendrier et les objectifs définis ont été respectés ou ajustés de façon justifiée.

---

## 12. Livrables attendus

- Un prototype fonctionnel de table élévatrice à ajustement électronique.
- Le code source du système de contrôle.
- Une documentation décrivant la démarche, les choix techniques et les tests.
- Les pages Wiki GitHub regroupant l’ensemble du projet.

---

## 13. Évolution du cahier des charges

Ce cahier des charges représente une base de travail initiale.
Il pourra être ajusté au cours du projet afin de refléter les
contraintes rencontrées, les apprentissages réalisés et les
décisions prises, tout en respectant les objectifs principaux.




