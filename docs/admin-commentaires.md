# Back-office des commentaires — spécification (P3-T4)

> **Statut : spécification figée** (rév. 1, 10/12/2026) — contrat PO (Frostmourne) / Dev (Thrall) /
> Artiste (Jaina) ; toute évolution passe par une révision datée. Ligne de backlog : **P3-T4**
> ([`BACKLOG.md`](../BACKLOG.md)).
> **Besoin propriétaire** : vérifier et éditer les commentaires depuis l'administration (aujourd'hui :
> seulement `curl` ou la console D1) — lister/filtrer/rechercher, éditer pseudo et message,
> masquer/afficher, supprimer avec confirmation.
> **Fichiers touchés** : `worker/**` (Thrall) ; `src/pages/admin/commentaires/**`,
> `src/scripts/admin-commentaires.ts`, `src/styles/admin-commentaires.css` et un lien dans
> [`src/pages/admin/index.astro`](../src/pages/admin/index.astro) (Jaina). Rien d'autre.
> **Existant à ne pas casser** : `GET/POST /comments` publics, `DELETE /comments/:id`,
> `Comments.astro`, CSP des pages publiques.

## 0. Décisions verrouillées

| Sujet | Décision |
|---|---|
| Emplacement | **Page Astro dédiée `/admin/commentaires/`** (non listée) + lien depuis `/admin/` (§2) |
| Authentification | **Saisie manuelle de `ADMIN_TOKEN`** en `sessionStorage`, expiration glissante 30 min (§3) |
| API | `GET /admin/comments`, `GET /admin/comments/pages`, `PATCH /admin/comments/:id` ; `DELETE /comments/:id` inchangé (§4) |
| Données | `updated_at` + `edited_at` uniquement ; migration `0002_admin_moderation.sql` + index + `admin_attempts` (§5) |
| Front | HTML/CSS/TS sans framework, bundlé par Astro, CSP stricte, `textContent` partout (§6) |

## 1. Objectifs, périmètre, critères de succès

Modérer depuis le navigateur les commentaires anonymes du Worker `mon-skyblog-comments` (D1
`mon-skyblog-comments-eu`) sans `curl`, sans SQL, sans changer l'architecture GitHub Pages ni le
modèle public. **Inclus** : tableau paginé (25/page), filtres page/état, recherche pseudo+message,
édition pseudo/message, masquage/réaffichage, suppression confirmée, session par jeton, états
vide/chargement/erreur, responsive, accessibilité AA, tests/recette. **Exclu** : modération a priori,
réponses, e-mails/notifications, rôles, audit persistant, FTS5, restauration (§10).
**Succès** : les 5 opérations réalisables en < 2 min depuis la page ; zéro régression publique ;
`ADMIN_TOKEN` absent du dépôt, du HTML et des URL ; tests Worker et build verts.

## 2. Où vit le tableau — décision UI

Decap CMS 3.18, monté par `CMS.init()` dans [`src/pages/admin/index.astro`](../src/pages/admin/index.astro),
**ne propose pas de « custom pages » natives**.

| Option | Avantages | Inconvénients | Verdict |
|---|---|---|---|
| **A. Page Astro dédiée `/admin/commentaires/` + lien depuis `/admin/`** | Bundle minimal (pas de Decap), CSP stricte, base path via `withBase`, zéro conflit DOM/CSS/routeur Decap | Une 2ᵉ URL (mitigée par le lien) ; page servie publiquement, la sécurité réelle étant l'API | **Retenu** |
| B. Étendre `/admin/index.astro` à côté de `#nc-root` | Une seule URL | Charge Decap (Mo) pour modérer ; CSS Decap peut casser le tableau ; CSP impossible sans audit ; couplage à sa mise en page | Rejeté |
| C. « Custom page » Decap / plugin maison ; HTML brut dans `public/` | Intégration visuelle ; simplicité | API plugin non documentée et dépendante des internes ; HTML brut sans `base`/`PUBLIC_COMMENTS_API` au build, duplication | Rejeté |

La page est générée à `withBase('/admin/commentaires/')`, avec `<meta name="robots" content="noindex,
nofollow, noarchive">`, hors navigation/footer/sitemap. Lien discret « Gérer les commentaires » dans
`/admin/index.astro`, **hors** de `#nc-root`, avec retour « ← Retour au CMS ». L'URL seule n'est pas
une protection : le contrôle d'accès est l'API (§3). `robots.txt` absent : `noindex` suffit.

