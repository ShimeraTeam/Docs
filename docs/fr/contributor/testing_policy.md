# Politique de test

Ce document est la source de référence unique sur la façon dont Shimera est testé. Il indique quels types de tests existent, où ils se trouvent, quand il faut en écrire un, et ce que la CI vérifie avant qu'une pull request puisse être mergée.

Une pull request qui modifie cette politique doit mettre à jour les versions anglaise et française de cette page.

## Avancement

La politique est mise en place par étapes. Les parties qui dépendent d'une étape prévue décrivent l'objectif, pas l'état actuel.

| Étape | Contenu | Statut |
|---|---|---|
| 1 | Cette politique | Fait |
| 2 | Réorganisation de `tests/`, nouvelles targets xmake, nouveaux scripts `run-tests` | Fait |
| 3 | Tests unitaires | Fait |
| 4 | Tests fonctionnels des shaders | Fait |
| 5 | CI principale (Linux + Windows, couverture, checks obligatoires) | Fait |
| 6 | Benchmarks et CI de performance sur GPU | Prévu |
| 7 | Tests de mutation | Prévu |

## Périmètre

- **API graphique :** OpenGL uniquement. Le backend Metal n'est pas encore intégré à la bibliothèque, il aura ses propres tests quand il le sera.
- **Hosts :** GLFW, SFML, raylib et SDL.
- **Plateformes :** Linux et Windows. macOS sera ajouté en même temps que Metal.
- **Frameworks :** [GoogleTest](https://google.github.io/googletest/) pour les tests de correction, [Google Benchmark](https://github.com/google/benchmark) pour la performance.

## Chemin critique

Le parcours qui ne doit jamais casser : le host rend sa scène, le pipeline applique ses effets, et le résultat est dessiné dans la fenêtre du host. Les modules ci-dessous portent ce parcours. Un bug y casse l'application du host, alors qu'un bug dans un effet donne seulement une image fausse.

| Module | Ce qui peut mal se passer | Testé par | Pas encore couvert |
|---|---|---|---|
| `Context` | OpenGL est appelé sans contexte | `ContextTest` | |
| `GLStateGuard` | L'état OpenGL du host n'est pas restauré | `GLStateGuardTest` | Bug connu : framebuffer de lecture, renderbuffer, uniform buffer et mode de culling |
| `UniformBlock` | Une valeur est écrite au mauvais endroit en mémoire | `UniformBlockTest` | `write()` ne vérifie pas la taille de la valeur |
| `EffectPipeline` | Des effets sont sautés ou mal enchaînés | `EffectPipelineTest`, tests functional | Texture de profondeur supprimée entre deux frames, état après un `resize()` qui échoue |
| `GLShader` | Un mauvais shader fait planter l'application | `GLShaderTest`, tests functional | Valeur du mauvais type envoyée à un uniform |
| `GLTexture`, `GLFramebuffer` | Une texture fuit, ou une texture du host est supprimée | `GLTextureTest`, `GLFramebufferTest` | Tailles au-dessus de la limite du GPU |
| `GLMesh` | Le GPU lit en dehors des sommets | `GLMeshTest` | Bug connu : index hors limites, triangle incomplet |
| Host targets | La scène n'arrive pas jusqu'au pipeline | `HostTargetTest` | Refus d'un renderer SDL non OpenGL, caméra de raylib |

::: info
Les bugs connus ne sont pas encore corrigés. Ils le seront dans de futures mises à jour de la bibliothèque.

Les parties pas encore couvertes auront leurs tests plus tard. Certaines sont des cas rares, peu probables en pratique, et passeront donc en dernier.
:::

Règles pour ces modules :

1. Une modification vient avec un test du comportement qu'elle change.
2. Un bug reçoit une issue et un test `DISABLED_` qui le montre. La pull request qui corrige le bug active le test.
3. Une pull request qui comble ou découvre un manque met à jour ce tableau.

## Ce qui est automatique et ce qui est manuel

Toute vérification au résultat clair, réussi ou échoué, est automatique. Deux restent manuelles :

| Vérification manuelle | Pourquoi |
|---|---|
| L'image d'un shader est correcte à l'oeil | Les pixels changent selon le GPU, et juger une image reste humain. L'auteur la vérifie avec les exemples |
| Les tests sur un vrai GPU | Les machines de la CI n'en ont pas. Les développeurs lancent les mêmes scripts sur leur machine |

## Niveaux de tests

| Niveau | Ce qui est vérifié | Contexte GL | Hosts | Où |
|---|---|---|---|---|
| **unit** | Logique pure | Non | aucun, un seul binaire | CI principale |
| **integration** | Les objets de la bibliothèque avec un vrai contexte | Oui | les 4 | CI principale (sans GPU) |
| **functional** | Chaque shader tourne sans crash ni erreur GL | Oui | les 4 | CI principale (sans GPU) |
| **benchmark** (prévu) | Coût GPU et CPU de chaque effet | Oui | les 4 | local + machine GPU |
| **mutation** (prévu) | Si les tests unitaires détectent vraiment les bugs | Non | aucun | CI lancée à la main |

### Unit

Le code qui n'appelle pas OpenGL : `scene/`, `uniform/` (sauf `UniformBlock`), `common/` et `Error`. Pas de fenêtre, pas de contexte, une seule compilation.

### Integration

Les objets de la bibliothèque face à un vrai contexte OpenGL, et leur comportement avec des entrées invalides ou sans contexte.

La fixture partagée `ContextTest` ouvre une fenêtre cachée avec le host testé. La suite est compilée une fois par host.

### Functional

Chaque effet et chaque matériau passe les mêmes vérifications. Un test réussit s'il n'y a **aucune exception et aucune erreur OpenGL**. La valeur des pixels n'est jamais vérifiée.

1. Le shader compile et se linke.
2. Chaque uniform que l'effet envoie avec `setUniform()` existe dans le shader.
3. Plusieurs frames sont rendues avec les paramètres par défaut, minimaux et maximaux.
4. Le pipeline survit à un `resize()` entre deux frames (effets seulement).
5. L'effet renvoie son propre nom.

D'autres tests couvrent :

- **Certains effets :** chaque opérateur de `Tonemap`, et les vues de debug et entrées manquantes de `AtmosphericScattering` et `GodRays`.
- **Les matériaux :** chaque mode de blend.
- **Le parcours complet :** tous les effets enchaînés dans un pipeline, en LDR et en HDR.
- **Les shaders oubliés :** un test échoue si un shader de `res/shader/` n'a pas d'effet dans la liste des effets testés.

Pour tester un nouvel effet, ajoutez-le à `AllEffects` dans `EffectFunctionalTest.cpp` et donnez ses valeurs minimale et maximale :

```cpp
// tests/functional/effects/EffectParameters.hpp
template <>
struct EffectParameters<Brightness> {
    static constexpr const char* kName = "Brightness"; // nomme les tests : EffectFunctionalTest/Brightness
    static void minimum(Brightness& fx, int, int) { fx.withStrength(-1.0f); }
    static void maximum(Brightness& fx, int, int) { fx.withStrength(1.0f); }
};
```

Les valeurs viennent de la colonne Range de la page de l'effet, quand elle existe.

### Benchmark (prévu)

Pour chaque host : le temps GPU de chaque effet (en 1280×720, 1920×1080 et 3840×2160), le temps CPU du pipeline, et le pipeline complet avec tous les effets enchaînés.

Chaque benchmark fait une phase de chauffe, puis rapporte la **médiane** de ses mesures. Les benchmarks ne font jamais partie d'un run de tests normal.

#### Baselines et régressions

- Un fichier de baseline par machine et par host. La machine de référence est `ubuntu-quadro-rtx5000`.
- Un benchmark **échoue s'il est plus de 10 % plus lent** que sa baseline.
- Une baseline ne se met à jour que dans une **pull request dédiée** qui explique pourquoi la performance a changé.

### Mutation (prévu)

[Mull](https://github.com/mull-project/mull) introduit de petites modifications dans le code et vérifie qu'au moins un test unitaire échoue pour chacune. Seul `unit-tests` est muté : les tests functional ne vérifient aucune valeur de sortie, et les tests integration sont trop lents à répéter pour chaque modification.

Le rapport est indicatif et ne bloque jamais une pull request.

## Organisation et nommage

```
tests/
  common/        fixtures partagées (ContextTest.hpp) et main GoogleTest (Main.cpp)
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

`run-coverage.sh` (Linux) lance les mêmes tests et mesure leur couverture, voir [Couverture](#couverture).

On peut exclure des hosts du build avec `xmake f --sfml=n --raylib=n --sdl=n`, et les scripts sautent alors leurs targets.

## Intégration continue

### CI principale

Elle tourne sur GitHub Actions pour **chaque pull request**, et pour chaque push sur `master` ou `dev`. Personne ne pousse directement sur ces branches.

| Job | Linux | Windows |
|---|---|---|
| Build de chaque host | Oui | Oui |
| Tests unitaires | Oui | Oui |
| Tests integration, tous les hosts | Oui | Oui |
| Tests functional, tous les hosts | Oui | Oui |
| Couverture (`gcovr`), tous les hosts | Oui | Non |

- Les runners hébergés par GitHub n'ont pas de GPU, donc OpenGL tourne sur **llvmpipe** de Mesa : sous Xvfb sur Linux, et via Mesa pour Windows sur Windows.
- Les jobs de tests ont un **timeout** de 60 minutes. Un test bloqué fait échouer le job au lieu de le bloquer indéfiniment.
- Tous les jobs ci-dessus sont des **checks obligatoires** : une pull request ne peut pas être mergée tant qu'ils ne passent pas tous.

### Couverture

`run-coverage.sh` mesure les lignes de `src/` couvertes par les tests unit, integration et functional des quatre hosts réunis.

| Périmètre | Objectif | Mesuré le 2026-12-16 | Imposé par la CI |
|---|---|---|---|
| Tout `src/` | 80 % | 87 % | Oui |
| [Chemin critique](#chemin-critique) | 85 % | 86 % | Pas encore |

- **Pourquoi 80 % :** cela laisse de la place au code qu'un test ne peut pas atteindre, comme les pannes du driver, et bloque quand même beaucoup de code non testé.
- **Pourquoi 85 % sur le chemin critique :** un bug y casse l'application du host.
- **Les branches** n'ont pas d'objectif : chaque appel `GLC(...)` en ajoute une qu'aucun test ne peut prendre.
- **Linux seulement :** le code n'a presque rien de spécifique à Windows.
- **Où la lire :** en commentaire sur la pull request, et ligne par ligne dans le `coverage-report` joint au run.

### CI de performance (prévue)

Elle lance les benchmarks des quatre hosts sur une machine self-hosted avec un vrai GPU, quand une pull request est marquée prête pour la review ou approuvée. Une régression de plus de 10 % bloque le merge.

### CI de mutation (prévue)

Lancée à la main (`workflow_dispatch`) sur un runner Linux hébergé par GitHub. Jamais bloquante.

## Quand écrire des tests

Une pull request n'est pas mergeable sans les tests ci-dessous, et les reviewers le vérifient :

1. **Une nouvelle classe publique** vient avec des tests unitaires, ou des tests integration si elle a besoin d'un contexte.
2. **Un nouvel effet ou matériau** est ajouté à la liste de types functional et aux benchmarks. Le test « aucun shader oublié » fait respecter la première partie.
3. **Une correction de bug** vient avec un test de régression qui échoue sans la correction.
4. **Un reviewer refuse** une pull request qui ne respecte pas les règles 1 à 3.
