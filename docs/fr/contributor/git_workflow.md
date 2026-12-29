# Guide de Workflow Git

## Introduction

Ce guide centralise les règles de contribution pour les développeurs travaillant sur le projet.
Il combine la nomenclature des branches, les conventions de commit et la configuration des Git hooks en un seul endroit.

## 1. Nomenclature des branches

Nous utilisons une stratégie de branchement conventionnelle pour garder le dépôt propre et facile à naviguer.

Chaque dépôt a deux branches permanentes :

- `dev` : intégration et développement en cours ; toutes les pull requests la
  ciblent
- `master` (librairie) ou `main` (documentation) : branche stable, modifiée
  uniquement par les releases et les hotfixes (voir
  [Règles de décision](./decision_rules.md))

Nommez votre branche de travail avec l'un de ces préfixes :

- `feat/` : nouvelle fonctionnalité ou amélioration
- `fix/` : correction de bug
- `hotfix/` : correction urgente de production
- `chore/` : tâches de maintenance (dépendances, docs, outils)

Exemples de noms de branches :

- `feat/post-processing-bloom`
- `fix/framebuffer-resize-crash`
- `chore/update-docs-links`

Référence : [Conventional Branch](https://conventional-branch.github.io)

## 2. Messages de commit

Suivez le format Conventional Commits :

```text
<type>(scope optionnel): <description>
```

Types de commit courants :

- `feat` : nouvelle fonctionnalité
- `fix` : correction de bug
- `build` : système de build ou dépendances
- `chore` : travaux de maintenance
- `ci` : modifications CI/CD
- `docs` : mises à jour de documentation
- `style` : changements de formatage/style uniquement
- `refactor` : refactorisation sans changement de comportement
- `perf` : amélioration de performance
- `test` : tests ajoutés ou mis à jour

Exemples :

- `feat(renderer): add chromatic aberration effect`
- `fix(opengl): prevent invalid framebuffer bind`
- `docs(devdoc): merge quality contribution guidelines`

Référence : [Conventional Commits](https://www.conventionalcommits.org/)

## 3. Git Hooks avec pre-commit

Les Git hooks natifs sont locaux et non versionnés. Nous utilisons **pre-commit** afin que tout le monde exécute les mêmes vérifications avant chaque commit.

### Prérequis

- Python 3.6+ et pip
- Git
- xmake, pour lister comment chaque fichier est compilé
- clang-tidy 23 (voir [Conventions de code](code_standards.md)). pre-commit installe clang-format tout seul.

### Installer pre-commit

```bash
pip install pre-commit
pre-commit --version
```

Sous Windows, si la commande `pre-commit` n'est pas trouvée après l'installation, utilisez `python -m pre_commit` à la place.

### Activer les hooks

À partir de la racine du dépôt :

```bash
pre-commit install
```

### Ce que vérifient les hooks

| Hook | Quand | Ce qu'il fait |
|---|---|---|
| Validate commit format | Sur le message de commit | Refuse un message qui ne suit pas Conventional Commits (voir la section 2) |
| Check license headers | Au commit | Vérifie le header de licence des fichiers de `src/`, `res/shader/` et `examples/` |
| clang-format | Au commit | Formate les fichiers que vous commitez. S'il en modifie un, le commit s'arrête : ajoutez à nouveau le fichier et recommitez |
| clang-tidy | Au commit | Analyse les fichiers `.cpp` que vous commitez |

Les hooks ne regardent que les fichiers du commit, donc un commit reste rapide.

### Exécuter toutes les vérifications une fois

```bash
pre-commit run --all-files
```

Cela analyse tous les fichiers du dépôt avec clang-tidy et prend plusieurs minutes.

### Ignorer les hooks temporairement (non recommandé)

```bash
git commit --no-verify -m "Votre message de commit"
```

La CI lance les mêmes vérifications, donc un hook ignoré est quand même détecté sur la pull request.

Référence : [pre-commit](https://pre-commit.com/)

## 4. Vérifications des pull requests

La CI tourne sur chaque pull request. Elle doit passer avant que la pull request soit mergée, et un reviewer doit l'approuver.

| Vérification | Ce qu'elle fait |
|---|---|
| Build | Compile la bibliothèque avec chaque host, sous Linux et Windows |
| Tests | Lance les tests unit, integration et functional, sous Linux et Windows |
| Couverture | Échoue si les tests couvrent moins de 80 % des lignes de `src/` |
| Headers de licence | Vérifie le header de licence de chaque fichier source |
| Lint | Lance clang-format et clang-tidy sur les fichiers modifiés par la pull request |

Les tests, l'objectif de couverture et les cas où une modification demande un test sont décrits dans la [Politique de test](testing_policy.md).

## 5. Workflow de contribution recommandé

1. Créez une branche avec le préfixe approprié.
2. Implémentez votre changement, avec ses tests.
3. Lancez les tests en local : `./run-tests.sh` sous Linux, `run-tests.bat` sous Windows.
4. Commitez avec des messages Conventional Commit clairs. Les hooks formatent et analysent vos fichiers.
5. Ouvrez votre pull request en ciblant `dev` (une branche `hotfix/` cible la
   branche stable), et corrigez ce que la CI signale.

Garder ce workflow cohérent aide les révisions à avancer plus rapidement et garde l'historique du projet lisible.
