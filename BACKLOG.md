# BACKLOG — Mon Skyblog

> Document vivant de pilotage. La source de vérité du contenu reste le dépôt Git.
> Dernière mise à jour : **10/12/2026** — décisions de cadrage et renommage de l'équipe validés par le propriétaire.

## Équipe

| Nom | Fonction |
|---|---|
| **Arthas** | **(Lead / orchestrateur — agent racine)** — orchestration des chantiers, priorisation globale, délégation aux agents, arbitrage et revue finale. |
| **Frostmourne** | **(Product Owner / bras droit d'Arthas)** — cadrage produit, specs, revue de code et de rendu, tenue du BACKLOG. |
| **Thrall** | **(Développeur)** — fonctionnel Astro/Worker/D1, CI, sécurité, tests, documentation technique. |
| **Jaina** | **(Artiste / Dev Front)** — direction artistique rétro, CSS/UX, accessibilité, performance, cohérence visuelle. |

Les noms ci-dessus sont utilisés dans les specs, les délégations et les comptes rendus. Frostmourne
(PO) ne code pas : il spécifie, relit et valide ; Arthas (lead) orchestre, arbitre et valide ;
Thrall et Jaina implémentent.

## 1. Vision et contraintes

Journal rétro « Skyblog 1990-2000 » statique, édité via Decap CMS, déployé sur GitHub Pages.
L'esthétique old-school est une exigence ; les technologies modernes sont autorisées si elles
restent sobres, gratuites et maintenables.

Contraintes :

- **100 % cloud** : Codespaces, GitHub, services gratuits ; aucune installation locale.
- **GitHub Pages** : pas de serveur classique ; le site reste statique.
- **Decap CMS** : interface d'édition du contenu.
- **Budget 0 €** : free tiers uniquement ; aucun service payant sans décision explicite.
- **RGPD** : minimisation, information, effacement, sous-traitants documentés.
- **Accessibilité** : le style rétro ne justifie aucune régression (contrastes, clavier, WCAG 2.2.2).
- **Traçabilité** : chaque décision est consignée ici.

## 2. Décisions validées (25/11/2026)

| ID | Décision | Justification | Conséquence |
|---|---|---|---|
| **D-01** | Le JavaScript est autorisé pour les fonctionnalités ; le contenu reste lisible sans JS autant que possible. | Le propriétaire privilégie le rendu old-school, pas les technologies. | La promesse « zéro JS public » du README/PLAN est remplacée par « JS minimal et documenté ». |
| **D-02** | Images : couverture **et** images dans le corps via l'éditeur Markdown de Decap. La couverture doit apparaître sur la page article. | Demande explicite ; le support existait à moitié. | Ajout de `coverAlt` / `coverCaption`, affichage de la couverture, styles `.prose img`, aide dans le CMS. |
| **D-03** | Commentaires d'articles et livre d'or : **Giscus rejeté** (compte GitHub obligatoire). Remplacé par un module **anonyme** maison (D-09). | Critère produit non négociable : aucun compte visiteur. | Giscus retiré ; nouveau module partagé articles + livre d'or. |
| **D-04** | Compteur : **GoatCounter** hébergé (gratuit, sans cookie, serveurs UE). | Le plus simple et le plus privacy-friendly ; le propriétaire fait confiance au PO. | Le script de comptage est chargé sur toutes les pages publiques (total site-wide) ; le widget de l'accueil affiche le total. Le chiffre affiché est mis en cache **4 h**. Si l'instantanéité devient exigence, basculer sur Cloudflare Worker + D1 (P2-bis). |
| **D-05** | Galerie : **upload admin uniquement** via Decap, page `/galerie/`. | « J'upload moi-même » ; évite l'upload public et ses abus. | GIF seuls, sans texte, sans bordure, sans contrôle pause/stop — choix explicite du propriétaire, non-conformité WCAG 2.2.2 assumée pour les GIFs animés. |
| **D-06** | RGPD : page `/confidentialite/`, règles de modération, contact dédié à créer. | Obligation d'information ; données chez GitHub Pages/GoatCounter/Cloudflare. | Le contact email reste une action ouverte ; la page est publiée avec un canal provisoire. |
| **D-07** | Budget 0 € ; free tiers. | Contrainte forte. | Aucun service payant sans validation. |
| **D-08** | Pas de modération a priori sur les commentaires. | « Quitte à pas mettre de modération (sauf antispam) ». | Publication immédiate ; suppression a posteriori via l'endpoint admin. |
| **D-09** | Commentaires anonymes : **Cloudflare Worker + D1 + Turnstile**, déployé par **GitHub Actions**. Pseudo + message, pas d'email ; Turnstile interaction-only ; messages conservés jusqu'à suppression ; anti-spam par Turnstile + honeypot + rate limit. | Seule option gratuite, anonyme et pérenne après l'échec de Giscus ; Cusdis est déprécié/archivé, Disqus est écarté. | Le code Worker et le schéma D1 vivent dans le repo ; secrets dans Cloudflare/GitHub ; page confidentialité à mettre à jour. |

## 3. Backlog priorisé

| ID | Lot | Priorité | Statut | Responsable | Critères d'acceptation |
|---|---|---|---|---|---|
| **P1-T1** | Images éditoriales : couverture sur la page article, `coverAlt`, `coverCaption`, styles des images Markdown, aide CMS. | P1 | Fait (revue OK) | Développeur + Artiste | `/blog/test/` affiche la couverture ; image inline rendue avec le bon base path ; `alt` présent ; build OK. |
| **P1-T2** | Galerie de GIF admin-only : collection Decap, page `/galerie/`, GIF seuls, état vide. | P1 | Fait (revue OK) | Développeur + Artiste | Upload via `/admin/` visible sur `/galerie/` ; aucun texte/bordure/contrôle ; responsive ; build OK. |
| **P3-T1** | Worker commentaires : API D1/Turnstile, migrations, tests, workflow de déploiement. | P3 | Code prêt (revue OK) | Développeur backend | `GET`/`POST`/`DELETE`, CORS, validation, Turnstile, rate limit, cron de purge RGPD, tests `node --test` 20/20, aucun secret. |
| **P3-T2** | Frontend commentaires : formulaire anonyme, liste, Turnstile, CSP, pages article + `/livre-d-or/`. | P3 | Code prêt (revue OK) | Développeur frontend + Artiste | Pseudo + message, publication immédiate, fallback si API non configurée, a11y, aucun `innerHTML` visiteur, Turnstile compact. |
| **P3-T3** | Mise en service Cloudflare : D1 UE, Turnstile, secrets, variables GitHub, déploiement Worker. | P3 | Fait (test navigateur OK) | PO + propriétaire | Worker déployé, D1 migrée, secrets et variables définis, formulaire en ligne, publication testée. |
| **P3-T4** | **Back-office commentaires** : tableau de gestion depuis la vue `/admin/` (lister, filtrer par page/état, rechercher, éditer pseudo et message, masquer/afficher, supprimer avec confirmation), protégé par `ADMIN_TOKEN` ; specs détaillées dans [`docs/admin-commentaires.md`](docs/admin-commentaires.md). | P3 | Specs prêtes (rev. 1) — à implémenter après validation propriétaire | Frostmourne (PO) + Thrall (Dev) + Jaina (Artiste) | Specs validées par le propriétaire ; tableau accessible depuis `/admin/` ; endpoints admin protégés et limités en débit ; édition et masquage effectifs ; aucune exposition publique ni fuite de secret ; build OK. |
| **P2-T1** | Compteur GoatCounter réel, remplaçant le `1337` factice ; script global site-wide. | P2 | Fait (compteur actif) | Développeur + Artiste | Site `skyblog-cointroh` activé, `count.js` global, widget accueil, cache 4 h documenté. |
| **P4-T1** | Page `/confidentialite/` + lien footer + règles de modération. | P4 | Code prêt — contact email à créer | Développeur + Artiste | Données commentaires, Cloudflare/D1, durées, droits, contact ; lien dans le footer. |
| **P4-T2** | Documentation : README, PLAN, guide Worker, GoatCounter, exceptions JS/réseau. | P4 | Fait (revue OK) | PO + Développeur | Docs alignées sur le comportement réel ; setup reproductible. |
| **P5-T1** | Flux RSS. | P5 | À faire | Développeur | `/rss.xml` valide, `<link rel="alternate">`, aucun JS. |
| **P5-T2** | Blogroll / liens amis. | P5 | À faire | Artiste + Développeur | Page, catégories, liens externes `rel`, cohérence rétro. |
| **P5-T3** | Page « Qui suis-je » / fiche profil. | P5 | À faire | Artiste | Contenu, avatar pixel, accessibilité. |
| **P5-T4** | Archives par année/mois. | P5 | À faire | Développeur | Pages statiques, navigation ; utile à partir de ~10 articles. |
| **P5-T5** | Easter egg 404 / Konami. | P5 | À faire | Artiste | Optionnel, fallback no-JS, pas de régression. |
| **P5-T6** | Lecteur MIDI. | P5 | Bloqué | — | Droits musicaux, autoplay, mute, accessibilité : à ne pas faire sans fichiers libres. |

### P2-bis (option, non engagée)

Compteur **Cloudflare Worker + D1** : incrément instantané, contrôle total, toujours gratuit.
Plus de code et de maintenance (D1, déploiement, rate limit, RGPD). À activer seulement si le cache
4 h de GoatCounter n'est pas acceptable.

## 4. Questions ouvertes / actions humaines

- [x] **Ressources Cloudflare** : D1 `mon-skyblog-comments-eu` (EEUR), Worker
      `mon-skyblog-comments`, widget Turnstile, secrets `TURNSTILE_SECRET` et `ADMIN_TOKEN`.
- [x] **Secrets/variables GitHub** : `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`,
      `COMMENTS_API`, `TURNSTILE_SITE_KEY`, `D1_DATABASE_ID` ; Worker déployé et formulaire en ligne.
- [x] **Tester en navigateur** : publication réelle avec Turnstile, affichage du message, rate limit.
- [x] **Régénérer les secrets exposés dans le chat** (token API Cloudflare, secret Turnstile) : rotation
      effectuée et service revérifié.
- [x] **Site GoatCounter** `skyblog-cointroh` activé, compteur public autorisé, collectes
      optionnelles désactivées, variable `GOATCOUNTER_CODE` définie et site redéployé.
- [ ] **Créer l'adresse email de contact** pour les demandes RGPD et la renseigner dans
      `src/config/site.ts` (`contactEmail`).
- [ ] Décider si les **URLs externes** de GIF sont autorisées dans la galerie (upload seul pour l'instant).
- [ ] **P3-T4 — marquage des messages édités** : afficher ou non une mention publique « modifié par le webmaster » (défaut proposé : remplacement silencieux).
- [ ] **P3-T4 — conservation des commentaires masqués** : garder jusqu'à suppression manuelle (défaut proposé) ou purge automatique après 90 jours.

## 5. Journal des itérations

| Date | Événement |
|---|---|
| 25/11/2026 | Cadrage initial, matrices d'options, validation du backlog. |
| 25/11/2026 | Discussions GitHub activées sur le dépôt (prérequis Giscus). |
| 25/11/2026 | Implémentation P1/P2/P3/P4 (images, galerie, Giscus, GoatCounter, confidentialité). |
| 25/11/2026 | Revue PO : build 10 pages OK ; couverture `/blog/test/` et image inline vérifiées sous `/mon-skyblog` ; carte de galerie temporaire testée puis retirée ; compteur corrigé en script global ; thème Giscus rétro branché. |
| 25/11/2026 | Commit `709e7a9`, push sur `main`, déploiement GitHub Pages **réussi** ; pages `/livre-d-or/`, `/galerie/`, `/confidentialite/` et `/giscus-theme.css` en ligne. |
| 25/11/2026 | **Giscus retiré** : le propriétaire refuse le compte GitHub obligatoire. Commentaires momentanément fermés ; aucune solution de remplacement codée sans accord (D-09). Discussions GitHub désactivées (aucune discussion créée). |
| 25/11/2026 | **D-09 acceptée** : Worker Cloudflare + D1 + Turnstile, GitHub Actions, pseudo + message, Turnstile interaction-only, conservation jusqu'à suppression. Implémentation backend/frontend en cours. |
| 25/11/2026 | Worker, migrations, tests (20/20), cron de purge RGPD des hashes d'IP, formulaire frontend, CSP, confidentialité et docs livrés et revus. Restent la création des ressources Cloudflare et la recette navigateur. |
| 25/11/2026 | Commit `64e003d`, push sur `main`, déploiement Pages **réussi**. |
| 25/11/2026 | Configuration Cloudflare effectuée : D1 `mon-skyblog-comments-eu` en EEUR, Worker déployé, secrets `TURNSTILE_SECRET`/`ADMIN_TOKEN`, variables GitHub, `COMMENTS_API` défini, Pages redéployé ; formulaire live. |
| 25/11/2026 | Recette navigateur validée par le propriétaire et rotation des secrets exposés effectuée. Commentaires anonymes pleinement opérationnels. |
| 25/11/2026 | GoatCounter `skyblog-cointroh` activé et redéployé : `count.js` global, widget accueil, endpoint `TOTAL.json` à 200. |
| 25/11/2026 | Galerie épurée à la demande du propriétaire : GIF seuls, sans titre/description/texte/bordure, sans contrôle pause/stop ni JavaScript. Non-conformité WCAG 2.2.2 assumée et documentée. |
| 25/11/2026 | Équipe nommée : **Arthas** (Product Owner), **Thrall** (Développeur), **Jaina** (Artiste / Dev Front). |
| 10/12/2026 | Retours du propriétaire appliqués : marque « L'antre », tagline et intro remplacées, profil « Cointreau », menu masqué (composant conservé, import commenté), contrôle de pause du marquee retiré, teaser du livre d'or réduit à un lien, webring et badges retirés de l'accueil, billets de démonstration supprimés. Diagnostic compteur : GoatCounter est bloqué par les listes anti-traceurs (EasyPrivacy) — aide ajoutée dans le widget et documentée. |
| 10/12/2026 | Compteur « Visiteurs » refondu par l'équipe (Frostmourne/Thrall/Jaina) : compteur « nu » (plus aucun libellé ni note sous les chiffres), repli statique `001337` non actualisé quand GoatCounter est bloqué (bloqueur de pub, hors-ligne, JS désactivé) sans message visible, habillage rétro 2000 Frutiger Aero (verre glossy, dégradés aqua/vert, reflets, bulles). Spec, contrat DOM et revue PO dans `docs/compteur-frutiger-aero.md`. |
| 10/12/2026 | **Renommage de l'équipe** : Arthas devient lead/orchestrateur, l'agent PO Arthas devient **Frostmourne** (product owner, bras droit d'Arthas) ; Thrall et Jaina inchangés. L'historique ci-dessus est conservé tel quel. |
| 10/12/2026 | **Besoin propriétaire** : tableau de gestion des commentaires depuis la vue `/admin/` (vérifier, éditer, masquer, supprimer). Ligne de backlog **P3-T4** ajoutée ; specs confiées à **Frostmourne** (PO) → `docs/admin-commentaires.md` (rev. 1 : page dédiée `/admin/commentaires/`, jeton en sessionStorage 30 min glissante, endpoints admin `GET /admin/comments`, `GET /admin/comments/pages`, `PATCH /admin/comments/:id`, migration `0002`). |

## 6. Règles de travail

- Le PO ne code pas : il spécifie, délègue, relit les fichiers et rend un verdict binaire.
- Revue par référence : inspection du code et build, jamais un simple résumé d'agent.
- Garde-fou : après 3 rejets consécutifs sur une tâche, arrêt et rapport de blocage.
- Aucun secret dans le dépôt : le code GoatCounter est public ; les secrets restent dans les
  services/Actions.
