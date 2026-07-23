---
title: "Wiki public du guide de migration Arch — Astro Starlight sur GitHub Pages"
type: brainstorm
date: 2026-06-02
participants: [titux, Claude]
related:
  - source du contenu : ~/migration-backup/docs/ (guide + substrat, hors archives/)
  - destination-vitrine future (hors périmètre) : ~/webdev/labo/20260510-lgdweb-hub/
  - doctrine labo : ../CLAUDE.md, ../docs/workflow.md
---

# Wiki public du guide de migration Arch — Astro Starlight sur GitHub Pages

## Problem Statement

Publier le dossier `docs/` de la migration (Arch → BTRFS + station tiling), **et seulement
`docs/`**, comme un **site statique navigable sur GitHub Pages**, qui se **rebuild/déploie au
push** (commit → push → GitHub Action → visible au refresh).

Hiérarchie des buts, dans l'ordre (acté avec l'utilisateur — si arbitrage, le premier gagne) :

1. **Premier et raison d'être — sa référence à lui.** Il s'apprête à migrer sa **machine de dev
   principale** ; le guide est l'outil qu'il suivra, consultable depuis n'importe quel appareil.
   Le wiki existe d'abord pour ça.
2. **Bonus — utile à d'autres.** Quelqu'un qui veut moderniser un Arch ancien, ou qui tombe
   dessus par curiosité, peut s'en servir (le guide est déjà écrit « indépendamment du matériel »).
3. **Bonus — vitrine** de la méthode (le ch.13 « workflow IA » est une signature), à relier
   plus tard au futur hub `lgdweb.fr`.
4. **Apprentissage explicite — GitHub Pages.** Apprendre enfin à s'en servir fait partie du but.

Le wiki est un **projet à part entière**, autonome. Pas un module à greffer dans autre chose.

## Context

Sonde du terrain effectuée pendant le brainstorm :

- **Le contenu existe et il est soigné.** `~/migration-backup/docs/` contient :
  - `guide/` — **13 chapitres numérotés + 2 annexes** (~1950 lignes), gabarit constant
    *Objectif → Procédure (ancrée doc officielle) → Décisions & pourquoi → Pièges*, **ordre de
    lecture linéaire assumé**, liens croisés. C'est le cœur public.
  - **Substrat** (`brainstorms/ findings/ plans/ solutions/ stories/ adr/`) — **38 fichiers**,
    sortie du toolkit harness. Le cambouis du processus.
  - `archives/` — premiers journaux bruts (faits par un agent web sans accès machine), **jamais
    publics**, potentiellement personnels/fuyants. **Hors `docs/`, hors périmètre.**
- **Sécurité — rien ne fuit à première vue.** Grep sur tout `docs/` : aucune IP publique, clé,
  token, email/hostname perso, y compris dans les findings réseau/sécurité. Le substrat est écrit
  aussi proprement que le guide. (Caveat : grep ≠ preuve ; vérif chemins/configs à refaire avant
  le push réel, mais pas de bombe évidente.)
- **Stack de l'utilisateur :** Astro = terrain connu (2 projets Astro), Vite/React au quotidien,
  **runtime `bun`** (ADR-0006 du guide lui-même). Contrainte dure : **JS/TS/Node uniquement** —
  pas de Python/Java/Ruby. **Déteste npm, Vue, Next.**
- **Le hub `lgdweb-hub` (Vite+React+Hono+Docker, auto-hébergé sur `lgdweb.fr`) est WIP**, prévu
  en 3 projets distincts, pas encore complètement pensé. → écarté comme destination.
- **Le contenu n'a pas d'historique Git** dans `migration-backup/` ; c'est un « laboratoire »
  monté en parallèle de la vraie migration.

## Chosen Approach

**Astro Starlight, site statique autonome, déployé sur GitHub Pages via GitHub Actions, toolchain
`bun` de bout en bout.**

- Le **guide est le héros** : sa table d'ordre de lecture devient la sidebar principale.
- Le **substrat est publié en « Coulisses / journal »** : sections de sidebar clairement
  étiquetées et subordonnées. Cohérent avec « tout `docs/` public » *et* avec l'ordre linéaire du
  guide — et ça transforme le cambouis en **preuve vivante** de la méthode du ch.13 (atout vitrine).
- **`archives/` exclu par construction.** Mentionnable au pire, jamais de lien explicite.
- **Source de vérité : le projet.** On **copie** `docs/` une fois dans le repo du projet ; ensuite
  on édite/push/déploie depuis le projet. Pas de sync. `migration-backup/` sera supprimé ou archivé
  plus tard. Une seule copie → zéro divergence.

## Why This Approach

Ce qu'elle optimise : **simplicité de mise en place + autonomie de mise à jour + sur-stack**, en
servant d'abord le but n°1 (référence perso utilisable vite, indépendante du hub).

- **Astro = courbe d'apprentissage ~0** sur le framework → le budget d'apprentissage va
  entièrement à **GitHub Pages** (but explicite n°4).
