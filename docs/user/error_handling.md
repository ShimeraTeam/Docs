# Error Handling

Shimera runs inside your application. This page says what the library checks, what happens when something goes wrong, and its known limits. How these cases are tested is described in the [Testing Policy](../contributor/testing_policy).

## How an error is reported

| Kind of error | What Shimera does | What your application sees | Written to the log |
|---|---|---|---|
| Invalid input, or a resource that cannot be created | Throws an exception | An exception it can catch. The message says what is wrong | Nothing |
| A uniform that does not exist in the shader | Ignores the value and keeps rendering | The image, without that value | A `warning` line from `GLShader`, with the name of the uniform and of the shader |
| An OpenGL call that fails | Stops the program, in debug and in release builds | The application stops | An `error` line from `OpenGL`, with the name and code of the error, the OpenGL call, the file and the line |

## Logs

Shimera writes one line per message, with the local time, the level, the part of the library and the message:

```
[2026-12-30 15:42:07][warning][GLShader] uniform 'u_tint' not found in shader 'bloom'
[2026-12-30 15:42:07][error][OpenGL] GL_INVALID_VALUE (1281): glTexImage2D(...) at src/GL/GLTexture.cpp:53
```

| Level | When | What happens next |
|---|---|---|
| `warning` | Something is ignored, and rendering goes on | Nothing: fix the call named in the message |
| `error` | An OpenGL call failed | The program stops: the line is the last trace |

The messages go to `shimera::log()`, a `std::ostream`. By default it writes where `std::cerr` writes. To keep them in a file, give it the buffer of the file, and give the old buffer back before the file is closed:

```cpp
std::ofstream file("shimera.log");
std::streambuf* previous = shimera::log().rdbuf(file.rdbuf());
// ... the messages of Shimera go to shimera.log ...
shimera::log().rdbuf(previous);
```

`shimera::log().rdbuf(nullptr)` discards the messages.

### Exceptions are not logged

All exceptions derive from `std::exception`. Shimera does not write them to the log: the exception already reports the error to your application, and only your application knows if it is one. For example, an application that can run without effects catches `InitError` and goes on. Catch the exception and write its message to your own log:

```cpp
try {
    pipeline.render(scene);
} catch (const std::exception& error) {
    myLog(error.what()); // your own logging function
}
```

## Failure cases

Each case below throws, unless the table says otherwise.

| What comes from outside | Failure | Message or result | Test |
|---|---|---|---|
| OpenGL context | `Context::create()` is called before the window exists | `must be called after your window exists and its OpenGL context is current`, with the call to look for in SFML, raylib and GLFW | `ContextTest` |
| Shader file | The file is missing or cannot be read | `cannot read vertex shader '<path>'` | `GLShaderTest` |
| Shader source | It does not compile or does not link | The name of the shader and the log of the driver | `GLShaderTest` |
| Size | Width or height is zero or negative | `framebuffer size must be positive, got 0x64` | `GLFramebufferTest` |
| Size | Width or height is above `GL_MAX_TEXTURE_SIZE`, the limit of the GPU | `framebuffer size exceeds GPU limit of <limit>x<limit>, got <width>x<height>`, or `texture size exceeds ...` for a texture | `GLFramebufferTest`, `GLTextureTest` |
| Mesh | No triangle, or not as many normals as positions | `GLMesh needs at least one triangle`, or both counts | `GLMeshTest` |
| Scene depth | An effect needs it and the application never gave it | The name of the effect and the call to write | `AtmosphericScatteringFunctionalTest`, `GodRaysFunctionalTest` |
| Shadow map | `GodRays` has none | The call to write | `GodRaysFunctionalTest` |
| Effect index | `pipeline.get<T>()` finds no such effect | `no such effect in the pipeline at index` | `EffectPipelineTest` |
| Uniform name | The shader has no such uniform | Does not throw: a `warning` line in the log, and rendering goes on | `GLShaderTest` |
| SDL renderer | It does not use the `opengl` driver | The driver found and the call that creates the right one | None yet |

## When a dependency fails

Shimera depends on the OpenGL driver and on the host library. It never retries: the same call would fail again, and a frame cannot wait.

- **The host library refuses an operation**, for example SFML cannot create its texture: Shimera throws, and the application decides what to do.
- **The OpenGL functions cannot be loaded:** `Context::create()` throws `InitError`. The application can go on without effects.
- **An OpenGL call fails:** the program stops, because the state of OpenGL is no longer known.

When an exception is thrown during a render, `GLStateGuard` still restores the OpenGL state of the host. The state it does not cover is listed in the [Testing Policy](../contributor/testing_policy).

## Known limits

| Input | Risk | What to do until it is fixed |
|---|---|---|
| The type of a value given to `setUniform()` | A `Mat4` sent to a `float` of a uniform block can write outside the buffer | Use the `with...()` setters of the effects |
| The indices of a `GLMesh` | The GPU reads outside the vertices | Keep every index below the number of vertices, and give whole triangles |
| Most effect parameters | `sigma = 0` divides by zero in the shader of `GaussianBlur` and `Bloom`, and a very high `samples` can freeze the GPU | Stay in the ranges given on the page of each effect |
| The scene depth between two frames | The pipeline keeps the last depth it received. If the application deletes that texture and passes no other, an effect reads a deleted object | Pass the depth to every `render()` |
| The type asked to `native<T>()` | A wrong type is undefined behavior | Ask for the type of the host in use |
| Shader paths | `GLShader::fromFiles()` opens any path it receives | Do not pass a path chosen by a user without checking it |

A pull request that adds a check, or finds a new failure case, updates this page in English and in French.
