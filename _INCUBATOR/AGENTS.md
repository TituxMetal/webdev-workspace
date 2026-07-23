# _INCUBATOR — les idées avant qu'elles soient des projets

Ici on **incube des idées, pas du code**. Une session lancée ici sert à faire
mûrir une graine sur le papier. **Aucune implémentation, jamais.**

## Deux skills, deux origines de matière

C'est la distinction la plus importante de ce dossier, et elle ne dépend **pas**
de la taille de l'idée mais de **d'où elle vient** :

| D'où vient la matière | Skill | Pourquoi |
|---|---|---|
| **Du cerveau, à froid.** Un truc vague, pas de but, pas de contour, juste une envie ou une intuition | `ce-ideate` | Il n'y a rien à explorer encore — il faut d'abord **générer et évaluer des directions**. Brainstormer un truc sans forme, c'est brainstormer dans le vide. |
| **D'un écrit ou d'un existant.** Un doc déjà rédigé, une vieille spec, un ancien projet mal documenté qu'on veut faire renaître | `ce-brainstorm` | La matière existe déjà : le travail est de la **relire, la questionner, en tirer un plan requirements-only**. |

Autrement dit : `ce-ideate` **fait apparaître** la matière, `ce-brainstorm` la
**travaille**. Une idée neuve passe souvent par les deux, dans cet ordre.

Cas particulier — la **réincubation** : un vieux code dont la mission n'a jamais
été réfléchie entre par `ce-brainstorm`. Le code est un **input**, un témoin ; on
le relit comme contexte, on ne repart pas de lui. Le vieux projet, lui, bascule
en nature « référence » et dort.

## L'invariant : l'arborescence EST l'état

Pas de champ « status », pas de métadonnée à tenir à jour. La **place** du
fichier dit tout.

| Ce que tu vois en listant `_INCUBATOR/` | Ce que ça veut dire |
|---|---|
| `AAAA-MM-JJ-{slug}.md` (fichier daté à la racine) | **graine dormante, brute** — capture rapide, pas encore brainstormée |
| `AAAA-MM-JJ-{slug}-brainstorm.md` (fichier daté à la racine) | **graine dormante, brainstormée** — sortie de `ce-brainstorm` |
| `{slug}/` (dossier **sans date**) | **graine germée** — un projet daté `AAAAMMJJ-{slug}/` vit dans `~/webdev/` |

Le suffixe `-brainstorm` dit l'avancement : présent = brainstormée, absent =
graine brute. **Les deux ont leur place à la racine.**

## La germination est un geste manuel

Rien ne germe tout seul, et **aucun agent ne fait germer une graine de sa propre
initiative**. Germer, c'est :

1. tu crées le projet daté `~/webdev/AAAAMMJJ-{slug}/` en copiant le gabarit
   (`cp -r ../_TEMPLATE/ ../AAAAMMJJ-{slug}/`) et tu remplis sa mission ;
2. tu crées `_INCUBATOR/{slug}/` (sans date) et tu y **déplaces** le brainstorm.

C'est l'acte de validation. C'est une décision, pas une étape de workflow.

Asymétrie voulue : le dossier de l'incubateur reste **sans date** (c'est
l'archive, l'identité) ; le projet dans `~/webdev/` est **daté** (sa naissance
compte).

## Règles

- **Pas de code. Jamais.** Pas de scaffold, pas de dépendances, pas de projet
  créé depuis ici.
- À la racine : **uniquement** des graines datées, brutes ou brainstormées.
- Les sous-dossiers sont **signifiants** (germination), pas du rangement libre.
- Ne pas faire germer une graine sans qu'on l'ait demandé.
- Ne pas supprimer une graine dormante parce qu'elle est vieille — **dormir est
  un état valide**, pas un oubli.
- Langue de la doc : règle du labo dans [`../AGENTS.md`](../AGENTS.md) — suivre
  la langue en place, demander si ambigu, jamais de FR/EN mêlés.
