# Site Ponpon Games

Site vitrine statique (HTML + CSS, aucun outil à installer) hébergé sur GitHub Pages.

## Fichiers

| Fichier | Rôle |
|---|---|
| `index.html` | Accueil : présentation du studio, liste des jeux, contact |
| `motmagik.html` | Page de MotMagik avec lien Google Play |
| `confidentialite.html` | Confidentialité du site + liens vers la politique de chaque jeu |
| `motmagik-confidentialite.html` | Politique de confidentialité de MotMagik (FR/EN), reprise du dépôt motmagik-privacy |
| `mentions-legales.html` | Mentions légales (obligatoire en France) |
| `app-ads.txt` | Autorise AdMob à vendre la pub de vos applis (doit être à la racine du domaine) |
| `404.html` | Page d'erreur |
| `style.css` | Toutes les couleurs et la mise en forme (identité « Nuit douce », couleurs du logo mascotte) |
| `favicon.svg` | Logo / icône de l'onglet |

## À compléter avant la mise en ligne

Tout est rempli (AdMob `pub-2367508982670315`, package `fr.ponponinc.motmagik`, contact `ponponfun@proton.me`, éditeur non professionnel anonyme). Il reste en option des captures d'écran sur `motmagik.html`.

Éditeur anonyme : GitHub doit connaître votre identité réelle (nom et adresse renseignés dans votre compte), c'est la condition prévue par la LCEN. Si vous passez un jour en micro-entreprise, les mentions légales devront afficher nom, adresse et SIRET.

## Mise en ligne sur GitHub Pages

1. Créez un compte sur github.com puis un dépôt public nommé `ponpongames-site`.
2. Envoyez les fichiers : bouton **Add file › Upload files**, glissez tout le dossier, **Commit**.
3. **Settings › Pages** : Source = *Deploy from a branch*, branche `main`, dossier `/ (root)`, **Save**.
4. Après 1 à 2 minutes, le site est visible sur `https://pilow.github.io/ponpongames-site/`.

## Brancher le nom de domaine

1. Le domaine `ponpongames.fr` est commandé.
2. Dans **Settings › Pages › Custom domain**, saisissez `ponpongames.fr` puis **Save** (GitHub crée un fichier `CNAME`).
3. Chez le registraire, ajoutez ces enregistrements DNS :
   - 4 enregistrements `A` pour `@` : `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - 1 enregistrement `CNAME` pour `www` : `pilow.github.io`
4. Une fois le domaine vérifié, cochez **Enforce HTTPS**.
5. Vérifiez que `https://ponpongames.fr/app-ads.txt` s'affiche.

## Côté Play Console et AdMob

- Play Console › MotMagik › **Présence sur le Play Store › Fiche principale** : site web = `https://ponpongames.fr`
- Play Console › **Contenu de l'appli › Règles de confidentialité** : `https://ponpongames.fr/motmagik-confidentialite.html`
- AdMob › Applis › MotMagik › **app-ads.txt** : lancer la vérification (peut prendre jusqu'à 24 h).

## Ajouter un jeu

1. Copiez `motmagik.html` sous un nouveau nom et adaptez le texte et le lien.
2. Dans `index.html`, remplacez la carte « Prochain jeu » par une carte du nouveau jeu.
3. Ajoutez une ligne de plus dans `app-ads.txt` uniquement si vous changez de régie publicitaire.
