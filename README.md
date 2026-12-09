# Génie logiciel — Esquisses StarUML

Dépôt pédagogique personnel public, sans lien avec GGI.

## Accès et confidentialité

Aucune invitation nécessaire pour consulter le dépôt et proposer une remise via un fork.
Tous les fichiers et l'historique sont publics. La suppression ultérieure du dépôt ne supprime pas les copies ou forks déjà créés.
N'ajoutez aucun mot de passe, numéro de téléphone, adresse, note individuelle ou donnée réelle sensible. Utilisez un identifiant de remise ou votre pseudo GitHub ; communiquez votre identité à l'enseignant en privé si nécessaire.

## Remise attendue

Dans `remises/votre-identifiant/`, déposez :
- `esquisse.mdj` : le projet StarUML modifiable ;
- `diagrammes.pdf` : un export lisible des diagrammes, ou des images PNG ;
- `README.md` : titre du projet, courte présentation et liste des diagrammes remis.

Les diagrammes attendus et la date limite seront précisés par l'enseignant.

## Remettre votre travail sans invitation

1. Connectez-vous à votre compte GitHub.
2. Cliquez sur **Fork** pour créer votre copie du dépôt. Décochez **Copy the main branch only** afin d'inclure la branche `remises-staruml`.
3. Clonez votre propre fork et créez votre branche (remplacez les identifiants ci-dessous).

```sh
git clone https://github.com/VOTRE-PSEUDO/genie-logiciel-staruml.git
cd genie-logiciel-staruml
git remote add upstream https://github.com/dinegamer/genie-logiciel-staruml.git
git fetch upstream
git switch -c etudiants/votre-identifiant upstream/remises-staruml
```

Créez votre dossier `remises/votre-identifiant/` et ajoutez vos fichiers.

```sh
git add remises/votre-identifiant
git commit -m "Remise de mon esquisse StarUML"
git push -u origin etudiants/votre-identifiant
```

Sur GitHub, ouvrez une **Pull Request** :
- dépôt de destination : `dinegamer/genie-logiciel-staruml` ;
- branche de base : `remises-staruml` ;
- dépôt source : votre fork ;
- branche source : `etudiants/votre-identifiant` ;
- titre : `Esquisse StarUML — votre-identifiant — titre du projet`.

Pour corriger votre remise, faites un nouveau commit sur la même branche et un `git push` : la Pull Request sera actualisée.

Ne modifiez pas les dossiers des autres. L'enseignant vérifie les travaux et fusionne les Pull Requests. Rendre le dépôt public ne donne pas le droit de pousser directement dans le dépôt de l'enseignant.