# Compteur « Visiteurs » — spec PO : compteur nu + DA rétro 2000 Frutiger Aero

> **Statut : contrat figé** (rév. 1, 10/12/2026) — source de vérité pour l'Artiste (CSS) et le Dev (composant).
> **Périmètre** : `src/components/VisitCounter.astro` (Dev), `src/styles/skyblog.css` section 9 + responsive ≤380 px + `prefers-reduced-motion` (Artiste). Aucune autre modification. Ce document n'est pas modifié par eux.
> **Décisions propriétaire** : (1) plus aucun texte sous les chiffres ; (2) si GoatCounter est bloqué/injoignable → chiffre statique **1337** (« 001337 » sur 6 chiffres), sans message ; (3) habillage **Frutiger Aero**, cohérent avec le thème Skyblog.

## 1. Intention DA

Mots-clés : *Frutiger Aero 2004-2009*, verre liquide, aqua, bulles, brillance spéculaire, skeuomorphisme doux, écran LCD vert, profondeur, « Web 2.0 » propre et lumineux. Le widget garde son cadre Skyblog (`.widget` : fond crème, bordure `ridge`, ombre dure) ; **seul le compteur devient un objet en verre** : coque translucide bleu-vert très lisse, reflets blancs en haut, bulles derrière le verre, puits LCD sombre avec chiffres verts lumineux. Esprit « panneau aquarium » du web 2000, pas de kitsch néon.

Palette (valeurs imposées, variables locales à `.counter`) :

| Variable | Valeur | Usage |
|---|---|---|
| `--counter-sky` | `#bfefff` | haut du verre / reflet |
| `--counter-aqua` | `#7fdbff` | milieu du dégradé |
| `--counter-teal` | `#2b9fb5` | bas du verre, bord |
| `--counter-lime` | `#a8e05f` | reflet vert lime |
| `--counter-lime-deep` | `#4fa46b` | vert profond |
| `--counter-edge` | `#2b8a9a` | liseré de la coque |
| `--counter-ink-deep` | `#003b46` | texte interdit / ombres portées |
| `--counter-well` | `#041b12` | fond du puits LCD |
| `--counter-ink` | `#4dff88` (= `--sk-counter-ink`) | chiffres |
| `--counter-glow` | `rgba(77, 255, 136, 0.6)` | halo des chiffres |

Traitement (4 couches, dans cet ordre de peinture) : **bulles** (`.counter__bubble`) derrière → **coque en verre** `.counter` (dégradé vertical ciel→aqua→lime, `border-radius` 14-20 px ou pilule, `border: 2px solid var(--counter-edge)`, `box-shadow` : liseré blanc `inset 0 1px 0 #fff`, ombre interne basse `inset 0 -3px 8px rgba(0,59,70,.4)`, ombre portée douce) → **puits LCD** `.counter__digits` (fond sombre glossy, `inset` 1-2 px, rayon plus petit, liseré clair haut) → **reflet** `.counter__glare` (bande blanche en haut, opacité ≤ 0.45, ne couvre pas plus du tiers supérieur des chiffres). Chiffres monospace (système, `--font-mono`), verts, léger `text-shadow: 0 0 6px var(--counter-glow)`, alignés sur une ligne, séparés par l'espace seul (pas de séparateur de milliers).
Autorisé : dégradés, `box-shadow`, pseudos-éléments, `border-radius`, `filter: blur()` sur les bulles uniquement. Interdit : fichier image/GIF, police externe, `<canvas>`, JS de décor, texte généré par `content:` (sauf `content: ''`), animation clignotante (> 3 Hz).

## 2. Contrat DOM (figé — Dev)

