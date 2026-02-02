# Objectif de la page
Cette page vise à expliquer les principaux critères techniques utilisés pour décrire
un actionneur linéaire. Elle a pour objectif de faciliter la compréhension des fiches
techniques et d’aider au choix d’un actionneur adapté aux besoins du projet.

# 1. Qu’est-ce qu’un actionneur linéaire
Un actionneur linéaire est un dispositif électromécanique qui transforme un mouvement
de rotation (généré par un moteur électrique) en un mouvement linéaire contrôlé.

Exemples d’applications :
- Bureaux ajustables en hauteur
- Robotique
- Automatisation domestique
- Systèmes mécaniques contrôlés électroniquement

# Paramètres mécaniques essentiels

## 2.1 Course (Stroke)
La course correspond à la distance maximale parcourue par la tige de l’actionneur entre
sa position rentrée et sa position sortie.

- Unité : millimètres (mm)

### 2.1.1 Standards de course
Les actionneurs linéaires sont généralement fabriqués avec des courses standardisées,
plutôt qu’avec des valeurs continues sur mesure.

**Courses courantes (selon les gammes) :**

- **Gamme courte (robotique / précision)**  
  20 mm, 30 mm, 50 mm, 75 mm, 100 mm  
  → Fréquentes pour les petits actionneurs à faible ou moyenne force.

- **Gamme standard (la plus répandue)**  
  100 mm, 150 mm, 200 mm, 250 mm, 300 mm  
  → Utilisées pour la majorité des applications industrielles légères et domestiques.

- **Gamme longue (applications industrielles)**  
  400 mm, 500 mm, 600 mm et plus.

**À noter :**
- Les courses intermédiaires (ex. 75 mm) sont moins courantes pour les actionneurs à
  forte capacité de charge.
- Il est fréquent de sélectionner un actionneur avec une course légèrement supérieure
  à celle requise (ex. 100 mm) et de limiter la course à l’aide de fins de course ou
  de butées mécaniques.
- Cette approche est considérée comme une pratique standard en conception mécanique.

## 2.2 Force maximale (Dynamic Force / Lifted Force)
La force maximale représente la force que l’actionneur peut exercer lorsqu’il est en
mouvement.

- Unité : Newton (N)

**Importance :**
- Doit être suffisante pour déplacer la charge prévue.
- Il est recommandé d’ajouter une marge de sécurité pour tenir compte des
  frottements et des pertes mécaniques.

## 2.3 Force statique maximale
La force statique maximale correspond à la force que l’actionneur peut supporter
lorsqu’il est à l’arrêt, sans se déplacer.

**Importance :**
- Permet de maintenir une position fixe sans mouvement non désiré.

## 2.4 Charge latérale maximale (Side Load)
La charge latérale correspond à une force appliquée perpendiculairement à l’axe de
l’actionneur.

**Importance :**
- Les actionneurs linéaires sont conçus pour travailler axialement.
- Une charge latérale excessive peut endommager prématurément l’actionneur.

# 3. Paramètres de performance

## 3.1 Vitesse
La vitesse indique la rapidité à laquelle la tige se déplace.

- Unité : mm/s

**À noter :**
- La vitesse diminue généralement lorsque la charge augmente.
- Une vitesse plus faible offre souvent un meilleur contrôle et plus de couple.

## 3.2 Rapport d’engrenage (Gear Ratio)
Le rapport d’engrenage indique la réduction entre le moteur et le mécanisme linéaire.

**Importance :**
- Un rapport élevé (ex : 35:1) augmente la force mais réduit la vitesse.
- Un rapport faible (ex: 2:1) augmente la vitesse mais réduit la force disponible.

## 3.3 Max Force (lifted): 50 N
Force maximale que l’actionneur peut exercer en mouvement.

## 3.4** Back-drive force**
La force de back-drive correspond à la force nécessaire pour déplacer l’actionneur
lorsqu’il n’est pas alimenté.

**Importance :**
- Une faible back-drive force signifie que la charge peut déplacer l’actionneur.
- Une forte back-drive force permet un meilleur maintien de position.

## 3.5 Peak Power Point:
Point de fonctionnement où la puissance mécanique fournie est maximale.

**Signification : (ex : 50 N at 16 mm/s)**
- L’actionneur délivre 50 N
- À une vitesse de 16 mm/s
- À ce point, le produit force × vitesse est maximal

## 3.6 Peak Efficiency Point
Point de fonctionnement où l’actionneur est le plus efficace énergétiquement.

# 4. Paramètres électriques

## 4.1 Tension d’alimentation
La tension requise pour alimenter le moteur de l’actionneur.

- Valeurs courantes : 6 V, 12 V, 24 V DC

**Importance :**
- Doit être compatible avec l’alimentation et le driver moteur utilisés.

## 4.2 Courant de décrochage (Stall Current)
Le courant consommé lorsque l’actionneur est bloqué.

**Importance :**
- Permet de dimensionner correctement l’alimentation et le driver moteur.
- Un courant trop élevé peut endommager les composants électroniques.

## 4.3 Cycle de fonctionnement (Duty Cycle)
Le duty cycle indique le pourcentage de temps durant lequel l’actionneur peut
fonctionner sans surchauffe.

Exemple :
- 20 % signifie 2 minutes de fonctionnement pour 8 minutes de repos.

# 5. Capteurs et sécurité

## 5.1 Fins de course
Les fins de course sont des interrupteurs internes ou externes qui arrêtent le
mouvement lorsque l’actionneur atteint ses limites.

**Importance :**
- Protègent l’actionneur contre les surcharges mécaniques.
- Améliorent la sécurité globale du système.

## 5.2 Retour de position (Feedback)
Certains actionneurs intègrent un potentiomètre ou un capteur permettant de connaître
la position exacte de la tige.
 
### Feedback Potentiometer
Potentiomètre intégré servant à mesurer la position de la tige.
### Feedback Linearity: Less than 2.00 %
Indique la précision du signal de position par rapport au déplacement réel.

**Importance :**
- Permet un contrôle précis de la position.
- Utile pour les systèmes automatisés ou programmables.

# 6. Paramètres environnementaux

## 6.1 Température de fonctionnement
Plage de température dans laquelle l’actionneur peut fonctionner correctement.

## 6.2 Indice de protection (IP)
L’indice IP indique la résistance à la poussière et à l’humidité.

Exemple :
- IP54 : protection contre la poussière et les projections d’eau.