- **Starlight est un framework *docs* dédié** : sidebar = ordre de lecture, recherche **Pagefind**
  intégrée (FR OK), dark mode, mobile, deux niveaux guide/coulisses natifs. Rien à bricoler.
- **`bun create astro` + GH Action `setup-bun`** : zéro npm, respecte la contrainte dure.
- **Réversible et découplé** : autonome aujourd'hui, simplement *lié* depuis `lgdweb.fr` plus tard
  si le hub se concrétise. On ne couple pas la vie du wiki à un projet inachevé.

Alternatives rejetées :

- **Section du hub `lgdweb.fr`** — rejeté : hub WIP, 3-parties, pas encore pensé ; couplerait le
  wiki à un inachevé ; le hub est une SPA React, pas un framework docs (sidebar/recherche/TOC à
  bâtir). Sur-dimensionné pour « ma référence de migration ».
- **VitePress** — rejeté : Vue sous le capot (l'utilisateur déteste Vue), et hors de sa stack React.
- **Docusaurus / Nextra** — rejeté : Next/React lourd en cérémonie ici (déteste Next).
- **Quartz / digital garden** — rejeté : *bien que TypeScript/Node* (ne violait pas la contrainte),
  son paradigme « jardin » (graphe + backlinks façon Obsidian) **casse l'ordre de lecture linéaire**
  du guide. Mauvais outil pour ce contenu.
- **MkDocs** — jamais sur la table (Python, contrainte dure).

## Subjective Contract

- **Target outcome** : un wiki qui se lit comme le guide actuel — **raisonné** (le *pourquoi*, pas
  seulement le *comment*), navigable d'un appareil à l'autre, où l'on retrouve un chapitre en 2 clics.
- **Anti-goals** : surtout **pas un tuto YouTube** « copie-colle ces commandes » (l'utilisateur
  rejette explicitement ce registre) ; pas un mur plat où le guide se noie sous 38 fichiers de
  substrat ; pas une usine à gaz de config ; pas de dépendance au hub.
- **Références** : le guide lui-même (gabarit *Objectif → Procédure → Décisions → Pièges*,
  étiquettes « retour d'expérience ») ; les sites Starlight (Astro docs).
- **Anti-références** : tutos débutants incomplets ; gardens Obsidian publics (graphe sans fil
  pédagogique).
- **Tone / taste rules** : français, voix raisonnée, commandes = illustrations à adapter (jamais
  scripts à copier tels quels), distinction nette guide-héros / coulisses.
- **Rejection criteria** : un lien interne cassé ; un fichier `archives/` exposé ou lié ; le guide
  relégué derrière le substrat ; un build qui exige autre chose que `bun` ; perte de l'ordre de
  lecture.

## Preview And Proof Slice

- **Proof slice** : faire vivre **2–3 chapitres du guide + l'annexe B (ADR)** bout-en-bout — c.-à-d.
  exactement le sous-graphe qui exerce le **seul lien inter-dossiers** (`guide/annexe-b → ../adr/`).
  Si ce slice se build, navigue et déploie proprement sur GH Pages, le reste est de la répétition.
- **Required preview artifacts** : un déploiement GH Pages réel (URL `*.github.io`) visible au
  refresh après push — la boucle complète, pas une capture locale.
- **Rollout rule** : une fois le slice vert (frontmatter + liens + recherche FR + deploy OK),
  propager à tout `docs/`.

## Key Design Decisions

### Q1 : Destination & générateur — RESOLVED
**Décision :** Astro Starlight, site autonome sur GitHub Pages, build/deploy via GitHub Actions.
**Rationale :** sur-stack (Astro/bun), framework docs dédié (sidebar/recherche/deux-tiers natifs),
budget d'apprentissage concentré sur GH Pages, découplé du hub, réversible.
**Alternatives rejetées :** hub `lgdweb.fr` (WIP, couplage, SPA non-docs) ; VitePress (Vue, détesté) ;
Docusaurus/Nextra (Next, lourd) ; Quartz (jardin casse l'ordre linéaire, même si TS) ; MkDocs (Python).

### Q2 : Périmètre du contenu — RESOLVED
**Décision :** tout `docs/` (guide + substrat) est publiable. `archives/` **jamais public**,
mentionnable sans lien explicite.
**Rationale :** le substrat est propre (audit sécurité OK) et sert de preuve vivante du workflow
(ch.13). Les archives sont du brut perso/risqué, hors `docs/`.
**Alternatives rejetées :** guide seul (perd l'atout vitrine-méthode) ; inclure archives (risque +
qualité « écrite avec les pieds »).

### Q3 : Hiérarchie d'affichage — RESOLVED (à affiner en /plan)
**Décision :** **guide-héros** (sidebar = ordre de lecture) + **substrat en « Coulisses / journal »**
clairement étiqueté et subordonné.
**Rationale :** seule structure cohérente à la fois avec « tout `docs/` » et avec l'ordre linéaire
du guide ; valorise le cambouis sans noyer le héros.
**Alternatives rejetées :** tout à plat / vrai wiki (noie le guide, casse la pédagogie).
**À affiner :** taxonomie exacte des sous-groupes du substrat (voir Open Questions).

### Q4 : Source de vérité & divergence — RESOLVED
**Décision :** copier `docs/` une fois dans le repo du projet ; **le projet devient la source de
vérité** ; pas de sync ; `migration-backup/` supprimé ou archivé plus tard.
**Rationale :** `migration-backup/` est un « laboratoire » sans historique Git ; une seule copie =
zéro divergence ; colle au critère « simple/autonome ».
**Alternatives rejetées :** copie figée (suppose le guide fini — or il s'étoffera en migrant la
machine principale) ; backup-source + script de sync (pièces mobiles, contre « simple »).

### Q5 : Toolchain — RESOLVED
**Décision :** `bun` de bout en bout — `bun create astro` (template starlight), GH Action sur
`oven-sh/setup-bun` + `bun install` + `bun run build`.
**Rationale :** contrainte dure JS/TS/Node ; l'utilisateur déteste npm ; `bun` est déjà le runtime
de la machine (ADR-0006).
**Alternatives rejetées :** npm/pnpm (npm explicitement détesté).

## Open Questions

À résoudre en `/plan` / `/architect` — **tâches bornées, ne menacent pas l'approche** :

1. **Frontmatter à ajouter** : **33 fichiers sur 54** n'ont pas de frontmatter (les 16 chapitres du
   guide + les 17 ADR commencent par un `# titre` Markdown). Starlight exige un `title:`. → ajout
   mécanique. À la main ou par script ? (Les 21 docs du substrat l'ont déjà.)
2. **Réécriture des liens** : mapper `](01-audit-baseline.md)` (46 liens intra-guide) et surtout
   `guide/annexe-b → ](../adr/00xx.md)` (17 liens, **seul** lien inter-dossiers) vers les routes
   Starlight. Convention de slugs à fixer.
3. **`related:` orphelins** dans le frontmatter du substrat (pointent vers des noms archivés type
   `btrfs-migration.md` absents de `docs/`) — nettoyer ou ignorer (n'affecte pas le rendu) ?
4. **Taxonomie de la sidebar « Coulisses »** : comment grouper brainstorms / plans / findings /
   solutions / ADR ? (par type ? par chapitre lié ?)
5. **Nom du projet** — RÉSOLU : `20260602-grimoire-arch/` (recueil raisonné de décisions/ADR).
6. **Repo GitHub & domaine** : repo dédié + Pages par défaut (`*.github.io`) pour l'instant ;
   sous-domaine `lgdweb.fr` repoussé à la concrétisation du hub.
7. **Recherche FR** : valider la config Pagefind sur le français (accents, césure).
8. **Placement du contenu (anti-collision)** : `migration-backup/docs/` a la **même arbo** que le
   `docs/` que `harness-up` crée dans le projet (`plans/ adr/ solutions/ brainstorms/`…). Ne PAS
   copier le contenu dans le `docs/` du repo (il s'écraserait avec la doctrine du projet). Le
   contenu publié vit dans **`src/content/docs/`** (collection Starlight) ; le `docs/` du repo reste
   réservé à la doctrine du projet. → à acter en `/architect`, une fois Astro scaffoldé.

## Out of Scope

- `archives/` — jamais publié, jamais lié explicitement.
- Intégration au hub `lgdweb.fr` (projet WIP distinct ; au mieux un *lien* plus tard).
- Domaine custom / wiring `lgdweb.fr` (différé).
- Versioning / historisation du guide.
- Toute toolchain non-JS/TS/Node.

## Next Steps

Cycle du labo : `graine → brainstorm → (germination : harness-up) → (architect) → plan → work`.
`architect`/`plan`/`work` **ne tournent pas à la racine du labo** — ils s'exécutent **dans le projet**.

1. **Germer le projet** : `harness-up` pour créer `20260602-grimoire-arch/` avec sa doctrine +
   plugins. (Il détectera sans doute ce qui manque et pourra proposer un **brainstorm propre au
   projet** — niveau *structure*, pas *quoi/pourquoi* : ce dernier est tranché ici.)
2. **`/architect`** dans le projet, à partir de ce brainstorm (`$BRAINSTORM_PATH`) — c'est lui qui
   pose la structure AVANT le plan. Questions de niveau projet à y régler (voir Open Q8).
3. **`/plan`** ensuite (frontmatter, liens, sidebar, GH Action bun, proof slice = guide ch.1–3 +
   annexe B → adr/), puis `/work`.
4. (Plus tard) lier depuis `lgdweb.fr` quand le hub existera.

> **Candidat `/compound`** : la recette « publier un dossier `docs/` toolkit (guide + substrat) en
> Starlight/GitHub Pages avec toolchain bun, sans exposer `archives/` » est réutilisable pour les
> futurs projets du labo — à capturer une fois le slice validé.
