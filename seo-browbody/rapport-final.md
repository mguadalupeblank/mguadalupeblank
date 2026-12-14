# Rapport final : contrôle qualité après refactorisation (prompt 3)

Site Webflow « Brow & Body », 14/12/2026. Modifications faites par un agent Sonnet, puis contrôle indépendant par Opus (relecture de chaque page avec le connecteur Webflow). **Rien n'a été publié.**

## 1. État général
Refactorisation structurelle terminée sur les 6 pages du périmètre. Une erreur trouvée pendant le contrôle a été corrigée (point 7). Le rendu visuel n'a pas pu être comparé en images (point 9).

## 2. Pages refactorisées
Accueil, Sourcils, Rehaussement de cils, Drainage lymphatique, 404, Password (401). Les pages du template (StyleGuide, Instructions) n'ont pas été touchées.

## 3. Améliorations structurelles
- Un seul `<main>` par page. Avant : deux `<main>` imbriqués sur les 4 pages de contenu, aucun sur la 404 et la 401.
- Un `<header>` sur chaque page, regroupant navigation desktop, navigation mobile et logo mobile. Il est placé hors de `<main>`.
- La Navbar n'est plus placée après le footer sur Sourcils et Rehaussement.
- Le `<nav>` superflu (bloc des boutons du menu mobile) est passé en `<div>`.
- Les deux `<nav>` ont un nom : « Navigation principale », « Navigation mobile ».
- Plus de section dans une section : About MOB (accueil), Container Middle (Sourcils, Rehaussement, Drainage).
- 404 : la section 404 n'est plus un `<header>`, c'est une `<section>` dans `<main>`.

Structure obtenue sur les pages de contenu :
```
body > div.page-wrapper
         ├── header.header-wrapper > Navbar (nav) + navbar-2 (nav) + logo mobile
         ├── main.main-wrapper > sections + bandeau cookies
         └── footer (composant)
```

## 4. Composants modifiés
- Navbar : ajout de l'attribut `aria-label="Navigation principale"` sur son `<nav>`. Rien d'autre.
- Footer : non modifié (déjà en `<footer>`).

## 5. Wrappers ajoutés ou retirés
- Ajouté : 1 `<header>` par page (6 au total), classe « Header Wrapper ».
- Retiré : aucun élément supprimé.

## 6. Classes
- Une nouvelle classe, `Header Wrapper` (`display: contents`). Elle sert à ne pas casser l'effet sticky du menu mobile : la boîte du header disparaît du rendu, mais la balise reste dans le HTML.
- Aucune classe existante renommée ni modifiée.

## 7. Régressions trouvées et corrigées
- Container Middle passé en `<section>` alors qu'il contient déjà la « Section Figures » : cela créait une section dans une section. Cette erreur venait de mon plan initial. Corrigé : `<div>` sur les 3 pages, vérifié par relecture.

## 8. Problèmes fonctionnels restants (non traités, hors périmètre)
- Le bandeau cookies reste dans `<main>`. Le déplacer changerait sa zone de collage (sticky).
- `navbar-2` est encore dupliqué à la main sur chaque page au lieu d'être un composant.
- Accueil : un `<h5>` « Bienvenu(e) à Brow & Body Lyon » est placé avant le `<h1>`.
- Accueil : le contenu « About » est en double, un bloc pour desktop et un pour mobile.
- La 404 n'a pas de menu mobile (la Navbar y est masquée en mobile portrait).
- Les pages StyleGuide et Instructions du template sont publiées avec des titres « AnnaLiving ».
- Le wrapper de la navbar Webflow ajoute sans doute un `role="banner"` dans le `<header>` (à vérifier dans le code publié).

## 9. Ce qui n'a pas pu être vérifié
- **Rendu visuel** : pas de capture (Designer fermé), donc aucune comparaison pixel par pixel. Le raisonnement : aucun style ne cible les balises et aucune valeur CSS n'a changé ; seuls les éléments déplacés dans le header peuvent bouger.
- Interactions, animations, menu mobile, survols et formulaire : non testés en conditions réelles.

## 10. Contrôles manuels avant publication
1. Ouvrir chaque page dans l'aperçu Webflow sur desktop, tablette, mobile paysage et mobile portrait.
2. **Mobile portrait** : le menu mobile (navbar-2) reste collé en haut pendant le défilement ; le logo mobile garde le même espacement sous le menu.
3. Ouvrir et fermer les deux menus (desktop/tablette et mobile), et tester tous les liens.
4. Vérifier que le bandeau cookies s'affiche comme avant.
5. Après publication, vérifier le code source : un seul `<main>`, un `<header>`, un `<footer>`.

## Ajustements demandés après le rapport (hero de l'accueil)
- Photo du milieu descendue pour ne plus chevaucher le H1 : marge haute de `.hero-image-col.col-two` passée de 9rem à 15rem (desktop) et de 80px à 140px (grand écran).
- Les 3 photos du hero passent de « lazy » à « eager » : elles sont visibles dès l'ouverture et étaient chargées en retard.
- `will-change: transform` ajouté sur `.hero-image-col`, pour que le navigateur prépare le déplacement des colonnes.
- Non modifiable depuis le connecteur : l'animation au défilement du hero (ancienne animation Webflow liée à « Hero IX Trigger »). Pour la rendre plus douce, il faut ouvrir le Designer.

## Correction des cartes empilées (Section Showcase, accueil)
- Cause : les cartes 1 à 4 sont en `position: sticky` (top 5 / 5.5 / 6 / 6.5rem). La carte 5 (« Découvrez toutes les prestations sur Planity ») était en `position: relative`. Elle passait donc par-dessus la carte 4 puis repartait vers le haut, et la carte 4, toujours collée, réapparaissait derrière elle.
- Correction : la carte 5 est maintenant collante comme les autres (top 7rem, dans la suite 5 / 5.5 / 6 / 6.5).
- Le nom de l'ancienne classe « Card  Five » contient un double espace qui la rend impossible à modifier par l'API. Elle a été remplacée sur l'élément par « Card Five Sticky », qui reprend toutes les valeurs (couleur, marges, z-index, réglages tablette, mobile, xl et xxl) sauf la position. L'ancienne classe n'est plus utilisée et peut être supprimée dans le Designer.

