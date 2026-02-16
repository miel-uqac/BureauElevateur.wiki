# Objectif de la page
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

## Objectif du test
Activer l'actionneur et atteindre la limite de la course de 150mm.

## Vérifier les specs de l'actionneur
- L'actionneur est 12V -> Utiliser CH2
- Je n'ai pas la fiche technique de l'actionneur donc je doit me baser sur la fiche d'un actionneur similaire.

## Paramètres entrées dans le CH2 pour le premier test
| Paramètre            | Valeur réglée |
|----------------------|---------------|
| Tension de sortie    | 12 V          |
| Limite de courant    | 1 A           |
| Limite maximale V    | 14 V          |
| Limite maximale A    | 2 A           |

## Résulat du test

### L'actionneur à été mis en marche et à atteint sa longueure de course maximale de 150mm.
<img width="1116" height="707" alt="Capture d’écran 2026-02-16 144521" src="https://github.com/user-attachments/assets/0d15fddd-16fd-42e1-9e03-994b8065d928" />
<img width="751" height="903" alt="Capture d’écran 2026-02-16 142736" src="https://github.com/user-attachments/assets/8bead025-6e1c-477a-a161-24e190afc15c" />


### On connecte le fil noir au fil noir de l'actionneur et le fil rouge au fil Blanc de l'actionneur
<img width="751" height="403" alt="Capture d’écran 2026-02-16 143132" src="https://github.com/user-attachments/assets/edcc5376-d063-461a-8483-ffdd65b76dda" />

### La pince opposé du fil noir est connecté au ground et celle du rouge est connecté au positif
<img width="751" height="465" alt="Capture d’écran 2026-02-16 143154" src="https://github.com/user-attachments/assets/4be39b17-6c29-4805-8c11-a0b7358f54b4" />

# Test #2 pour rétracter l'actionneur

## Objectif du test
Le but de ce test est d'inverser les polarités pour tester la fonctionnalité de rétraction de l'actionneur.

## Paramètres entrées dans le CH2 pour le test #2
| Paramètre            | Valeur réglée |
|----------------------|---------------|
| Tension de sortie    | 12 V          |
| Limite de courant    | 1 A           |
| Limite maximale V    | 14 V          |
| Limite maximale A    | 2 A           |


### On inverse la connection des pinces à l'actionneur pour rétracter : Pince fil noir -> fil blanc, Pince fil rouge -> Fil noir
<img width="746" height="427" alt="Capture d’écran 2026-02-16 144230" src="https://github.com/user-attachments/assets/6feb5cee-51f6-4e02-9514-ff296050028d" />

## Résultat du test
L'actionneur à été totalement rétracté. Le test est réussi.

