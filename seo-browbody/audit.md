# Phase 1 : audit de la structure DOM (lecture seule)

Site Webflow « Brow & Body » (id 66b4cdc69b47e6ed428727b0), audité le 14/12/2026 avec le connecteur Webflow. Aucune modification pendant cet audit.

Limite : les captures visuelles du canevas n'étaient pas disponibles (Designer fermé). La comparaison avant/après se fait donc sur la structure et le CSS, pas sur des images.

## Pages

| Page | id | État |
|---|---|---|
| Accueil | 66b4cdc69b47e6ed428727a8 | audité |
| Sourcils | 68946d5bd23bbd1849c583f0 | audité |
| Drainage lymphatique | 6894a9294afe5cd7da25dfed | audité |
| Rehaussement de cils | 6a55d64058b476b4c66b9ab3 | audité |
| 404 | 66b4cdc69b47e6ed428727aa | audité |
| Password (401) | 66b4cdc69b47e6ed428727a9 | audité |
| StyleGuide, Instructions | template-info/* | pages restées du template AnnaLiving, hors périmètre |

## Structure actuelle (pages de contenu)

```
body
└── div.page-wrapper            <main>   ← erreur : un 2e <main> est dedans
    ├── Navbar (composant)       <div role=banner>, fixed, caché en mobile portrait
    ├── div.navbar-2             <div>, sticky, visible uniquement en mobile portrait
    │   ├── div.flex-block       <nav>  ← ne contient que 2 boutons, pas des liens de menu
    │   └── div.container        <nav>
    ├── div.main-wrapper         <main>
    │   ├── a.logoboxmobile      logo mobile, dans le contenu principal
    │   ├── sections…
    │   └── div.right-floating-cookie  bandeau cookies, sticky
    ├── Footer (composant)       <footer>
    └── Navbar (composant)       ← sur Sourcils et Rehaussement : placé APRÈS le footer
```

## Problèmes relevés

1. **Deux `<main>` imbriqués** sur les 4 pages de contenu : `page-wrapper` est en `<main>` et contient `main-wrapper`, lui aussi en `<main>`. C'est du HTML invalide.
2. **Pas de `<header>`** : la navigation desktop (composant Navbar) et la navigation mobile (`navbar-2`) sont posées à même le wrapper.
3. **Ordre du DOM incohérent** : sur Sourcils et Rehaussement, la Navbar est le dernier élément de la page, après le footer. Cela n'est pas visible (elle est en position fixe), mais les lecteurs d'écran et les robots la lisent en dernier.
4. **`<nav>` en trop** : dans `navbar-2`, le bloc `flex-block` est en `<nav>` alors qu'il ne contient qu'un bouton de réservation et le bouton du menu.
5. **Logo mobile dans `<main>`** : `a.logoboxmobile` fait partie de l'en-tête, pas du contenu.
6. **`<section>` dans une `<section>`** (Accueil) : `Section About MOB` contient un `About Content Wrapper` lui aussi en `<section>`.
7. **Incohérences entre pages** : `Container Middle` est en `<section>` sur Sourcils et Rehaussement, en `<div>` sur Drainage. Sur la 404, `page-wrapper` et `main-wrapper` sont des `<div>` (aucun `<main>`) et la section 404 est en `<header>`. Sur la page 401, il n'y a pas de `<main>`.
8. **`navbar-2` dupliqué à la main** sur chaque page au lieu d'être un composant (un composant « Navbar2 » existe, avec 0 instance).
9. **Contenus en double** sur l'accueil : `Section About DESK` et `Section About MOB` répètent le même contenu (un bloc par taille d'écran). C'est hors périmètre structurel ; à signaler pour le SEO.
10. **Titres** : sur l'accueil, un `<h5>` (« Bienvenu(e) à Brow & Body Lyon ») est placé avant le `<h1>`. Le corriger reviendrait à changer le contenu ou le style : on le signale sans le modifier.
11. **Pages du template** (StyleGuide, Instructions) publiées avec des titres « AnnaLiving » : à passer en brouillon ou à supprimer (hors périmètre).

## Dépendances et risques identifiés

- `navbar-2` est en **position sticky** en mobile portrait. Un `<header>` classique autour de lui limiterait l'effet sticky à la hauteur du header et **casserait** le menu mobile. Solution retenue : un `<header>` en `display: contents`. La boîte du header disparaît du rendu (le sticky continue de fonctionner par rapport à page-wrapper) mais l'élément reste dans le DOM et l'arbre d'accessibilité.
- Le bandeau cookies est sticky à l'intérieur de `main-wrapper`. Le sortir de `<main>` changerait sa zone de collage (il resterait aussi collé sur le footer). Décision : **on ne le déplace pas**.
- Aucun style ne cible les balises (`header`, `main`, `section`) : changer une balise ne change pas le rendu. Vérifié avec la recherche de styles.
- Les interactions et les attributs (`fs-scrolldisable-element`, les id) suivent les éléments déplacés : déplacer un élément conserve ses id, ses classes et ses liaisons.

## Plan de refactorisation (structure cible)

```
body
└── div.page-wrapper                    <div>
    ├── header.header-wrapper           <header>, display: contents (nouvelle classe, seul ajout de style)
    │   ├── Navbar (composant)          <nav> intérieur conservé, aria-label « Navigation principale »
    │   ├── div.navbar-2                flex-block → <div> ; container <nav aria-label="Navigation mobile">
    │   └── a.logoboxmobile
    ├── main.main-wrapper               <main>
    │   └── sections…                   (+ bandeau cookies laissé en place)
    └── Footer (composant)              <footer>
```

| Étape | Ce qui change | Pages touchées |
|---|---|---|
| A. Global | Création de la classe `Header Wrapper` (display: contents). Composant Navbar : `aria-label` sur son `<nav>` | toutes (composant) |
| B. Accueil | page-wrapper → div ; header créé, Navbar + navbar-2 + logo mobile déplacés dedans ; flex-block → div ; nav mobile nommée ; inner section About MOB → div | Accueil |
| C. Sourcils, Rehaussement | idem B ; la Navbar placée après le footer remonte dans le header | 2 pages |
| D. Drainage | idem B ; Container Middle → section (alignement avec les autres pages) | 1 page |
| E. 404 | header créé avec la Navbar ; main-wrapper → main ; Section 404 : header → section | 404 |
| F. 401 | header créé avec la Navbar ; Utility Page Wrap → main | 401 |

**Ce qui ne change pas :** aucune classe existante, aucune valeur CSS, aucun texte, aucune image, aucune interaction, aucun lien, aucun composant de contenu. Le bandeau cookies reste en place. Les pages du template ne sont pas touchées. Rien n'est publié.

**Vérification :** après chaque page, relecture de l'arbre (1 seul `<main>`, header et footer hors de `<main>`, aucun élément perdu : même nombre d'enfants dans `main-wrapper` hors logo). Vérification des styles et de leurs points de rupture (le rendu ne dépend pas des balises). Contrôle des liens de la navigation. Le rendu visuel pixel par pixel n'a pas pu être comparé : il reste à contrôler dans l'aperçu Webflow avant publication.