### Correctif 2 : la vraie cause et la solution retenue
- Résultat du premier essai : rendre la carte 5 collante ne suffisait pas. La cliente a constaté aucun changement, et une simulation Chromium l'a confirmé (comportement identique avant et après).
- Cause réelle : un élément sticky ne peut pas sortir de son conteneur. La carte 5 était le dernier enfant de la grille « Showcase Component » et sa marge basse occupait tout l'espace restant. Elle n'avait donc aucune place pour se coller : elle remontait et poussait la carte 4 (Drainage) hors de l'écran.
- Solution : ajout d'un élément vide, la div « Showcase Spacer » (height 50vh, pointer-events none, aria-hidden="true"), en dernier enfant de la grille, juste après la carte 5. Elle donne à la carte 5 l'espace pour se coller par-dessus la carte 4, comme les cartes 1 à 3, avant que la pile entière remonte.
- Simulation Chromium, avec des hauteurs réalistes :
  - sans espaceur, la carte 4 commence à être poussée alors que la carte 5 est encore à 216 px sous sa position ;
  - avec l'espaceur de 50vh, la carte 5 se colle à 112 px par-dessus la carte 4, et les deux cartes ne remontent ensemble qu'environ 340 px de défilement plus tard.
- Écarté : un padding-bottom sur la grille, sans effet d'après le test.
- À vérifier : l'aperçu Webflow sur desktop, tablette et mobile. Si le blanc sous la dernière carte paraît trop long, la hauteur de « Showcase Spacer » peut être réduite à 40vh.

## Animation du hero : saccades au scroll (accueil, Sourcils, Drainage, Rehaussement)

### Analyse
- Les images ne sont pas en cause. Elles pèsent entre 13 et 67 Ko, au format AVIF ou WebP.
- Cause 1, le halo « Hero Elipse » : `filter: blur(7rem)` sur un bloc de 25rem, placé dans un conteneur sticky. Le navigateur recalcule ce flou de 112 px à chaque image du défilement.
- Cause 2, deux animations IX2 enchaînées sur deux déclencheurs (« Hero IX Trigger » et « Hero IX Trigger Two »). J'ai lu le JS publié pour le vérifier. Ce sont :
  - « Hero Images Arrival », lissage 90 ;
  - « Hero Images Departure », lissage 50.
- Les deux animations sont incohérentes à leur jonction. Arrival termine la colonne 2 à -20 % et la colonne 3 à -80 %, alors que Departure les reprend à -25 % et -75 %. Cela provoque un saut de 5 % au démarrage.
- Departure déplace les images de 25 à 50 % de 100vh sur environ 130 px de défilement seulement, avec des easings « ease » et deux lissages différents. C'est ce qui donne la saccade, puis l'arrêt au milieu.

### Correction
1. « Hero Elipse » : le flou est remplacé par un `radial-gradient` équivalent (55rem, aucun filtre). Le rendu est identique à 1 à 3 niveaux près sur 255, mesuré dans Chromium.
2. Les positions de repos sont passées en CSS :
   - colonnes `.hero-image-col` : `position: relative`, `top` -52vh, -20vh et -80vh ;
   - inclinaisons `.hero-image-wrapper` : `transform: rotate(-4deg)`, `rotate(-4deg)` et `rotate(4deg)` ;
   - `will-change: transform` ajouté sur les wrappers.
3. Nouvelle interaction IX3 (GSAP ScrollTrigger) « Hero images parallax (scroll) », de portée site :
   - déclencheur : la classe Hero Component, de `top top` à `bottom top`, scrub 0.6, mouvement linéaire ;
   - colonnes : yPercent 0 → -28, -50 et -20, ce qui ramène aux mêmes positions finales que l'original (-80, -70 et -100) ;
   - inclinaisons : -4° → 4°, -4° → 4° et 4° → -4° ;
   - désactivée sur mobile (small et tiny, où les images sont masquées) et pour `prefers-reduced-motion`.
4. Les déclencheurs IX2 (« Hero IX Trigger » et « Hero IX Trigger Two ») sont supprimés sur les 4 pages, 9 éléments au total. L'ancienne animation ne se lance donc plus.
- Conservé : l'animation IX2 des tags au survol de la souris (BROW / BODY / CILS).
- Retiré volontairement : l'« arrivée » lente des images au chargement (lissage 90). Les images s'affichent directement à leur place.

### Vérification
- Prototype Chromium avec GSAP 3, à la même structure et aux mêmes valeurs. Les positions sont identiques avant et après le démarrage du JS, donc aucun saut.
- Pendant le scroll, la progression est linéaire : au plus 1,85 % par pas de 50 px. Les valeurs finales sont exactes.
- Interaction relue dans Webflow. Plus aucun déclencheur IX2 sur les 4 pages.
- Non publié : à vérifier dans l'aperçu Webflow, puis après publication.

### Remarque
Six interactions IX3 anciennes n'ont aucune action et quatre d'entre elles ont `showMarkers: true` (« Scroll interaction », « Scroll interaction 2 », « Scroll interaction navbar desktop », « Hover interaction », « Page load interaction », « Page load interaction 2 »). Elles peuvent être supprimées dans le Designer si elles ne servent à rien.

### Retour client : l'entrée a été retirée et le scroll démarre trop tard. Corrigé.
- Entrée au chargement remise en place avec l'interaction IX3 « Hero images entrance (load) ».
  - Les images partent du bas avec les inclinaisons de départ de l'original (4°, 6° et -4°). Elles montent et se redressent en 1,4 s (power3.out), en léger décalé : colonne 3, puis colonne 1, puis colonne 2.
  - L'état de départ est posé en CSS, donc pas de flash avant le JS :
    - `.hero-image-col-wrapper` : translateY 52vh, 20vh et 80vh ;
    - `.hero-image-col` : rotate 8°, 10° et -8°, avec un transform-origin au niveau de l'image.
  - L'entrée anime des éléments différents de ceux du scroll (wrappers extérieurs et rotation des colonnes), donc aucun conflit entre les deux animations.
  - Mobile et `prefers-reduced-motion` : l'entrée saute directement à la fin.
