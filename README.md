# Inventaire

Application d'inventaire physique : import du stock logiciel (Excel), saisie des quantités comptées depuis un PC ou un téléphone, écarts en quantité et en valeur (PMP), rapport par famille.

## Fichiers

- `index.html` : l'application.
- `catalogue.json` : famille, marque, catégorie et unité de chaque article (issu de famille.xlsx).
- `config.js` : adresse de la base Firebase où les saisies sont enregistrées.

## Mise en route

1. **Base Firebase** : sur console.firebase.google.com, créer un projet, puis « Realtime Database » > « Créer une base de données ». Copier son adresse (elle se termine par `firebasedatabase.app` ou `firebaseio.com`) dans `config.js`, entre les guillemets de `databaseURL`.
2. **Règles de la base** : dans l'onglet « Règles », mettre `".read": true` et `".write": true`, puis publier. Le « mode test » proposé par Firebase s'arrête tout seul après 30 jours. Avec ces règles, toute personne qui connaît l'adresse de la base peut lire et modifier l'inventaire.
3. **GitHub Pages** : dans le dépôt, Settings > Pages > Branch `main`, dossier `/ (root)`. L'application est alors à l'adresse `https://<compte>.github.io/<dépôt>/`.
4. Ouvrir l'application, cliquer sur « Nouvel exercice » (par exemple 2026), puis importer le fichier Excel du stock (colonnes Code, Référence, Désignation, PMP, BCS).
5. Donner l'adresse aux compteurs : ils saisissent depuis leur téléphone, tout arrive dans la même base.

## Règles de calcul

- Écart = quantité physique − stock logiciel **au moment du comptage**. Un article compté n'est plus touché par les imports suivants.
- Un nouvel import signale uniquement les articles non encore comptés dont la quantité a changé.
- Les articles comptés sans écart sont masqués par défaut (filtre « État » pour les revoir).
