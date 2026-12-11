# Politique de test

Ce document est la source de référence unique sur la façon dont Shimera est testé. Il indique quels types de tests existent, où ils se trouvent, quand il faut en écrire un, et ce que la CI vérifie avant qu'une pull request puisse être mergée.

Une pull request qui modifie cette politique doit mettre à jour les versions anglaise et française de cette page.

## Avancement

La politique est mise en place par étapes, une pull request chacune. Tant qu'une étape n'est pas mergée, les parties de ce document qui en dépendent décrivent l'état visé, pas ce qui se trouve déjà dans le dépôt.

| Étape | Contenu | Statut |
|---|---|---|
| 1 | Cette politique | Fait |
| 2 | Réorganisation de `tests/`, nouvelles targets xmake, nouveaux scripts `run-tests` | Prévu |
| 3 | Tests unitaires | Prévu |
| 4 | Tests fonctionnels des shaders | Prévu |
| 5 | CI principale (Linux + Windows, Codecov, checks obligatoires) | Prévu |
| 6 | Benchmarks et CI de performance sur GPU | Prévu |
| 7 | Tests de mutation | Prévu |

Aujourd'hui, le dépôt contient une seule suite GoogleTest dans `tests/resilience/`. Elle est compilée une fois par host (`<host>-resilience-tests`) et lancée avec `run-tests.sh` ou `run-tests.bat`. L'étape 2 la transforme en niveau integration.

## Périmètre

