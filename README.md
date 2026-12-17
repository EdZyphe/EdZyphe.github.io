# Portfolio de Pierre Weill — source

Site statique (HTML/CSS/JS, sans dépendance) publié sur GitHub Pages.

- `index.html`, `style.css`, `script.js`, `favicon.svg` : le site
- `fonts/` : Besley et Archivo, hébergées ici (licence SIL OFL 1.1, voir `fonts/OFL-*.txt`)
- `media/` : images optimisées (WebP, variantes 320/640/1200 px et original jusqu'à 2000 px, provenance dans les fichiers `.json` voisins) et vidéos ré-encodées (H.264, son normalisé vers -14 LUFS)
- Sources haute définition conservées hors de ce dépôt.

Prévisualiser : `python3 -m http.server` dans ce dossier, puis http://localhost:8000

## Mise en ligne sur pierreweill.com (o2switch)

Le site est servi par l'hébergement o2switch ; GitHub reste la source.

1. Modifier le site ici, sur GitHub (branche `main`).
2. Dans cPanel > **Git™ Version Control** > dépôt du site > **Pull or Deploy** :
   « Update from Remote », puis « Deploy HEAD Commit ».
   `.cpanel.yml` copie alors les fichiers du site dans le dossier racine du domaine.

- `.htaccess` : redirige vers `https://pierreweill.com` (sans www), compression et cache.
- `robots.txt`, `sitemap.xml` : pour les moteurs de recherche. Mettre à jour `<lastmod>` après une grosse modification.
- Nouveau fichier ou dossier à la racine du site : l'ajouter à la liste de `.cpanel.yml`.

## Ancienne adresse edzyphe.github.io

`docs/` contient seulement une page qui renvoie vers pierreweill.com (en gardant le chemin et l'ancre des anciens liens).
Une fois pierreweill.com en ligne : GitHub > Settings > Pages > « Deploy from a branch » > `main` et dossier `/docs`.
`docs/` n'est pas copié chez o2switch.
