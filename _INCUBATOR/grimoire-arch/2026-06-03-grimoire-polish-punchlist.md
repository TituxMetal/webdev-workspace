# Graine — punch-list de polish grimoire-arch (post-rollout)

> **Statut : graine.** Matière brute relevée par Titux après une première visite du
> site complet en prod (rollout STORY-008 atterri le 2026-06-03). Pas encore un
> brainstorm — c'est l'entrée du cycle. Quand on creuse, `/brainstorm` ici, et la
> sortie structurée va dans `docs/brainstorms/` du projet (pas ici).
>
> Provenance de l'observation : navigation libre dans le Guide + Coulisses/journal sur
> `https://TituxMetal.github.io/grimoire-arch/`. L'objectif premier est atteint à 100 % ;
> tout ce qui suit est du raffinement, explicitement reporté à de futures sessions.

## Ligne de partage à garder en tête

Plusieurs items touchent **les sources du doc** (`src/content/docs/...`). Or l'invariant
projet est « copie unique = source de vérité » : éditer le contenu se fait désormais
**dans ce repo**, en connaissance de cause (pas de re-sync depuis `~/migration-backup/`).
À distinguer des items purement **présentation** (config Astro / CSS), qui ne touchent
aucun contenu et sont à plus faible risque.

## Les 8 items

### A. Touche les sources du doc (contenu — décision « copie unique »)
1. **Références à des fichiers internes non cliquables** — des mentions de fichiers
   dans le corps qui ne sont pas des liens. À transformer en vrais liens
   root-relative-avec-base (`/grimoire-arch/<dir>/<slug>/`, forme ADR-0006) là où la
   cible existe dans le corpus. Attention aux `related:` orphelins qui pointent
   hors-corpus (laissés inertes au rollout, cf. plan Phase 2 / Open Q3).
2. **Aucune source n'est linkée** — les sources/références citées ne sont pas des
   liens. Décider : liens sortants ? Et alors voir item 4 (nouvel onglet).

### B. Présentation — config Astro / Starlight
3. **Liens externes n'ouvrent pas dans un nouvel onglet** — on quitte le site. Cible :
   `target="_blank" rel="noopener"` sur les liens externes (rehype-external-links ou
   équivalent Starlight). Se combine avec l'item 2.
4. **Sous-sections de Coulisses dépliées par défaut** — *effet de bord, pas un choix.*
   Seul le groupe parent `Coulisses / journal` porte `collapsed: true` ; les 6
   sous-groupes (Brainstorms, Findings, Plans, Solutions, Stories, Décisions/ADR) n'ont
   pas la clé → ils s'affichent dépliés une fois le parent ouvert. Correctif trivial si
   voulu : `collapsed: true` sur chaque sous-groupe dans `astro.config.mjs`.
5. **Index dans Coulisses** — ajouter une page d'accueil/sommaire du substrat (à l'image
   de `guide/index.md` pour le Guide). Contenu léger + item de sidebar.

### C. Présentation — CSS (`src/styles/custom.css`)
6. **Niveaux de gris** à retravailler (palette).
7. **Taille de police** à ajuster.
8. **Layout grand écran (>1920 px)** — largeur un peu contrainte au-delà de 1920, *si
   c'est simple* (max-width sur le conteneur de contenu).

## Notes pour le futur brainstorm
- Items B+C (présentation) = lot cohérent, faible risque, aucun contenu touché → pourrait
  être une première tranche autonome.
- Items A (contenu) = à cadrer avec soin vu l'invariant « source de vérité unique » ;
  peut-être un pass dédié « linkification du corpus » avec le canari `starlight-links-validator`
  comme filet (il valide tout nouveau lien interne).
- Aucun de ces items n'est bloquant ni urgent.
