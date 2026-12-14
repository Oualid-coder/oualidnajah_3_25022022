# Oh My Food

Site statique « ohmyfood » : une page d'accueil présentant quatre restaurants parisiens et une page de menu par restaurant. Le site est réalisé en HTML et Sass, sans JavaScript applicatif : toutes les animations sont en CSS.

## Pages

- `index.html` : animation de chargement, bloc de recherche, section « Fonctionnement » en trois étapes, cartes des restaurants.
- `menu1.html` à `menu4.html` : menu d'un restaurant (entrées, plats, desserts, prix) et bouton « Commander ».

| Page | Restaurant |
| --- | --- |
| `menu1.html` | Á la française |
| `menu2.html` | La palette du goût |
| `menu3.html` | La note enchantée |
| `menu4.html` | Le délice des sens |

## Animations CSS

- **Chargement de l'accueil** (`sass/layout/_spinner.scss`) : une scène dessinée en CSS (poivrier, cuillère, marmite, flamme) s'anime, puis le contenu de la page se déploie après 5 secondes.
- **Apparition des plats** (`sass/pages/_menu.scss`) : les lignes du menu apparaissent l'une après l'autre, avec un délai calculé dans une boucle Sass `@for`.
- **Survol d'un plat** : un bloc avec une icône de validation glisse depuis la droite et décale le prix.
- **Cœur « favori »** (`sass/component/_heart.scss`) : changement de couleur progressif au survol.

## Stack

- HTML5
- Sass (syntaxe SCSS) : variables, maps, mixins, imbrication, boucles
- Points de rupture définis dans `sass/utils/_variables.scss` : 599 px (mobile) et 992 px (tablette)
- normalize.css, inclus dans le dépôt
- Polices Roboto et Shrikhand (Google Fonts) et icônes Font Awesome, chargées depuis Internet
- Scripts npm : Sass pour la compilation, PostCSS + Autoprefixer pour les préfixes (`browserslist` : `last 4 versions`)

## Architecture

```
.
├── index.html                # Page d'accueil
├── menu1.html … menu4.html   # Une page de menu par restaurant
├── package.json              # Scripts de compilation
├── sass/
│   ├── main.scss             # Point d'entrée : importe tous les partiels
│   ├── base/                 # Styles de base et typographie
│   ├── utils/                # Variables, mixins (fonctions : fichier vide)
│   ├── component/            # Boutons, cœur
│   ├── layout/               # Loader, en-tête, recherche, fonctionnement, cartes, pied de page
│   └── pages/                # Page de menu et ses animations
└── public/
    ├── css/
    │   ├── normalize.css
    │   ├── style.css         # CSS compilé (compressé), chargé par les pages
    │   ├── style.css.map
    │   └── prefixed/         # Sortie d'Autoprefixer
    └── img/                  # Photos des restaurants et logo
```

## Installation

```bash
git clone https://github.com/Oualid-coder/oualidnajah_3_25022022.git
cd oualidnajah_3_25022022
```

Le CSS compilé est versionné : aucune installation n'est nécessaire pour consulter le site.

Pour recompiler les styles, les commandes `sass` et `postcss` doivent être disponibles. Le `package.json` ne déclare aucune dépendance : il faut donc installer soi-même Sass, PostCSS CLI et Autoprefixer (voir « Points à confirmer »).

## Lancement

Ouvrir `index.html` dans un navigateur.

Compiler le Sass en continu vers `public/css/style.css` (sortie compressée) :

```bash
npm run sass
```

Générer la version préfixée dans `public/css/prefixed/` :

```bash
npm run prefix
```

## Tests

Le dépôt ne contient aucun test automatisé.

## Points à confirmer

- Le cadre du projet (formation, maquette de référence) n'apparaît pas dans le code.
- Les versions de Sass, PostCSS CLI et Autoprefixer utilisées ne sont pas connues : le `package.json` n'a ni `dependencies` ni `devDependencies`, et aucun fichier de verrouillage n'est présent.
- Les pages chargent `public/css/style.css` et non la version préfixée de `public/css/prefixed/` : le fichier destiné à la mise en ligne n'est pas établi.
- Le champ `main` du `package.json` pointe vers un `index.js` qui n'existe pas.