- Scroll : la plage passe de `top top` → `bottom top` (1 350 px) à `top top` → `bottom bottom` (450 px, la phase où le hero reste collé, même fin que l'original), avec scrub 0.4. Les images montent donc dès le premier scroll et passent devant le H1.
- Hero mesuré sur le site publié : top 0, hauteur 1 350 px à 1440×900.
- Vérification dans le prototype Chromium, mêmes valeurs :
  - premier affichage : images en bas, inclinées ;
  - à 2 s : positions exactes de repos (238 / 584 / 41 px), inclinaisons -4° / -4° / 4° ;
  - à 20 px de scroll : les images ont déjà monté de 7 à 19 px ;
  - scroll pendant l'entrée : état final identique, aucun conflit.

---

## Cartes empilées — la carte 5 pousse tout le bloc (demande client)

**Demande :** quand la carte 5 monte, elle doit ramasser les 4 cartes déjà rangées et pousser le bloc entier vers le haut, d'un seul coup, sans qu'aucune carte ne parte avant les autres.

**Cause :** chaque carte était sticky avec sa propre hauteur et sa propre marge. Une carte sticky se libère quand le bas de la grille atteint la fin de sa propre boîte de marge. Comme les cartes n'ont pas la même hauteur, elles se libéraient à des moments différents.

**Solution éprouvée : des supports sticky de hauteur 0.**
- Chaque carte est placée dans un support (`Showcase Slot` + `Slot One…Five`) en `position: sticky` avec `height: 0`.
- La carte déborde de son support : sa hauteur n'entre plus dans le calcul du sticky.
- Le moment de libération ne dépend plus que de `top` + `margin-bottom` du support. Ces valeurs sont réglées pour que les 4 supports se libèrent exactement quand la carte 5 atteint sa place.
- Formule : `margin-bottom_i = S + (top_5 − top_i)`, avec S = hauteur réservée à la carte 5.
- Le support 5 est en `position: relative` (non sticky) : c'est lui qui monte et entraîne le bloc.
- L'ancien `Showcase Spacer` est supprimé : les marges des supports le remplacent.

| Breakpoint | top 1→4 | margin-bottom Slot 1→5 |
|---|---|---|
| base (992+) | 5 / 5.5 / 6 / 6.5rem | 46 / 45.5 / 45 / 44.5 / 44rem |
| xl (1440+) | idem | 56 / 55.5 / 55 / 54.5 / 54rem |
| small (≤767) | 8.5 / 9 / 9.5 / 10rem | 60 / 59.5 / 59 / 58.5 / 58rem |
| tiny (≤479) | .5 / 1 / 1.5 / 2rem | 74 / 73.5 / 73 / 72.5 / 72rem |

**Vérification (simulation Playwright sur le site en ligne, 1920 / 1440 / 991 / 767 / 390 / 320 px) :**
- Au dernier pas empilé, la carte 5 est exactement à sa place : 112 px (desktop), 168 px (small), 40 px (tiny).
- Après libération, les 5 cartes se déplacent avec des écarts identiques à chaque pas (−4, −8, −12 px…). Le bloc monte donc d'un seul tenant.
- La hauteur des cartes est inchangée et la carte 5 ne chevauche plus la section suivante.
- Structure Webflow vérifiée : 5 supports contenant chacun sa carte, sans espaceur.

**À savoir :**
- Si le contenu de la carte 5 grandit beaucoup, augmentez les `margin-bottom` des Slots.
- Classes désormais inutilisées, supprimables via « Clean up » : `Card  Five`, `Showcase Spacer`.
- Rien n'a été publié.

---

## Mobile : bande gris foncé en haut de l'écran (iPhone)

- **Cause :** sous 480 px, la barre de menu mobile (`Navbar 2`, pilule foncée) est en `sticky` collée à `top: 0`. Safari sur iOS 26 colore la zone de la barre d'état avec le fond d'un élément fixe ou sticky qui touche le haut de l'écran. D'où la bande gris foncé au lieu du crème.
- **Correction (classe `Navbar 2`, breakpoint tiny, donc toutes les pages) :** `margin-top: 0.75rem` et `top: 0.75rem`. La pilule flotte à 12 px du bord, ne touche plus le haut, et Safari reprend le fond crème de la page.
- **À vérifier après publication :** sur iPhone, rechargez la page.

---

## Audit SEO des points restants (partie 8), vérifié sur le site en ligne

Contrôle du code publié des 4 pages indexées (sitemap : accueil, sourcils, drainage-lymphatique, rehaussement-de-cils), de la 404 et de la 401. Classement par impact SEO.

### Critique
1. **Rehaussement de cils : le canonical pointe vers `/sourcils`.**
   - Effet : Google considère la page comme un doublon de Sourcils et risque de ne pas l'indexer.
   - Solution : Page settings, puis effacer ou corriger le champ Canonical URL (`https://www.browbodylyon.fr/rehaussement-de-cils`). Vérifier aussi le code personnalisé du `<head>`, la page ayant été dupliquée depuis Sourcils.
2. **Rehaussement de cils : la meta description est celle de Sourcils** (brow lift, coloration de sourcils).
   - Solution : la réécrire, par exemple : « Rehaussement de cils à Lyon 8ᵉ chez Brow & Body : cils recourbés dès la racine et teintés pour un regard ouvert pendant 6 à 8 semaines, sans mascara. » La durée est à adapter.

### Important
3. **Données structurées : le prestataire pointe vers un autre domaine.** `provider.url = https://browandbody.fr/` sur Sourcils, Drainage et Rehaussement.
   - Solution : remplacer par `https://www.browbodylyon.fr/`.
4. **Accueil : deux blocs `BeautySalon` concurrents.**
   - Le premier a `url: "/"`, une URL relative non valide.
   - Le second pointe vers `logo.png`, qui renvoie une erreur 404.
   - Solution : fusionner en un seul bloc avec l'URL absolue, l'adresse, les horaires, le téléphone, `sameAs` et l'image (une image du CDN Webflow qui existe), puis tester avec l'outil Rich Results de Google.
5. **Titles trop courts** : « Sourcils », « Drainage Lymphatique », « Rehaussement de cils ». Il n'y a ni ville ni marque, alors que c'est le premier signal pour le SEO local. Propositions :
   - « Épilation & brow lift des sourcils à Lyon 8 | Brow & Body »
   - « Drainage lymphatique Renata França à Lyon 8 | Brow & Body »
   - « Rehaussement de cils à Lyon 8 | Brow & Body »
   - Les Open Graph titles reprennent ces titles, donc ils sont à corriger aussi.
6. **H1 de la page Rehaussement : « Cils » seul.**
   - Solution : « Rehaussement de cils », par exemple « Cils » sur la 1re ligne et « Rehaussement » en italique, pour garder le style.
7. **Accueil : `<h5>` « Bienvenu(e) à Brow & Body Lyon » placé avant le `<h1>`.** La hiérarchie des titres est cassée.
   - Solution : passer la balise en `<p>` en gardant la classe, donc sans changement visuel.
   - Corriger aussi la faute : « Bienvenue ».
8. **Accueil : 10 images sans texte alternatif**, sur les photos de l'espace et les visuels mobiles des prestations.
   - Solution : alt descriptif sur les photos utiles, par exemple « Espace soin Brow & Body à Lyon 8 ».
   - Mettre « décorative » sur les images purement visuelles.

### Mineur
9. **Accueil : contenu en double desktop/mobile** (blocs `*-mob` masqués selon l'écran). Google lit les deux versions. La duplication n'est pas pénalisée, mais elle dilue les textes et alourdit la page. Le menu mobile `navbar-2` est aussi recopié à la main sur chaque page.
   - Solution : à terme, un seul bloc responsive par section, et `navbar-2` transformé en composant.
10. **Bandeau cookies dans `<main>`, avec un `<h3>` « Choisissez vos Cookies » sur chaque page.** Un titre parasite s'ajoute dans le contenu principal.
    - Solution : passer ce `<h3>` en `<p>` ou en `<div>` avec la même classe.
11. **Deux `role="banner"` dans le `<header>`**, ajoutés automatiquement par les Navbar Webflow. C'est un sujet d'accessibilité, pas de SEO.
    - Solution : sur chaque Navbar, attribut personnalisé `role` = `none`.
12. **Pages 404 et 401 avec un title « AnnaLiving - Webflow HTML website template ».** Elles ne sont pas indexées (le statut 404/401 est correct), mais l'onglet affiche le nom du template.
    - Solution : « Page introuvable | Brow & Body » et « Page protégée | Brow & Body ».
    - Corriger aussi « Page non trouvé » en « Page non trouvée ».
13. **404 sans menu mobile.** C'est de l'UX, pas du SEO.
    - Solution : afficher la navbar mobile sur la 404.

### Déjà correct
- Un seul `<main>`, `<header>` et `<footer>` par page.
- `lang="fr-FR"`.
- robots.txt ouvert et sitemap valide.
- Canonicals corrects sur l'accueil, Sourcils et Drainage.
- Meta descriptions uniques sur l'accueil, Sourcils et Drainage.

### Corrections appliquées et publiées (14/12/2026)
Vérifié sur le site en ligne après publication.

| # | Point | Statut |
|---|---|---|
| 1 | Canonical de Rehaussement vers `/sourcils` | **Non corrigé.** Ce champ n'est pas modifiable par l'API Webflow : à faire à la main (voir ci-dessous) |
| 2 | Meta description de Rehaussement | Corrigé : texte propre au rehaussement de cils |
| 3 | `provider.url` vers `browandbody.fr` (3 pages) | Corrigé : `https://www.browbodylyon.fr/` |
| 4 | Deux `BeautySalon` sur l'accueil | Corrigé : un seul bloc fusionné. URL absolue, téléphone, adresse complète, coordonnées GPS, horaires, Instagram et avis. Suppression du bloc en double (code personnalisé du footer de la page) et de l'image `logo.png` en 404. JSON valide |
| 5 | Titles trop courts | Corrigé. Sourcils : « Épilation & brow lift des sourcils à Lyon 8 \| Brow & Body ». Drainage : « Drainage lymphatique Renata França à Lyon 8 \| Brow & Body ». Rehaussement : « Rehaussement de cils à Lyon 8 \| Brow & Body ». Les Open Graph suivent automatiquement |
| 6 | H1 « Cils » | **Laissé tel quel.** Testé avec « Rehaussement de cils » : le titre débordait de l'écran sur mobile et répétait le sous-titre H2 « Rehaussement de cils et coloration » placé juste dessous. Retour à « Cils », même logique que Sourcils et Drainage. Le mot-clé reste porté par le title et le H2 |
| 7 | `<h5>` avant le `<h1>` sur l'accueil | **Reporté.** Webflow ne permet pas de passer un titre en paragraphe sans recréer l'élément, ce qui casserait son animation d'apparition. À traiter avec le chantier hero. Impact SEO faible. « Bienvenu(e) » est une écriture inclusive volontaire, ce n'est pas une faute |
| 8 | Images sans alt sur l'accueil | Corrigé : 3 photos de l'espace avec un alt descriptif (cabine de soin, poste de travail, teintures RefectoCil). 4 images de banque d'images (intérieurs, portrait, illustration) marquées décoratives (`alt=""`). Plus aucune image sans attribut alt |

**À faire à la main (point 1, critique) :**
1. Webflow, onglet Pages, puis l'engrenage de « Rehaussement de cils ».
2. Section SEO Settings, champ **Canonical URL** : remplacer `https://www.browbodylyon.fr/sourcils` par `https://www.browbodylyon.fr/rehaussement-de-cils`, ou vider le champ si le canonical global du site est actif.
3. Save, puis Publish.
4. Ensuite, dans Google Search Console : Inspection d'URL sur `/rehaussement-de-cils`, puis Demander l'indexation.

---

## Menu mobile (`navbar-2`) transformé en composant : test sur l'adresse de test, pas encore en production

**Fait dans Webflow :**
- Nouveau composant **« Navbar Mobile »**, créé à partir du menu de l'accueil (la version à jour, avec `aria-label="Navigation mobile"`). Il est placé sur l'accueil, Sourcils, Drainage et Rehaussement, à la même place qu'avant, dans le `<header>`.
- Les anciennes copies manuelles sont **masquées, pas supprimées** (Sourcils, Drainage, Rehaussement), pour pouvoir revenir en arrière.
- **Bug corrigé au passage :** sur Sourcils, Drainage et Rehaussement, les liens « L'espace » et « Localisation » pointaient vers `#` (nulle part). Ils pointent maintenant vers `/#espace` et `/#localisation`. Ces deux liens restent masqués en mobile portrait par le style existant, comme avant.
- **Comportement « se cache en descendant, réapparaît en remontant » :** il venait d'une animation Webflow liée à chaque copie, et il manquait sur Rehaussement. Il est maintenant géré par un petit script dans le code personnalisé du site (footer), identique sur toutes les pages. Le menu reste visible quand il est ouvert et en haut de page.
- L'ancien composant « Navbar2 » (vieille version, aucune instance) n'a pas été touché.

**Tests (Playwright, 390×844, mobile ; avant = site public, après = adresse de test `browbodylyon.webflow.io`) :**

| Test | Avant | Après |
|---|---|---|
| Un seul menu mobile visible, dans `<header>` | OK | OK, sur les 4 pages |
| Position en haut (12 px du bord) | OK | OK |
| Caché en descendant, visible en remontant | Accueil, Sourcils, Drainage (pas Rehaussement) | Les 4 pages |
| Ouverture par le burger, fermeture par X | OK | OK |
| Rendu fermé et ouvert | — | Identique (capture `navbar-mobile-avant-apres.png`) |
| Liens « L'espace » / « Localisation » sur les sous-pages | `#` (cassés) | `/#espace`, `/#localisation` |
| Erreurs JavaScript | 0 | 0 |

**Retour en arrière, si besoin :** supprimer l'instance « Navbar Mobile » des 3 sous-pages, réafficher l'ancienne copie (Settings, Visibility), vider le code personnalisé du footer du site, puis republier. Sur l'accueil : clic droit sur l'instance, puis « Unlink ».

**Après validation et mise en production :** supprimer les 3 anciennes copies masquées et l'ancien composant « Navbar2 » inutilisé.

**Mise en production (14/12/2026) :** publié sur browbodylyon.fr après validation. Tests relancés sur le site public, tous OK sur les 4 pages : effet au défilement, ouverture et fermeture du menu, aucune erreur. Ménage fait : les 3 anciennes copies masquées sont supprimées et l'ancien composant « Navbar2 » est retiré. Le retour en arrière décrit plus haut n'est donc plus disponible tel quel.

---

## Points mineurs corrigés et publiés (14/12/2026)

- **Canonical de Rehaussement** (corrigé à la main par la cliente) : vérifié en ligne, il pointe vers `https://www.browbodylyon.fr/rehaussement-de-cils`.
- **Titre « Choisissez vos Cookies »** (4 pages) : le `<h3>` est remplacé par un texte simple avec la nouvelle classe `Cookie Title`. Le style calculé est identique à l'avant : Poppins, 28 px, graisse 300, interligne 35 px, espacement 0,28 px, blanc, marges 0/15 px. Plus de titre parasite dans le contenu (Sourcils : 0 `<h3>` restant).
- **404** :
  - title « Page introuvable | Brow & Body » ;
  - H1 corrigé en « Page non trouvée. » ;
  - composant « Navbar Mobile » ajouté dans le `<header>`, menu testé (s'ouvre et se ferme).
- **401** : title « Page protégée | Brow & Body », H1 traduit en « Page protégée », mise en forme conservée.
- **Vérifications** : avant/après sur l'adresse de test, puis sur le site public. Capture `404-401-avant-apres.png`. Menu mobile retesté sur les 4 pages principales, aucune erreur.

**Restant (non demandé) :**
- 404 : le badge « 404 » chevauche le mot « Page » sur mobile. C'était déjà le cas avant.
- 401 : le formulaire est encore en anglais (« Password », « Enter your password », « Submit »).
- Les pages template « Instructions » et « StyleGuide » sont protégées (401). Elles peuvent être supprimées à la main.
- `<h5>` avant le `<h1>` sur l'accueil : à traiter avec le hero.

---

## Petit titre « Bienvenu(e) » : h5 → paragraphe (publié)

**Problème** : la page d'accueil commençait par un `<h5>` (« Bienvenu(e) à Brow & Body Lyon ») placé avant le `<h1>`, ce qui casse la hiérarchie des titres (lecteurs d'écran, SEO).

**Correction** :
- Nouveau paragraphe avec les mêmes classes (`Heading H5` + combo `Is Welcome`, line-height 1), même texte ; l'ancien h5 est supprimé.
- L'animation Webflow « Grow in » était liée à l'ancien élément : elle est reproduite en CSS (opacité 0→1, échelle 0,75→1, 1 s, courbe outQuart, délai 0,25 s). Elle ne démarre qu'une fois les interactions Webflow prêtes (classe `w-mod-ix`), comme le reste du hero.
- Le code d'en-tête de la page d'accueil a été nettoyé : les balises invalides `<html lang="fr">` et `<meta charset>` placées dans un bloc `<style>` ont été retirées.

**Vérification (staging puis production)** :
- Police, taille, graisse, interligne (16 px), espacement des lettres, couleur et position sont identiques à avant, sur ordinateur (430,231 / 580×16) comme sur mobile (12,339 / 367×16).
- La liste des titres commence maintenant par le H1. Il ne reste aucun h5 sur la page.
- Animation mesurée toutes les 150 ms : la même courbe et le même moment de départ que l'original, à une image près.
- Aucune erreur JS.

**Plus tard (avec le travail sur le hero)** : on pourra fusionner cette phrase dans le H1 (option B).

---

## Cartes sticky et animation du haut de page, selon le modèle Annaliving (publié)

**Contexte** : le site est construit sur le modèle Annaliving. Le but était de retrouver le comportement du modèle (https://annaliving-template.webflow.io/) pour les 5 cartes empilées et pour l'animation du haut de page. Le plan détaillé, les écarts et les mesures sont dans `plan-cartes-hero.md`.

**Cartes** :
- Les 5 cartes reviennent directement dans le conteneur ; les « slots » ajoutés lors d'une correction précédente sont supprimés, classes comprises.
- La carte 5 est sticky (6 rem), comme les autres.
- Marges du modèle : 25vh entre les cartes sur ordinateur, 10vh sur mobile. Les marges de 14 rem et les variantes 1440/1920 sont retirées.
- Hauteur fixe de 41,25 rem (660 px) sur ordinateur, photos recadrées. Sur mobile, la hauteur reste libre, comme sur le modèle.
- Le conteneur passe en colonne flex, ce qui neutralise un réglage de grille qui étirait la carte 4 sur deux lignes.
- Les petits décalages mobiles (0,5 à 2,5 rem) sont conservés, car le menu se cache au scroll.

**Haut de page** :
- Suppression des 2 interactions d'essai et des positions forcées : translateY, top, rotations, marges.
- Tailles des colonnes du modèle : 21 / 16 / 21 %.
- Nouvelle interaction de scroll « Hero images - scroll (modèle) », sur la page d'accueil seulement. Elle reprend les valeurs du modèle :
  - colonnes −52 → −80 %, −20 → −70 % et −75 → −100 % ;
  - inclinaison qui s'inverse de ±4° ;
  - entre 0 et 58 % de la hauteur d'écran ;
  - désactivée sur mobile.

**Vérification (staging, puis en ligne)** :
- Ordinateur (1440×900) :
  - Colonnes du haut de page à 300 px de scroll : −612 / −437 / −804 px, contre −613 / −458 / −805 px sur le modèle.
  - Cartes : mêmes positions que le modèle à ±1 px à chaque palier.
  - À 4 800 px, les cartes sont superposées (80 / 88 / 90 / 89 / 89 px, contre 80 / 88 / 90 / 90 / 90 px sur le modèle), puis elles partent en un seul bloc.
- Tablette (1024 et 820 px) : photos visibles et animées.
- Mobile (390 px) : photos masquées, la pile se forme puis la carte 5 recouvre les autres.
- Aucune erreur JS.

---

## Bloc crème foncé sous la barre de Safari (iPhone, iOS 26+) — publié, à confirmer sur l'iPhone

**Cause** : depuis iOS 26, Safari colore sa barre du bas avec la couleur d'un élément fixe ou « sticky » qui touche le bord bas de l'écran. Sur l'accueil, c'est la carte 1 (sticky), qui commence juste derrière la barre. La couleur relevée sur la capture (250,227,195) correspond au fond de ses diapositives (#FFE2BF, « highlight-medium »).

**Correction (code de pied de page du site, iPhone et iPad seulement via `@supports (-webkit-touch-callout:none)`)** :
- Fond `html` crème (#FDF4E4) : Safari ne le prend plus comme transparent.
- Bande fixe `.bb-safari-edge` de 12 px, collée au bord bas (bottom −8 px, seuls 4 px dépassent, cachés sous la barre). Fond crème #FDF4E4, z-index au-dessus de tout. Safari prend sa couleur au lieu de celle des cartes.
- Sources de la méthode : domfly.com/blog/ios-safari-toolbar-color, 1ar.io/updates/safari-26-liquid-glass-web/, gist kentbrew 74bd4319034aa4c025039f48488a7a89.

**Vérification** :
- Faite :
  - En ligne, la bande est en place sur toute la largeur et collée au bord bas (contrôle géométrique avec un iPhone émulé).
  - Elle est masquée sur ordinateur et sur Android.
  - Aucune erreur JS.
- Reste à faire sur un vrai iPhone : l'émulateur ne reproduit pas la teinte de Safari.

---

## Animation du haut de page étendue aux pages Sourcils, Drainage et Rehaussement (publié)

**Constat** : les 3 pages de prestations ont le même haut de page à 3 images que l'accueil. Leurs styles de colonnes sont partagés avec l'accueil, donc la remise aux valeurs du modèle les avait aussi modifiées : sans animation, leurs photos se retrouvaient en bas de l'écran.

**Correction** : l'interaction « Hero images - scroll (modèle) » s'applique maintenant aux 4 pages (accueil, Sourcils, Drainage, Rehaussement).

**Vérification en ligne (1440×900)** :
- Position verticale des 3 colonnes de photos, identique sur les 4 pages :

  | Scroll | Positions (px) |
  |---|---|
  | 0 px | −468 / −180 / −675 |
  | 300 px | −613 / −439 / −804 |
  | 600 px | −720 / −630 / −900 |

- Inclinaison des photos : −4° → +4°, identique sur les 4 pages.
- Sur mobile, les photos restent masquées.
- Aucune erreur JS.
- Captures : `hero-pages-prestations.png`.

## Mots-clés Google et JSON-LD de la page d'accueil (publié)

### Positions actuelles (OpenSEO, Google France, décembre 2026)
Toutes les positions trouvées pointent vers la page d'accueil. Les pages de prestations ne sortent presque jamais (seule exception : « renata franca lyon », position 41, page Drainage).

| Mot-clé | Position | Recherches/mois à Lyon |
|---|---|---|
| épilation lyon 8 | 5 (carte Google) · 17 (liens) | 70 |
| sourcils lyon | 6 | 170 |
| épilation sourcils near me | 8 | — |
| brow lift lyon / browlift lyon | 16–17 | 170 |
| restructuration sourcils lyon | 17 | 40 |
| épilation sourcils lyon | 20–22 | 210 |
| rehaussement de cils lyon | 37 | 210 |
| renata franca lyon | 41 | 30 |
| drainage lymphatique lyon | absent | 880 |
| institut de beauté lyon 8 | absent | 50 |
| esthéticienne lyon 8 | absent | 90 |

### Mots-clés à viser (par priorité)
1. drainage lymphatique lyon (880/mois, absent) → page Drainage.
2. rehaussement de cils lyon (210, position 37) → page Rehaussement.
3. épilation sourcils lyon (210, positions 20–22) et brow lift lyon (170, position 16) → page Sourcils.
4. Requêtes de quartier : institut de beauté / esthéticienne lyon 8, épilation lyon 8, Monplaisir → page d'accueil et fiche Google.

### JSON-LD de la page d'accueil, nouvelle version (fichier `jsonld-home.json`)
- Un seul graphe avec trois entités liées : salon (BeautySalon), site (WebSite) et page (WebPage).
- Retirés : les 7 avis et la note 5,0 (7 avis). Google n'affiche pas d'étoiles pour les avis qu'une entreprise publie sur son propre site, et recopier des avis Planity enfreint ses règles. Le nombre de 7 contredisait aussi les 230 avis Planity.
- Coordonnées GPS : celles du repère Google Maps (45.7439185, 4.8652251). L'ancien point était à environ 500 m. Les balises geo du site sont alignées dessus.
- Horaires : du lundi au samedi, 10 h – 19 h, comme le texte du site. L'ancienne version indiquait 18 h.
- Ajouts :
  - autres noms : Brow & Body Lyon, Brow and Body Lyon…
  - fondatrice : Élise
  - lien Google Maps (cid)
  - zone desservie : Monplaisir, Lyon 8e
  - catalogue des 4 prestations, avec un lien vers chaque page et le prix « à partir de »
  - bouton de réservation vers Planity
  - Planity et Google Maps dans sameAs
- Vérifications :
  - JSON valide ; aucune référence @id orpheline.
  - Tous les types et propriétés existent dans le vocabulaire schema.org. Une propriété hors vocabulaire (inLanguage sur EntryPoint) a été retirée.
  - En ligne sur browbodylyon.fr : 1 bloc, 3 entités, aucun avis.

### Adresse : « 40 bis rue Villon », confirmée par la propriétaire (publié)
- Les 3 mentions de la page d'accueil et le pied de page de toutes les pages affichent maintenant « 40 bis rue Villon ». Avant : « 40 rue villon » et « 40Bis rue villon ». Le JSON-LD l'indiquait déjà.
- À faire par la propriétaire : la même adresse sur la fiche Google, Planity et Infobel.

### Points à confirmer par la propriétaire
- Horaires exacts par jour. Infobel affiche des horaires différents de ceux du site.

### Titre Google de la page d'accueil (publié)
- Avant : « Brow & Body - Spécialiste beauté du regard ». Après : « Brow & Body Lyon 8 – Sourcils, brow lift, cils & drainage lymphatique ».
- Le titre de partage sur les réseaux sociaux (og:title) suit automatiquement. Vérifié en ligne.
- Horaires confirmés par la propriétaire : du lundi au samedi, 10 h – 19 h. Le JSON-LD et le site sont justes ; c'est Infobel qui se trompe.

### Grands titres (H1) des pages de prestations : écart par rapport au plan
- Prévu : remplacer « Sourcils », « Drainage Lymphatique » et « Cils » par des titres longs du type « Épilation et brow lift des sourcils à Lyon 8 ».
- Constat : ces H1 sont des mots géants (120 px sur ordinateur, 69 px sur mobile), au centre de l'animation des 3 photos. Un titre long casserait la composition.
- Les titres Google de ces pages contiennent déjà le mot-clé et « Lyon 8 ».
- Deux options maquettées (`h1-options-desktop.png`, `h1-options-mobile.png`) :
  - A : « à Lyon 8 » en petit sous le mot géant, dans le H1.
  - B : H1 inchangé ; « à Lyon 8 » ajouté dans le sous-titre.
- Choix de la propriétaire : option A (publiée).
  - Une nouvelle classe « H1 Lieu » : Poppins 300, 30 px, affichée en bloc sous le mot géant.
  - Le texte « à Lyon 8 » est ajouté dans le H1 des 3 pages.
  - Une espace invisible sépare les mots : Google lit « Sourcils à Lyon 8 », « Drainage Lymphatique à Lyon 8 » et « Cils à Lyon 8 ».
- Vérifié en ligne :
  - 1440, 820 et 390 px : 1 seul H1 par page, ligne en 30 px sous le mot, 0 erreur JS.
  - Captures : `h1-lyon8-desktop.png` et `h1-lyon8-mobile.png`.

## Section « Pourquoi choisir Brow & Body » : 1re photo trop étroite sur téléphone (publié)
- Cause : sur téléphone, la classe combinée « Services Image Wrapper » + « One » réglait la largeur sur « auto ». Dans un conteneur flex centré, la photo se rétrécissait (316 px contre 358 px pour les 3 autres).
- Correctif : retrait de ce réglage sur téléphone (width, box-sizing, aspect-ratio, object-fit). La photo reprend la largeur à 100 % comme les autres. Les réglages ordinateur et tablette sont inchangés.
- Vérifié en ligne, avec x et la largeur des 4 photos :
  - 390 px : 16 / 358 pour les 4 ;
  - 479 px : 16 / 447 pour les 4 ;
  - 767 px : 16 / 735 pour les 4 ;
  - 1440 px : inchangé, 704 × 630 pour les 4 ;
  - 0 erreur JS.
- Capture : `photo-espace-mobile.png`.
- Au passage, la capture iPhone de la propriétaire montre la barre Safari du bas en crème : le correctif iOS fonctionne sur un vrai appareil.

## Régression corrigée : dégradé « lever de soleil » du haut de page disparu sur iPhone (publié)
- Signalé par la propriétaire, captures iPhone à l'appui. Le dégradé était là avant le correctif Safari et absent après.
- Cause, introduite par mon correctif Safari :
  - La règle `html{background-color:#fdf4e4}` était réservée à iOS.
  - Quand `<html>` a un fond, celui du `<body>` n'est plus reporté sur toute la fenêtre : le body peint alors son propre fond crème.
  - Ce fond passe au-dessus des éléments en z-index négatif, dont le dégradé `.hero-elipse` (z-index −1).
- Reproduit dans Chromium en injectant la règle : pixel du dégradé (254,229,210) sans la règle, crème uni (253,244,228) avec.
- Correctif :
  - Règle `html` retirée.
  - La bande fixe du bas est conservée ; c'est elle qui donne la couleur à la barre Safari.
  - Un commentaire dans le code avertit de ne pas remettre de fond sur `<html>`.
- Vérifié en ligne :
  - La règle n'est plus dans le HTML.
  - Avec la bande iOS forcée visible, le dégradé est présent : pixel (253,228,209), capture `degrade-hero-mobile.png`.
- À confirmer sur un vrai iPhone : le dégradé est revenu ET la barre du bas reste crème.

## Sous-titres is-H2 animés 0,5 s après le grand titre (publié)
- Demande : sur toutes les pages qui en ont, le sous-titre is-H2 apparaît avec la même animation que le H1, 0,5 s plus tard.
- Pages concernées : Sourcils, Drainage et Rehaussement de cils. L'accueil, la 404, la 401 et les pages du modèle n'en ont pas.
- Animation du H1 mesurée : « Grow in » de Webflow, opacité 0→1 et échelle 0,75→1, sur 1 s, courbe outQuart.
- Mise en place :
  - Code d'en-tête du site : animation `bb-title-in`, identique à « Grow in ». L'is-H2 est caché jusqu'au lancement et apparaît avec 0,5 s de délai quand `html.bb-h1-in` est posé. Mouvement réduit respecté (prefers-reduced-motion).
  - Code de pied de page du site : petit script qui détecte le vrai début de l'apparition du H1 et pose `bb-h1-in`, avec lancement de secours à 4 s.
  - Pourquoi un script : avec un délai fixe, l'écart réel n'était que de 0,35 à 0,48 s, car l'interaction Webflow démarre à un moment variable.
- Écart découvert : sur la page Rehaussement de cils, le H1 « Cils » n'était pas animé (l'interaction Webflow n'est pas appliquée à cette page). Ajout de la même animation en CSS dans le code d'en-tête de la page (délai 0,25 s).
- Vérifié en ligne, à 1440 et 390 px, sur les 3 pages :
  - écart H1 → H2 entre 480 et 517 ms ;
  - durée du H2 environ 1 s ;
  - 0 erreur JS.

### Constat du 14/12 : « à Lyon 8 » n'est plus dans les H1
- Pendant la vérification des animations, j'ai constaté que les lignes « à Lyon 8 » (option A) n'étaient plus dans les H1 des 3 pages en ligne. Elles ont été retirées dans le Designer, vraisemblablement par la propriétaire : sa capture du Designer montre « Cils » seul, et les sous-titres ont aussi été retouchés (« Brow lift… », « Méthode Renata França »).
- Je ne les ai pas remises. La classe « H1 Lieu » reste dans le site, inutilisée. Décision à prendre par la propriétaire.
- Décision de la propriétaire : supprimer définitivement. Les 3 lignes « à Lyon 8 » et la classe « H1 Lieu » sont supprimées et publiées. « Lyon 8 » reste dans les titres Google des pages.
- Retour de la propriétaire : effet non visible sur son iPhone.
  - Cause la plus probable : le réglage iOS « Réduire les animations », qui active `prefers-reduced-motion`. Ma règle d'accessibilité coupait alors l'animation du H2, alors que l'interaction Webflow du H1 ignore ce réglage.
  - Correctif : exception retirée, pour que le H2 se comporte exactement comme le H1. Préfixe `-webkit-` ajouté pour Safari.
  - Vérifié en ligne en émulation iPhone 13, avec et sans « réduire les animations » : écart de 484 à 500 ms, durée du H2 environ 0,92 s, 0 erreur.
  - Safari lui-même n'a pas pu être testé ici (WebKit non installé) : confirmation attendue sur l'iPhone de la propriétaire.
- Effet confirmé sur l'iPhone de la propriétaire. À sa demande, le délai H1 → H2 passe de 0,5 s à 0,3 s (publié).

## Code personnalisé et JSON-LD des autres pages (publié)

### Code `<head>` : doublons regroupés dans le code du site
Avant, les pages Accueil, Sourcils, Drainage et Cils avaient chacune une copie de deux éléments :
- le style qui supprime le flash gris quand on touche un lien sur mobile (tap-highlight) ;
- le script du bouton « retour en haut » du pied de page.

Les pages 404 et 401 n'avaient ni l'un ni l'autre. Leur bouton sautait donc d'un coup en haut, sans défilement fluide.

Ce qui a été fait :
- **Code du site, head :** le tap-highlight, une seule fois. Il porte aussi les keyframes `bb-title-in`, partagées par trois animations : les is-H2, le « Bienvenu(e) » et le H1 Cils.
- **Code du site, pied de page :** un seul script « retour en haut ». C'est un écouteur unique sur le document, qui ne dépend pas de l'ordre de chargement.
- **Accueil :** il ne reste que l'animation « Bienvenu(e) ». Elle réutilise `bb-title-in`, avec les préfixes -webkit-.
- **Cils :** il ne reste que l'animation du H1.
- **Sourcils et Drainage :** le code `<head>` est maintenant vide.

Vérifié en ligne sur `/`, `/sourcils`, `/drainage-lymphatique`, `/rehaussement-de-cils`, `/404` et `/401` :
- le tap-highlight est actif partout ;
- le bouton remonte de façon fluide jusqu'en haut, sans ajouter de « # » dans l'URL ;
- les animations « Bienvenu(e) » et H1 Cils fonctionnent ;
- il n'y a aucune erreur JS.

### JSON-LD des pages services
Avant, chaque page avait un bloc `Service` isolé :
- l'adresse était écrite « 40 BIS » ;
- la page Sourcils était décrite comme de l'épilation seulement ;
- la page n'avait aucun lien avec la fiche du salon de l'accueil.

Maintenant (fichiers `jsonld-sourcils.json`, `jsonld-cils.json`, `jsonld-drainage.json`), chaque page contient un graphe :
- **BeautySalon** : même `@id` que sur l'accueil (`/#salon`), avec l'adresse, les horaires, le téléphone et la géolocalisation. Google relie ainsi chaque page au même établissement.
- **Service** : nom et description fidèles au contenu de la page, zone Monplaisir / Lyon, offre « à partir de » (15 €, 50 € et 150 € comme avant) avec un lien de réservation Planity. Il contient aussi le catalogue des sous-prestations :
  - Sourcils : brow lift, épilation, coloration ;
  - Cils : rehaussement, teinture ;
  - Drainage : corps 50 min, jambes 30 min, Miracle Face 30 min.
- **WebPage** et **BreadcrumbList** : fil d'Ariane Accueil › page.
- **Drainage uniquement : FAQPage** reprenant mot pour mot les 5 questions-réponses visibles sur la page. Google n'affiche plus d'extraits FAQ enrichis pour les salons, mais ce balisage aide les réponses générées par IA.

Validé en ligne : 1 bloc par page, tous les types et propriétés existent dans le vocabulaire schema.org, et la FAQ est bien présente sur la page Drainage. Le seul `@id` non défini sur la page elle-même est `/#website`, qui est défini sur l'accueil : c'est une pratique normale.

Les pages 404 et 401 n'ont volontairement pas de JSON-LD. Les pages modèles (Instructions, StyleGuide) sont protégées par mot de passe (401) et absentes du sitemap, donc sans risque pour l'indexation.

## Search Console reliée à OpenSEO, état d'indexation (14/12/2026)
La propriété `https://www.browbodylyon.fr/` est maintenant reliée au projet OpenSEO.

| Page | État Google | Dernier passage |
|---|---|---|
| Accueil | Envoyée et indexée | 08/12 |
| Sourcils | Envoyée et indexée | 02/12 |
| Drainage | Envoyée et indexée | 30/11 |
| **Cils** | **Non indexée** : « Autre page avec balise canonique correcte ». Lors du passage du 09/12, la page déclarait `/sourcils` comme page canonique. | 09/12 |

La balise canonique est correcte aujourd'hui (`/rehaussement-de-cils`). La demande de réindexation de cette page est la priorité.

Google Analytics : aucune propriété GA4 Brow & Body n'existe, et le site ne charge aucun code Analytics. La propriété reliée par défaut dans OpenSEO est celle de guadalupeblank.com.

## Google Analytics 4 et bannière cookies (publié)

- **Propriété GA4 « Brow & Body »** : identifiant de mesure `G-DNS8L210HV`. Elle est reliée au projet OpenSEO (property 569792673), à la place de guadalupeblank.com.

- **Bannière cookies avant ce changement.** La bannière existait mais était masquée en permanence (`display:none` dans le Designer). Aucune interaction ne l'affichait. Son texte parlait de « publicités ».

- **Fonctionnement maintenant** (code dans les paramètres du site, head et pied de page) :
  - La bannière s'affiche tant qu'aucun choix n'a été fait. Le choix est gardé 6 mois, ce qui suit la recommandation de la CNIL.
  - **Google Analytics ne se charge qu'après « Accepter ».** Avec « Refuser », aucun script Google n'est chargé et aucun cookie n'est déposé.
  - Un lien **« Cookies »** apparaît en bas du pied de page. Il rouvre la bannière. Si la personne refuse après avoir accepté, les cookies `_ga` sont effacés et la mesure s'arrête.
  - **Style** : bannière fixe en bas à droite, couleur anthracite du menu, deux boutons pilule blancs de même poids (refuser est aussi simple qu'accepter). Sur mobile, elle est plus compacte et l'image est masquée.
  - **Texte** (sur les 4 pages) : titre « Cookies & statistiques ». Le message dit qu'il s'agit de mesure d'audience (Google Analytics), sans publicité, et qu'on peut changer d'avis à tout moment.

- **Vérifié en ligne :**
  - 1re visite : la bannière s'affiche et aucune requête Google ne part.
  - Refuser : la bannière se ferme, aucune requête et aucun cookie, y compris après rechargement.
  - Lien « Cookies » : la bannière se rouvre.
  - Accepter : `gtag/js` se charge et `google-analytics.com/g/collect` est envoyé, avec les cookies `_ga`.
  - Page suivante : la mesure continue sans que la bannière réapparaisse.
  - Retrait du consentement : les cookies sont effacés.
  - Aucune erreur JS.
  - Captures : `bandeau-cookies-mobile.png`, `bandeau-cookies-desktop.png`.

- **Limite.** Les statistiques ne comptent que les visiteurs qui acceptent. C'est normal et c'est obligatoire en France.
