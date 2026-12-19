# Inventaire

Application d'inventaire physique : import du stock logiciel (Excel), saisie des quantités comptées depuis un PC ou un téléphone, écarts en quantité et en valeur (PMP), rapport par famille.

## Fichiers

- `index.html` : l'application.
- `catalogue.json` : famille, marque, catégorie et unité de chaque article (issu de famille.xlsx).
- `config.js` : adresse de la base Firebase où les saisies sont enregistrées.
- `lib/` : lecteur de codes-barres utilisé par le bouton « Scanner une pièce » (zxing-wasm 3.1.9, copie non modifiée ; licences dans `lib/LICENCES.txt`). Ces fichiers doivent rester à côté de `index.html`.

## Mise en route

1. **Base Firebase** : sur console.firebase.google.com, créer un projet, puis « Realtime Database » > « Créer une base de données ». Copier son adresse (elle se termine par `firebasedatabase.app` ou `firebaseio.com`) dans `config.js`, entre les guillemets de `databaseURL`.
2. **Règles de la base** : dans l'onglet « Règles », mettre `".read": true` et `".write": true`, puis publier. Le « mode test » proposé par Firebase s'arrête tout seul après 30 jours. Avec ces règles, toute personne qui connaît l'adresse de la base peut lire et modifier l'inventaire.
3. **GitHub Pages** : dans le dépôt, Settings > Pages > Branch `main`, dossier `/ (root)`. L'application est alors à l'adresse `https://<compte>.github.io/<dépôt>/`.
4. Ouvrir l'application, cliquer sur « Nouvel exercice » (par exemple 2026), puis importer le fichier Excel du stock (colonnes Code, Référence, Désignation, PMP, BCS).
5. Donner l'adresse aux compteurs : ils saisissent depuis leur téléphone, tout arrive dans la même base.

## Règles de calcul

- Écart = quantité physique − stock logiciel **au moment du comptage**. Un article compté n'est plus touché par les imports suivants.
- Un nouvel import signale uniquement les articles non encore comptés dont la quantité a changé.
- Tous les articles à inventorier restent affichés, comptés ou non ; le filtre « État » permet de n'en voir qu'une partie. Les articles à stock nul n'apparaissent que par la recherche.

## Recherche et scan

- **Recherche par code** : il suffit de taper la fin du code. `1897`, `001897` ou `P1897` amènent l'article P001897 en tête de liste ; Entrée passe à sa quantité, puis Entrée revient à la recherche pour le code suivant. Sur téléphone, le bouton « 123 » donne le clavier des chiffres.
- **Scan** : l'image de la caméra est lue en pleine définition par le lecteur du téléphone quand il existe, par ZXing, et par une lecture « renforcée » qui moyenne les lignes de l'image pour les étiquettes pâles ou abîmées. Un code n'ouvre un article que si la lecture est confirmée (code à chiffre de contrôle, ou même lecture obtenue deux fois).
- **Lire le texte** : lecture du code ou de la référence imprimés (Tesseract, chargé depuis internet au premier usage). Le code d'une étiquette n'est accepté que si trois lectures au moins concordent ; sinon rien n'est ouvert.
- Une référence de fabricant ouvre l'article qui porte cette référence, avec les articles équivalents qui la citent dans leur désignation. Les caractéristiques communes à beaucoup d'articles (10W40, 205/55R16, 100AH…) ne sont pas traitées comme des références.
