# Checklist d’achat – Actionneur linéaire (tableau)

| Critère | Valeur cible pour le projet | Pourquoi c’est important |
|-------|-----------------------------|--------------------------|
| Course (Stroke) | ~75 mm (70–100 mm acceptable) | La course peut être plus longue, tant que la course + Longueure rétractée ≈ Longueure max |
| Longueur rétractée | ≤ 235 mm (trou à trou) | Doit rentrer physiquement dans le mécanisme en position basse |
| Longueur maximale | ~305 mm (trou à trou) | Doit permettre d’atteindre la hauteur maximale sans forcer |
| Force dynamique **ou** Max force lifted (en mouvement) | **_Encore incertaint_** (En Newtons)| Force réellement disponible pour monter/descendre la table |
| Force statique | > force dynamique | Permet de maintenir la table à une hauteur donnée sans affaissement |
| Back-drive force | Suffisamment élevée | Empêche la table de descendre lorsque l’actionneur n’est pas alimenté |
| Vitesse | ~5 à 15 mm/s | Favorise un mouvement contrôlé et sécuritaire |
| Tension d’alimentation | 12 V DC | Compatible avec une alimentation simple et sécuritaire |
| Courant de décrochage (stall current) | Compatible avec le driver moteur | Évite la surchauffe et les défaillances électriques |
| Fins de course | Intégrées ou ajoutables | Protègent le mécanisme si la course est supérieure à celle du ressort |
| Charge latérale max | Faible ou montage limitant les efforts | Les actionneurs ne sont pas conçus pour supporter des forces latérales |
| Documentation | Fiche technique claire | Indispensable pour justifier les choix techniques |

# Liste des actionneurs potentiels

# Actionneur #1 - [Actuonix L16 Linear Actuator, 100mm, 150:1]

