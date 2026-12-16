# God Rays Effect

**Class:** `shimera::GodRays`  
**Header:** `effects/GodRays.hpp`  
**Implementation:** `src/effects/GodRays.cpp`  
**Shaders:** `res/shader/multi_layered/god_rays/`

## Description

The God Rays effect renders light shafts: sunlight scattered by the air between the camera and your scene, cut by the scene's own shadows. You see them where light streams through a window, between columns, or through the leaves of a tree.

It is a **volumetric** effect, not a screen-space blur from the sun's position: for every pixel, it walks along the camera ray and checks at each step whether the air there is lit or in shadow. The shafts therefore stay right when the sun is off-screen or behind the camera, and their shape follows your geometry.

To know where the shadows are, the effect needs a **shadow map**: your scene's depth seen from the light. Shimera never sees your geometry, so you draw this shadow map yourself, with a second host target and an orthographic camera looking along the light (see [The Shadow Map](#the-shadow-map)).

![God Rays](../../res/shaders/god_rays.png)

::: warning 3D only, depth buffers required
The effect needs a perspective camera, a depth texture of the scene and a depth texture of the shadow map, so it works with **`RaylibTarget`** and **`GlfwTarget`** created with `samplableDepth = true`. `SfmlTarget` and `SdlTarget` do not provide a depth texture: with them, `fx.render()` throws a `std::runtime_error` saying that the effect needs the scene depth. Rendering without calling `withShadowMap()` first throws too.
:::

## Quick Start (raylib)

A complete program: a wall of planks with a low sun behind it, shining through the gaps.

