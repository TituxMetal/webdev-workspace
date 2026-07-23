# ~/webdev — l'espace des projets

C'est ici que vivent les projets webdev actifs. Un dossier par projet, plus
`_INCUBATOR/` pour les idées qui ne sont pas encore des projets.

Ce fichier décrit **la discipline** : comment un projet entre, quel skill on
utilise à quel moment, ce qu'on ne fait pas. Il ne décrit aucun projet en
particulier — chaque projet porte son propre `AGENTS.md`, issu du gabarit
[`_TEMPLATE/`](_TEMPLATE/).

## Règle d'or pour les agents

**Tu utilises les skills listés ici. Tu n'improvises pas d'équivalent.**

Si une situation correspond à une ligne du tableau « Quel skill, quand », tu
lances ce skill. Tu ne réécris pas son travail à la main, tu ne fabriques pas ta
propre version du livrable, tu ne « fais que ça vite fait sans le skill ».

Si aucune ligne ne couvre la situation : **demande**. Ne comble pas le trou en
inventant une méthode maison.

## Conventions de dossiers

| Élément | Forme | Sens |
|---|---|---|
| Projet | `AAAAMMJJ-kebab-nom/` | un projet vivant, daté à son entrée dans cet espace |
| Méta-défi | `AAAA-{défi}/` | exception assumée (granularité année) : gouvernance / accountability, pas du code applicatif. L'année *est* la date ; l'identité du repo public prime. Précédent : `2026-road-to-six`. |
| `_INCUBATOR/` | majuscules + `_` **voulus** | les graines d'idées, avant projet. Voir son [`AGENTS.md`](_INCUBATOR/AGENTS.md). |

Pas de code applicatif à la racine de `~/webdev/`.

## Les trois portes d'entrée

Aucun projet ne commence à travailler avant d'avoir un `AGENTS.md` et une
structure `docs/`. C'est **indispensable** : sans ça, un agent ne sait pas
comment travailler dans le projet, ni comment vérifier qu'il n'a rien cassé.

C'est le gabarit [`_TEMPLATE/`](_TEMPLATE/) qui les pose, par simple copie :

```sh
cp -r _TEMPLATE/ AAAAMMJJ-nom/
```

Puis on remplit les `{…}` de son `AGENTS.md` — mission, stack, commandes de
vérification, langue. **Poser la doctrine n'est pas une étape du cycle** : c'est
le setup, une fois, qui fait exister le projet pour que le cycle tourne dedans.

| Porte | Situation | Chemin |
|---|---|---|
| **1** | Idée neuve, vague, sortie du cerveau | `ce-ideate` → `ce-brainstorm` → `_INCUBATOR/` → germination manuelle → copie du gabarit → `ce-plan` → `ce-work` |
| **2** | Projet à reprendre (code existant, vivant) | `git clone` → gabarit fusionné à la main dans l'existant → `ce-work`, ou `ce-plan` → `ce-work` |
| **3** | MVP / bout de code qui traîne, mission jamais réfléchie | copie du gabarit → `ce-brainstorm` (réincubation) → `ce-plan` → `ce-work` |

Porte 2 : on **fusionne**, on n'écrase pas. Un projet repris a souvent déjà un
`README` et des conventions — le gabarit complète ce qui manque, il ne remplace
pas ce qui existe.

La différence entre `ce-ideate` et `ce-brainstorm` n'est pas une question de
taille : c'est **d'où vient la matière**. Détail dans
[`_INCUBATOR/AGENTS.md`](_INCUBATOR/AGENTS.md).

## Quel skill, quand

Le cycle, en une ligne :

```
(ideate) → brainstorm → plan → work → (compound)
 vaguer     explorer     tâches build    capitaliser
```

