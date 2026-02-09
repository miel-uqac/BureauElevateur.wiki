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

# Fournisseur : Roboshop

## Actionneur #1 [Actuonix P16-P 64:1]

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

## Actionneur #2 [Actuonix L16-P 150:1]

<img width="1916" height="756" alt="Capture d’écran 2026-02-05 085612" src="https://github.com/user-attachments/assets/0effb040-c360-4a69-b2e9-44b4420a77ca" />


**Lien produit :**  
[Actuonix L16 140mm 150:1](https://ca.robotshop.com/products/actuonix-l16-actuator-140mm-1501-6v-rc-control?qd=676c4c58e08edab0ea2f3dba256ab72b)

### Caractéristiques principales
| Critère | Valeur |
|-------|--------|
| Tension |6v |
| Force dynamique |200N|
| Force statique |102N|
| Course |140mm |
| Longueur rétractée |208mm |
| Longueur maximale |348 |
| Vitesse |4-7 mm/s |
| Fins de course |OUI |
| Autres |Max side-load : 20N (5 lbs) |

### Avantages
- Force de 200N

### Inconvénients
- 6v

- **Commentaire :** 

## Actionneur #3 [Actuonix P16 100mm 256:1]

<img width="1900" height="711" alt="Capture d’écran 2026-02-05 092208" src="https://github.com/user-attachments/assets/8c465f39-dff6-4606-8312-7bbe57849efd" />


**Lien produit :**  
[Actuonix Actuonix P16 100mm 256:1](https://ca.robotshop.com/products/p16-linear-actuator-100mm-2561-12v-potentiometer-feedback?qd=c9827de00d684b0e656a4eea374519c8)

### Caractéristiques principales
| Critère | Valeur |
|-------|--------|
| Tension |6v |
| Force dynamique |300N|
| Force statique |500N|
| Course |100mm |
| Longueur rétractée |147mm |
| Longueur maximale |247mm |
| Vitesse |3 mm/s |
| Fins de course |OUI |
| Autres |Max side-load : 15N |

### Avantages
- Force de 300N

### Inconvénients
- Un peu trop court (ajustement des points d'ancrage nécessaire

- **Commentaire :**  Cet actionneur est un peu trop court mais avec certaines modifications des points d'encrage il pourrait fonctionner.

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

- **Commentaire :**  Ceproduit sera restocké sur roboshop le 6 mars 2026

---
# Fournisseur - DigiKey
## Actionneur #5 – [POLOLU 4"]
<img width="1093" height="412" alt="Capture d’écran 2026-02-04 150406" src="https://github.com/user-attachments/assets/f3852330-6554-471e-8b91-e830e816483a" />

**Lien produit :**  
[URL du produit](https://www.digikey.ca/en/products/detail/pololu/2304/10450299)
[Fiche technique](https://www.pololu.com/file/0J1803/GF23-Linear-Actuator-Data-Sheet.pdf)

### Caractéristiques principales
| Critère | Valeur |
|-------|--------|
| Tension |12v |
| Force dynamique |500N |
| Force statique |1500N |
| Course |100mm |
| Longueur rétractée |209mm |
| Longueur maximale |309 |
| Vitesse |14,5mm/s |
| Fins de course |OUI |


### Avantages
- Puissance suffisante

### Inconvénients
- Dimensions peut-être limitantes
- Dispendieux

# Fournisseur - Vevor
## Actionneur #6 – [Actionneur linéaire VEVOR 12 V, 100 mm]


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


# Fournisseur Amazon
## Actionneur #7 – [Actionneur MAOPINER 100mm]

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


# Fournisseur : Abra Electronics
**Les options d'actionneurs de type prototypage sont tous trop petits**
(Actionneur 100mm non compatible)[https://abra-electronics.com/3d-printers-en/linear-movement/linear-actuators/fit0806.html]

## Actionneur #8 MOT-ACT100B 12VDC 100mm
 
<img width="1566" height="510" alt="Capture d’écran 2026-02-05 111627" src="https://github.com/user-attachments/assets/26ef9bc8-13e3-472e-aae9-26d948a26946" />

**Lien produit :**
- [Abra](https://abra-electronics.com/3d-printers-en/linear-movement/linear-actuators/mot-act100b-12vdc-100mm-stroke-7mm-s-aluminum-shaft-linear-actuator-900-n.html)

- [Version 500N](https://abra-electronics.com/3d-printers-en/linear-movement/linear-actuators/mot-act100-12vdc-100mm-stroke-500n-20mm-s-aluminum-shaft-linear-actuator.html#:~:text=Description-,12VDC%20100mm%20Stroke%20500N%2020MM/s%20Aluminum%20Shaft%20Linear%20Actuator,allows%20you%20to%20change%20directions.&text=Weight:%20approx.,2%20lbs.)

### Caractéristiques principales
| Critère | Valeur |
|-------|--------|
| Tension |12V |
| Force dynamique |900N |
| Course |100mm |
| Longueur rétractée |En attente |
| Longueur maximale |En attente |
| Vitesse |7mm/s |
| Fins de course |oui |

- **Commentaire :**  En attente de la fiche technique détaillé du fournisseur