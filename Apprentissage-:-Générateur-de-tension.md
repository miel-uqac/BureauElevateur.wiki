# Objetcif de la page
L'objectif de cette page est d'apprendre à utiliser le générateur de tension (DC power supply) pour tester l'actionneur linéaire MOT-ACT-S-150.

# Étape 1 : Suivre le guide rapide fournit

## modèle : RIGOL DP831

| Modèle | Nombre de canaux | Tension/Courant de sortie par canal |
|--------|------------------|--------------------------------------|
| DP832  | 3                | 30V/3A, 30V/3A, 5V/3A               |
| DP831  | 3                | 8V/5A, 30V/2A, -30V/2A              |
| DP821  | 2                | 60V/1A, 8V/10A                      |
| DP811  | 1                | Plage 1 : 20V/10A ; Plage 2 : 40V/5A |

## l'interface utilisateur
L'interface utilisateur est la partie importante pour comprendre le fonctionnement et entrer les bon paramètres pour tester l'actionneur.
<img width="777" height="557" alt="Capture d’écran 2026-02-16 133247" src="https://github.com/user-attachments/assets/fab19d5f-109e-4287-8fa6-12ac90dd5d82" />

| No. | Explication |
|-----|-------------|
| 1   | Numéro du canal |
| 2   | Tension/Courant de sortie du canal |
| 3   | État de sortie du canal |
| 4   | Mode de sortie du canal |
| 6   | Tension de sortie réelle |
| 7   | Courant de sortie réel |
| 8   | Puissance de sortie réelle |
| 9   | Valeurs de réglage de la tension et du courant |
| 10  | Valeurs de réglage de la protection contre les surtensions et les surintensités |
| 11  | Barre de menu |

# Étape 2 : Tester l'actionneur linéaire MOT-ACT-S-150

## Vérifier les specs de l'actionneur
- L'actionneur est 12V -> Utiliser CH2