```cpp
#include <raylib.h>
#include <raymath.h>
#include <rlgl.h>
#include <shimera.hpp>
#include <hosts/RaylibTarget.hpp>

#include <iostream>

// Ground and a wall of planks with gaps between them: the sun shines through the gaps.
static void drawScene() {
    DrawPlane({0.0f, 0.0f, 0.0f}, {80.0f, 80.0f}, BEIGE);
    for (int i = -6; i <= 6; ++i)
        DrawCube({2.0f * static_cast<float>(i), 5.0f, 0.0f}, 1.2f, 10.0f, 0.5f, DARKGRAY); // 0.8 gaps
}

int main() {
    InitWindow(1280, 720, "Shimera - God Rays");
    SetTargetFPS(60);

    try {
        auto context = shimera::Context::create();
        // Both targets need a samplable depth texture: the camera's stops the rays at the
        // geometry, the light's is the shadow map.
        shimera::RaylibTarget scene(1280, 720, true);
        shimera::RaylibTarget shadow(2048, 2048, true);
        // HDR pipeline: the shafts are computed as light, then tone mapped at the end.
        shimera::EffectPipeline fx(1280, 720, true);

        fx.add<shimera::GodRays>();
        auto& rays = fx.get<shimera::GodRays>();
        rays.withDensity(0.12f)
            .withMaxDistance(60.0f) // about the size of the scene
            .withSceneLinear(false); // raylib draws plain 8-bit colors

        Camera3D camera{};
        camera.position = {2.0f, 2.0f, 11.0f}; // in front of the wall, facing the sun
        camera.target = {0.0f, 5.0f, 0.0f};
        camera.up = {0.0f, 1.0f, 0.0f};
        camera.fovy = 60.0f;
        camera.projection = CAMERA_PERSPECTIVE;

        // The light camera: orthographic, placed up the sun direction, looking at the scene.
        const Vector3 toSun = Vector3Normalize({0.0f, 0.45f, -1.0f}); // low sun behind the wall
        Camera3D light{};
        light.target = {0.0f, 4.0f, 0.0f};
        light.position = Vector3Add(light.target, Vector3Scale(toSun, 40.0f));
        light.up = {0.0f, 1.0f, 0.0f};
        light.fovy = 40.0f; // height of the area the shadow map covers, in world units
        light.projection = CAMERA_ORTHOGRAPHIC;

        while (!WindowShouldClose()) {
            // 1. The scene seen from the light, into the shadow map.
            rlSetClipPlanes(1.0, 80.0); // a tight depth range keeps the shadow bias small
            shadow.begin();
                ClearBackground(WHITE);
                BeginMode3D(light);
                    drawScene();
                    const shimera::Vec3<float> lightEye{light.position.x, light.position.y, light.position.z};
                    const shimera::Camera lightCamera = shimera::RaylibTarget::cameraFromRaylib(lightEye);
                EndMode3D();
            shadow.end();
            rlSetClipPlanes(RL_CULL_DISTANCE_NEAR, RL_CULL_DISTANCE_FAR); // raylib's defaults

            // 2. The scene seen from the camera.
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

Four things are specific to this effect:

1. **Two host targets with a depth texture**: one for the scene as the camera sees it, one for the shadow map.
2. **The scene is drawn twice per frame**: once from the light into the shadow map, once from the camera.
3. **Both cameras are given every frame**: `withCamera()` for the viewer, `withShadowMap()` for the light. With raylib, `RaylibTarget::cameraFromRaylib()` reads the exact matrices raylib uses, and must be called between `BeginMode3D()` and `EndMode3D()`.
4. **The light's direction is the light camera's viewing direction.** There is no separate sun setter, so the shadows and the shafts can never disagree.

## Constructor

```cpp
GodRays();
```

The effect takes no constructor parameters. Configure it with the `with...()` setters below.

## The Shadow Map

The shadow map is a depth texture of your scene, drawn from the light with an **orthographic** camera. Every point of the air the effect samples is projected into it: if something closer to the light is stored there, the point is in shadow.

```cpp
rays.withShadowMap(*shadowTarget.getDepth(), lightCamera);
```

- **The texture is not copied.** It has to stay alive until the next `fx.render()`.
- **Frame it on what the camera sees.** The orthographic camera must cover the air the camera looks through, up to `withMaxDistance()`. Outside the shadow map's frame, the air counts as **lit**.
- **Resolution**: the smaller the covered area for a given texture size, the sharper the shafts. `2048 x 2048` over 30 to 90 world units works well.
- **Depth range**: keep the light camera's near and far planes tight around the scene (`rlSetClipPlanes()` with raylib). The shadow test is then precise, and `withShadowBias()` can stay small.
- **Draw everything that casts shadows**, including objects drawn with a [material](../materials/material_shaders.md): an object missing from the shadow map lets light through.
- **Light your scene with the same direction**: `getLightDirection()` returns the unit world direction towards the light, read from the light camera.

With plain OpenGL, draw the scene into a `GlfwTarget` created with `samplableDepth = true`, with your own orthographic projection, and pass your matrices, column-major as in OpenGL and glm:

```cpp
// lightView and lightProjection: shimera::Mat4, 16 floats each, column-major (glm::value_ptr(matrix))
rays.withShadowMap(*shadowTarget.getDepth(),
                   shimera::Camera::fromMatrices(lightView, lightProjection, lightPosition));