## 3. Authentification et sécurité — décision

La page est statique : seul le Worker autorise, via `ADMIN_TOKEN` (secret Cloudflare déjà utilisé par
`DELETE /comments/:id`). Le jeton ne doit jamais être dans le bundle (aucun `PUBLIC_ADMIN_TOKEN`).

| Option | Avantages | Inconvénients | Verdict |
|---|---|---|---|
| **A. Saisie manuelle + `sessionStorage` + expiration** | Simple, aucun couplage Decap/GitHub ; jeton seulement dans l'onglet ; jamais dans bundle/HTML/URL ; périmètre limité à la modération | Saisie à chaque session ; `sessionStorage` lisible par un XSS de l'origine | **Retenu** |
| B. Réutiliser la session OAuth Decap | Zéro saisie | Decap n'expose pas son jeton à un script tiers (internes non documentés) ; jeton GitHub = écriture dépôt, bien plus large ; le Worker devrait vérifier les droits push via l'API GitHub (coût, latence, secret) ; inopérant en `local_backend` | Rejeté |
| C. Cloudflare Access / Zero Trust | Authentification forte | Suppose un domaine routé Cloudflare (site GitHub Pages → migration DNS/proxy), ne protège pas un Worker `workers.dev` | Rejeté (évolution) |

Règles vérifiables en revue : (1) champ `<input type="password" autocomplete="off">` jamais
prérempli, bouton « Ouvrir la session » ; (2) `sessionStorage` clé `l-antre:admin-comments-token`,
valeur `{"token":"…","expiresAt":<epoch ms>}`, expiration glissante **30 min** (rafraîchie après
chaque requête réussie), effacement sur `401`, expiration, « Fermer la session » ou fermeture de
l'onglet ; session expirée → portail réaffiché ; (3) jeton **jamais** dans une URL, un `Referer`, un
log, un message d'erreur ou une réponse ; en-tête `Authorization` uniquement dans les `fetch` de la
page, le Worker ne journalise ni en-tête ni corps ; (4) HTTPS partout, `credentials: 'omit'` ;
(5) CORS : `ALLOWED_ORIGINS` existant, ajouter **PATCH** à `Access-Control-Allow-Methods` (déjà
`GET, POST, DELETE, OPTIONS`), conserver `Authorization` dans `Allow-Headers` ; `Origin` non autorisé
→ `403` sans en-têtes CORS ; sans `Origin` (curl) → autorisé (pas de CSRF : le navigateur n'envoie
pas `Authorization` seul) ; (6) `401 {"error":"Non autorisé."}` **générique**, comparaison à temps
constant (`constantTimeEqual` existant) ; `ADMIN_TOKEN` absent → `503` ; (7) 5 échecs
d'authentification par empreinte d'IP et fenêtre de 10 min → `429` + `Retry-After` (table
`admin_attempts`, empreinte SHA-256 salée/jour/`ADMIN_TOKEN`, purgée à 24 h) ; (8) rotation :
`npx wrangler@4.168.0 secret put ADMIN_TOKEN` (nouveau `openssl rand -hex 32`), effet immédiat,
sessions invalidées ; jeton conservé par le propriétaire dans un gestionnaire de mots de passe ;
procédure dans `worker/README.md` ; (9) XSS : la page n'utilise que `textContent`/`value` pour les
données D1, CSP §6, texte brut stocké/renvoyé (inchangé) ; (10) `Cache-Control: no-store` déjà posé
par le Worker, page HTML statique sans donnée sensible.

## 4. Contrat API (Worker)

Routes admin protégées par `Authorization: Bearer <ADMIN_TOKEN>`, réponses JSON sauf `204`, erreur
uniforme `{"error":"<français>"}`. Matching : `/admin/comments/pages` avant `/admin/comments/:id`.

| Méthode | Chemin | Rôle | Codes |
|---|---|---|---|
| `GET` | `/admin/comments` | liste paginée/filtrée/recherchée | 200, 400, 401, 403, 429, 503, 500 |
| `GET` | `/admin/comments/pages` | facettes des pages (filtre) | 200, 401, 403, 429, 503, 500 |
| `PATCH` | `/admin/comments/:id` | édition + masquage/affichage | 200, 400, 401, 403, 404, 413, 415, 429, 503, 500 |
| `DELETE` | `/comments/:id` | suppression (existant) | 204, 400, 401, 403, 404, 500 |
| `OPTIONS` | `*` | préflight CORS (+ PATCH) | 204 |

