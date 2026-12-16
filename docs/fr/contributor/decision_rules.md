# Règles de décision

Cette page fixe qui décide quoi dans Shimera : qui approuve une contribution,
comment se règle un désaccord, et ce qui déclenche une nouvelle release. Les
règles s'appliquent aux deux dépôts, la librairie
([ShimeraTeam/Shimera](https://github.com/ShimeraTeam/Shimera)) et cette
documentation ([ShimeraTeam/Docs](https://github.com/ShimeraTeam/Docs)).

Pour le délai de réponse sur une issue ou une pull request, consultez la section
[Response Times](https://github.com/ShimeraTeam/Shimera/blob/master/CONTRIBUTING.md#response-times)
du CONTRIBUTING.md de la librairie.

## Branches

Chaque dépôt a deux branches permanentes :

| Branche | Librairie | Documentation | Rôle |
|---------|-----------|---------------|------|
| Intégration | `dev` | `dev` | Reçoit toutes les contributions. |
| Stable | `master` | `main` | Ne change que par une release, une publication de la documentation ou un hotfix. |

Personne ne pousse directement sur ces branches : tout changement passe par une
pull request. Les noms de branches, les messages de commit et les titres de pull
request suivent le [Workflow Git](./git_workflow.md).

```mermaid
flowchart LR
    W["branche feat/, fix/, chore/"] -->|"pull request, 1 ou 2 approbations"| D["dev"]
    D -->|"pull request de release, 2 approbations"| M["master"]
    M -->|"tag vX.Y.Z"| R["release GitHub"]
    H["branche hotfix/"] -->|"pull request, 1 approbation"| M
    M -->|"merge en retour"| D
```

## Approuver une contribution

Les maintainers approuvent les contributions. Ce sont les personnes listées dans
la section **Maintainers** de
[AUTHORS.md](https://github.com/ShimeraTeam/Shimera/blob/master/AUTHORS.md).

Une pull request peut être mergée quand :

1. Elle cible `dev` (ou la branche stable, pour une release ou un hotfix).
2. Les vérifications de la CI passent.
3. Elle a les approbations que son type exige, de maintainers autres que son
   auteur. Un maintainer n'approuve jamais sa propre pull request.

| Changement | Approbations |
|------------|--------------|
| Correction de bug, nouvel effet ou matériau, exemple, test, documentation | 1 |
| Changement cassant de l'API publique | 2 |
| Changement d'architecture | 2 |
| Nouveau backend | 2 |
| Licence ou conditions de licence | 2 |
| Workflows CI/CD | 2 |
| Release (`dev` -> branche stable) | 2 |
| Hotfix | 1 |
| Ces règles de décision | Tous les maintainers |

Une fois la pull request approuvée, son auteur la merge s'il est maintainer ;
sinon, un maintainer qui l'a approuvée la merge. Les pull requests sont mergées
avec un merge commit.

## Régler un désaccord

1. **Discuter** dans l'issue ou la pull request. Tout le monde peut participer :
   les contributeurs apportent leurs arguments, les maintainers décident.
2. **Voter** quand il n'y a pas d'accord après 7 jours : n'importe quel
   maintainer ouvre un vote dans l'issue ou la pull request. Seuls les
   maintainers votent, et le vote reste ouvert 7 jours. La majorité simple des
   votes exprimés décide. Un maintainer qui ne vote pas ne bloque pas la
   décision. En cas d'égalité, la proposition n'est pas adoptée.
3. **Consigner** la décision : le maintainer qui clôt le vote écrit le résultat
   et sa raison dans l'issue ou la pull request.

## Publier une nouvelle version

### Numéros de version

Shimera suit le [Semantic Versioning](https://semver.org/) (`MAJOR.MINOR.PATCH`)
et est encore en `0.x` :

- Une **patch** (`0.6.0` -> `0.6.1`) ne contient que des corrections de bugs.
  Elle ne casse jamais votre code.
- Une **minor** (`0.6.x` -> `0.7.0`) ajoute des fonctionnalités. Elle ne supprime
  ou ne renomme une API publique qu'après une dépréciation : l'API est marquée
  `[[deprecated]]` dans une minor et supprimée au plus tôt dans la minor suivante.
- Le passage en `1.0.0` se décide par un vote des maintainers.

### Ce qui déclenche une release

- Une **patch** sort quand une correction utile aux utilisateurs est mergée dans
  `dev`.
- Une **minor** sort quand une étape de la [Roadmap](./roadmap.md) est prête
  dans `dev`.

N'importe quel maintainer peut proposer une release en ouvrant sa pull request.

### Étapes d'une release

1. Ouvrez une pull request de `dev` vers `master`, intitulée `release: vX.Y.Z`.
2. Obtenez 2 approbations.
3. Mergez-la, puis taguez le merge commit sur `master` avec `vX.Y.Z`. Le
   maintainer qui merge pose le tag.
4. Le workflow de CD build chaque backend et chaque plateforme, puis publie la
   release GitHub avec des notes générées à partir des pull requests mergées. Si
   le CD échoue, le workflow supprime le tag : corrigez la cause, puis taguez à
   nouveau.
5. Quand la release supprime une API dépréciée ou change un comportement,
   ajoutez une section **Breaking changes** en tête des notes de release.

### Pre-releases

Une pre-release est optionnelle : le maintainer qui propose la release décide.
Taguez `dev` avec `vX.Y.Z-rc.N` (par exemple `v0.7.0-rc.1`). Un tag qui contient
un `-` est publié comme pre-release, pour que les utilisateurs le testent avant
la release finale. Une pre-release ne demande pas d'approbation propre.

### Hotfixes

Un hotfix répare un bug grave d'une version publiée alors que `dev` contient du
travail qui n'est pas prêt. Un bug est grave quand il fait crasher l'application
de l'utilisateur, empêche un build ou casse un backend entier.

1. Créez une branche `hotfix/<issue>-<description>` depuis `master`.
2. Ouvrez une pull request vers `master` et obtenez 1 approbation.
3. Mergez-la et taguez la nouvelle version patch.
4. Mergez `master` dans `dev`, pour que la correction ne soit pas perdue.

### Documentation et releases

Le site de documentation décrit la dernière version publiée de la librairie. Une
pull request de documentation pour une nouvelle fonctionnalité reste ouverte,
approuvée, jusqu'au tag de la release qui livre la fonctionnalité ; elle est
mergée ensuite. Les autres changements de documentation, comme les corrections
et les clarifications, suivent les règles habituelles. Merger le `dev` de la
documentation dans `main` publie le site ; cela demande 1 approbation.

## Maintainers

Les maintainers sont les personnes listées dans la section **Maintainers** de
[AUTHORS.md](https://github.com/ShimeraTeam/Shimera/blob/master/AUTHORS.md).
Ils approuvent et mergent les pull requests, votent sur les désaccords et
publient les nouvelles versions.

## Modifier ces règles

Ces règles changent par une pull request sur cette page, dans les deux langues,
approuvée par tous les maintainers.