```html
<section class="widget widget--counter" aria-labelledby="compteur-titre">
  <h2 class="widget__title" id="compteur-titre">Visiteurs</h2>

  <div class="counter" id="visit-counter" data-state="static" aria-hidden="true">
    <span class="counter__bubble counter__bubble--1"></span>
    <span class="counter__bubble counter__bubble--2"></span>
    <span class="counter__bubble counter__bubble--3"></span>
    <div class="counter__digits">
      <span class="counter__digit">0</span>
      <span class="counter__digit">0</span>
      <span class="counter__digit">1</span>
      <span class="counter__digit">3</span>
      <span class="counter__digit">3</span>
      <span class="counter__digit">7</span>
    </div>
    <span class="counter__glare"></span>
  </div>

  <p class="sr-only" id="visit-counter-value" aria-live="polite" aria-atomic="true">
    Total des visites : 1 337
  </p>
</section>
```

| Élément | Classe / id / attributs | Rôle |
|---|---|---|
| `section` | `.widget.widget--counter`, `aria-labelledby="compteur-titre"` | cadre ; conserve `.widget` de base |
| `h2` | `.widget__title`, id `compteur-titre`, texte « Visiteurs » | seul texte visible du widget |
| `div` | `.counter`, id **`visit-counter`**, `data-state="static"` (initial / repli) ou `"actual"` (succès), `aria-hidden="true"` | coque en verre ; chiffres décoratifs, doublon visuel |
| `span` ×3 | `.counter__bubble` + `--1`, `--2`, `--3` | bulles décoratives (texte vide) |
| `div` | `.counter__digits` | puits LCD ; contient exactement N ≥ 6 `.counter__digit`, ordre des chiffres de gauche à droite, zéro-padding |
| `span` ×N | `.counter__digit` | un chiffre par span, texte = un seul caractère 0-9 ; pas d'attribut `data-digit` |
| `span` | `.counter__glare` | reflet spéculaire, dernier enfant du `.counter` |
| `p` | `#visit-counter-value`, `.sr-only`, `aria-live="polite"`, `aria-atomic="true"` | unique vérité accessible : « Total des visites : {total fr-FR} » |

Règles de contrat : aucun autre élément ni texte dans la section ; **interdit** d'ajouter `.counter__label`, `.counter__note`, `#visit-counter-hint`, tiret, « indisponible », « chargement… », « Compteur réel ». `aria-hidden` uniquement sur `.counter` (pas sur les enfants). Les pseudos-éléments CSS internes (`.counter::before`, `.counter__digit::after`…) sont libres à l'Artiste tant qu'ils ne changent pas le DOM.

## 3. Contrat CSS (Artiste)

1. Réécrire **uniquement** le bloc compteur de la section 9 (≈ l.460-528) ; supprimer les règles devenues mortes `.counter__label`, `.counter__label strong`, `.counter--pending*`, `.counter__note*`, `.counter__label + .widget__note` ; **ne pas** modifier `.widget`, `.widget__title`, `.widget__note` ni `.sr-only`.
2. Implémenter les 4 couches de la §1 ; cibler par classes uniquement (pas de `> span` générique). `z-index` : `.counter__bubble` 0, `.counter__digits` 1 (`position: relative`), `.counter__glare` 2 (`position: absolute`, `pointer-events: none`).
3. `.counter` : `width: 100%`, `margin: 0`, contenu centré, hauteur ≈ 3.25 rem (3 à 3.75 rem), `overflow: hidden`. `.counter__digit` : `min-width: 1.55rem`, `font-size: 1.45rem`, `line-height: 1.2`, `text-align: center`, `flex-shrink: 1` (N > 6 sans débordement).
4. `.counter[data-state="actual"]` et `[data-state="static"]` : **même rendu** (le state sert au JS/aux tests, pas à signaler une différence visuelle).
5. Responsive ≤ 380 px (dans le bloc existant) : `.counter` 6 chiffres sur une ligne, `gap: 2px`, `padding` réduit, `.counter__digit` `min-width: 1.3rem` / `font-size: 1.2rem` ; aucun défilement horizontal.
6. Animations : dérive lente des bulles (12-20 s) et reflet qui glisse (≥ 6 s, optionnel). Dans le bloc `@media (prefers-reduced-motion: reduce)` existant, ajouter `animation: none !important; transition: none !important;` pour `.counter__bubble` / `.counter__glare` / `.counter__digit` (le rendu statique doit rester complet). Un `@media (forced-colors: active) { .counter { border: 2px solid CanvasText } }` est un bonus non bloquant.

