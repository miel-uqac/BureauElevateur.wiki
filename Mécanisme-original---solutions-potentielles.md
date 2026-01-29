# Objectif de la page

Cette page décrit l’architecture générale du système déjà existant (Charge accepté, système de montée/descente, ressort à gaz) ainsi que les potentielles solution au projet.

# Description du mécanisme existant
## Brève description de la table avant les modifications :
- Table à hauteur réglable
- Mécanisme de ressort à gas
- Usage pour matériel de bureau (ordinateur, livres, etc.)
- Poignée utilisée pour activer le ressort à gas
- Le système fonctionne comme ceci : 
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

# Solutions possibles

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

### Actionneurs possibles

https://ca.robotshop.com/products/actuonix-75mm-1651-p8-micro-linear-stepper-actuator?gad_source=1&gad_campaignid=20159687494&gbraid=0AAAAAD_f_xyhYLJmIMjYQVkuOS2ITR1SK&gclid=Cj0KCQiAp-zLBhDkARIsABcYc6v-5WjVXhmQ_54yIU5g4b_SB_Cuh3DEnj4hcysV2h3F6JkKVpMq2B0aAnhCEALw_wcB

## Motoriser le déverrouillage + traction pour la descente
Cette solution consiste à conserver le ressort existant et à motoriser le mécanisme de déverrouillage à l’aide d’un actionneur de faible puissance. Le ressort aurait ainsi continué à fournir l’assistance nécessaire à la montée de la table. Un système supplémentaire aurait été requis afin de permettre la descente sans charge et de contrôler la vitesse du mouvement. Par exemple l'intégration d'un mini-treuil et d'un système de poulie.

Bien que cette solution présente des avantages en termes d’intégration mécanique, la complexité supplémentaire liée au contrôle du câble et à la synchronisation des sous-systèmes rend cette un option moins favorable.
