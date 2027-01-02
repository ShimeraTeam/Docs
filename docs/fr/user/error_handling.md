# Gestion des erreurs

Shimera tourne dans votre application. Cette page dit ce que la bibliothèque vérifie, ce qui se passe quand quelque chose échoue, et ses limites connues. La façon dont ces cas sont testés est décrite dans la [Politique de test](../contributor/testing_policy).

## Comment une erreur est signalée

| Type d'erreur | Ce que fait Shimera | Ce que voit votre application | Écrit dans le log |
|---|---|---|---|
| Une entrée invalide, ou une ressource impossible à créer | Lève une exception | Une exception qu'elle peut attraper. Le message dit ce qui ne va pas | Rien |
| Un uniform qui n'existe pas dans le shader | Ignore la valeur et continue le rendu | L'image, sans cette valeur | Une ligne `warning` de `GLShader`, avec le nom de l'uniform et celui du shader |
| Un appel OpenGL qui échoue | Arrête le programme, en debug comme en release | L'application s'arrête | Une ligne `error` d'`OpenGL`, avec le nom et le code de l'erreur, l'appel OpenGL, le fichier et la ligne |

## Logs

Shimera écrit une ligne par message, avec l'heure locale, le niveau, la partie de la bibliothèque et le message :

```
[2026-12-30 15:42:07][warning][GLShader] uniform 'u_tint' not found in shader 'bloom'
[2026-12-30 15:42:07][error][OpenGL] GL_INVALID_VALUE (1281): glTexImage2D(...) at src/GL/GLTexture.cpp:53
```

| Niveau | Quand | Ce qui se passe ensuite |
|---|---|---|
| `warning` | Quelque chose est ignoré, et le rendu continue | Rien : corrigez l'appel nommé dans le message |
| `error` | Un appel OpenGL a échoué | Le programme s'arrête : la ligne est la dernière trace |

Les messages vont dans `shimera::log()`, un `std::ostream`. Par défaut, il écrit là où écrit `std::cerr`. Pour les garder dans un fichier, donnez-lui le buffer du fichier, et rendez-lui l'ancien buffer avant de fermer le fichier :

```cpp
std::ofstream file("shimera.log");
std::streambuf* previous = shimera::log().rdbuf(file.rdbuf());
// ... les messages de Shimera vont dans shimera.log ...
shimera::log().rdbuf(previous);
```

`shimera::log().rdbuf(nullptr)` supprime les messages.

### Les exceptions ne sont pas loguées

Toutes les exceptions dérivent de `std::exception`. Shimera ne les écrit pas dans le log : l'exception signale déjà l'erreur à votre application, et seule votre application sait si c'en est une. Par exemple, une application qui peut tourner sans effets attrape `InitError` et continue. Attrapez l'exception et écrivez son message dans votre propre log :

```cpp
try {
    pipeline.render(scene);
} catch (const std::exception& error) {
    myLog(error.what()); // votre propre fonction de log
}
```

## Cas d'erreur

Chaque cas ci-dessous lève une exception, sauf si le tableau dit le contraire.

| Ce qui vient de l'extérieur | Erreur | Message ou résultat | Test |
|---|---|---|---|
| Contexte OpenGL | `Context::create()` est appelé avant que la fenêtre existe | `must be called after your window exists and its OpenGL context is current`, avec l'appel à vérifier pour SFML, raylib et GLFW | `ContextTest` |
| Fichier de shader | Le fichier est absent ou illisible | `cannot read vertex shader '<path>'` | `GLShaderTest` |
| Source de shader | Elle ne compile pas ou ne se linke pas | Le nom du shader et le log du driver | `GLShaderTest` |
| Taille | La largeur ou la hauteur est nulle ou négative | `framebuffer size must be positive, got 0x64` | `GLFramebufferTest` |
| Taille | La largeur ou la hauteur dépasse `GL_MAX_TEXTURE_SIZE`, la limite du GPU | `framebuffer size exceeds GPU limit of <limit>x<limit>, got <width>x<height>`, ou `texture size exceeds ...` pour une texture | `GLFramebufferTest`, `GLTextureTest` |
| Mesh | Aucun triangle, ou pas autant de normales que de positions | `GLMesh needs at least one triangle`, ou les deux nombres | `GLMeshTest` |
| Profondeur de la scène | Un effet en a besoin et l'application ne l'a jamais donnée | Le nom de l'effet et l'appel à écrire | `AtmosphericScatteringFunctionalTest`, `GodRaysFunctionalTest` |
| Shadow map | `GodRays` n'en a pas | L'appel à écrire | `GodRaysFunctionalTest` |
| Index d'effet | `pipeline.get<T>()` ne trouve pas cet effet | `no such effect in the pipeline at index` | `EffectPipelineTest` |
| Nom d'uniform | Le shader n'a pas cet uniform | Pas d'exception : une ligne `warning` dans le log, et le rendu continue | `GLShaderTest` |
| Renderer SDL | Il n'utilise pas le driver `opengl` | Le driver trouvé et l'appel qui crée le bon | Pas encore |

## Quand une dépendance échoue

Shimera dépend du driver OpenGL et de la bibliothèque host. Elle ne réessaie jamais : le même appel échouerait encore, et une frame ne peut pas attendre.

- **La bibliothèque host refuse une opération**, par exemple SFML ne peut pas créer sa texture : Shimera lève une exception, et l'application décide quoi faire.
- **Les fonctions OpenGL ne peuvent pas être chargées :** `Context::create()` lève `InitError`. L'application peut continuer sans effets.
- **Un appel OpenGL échoue :** le programme s'arrête, car l'état d'OpenGL n'est plus connu.

Quand une exception est levée pendant un rendu, `GLStateGuard` restaure quand même l'état OpenGL du host. L'état qu'il ne couvre pas est listé dans la [Politique de test](../contributor/testing_policy).

## Limites connues

| Entrée | Risque | Que faire en attendant la correction |
|---|---|---|
| Le type d'une valeur donnée à `setUniform()` | Un `Mat4` envoyé à un `float` d'un bloc d'uniforms peut écrire en dehors du buffer | Utilisez les setters `with...()` des effets |
| Les index d'un `GLMesh` | Le GPU lit en dehors des sommets | Gardez chaque index sous le nombre de sommets, et donnez des triangles complets |
| La plupart des paramètres d'effet | `sigma = 0` divise par zéro dans le shader de `GaussianBlur` et de `Bloom`, et un `samples` très élevé peut figer le GPU | Restez dans les plages données sur la page de chaque effet |
| La profondeur de la scène entre deux frames | Le pipeline garde la dernière profondeur reçue. Si l'application supprime cette texture et n'en passe pas d'autre, un effet lit un objet supprimé | Passez la profondeur à chaque `render()` |
| Le type demandé à `native<T>()` | Un mauvais type donne un comportement indéfini | Demandez le type du host utilisé |
| Les chemins de shaders | `GLShader::fromFiles()` ouvre n'importe quel chemin reçu | Ne passez pas un chemin choisi par un utilisateur sans le vérifier |

Une pull request qui ajoute une vérification, ou découvre un nouveau cas d'erreur, met à jour cette page en anglais et en français.
