# Effet God Rays

**Classe :** `shimera::GodRays`  
**En-tête :** `effects/GodRays.hpp`  
**Implémentation :** `src/effects/GodRays.cpp`  
**Shaders :** `res/shader/multi_layered/god_rays/`

## Description

L'effet God Rays (rayons crépusculaires) rend des puits de lumière : la lumière du soleil diffusée par l'air entre la caméra et votre scène, découpée par les ombres de la scène elle-même. On les voit là où la lumière passe par une fenêtre, entre des colonnes, ou à travers le feuillage d'un arbre.

C'est un effet **volumétrique**, pas un flou en espace écran depuis la position du soleil : pour chaque pixel, il avance le long du rayon de la caméra et vérifie à chaque pas si l'air à cet endroit est éclairé ou dans l'ombre. Les rayons restent donc justes quand le soleil est hors de l'écran ou derrière la caméra, et leur forme suit votre géométrie.

Pour savoir où sont les ombres, l'effet a besoin d'une **shadow map** (carte d'ombres) : la profondeur de votre scène vue depuis la lumière. Shimera ne voit jamais votre géométrie : c'est donc vous qui dessinez cette shadow map, avec une deuxième cible hôte et une caméra orthographique qui regarde dans la direction de la lumière (voir [La shadow map](#la-shadow-map)).

![God Rays](../../../res/shaders/god_rays.png)

::: warning 3D uniquement, depth buffers requis
L'effet a besoin d'une caméra en perspective, d'une texture de profondeur de la scène et d'une texture de profondeur de la shadow map. Il fonctionne donc avec **`RaylibTarget`** et **`GlfwTarget`** créés avec `samplableDepth = true`. `SfmlTarget` et `SdlTarget` ne fournissent pas de texture de profondeur : avec eux, `fx.render()` lève une `std::runtime_error` indiquant que l'effet a besoin de la profondeur de la scène. Un rendu sans appel préalable à `withShadowMap()` lève aussi une exception.
:::

## Démarrage rapide (raylib)

Un programme complet : un mur de planches avec un soleil bas derrière lui, qui passe entre les planches.

```cpp
#include <raylib.h>
#include <raymath.h>
#include <rlgl.h>
#include <shimera.hpp>
#include <hosts/RaylibTarget.hpp>

#include <iostream>

// Le sol et un mur de planches espacées : le soleil passe entre les planches.
static void drawScene() {
    DrawPlane({0.0f, 0.0f, 0.0f}, {80.0f, 80.0f}, BEIGE);
    for (int i = -6; i <= 6; ++i)
        DrawCube({2.0f * static_cast<float>(i), 5.0f, 0.0f}, 1.2f, 10.0f, 0.5f, DARKGRAY); // espaces de 0.8
}

int main() {
    InitWindow(1280, 720, "Shimera - God Rays");
    SetTargetFPS(60);

    try {
        auto context = shimera::Context::create();
        // Les deux cibles ont besoin d'une texture de profondeur échantillonnable : celle de la
        // caméra arrête les rayons sur la géométrie, celle de la lumière est la shadow map.
        shimera::RaylibTarget scene(1280, 720, true);
        shimera::RaylibTarget shadow(2048, 2048, true);
        // Pipeline HDR : les rayons sont calculés comme de la lumière, puis tone mappés à la fin.
        shimera::EffectPipeline fx(1280, 720, true);

        fx.add<shimera::GodRays>();
        auto& rays = fx.get<shimera::GodRays>();
        rays.withDensity(0.12f)
            .withMaxDistance(60.0f) // à peu près la taille de la scène
            .withSceneLinear(false); // raylib dessine des couleurs 8 bits ordinaires

        Camera3D camera{};
        camera.position = {2.0f, 2.0f, 11.0f}; // devant le mur, face au soleil
        camera.target = {0.0f, 5.0f, 0.0f};
        camera.up = {0.0f, 1.0f, 0.0f};
        camera.fovy = 60.0f;
        camera.projection = CAMERA_PERSPECTIVE;

        // La caméra de la lumière : orthographique, placée dans la direction du soleil, tournée vers la scène.
        const Vector3 toSun = Vector3Normalize({0.0f, 0.45f, -1.0f}); // soleil bas derrière le mur
        Camera3D light{};
        light.target = {0.0f, 4.0f, 0.0f};
        light.position = Vector3Add(light.target, Vector3Scale(toSun, 40.0f));
        light.up = {0.0f, 1.0f, 0.0f};
        light.fovy = 40.0f; // hauteur de la zone couverte par la shadow map, en unités du monde
        light.projection = CAMERA_ORTHOGRAPHIC;

        while (!WindowShouldClose()) {
            // 1. La scène vue depuis la lumière, dans la shadow map.
            rlSetClipPlanes(1.0, 80.0); // une plage de profondeur serrée garde le biais d'ombre petit
            shadow.begin();
                ClearBackground(WHITE);
                BeginMode3D(light);
                    drawScene();
                    const shimera::Vec3<float> lightEye{light.position.x, light.position.y, light.position.z};
                    const shimera::Camera lightCamera = shimera::RaylibTarget::cameraFromRaylib(lightEye);
                EndMode3D();
            shadow.end();
            rlSetClipPlanes(RL_CULL_DISTANCE_NEAR, RL_CULL_DISTANCE_FAR); // valeurs par défaut de raylib

            // 2. La scène vue depuis la caméra.
            scene.begin();
                ClearBackground(SKYBLUE);
                BeginMode3D(camera);
                    drawScene();
                    const shimera::Vec3<float> eye{camera.position.x, camera.position.y, camera.position.z};
                    const shimera::Camera viewCamera = shimera::RaylibTarget::cameraFromRaylib(eye);
                EndMode3D();
            scene.end();

            rays.withCamera(viewCamera).withShadowMap(*shadow.getDepth(), lightCamera);

            BeginDrawing();
                ClearBackground(BLACK);
                fx.render(scene);
            EndDrawing();
        }
    } catch (const std::exception& error) {
        std::cerr << error.what() << '\n';
        CloseWindow();
        return 1;
    }

    CloseWindow();
    return 0;
}
```

Quatre points sont propres à cet effet :

1. **Deux cibles hôtes avec une texture de profondeur** : une pour la scène telle que la caméra la voit, une pour la shadow map.
2. **La scène est dessinée deux fois par frame** : une fois depuis la lumière dans la shadow map, une fois depuis la caméra.
3. **Les deux caméras sont données à chaque frame** : `withCamera()` pour l'observateur, `withShadowMap()` pour la lumière. Avec raylib, `RaylibTarget::cameraFromRaylib()` lit les matrices exactes qu'utilise raylib, et doit être appelée entre `BeginMode3D()` et `EndMode3D()`.
4. **La direction de la lumière est la direction de visée de la caméra de la lumière.** Il n'y a pas de setter de soleil séparé : les ombres et les rayons ne peuvent donc jamais se contredire.

## Constructeur

```cpp
GodRays();
```

L'effet ne prend pas de paramètres de constructeur. Configurez-le avec les setters `with...()` ci-dessous.

## La shadow map

La shadow map est une texture de profondeur de votre scène, dessinée depuis la lumière avec une caméra **orthographique**. Chaque point de l'air que l'effet échantillonne y est projeté : si quelque chose de plus proche de la lumière y est stocké, le point est dans l'ombre.

```cpp
rays.withShadowMap(*shadowTarget.getDepth(), lightCamera);
```

- **La texture n'est pas copiée.** Elle doit rester en vie jusqu'au prochain `fx.render()`.
- **Cadrez-la sur ce que voit la caméra.** La caméra orthographique doit couvrir l'air que la caméra traverse du regard, jusqu'à `withMaxDistance()`. Hors du cadre de la shadow map, l'air est considéré comme **éclairé**.
- **Résolution** : plus la zone couverte est petite pour une taille de texture donnée, plus les rayons sont nets. `2048 x 2048` sur 30 à 90 unités du monde fonctionne bien.
- **Plage de profondeur** : gardez les plans near et far de la caméra de la lumière serrés autour de la scène (`rlSetClipPlanes()` avec raylib). Le test d'ombre est alors précis, et `withShadowBias()` peut rester petit.
- **Dessinez tout ce qui projette des ombres**, y compris les objets dessinés avec un [material](../materials/material_shaders.md) : un objet absent de la shadow map laisse passer la lumière.
- **Éclairez votre scène avec la même direction** : `getLightDirection()` renvoie la direction unitaire vers la lumière, dans le monde, lue depuis la caméra de la lumière.

Avec OpenGL directement, dessinez la scène dans une `GlfwTarget` créée avec `samplableDepth = true`, avec votre propre projection orthographique, et passez vos matrices, en column-major comme dans OpenGL et glm :

```cpp
// lightView et lightProjection : shimera::Mat4, 16 floats chacune, en column-major (glm::value_ptr(matrix))
rays.withShadowMap(*shadowTarget.getDepth(),
                   shimera::Camera::fromMatrices(lightView, lightProjection, lightPosition));
```

## Paramètres

### Caméras et profondeur (à chaque frame)

| Setter / Getter | Type | Défaut | Effet |
|-----------------|------|--------|-------|
| `withCamera()` / `getCamera()` | `Camera` | identité | Matrices de vue et de projection et position de l'œil de la caméra avec laquelle la scène a été dessinée |
| `withShadowMap()` / `hasShadowMap()`, `getLightCamera()` | `const GLTexture&`, `Camera` | aucune | La shadow map et la caméra de la lumière avec laquelle elle a été dessinée. Obligatoire |
| `withDepthConvention()` / `getDepthConvention()` | `DepthConvention` | OpenGL | Comment les textures de profondeur de l'hôte sont encodées, celle de la scène et celle de la shadow map |

`Camera` vient de `scene/Camera.hpp`. `DepthConvention` ne doit être changé que si vos depth buffers ne suivent pas la convention par défaut d'OpenGL. Il s'applique aux deux textures, qui viennent du même hôte :

| Champ | Défaut | Signification |
|-------|--------|---------------|
| `range` | `Range::NegOneToOne` | `ZeroToOne` pour une projection faite pour Vulkan, Metal ou Direct3D (ou `glClipControl`) |
| `reversed` | `false` | `true` pour un depth buffer en reversed-Z (plan proche à 1, plan lointain à 0) |
| `flipY` | `false` | `true` quand les lignes de l'image sont stockées de haut en bas |

### Lumière et milieu

| Setter / Getter | Type | Plage | Défaut | Effet |
|-----------------|------|-------|--------|-------|
| `withLightColor()` / `getLightColor()` | Vec3&lt;float&gt; | >= 0 | `(1, 1, 1)` | Couleur et intensité de la lumière qui entre dans l'air |
| `withIntensity()` / `getIntensity()` | float | >= 0 | `1.0` | Multiplie uniquement les rayons. Le milieu et l'assombrissement de la scène ne changent pas |
| `withDensity()` / `getDensity()` | float | >= 0 | `0.01` | Épaisseur de l'air, par unité du monde |
| `withScatteringColor()` / `getScatteringColor()` | Vec3&lt;float&gt; | >= 0 | `(1, 1, 1)` | Teinte la lumière diffusée : poussière, fumée |
| `withAnisotropy()` / `getAnisotropy()` | float | -0.999 à 0.999 | `0.6` | Le `g` de Henyey-Greenstein. Une valeur positive rend les rayons plus lumineux quand on regarde vers la lumière |
| `withExtinction()` / `getExtinction()` | float | 0 à 1 | `1.0` | À quel point le milieu assombrit la scène derrière lui. `1` est physique, `0` ajoute seulement les rayons |
| `withAmbient()` / `getAmbient()` | Vec3&lt;float&gt; | >= 0 | `(0, 0, 0)` | Lumière qui atteint l'air depuis toutes les directions, évite que l'air dans l'ombre soit complètement noir |
| `getLightDirection()` | Vec3&lt;float&gt; | | | Direction unitaire vers la lumière, dans le monde, lue depuis la caméra de la lumière |

### Marche des rayons

| Setter / Getter | Type | Plage | Défaut | Effet |
|-----------------|------|-------|--------|-------|
| `withMaxDistance()` / `getMaxDistance()` | float | >= 0 | `100.0` | Jusqu'où vont les rayons, en unités du monde. Le ciel n'a pas de surface pour les arrêter |
| `withShadowBias()` / `getShadowBias()` | float | | `0.002` | Décale le test d'ombre vers la lumière. Augmentez-le si des surfaces éclairées montrent des rayures |

### Sortie

| Setter / Getter | Type | Défaut | Effet |
|-----------------|------|--------|-------|
| `withSceneLinear()` / `isSceneLinear()` | bool | `false` | `true` si votre texture de scène contient de la lumière linéaire (un moteur HDR), `false` pour des couleurs 8 bits ordinaires |
| `withOutputHdr()` / `getOutputHdr()` | `std::optional<bool>` | `std::nullopt` | Force une sortie HDR ou affichable. Par défaut, suit le pipeline |
| `withExposure()` / `getExposure()` | float | `1.0` | Multiplie la lumière avant la courbe de tons, **sortie affichable uniquement** |

### Qualité

```cpp
shimera::GodRays::Quality quality;
quality.stepSize = 0.25f;
quality.maxSteps = 128;
quality.resolutionScale = 1.0f;
rays.withQuality(quality);
```

Chaque rayon de la caméra prend un échantillon toutes les `stepSize` unités du monde : les rayons courts et longs ont donc le même niveau de détail, dans `[minSteps, maxSteps]`. `minSteps == maxSteps` donne un nombre fixe quelle que soit la longueur, tout comme un `stepSize` de `0`.

| Champ | Défaut | Effet |
|-------|--------|-------|
| `stepSize` | `0.5` | Unités du monde entre deux échantillons |
| `minSteps` | `8` | Nombre minimal d'échantillons par rayon, pour les rayons courts |
| `maxSteps` | `96` | Nombre maximal d'échantillons par rayon, pour les rayons longs. Le coût principal |
| `jitter` | `true` | Décale les échantillons de chaque pixel d'une fraction de pas différente, ce qui transforme le banding en bruit fin |
| `resolutionScale` | `0.5` | Taille de la marche par rapport à l'écran, par axe, limitée à `[0.1, 1]`. `0.5` calcule un quart des pixels ; le résultat est remis à pleine taille en suivant la profondeur de la scène, pour que les bords restent nets |
| `blur` | `true` | Lisse le bruit du jitter avec un flou qui s'arrête aux bords de profondeur. `false` saute ses deux passes |
| `blurRadius` | `4` | Rayon du flou en texels de marche de chaque côté, limité à `[1, 16]` |

`getQuality()` renvoie les réglages actuels.

### Vues de debug

`withDebugMode()` remplace l'image par une vue de diagnostic, et `getDebugMode()` la relit :

| `DebugMode` | Affiche |
|-------------|---------|
| `Off` | L'image normale (par défaut) |
| `ShadowMap` | La shadow map telle qu'elle est stockée. Vérifie que la cible de la lumière fournit bien la profondeur |
| `InScatter` | Les rayons seuls, sans la scène |
| `Transmittance` | À quel point le milieu assombrit la scène |
| `LightSpace` | Les surfaces hors de la shadow map en bleu, dans l'ombre en rouge, éclairées en jaune. Vérifie le cadrage de la caméra de la lumière et le biais d'ombre |

### Valeurs des paramètres

- **`withDensity()`** : dépend de la taille de votre scène. `0.01` laisse passer environ un tiers de la lumière sur 100 unités.
  - `0.01` - Légère brume sur une grande scène extérieure (par défaut)
  - `0.02` - Rayons nets dans une scène d'environ 100 unités de large
  - `0.1` - Rayons épais dans une pièce d'environ 10 unités de large
- **`withAnisotropy()`** :
  - `0.0` - La même luminosité dans toutes les directions
  - `0.6` - Plus lumineux quand on regarde vers la lumière (par défaut)
  - `0.9` - Rayons presque uniquement visibles à contre-jour
- **`withExtinction()`** :
  - `1.0` - Physique : un air dense cache les objets lointains (par défaut)
  - `0.0` - Les rayons sont ajoutés par-dessus une scène intacte
- **`withAmbient()`** : `(0, 0, 0)` garde l'air dans l'ombre noir, pour le contraste le plus fort (par défaut). Une petite valeur comme `(0.02, 0.02, 0.03)` l'éclaircit.
- **`withMaxDistance()`** : à peu près la taille de votre scène. Une valeur trop grande répartit les échantillons dans de l'air vide et les rayons proches perdent en détail.
- **`Quality::resolutionScale`** : `0.5` (par défaut) pour la plupart des scènes, `1.0` quand les rayons passent par des espaces d'un ou deux pixels à l'écran.

## HDR et tone mapping

Les rayons sont calculés comme de la **lumière**, et peuvent être bien plus lumineux que ce qu'une image 8 bits peut contenir. L'effet gère les deux types de pipeline, comme [Atmospheric Scattering](./atmospheric_scattering.md) :

- **Pipeline HDR** (recommandé) : `EffectPipeline fx(width, height, true)`. L'effet produit des valeurs de lumière brutes, et le pipeline ajoute une étape de tone mapping à la fin, pour que les rayons puissent alimenter un [Bloom](./bloom.md) placé après eux. Réglez l'exposition avec `fx.tonemap().withExposure()`.
- **Pipeline LDR** (pipeline par défaut) : l'effet applique lui-même l'exposition (`withExposure()`), une courbe de tons ACES et l'encodage pour l'affichage, pour que les rayons ne saturent pas en blanc.

Dans les deux cas, indiquez à l'effet si votre scène contient de la lumière linéaire ou des couleurs d'affichage ordinaires avec `withSceneLinear()`. Les scènes raylib, SFML et SDL dessinées avec des couleurs simples ne sont pas linéaires : gardez la valeur par défaut `false`.

::: tip Ordre dans le pipeline
Ajoutez les god rays **avant** les effets qui modifient l'image (Bloom, Vignette, ...). Ils ont besoin des couleurs et de la profondeur de votre scène telles qu'elles ont été dessinées.
:::

## Fonctionnement

```mermaid
flowchart LR
    D[Profondeur de la scène] --> M[Marche<br/>resolutionScale]
    S[Shadow map] --> M
    M --> H[Flou H]
    H --> V[Flou V]
    V --> R[Résolution<br/>plein écran]
    C[Couleur de la scène] --> R
```

| Passe | Rôle |
|-------|------|
| Marche | Pour chaque texel, avance le long du rayon de la caméra jusqu'à la géométrie ou `withMaxDistance()`. À chaque pas, un échantillon de la shadow map indique si l'air est éclairé, et la lumière diffusée vers la caméra est ajoutée avec une fonction de phase de Henyey-Greenstein. Stocke la lumière diffusée et la transmittance |
| Flou H, Flou V | Optionnels. Un flou séparable à la résolution de la marche, pondéré par la profondeur pour que la lumière ne s'étale pas sur les objets placés devant |
| Résolution | Remet la marche à pleine taille, en choisissant les texels de marche situés sur la même surface que chaque pixel, puis compose : `scene x lerp(1, transmittance, extinction) + intensity x light` |

## Limites

- **Hôtes 3D uniquement** : `RaylibTarget` et `GlfwTarget` avec une texture de profondeur (voir l'avertissement plus haut).
- **Une seule lumière directionnelle**, le soleil. Les lumières ponctuelles et les spots ne sont pas pris en charge.
- **Milieu uniforme** : l'air a la même densité partout. Il n'y a ni brouillard de hauteur ni bruit.
- **Vous dessinez la shadow map.** Les objets qui en sont absents ne projettent pas de rayons, et hors de son cadre l'air est considéré comme éclairé.
- **Pas d'accumulation temporelle** : avec peu d'échantillons, le bruit du jitter n'est lissé que par le flou, pas sur plusieurs frames.
- **Espaces fins en résolution réduite** : des espaces d'environ un pixel à l'écran peuvent montrer des pixels isolés incorrects avec `resolutionScale` sous `1`.
- **Les objets transparents** qui n'écrivent pas la profondeur laissent passer les rayons jusqu'à ce qui se trouve derrière eux.
- **Indépendant d'Atmospheric Scattering.** Pour suivre son soleil, placez votre caméra de la lumière selon le `getSunDirection()` de l'atmosphère.
