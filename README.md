# Génie logiciel — Esquisses StarUML

Dépôt pédagogique privé personnel de Chamsoudine THIENTA.
Aucun lien avec le projet GGI.

## Accès

Transmettez votre pseudo GitHub à l'enseignant, puis acceptez son invitation.
Le dépôt est privé, mais tous les collaborateurs invités peuvent consulter les travaux présents dans ce dépôt. Une branche n'est pas un espace confidentiel individuel.

## Remise attendue

Dans `remises/nom-prenom/`, déposez :
- `esquisse.mdj` : le projet StarUML modifiable ;
- `diagrammes.pdf` : l'export lisible de vos diagrammes (ou des images PNG si nécessaire) ;
- `README.md` : nom et prénom, classe/groupe, titre du projet, brève description et liste des diagrammes remis.

Ne déposez aucun mot de passe, donnée réelle sensible ou installateur StarUML.
Les diagrammes attendus et la date limite seront précisés par l'enseignant.

## Première utilisation

Remplacez `nom-prenom` par votre identifiant sans espace ni accent. En cas d'homonyme, ajoutez votre pseudo GitHub.

```sh
git clone https://github.com/dinegamer/genie-logiciel-staruml.git
cd genie-logiciel-staruml
git switch remises-staruml
git switch -c etudiants/nom-prenom
```

Créez ensuite votre dossier `remises/nom-prenom/` et ajoutez-y les fichiers demandés.

```sh
git add remises/nom-prenom
git commit -m "Remise de mon esquisse StarUML"
git push -u origin etudiants/nom-prenom
```

Sur GitHub, ouvrez une Pull Request :
- base : `remises-staruml` ;
- branche proposée : `etudiants/nom-prenom` ;
- titre : `Esquisse StarUML — Nom Prénom — Classe`.

Pour une correction, faites un nouveau commit sur la même branche et un `git push` : la Pull Request sera actualisée.

## Règles du cours

Ne modifiez pas le travail des autres. N'envoyez rien directement sur `main` ou `remises-staruml` : l'enseignant vérifie puis fusionne les remises. Ne fusionnez pas vous-même les Pull Requests.
Ces règles sont des consignes pédagogiques ; elles ne constituent pas une protection technique des branches.