| Situation | Skill à lancer |
|---|---|
| Une idée vague, pas de but, juste un truc qui traîne dans la tête | `ce-ideate` |
| Une idée à explorer, ou un doc / vieux projet à faire renaître | `ce-brainstorm` |
| Direction produit, roadmap, `STRATEGY.md` | `ce-strategy` |
| Transformer une exploration en plan exécutable | `ce-plan` |
| Exécuter un plan, construire | `ce-work` |
| Un bug, une stack trace, un test cassé, un comportement faux | `ce-debug` |
| Relire du code avant de livrer | `ce-code-review` |
| Relire une spec, un plan, un brainstorm | `ce-doc-review` |
| Nettoyer / simplifier du code qu'on vient d'écrire | `ce-simplify-code` |
| Améliorer une métrique mesurable | `ce-optimize` |
| Committer | `ce-commit` |
| Livrer : commit → push → PR | `ce-commit-push-pr` |
| Répondre aux retours d'une PR | `ce-resolve-pr-feedback` |
| Surveiller une PR jusqu'au merge | `ce-babysit-pr` |
| Tester dans le navigateur | `ce-test-browser` |
| Capitaliser un problème résolu (**après** implémentation *et* test) | `ce-compound` |
| Trancher : adopter ou non une techno / lib / plateforme | `ce-pov` |
| Poser la doctrine d'un projet (une seule fois) | copie de [`_TEMPLATE/`](_TEMPLATE/) |

Hors périmètre webdev : `ce-test-xcode` (iOS).

## Outillage : OMP et Pi

**OMP est l'agent par défaut.** Pi est en évaluation sur le webdev — la décision
se prendra à l'usage, pas d'avance.

Le seul plugin utilisé est **`compound-engineering`** (les `ce-*`), installé des
deux côtés. Aucune autre dépendance de plugin : la doctrine de projet vient du
gabarit local, pas d'un outil tiers.

C'est délibéré. Un espace de travail ne doit pas cesser de fonctionner parce
qu'un plugin a été désinstallé ou qu'un agent a été retiré de la machine.

Un agent qui ne trouve pas un skill le **dit** — il ne le remplace pas par une
méthode maison.

## Ce qu'on reprend, et comment

On trie par **nature**, pas par dossier d'origine :

| Nature | Critère | Verbe |
|---|---|---|
| **Sorti** | en ligne + historique Git, vivant | **reprendre** (porte 2, continuité de date) |
| **Prototype** | du code, mais la mission n'a jamais été vraiment réfléchie | **réincuber** (porte 3, nouvelle date) |
| **Méta-défi** | gouvernance / accountability, pas du code applicatif | **reprendre, à part** (`AAAA-{défi}/`) |
| **Référence** | archives, prédécesseurs abandonnés, matière première | **dormir** — on n'y touche pas |

Deux règles au-dessus :

- **Pull, pas push.** Un projet n'est converti que le jour où on veut vraiment y
  travailler. Jamais de migration en masse.
- **Clone, pas copie.** L'historique Git se préserve : une reprise passe par
  `git clone` depuis GitHub.

## Langue de la documentation

- **Le code est toujours en anglais** — identifiants, commentaires, noms de
  fichiers de code. Sans exception.
- La **doc** suit la langue déjà en place dans le projet ou le fichier.
- Si rien n'est établi ou que c'est ambigu : **demander**. Jamais de bascule
  silencieuse vers l'anglais.
- **Jamais de français et d'anglais mêlés dans un même document.** La cohérence
  est par document : un projet majoritairement francophone peut héberger un
  artefact anglophone.
- La langue de la doc d'un projet se verrouille à son démarrage et se déclare
  dans son `AGENTS.md`.

## Périssable vs figé

`brainstorm`, `finding` et `plan` sont **périssables** : ce sont des artefacts de
processus, ils datent, ils s'archivent. `solution`, ADR et doctrine de projet
sont **figés** : ils font foi dans la durée.

On ne fige (`ce-compound`) qu'une fois la chose réellement implémentée **et
testée**. Sinon ça reste un finding.

## Ce qui ne se fait pas ici

- Pas de code à la racine de `~/webdev/` — le code vit dans un projet daté.
- Pas de projet créé depuis `_INCUBATOR/` — la germination sort du dossier.
- `~/archived/webdev/` est une **référence figée, en lecture seule**. On n'en
  repart jamais par copie, on ne la modifie pas.
- Pas de migration d'anciens projets « pendant qu'on y est ». On tire, on ne
  pousse pas.

## Voir aussi

- [`_INCUBATOR/AGENTS.md`](_INCUBATOR/AGENTS.md) — le cycle des graines.
- `~/sandbox/` — discussions, questions, dépannages, sujets non structurés.
  Rapports datés, pas de code, pas de harness.