```

## Parameters

### Cameras and depth (every frame)

| Setter / Getter | Type | Default | Effect |
|-----------------|------|---------|--------|
| `withCamera()` / `getCamera()` | `Camera` | identity | View and projection matrices and eye position of the camera the scene was drawn with |
| `withShadowMap()` / `hasShadowMap()`, `getLightCamera()` | `const GLTexture&`, `Camera` | none | The shadow map and the light camera it was drawn with. Required |
| `withDepthConvention()` / `getDepthConvention()` | `DepthConvention` | OpenGL | How the host's depth textures are encoded, the scene's and the shadow map's |

`Camera` comes from `scene/Camera.hpp`. `DepthConvention` only needs changing if your depth buffers are not OpenGL's default. It applies to both textures, which come from the same host:

| Field | Default | Meaning |
|-------|---------|---------|
| `range` | `Range::NegOneToOne` | `ZeroToOne` for a projection made for Vulkan, Metal or Direct3D (or `glClipControl`) |
| `reversed` | `false` | `true` for a reversed-Z depth buffer (near plane at 1, far plane at 0) |
| `flipY` | `false` | `true` when the image's rows are stored top-down |

### Light and medium

| Setter / Getter | Type | Range | Default | Effect |
|-----------------|------|-------|---------|--------|
| `withLightColor()` / `getLightColor()` | Vec3&lt;float&gt; | >= 0 | `(1, 1, 1)` | Color and brightness of the light entering the air |
| `withIntensity()` / `getIntensity()` | float | >= 0 | `1.0` | Multiplies the shafts only. The medium and the scene's dimming are left alone |
| `withDensity()` / `getDensity()` | float | >= 0 | `0.01` | How thick the air is, per world unit |
| `withScatteringColor()` / `getScatteringColor()` | Vec3&lt;float&gt; | >= 0 | `(1, 1, 1)` | Tints the scattered light: dust, smoke |
| `withAnisotropy()` / `getAnisotropy()` | float | -0.999 to 0.999 | `0.6` | Henyey-Greenstein `g`. Positive brightens the shafts when looking towards the light |
| `withExtinction()` / `getExtinction()` | float | 0 to 1 | `1.0` | How much the medium dims the scene behind it. `1` is physical, `0` only adds the shafts |
| `withAmbient()` / `getAmbient()` | Vec3&lt;float&gt; | >= 0 | `(0, 0, 0)` | Light reaching the air from every direction, keeps shadowed air from being pitch black |
| `getLightDirection()` | Vec3&lt;float&gt; | | | Unit world direction towards the light, from the light camera |

### Ray march

| Setter / Getter | Type | Range | Default | Effect |
|-----------------|------|-------|---------|--------|
| `withMaxDistance()` / `getMaxDistance()` | float | >= 0 | `100.0` | How far the rays go, in world units. The sky has no surface to stop them |
| `withShadowBias()` / `getShadowBias()` | float | | `0.002` | Moves the shadow test towards the light. Raise it if lit surfaces show stripes |

### Output

| Setter / Getter | Type | Default | Effect |
|-----------------|------|---------|--------|
| `withSceneLinear()` / `isSceneLinear()` | bool | `false` | `true` if your scene texture holds linear light (an HDR renderer), `false` for ordinary 8-bit colors |
| `withOutputHdr()` / `getOutputHdr()` | `std::optional<bool>` | `std::nullopt` | Forces HDR or display output. By default, follows the pipeline |
| `withExposure()` / `getExposure()` | float | `1.0` | Scales the light before the tone curve, **display output only** |

### Quality

```cpp
shimera::GodRays::Quality quality;
quality.stepSize = 0.25f;
quality.maxSteps = 128;
quality.resolutionScale = 1.0f;
rays.withQuality(quality);
```

Each camera ray takes one sample every `stepSize` world units, so short and long rays get the same detail, within `[minSteps, maxSteps]`. `minSteps == maxSteps` gives a fixed count whatever the length, as does a `stepSize` of `0`.

| Field | Default | Effect |
|-------|---------|--------|
| `stepSize` | `0.5` | World units between two samples |
| `minSteps` | `8` | Fewest samples per ray, for short rays |
| `maxSteps` | `96` | Most samples per ray, for long rays. The main cost |
| `jitter` | `true` | Shifts each pixel's samples by a different fraction of a step, which turns banding into fine noise |
| `resolutionScale` | `0.5` | Size of the march relative to the screen, per axis, clamped to `[0.1, 1]`. `0.5` marches a quarter of the pixels; the result is brought back to full size along the scene's depth, so edges stay sharp |
| `blur` | `true` | Smooths the jitter noise with a blur that stops at depth edges. `false` skips its two passes |
| `blurRadius` | `4` | Blur radius in march texels each side, clamped to `[1, 16]` |

`getQuality()` returns the current settings.

### Debug views

`withDebugMode()` replaces the image with a diagnostic view, and `getDebugMode()` reads it back:

| `DebugMode` | Shows |
|-------------|-------|
| `Off` | The normal image (default) |
| `ShadowMap` | The shadow map as stored. Checks that the light target really provides depth |
| `InScatter` | The shafts alone, without the scene |
| `Transmittance` | How much the medium dims the scene |
| `LightSpace` | Surfaces outside the shadow map in blue, in shadow in red, lit in yellow. Checks the light camera's framing and the shadow bias |

### Parameter Values

- **`withDensity()`**: it depends on the size of your scene. `0.01` lets about a third of the light through 100 units.
  - `0.01` - Light haze over a large outdoor scene (default)
  - `0.02` - Clear shafts in a scene about 100 units wide
  - `0.1` - Thick shafts in a room about 10 units wide
- **`withAnisotropy()`**:
  - `0.0` - The same brightness in every direction
  - `0.6` - Brighter when looking towards the light (default)
  - `0.9` - Shafts almost only visible against the light
- **`withExtinction()`**:
  - `1.0` - Physical: dense air hides distant objects (default)
  - `0.0` - The shafts are added on top of an untouched scene
- **`withAmbient()`**: `(0, 0, 0)` keeps the shadowed air black, the strongest contrast (default). A small value such as `(0.02, 0.02, 0.03)` lifts it.
- **`withMaxDistance()`**: about the size of your scene. Too large spreads the samples over empty air and the nearby shafts lose detail.
- **`Quality::resolutionScale`**: `0.5` (default) for most scenes, `1.0` when the shafts pass through gaps of one or two pixels on screen.

## HDR and Tone Mapping

The shafts are computed as **light**, and can be far brighter than an 8-bit image can hold. The effect handles both kinds of pipeline, like [Atmospheric Scattering](./atmospheric_scattering.md):

- **HDR pipeline** (recommended): `EffectPipeline fx(width, height, true)`. The effect outputs raw light values, and the pipeline adds a tone mapping step at the end, so the shafts can feed a [Bloom](./bloom.md) placed after them. Adjust the exposure with `fx.tonemap().withExposure()`.
- **LDR pipeline** (default pipeline): the effect applies exposure (`withExposure()`), an ACES tone curve and the display encoding itself, so the shafts do not clip to white.

In both cases, tell the effect whether your scene is linear light or ordinary display colors with `withSceneLinear()`. raylib, SFML and SDL scenes drawn with plain colors are not linear: keep the default `false`.

::: tip Order in the pipeline
Add the god rays **before** effects that change the image (Bloom, Vignette, ...). They need your scene's colors and depth as they were drawn.
:::

## How It Works

```mermaid
flowchart LR
    D[Scene depth] --> M[March<br/>resolutionScale]
    S[Shadow map] --> M
    M --> H[Blur H]
    H --> V[Blur V]
    V --> R[Resolve<br/>full screen]
    C[Scene color] --> R
