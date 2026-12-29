# Shimera - Conventions de Code

Ce document définit les conventions de codage utilisées dans le projet Shimera.  
Son objectif est d'assurer cohérence, lisibilité et maintenabilité sur l'ensemble du code.

## 1. Conventions de Nommage

### Règles Générales

- Utiliser des noms descriptifs (éviter les abréviations sauf si elles sont largement connues)
- L'anglais pour tout (variables, fonctions, commentaires)

### Styles de Nommage

| Élément | Style | Exemple |
|--------|-------|---------|
| Classes / Structs | `PascalCase` | `Framebuffer` |
| Fonctions / Méthodes | `camelCase` | `bind()` |
| Variables | `camelCase` | `width` |
| Constantes | `UPPER_SNAKE_CASE` | `FRAMES` |
| Namespaces | `lowercase` | `shimera` |

### Définition des styles

- `PascalCase` : chaque mot commence par une majuscule, sans espace
- `camelCase` : première lettre en minuscule, puis chaque nouveau mot commence par une majuscule
- `snake_case` : mots séparés par des underscores `_`, tout en minuscules
- `UPPER_SNAKE_CASE` : identique à `snake_case` mais en majuscules, utilisé pour les constantes
- `lowercase` : tout en minuscules, sans séparation

### Styles de Nommage Spécifiques à Shimera : Uniformes des Membres de Classe

Les membres de classe liés à un uniforme de shader doivent utiliser le préfixe `u`.

