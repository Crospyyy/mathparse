# The Project

This is a calculator intended to provide quick and accurate results for simple everyday tasks.

<img width="550" height="400" alt="mathparse" src="https://github.com/user-attachments/assets/432977e9-666a-4b57-8806-32a7e0a4f746" />

# How to Run

## Option 1: Install

Install the program using one of the pre-built packages from the [latest release](https://github.com/Crospyyy/mathparse/releases/latest).

## Option 2: Build yourself

### Required Software

- Rust (https://rustup.rs/)
- Windows Bundling Tools
  - WiX Toolset 3 (https://github.com/wixtoolset/wix3/releases)
  - cargo-wix (https://crates.io/crates/cargo-wix)
- Linux RPM Bundling Tools
  - cargo-generate-rpm (https://crates.io/crates/cargo-generate-rpm)

### Run without installation

> [!WARNING]
> Directly running the binary produced by `cargo build` on Linux might cause the keyboard shortcuts to not work. To fix this, you can install the binary as an application on your computer using, for example, a '.rpm' file.

```sh
# Build the binary
cargo build --locked --package quickmafs --release

# Run the binary
# - Windows:
.\target\release\quickmafs.exe
# - Linux:
./target/release/quickmafs
```

### Build Package and Install

> [!NOTE]
> This is the recommended way to run the program, as it ensures the right environment for the calculator shortcuts to work properly.

#### Windows

Build the application and create the bundle:

```sh
.\package-as-msi.ps1
```

Install the application using the `.msi` file in `target\wix`.

#### Linux

Build the application and create the bundle:

```sh
./package-as-rpm.sh
```

Install the application using the `.rpm` file in `target/generate-rpm`.

# How to Use

> [!NOTE]
> On Linux, when first starting the calculator, you will be prompted to select a shortcut to use to open up the calculator.\
> On Windows this is not necessary and ALT+SPACE is automatically selected as the shortcut.

By default, the calculator window will be minimized and no icon will be visible in the taskbar.
To open the calculator window, press the selected shortcut. To minimize the window again, press ESC twice or click somewhere
outside the window. If you want to keep the window open, open the context menu by right-clicking on an
empty area of the window and selecting 'Pin the window'.

**Performing Calculations**\
Just type in some calculation like `1*2+3` and the result will show up below the input.\
This calculator also has some built-in functions which you can find in the 'Defined Symbols' tab. To call a function, you can use the syntax `fun_123(param1, param2, param3)`.

**Defining Symbols**\
You can define two types of symbols: variables and functions.

- Variables: `var_123 = ...`
- Functions: `fun_123(param1, param2, param3) = ...`

These symbols will remain available until 'Clear Symbols' is pressed or the application is closed.
Clearing the history does not clear the defined symbols.

**Rounding**\
You can change the rounding of the displayed number by opening the corresponding menu using the gear icon at the
top right and inputting the desired value. The rounding is measured in significant digits.

# Limitations

- Using large exponents somewhere in the formula _might_ cause the calculator to freeze up.

# Internal Calculation Logic

Whenever possible, calculations are performed using rational numbers.
This enables exact results with no rounding errors.
(The final _displayed_ result will be rounded to the specified number of significant digits.)
In cases where it is not possible to use rationals, the calculator falls back
to using large floating-point numbers. You can observe this whenever the result
includes something like '(1024-bit precision)'. The chosen size of the floating-point numbers means that in almost all cases, the result will still be accurate.