**`GET /admin/comments`** — query : `page` (chemin exact via `normalizePage`, optionnel), `state`
(`all` défaut | `visible` | `hidden`), `q` (1-100 car., `%`/`_` échappés, `LIKE` sur `author` et
`message`), `limit` (1-100, défaut **25**), `offset` (≥ 0, défaut 0), `sort`
(`created_at` défaut | `updated_at`), `order` (`desc` défaut | `asc`) ; invalide → `400`. Pagination
**offset** retenue (volume faible, besoin de « page X sur Y » et du total ; le keyset est rejeté :
pas de total ni de saut de page direct). Défaut : plus récents d'abord (`created_at DESC, id DESC`). Réponse : `{"comments":[{"id":42,
"page":"/mon-skyblog/livre-d-or","author":"Cointreau","message":"Texte brut…",
"created_at":1765000000000,"updated_at":1765000900000,"edited_at":1765000900000,
"hidden":false}],"total":137,"limit":25,"offset":0}` — `total` = `COUNT(*)` mêmes filtres
(pagination), `hidden` booléen, dates en epoch ms, message complet renvoyé (`limit ≤ 100` borne la
taille).

**`GET /admin/comments/pages`** — `{"pages":[{"page":"/mon-skyblog/livre-d-or","total":120,
"visible":118,"hidden":2,"last_created_at":1765000000000}]}`, triées par dernière activité ; alimente
le `<select>` de filtre (valeurs issues de la base, donc valides).

**`PATCH /admin/comments/:id`** — `Content-Type: application/json` (sinon `415`), corps ≤ 10 000
caractères (`413`, comme le POST), objet JSON, au moins un champ parmi `author`, `message`, `hidden`,
tout autre champ (dont `page`) → `400`. Règles **identiques au POST public**
([`worker/src/validate.js`](../worker/src/validate.js)) : `validateAuthor` (2-40, sans contrôles),
`validateMessage` (2-2 000, contrôles retirés sauf `\t`/`\n`), `countLinks ≤ 2` ; `hidden` booléen
strict. `updated_at = Date.now()` à chaque modification réelle ; `edited_at` **seulement** si
`author`/`message` change ; PATCH sans changement réel → `200` sans toucher aux dates ; `404` si id
inconnu ; réponse `{"comment":{"…même forme que la liste…"}}`. Masquage via `{"hidden":true|false}`
(idempotent) plutôt que des routes dédiées : moins de surface. Pas de Turnstile/honeypot côté admin
(le jeton remplace l'anti-robot). Dernière écriture gagnante (utilisateur unique, pas d'`If-Match`).

**`DELETE /comments/:id`** — contrat existant conservé ; seule évolution : le contrôle d'`Origin`
s'applique aussi à cette route.

**Endpoints publics** : `GET /comments?page=…` et `POST /comments` **strictement inchangés** (tri
ascendant, `hidden = 0` seulement). Les routes admin n'exposent jamais les masqués en public ;
`Comments.astro` n'est pas modifié.

## 5. Données et migration D1

`worker/migrations/0002_admin_moderation.sql` :

```sql
ALTER TABLE comments ADD COLUMN updated_at INTEGER;  -- NULL = jamais modifié (lignes existantes)
ALTER TABLE comments ADD COLUMN edited_at INTEGER;   -- NULL = texte jamais édité
CREATE INDEX IF NOT EXISTS idx_comments_created ON comments (created_at DESC, id DESC);
CREATE INDEX IF NOT EXISTS idx_comments_hidden ON comments (hidden, created_at DESC);
CREATE TABLE IF NOT EXISTS admin_attempts (
  ip_hash TEXT PRIMARY KEY, window_start INTEGER NOT NULL, failures INTEGER NOT NULL);
