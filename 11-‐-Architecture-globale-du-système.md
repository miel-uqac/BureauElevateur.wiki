# Objectif
Cette page développe sur la page [[architecture et éléments du système]]. Elle vise à illustrer une version plus complète de l'architecture du système.

# Schéma d'architecture
<img width="983" height="767" alt="Architecture système drawio" src="https://github.com/user-attachments/assets/4be8f589-067e-4c5b-904c-d881e6d39e35" />

Le système est composé d’un utilisateur, d’un microcontrôleur, d’un driver moteur, d’un actionneur linéaire, d’une alimentation 12V et de capteurs de fin de course.
L’utilisateur envoie une commande de montée ou de descente à l’aide de boutons. Le microcontrôleur lit ces entrées, vérifie les conditions de sécurité, puis envoie un signal de commande au driver moteur. Le driver moteur utilise l’alimentation 12V pour faire fonctionner l’actionneur linéaire dans un sens ou dans l’autre. L’actionneur produit le mouvement mécanique nécessaire pour ajuster la hauteur de la table. Les limit switches servent à détecter les positions extrêmes et à empêcher un dépassement de course.

# Entrées / sorties du système

Entrées :
- Bouton monter
- Bouton descendre
- Limit switch haut
- Limit switch bas

Sorties : 
- Signal de commande vers le H-Bridge
- Actionneur en montée
- Actionneur en desecente

Entrée d'alimentation : 
- Alimentation 12v pour la montée du moteur
- Alimentation du microcontrôleur
