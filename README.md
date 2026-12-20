# OptiRelais

Le relais commercial des marques de lunettes, par Anne Wagner.

Site officiel : https://optirelais.com

## Site statique

Les fichiers publics sont dans `dist/`. Aucun framework ni compilation nécessaire.

- `dist/index.html` : page d’accueil, offre, Anne Wagner et préparateur de brief.
- `dist/style.css` : mise en page responsive et identité bleu marine/cuivre.
- `dist/app.js` : menu mobile, questions fréquentes et téléchargement du brief.
- `dist/assets/optirelais-hero.png` : illustration d’accueil approuvée avec le monogramme OR.
- `dist/assets/optirelais-monogram.svg` : logo vectoriel.
- `dist/assets/favicon.svg` : icône du navigateur.

## Cloudflare Pages

Connecter ce dépôt à Cloudflare Pages, branche `main`.

- Framework : aucun.
- Commande de build : aucune.
- Dossier de sortie : `dist`.
- Ajouter `optirelais.com` et `www.optirelais.com` aux domaines personnalisés, puis appliquer les enregistrements DNS indiqués par Cloudflare.

Chaque modification sur `main` déclenche un nouveau déploiement après connexion Git.

## Identité

- Bleu marine : `#06284B`
- Cuivre : `#B77A45`
- Blanc : `#FFFFFF`
- Signature : « Le relais commercial des marques de lunettes. »

## État fonctionnel

Le formulaire prépare et télécharge un brief localement. Il n’envoie aucun e-mail. L’activation de `contact@optirelais.com` et les coordonnées professionnelles restent à confirmer. Les exemples de témoignages sont explicitement signalés comme fictifs ; ils devront être remplacés par des avis authentiques validés.

Les scripts `update-brand.mjs`, `update-home.mjs` et `update-story.mjs` conservent l’historique des transformations de la première maquette ; ils ne sont pas nécessaires au déploiement.
