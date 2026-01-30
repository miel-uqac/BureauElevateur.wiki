# Checklist d’achat – Actionneur linéaire (tableau)

| Critère | Valeur cible pour le projet | Pourquoi c’est important |
|-------|-----------------------------|--------------------------|
| Course (Stroke) | ~75 mm (70–100 mm acceptable) | La course peut être plus longue, tant que la course + Longueure rétractée ≈ Longueure max |
| Longueur rétractée | ≤ 235 mm (trou à trou) | Doit rentrer physiquement dans le mécanisme en position basse |
| Longueur maximale | ~305 mm (trou à trou) | Doit permettre d’atteindre la hauteur maximale sans forcer |
| Force dynamique (en mouvement) | **_Encore incertaint_** (En Newtons)| Force réellement disponible pour monter/descendre la table |
| Force statique | > force dynamique | Permet de maintenir la table à une hauteur donnée sans affaissement |
| Back-drive force | Suffisamment élevée | Empêche la table de descendre lorsque l’actionneur n’est pas alimenté |
| Vitesse | ~5 à 15 mm/s | Favorise un mouvement contrôlé et sécuritaire |
| Tension d’alimentation | 12 V DC | Compatible avec une alimentation simple et sécuritaire |
| Courant de décrochage | Compatible avec le driver moteur | Évite la surchauffe et les défaillances électriques |
| Fins de course | Intégrées ou ajoutables | Protègent le mécanisme si la course est supérieure à celle du ressort |
| Charge latérale max | Faible ou montage limitant les efforts | Les actionneurs ne sont pas conçus pour supporter des forces latérales |
| Documentation | Fiche technique claire | Indispensable pour justifier les choix techniques |

# Liste des actionneurs potentiels

# Actionneur #1 – [Actionneur linéaire VEVOR 12 V, 100 mm]


<img width="470" height="1144" alt="Capture d’écran 2026-01-29 213405" src="https://github.com/user-attachments/assets/388e8633-ab31-45f6-8d7c-22e30156a81c" />

**Lien produit :**  
[l'actionneur VEVOR](https://www.vevor.ca/linear-actuator-c_44437/vevor-linear-actuator-12v-4-inch-high-load-330lbs-1500n-linear-actuator-0-19-s-linear-motion-actuator-with-mounting-bracket-and-ip54-protection-p_010907137841)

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