Exemples: `uTint`, `uStrength`... (devraient très probablement être appelés `m_uTint`, voir [Préfixe des Membres de Classe](#préfixe-des-membres-de-classe-m_))

## 2. Organisation des Fichiers

Shimera suit une structure modulaire et orientée fonctionnalité.

### Règles

- Une responsabilité par fichier
- Une classe principale par paire `.hpp/.cpp` dans la mesure du possible

### Nommage des Fichiers

Style : `PascalCase` pour les headers et les sources, correspondant au nom de la classe.

- Headers : `Framebuffer.hpp`
- Sources : `Framebuffer.cpp`

### Définitions Inline / Template (`.inl`)

Lorsque un header (`.hpp`) contient des définitions de fonctions inline ou des définitions de templates, utiliser l'extension de fichier `.inl` à la place.

- Pas de définitions de fonctions inline ou de templates : `Framebuffer.hpp`
- Contient des définitions de fonctions inline ou de templates : `Framebuffer.inl`

## 3. Structure des Classes

### Règles

- Éviter les variables membres publiques
- Garder les classes ciblées et concises

### Préfixe des Membres de Classe (`m_`)

Pour distinguer clairement les membres de classe des variables locales et des paramètres, préfixer les variables membres non statiques avec `m_`.

- Variables membres : `m_<camelCase>` (ex. `m_width`, `m_shaderProgram`)
- Paramètres de fonction/variables locales : `camelCase` sans préfixe (ex. `width`, `shaderProgram`)

### Ordre Recommandé des Membres

1. Types publics
2. Constructeurs / Destructeur
3. Méthodes publiques
4. Méthodes protégées
5. Méthodes privées
6. Variables membres

### Exemple

```cpp
class SHIMERA_API Framebuffer {
    public:
        Framebuffer(int width, int height);
        ~Framebuffer();
        void bind() const;
        void unbind() const;
        unsigned int getTexture() const;

    private:
        unsigned int m_fbo = 0;
        unsigned int m_texture = 0;
        int m_width = 0;
        int m_height = 0;
};
```

## 4. Conventions C++ Modernes

- Utiliser `const` dès que possible
- Préférer les références (`&`) aux copies inutiles
- Utiliser `nullptr` au lieu de `NULL`
- Favoriser `std::vector`, `std::string` plutôt que les pointeurs bruts

## 5. Documentation

### Règles

- Documenter toutes les fonctions publiques destinées à être utilisées par l'utilisateur
- Éviter les commentaires évidents (`i = i + 1; // increment i`)
- Maintenir les commentaires à jour avec les modifications du code

### Exemple

```cpp
/**
 * Creates a shader program from vertex and fragment shaders.
 *
 * @param vertexShader Path to vertex shader file
 * @param fragmentShader Path to fragment shader file
 * @return ID of the created shader program
 */
unsigned int Shader::createShader(const std::string& vertexShader, const std::string& fragmentShader);
```

## 6. Bonnes Pratiques Générales

- Privilégier la cohérence au-dessus des préférences personnelles
- Favoriser la lisibilité et la simplicité
- Écrire le code comme si un autre développeur (ou toi dans le futur) devait le maintenir

Les conventions de code existent pour soutenir la clarté et la scalabilité.

## 7. Formatage avec clang-format

La mise en forme du code est fixée par le fichier `.clang-format` à la racine du projet, personne ne formate à la main. Les règles principales :

- 4 espaces, pas de tabulation, 100 caractères par ligne au maximum
- Accolade ouvrante sur la même ligne (`class Framebuffer {`)
- `public:`, `protected:` et `private:` indentés dans la classe
- `*` et `&` collés au type : `int* value`, `const Color& color`
- Les includes ne sont pas triés automatiquement : gardez-les groupés comme ils sont

Le hook pre-commit formate les fichiers que vous commitez (voir [Git Workflow](git_workflow.md)). Pour formater un fichier à la main :

```bash
clang-format -i --style=file src/EffectPipeline.cpp
```

Un commit qui ne change que le formatage utilise le type `style` et ne contient rien d'autre.

## 8. Analyse statique avec clang-tidy

`clang-tidy` trouve des bugs et du code qui ne respecte pas ces conventions. Ses règles sont fixées dans le fichier `.clang-tidy` à la racine du projet.

### Version

Utilisez **clang-tidy 23**, la version de la CI. Chaque version ajoute des règles, donc une autre version donne des avertissements différents sur le même code.

```bash
pip install clang-tidy==23.1.8
clang-tidy --version
```

### Le lancer

```bash
xmake project -k compile_commands --outputdir=build   # liste comment chaque fichier est compilé
clang-tidy -p=build src/EffectPipeline.cpp
```

Le hook pre-commit le lance sur les `.cpp` que vous commitez, et la CI sur les fichiers modifiés par une pull request.

### Règles

Ces groupes de règles sont activés :

| Groupe | Ce qu'il cherche |
|---|---|
| `bugprone` | Du code qui compile mais qui est sans doute un bug, comme une valeur lue dans un `std::optional` vide |
| `cert` | Les règles du standard de code sécurisé CERT, comme une exception levée avant `main()` |
| `clang-analyzer` | Des bugs trouvés en suivant les chemins du programme, comme un pointeur nul utilisé ou une fuite mémoire |
| `misc` | Des erreurs diverses, comme des paramètres inutilisés |
| `modernize` | Du vieux C++ qui a une forme moderne, comme `NULL` au lieu de `nullptr` |
| `performance` | Des copies inutiles et du code lent, comme un `std::move` qui ne sert à rien |
| `readability` | Du code plus difficile à lire que nécessaire, comme une fonction trop complexe |

Ces règles sont désactivées volontairement :

| Règle | Pourquoi elle est désactivée |
|---|---|
| `modernize-use-trailing-return-type` | Demande `auto f() -> int` partout, du style seulement |
| `modernize-use-designated-initializers` | Demande `{.x = 1}`, du style seulement |
| `readability-braces-around-statements` | Demande des accolades autour d'une seule instruction, ce que l'équipe a choisi de ne pas imposer |
| `readability-identifier-length` | Refuse les noms courts comme `x`, `fx` ou `id`, habituels dans le code graphique |
| `readability-magic-numbers` | Refuse tout nombre écrit en dur, fréquent dans les formules et les shaders |
| `readability-uppercase-literal-suffix` | Demande `1.0F` au lieu de `1.0f` |
| `readability-implicit-bool-conversion` | Refuse `if (pointeur)`, courant en C++ |
| `readability-isolate-declaration` | Refuse `float a, b;` |
| `bugprone-easily-swappable-parameters` | Signale chaque `(int width, int height)`, dont cette API a besoin |
| `misc-include-cleaner` | Demande d'inclure directement chaque header d'où vient un nom, des centaines d'avertissements sans aucun bug |
| `misc-non-private-member-variables-in-classes` | Refuse les membres `protected`, qu'utilisent les classes de base |

### Ignorer un avertissement

Quand un avertissement est faux pour une ligne, ignorez cette règle sur cette ligne seulement, et dites pourquoi :

```cpp
// OpenGL takes the offset in the buffer as a pointer.
reinterpret_cast<void*>(2 * sizeof(float)); // NOLINT(performance-no-int-to-ptr)
```

Ne désactivez pas une règle dans `.clang-tidy` sans l'ajouter au tableau ci-dessus.

## 9. Tests

L'emplacement des tests, leur nommage et les cas où une modification en demande un sont décrits dans la [Politique de test](testing_policy.md). En résumé :

- Un fichier de test par classe testée, en suivant l'arborescence de `src/` : `tests/unit/scene/CameraTest.cpp` pour `src/scene/Camera.cpp`
- Nom des tests au format `TEST(Classe, Comportement_Condition)`, par exemple `TEST(GLFramebuffer, Throws_WhenSizeIsZero)`
- Une correction de bug vient avec un test qui échoue sans la correction

Les fichiers de test suivent les mêmes conventions que la bibliothèque, et clang-format les formate aussi.

## Références

- [Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html)
- [Microsoft design guidelines](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines)
- [Clang-Tidy Checks](https://clang.llvm.org/extra/clang-tidy/)
- [Clang-Format Style Options](https://clang.llvm.org/docs/ClangFormatStyleOptions.html)