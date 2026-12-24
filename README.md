# Galerie Cloudinary — IR Gloria Mukweso

## Présentation du projet

**Galerie Cloudinary — IR Gloria Mukweso** est un petit site web qui présente quatre photographies hébergées sur Cloudinary.

J’ai réalisé ce projet dans le cadre du devoir **« Utiliser Cloudinary pour héberger des images »** du cours **Cloud Computing**. Mon objectif est de comprendre l’utilisation d’un service cloud et de l’intégrer dans une application web simple.

Les images ne sont pas enregistrées dans le dossier du projet : elles sont chargées directement à partir de leurs liens publics Cloudinary.

![Aperçu du projet](./assets/capture.png)

## Objectif du devoir

Ce projet montre comment :

- créer un compte Cloudinary ;
- téléverser des images dans une bibliothèque Cloudinary ;
- récupérer les liens publics des images ;
- afficher ces liens dans une page web ;
- ajouter un titre et une description à chaque image ;
- adapter une page aux écrans d’ordinateur et de téléphone ;
- publier le code source sur GitHub ;
- déployer gratuitement le site sur Internet.

## Technologies utilisées

- **HTML5** : structure de la page.
- **CSS3** : mise en page, styles et adaptation aux écrans mobiles.
- **JavaScript** : visualiseur plein écran, navigation et actions sur les images.
- **Cloudinary** : stockage et distribution des photographies.
- **Git et GitHub** : gestion du code source et publication du dépôt.
- **GitHub Pages** : publication gratuite du site.

## Utilisation de Cloudinary

J’ai téléversé quatre photographies dans ma bibliothèque Cloudinary. Pour chacune d’elles, j’ai obtenu une URL publique contenant le nom du cloud `ld9qxavc`, le dossier `image/upload` et le nom du fichier.

Dans mon fichier `index.html`, j’utilise ces URLs dans les attributs `src` des balises `<img>`. Les images sont donc chargées depuis Cloudinary, et non depuis le dossier `assets` du projet.

Exemple :

```html
<img
  src="https://res.cloudinary.com/ld9qxavc/image/upload/v1798143526/Gloria3.jpg"
  alt="Gloria 3"
>
```

## Images du projet

| Image | Titre | Description | Lien Cloudinary |
|---|---|---|---|
| ![Gloria 3](https://res.cloudinary.com/ld9qxavc/image/upload/w_300/v1798143526/Gloria3.jpg) | Gloria 3 | Portrait présentant une expression assurée et élégante. | [Ouvrir](https://res.cloudinary.com/ld9qxavc/image/upload/v1798143526/Gloria3.jpg) |
| ![Gloria 4](https://res.cloudinary.com/ld9qxavc/image/upload/w_300/v1798143525/Gloria4.jpg) | Gloria 4 | Photographie mettant en valeur le mouvement et l’énergie naturelle. | [Ouvrir](https://res.cloudinary.com/ld9qxavc/image/upload/v1798143525/Gloria4.jpg) |
| ![Gloriq](https://res.cloudinary.com/ld9qxavc/image/upload/w_300/v1798143525/Gloriq.jpg) | Gloriq | Portrait illustrant la concentration et la créativité au quotidien. | [Ouvrir](https://res.cloudinary.com/ld9qxavc/image/upload/v1798143525/Gloriq.jpg) |
| ![Goria 2](https://res.cloudinary.com/ld9qxavc/image/upload/w_300/v1798143525/goria2.jpg) | Goria 2 | Portrait moderne mettant en valeur le sourire et l’élégance. | [Ouvrir](https://res.cloudinary.com/ld9qxavc/image/upload/v1798143525/goria2.jpg) |

## Fonctionnalités du site

Le site contient :

- une galerie responsive avec quatre photographies ;
- un titre pour chaque photographie ;
- une courte description pour chaque photographie ;
- une présentation sur ordinateur et téléphone ;
- un visualiseur permettant d’afficher une image en grand format ;
- des boutons pour ouvrir, télécharger, partager ou copier le lien d’une image.

## Structure du projet

```text
GLO CLOUDINARY/
├── index.html
├── README.md
└── assets/
    └── capture.png
```

- `index.html` contient la structure, les styles et les interactions du site.
- `README.md` documente le projet, les ressources Cloudinary et son utilisation.
- `assets/capture.png` contient une capture d’écran utilisée dans la documentation.

## Exécuter le projet localement

### Avec Python

Dans le dossier du projet, utilisez un terminal et exécutez :

```bash
python -m http.server 5500
```

Puis ouvrez :

```text
http://localhost:5500
```

### Avec VS Code

Vous pouvez également ouvrir `index.html` directement dans un navigateur ou utiliser l’extension **Live Server**.

## Sécurité

Aucun **API Secret Cloudinary** n’est placé dans le code du projet. Le site utilise uniquement les URL publiques des images.

Les photographies présentées sont utilisées dans le cadre de ce projet académique. Les liens Cloudinary sont publics afin que les visiteurs puissent afficher les images dans leur navigateur.

## Dépôt GitHub

Code source :

https://github.com/gloriamukweso/cloudinary

## Site publié

Lien GitHub Pages :

https://gloriamukweso.github.io/cloudinary/

> Si le lien ne s’affiche pas immédiatement après la modification des paramètres, attendez quelques minutes puis actualisez la page.

## Auteur

**IR Gloria Mukweso**