## 4. Comportement (Dev)

- **B1 — SSR / source de vérité** : `STATIC_TOTAL = 1337` → `String(1337).padStart(6, '0')` = `001337`. Le HTML statique affiche déjà les 6 chiffres et `data-state="static"` ; `#visit-counter-value` contient « Total des visites : 1 337 » (`toLocaleString('fr-FR')`).
- **B2 — GoatCounter configuré** (code validé `^[a-z0-9-]+$`) : conserver le script inline `is:inline define:vars={{ code }}` et la requête `https://<code>.goatcounter.com/counter/TOTAL.json` (`credentials: 'omit'`). Succès (`data.count` dont les chiffres ne sont pas vides) : écrire les chiffres zéro-paddés (≤ 6) ou reconstruire les spans (N > 6), `data-state="actual"`, et mettre à jour `#visit-counter-value` en fr-FR. Échec réseau / HTTP / JSON / réponse inattendue (`.catch` unique) : **laisser 001337**, `data-state="static"`, **aucune modification visible** ; un `console.info` discret est toléré, pas de message utilisateur.
- **B3 — code absent ou invalide** : aucun appel externe (comportement actuel), afficher 001337, `data-state="static"`, aucun texte.
- **B4 — pas de flash** : ne jamais vider `.counter__digits`, ni écrire `000000`, `—`, `chargement…` pendant l'attente ; le premier rendu est déjà 001337.
- **B5 — JS désactivé** : 001337 visible et complet ; tout le décor est CSS, aucun style conditionné au JS.
- **B6 — Accessibilité** : le visuel est `aria-hidden="true"` ; `#visit-counter-value` (sr-only, `aria-live="polite"`, `aria-atomic="true"`) est mis à jour en texte fr-FR. Ordre de lecture attendu : « Visiteurs » puis « Total des visites : {total} », jamais les 6 chiffres un par un.
- **B7 — Hygiène** : script idempotent, aucune variable globale, commentaires en français, suppression de `#visit-counter-hint` et de l'ancienne logique `showUnavailable`/`renderDigits` réécrite selon B2.

## 5. États

| Situation | `data-state` | Chiffres visibles | Texte visible sous les chiffres | `#visit-counter-value` |
|---|---|---|---|---|
| GoatCounter non configuré | `static` | `001337` | aucun | Total des visites : 1 337 |
| Chargement / JS désactivé | `static` | `001337` | aucun | Total des visites : 1 337 |
| Réponse OK | `actual` | total réel zéro-paddé (≥ 6) | aucun | Total des visites : {total fr-FR} |
| Échec (bloqueur, hors-ligne) | `static` | `001337` (inchangé) | aucun | Total des visites : 1 337 |

## 6. Critères d'acceptation (binaires, vérifiés sur `dist/` à 1280 px et 375 px)

