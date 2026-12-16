# Testing Policy

This document is the single source of truth for how Shimera is tested. It says which kinds of tests exist, where they live, when you must write one, and what the CI checks before a pull request can be merged.

A pull request that changes this policy must update both the English and the French versions of this page.

## Rollout status

The policy is being rolled out in steps, one pull request each. The parts that depend on a planned step describe the target, not the current state.

| Step | Content | Status |
|---|---|---|
| 1 | This policy | Done |
| 2 | Restructure `tests/`, new xmake targets, new `run-tests` scripts | Done |
| 3 | Unit tests | Done |
| 4 | Functional shader tests | Done |
| 5 | Main CI (Linux + Windows, coverage, required checks) | Done |
| 6 | Benchmarks and the GPU performance CI | Planned |
| 7 | Mutation testing | Planned |

## Scope

- **Graphics API:** OpenGL only. The Metal backend is not integrated in the library yet, and it will get its own tests when it is.
- **Hosts:** GLFW, SFML, raylib and SDL.
- **Platforms:** Linux and Windows. macOS is added together with Metal.
- **Framework:** [GoogleTest](https://google.github.io/googletest/) for correctness tests and [Google Benchmark](https://github.com/google/benchmark) for performance.

## Critical path

The flow that must never break: the host renders its scene, the pipeline applies its effects, and the result is drawn in the window of the host. The modules below carry that flow. A bug there breaks the application of the host, where a bug in one effect only gives a wrong image.

| Module | What can go wrong | Tested by | Not covered yet |
|---|---|---|---|
| `Context` | OpenGL is called without a context | `ContextTest` | |
| `GLStateGuard` | The OpenGL state of the host is not restored | `GLStateGuardTest` | Known bug: read framebuffer, renderbuffer, uniform buffer and culling mode |
| `UniformBlock` | A value is written at the wrong place in memory | `UniformBlockTest` | `write()` does not check the size of the value |
| `EffectPipeline` | Effects are skipped or chained wrongly | `EffectPipelineTest`, functional tests | Depth texture deleted between two frames, state after a failed `resize()` |
| `GLShader` | A bad shader crashes the application | `GLShaderTest`, functional tests | Value of the wrong type sent to a uniform |
| `GLTexture`, `GLFramebuffer` | A texture is leaked, or a texture of the host is deleted | `GLTextureTest`, `GLFramebufferTest` | Sizes above the limit of the GPU |
| `GLMesh` | The GPU reads outside the vertices | `GLMeshTest` | Known bug: index out of range, incomplete triangle |
| Host targets | The scene does not reach the pipeline | `HostTargetTest` | Refusal of a non-OpenGL SDL renderer, raylib camera |

::: info
The known bugs are not fixed yet. They will be fixed in future updates of the library.

The parts not covered yet will get their tests later. Some of them are rare cases, unlikely to happen in practice, so they come last.
:::

Rules for these modules:

1. A change comes with a test of the behavior it changes.
2. A bug gets an issue and a `DISABLED_` test that shows it. The pull request that fixes the bug enables the test.
3. A pull request that closes or finds a gap updates this table.

## What is automatic and what is manual

Every check with a clear pass or fail result is automatic. Two stay manual:

| Manual check | Why |
|---|---|
| The image of a shader looks right | Pixels change with the GPU, and judging an image is human. The author checks it with the examples |
| The tests on a real GPU | The CI machines have none. Developers run the same scripts on their machine |

## Test levels

| Level | What it checks | Needs a GL context | Hosts | Runs on |
|---|---|---|---|---|
| **unit** | Pure logic | No | none, one binary | main CI |
| **integration** | Library objects against a real context | Yes | all 4 | main CI (no GPU) |
| **functional** | Every shader runs without crashing or raising GL errors | Yes | all 4 | main CI (no GPU) |
| **benchmark** (planned) | GPU and CPU cost of every effect | Yes | all 4 | local + GPU machine |
| **mutation** (planned) | Whether unit tests actually catch bugs | No | none | manual CI run |

### Unit

Code that does not call OpenGL: `scene/`, `uniform/` (except `UniformBlock`), `common/` and `Error`. No window, no context, built once.

### Integration

Library objects working against a real OpenGL context, and how they behave with invalid input or without a context.

The shared `ContextTest` fixture opens a hidden window with the host under test. The suite is built once per host.

### Functional

Every effect and every material goes through the same checks. A test passes when there is **no exception and no OpenGL error**. Pixel values are never checked.

1. The shader compiles and links.
2. Every uniform the effect sets with `setUniform()` exists in the shader.
3. Several frames render with the default, minimum and maximum parameters.
4. The pipeline survives a `resize()` between frames (effects only).
5. The effect reports its own name.

More tests cover:

- **Single effects:** every operator of `Tonemap`, and the debug views and missing inputs of `AtmosphericScattering` and `GodRays`.
- **Materials:** every blend mode.
- **The full flow:** every effect chained in one pipeline, in LDR and in HDR.
- **Forgotten shaders:** a test fails when a shader of `res/shader/` has no effect in the list of tested effects.

To test a new effect, add it to `AllEffects` in `EffectFunctionalTest.cpp` and give its minimum and maximum values:

```cpp
// tests/functional/effects/EffectParameters.hpp
template <>
struct EffectParameters<Brightness> {
    static constexpr const char* kName = "Brightness"; // names the tests: EffectFunctionalTest/Brightness
    static void minimum(Brightness& fx, int, int) { fx.withStrength(-1.0f); }
    static void maximum(Brightness& fx, int, int) { fx.withStrength(1.0f); }
};
```

The values come from the Range column of the page of the effect, when it has one.

### Benchmark (planned)

For every host: the GPU time of each effect (at 1280×720, 1920×1080 and 3840×2160), the CPU time of the pipeline, and the full pipeline with every effect chained.

Each benchmark warms up, then reports the **median** of its runs. Benchmarks are never part of a normal test run.

#### Baselines and regressions

- One baseline file per machine and per host. The reference machine is `ubuntu-quadro-rtx5000`.
- A benchmark **fails if it is more than 10 % slower** than its baseline.
- A baseline is only updated in a **dedicated pull request** that explains why performance changed.

### Mutation (planned)

[Mull](https://github.com/mull-project/mull) injects small changes into the code and checks that at least one unit test fails for each. Only `unit-tests` is mutated: functional tests check no output value, and integration tests are too slow to repeat for every change.

The report is for information only and never blocks a pull request.

## Layout and naming

```
tests/
  common/        shared fixtures (ContextTest.hpp) and the GoogleTest main (Main.cpp)
  unit/          -> target  unit-tests
  integration/   -> targets <host>-integration-tests
  functional/    -> targets <host>-functional-tests
  benchmark/     -> targets <host>-benchmarks
    baselines/<machine>/<host>.json
```

`<host>` is one of `glfw`, `sfml`, `raylib`, `sdl`.

- **One test file per class under test**, following the `src/` tree, for example `tests/unit/scene/CameraTest.cpp` for `src/scene/Camera.cpp`.
- **Test names** follow `TEST(Class, Behaviour_Condition)`, for example `TEST(GLFramebuffer, Throws_WhenSizeIsZero)`.
- **Disabled tests:** a `DISABLED_` test must have a comment that links the GitHub issue tracking it.

## Running the tests locally

`run-tests.sh` (Linux) and `run-tests.bat` (Windows) are the entry points. The CI calls the same scripts, so a local run does exactly what the CI does.

```bash
./run-tests.sh unit          # unit tests only
./run-tests.sh integration   # integration tests, every host
./run-tests.sh functional    # functional tests, every host
./run-tests.sh benchmark     # benchmarks, every host (needs a real GPU)
./run-tests.sh all           # everything except benchmarks (default)
```

`run-coverage.sh` (Linux) runs the same tests and measures their coverage, see [Coverage](#coverage).

Hosts can be left out of the build with `xmake f --sfml=n --raylib=n --sdl=n`, and the scripts skip their targets.

## Continuous integration

### Main CI

Runs on GitHub Actions for **every pull request**, and for every push to `master` or `dev`. Nobody pushes directly to these branches.

| Job | Linux | Windows |
|---|---|---|
| Build every host | Yes | Yes |
| Unit tests | Yes | Yes |
| Integration tests, every host | Yes | Yes |
| Functional tests, every host | Yes | Yes |
| Coverage (`gcovr`), every host | Yes | No |

- GitHub-hosted runners have no GPU, so OpenGL runs on Mesa **llvmpipe**: under Xvfb on Linux, and through Mesa for Windows on Windows.
- The test jobs have a **timeout** of 60 minutes, so a hanging test fails the job instead of blocking it.
- Every job above is a **required check**: a pull request cannot be merged until they all pass.

### Coverage

`run-coverage.sh` measures the lines of `src/` covered by the unit, integration and functional tests of the four hosts together.

| Scope | Target | Measured on 2026-12-16 | Enforced by the CI |
|---|---|---|---|
| All of `src/` | 80 % | 87 % | Yes |
| [Critical path](#critical-path) | 85 % | 86 % | Not yet |

- **Why 80 %:** it leaves room for code a test cannot reach, such as driver failures, and still blocks a lot of untested code.
- **Why 85 % on the critical path:** a bug there breaks the application of the host.
- **Branches** have no target: every `GLC(...)` call adds one that no test can take.
- **Linux only:** the source has almost no code specific to Windows.
- **Where to read it:** in a comment on the pull request, and line by line in the `coverage-report` attached to the run.

### Performance CI (planned)

Runs the benchmarks of the four hosts on a self-hosted machine with a real GPU, when a pull request is marked ready for review or approved. A regression of more than 10 % blocks the merge.

### Mutation CI (planned)

Started by hand (`workflow_dispatch`) on a GitHub-hosted Linux runner. Never blocking.

## When you must write tests

A pull request is not mergeable without the tests below, and reviewers check for them:

1. **A new public class** comes with unit tests, or integration tests if it needs a context.
2. **A new effect or material** is added to the functional type list and to the benchmarks. The "no forgotten shader" test enforces the first part.
3. **A bug fix** comes with a regression test that fails without the fix.
4. **A reviewer refuses** a pull request that does not follow rules 1 to 3.