- **API graphique :** OpenGL uniquement. Le backend Metal n'est pas encore intégré à la bibliothèque, il aura ses propres tests quand il le sera.
- **Hosts :** GLFW, SFML, raylib et SDL.
- **Plateformes :** Linux et Windows. macOS sera ajouté en même temps que Metal.
- **Frameworks :** [GoogleTest](https://google.github.io/googletest/) pour les tests de correction, [Google Benchmark](https://github.com/google/benchmark) pour la performance.

## Niveaux de tests

| Niveau | Ce qui est vérifié | Contexte GL | Hosts | Où |
|---|---|---|---|---|
| **unit** | Logique pure | Non | aucun, un seul binaire | CI principale |
| **integration** | Les objets de la bibliothèque avec un vrai contexte | Oui | les 4 | CI principale (GL logiciel) |
| **functional** | Chaque shader tourne sans crash ni erreur GL | Oui | les 4 | CI principale (GL logiciel) |
| **benchmark** | Coût GPU et CPU de chaque effet | Oui | les 4 | local + machine GPU |
| **mutation** | Si les tests unitaires détectent vraiment les bugs | Non | aucun | CI lancée à la main |

### Unit

Le code qui n'appelle pas OpenGL : `scene/` (Camera, Transform), `uniform/` (Mat4, Vec2/3/4, UniformValue, UniformBlock), `common/` (Color, File) et `Error`.

Les tests unitaires ne créent jamais de fenêtre ni de contexte. Ils sont compilés une seule fois, sans define de host, car ce code ne dépend pas du host.

### Integration

Les objets de la bibliothèque face à un vrai contexte OpenGL : `Context`, `GLFramebuffer`, `GLTexture`, `GLShader`, `EffectPipeline`, les host targets, et leur comportement avec des entrées invalides ou sans contexte (résilience).

Ces tests utilisent la fixture partagée `ContextTest` de `tests/common/`. Elle ouvre une fenêtre cachée avec le host testé, et la suite est compilée une fois par host.

### Functional

Chaque effet de post-processing et chaque matériau passe les mêmes vérifications. Le critère de réussite est **aucune exception et `glGetError() == GL_NO_ERROR`**. La valeur des pixels n'est jamais vérifiée.

1. Le shader compile et se linke.
2. Chaque uniform déclaré par l'effet est trouvé dans le programme.
3. Plusieurs frames sont rendues dans un framebuffer, avec les paramètres à leur valeur par défaut, minimale et maximale.
4. Le pipeline survit à un `resize()` entre deux frames.

Deux autres tests couvrent le pipeline dans son ensemble :

- **Tous les effets enchaînés :** un pipeline qui contient tous les effets, rendu sur plusieurs frames.
- **Aucun shader oublié :** un test qui échoue si le nombre de fichiers `.slang` dans `res/shader/postprocessing/` (sans compter `postprocess.slang`, qui est partagé) diffère du nombre d'effets dans la liste de types functional. Ajouter un effet sans l'ajouter aux tests functional casse la CI.

Les vérifications sont écrites une seule fois sous forme de `TYPED_TEST` sur une liste de types qui contient tous les effets. Un nouvel effet n'a donc besoin que d'une nouvelle entrée :

```cpp
using AllEffects = ::testing::Types<
    Bloom, Brightness, ChromaticAberration, ColorTint, Contrast,
    Distortion, GaussianBlur, Pixelisation, Saturation, Vignette>;

template <typename TEffect>
class EffectFunctionalTest : public ContextTest {};
TYPED_TEST_SUITE(EffectFunctionalTest, AllEffects);

TYPED_TEST(EffectFunctionalTest, RendersWithoutGLError) {
    EffectPipeline pipeline(kWidth, kHeight);
    pipeline.add<TypeParam>();
    const GLTexture input(kWidth, kHeight);
    GLFramebuffer target(kWidth, kHeight);
    for (int frame = 0; frame < 3; ++frame)
        pipeline.render(input, target);
    EXPECT_EQ(glGetError(), GL_NO_ERROR);
}
```

### Benchmark

Les benchmarks mesurent, pour chaque host :

- **Le temps GPU de chaque effet**, mesuré avec les timer queries OpenGL (`GL_TIME_ELAPSED`) à des résolutions fixes : 1280×720, 1920×1080 et 3840×2160.
- **Le temps CPU du pipeline** : préparation des passes, envoi des uniforms et enchaînement des effets.
- **Le pipeline complet**, avec tous les effets enchaînés.

Chaque benchmark fait d'abord une phase de chauffe, puis rapporte la **médiane** sur N répétitions. Les benchmarks ne font jamais partie d'un run de tests normal. Ils sont lancés en local à la demande et sur la machine GPU dédiée (voir [CI de performance](#ci-de-performance)).

#### Baselines et régressions

- Chaque couple *(machine, host)* a son propre fichier de baseline : `tests/benchmark/baselines/<machine>/<host>.json`. La machine de référence est `ubuntu-quadro-rtx5000`.
- Un benchmark **échoue s'il est plus de 10 % plus lent** que sa baseline. Le seuil sera revu une fois que suffisamment de mesures auront été collectées.
- Une baseline ne se met à jour qu'en lançant explicitement la commande de mise à jour, dans une **pull request dédiée** qui explique pourquoi la performance a changé.

### Mutation

[Mull](https://github.com/mull-project/mull) compile les tests unitaires avec clang, introduit de petites modifications dans le code (inverse une comparaison, échange un opérateur, supprime un appel) et vérifie qu'au moins un test échoue pour chacune.

- Seul `unit-tests` est muté. Les tests integration et functional ne vérifient pas de valeurs de sortie, donc la plupart des mutants y survivraient sans rien nous apprendre.
- Le workflow se lance à la main. Le rapport est indicatif : un mutant survivant signale un test faible et ne bloque jamais une pull request.

## Organisation et nommage

```
tests/
  common/        fixtures partagées (ContextTest.hpp)
  unit/          -> target  unit-tests
  integration/   -> targets <host>-integration-tests
  functional/    -> targets <host>-functional-tests
  benchmark/     -> targets <host>-benchmarks
    baselines/<machine>/<host>.json
```

`<host>` vaut `glfw`, `sfml`, `raylib` ou `sdl`.

- **Un fichier de test par classe testée**, en suivant l'arborescence de `src/`. Par exemple `tests/unit/scene/CameraTest.cpp` pour `src/scene/Camera.cpp`.
- **Nom des tests** au format `TEST(Classe, Comportement_Condition)`, par exemple `TEST(GLFramebuffer, Throws_WhenSizeIsZero)`.
- **Tests désactivés :** un test `DISABLED_` doit avoir un commentaire avec le lien de l'issue GitHub qui le suit.

## Lancer les tests en local

`run-tests.sh` (Linux) et `run-tests.bat` (Windows) sont les points d'entrée. La CI appelle les mêmes scripts, donc un run local fait exactement la même chose que la CI.

```bash
./run-tests.sh unit          # tests unitaires seulement
./run-tests.sh integration   # tests integration, tous les hosts
./run-tests.sh functional    # tests functional, tous les hosts
./run-tests.sh benchmark     # benchmarks, tous les hosts (vrai GPU nécessaire)
./run-tests.sh all           # tout sauf les benchmarks (par défaut)
```

Les scripts compilent les targets dont ils ont besoin et les lancent avec `xmake run <target>`. Ils ne dépendent donc pas de l'arborescence du dossier de build d'une plateforme.

On peut exclure des hosts du build avec `xmake f --sfml=n --raylib=n --sdl=n`, et les scripts sautent alors leurs targets.

## Intégration continue

### CI principale

Elle tourne sur GitHub Actions pour **chaque pull request vers `main` ou `dev`**. Personne ne pousse directement sur ces branches.

| Job | Linux | Windows |
|---|---|---|
| Build de chaque host | Oui | Oui |
| Tests unitaires | Oui | Oui |
| Tests integration, tous les hosts | Oui | Oui |
| Tests functional, tous les hosts | Oui | Oui |
| Couverture (Codecov), tous les hosts | Oui | Non |

- Les runners hébergés par GitHub n'ont pas de GPU, donc OpenGL tourne sur **llvmpipe** de Mesa : sous Xvfb sur Linux, et via Mesa pour Windows sur Windows.
- Chaque binaire de test a un **timeout**. Un test bloqué (par exemple une boucle `glGetError()` sans contexte) fait échouer le job au lieu de le bloquer indéfiniment.
- Tous les jobs ci-dessus sont des **checks obligatoires** : une pull request ne peut pas être mergée tant qu'ils ne passent pas tous.

### Couverture

- Mesurée avec gcc et `gcovr` sur les jobs Linux des **quatre hosts**, sur les tests unit, integration et functional, puis envoyée sur [Codecov](https://about.codecov.io/) avec un flag par host (`glfw`, `sfml`, `raylib`, `sdl`). Codecov fusionne les rapports d'un même commit en un seul chiffre, donc chaque shim de `src/hosts/` est compté.
- Windows n'est pas mesuré : le code n'a presque rien de spécifique à Windows, et MSVC demanderait une seconde chaîne d'outils de couverture. Les jobs Windows lancent quand même tous les niveaux de tests en checks obligatoires.
- Il n'y a **pas d'objectif chiffré**. La règle est que **la couverture ne doit pas baisser** par rapport à la branche visée par la pull request. Codecov affiche l'écart sur chaque pull request.

### CI de performance

Elle lance les benchmarks sur un runner self-hosted équipé d'un vrai GPU (label `gpu`, Ubuntu, NVIDIA Quadro RTX 5000).

- **Déclenchement :** une pull request vers `main` ou `dev`, quand elle est marquée prête pour la review ou qu'elle est approuvée. Elle ne tourne pas à chaque commit.
- **Hosts :** les quatre.
- **Bloquante :** une régression de plus de 10 % par rapport à la baseline bloque le merge.

### CI de mutation

Lancée à la main (`workflow_dispatch`) sur un runner Linux hébergé par GitHub. Jamais bloquante.

## Quand écrire des tests

Une pull request n'est pas mergeable sans les tests ci-dessous, et les reviewers le vérifient :

1. **Une nouvelle classe publique** vient avec des tests unitaires, ou des tests integration si elle a besoin d'un contexte.
2. **Un nouvel effet ou matériau** est ajouté à la liste de types functional et aux benchmarks. Le test « aucun shader oublié » fait respecter la première partie.
3. **Une correction de bug** vient avec un test de régression qui échoue sans la correction.
4. **Un reviewer refuse** une pull request qui ne respecte pas les règles 1 à 3.

La correction visuelle d'un changement de shader est vérifiée à la main par l'auteur avec les exemples. Il n'y a pas de procédure imposée pour cela.