| # | Critère | Méthode |
|---|---|---|
| CA1 | `npm run build` se termine sans erreur ; `dist/index.html` contient `.widget--counter`, 6 `.counter__digit` (`001337`) et un seul `p.sr-only#visit-counter-value`. | build + grep sur `dist/index.html` |
| CA2 | Aucun texte visible sous les chiffres dans `section.widget--counter` (ni label, ni note, ni « indisponible », « chargement », « Compteur réel ») ; seul « Visiteurs » est visible au-dessus. | grep HTML + capture 1280/375 |
| CA3 | Le compteur affiche exactement 6 chiffres sur une ligne, séparés par aucun caractère, zéro-paddés. | DOM + capture |
| CA4 | Réseau autorisé : après chargement, les chiffres = total GoatCounter zéro-paddé, `data-state="actual"`, `#visit-counter-value` = total fr-FR. | build avec `PUBLIC_GOATCOUNTER_CODE=skyblog-cointroh`, navigation |
| CA5 | Réseau bloqué (blocage `*goatcounter.com*` et `gc.zgo.at` dans DevTools) : les chiffres restent `001337`, `data-state="static"`, **aucun** message d'erreur visible. | DevTools « Block request URL » |
| CA6 | JS désactivé : `001337` visible, décor intact, aucun texte parasite. | DevTools désactivation JS |
| CA7 | Aucun flash `000000` / `—` / `chargement…` pendant le chargement (les chiffres ne sont jamais vidés). | MutationObserver ou vidéo/pas-à-pas |
| CA8 | DA Frutiger Aero perceptible : coque glossy, dégradé aqua→vert, reflets blancs, bulles, puits LCD sombre, ombres douces ; le compteur se distingue nettement d'un panneau plat du site ; cohérence avec le cadre Skyblog. | revue des captures 1280/375 |
| CA9 | Contraste chiffres/puits ≥ 4,5:1 (objectif ≥ 7:1) et chiffres lisibles malgré le reflet. | pipette sur capture + calcul WCAG |
| CA10 | Responsive : à 320/375/1280 px, aucun débordement horizontal (`document.scrollWidth <= innerWidth`, `.counter.scrollWidth <= .widget.clientWidth`), 6 chiffres alignés sur une ligne, autres widgets de la sidebar intacts. | captures + console |
| CA11 | Accessibilité : `.counter` a `aria-hidden="true"`, `#visit-counter-value` présent, non masqué (`hidden` absent), `aria-live="polite"`, `aria-atomic="true"`, texte initial ; pas de lecture chiffre par chiffre (le puits est masqué aux AT). | inspection DOM/a11y tree |
| CA12 | `prefers-reduced-motion: reduce` émulé : aucune animation sur `.counter__bubble`/`.counter__glare`/`.counter__digit` (`getAnimations()` vide ou `animation-name: none`), reflet et bulles toujours visibles statiquement. | DevTools rendering → emulate reduced motion |
| CA13 | Contraintes : aucun asset ni police externe ajouté (réseau : seuls `self` + GoatCounter), CSP de `BaseLayout` inchangée, `package.json` inchangé, aucun commit/push, diff limité aux 2 fichiers de code + ce document. | `git diff --stat`, onglet réseau |

## 7. Hors périmètre / limitations connues

- Le total GoatCounter reste mis en cache 4 h : CA4 vérifie le total renvoyé par l'API, pas l'instantanéité.
- Avec un bloqueur, GoatCounter ne compte pas non plus la pageview : le 001337 n'est pas une mesure, c'est un affichage de repli assumé (spec propriétaire).
- La mise en service documentée (README « Configuration du compteur ») reste valable ; ce chantier ne change ni l'endpoint ni le script `count.js`.

## 8. Revue finale (PO — Frostmourne, ex-Arthas, 10/12/2026)

> **Verdict : VALIDÉ** — aucun correctif bloquant demandé à l'Artiste (CSS) ni au Dev (composant).
> Périmètre relu : `src/components/VisitCounter.astro`, `src/styles/skyblog.css` (section 9, responsive ≤ 380 px, `prefers-reduced-motion`, `forced-colors`), `dist/index.html` du build d'intégration, captures `shots-compteur/` (finales du root + `artiste-*.png`) et tests navigateur CDP indépendants du PO. Aucun fichier `src/**` modifié par la revue.

### 8.1 Points conformes (vérifiés, pas seulement relus)

