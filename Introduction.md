## Configuration de l'environnement de développement
#### Prérequis:
* L'IDE Arduino doit être installé
* Une copie du répertoire git doit être sur le poste (`git clone https://github.com/ClubCedille/nETSpresso.git`)

#### Étapes:

1. Copier le contenu de `nETSpresso/box/libraries/` dans le dossier des librairies du IDE Arduino (sous Ubuntu: `/usr/share/arduino/libraries`)

2. S'assurer que l'utilisateur est dans le groupe `dialout`

3. Brancher l'adaptateur USB2Serial sur le board


## Informations utiles
* Le board envoie des messages plus détaillés sur son status/ses erreurs sur le port série (on peut y accéder depuis l'IDE Arduino)