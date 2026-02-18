# objectif de la page
Cette page à pour but de tester les différents code sur le Github du SB components breadboard pour mieux comprendre le fonctionnement du microcontrôleur.

**Lien du GitHub :** [Github](https://github.com/sbcshop/Raspberry-Pi-Pico-Breadboard-Kit/blob/main/examples/Test_old.py)

# Exercice 1
Cet exercice à pour but de tester tous les composantes du breadboard (LED, BOUTONS, BUZZER)

## Le code utilisé pour le test
<img width="678" height="791" alt="Capture d’écran 2026-02-18 114315" src="https://github.com/user-attachments/assets/443898c2-95b6-4c31-b6aa-4ffe41c1d630" />

## Observation
Le code semblait avoir pour but d'allumer une LED et d'activer le buzzer à en appuyant chaque bouton. Pourtant rien ne se passe en appuyant sur un bouton.

## Cause probable du problème
Ce code assume probablement que les boutons sont automatiquement connectés aux GPIO mais ça ne semble pas être le cas.

## Solution (Chat GPT)
ChatGPT m'a recommandé de tester ce code pour voir si les boutons sont bel et bien connectés automatiquement aux GPIO. Si un bouton est bien connecté, sont état va changer à "1" quand on appuie dessus et ce sera affiché dans la console

<img width="880" height="760" alt="Capture d’écran 2026-02-18 114939" src="https://github.com/user-attachments/assets/109feb4e-7891-40e4-ad62-22675ad227a3" />

### Résulat
Aucun changement d'état est affiché dans la console en appuyant sur un bouton

### Tester en connectant le bouton directement au GPIO
![a813d77a-318a-435c-9b7e-357039957344](https://github.com/user-attachments/assets/579ac75c-2758-48d5-a49e-32984f362a6b)

### Affichage en console
On voit que l'état du bouton change en appuyant dessus

<img width="721" height="267" alt="Capture d’écran 2026-02-18 115657" src="https://github.com/user-attachments/assets/18c23f2c-4e6f-4bab-b476-6925abe50873" />

### Conclusion
On doit directement connecter les boutons au GPIO pour les faire fonctionner.

# Exercice 2
Voici le code fourni pour cet exercice

<img width="692" height="802" alt="Code1" src="https://github.com/user-attachments/assets/86f201e5-52d4-4b24-b32d-b4e3479b6091" />

## Hypothèse
Selon mon analyse du code, je suppose que ce code permet d'activer les 4 LED et le Buzzer lorsqu'on appuie sur le Bouton 1.

La boucle "While 1" permet de que lorsque le bouton est appuyé -> logique = 1 -> les LED et Buzzer sont activés avec "Toggle()"

## Résultat

Dès le lancement du programme les LED alumment et le buzzer est activé. Appuyer sur le bouton 1 ne fait qu'afficher dans la console 'Button 1 pressed!'
![94198844-538e-4bda-9a01-d90a6e8bd04a](https://github.com/user-attachments/assets/a9f88a85-f09c-4e26-9742-7bacea8683e6)


