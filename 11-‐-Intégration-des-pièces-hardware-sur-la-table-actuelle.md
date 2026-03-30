# Objectif
Cette page à pour but de documenter les méthodes d'intégration des pièces d'hardware (Microcontroleur, limit switch, interrupteur monter/descendre, actionneur linéaire) sur le bureau élévateur.

# Plan de la table existante
Ici on voit le plan de la table actuelle 
<img width="498" height="431" alt="{90E510AB-7B07-4B86-B402-C8A236178407}" src="https://github.com/user-attachments/assets/90bd29ad-6730-4c07-bb97-a488775a0765" />

# Plan de la même table (version électrique)
La compagnie PrimeCables vend la même table élévatrice mais en version électronique. Cela peut nous permettre de déterminer où placer les pièces hardware.

Lien : [Table électrique](https://www.primecables.ca/p-382024-cab-pc-08044-electric-height-adjustable-sit-stand-desk-converter-primecables?)

<img width="1270" height="530" alt="{666D2295-350A-41A6-8A52-9F4BF4604AF1}" src="https://github.com/user-attachments/assets/f10af276-c743-4cd1-b998-ce3938548424" />

<img width="401" height="206" alt="{86FF8F09-20E5-475E-A745-3AD54E9C15BF}" src="https://github.com/user-attachments/assets/e9baaf08-aed2-4eda-a5a1-70e823263f07" />


## Observations
- Utilisation d'un actionneur linéaire à la place du ressort (comme prévu dans le cadre du projet)
  - L'actionneur est soutenue par une barre traversant entièrement le système à ciseaux de la table. 
- Les composantes électronique (microcontroleur, H-Bridge, Power-supply) sont contenu dans une boîte au bas de la table
- Les boutons (montée, descendre) sont située à l'endroit prévu dans le cadre du projet.

## Solutions d'intégration à adopter

### Actionneur linéaire
Possibilité d'utiliser une barre transversale pour soutenir la tête de l'actionneur. Cela aide probablement à mieux répartir la force exercé sur la table lors de la poussée de l'actionneur.

### Microcontroleur, H-bridge, Power-supply
Possibilité de contenir les pièces dans une boîte au bas de la table comme montrée sur les images plus haut.
#### Inconvénient
- Créer la boîte et son support pour l'intégrer au bas de la table entre les supports parallèles

### Limit switch
La version électrique de la table ne semble pas utiliser de limit switch externe directement sur la table. L'actionneur contient probablement déjà des limites intégrés ou possède simplement exactement la bonne longueure de tige.
