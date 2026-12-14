# Plan : cartes sticky et animation du haut de page (modèle Annaliving)

## Constat (mesuré le 14/12/2026 au scroll, 1440×900 et 390×844)

Ton site est construit sur le modèle **Annaliving** : mêmes classes, mêmes interactions d'origine. Les écarts viennent de modifications faites après coup.

### Cartes
| | Modèle | Ton site aujourd'hui |
|---|---|---|
| Structure | 5 cartes `showcase-card` directement dans la grille, toutes en sticky | Cartes placées dans 5 « slots » de hauteur nulle (ajoutés lors de la correction de la carte 5) |
| Décalage en haut (ordinateur) | 5 / 5,5 / 6 / 6,5 / 6 rem | Identique via les slots |
| Espace de scroll entre 2 cartes | 25vh sous chaque carte, soit environ 885 px par carte | Environ 880 à 900 px (proche) |
| Fin de la pile | Les 5 cartes **se superposent exactement**, puis partent ensemble en un seul bloc | Les cartes partent ensemble mais **gardent l'escalier** de 8 px |
| Mobile (≤767 px) | Décalages de 8,5 à 10,5 rem, 10vh entre les cartes, environ 780 px par carte | Décalages de 0,5 à 2,5 rem, environ 1 200 px par carte (marges de 14 rem et plus) |

### Haut de page (hero)
| | Modèle | Ton site aujourd'hui |
|---|---|---|
| Moteur | Interactions Webflow classiques liées au scroll, attachées à 2 déclencheurs invisibles (`hero-ix-trigger`, `hero-ix-trigger-two`) | Les 2 déclencheurs ont été **supprimés**, donc les animations d'origine ne tournent plus. Elles ont été remplacées par 2 essais (« Hero images entrance (load) » et « Hero images parallax (scroll) ») et par des positions forcées en CSS (translateY 52/20/80vh, top −52vh, rotations fixes) |
| Effet | Pendant les 600 premiers px de scroll, les 3 colonnes d'images montent à des vitesses différentes (col. 1 : −52 → −80 %, col. 2 : −25 → −70 %, col. 3 : −75 → −100 %). Leur inclinaison s'inverse (−4° → +4°, etc.), avec un lissage. Les étiquettes suivent la souris. | Les images montent peu (−28 % max) et la grande image centrale recouvre le titre |
| Taille des colonnes | 21 % / 16 % / 21 % (25 / 18 % à partir de 1 440 px) | 28 % / 32 % / 20 % |
| Mobile | Images du hero masquées, pas d'animation | Identique |

Captures avant/après : `hero-reference-vs-actuel-ref.png` (modèle) et `hero-reference-vs-actuel-bb.png` (ton site), chacune à 0, 250, 500 et 800 px de scroll.

## Hypothèses et contraintes
- On reprend le **comportement** du modèle, pas ses images ni ses textes : tes photos, tes couleurs et tes textes restent.
- L'API Webflow ne recrée pas les anciennes interactions classiques sur de nouveaux éléments. Le hero sera donc refait avec les **nouvelles interactions Webflow** (moteur GSAP, déjà chargé sur ton site), avec les mêmes valeurs que le modèle.
- Les nouvelles interactions sont visibles et modifiables dans le Designer (panneau Interactions).
- Tout est d'abord testé sur `browbodylyon.webflow.io`, puis publié sur le vrai site.
- Les 2 essais précédents du hero sont supprimés pour éviter que deux animations se battent.

## Étapes

1. **Cartes : retour à la structure du modèle**
   - Sortir les 5 cartes des slots et les remettre directement dans la grille, puis supprimer les slots.
   - Carte 5 : classe `card-five` en sticky (top 6 rem) au lieu de `card-five-sticky`.
   - Marges : 25vh sous chaque carte sur ordinateur, 10vh sur mobile. Retirer les 14 rem et les variantes 1440/1920.
   - *Résultat attendu* : la pile se forme comme sur le modèle, et à la fin les 5 cartes se superposent puis partent en un seul bloc.
   - *Vérification* : relevé des positions toutes les 300 px, comparé au tableau du modèle (écart ≤ 20 px), sur ordinateur et sur mobile.
2. **Hero : nettoyage**
   - Supprimer les 2 interactions d'essai.
   - Remettre les styles d'origine des colonnes : supprimer translateY, top et rotations forcées ; largeurs 21/16/21 %.
   - *Vérification* : à 0 px de scroll, plus aucun décalage forcé.
3. **Hero : animation du modèle**
   - Recréer les 2 déclencheurs invisibles.
   - Créer une interaction de scroll qui reproduit « arrivée + départ » avec les mêmes pourcentages, rotations et lissage, uniquement sur ordinateur et tablette (comme le modèle).
   - *Vérification* : courbe des positions des 3 colonnes de 0 à 900 px de scroll, comparée au modèle (même départ et même fin, écart ≤ 5 %) ; captures côte à côte ; aucune erreur JS.
4. **Recette sur l'adresse de test (staging)**, aux tailles 1440, 1024, 390 et 375, puis **publication** sur le vrai site et vérification en ligne.
5. **Rapport** dans `rapport-final.md`, commit et push.

## Points à trancher avant de lancer
- **A. Décalages des cartes sur mobile** : les valeurs du modèle (8,5 à 10,5 rem) laissent une bande crème de 136 px au-dessus des cartes quand ton menu se cache au scroll. Je recommande de garder tes petits décalages (0,5 à 2,5 rem) et de reprendre tout le reste du modèle.
- **B. Taille des images du hero** : celles du modèle (21 / 16 / 21 %) sont plus petites que les tiennes ; la grande photo des pinceaux passerait de 32 % à 16 %. Je recommande de reprendre les tailles du modèle, sinon la photo centrale continue de recouvrir le titre.
