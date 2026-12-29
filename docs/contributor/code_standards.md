# Shimera - Coding Standards

This document defines the coding conventions used across the Shimera project.  
Its goal is to ensure consistency, readability, and maintainability across the entire codebase.

## 1. Naming Conventions

### General Rules

- Use descriptive names (avoid abbreviations unless widely understood)
- English for everything (variables, functions, comments)

### Naming Styles

| Element | Style | Example |
|--------|-------|---------|
| Classes / Structs | `PascalCase` | `Framebuffer` |
| Functions / Methods | `camelCase` | `bind()` |
| Variables | `camelCase` | `width`|
| Constants | `UPPER_SNAKE_CASE` | `FRAMES` |
| Namespaces | `lowercase` | `shimera` |

### Style Definitions
 
- `PascalCase`: each word starts with an uppercase letter, no spaces
- `camelCase`: first letter lowercase, then each new word starts with an uppercase letter
- `snake_case`: words separated by underscores `_`, all lowercase
- `UPPER_SNAKE_CASE`: same as `snake_case` but in uppercase, used for constants
- `lowercase`: all lowercase, no separation

### Shimera specific Naming Styles : Class Members Uniforms

Class members that are tied to a shader uniform must use the prefix `u`.

Examples: `uTint`, `uStrength`... (should most likely be called `m_uTint`, see [Class Member Prefix](#class-member-prefix-m_))

## 2. File Organization

Shimera follows a modular and feature-based structure.

### Rules

- One responsibility per file
- One main class per `.hpp/.cpp` pair when possible

### File Naming

Style: `PascalCase` for both headers and sources, matching the class name.
- Headers: `Framebuffer.hpp`
- Sources: `Framebuffer.cpp`

### Inline / Template Definitions (`.inl`)

When a header (`.hpp`) contains inline function definitions or template definitions, use the file extension `.inl` instead.

- No inline function definitions or template definitions : `Framebuffer.hpp`
- Contains inline function definitions or template definitions : `Framebuffer.inl`

## 3. Class Structure

### Rules

- Avoid public member variables
- Keep classes focused and small

### Class Member Prefix (`m_`)

To clearly distinguish class data members from local variables and parameters, prefix non-static member variables with `m_`.

- Member variables: `m_<camelCase>` (e.g. `m_width`, `m_shaderProgram`)
- Function parameters/local variables: `camelCase` without prefix (e.g. `width`, `shaderProgram`)

### Recommended Member Order

1. Public types
2. Constructors / Destructor
3. Public methods
4. Protected methods
5. Private methods
6. Member variables

### Example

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

## 4. Modern C++ Conventions
 
- Use `const` whenever possible
- Prefer references (`&`) over unnecessary copies
- Use `nullptr` instead of `NULL`
- Favor `std::vector`, `std::string` over raw pointers

## 5. Documentation

### Rules

- Document all public functions that are going to be used by the user
- Avoid obvious comments (`i = i + 1; // increment i`)
- Keep comments up to date with code changes

### Example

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

## 6. General Guidelines

- Keep consistency above personal preference
- Favor readability over cleverness
- Write code as if another developer (or future you) will maintain it

Coding standards exist to support clarity and scalability.

## 7. Formatting with clang-format

The layout of the code is set by the `.clang-format` file at the project root, so nobody formats by hand. The main rules:

- 4 spaces, no tabs, 100 characters per line at most
- Opening braces on the same line (`class Framebuffer {`)
- `public:`, `protected:` and `private:` indented inside the class
- `*` and `&` next to the type: `int* value`, `const Color& color`
- Includes are not sorted automatically: keep them grouped as they are

The pre-commit hook formats the files you commit (see [Git Workflow](git_workflow.md)). To format a file by hand:

```bash
clang-format -i --style=file src/EffectPipeline.cpp
```

A commit that only changes formatting uses the `style` type and contains nothing else.

## 8. Static Analysis with clang-tidy

`clang-tidy` finds bugs and code that breaks these standards. Its checks are set in the `.clang-tidy` file at the project root.

### Version

Use **clang-tidy 23**, the version of the CI. Each version adds checks, so another version gives different warnings on the same code.

```bash
pip install clang-tidy==23.1.8
clang-tidy --version
```

### Running it

```bash
xmake project -k compile_commands --outputdir=build   # lists how each file is compiled
clang-tidy -p=build src/EffectPipeline.cpp
```

The pre-commit hook runs it on the `.cpp` files you commit, and the CI runs it on the files a pull request changes.

### Checks

These groups of checks are enabled:

| Group | What it looks for |
|---|---|
| `bugprone` | Code that compiles but is likely a bug, such as a value read from an empty `std::optional` |
| `cert` | The rules of the CERT secure coding standard, such as an exception thrown before `main()` |
| `clang-analyzer` | Bugs found by following the paths of the program, such as a null pointer used or memory leaked |
| `misc` | Various mistakes, such as unused parameters |
| `modernize` | Old C++ that has a modern form, such as `NULL` instead of `nullptr` |
| `performance` | Useless copies and slow code, such as a `std::move` that does nothing |
| `readability` | Code harder to read than it needs to be, such as a function that is too complex |

These checks are disabled on purpose:

| Check | Why it is disabled |
|---|---|
| `modernize-use-trailing-return-type` | Asks for `auto f() -> int` everywhere, style only |
| `modernize-use-designated-initializers` | Asks for `{.x = 1}`, style only |
| `readability-braces-around-statements` | Asks for braces around a single statement, which the team chose not to require |
| `readability-identifier-length` | Refuses short names such as `x`, `fx` or `id`, usual in graphics code |
| `readability-magic-numbers` | Refuses every literal number, common in formulas and shaders |
| `readability-uppercase-literal-suffix` | Asks for `1.0F` instead of `1.0f` |
| `readability-implicit-bool-conversion` | Refuses `if (pointer)`, common in C++ |
| `readability-isolate-declaration` | Refuses `float a, b;` |
| `bugprone-easily-swappable-parameters` | Flags every `(int width, int height)`, which this API needs |
| `misc-include-cleaner` | Asks to include directly every header a name comes from, hundreds of warnings for no bug |
| `misc-non-private-member-variables-in-classes` | Refuses `protected` members, which the base classes use |

### Silencing a warning

When a warning is wrong for one line, silence that check on that line only and say why:

```cpp
// OpenGL takes the offset in the buffer as a pointer.
reinterpret_cast<void*>(2 * sizeof(float)); // NOLINT(performance-no-int-to-ptr)
```

Do not disable a check in `.clang-tidy` without adding it to the table above.

## 9. Tests

Where tests live, how they are named and when a change needs one are described in the [Testing Policy](testing_policy.md). In short:

- One test file per class under test, following the `src/` tree: `tests/unit/scene/CameraTest.cpp` for `src/scene/Camera.cpp`
- Test names follow `TEST(Class, Behavior_Condition)`, for example `TEST(GLFramebuffer, Throws_WhenSizeIsZero)`
- A bug fix comes with a test that fails without the fix

The test files follow the same standards as the library, and clang-format formats them too.

## References
 
- [Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html)
- [Microsoft design guidelines](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/)
- [Clang-Tidy Checks](https://clang.llvm.org/extra/clang-tidy/)
- [Clang-Format Style Options](https://clang.llvm.org/docs/ClangFormatStyleOptions.html)
