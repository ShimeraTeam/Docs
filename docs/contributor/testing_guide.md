# Testing Policy

This document is the single source of truth for how Shimera is tested. It says which kinds of tests exist, where they live, when you must write one, and what the CI checks before a pull request can be merged.

A pull request that changes this policy must update both the English and the French versions of this page.

## Rollout status

The policy is being rolled out in steps, one pull request each. Until a step is merged, the parts of this document that depend on it describe the target state, not what is in the repository yet.

| Step | Content | Status |
|---|---|---|
| 1 | This policy | Done |
| 2 | Restructure `tests/`, new xmake targets, new `run-tests` scripts | Planned |
| 3 | Unit tests | Planned |
| 4 | Functional shader tests | Planned |
| 5 | Main CI (Linux + Windows, Codecov, required checks) | Planned |
| 6 | Benchmarks and the GPU performance CI | Planned |
| 7 | Mutation testing | Planned |

Today the repository has a single GoogleTest suite in `tests/resilience/`. It is built once per host (`<host>-resilience-tests`) and run with `run-tests.sh` or `run-tests.bat`. Step 2 turns it into the integration level.

## Scope

- **Graphics API:** OpenGL only. The Metal backend is not integrated in the library yet, and it will get its own tests when it is.
- **Hosts:** GLFW, SFML, raylib and SDL.
- **Platforms:** Linux and Windows. macOS is added together with Metal.
- **Framework:** [GoogleTest](https://google.github.io/googletest/) for correctness tests and [Google Benchmark](https://github.com/google/benchmark) for performance.

## Test levels

| Level | What it checks | Needs a GL context | Hosts | Runs on |
|---|---|---|---|---|
| **unit** | Pure logic | No | none, one binary | main CI |
| **integration** | Library objects against a real context | Yes | all 4 | main CI (software GL) |
| **functional** | Every shader runs without crashing or raising GL errors | Yes | all 4 | main CI (software GL) |
| **benchmark** | GPU and CPU cost of every effect | Yes | all 4 | local + GPU machine |
| **mutation** | Whether unit tests actually catch bugs | No | none | manual CI run |

### Unit

Code that does not call OpenGL: `scene/` (Camera, Transform), `uniform/` (Mat4, Vec2/3/4, UniformValue, UniformBlock), `common/` (Color, File) and `Error`.

Unit tests never create a window or a context. They are built once without any host define, because this code does not depend on the host.

### Integration

Library objects working against a real OpenGL context: `Context`, `GLFramebuffer`, `GLTexture`, `GLShader`, `EffectPipeline`, the host targets, and how they behave with invalid input or without a context (resilience).

These tests use the shared `ContextTest` fixture from `tests/common/`. It opens a hidden window with the host under test, and the suite is built once per host.

### Functional

Every post-processing effect and every material is put through the same checks. The pass criterion is **no exception and `glGetError() == GL_NO_ERROR`**. Pixel values are never checked.

1. The shader compiles and links.
2. Every uniform the effect declares is found in the program.
3. Several frames render into a framebuffer with the parameters at their default, minimum and maximum values.
4. The pipeline survives a `resize()` between frames.

Two more tests cover the pipeline as a whole:

- **All effects chained:** one pipeline with every effect added, rendered over several frames.
- **No forgotten shader:** a test that fails when the number of `.slang` files in `res/shader/postprocessing/` (not counting the shared `postprocess.slang`) differs from the number of effects in the functional type list. Adding an effect without adding it to the functional tests breaks the CI.

The checks are written once as a `TYPED_TEST` over a type list that holds every effect, so a new effect only needs one new entry:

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

Benchmarks measure, for every host:

- **GPU time per effect**, measured with OpenGL timer queries (`GL_TIME_ELAPSED`) at fixed resolutions: 1280×720, 1920×1080 and 3840×2160.
- **CPU time of the pipeline**: preparing passes, uploading uniforms and chaining effects.
- **The full pipeline** with every effect chained.

Each benchmark warms up first and then reports the **median** over N repetitions. Benchmarks are never part of a normal test run. They run locally on request and on the dedicated GPU machine (see [Performance CI](#performance-ci)).

#### Baselines and regressions

- Each *(machine, host)* pair has its own baseline file: `tests/benchmark/baselines/<machine>/<host>.json`. The reference machine is `ubuntu-quadro-rtx5000`.
- A benchmark **fails if it is more than 10 % slower** than its baseline. The threshold will be reviewed once enough runs have been collected.
- A baseline is only updated by running the update command explicitly, in a **dedicated pull request** that explains why performance changed.

### Mutation

[Mull](https://github.com/mull-project/mull) builds the unit tests with clang, injects small changes into the code (flips a comparison, swaps an operator, removes a call) and checks that at least one test fails for each change.

- Only `unit-tests` is mutated. Integration and functional tests do not check output values, so most mutants would survive there without telling us anything.
- The workflow is started by hand. The report is for information only: a surviving mutant points to a weak test and never blocks a pull request.

## Layout and naming

```
tests/
  common/        shared fixtures (ContextTest.hpp)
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

The scripts build the targets they need and start them with `xmake run <target>`, so they do not depend on the build directory layout of any platform.

Hosts can be left out of the build with `xmake f --sfml=n --raylib=n --sdl=n`, and the scripts skip their targets.

## Continuous integration

### Main CI

Runs on GitHub Actions for **every pull request targeting `main` or `dev`**. Nobody pushes directly to these branches.

| Job | Linux | Windows |
|---|---|---|
| Build every host | Yes | Yes |
| Unit tests | Yes | Yes |
| Integration tests, every host | Yes | Yes |
| Functional tests, every host | Yes | Yes |
| Coverage (Codecov), every host | Yes | No |

- GitHub-hosted runners have no GPU, so OpenGL runs on Mesa **llvmpipe**: under Xvfb on Linux, and through Mesa for Windows on Windows.
- Every test binary has a **timeout**, so a hanging test (for example a `glGetError()` loop without a context) fails the job instead of blocking it.
- Every job above is a **required check**: a pull request cannot be merged until they all pass.

### Coverage

- Measured with gcc and `gcovr` on the Linux jobs of **all four hosts**, over unit, integration and functional tests, then uploaded to [Codecov](https://about.codecov.io/) with one flag per host (`glfw`, `sfml`, `raylib`, `sdl`). Codecov merges the reports of a commit into one figure, so every host shim in `src/hosts/` is counted.
- Windows is not measured: the source has almost no Windows-specific code, and MSVC would need a second coverage toolchain. The Windows jobs still run every test level as required checks.
- There is **no fixed percentage target**. The rule is that **coverage must not drop** compared to the branch the pull request targets. Codecov reports the change on every pull request.

### Performance CI

Runs the benchmarks on a self-hosted runner with a real GPU (label `gpu`, Ubuntu, NVIDIA Quadro RTX 5000).

- **Trigger:** a pull request targeting `main` or `dev` that is marked ready for review or approved. It does not run on every commit.
- **Hosts:** all four.
- **Blocking:** a regression of more than 10 % against the baseline blocks the merge.

### Mutation CI

Started by hand (`workflow_dispatch`) on a GitHub-hosted Linux runner. Never blocking.

## When you must write tests

A pull request is not mergeable without the tests below, and reviewers check for them:

1. **A new public class** comes with unit tests, or integration tests if it needs a context.
2. **A new effect or material** is added to the functional type list and to the benchmarks. The "no forgotten shader" test enforces the first part.
3. **A bug fix** comes with a regression test that fails without the fix.
4. **A reviewer refuses** a pull request that does not follow rules 1 to 3.

Visual correctness of a shader change is checked by hand by the author with the examples. There is no required procedure for it.