```

| Pass | Does |
|------|------|
| March | For each texel, walks the camera ray up to the geometry or `withMaxDistance()`. At each step, one shadow map sample says whether the air is lit, and the light scattered towards the camera is added with a Henyey-Greenstein phase function. Stores the in-scattered light and the transmittance |
| Blur H, Blur V | Optional. A separable blur at march resolution, weighted by depth so light does not spread onto objects in front of it |
| Resolve | Brings the march back to full size, picking the march texels on the same surface as each pixel, then composites: `scene x lerp(1, transmittance, extinction) + intensity x light` |

## Limitations

- **3D hosts only**: `RaylibTarget` and `GlfwTarget` with a depth texture (see the warning above).
- **One directional light**, the sun. Point lights and spot lights are not supported.
- **Uniform medium**: the air has the same density everywhere. There is no height fog and no noise.
- **You draw the shadow map.** Objects missing from it cast no shafts, and outside its frame the air counts as lit.
- **No temporal accumulation**: with few samples, the jitter noise is smoothed by the blur only, not over several frames.
- **Thin gaps at reduced resolution**: gaps of about one pixel on screen can show isolated wrong pixels with `resolutionScale` below `1`.
- **Transparent objects** that do not write depth let the rays through to what is behind them.
- **Independent of Atmospheric Scattering.** To match its sun, place your light camera along `getSunDirection()` of the atmosphere.