| Point (règle de la spec) | Vérification | Résultat |
|---|---|---|
| Contrat DOM §2 exact | HTML buildé : `section.widget.widget--counter` > `h2#compteur-titre`, `div#visit-counter[data-state][aria-hidden]` > 3 `.counter__bubble`, `.counter__digits` (6 spans), `.counter__glare`, puis `p.sr-only#visit-counter-value` (`aria-live="polite"`, `aria-atomic="true"`). | conforme |
| Compteur nu (CA2) | `dist/index.html` : aucun `.counter__label`, `.counter__note`, `#visit-counter-hint`, « Compteur réel », « indisponible », « chargement », « activation en cours », « — ». Nœuds texte visibles : titre « Visiteurs » seul (sr-only clippé 1×1). | conforme |
| SSR sans flash (B1/B4/CA7) | HTML initial = 6 chiffres `001337` ; le JS ne vide jamais le puits et ne bascule en `actual` qu'après une réponse valide. | conforme |
| Succès GoatCounter (CA4) | Réseau réel : `000001`, `data-state="actual"`, sr-only « Total des visites : 1 ». Succès simulés : `count=4210` → `004210` ; `count="9876543"` (chaîne) → 7 spans ; `count=1234567` → 7 spans sans débordement à 1280 px et 320 px. | conforme |
| Repli statique (B2/B3/CA5) | Requêtes `*goatcounter.com*` + `*gc.zgo.at*` bloquées (équivalent bloqueur) : reste `001337`, `data-state="static"`, **aucun** message visible. Idem HTTP 500, JSON invalide, réponse sans `count`. | conforme |
| JS désactivé (B5/CA6) | `001337`, `data-state="static"`, décor complet (3 bulles, reflet, verre), aucun texte parasite. | conforme |
| Accessibilité (B6/CA11) | Arbre AX : region/heading « Visiteurs » puis StaticText « Total des visites : 1 » ; les chiffres ne sont pas exposés (`.counter` `aria-hidden="true"`) ; sr-only présent, non `hidden`. | conforme |
| `prefers-reduced-motion` (CA12) | Émulation reduce : `getAnimations()` = 0 sur bulles/reflet/chiffres ; reflet et bulles toujours rendus statiquement. | conforme |
| Responsive (CA10) | 320/375/1280 px : `document.scrollWidth === innerWidth` (aucun scroll horizontal), 6 chiffres sur une ligne, `.counter.scrollWidth ≤ .widget.clientWidth` ; Profil et Livre d'or visuellement intacts. | conforme |
| DA Frutiger Aero (CA8) | Captures : capsule de verre bombée, dégradé ciel→aqua→vert lime, reflet spéculaire, 3 bulles, puits LCD sombre strié, chiffres verts lumineux ; cohérent avec la sidebar rose, sans asset ni police externe. | conforme |
| Contraste (CA9) | `#4dff88` sur le puits (`#0e3f2c` → `#041b12`) = **9,05:1 à 13,65:1** : ≥ 4,5:1 et objectif ≥ 7:1 tenus. | conforme |
| Build / contraintes (CA1/CA13) | `npm run build` : exit 0, 6 pages (warning « collection blog vide » connu). CSP et `count.js` inchangés ; ressources externes = uniquement `TOTAL.json` + `count.js` ; `package.json` et `BaseLayout.astro` intacts ; diff = 2 fichiers `src/` + ce document ; aucun commit. | conforme |

### 8.2 Écarts et observations

**Aucun écart bloquant.** Observations non bloquantes (aucune correction demandée) :

1. `src/styles/skyblog.css:521,523` : les arrêts de dégradé littéraux `#59c6e2` et `#74cd62` complètent les 10 variables de palette imposées — ils restent dans l'intention aqua→lime, rendu jugé conforme.
2. `src/styles/skyblog.css:470` : `.widget--counter` ajoute un halo radial très doux au panneau du widget ; la règle de base `.widget` et le cadre Skyblog ne sont pas modifiés, le halo est perçu comme l'ambiance du compteur.
3. `src/styles/skyblog.css:665` : `.counter__glare` est large de 112 %, d'où `scrollWidth > clientWidth` sur `.counter` ; `overflow: hidden` clippe le reflet, aucun débordement de page ni du widget n'est visible (vérifié 320/375/1280). Conforme à CA10.
4. `console.info` sur échec : explicitement autorisé par B2 ; rien n'est affiché à l'utilisateur.

### 8.3 Décision

**VALIDÉ — livraison autorisée.** Correctifs Artiste/Dev : **aucun**. Mises à jour documentaires effectuées dans le cadre de cette revue : `README.md` (fonctionnalités, tableau des requêtes externes, section « Configuration du compteur », « Limitations connues ») et `docs/PLAN.md` (recette §8 item 8).
