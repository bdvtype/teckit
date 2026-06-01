# Meson/Ninja Build System for TECkit on Windows

## Overview

This repository includes a **Meson build system** designed specifically for **Windows builds** using Visual Studio (MSVC) or MinGW compilers with the Ninja build tool.

- **For Windows**: Use Meson/Ninja (see instructions below)
- **For Linux/macOS**: Use the Autotools build system (`./autogen.sh && ./configure && make`)

## Key Features of the Meson Build

- **Static compilation** of zlib and expat dependencies (no external options needed)
- **Streamlined Windows support** with MSVC and MinGW
- **Out-of-tree builds** to keep source directory clean
- **Fast incremental builds** with Ninja
- **Cross-compilation ready** for Windows from other platforms

## Prerequisites

### Windows Development Tools

- **Meson** build system (>= 0.56.0)
- **Ninja** build tool
- **Visual Studio 2019+** or **MinGW** with GCC/G++
- **Resource Compiler (rc.exe)** for Windows executables (included with Visual Studio)

### Installation

On Windows with Visual Studio:
```cmd
pip install meson ninja
```

On Windows with MinGW:
```cmd
pip install meson ninja
# or via package manager
choco install meson ninja  # if using Chocolatey
```

On Linux (for cross-compilation to Windows):
```bash
sudo apt install meson ninja-build mingw-w64
pip install meson ninja
```

## Building with Meson

### 1. Configure the Build

From the repository root, create a build directory:

```bash
meson setup build
```

**Optional: Specify a cross-compilation toolchain**

For MinGW cross-compilation on Linux:
```bash
meson setup --cross-file mingw-w64-i686.ini build
meson setup --cross-file mingw-w64-x86_64.ini build
```

For MSVC on Windows:
```cmd
meson setup --backend vs build
```

### 2. Build the Project

```bash
meson compile -C build
```

Or using Ninja directly:
```bash
cd build
ninja
```

**Build duration**: ~2-3 minutes on standard hardware

### 3. Install (Optional)

```bash
meson install -C build --destdir C:\install-prefix
```

## Build Outputs

After a successful build, the following artifacts are created in the `build` directory:

### Libraries
```
build/source/libTECkit_Engine.dll   (or .so/.dylib on Linux)
build/source/libTECkit_Compiler.dll
```

### Executables
```
build/bin/teckit_compile.exe
build/bin/txtconv.exe
build/bin/sfconv.exe
```

### Static Dependencies (Internal)
```
build/zlib-1.2.13/libzlib.a         (statically linked)
build/SFconv/expat/libexpat.a       (statically linked)
```

## Project Structure

The Meson build system uses the following configuration files:

```
teckit/
├── meson.build                    # Root build configuration
├── meson_options.txt              # Build options
├── config.h                       # Configuration header (Meson-specific)
├── zlib-1.2.13/
│   └── meson.build               # zlib static library build
├── SFconv/expat/
│   └── meson.build               # expat static library build
├── source/
│   └── meson.build               # TECkit libraries (Engine, Compiler)
└── bin/
    └── meson.build               # Tools (teckit_compile, txtconv, sfconv)
```

## Libraries and Tools

### libTECkit_Engine
The core encoding conversion engine library.
- **Source**: `source/Engine.cpp`
- **Depends on**: zlib (static)

### libTECkit_Compiler
The mapping table compiler library.
- **Source**: `source/Compiler.cpp`, `source/UnicodeNames.cpp`
- **Depends on**: zlib (static)

### Tools

**teckit_compile**
- Compiles mapping descriptions (`.map` files) into binary tables (`.tec` files)
- Links against libTECkit_Compiler

**txtconv**
- Simple text encoding conversion tool
- Links against libTECkit_Engine

**sfconv**
- Converts Standard Format files to Unicode
- Links against libTECkit_Engine and expat (static)
- Requires C++11 support

## Configuration and Options

The Meson build for Windows has minimal configuration options since zlib and expat are always statically compiled.

**Standard Meson options** (can be set via command line):

```bash
meson setup build \
  -Dprefix=/custom/install/path \
  -Dlibdir=lib64 \
  -Dbindir=bin
```

**Windows-specific behavior**:
- All dependencies (zlib, expat) are built as static libraries and linked into the TECkit libraries
- Resource files (.rc) are compiled to include version information
- MSVC: Uses `/D_CRT_SECURE_NO_WARNINGS` to avoid deprecation warnings

## Compiler Support

### MSVC (Visual Studio)
```bash
meson setup build
meson compile -C build
```

### MinGW (GCC on Windows)
```bash
meson setup build
meson compile -C build
```

### Cross-compilation from Linux to Windows
```bash
# 32-bit (i686)
meson setup --cross-file /usr/share/meson/cross/linux-mingw-w64-i686.ini build

# 64-bit (x86_64)
meson setup --cross-file /usr/share/meson/cross/linux-mingw-w64-x86-64.ini build
```

## Platform Detection

The Meson build system includes a warning if used on non-Windows platforms:

```
WARNING: Meson build system is designed for Windows. For Linux/macOS, use Autotools.
```

This is expected and does not affect the build. For Linux and macOS, use the traditional Autotools build:

```bash
./autogen.sh
mkdir build && cd build
../configure
make
make check
```

## Troubleshooting

### Problem: `rc.exe` not found

**Solution**: Install Visual Studio with C++ tools or MinGW with resource compiler support.

On MinGW (Windows):
```cmd
choco install mingw-w64-full
```

On Linux (cross-compile):
```bash
sudo apt install mingw-w64-tools
```

### Problem: Ninja not found

**Solution**:
```bash
pip install ninja
# or
sudo apt install ninja-build
```

### Problem: Meson version too old

**Solution**:
```bash
pip install --upgrade meson
```

### Problem: Build fails with dependency errors

**Solution**: Ensure all prerequisites are installed:
```bash
# Windows (MSVC)
pip install meson ninja

# Linux (MinGW cross-compile)
sudo apt install build-essential mingw-w64 meson ninja-build
pip install --user meson ninja
```

## Comparing Meson vs. Autotools

| Feature | Meson | Autotools |
|---------|-------|-----------|
| **Purpose** | Windows builds with MSVC/MinGW | Linux, macOS, Unix builds |
| **Build tool** | Ninja | GNU Make |
| **Configuration** | Python-based (meson.build) | M4 macro-based (configure.ac) |
| **Speed** | Fast (Ninja is quick) | Moderate |
| **Setup complexity** | Simple (no autoreconf needed) | Moderate (requires autoconf/automake) |

## Development Workflow

For Windows developers:

```bash
# First-time setup
git clone <repo>
cd teckit
meson setup build
cd build

# Build
ninja

# After changes
ninja

# Install
meson install --destdir C:\staging

# Run tests (if test infrastructure is added to Meson)
meson test -C .
```

## Future Enhancements

Potential improvements to the Meson build:

1. Add test targets to `bin/meson.build` (optional)
2. Add pkg-config file generation for library usage
3. Add support for building Python/Perl bindings
4. Add documentation generation support

## Additional Resources

- [Meson Documentation](https://mesonbuild.com/)
- [Ninja Build System](https://ninja-build.org/)
- [Visual Studio Build Tools](https://visualstudio.microsoft.com/downloads/)
- [MinGW-w64 Project](https://www.mingw-w64.org/)

## License

The Meson build system configuration files (meson.build, meson_options.txt, config.h) are part of the TECkit project and are covered under the same license terms as the source code (CPL1.0 or LGPL2.1+).
