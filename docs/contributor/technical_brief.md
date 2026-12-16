# Shimera - Technical Brief

## Introduction

This document provides a concise overview of Shimera for partners, recruiters, and external reviewers. For implementation-level detail, see the linked documentation pages.

## Project Overview

Shimera is a C++ library that unifies shader-based visual effects across multiple rendering backends (native OpenGL, SFML, and Raylib) behind a single, consistent API.

The project is developed by a team of three and is currently in **active development** (C++23, built with Xmake), with the OpenGL, SFML, and Raylib backends implemented.

## Core Architecture

Shimera is built as a layered abstraction over OpenGL:

1. **Public API**: a compact entry point (`shimera.h`) with static/shared export handling.
2. **Backend abstraction**: `IBackend` and `BackendFactory` define creation contracts for framebuffers, textures, shaders, and post-processors; the concrete backend is selected at **compile time** via preprocessor define, not runtime plugin loading.
3. **Concrete backends**: OpenGL, SFML, and Raylib each implement scene capture through their native mechanism (FBO, `RenderTexture`, `RenderTexture2D`), while post-processing execution stays OpenGL-driven across all of them.
4. **Effect framework**: a CRTP-based fluent API (`ShaderEffect<Derived>`) lets effects be declared and chained (ping-pong framebuffers).

Full detail: [Architecture documentation](./architecture/technical_architecture.md)

## Technical Innovation

- **Cross-backend**: Most shader libraries only work with one backend. Shimera treats SFML, Raylib, and OpenGL as different flavors of the same GL pipeline, and hides that difference from the user.
- **Multiple-effect chaining** A multiple-effect pipeline that take normally hours of manual framebuffer and texture-binding work but becomes easy with a few method calls, while still exposing low-level uniforms when you need them.

Full detail: [Why Shimera](../user/why_shimera.md)

## Demonstrated Performance

Measured over 5,000 frames per effect (100-frame warm-up), on a dedicated GitHub Actions self-hosted runner (Quadro RTX 5000):

| Backend | Average FPS (no effects) | Average FPS (typical single effect) |
|---|---|---|
| Native OpenGL | 5,035 fps | 4,800 – 5,200 fps |
| Raylib | 5,257 fps | 5,000 – 5,400 fps |
| SFML | 5,012 fps  | 4,400 – 5,000 fps |

Full detail: [Performance documentation](../user/performance/benchmark.md)

## Roadmap

- **December 2026 - Project's future preparation:** an updated library backend (bug fixing, better performance), all shaders rewritten in [Slang](https://shader-slang.org/), Atmospheric Scattering v2, God-rays Effect, and a reorganized, consolidated project (revamped docs, strong unit testing, better internal management).
- **January 2027 - More shaders:** Water Material, Depth of Field, Motion Blur, Linear Fog, SSR (Screen Space Reflection), Base Material (a simple version of PBR, part 1) and Reflective Material (like glass).
- **February 2027 and later - Unplanned future features:** Metal API support, Bgfx library support, PBR Materials (the advanced, finished version of Base Material), more effects (SSAO, Screen Shake, Auto Exposure, Cel shading, Dissolve...), a particle system and a lighting system.

Full detail: [Roadmap](./roadmap.md)
