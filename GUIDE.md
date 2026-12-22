# Guide Yomb : mettre le site en ligne et gérer les produits

Tout est gratuit. La seule dépense, plus tard, sera un nom de domaine (par exemple yomb.sn ou yomb.com, environ 10 000 FCFA par an).

## Contenu du dossier

- `index.html` : la boutique.
- `data/produits.json` : la liste des produits (nom, catégorie, prix, photo, description).
- `data/categories.json` : la liste des catégories.
- `data/reglages.json` : les numéros (WhatsApp, contact, Wave / Orange Money).
- `images/` : les photos des produits.
- `aide.html` : le mode d'emploi à envoyer au propriétaire de la boutique.
- `.pages.yml` : les réglages de l'espace admin (ne pas modifier).

## Étape 1 : mettre le site en ligne (une seule fois, environ 15 minutes)

1. Créez un compte gratuit sur **github.com**.
2. Créez un nouveau dépôt (bouton « New »), nommé par exemple `yomb`.
3. Cliquez sur « uploading an existing file » et glissez-y **tout le contenu** du dossier `yomb` (y compris `.pages.yml`).
4. Créez un compte gratuit sur **netlify.com** avec votre compte GitHub.
5. Cliquez sur « Add new site » puis « Import an existing project », choisissez GitHub, puis le dépôt `yomb`. Laissez les réglages vides et cliquez sur « Deploy ».
6. Votre site est en ligne à une adresse du type `yomb.netlify.app`.

## Étape 2 : ajouter ou modifier des produits (au quotidien)

1. Allez sur **app.pagescms.org** et connectez-vous.
2. Ouvrez le projet `yomb`, puis le menu **Produits**.
3. Ajoutez un élément à la liste, ou ouvrez un produit existant.
4. Remplissez la fiche, puis appuyez sur **Save**. Le site se met à jour tout seul en une minute environ.

| Champ | À quoi il sert |
|---|---|
| Nom, Catégorie, Prix | Obligatoires. La catégorie doit exister dans le menu Catégories. |
| Ancien prix | Pour une promo : le site calcule le pourcentage. Sinon 0. |
| Photo principale | La photo de la liste et de la page produit. |
| Autres photos | Jusqu'à 8 photos de plus sur la page produit. |
| Description | Quelques phrases simples. |
| Caractéristiques | Une ligne par détail, par exemple Autonomie : 7 jours. |
| En stock | Décochez quand le produit est épuisé. |
| Quantité en stock | Vide : le site affiche « En stock ». Un nombre : le site l'affiche et bloque les commandes au-delà. 0 : épuisé. |
| Mettre en avant | Le produit passe en premier. |

Important : la commande arrive sur WhatsApp, donc le stock ne baisse pas tout seul. Après une vente, changez la quantité vous-même.

- Menu **Catégories** : ajouter une catégorie.
- Menu **Réglages (numéros)** : changer le numéro WhatsApp, le numéro de contact ou le numéro Wave / Orange Money.

Chaque produit a sa propre adresse (bouton « Partager ce produit »), à envoyer sur WhatsApp ou à mettre dans une publicité. Si vous changez le nom du produit, son adresse change aussi.

## Donner la gestion au propriétaire de la boutique

Le client gère ses produits depuis son téléphone, avec une simple adresse e-mail. Il n'a pas besoin de compte GitHub, et c'est gratuit. Vous gardez le site et ses réglages techniques.

1. Demandez au client son adresse e-mail.
2. Sur **app.pagescms.org**, ouvrez le projet de sa boutique, puis **Collaborators**, puis **Invite collaborator**. Entrez son e-mail et envoyez.
3. Envoyez-lui ce message sur WhatsApp :

> Bonjour, votre boutique est prête. Vous allez recevoir un e-mail de Pages CMS : ouvrez-le sur votre téléphone dans les 24 heures et connectez-vous avec la même adresse. Le mode d'emploi est ici : https://yomb.netlify.app/aide.html

À savoir :
- L'invitation expire après 24 heures. Si le client l'a ratée, renvoyez-la.
- Le client peut modifier les produits, les catégories, les photos et les numéros. Il ne peut pas toucher au design ni inviter d'autres personnes.
- Pour retirer son accès, enlevez-le dans **Collaborators**.
- Un dépôt GitHub par boutique : ainsi chaque client ne voit que la sienne.
- Si un client veut un jour être propriétaire de tout, vous pourrez transférer le dépôt GitHub vers son compte.

## Mettre à jour une boutique déjà en ligne

Remplacez seulement `index.html`, `.pages.yml`, `aide.html` et `GUIDE.md` dans le dépôt GitHub. **Ne remplacez pas le dossier `data/`** : il contient les produits du client.

## Étape 3 (plus tard) : votre propre nom de domaine

Achetez le domaine (par exemple chez Netlify, OVH ou un revendeur .sn), puis dans Netlify allez dans « Domain management » et ajoutez-le.
