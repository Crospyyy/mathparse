# The Project

This is a calculator intended to provide quick and accurate answers to simple everyday tasks.

# How to Run

## Option 1: Install

Install the programm using one of the pre-build packages from the [latest release](https://github.com/Crospyyy/mathparse/releases/latest).

## Option 2: Build yourself

### Required Software

- Rust (https://rustup.rs/)
- Windows Bundling Tools
  - Wix Toolset 3 (https://github.com/wixtoolset/wix3/releases)
  - cargo-wix (https://crates.io/crates/cargo-wix)
- Fedora Bundling Tools
  - cargo-generate-rpm (https://crates.io/crates/cargo-generate-rpm)

### Option 1: Run without installation

> [!WARNING]
> Directly running the binary produced by `cargo build` on Linux might cause the keyboard shortcuts to not work. To fix this, you can install the binary as an application on your computer using for example a '.rpm' file.

```sh
# Build the binary
cargo build --locked --package quickmafs --release

# Run the binary
# - Windows:
.\target\release\quickmafs.exe
# - Linux:
./target/release/quickmafs
```

### Option 2: Build Package and Install

> [!NOTE]
> This is the recomended way to run the program since it ensures the right environment for the calculator shortcuts to work properly.

```sh
# Windows
.\package-as-msi.ps1

# Linux
.\package-as-rpm.sh
```

# How to Use

By default, the calculator window will be minimized and (in release mode) no icon will be visible in the taskbar.
To open the calculator window, press ALT+SPACE. To minimize the Window again, press ESC or click somewhere
outside the window. If you want to keep the window open, open the context menu by right-clicking somewhere on an
empty area of the window and selecting 'Pin the window'.

**Rounding**\
You can change the rounding of the displayed number by opening the corresponding menu using the gear icon at the
top right and inputting the desired value. The rounding is measured in significant digits.

**Defining Symbols**\
You can define two types of symbols: variables and functions.

- Variables: `var_123 = ...`
- Functions: `fun_123(param1, param2, param2) = ...`

These symbols will remain in available until 'Clear Symbols' is pressed.
Clearing the history does not clear the defined symbols.

# Limitations

- Using large exponents somewhere in the formula _might_ cause the calculator to freeze up.

# Internal Calculation Logic

Whenever possible, calculations are performed using rational numbers.
This enables exact results with no rounding errors.
(The final _displayed_ result will be rounded to the specified number of significant digits.)
In cases where it is not possible to use rationals, the calculator falls back
to using large floating point numbers. You can observe this whenever the result
includes something like '(1024-bit precision)'. The chosen size of the floating
point numbers means that in almost all cases, the result will still be accurate.