**Lien produit :**  
- [Actuonix 100mm](https://ca.robotshop.com/products/actuonix-l16-linear-actuator-100mm-1501-12v-w-limit-switches?qd=c9f0f65917f11fc1b8f87a81bdee90f1)
- [Fiche technique](https://cdn.robotshop.com/media/f/fir/rb-fir-110/pdf/l16-datasheet.pdf?)

### Caractéristiques principales
| Critère | Valeur |
|-------|--------|
| Tension |12v |
| Force dynamique |200N |
| Force statique |250N |
| Course |100mm |
| Longueur rétractée |218mm |
| Longueur maximale |318mm |
| Vitesse |8mm/s |
| Fins de course |oui |
| Autres | |

### Avantages
- Contruction fine (assuré d'avoir la place nécessaire pour l'installé)
- Fin de course intégré

### Inconvénients
- Les trous sont petits (non compatible avec l'arrangement actuel, modifications nécessaires)
- Enjeu de force (est-ce assez puissant pour soulever la table?)
  - Dans un mécanisme en ciseaux, la force requise à l’actionneur peut être significativement supérieure à la charge verticale, particulièrement près de la position basse. Un actionneur de 200 N risquerait de ne pas vaincre le seuil de démarrage (frottements + géométrie) et d’entrer en décrochage.

### Évaluation pour le projet
- **Compatible :** Oui / Partiellement / Non
- **Commentaire :** Puisqu'il est un peu plus grand que la taille recommandé pour le projet(318 mm vs 305mm) des ajustement de fin de course risquent d'être nécessaires.

# Actionneur #2 [Actuonix P16-P 64:1]

<img width="1882" height="658" alt="Capture d’écran 2026-02-04 140051" src="https://github.com/user-attachments/assets/c3b42d9e-d183-4c7b-97ac-49883d18cd7f" />

**Lien produit :**  
[Actuonix P16-P](https://ca.robotshop.com/products/actuonix-p16-p-linear-actuator-150mm-641-12v-w-potentiometer-feedback?qd=63ecc66fefe5acc43fc719a2438407da)

### Caractéristiques principales
| Critère | Valeur |
|-------|--------|
| Tension |12v |
| Force dynamique |90 N (20.25 lbs)|
| Force statique |200N (45lbs)|
| Course |150mm |
| Longueur rétractée |197mm |
| Longueur maximale |347 |
| Vitesse |18mm/s (no load) |
| Fins de course |NA |
| Autres |Max side-load : 10N (2,25 lbs) |

### Avantages
- Petit
- Rapide

### Inconvénients
- Max side-load de seulement 2,25 lbs, dépendamment de la force perpendiculaire appliqué l'actionneur pourrait s'endommager.
- Force dynamique de 90 N (20.25 lbs)

- **Commentaire :** La version 256:1 serait privilégié mais il est indisponible sur roboshop

# Actionneur #3 – [Actionneur linéaire VEVOR 12 V, 100 mm]


<img width="470" height="1144" alt="Capture d’écran 2026-01-29 213405" src="https://github.com/user-attachments/assets/388e8633-ab31-45f6-8d7c-22e30156a81c" />

**Lien produit :**  
[l'actionneur VEVOR](https://www.vevor.ca/linear-actuator-c_44437/vevor-linear-actuator-12v-4-inch-high-load-330lbs-1500n-linear-actuator-0-19-s-linear-motion-actuator-with-mounting-bracket-and-ip54-protection-p_010907137841)

Version 1000 N -> [1000N](https://www.vevor.ca/linear-actuator-c_44437/vevor-12v-linear-actuator-4-inch-high-speed-0-6-s-linear-motion-actuator-225lbs-1000n-with-ip54-protection-mounting-bracket-for-lift-desk-recliner-chairs-window-door-opener-p_010882150411?currency=CAD&lang=fr)

### Caractéristiques principales
| Critère | Valeur |
|-------|--------|
| Tension |12V |
| Force dynamique |1500 N |
| Course |100mm |
| Longueur rétractée |225mm |
| Longueur maximale |325mm |
| Vitesse |5 mm/s |
| Fins de course | |

### Avantages
- Force élevé (1500N)
- Longueure rétractée de 225mm < 235mm 
- Longueure maximale 325 mm (un peu plus que nécessaire)

### Inconvénients
- Vitesse basse (5 mm/s)
- Taille physique pourrait être un problème

### Évaluation pour le projet
- **Compatible :** Probablement
- **Commentaire :**  
  Excellent candidat, force suffisante, intégration de fin de course très important au système puisque l'actionneur est très puissant.

**Ces actionneurs sont publicisé exactement pour le type d''utilisation retrouvé dans le projet** 



## Actionneur #3 – [Actionneur MAOPINER 100mm - Amazon]

<img width="507" height="321" alt="Capture d’écran 2026-02-03 202032" src="https://github.com/user-attachments/assets/1d6033f8-cde7-419c-ace1-2aa8e0c90b07" />

**Lien produit :**  
[MAOPINER DC12V](https://www.amazon.ca/MAOPINER-Actuator-Mounting-Recliner-Electric/dp/B091CFVSHQ/?)

### Caractéristiques principales
| Critère | Valeur |
|-------|--------|
| Tension |12V |
| Force dynamique |NA |
| Force statique |900N |
| Course |100mm |
| Longueur rétractée |205mm |
| Longueur maximale |305mm |
| Vitesse |10mm/s |
| Fins de course |oui |
| Autres | |

### Avantages
- Longeure max exactement comme celle actuelle

### Inconvénients
- Marque moins reconnue
- Dimensions physique non mentionnées
- Force de 900N risque d'être la force statique

### Évaluation pour le projet
- **Commentaire :**  Ceci est un produit vendu sur Amazon, la marque semble peu reconnue. Il y a tout de même de bons reviews sur le produit.

## Actionneur #4 – [Firgelli P-series]

<img width="1842" height="567" alt="Capture d’écran 2026-02-03 204154" src="https://github.com/user-attachments/assets/0e8fceef-e56e-4d52-9ad8-ef3dff92f36d" />


**Lien produit :**  
- [RoboShop - NON DISPONIBLE](https://ca.robotshop.com/fr/products/actionneur-lineaire-tige-classique-firgelli-4-pouces?qd=e8d3465d7c4ae40b1a76cc6eaaab4de0)

- [Fournisseur](https://www.firgelliauto.ca/products/premium-linear-actuators?variant=15268681092)
### Caractéristiques principales
| Critère | Valeur |
|-------|--------|
| Tension |12V |
| Force dynamique |890N |
| Course |100mm |
| Longueur rétractée |205mm |
| Longueur maximale |305mm |
| Vitesse |7,62mm/s |
| Fins de course |oui |



### Évaluation pour le projet
- **Commentaire :**  Ceproduit sera restocké sur roboshop le 6 mars 2026


[Actuonix](https://ca.robotshop.com/products/actuonix-p16-p-linear-actuator-150mm-221-12v-w-potentiometer-feedback)
[Actuonix](https://ca.robotshop.com/products/t16-micro-linear-actuator-100mm-2561-12v-potentiometer-feedback?qd=3b7d3d9774cbe8190f6dd44ae5bd6ab4)