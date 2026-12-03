<<<<<<< HEAD
# with-sublime
Sublime Text support for the With programming language (syntax highlighting, snippets, build system, and LSP integration)
=======
# LSP-with

Sublime Text support for the [With programming language](https://github.com/withlang-dev/with).

![LSP-with Demo](images/demo.png "With language support in Sublime Text")

## Features

- **Syntax highlighting** with unclosed string detection
- **LSP integration**: diagnostics, completion, go-to-definition, hover,
  formatting, signature help, document symbols, find references, rename
- **16 snippets** (fn, let, if, for, while, match, etc.)
- **Build system** (Ctrl+B with error navigation via F4)
- **Comment toggling** (Ctrl+/)

## Installation

Package Control submission is pending. Until the package is listed, use the manual
installation below. The published name will stay **LSP-with** even though the
repository is `with-sublime`.

That's it. Zero configuration required.


### Manual Installation

For development or manual installation, clone this repository directly into your Sublime Text `Packages` directory:

- **Linux:** `~/.config/sublime-text/Packages/`
- **macOS:** `~/Library/Application Support/Sublime Text/Packages/`
- **Windows:** `%APPDATA%\Sublime Text\Packages\`

```bash
git clone https://github.com/withlang-dev/with-sublime.git <Your_OS_Packages_Path>/LSP-with
```

## Requirements

- Sublime Text 4 (build 4070+)
- LSP package (installed automatically with this package)
- The `with` toolchain installed and available in your system PATH

## Snippets

| Trigger | Expands to |
|---------|-----------|
| `fn` | `fn name(args) -> Type:` |
| `let` | `let name = value` |
| `if` | `if condition:` |
| `for` | `for item in collection:` |
| `main` | `fn main():` |
| `pr` | `print(message)` |

*(16 total - see `*.sublime-snippet` files in the package)*

## Build System

Press **Ctrl+B** to run the current file with `with run`.

Errors are clickable in the output panel — press **F4** to cycle through them and jump directly to the error location.

## License

MIT

## Running the syntax tests

Open `tests/syntax/syntax_test_with.with` and choose
**Tools -> Build With... -> Syntax Tests** (or `Ctrl+Shift+B`).

Plain `Ctrl+B` selects the With build system instead, which tries to compile
the fixture as a program. The fixture is intentionally full of fragments and
unclosed strings, so the compiler errors it prints are not test failures.
>>>>>>> 70fe226 (feat: add Sublime Text LSP integration (LSP-with/with-sublime))
