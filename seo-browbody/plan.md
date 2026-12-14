# Plan : refonte sémantique de browbodylyon.fr (Webflow)

Statut : brouillon, à valider. Le contenu exact des 3 prompts n'est pas encore lu : les lots 2 à 4 seront ajustés dès qu'ils seront dans `prompts.md`.

## Répartition des rôles

| Rôle | Modèle | Ce qu'il fait |
|---|---|---|
| Conseiller / architecte | Opus | Audit, plan, rédaction des consignes de chaque lot, revue après chaque lot, contrôle final |
| Exécutant | Sonnet (sous-agents) | Applique un lot à la fois dans Webflow via le connecteur Webflow, puis rend un rapport |

Les lots passent l'un après l'autre (jamais en parallèle) : ils modifient tous le même projet Webflow. Après chaque lot, Opus relit et vous montre le résultat avant le lot suivant.

## Étapes

| # | Étape | Qui | Résultat attendu | Critère de vérification |
|---|---|---|---|---|
| 0 | Préparation | Vous + Opus | Les 3 prompts copiés mot pour mot dans `prompts.md` ; accès au site ; sauvegarde Webflow | `prompts.md` rempli ; le site apparaît dans le connecteur Webflow ; point de sauvegarde créé |
| 1 | Audit (lecture seule) | Opus | `audit.md` : pour chaque page et modèle CMS, arbre DOM, landmarks, titres h1-h6, alt, métas, données structurées | Toutes les pages du sitemap présentes dans l'audit |
| 2 | Lot A, prompt 1 : structure DOM | Sonnet | Chaque page : `body > wrapper > header + main + footer`, header et footer en composants partagés | Par page : 1 seul `header`, 1 seul `main`, 1 seul `footer`, aucun imbriqué dans un autre |
| 3 | Lot B, prompt 2 : balises sémantiques | Sonnet | `nav`, `section`, `article`, `aside`, `figure`, `address`, listes et titres corrigés | 1 seul `h1` par page, aucun saut de niveau, chaque `nav` nommée |
| 4 | Lot C, prompt 3 : SEO et lecture IA | Sonnet | Titres et descriptions, Open Graph, alt, JSON-LD (salon de beauté local, prestations, FAQ), robots et sitemap | JSON-LD valide ; métas uniques par page ; alt sur toutes les images de contenu |
| 5 | Contrôle final | Opus, contexte neuf | Ré-audit comparé à `audit.md`, rapport avant/après | Tous les critères des lots 2 à 4 cochés ; rendu visuel inchangé |
| 6 | Publication | Vous | Publication sur le domaine webflow.io, puis sur browbodylyon.fr | Seulement après votre accord explicite |

## Hypothèses

- Les modifications passent par le connecteur Webflow (Designer ouvert avec l'app de liaison MCP pour changer les balises des éléments).
- Le design ne doit pas bouger : on change les balises, pas les classes ni le style.
- Les 3 prompts couvrent bien DOM, sémantique, puis SEO/IA (déduit de votre message, à confirmer à la lecture).

## Contraintes et pièges connus

- Webflow limite les balises possibles d'un Div Block (header, footer, nav, main, section, article, aside, address, figure) : certains cas demanderont de restructurer.
- Modifier un composant partagé (navbar, footer) change toutes les pages : à faire une seule fois, au bon endroit.
- Les pages modèles CMS (articles, prestations) sont traitées comme des pages à part entière.
- Les interactions Webflow ciblent des classes : changer une balise ne doit pas les casser, mais on le vérifie au lot 5.
- Publier est visible de tous : aucune publication sans votre accord.
- Depuis cette session cloud, chatgpt.com et browbodylyon.fr sont bloqués par le réseau.
