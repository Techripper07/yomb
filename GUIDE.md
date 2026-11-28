# Guide Yomb : mettre le site en ligne et gérer les produits

Tout est gratuit. La seule dépense, plus tard, sera un nom de domaine (par exemple yomb.sn ou yomb.com, environ 10 000 FCFA par an).

## Contenu du dossier

- `index.html` : la boutique.
- `data/produits.json` : la liste des produits (nom, catégorie, prix, photo, description).
- `data/categories.json` : la liste des catégories.
- `data/reglages.json` : les numéros (WhatsApp, contact, Wave / Orange Money).
- `images/` : les photos des produits.
- `.pages.yml` : les réglages de l'espace admin (ne pas modifier).

## Étape 1 : mettre le site en ligne (une seule fois, environ 15 minutes)

1. Créez un compte gratuit sur **github.com**.
2. Créez un nouveau dépôt (bouton « New »), nommé par exemple `yomb`.
3. Cliquez sur « uploading an existing file » et glissez-y **tout le contenu** du dossier `yomb` (y compris `.pages.yml`).
4. Créez un compte gratuit sur **netlify.com** avec votre compte GitHub.
5. Cliquez sur « Add new site » puis « Import an existing project », choisissez GitHub, puis le dépôt `yomb`. Laissez les réglages vides et cliquez sur « Deploy ».
6. Votre site est en ligne à une adresse du type `yomb.netlify.app`.

## Étape 2 : ajouter ou modifier des produits (au quotidien)

1. Allez sur **app.pagescms.org** et connectez-vous avec votre compte GitHub.
2. Choisissez le dépôt `yomb`.
3. Menu **Produits** : cliquez sur « Ajouter » pour un nouveau produit. Remplissez le nom, la catégorie, le prix en FCFA, ajoutez une photo, puis cliquez sur **Save**.
4. Menu **Catégories** : ajoutez une nouvelle catégorie de la même façon. Ensuite, dans un produit, écrivez exactement ce nom de catégorie.
5. Le site se met à jour tout seul en une minute environ.

6. Menu **Réglages (numéros)** : changez à tout moment le numéro WhatsApp des commandes, le numéro de contact, ou ajoutez le numéro Wave / Orange Money. Le site entier se met à jour.

Astuces :
- Pour une promotion, mettez l'ancien prix dans « Ancien prix ». Le site affiche automatiquement le pourcentage de réduction.
- Décochez « En stock » quand un produit est épuisé.
- Cochez « Mettre en avant » pour afficher un produit en premier.

## Étape 3 (plus tard) : votre propre nom de domaine

Achetez le domaine (par exemple chez Netlify, OVH ou un revendeur .sn), puis dans Netlify allez dans « Domain management » et ajoutez-le.