CREATE INDEX IF NOT EXISTS idx_admin_attempts_window ON admin_attempts (window_start);
```

`updated_at` sert l'indicateur « modifié » et le tri secondaire ; `edited_at` distingue une édition
d'un simple masquage ; `moderated_at` **rejeté** (redondant avec `hidden` + `updated_at`, minimisation
RGPD). `idx_comments_created` sert la liste globale (l'index `idx_comments_page` commence par `page`) ;
`idx_comments_hidden` sert le filtre d'état ; la recherche `LIKE '%q%'` scanne (borné : quelques
milliers de lignes, quota D1 5 M lectures/jour). `admin_attempts` = compteur anti-bruteforce minimal
(empreinte seule), purgé à 24 h comme `rate_limits`.

**Idempotence** : SQLite n'a pas `ADD COLUMN IF NOT EXISTS` ; l'idempotence vient du registre de
migrations Wrangler (`d1_migrations`), le workflow [`deploy-worker.yml`](../.github/workflows/deploy-worker.yml)
appliquant `d1 migrations apply … --remote` avant déploiement ; les `CREATE … IF NOT EXISTS` rendent
index/table rejouables après échec partiel. Si échec après un `ADD COLUMN` sans mise à jour du
registre : vérifier `PRAGMA table_info(comments)` via `d1 execute` et appliquer le reste manuellement
(procédure documentée). **Avant production** :
`npx wrangler@4.168.0 d1 export mon-skyblog-comments-eu --remote --output backup-avant-0002.sql`.

**Backfill** : aucun ; `NULL` = « jamais modifié », l'API renvoie `null`, l'UI affiche « — ». Le `POST`
public renseigne désormais `updated_at = created_at` (tri admin correct) sans exposer ces colonnes
(SELECT explicite conservé). Le Cron Trigger existant purge aussi `admin_attempts > 24 h`.

## 6. Frontend (Jaina)

Fichiers : `src/pages/admin/commentaires/index.astro` (HTML propre, sans `BaseLayout` pour ne pas
charger le thème public), `src/scripts/admin-commentaires.ts` (logique DOM, bundlée par Astro, zéro
CDN), `src/styles/admin-commentaires.css` ; lien ajouté dans `src/pages/admin/index.astro`. Origine API
via `commentsApi` (`src/config/site.ts`, `PUBLIC_COMMENTS_API`) ; si vide, message « API des
commentaires non configurée » et aucune requête. Liens via `withBase`.

**Structure** : en-tête (titre, retour `/admin/`, état de session + « Fermer la session ») ; filtres
(select Page issu de `/pages`, select État « Tous/Visibles/Masqués », recherche « Rechercher (pseudo
ou message) », « Filtrer », « Réinitialiser ») ; tableau ; pagination (« Précédent / Page X sur Y /
Suivant ») ; zone de statut `role="status"` `aria-live="polite"` ; deux `<dialog>` natifs. Colonnes FR :
**Date**, **Page**, **Pseudo**, **Message** (clamp 2 lignes, complet dans le dialogue), **État** (badge
Visible/Masqué), **Modifié** (`edited_at` sinon « — »), **Actions** (Modifier, Masquer/Afficher,
Supprimer). Défaut « Plus récents d'abord », bascule « Plus anciens d'abord », 25/page.

**Édition** : dialogue modal (retenu plutôt que l'inline : aucun décalage de mise en page, focus piégé
natif via `<dialog>`, une seule édition à la fois ; l'inline est rejeté) avec Pseudo (2-40) + Message
(textarea 2-2000, compteur) ; validation client alignée sur le Worker ; `PATCH` avec **seuls les
champs modifiés** ; « Enregistrer » / « Annuler » ; `Échap` ferme sans sauver ; focus rendu au bouton
« Modifier » de la ligne après succès. **Masquer/Afficher** : direct (réversible, sans confirmation) →
`PATCH {"hidden":…}` → re-fetch + annonce. **Supprimer** :
toujours un dialogue « Supprimer définitivement ce message ? Cette action est irréversible. » (focus
initial « Annuler ») puis `DELETE`. Après toute action : re-fetch de la page courante ; page vide avec
`offset > 0` → page précédente.

**États** : chargement (« Chargement des commentaires… », `aria-busy="true"`, boutons désactivés) ;
vide (« Aucun commentaire pour ces filtres. » + « Réinitialiser ») ; erreur réseau/API
(« Commentaires indisponibles : {message} » + « Réessayer ») ; `401` → portail « Jeton refusé… » ;
`429` → « Trop de tentatives, réessayez dans {Retry-After} s. » ; `503` → « Administration non
configurée côté Worker. ». Les messages viennent du JSON `{error}` via `textContent`.

**Accessibilité** : `<table>` sémantique (`<caption>` masqué, `<th scope="col">`), noms accessibles des
boutons incluant auteur+date (« Masquer le message de Cointreau du 10/12/2026 »), dialogues natifs
(focus piégé, `Échap`, `aria-labelledby`), focus visible, clavier complet, cibles ≥ 44 px, contrastes
AA ; palette crème/bordeaux du site sans importer `skyblog.css` (polices système, cadre `ridge`, aucun
`@font-face`). Responsive : filtres empilés, tableau dans un conteneur `overflow-x:auto`
`tabindex="0"` `role="region"` `aria-label="Tableau des commentaires (défilement horizontal)"` ; aucun
débordement de page à 320/375 px.

**CSP** (meta, GitHub Pages n'ayant pas d'en-têtes) :

```text
default-src 'self'; script-src 'self'; style-src 'self'; img-src 'self';
connect-src 'self' <origine Worker>; form-action 'self'; base-uri 'none'; object-src 'none'
```

plus `<meta name="referrer" content="no-referrer">`. Aucun script/style inline. Limite acceptée :
`frame-ancestors` ignoré en meta et pas de `X-Frame-Options` sur GitHub Pages ; stockage partitionné
en iframe et aucune action destructive sans dialogue (clickjacking limité, §10).

## 7. Tests et recette

**Tests Worker** (`node --test worker/test`, entrée `worker/test/index.js`) — nouveau
`worker/test/admin.test.mjs` : appeler le `fetch` exporté avec un faux binding `DB`
(`prepare/bind/all/first/run` stubbés, zéro dépendance ajoutée) pour couvrir : `401` sans/mauvais
jeton, `503` si `ADMIN_TOKEN` absent ; `GET /admin/comments` (défauts, filtres page/état/recherche
échappée, `limit`/`offset`/`total`, tri) ; `/admin/comments/pages` ; `PATCH` (pseudo, message,
masquage, `400` validation/champ inconnu, `413`, `415`, `404`) ; `DELETE` ; `403` origine refusée ;
PATCH dans les méthodes CORS ; helpers purs extraits et testés (`parseAdminQuery`, `escapeLike`,
`shouldThrottle`). Tests pure-function existants conservés ; `node --check` sur les sources.

**Recette locale** (`wrangler dev`, D1 locale, migrations `--local`) : curl `GET` liste avec/sans
jeton, filtres, `PATCH` message+hidden, `DELETE`, puis vérifier que `GET /comments` public reflète
édition/masquage/suppression. Sécurité : `401` générique, 5 échecs → `429`, préflight `OPTIONS` avec
PATCH, aucun jeton dans les logs/réponses, `grep -R "ADMIN_TOKEN" dist/ src/` vide côté site.

**Checklist navigateur** : portail (mauvais/bon jeton), liste triée, filtres, recherche, édition
(valide/invalide), masquage → disparition publique → réaffichage, suppression confirmée, expiration
de session (DevTools), déconnexion, responsive 320/375/1280 px, clavier seul, lecteur d'écran
(tableau + statuts), console sans erreur, aucun jeton dans URL/historique. **Build** : `npm run build`
vert ; `dist/admin/commentaires/index.html` présent (`noindex`, CSP, aucun jeton) ; pages publiques
identiques ; nombre de pages +1 (mention README).

## 8. Impacts documentation

- `README.md` : section « Commentaires anonymes » → « Modérer depuis l'administration » (URL, jeton,
  rotation, édition/masquage/suppression) ; secret `ADMIN_TOKEN` : rôle étendu.
- `worker/README.md` : §6 « Modération (admin) » avec endpoints, exemples `curl`, rotation du jeton,
  note migration `0002`.
- `src/pages/confidentialite.astro` : mentionner que le webmaster peut **éditer ou masquer** un
  message pour la modération (conservation jusqu'à suppression).
- `docs/PLAN.md` et `BACKLOG.md` : journal et statut P3-T4 (lead). Ce document reste la source de
  vérité ; les écarts sont consignés ici en révision, pas dans le code.

## 9. Critères d'acceptation binaires

| # | Critère | Méthode |
|---|---|---|
| CA1 | `npm run build` vert ; `dist/admin/commentaires/index.html` existe (`noindex`, CSP, **aucun** jeton) ; pages publiques sans régression. | build + grep |
| CA2 | Lien vers `/admin/commentaires/` depuis `/admin/` ; aucun lien public (nav, footer, sitemap) ; `noindex`. | HTML buildé |
| CA3 | Sans jeton, aucune requête API ; mauvais jeton → `401` géré + effacement ; session 30 min glissante ; expiration/déconnexion → portail ; jeton absent des URL, logs, HTML, réponses. | DevTools + inspection |
| CA4 | Liste 25 plus récents, `total` cohérent, pagination, filtres page/état, recherche (`%`/`_` littéraux) ; invalide → `400` ; tri croissant/décroissant. | tests + manuel |
| CA5 | Édition pseudo/message avec validation identique au POST, `400` explicite ; message édité visible immédiatement en public ; `edited_at` renseigné. | tests + manuel |
| CA6 | Masquer/afficher : effet public immédiat, badge d'état, réversible et idempotent ; `hidden` visible seulement dans l'admin. | tests + manuel |
| CA7 | Suppression : jamais sans dialogue de confirmation ; `204`, ligne retirée ; `404` géré ; absent du public. | tests + manuel |
| CA8 | `401` générique, `503` sans `ADMIN_TOKEN`, comparaison à temps constant, en-tête jamais journalisé/renvoyé ; CORS `PATCH`+`Authorization`, `403` origine inconnue, `no-store`/`Vary: Origin` conservés ; aucun secret au dépôt/bundle. | tests + revue |
| CA9 | 5 échecs/10 min → `429` + `Retry-After` ; empreinte SHA-256 seule purgée à 24 h ; succès remet le compteur à zéro. | tests + SQL |
| CA10 | `0002` s'applique sur base vierge et existante (registre) ; colonnes/index/`admin_attempts` présents ; GET/POST publics non régressés. | migrations + tests |
| CA11 | Tableau sémantique, dialogues clavier/`Échap`, focus rendu, annonces `aria-live`, contrastes AA, états chargement/vide/erreur, aucun débordement horizontal à 320/375/1280 px. | audit + captures |
| CA12 | `<script>alert(1)</script>` et `<img onerror=…>` s'affichent littéralement (texte), aucun nœud HTML/script créé ; CSP bloque l'inline ; aucun `innerHTML` dans le nouveau code. | test + revue |
| CA13 | `node --test worker/test` vert (dont `admin.test.mjs`), `node --check` OK, `wrangler deploy --dry-run` OK ; procédure curl reproduite dans `worker/README.md`. | locale |
| CA14 | README, `worker/README.md`, page Confidentialité à jour ; doc figé sans « à décider » ; aucun commit par les agents. | revue PO |

## 10. Découpage, risques, hors périmètre

| Qui | Tâche | Write scope | Dépendance |
|---|---|---|---|
| **Thrall** | Migration 0002, routes admin + auth + throttle, validation, tests, `worker/README.md` | `worker/**` | Spec figée |
| **Jaina** | Page `/admin/commentaires/`, script TS, CSS, lien `/admin/`, README section admin (avec le PO) | `src/pages/admin/commentaires/**`, `src/scripts/admin-commentaires.ts`, `src/styles/admin-commentaires.css`, `src/pages/admin/index.astro` | Contrat §4 (mock possible) ; recette réelle après Thrall |
| **Frostmourne** | Revue binaire CA1-CA14, README/confidentialité, verdict | docs | Thrall + Jaina |
| **Arthas** | BACKLOG P3-T4 (déjà ajouté), intégration, commit | `BACKLOG.md`, commit | Tout |

**Risques** : (1) jeton dans un navigateur compromis ou origine partagée `<compte>.github.io`
(plusieurs Pages du même compte partagent `sessionStorage`) → expiration courte, jeton limité à la
modération (pas d'écriture Git), rotation ; (2) clickjacking faute d'en-têtes GitHub Pages → stockage
partitionné, aucune action sans dialogue, limite assumée ; (3) `LIKE` coûteux si dizaines de milliers
de messages → pagination bornée, FTS5 en évolution hors périmètre ; (4) `ALTER TABLE` non rejouable à
la main → registre Wrangler + export D1 préalable ; (5) édition concurrente écrasée (dernière écriture
gagnante) → un seul utilisateur ; (6) jeton perdu → rotation obligatoire.

**Hors périmètre** : modération a priori, réponses du webmaster, e-mails/notifications,
multi-utilisateurs/rôles, audit persistant, soft-delete/restauration (`hidden` couvre le masquage
réversible, la suppression est définitive), purge automatique des masqués, Turnstile côté admin.

**À arbitrer par le propriétaire** (2 décisions produit, défauts proposés) :
1. **Marquage public des messages édités** : défaut = remplacement silencieux, aucune mention
   « modifié par le webmaster » sur le site. Variante : mention publique « modifié » (impact :
   `Comments.astro` + champ renvoyé par le GET public).
2. **Conservation des masqués** : défaut = conservés jusqu'à suppression manuelle (comportement
   actuel). Variante : purge automatique après 90 jours (Cron Trigger + requête de purge, révision de
   ce document).
