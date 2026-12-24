# Galerie photographique — Cloudinary

## Présentation du projet

Je suis **IR Gloria Mukweso**. J’ai réalisé ce projet pour apprendre à utiliser **Cloudinary** afin d’héberger, gérer et afficher des images sur une page web.

J’ai créé une galerie professionnelle, responsive et facile à utiliser. Les photographies sont stockées sur Cloudinary, mais elles sont présentées ici dans une interface moderne accessible sur ordinateur, tablette et téléphone.

![Aperçu du projet](./assets/capture.png)

## Objectif du devoir

Dans ce devoir, j’ai voulu démontrer que je sais :

1. téléverser des images sur Cloudinary ;
2. obtenir les liens publics des images ;
3. intégrer ces liens dans une page HTML ;
4. présenter les images dans une galerie responsive ;
5. ajouter des boutons pour télécharger, partager ou copier les liens ;
6. expliquer clairement mon travail dans un fichier `README.md`.

## Fonctionnalités que j’ai développées

J’ai développé une page contenant les fonctionnalités suivantes :

- une galerie de quatre photographies ;
- une présentation professionnelle de mon univers photographique ;
- des images cliquables ;
- un visualiseur plein écran ;
- des boutons pour passer à l’image précédente ou suivante ;
- un bouton pour télécharger une photographie ;
- un bouton pour partager une photographie ;
- un bouton pour copier le lien original Cloudinary ;
- une mise en page adaptée aux appareils mobiles ;
- des légendes explicatives pour chaque image.

## Technologies utilisées

J’ai utilisé :

- **HTML5** pour la structure de la page ;
- **CSS3** pour la mise en page et le responsive design ;
- **JavaScript** pour le visualiseur, la copie des liens et le partage ;
- **Cloudinary** pour l’hébergement et la distribution des images.

## Images hébergées sur Cloudinary

J’ai utilisé les quatre liens publics suivants :

| Photographie | Image | Lien Cloudinary original |
|---|---|---|
| Gloria 3 | ![Gloria 3](https://res.cloudinary.com/ld9qxavc/image/upload/w_300/v1798143526/Gloria3.jpg) | [Ouvrir le lien](https://res.cloudinary.com/ld9qxavc/image/upload/v1798143526/Gloria3.jpg) |
| Gloria 4 | ![Gloria 4](https://res.cloudinary.com/ld9qxavc/image/upload/w_300/v1798143525/Gloria4.jpg) | [Ouvrir le lien](https://res.cloudinary.com/ld9qxavc/image/upload/v1798143525/Gloria4.jpg) |
| Gloriq | ![Gloriq](https://res.cloudinary.com/ld9qxavc/image/upload/w_300/v1798143525/Gloriq.jpg) | [Ouvrir le lien](https://res.cloudinary.com/ld9qxavc/image/upload/v1798143525/Gloriq.jpg) |
| Goria 2 | ![Goria 2](https://res.cloudinary.com/ld9qxavc/image/upload/w_300/v1798143525/goria2.jpg) | [Ouvrir le lien](https://res.cloudinary.com/ld9qxavc/image/upload/v1798143525/goria2.jpg) |

## Utilisation des liens

Dans ma page HTML, j’ai placé les liens Cloudinary dans les attributs `src` des balises `<img>`. J’ai aussi utilisé les liens originaux pour permettre aux visiteurs d’ouvrir une image en grand format.

Voici un exemple :

```html
<img
  src="https://res.cloudinary.com/ld9qxavc/image/upload/v1798143526/Gloria3.jpg"
  alt="IR Gloria Mukweso — Gloria 3"
>
```

## Organisation du projet

J’ai organisé mon projet de la manière suivante :

```text
GLO CLOUDINARY/
├── index.html
├── README.md
└── assets/
    └── capture.png
```

- `index.html` contient toute la galerie, les styles CSS et les fonctions JavaScript.
- `README.md` explique le devoir et présente les ressources utilisées.
- `assets/capture.png` contient la capture d’écran du projet Cloudinary.

## Résultat obtenu

J’ai obtenu une galerie moderne qui présente mes quatre photographies, explique l’objectif du travail et permet une interaction directe avec chaque image.

Le visiteur peut donc :

- consulter les photographies ;
- cliquer sur une image pour l’afficher en grand ;
- télécharger une photographie ;
- partager une photographie ;
- copier son lien Cloudinary original.

## Auteur

**IR Gloria Mukweso**

Projet réalisé avec Cloudinary pour démontrer l’hébergement, l’intégration et l’affichage d’images sur une page web.
