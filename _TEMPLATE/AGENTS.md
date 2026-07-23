# {NOM DU PROJET}

> **Gabarit.** Remplace les `{…}`, puis supprime cette ligne.

## Mission

{Trois lignes maximum : ce que fait ce projet, pour qui, et ce qui serait vrai
s'il réussissait.}

Si tu ne peux pas l'écrire, le projet n'est pas prêt à sortir de l'incubateur —
retour au brainstorm. Une doctrine sans mission produit de la doc générique.

## Stack

{Langage, framework, gestionnaire de paquets, base de données. Une ligne.}

## Vérifier

Avant de déclarer une tâche finie, ces commandes doivent passer :

| Quoi | Commande |
|---|---|
| Build | `{…}` |
| Tests | `{…}` |
| Lint / types | `{…}` |

Un agent qui ne peut pas lancer ces commandes le **dit**. Il ne déclare pas une
tâche finie sur la seule lecture du code.

## Langue

- Doc de ce projet : **{FR|EN}** — verrouillé au démarrage, ne change plus.
- Le code est toujours en **anglais** : identifiants, commentaires, noms de
  fichiers de code. Sans exception.
- Jamais de français et d'anglais mêlés dans un même fichier.

## Où vont les artefacts

| Dossier | Qui écrit | Quoi |
|---|---|---|
| `docs/brainstorms/` | `ce-brainstorm` | exploration, plan requirements-only |
| `docs/plans/` | `ce-plan` | plans exécutables |
| `docs/solutions/` | `ce-compound` | problème résolu → correctif |

Les catégories dans `docs/solutions/` sont **émergentes** : on crée un
sous-dossier quand un thème apparaît, on ne pré-remplit pas un schéma.

`CONCEPTS.md` (glossaire) et `STRATEGY.md` (direction produit) n'existent pas
d'office. Ils sont créés par `ce-compound` et `ce-strategy` le jour où ils ont
lieu d'être — **ne pas les créer à la main**, leur simple présence change le
comportement des skills.

## Definition of done

Une tâche est finie quand :

- [ ] les commandes de vérification ci-dessus passent ;
- [ ] {critère propre à ce projet} ;
- [ ] ce qui a été appris et qui resservira est capitalisé (`ce-compound`) —
      une fois réellement implémenté **et** testé, pas avant.

## Discipline générale

Le routage des skills, les conventions de nommage et les règles de reprise
vivent à la racine de l'espace projets : [`../AGENTS.md`](../AGENTS.md).

**Ne pas les recopier ici.** S'ils changent, ils changent à un seul endroit.
