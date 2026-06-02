# Learning C

A personal repo for learning the C programming language — notes, experiments, and references.

---

## Installing C

### Linux (Ubuntu/Debian)
```bash
sudo apt update
sudo apt install build-essential
gcc --version  # verify
```

### Linux (Fedora/RHEL)
```bash
sudo dnf install gcc
gcc --version
```

### macOS
Install Xcode Command Line Tools (includes `clang`, which works as `gcc`):
```bash
xcode-select --install
gcc --version
```
Or install via Homebrew for the actual GCC:
```bash
brew install gcc
```

### Windows
Two good options:

**Option 1 — WSL (recommended):** Install [Windows Subsystem for Linux](https://learn.microsoft.com/en-us/windows/wsl/install), then follow the Linux instructions above.

**Option 2 — MinGW:** Download and install [MinGW-w64](https://www.mingw-w64.org/). After install, `gcc` will be available in your terminal.

---

## Compiling and Running a Program

```bash
gcc -Wall -g -o my_program my_program.c
./my_program
```

- `-Wall` — turn on common warnings
- `-g` — include debug info (useful with `gdb`)

---

## Notes Structure

```
notes/
  00_template.md   ← copy this for each new topic
  01_basics.md
  02_pointers.md
  ...
```

Each note file follows the same template: key concepts, syntax, examples, and questions to come back to.
