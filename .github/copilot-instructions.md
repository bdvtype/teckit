# TECkit Repository Guide for Copilot Cloud Agent

## Repository Overview

**TECkit** is a low-level toolkit for converting between text encodings. It supports the Unicode 17.0.0 character repertoire and provides:

- **Core Library**: TECkit engine for encoding conversions
- **Binary Mapping Tables**: `.tec` format files compiled from human-readable `.map` descriptions
- **Command-line Tools**:
  - `teckit_compile`: Compiler for creating binary mapping tables from plain-text descriptions
  - `txtconv`: Simple text encoding conversion tool
  - `sfconv`: Convert legacy encoded Standard Format files to Unicode

**Repository Size**: ~11 MB | **Primary Languages**: C (49.1%), C++ (39.4%), Shell (4.3%), Ada, C#, Pascal

**Default Branch**: `master`

---

## Build Environment & Prerequisites

### Required Tools
- **autoconf** 2.69+ (AC_PREREQ requirement)
- **automake** 1.11+
- **libtool** (for library management)
- **gcc/g++** or **clang** (C and C++ compilers)
- **perl** 5+ (for test suite: `test/dotests.pl`)
- **make** (GNU make preferred)

### Optional Build Dependencies
- **zlib**: Uses bundled zlib-1.2.13 by default (can use system zlib with `--with-system-zlib`)
- **libexpat**: Uses bundled expat or system library if available (for `sfconv` tool)

### Platform-Specific Tools
- **Windows cross-compilation**: `gcc-mingw-w64-i686`, `g++-mingw-w64-i686`, `gcc-mingw-w64-x86-64`, `g++-mingw-w64-x86-64`
- **Linux Packaging**: `devscripts`, `fakeroot`, `build-essential`, `debhelper`, `cdbs`, `dos2unix`, `groff`

---

## Build Workflow

### 1. Initialize Build Environment (One-time)
Always required if `configure` script is missing:
```bash
./autogen.sh
```
This generates `configure` and Makefile templates using autoconf, automake, and libtool. Must complete successfully before any build.

### 2. Create Out-of-Tree Build Directory
```bash
mkdir build
cd build
```
**Important**: Out-of-tree builds are required to avoid polluting source tree. The `build` directory is gitignored.

### 3. Configure
```bash
../configure
```

**Common configure options**:
- `--prefix=<path>`: Installation directory (default: `/usr/local`)
- `--enable-debug`: Enable debug symbols and warnings (sets -O0, -g, -Wall, -Wextra, -Werror)
- `--enable-final`: Optimize for release (-O3 -DNDEBUG)
- `--with-system-zlib`: Use system zlib instead of bundled
- `--without-system-zlib`: Force bundled zlib (default)
- `--with-old-lib-names`: Use old Windows library names (`TECkit_x86.la`, `TECkit_Compiler_x86.la`)

### 4. Build
```bash
make
```
Builds shared libraries (`libTECkit.la`, `libTECkit_Compiler.la`) and executables (`teckit_compile`, `txtconv`, `sfconv`).

### 5. Run Tests
```bash
make check
```
Runs `test/dotests.pl` via TESTS_ENVIRONMENT with:
- `BINDIR=$(top_builddir)/bin` - Path to compiled binaries
- `SRCDIR=$(srcdir)` - Path to test data files

View test output: `cat test/dotests.pl.log`

### 6. Install (Optional)
```bash
make install
# Or to a staging directory:
make install DESTDIR=/tmp/staging
```

---

## Complete Build Sequence (Validated)

From repository root:
```bash
./autogen.sh                    # Generate configure script
mkdir build && cd build         # Create out-of-tree build directory
../configure                    # Run configure with desired options
make                            # Build libraries and binaries
make check                      # Run test suite (recommended)
cat test/dotests.pl.log        # Review test results (optional)
```

**Build Duration**: ~2-3 minutes on standard hardware
**Test Duration**: ~30-60 seconds

---

## Project Layout

### Directory Structure
```
teckit/
├── .github/                    # GitHub configuration
├── .gitignore                  # Excludes: m4/, build/, linux-build/, mac-build/, windows-build/, etc.
├── autogen.sh                  # Bootstrap script to generate configure
├── configure.ac                # Autoconf configuration template
├── Makefile.am                 # Top-level Automake file
├── source/                     # Core TECkit engine and compiler source
│   ├── Makefile.am
│   ├── Engine.cpp              # Text encoding conversion engine
│   ├── Compiler.cpp            # Mapping table compiler
│   ├── UnicodeNames.cpp        # Unicode data
│   ├── Public-headers/         # Public API headers
│   ├── Sample-tools/           # Tool source code
│   ├── teckitjni/              # Java Native Interface bindings
│   └── Perl/                   # Perl bindings and wrappers
├── lib/                        # Library build output directory
│   └── Makefile.am
├── bin/                        # Executable build output and tool sources
│   ├── Makefile.am
│   └── (tool sources from source/Sample-tools/)
├── test/                       # Test suite
│   ├── Makefile.am
│   ├── dotests.pl              # Main test runner (Perl)
│   ├── *.map                   # Test mapping files
│   ├── *.tec                   # Compiled test tables
│   ├── *.txt                   # Test data files
│   └── *.xml                   # Test configuration files
├── docs/                       # Documentation
│   ├── Makefile.am
│   ├── TECkit_Language.pdf
│   ├── TECkit_Binary_Format.pdf
│   ├── TECkit_Tools.pdf
│   ├── *.1                     # Man pages
├── SFconv/                     # Standard Format conversion tool
│   ├── SFconv.cpp
│   ├── UtfCodec.cpp
│   └── expat/                  # Bundled libexpat XML parser
├── zlib-1.2.13/                # Bundled zlib compression library
├── debian-src/                 # Debian packaging templates
├── mac-installer/              # macOS package creation
├── build-linux-binaries.sh     # Linux binary release build script
├── build-linux-package.sh      # Debian package build script
├── build-mac-binaries.sh       # macOS binary build script
├── build-windows-binaries.sh   # Windows cross-compile script
├── build-windows-common        # Windows build configuration
├── build-windows-package.sh    # Windows package creation script
├── NEWS                        # Release notes and version history
├── README.md                   # Main documentation
└── installed-top.pc.in         # pkg-config template
```

### Key Configuration Files
- **configure.ac**: Master autoconf template (version 2.5.13)
- **Makefile.am** files: Automake templates in root, lib/, bin/, test/, docs/, source/
- **.gitignore**: Excludes autotools output and build directories

### Critical Paths
- **Main engine**: `source/Engine.cpp` and `source/Engine.h`
- **Compiler**: `source/Compiler.cpp`
- **Unicode data**: `source/UnicodeNames.cpp` and `source/NormalizationData.c`
- **Test runner**: `test/dotests.pl` (Perl)
- **Tools**: `source/Sample-tools/` (TECkit_Compile.cpp, TxtConv.cpp, sfconv.cpp)

---

## Continuous Integration & Validation

### CI/CD Pipeline (.travis.yml)
Runs on **Linux (Ubuntu Bionic)** with **GCC and Clang**:

**Standard Build (x86_64, arm64, ppc64le, s390x)**:
```bash
./autogen.sh
./build-linux-binaries.sh
```

**Windows Cross-Compile Build**:
```bash
./autogen.sh
./build-windows-binaries.sh
./build-windows-package.sh
```

**Ubuntu Package Build**:
```bash
./autogen.sh
./build-linux-package.sh -us -uc
```

**macOS Build**:
```bash
./autogen.sh
./build-mac-binaries.sh
```

### Test Suite Validation
The test suite (executed by `make check`) verifies:
1. **Mapping compilation**: Compiles `.map` files to `.tec` format (compressed and uncompressed)
2. **Text conversion**: Tests encoding conversion with `txtconv` tool
3. **Round-trip conversion**: Verifies data integrity in both directions
4. **UTF-16 and normalization**: Tests various Unicode formats (NFC, NFD)
5. **SFM conversion**: Tests Standard Format file processing with `sfconv`
6. **Unicode normalization**: Validates all 5 normalization test columns

**Test Data Files**:
- `SILGreek2004-04-27.map`: Greek mapping definition
- `ISO-8859-1.map`: Latin-1 mapping
- `Mrk-GNT.sf`: Standard Format test file
- `NormalizationTest.txt`: Unicode normalization test cases

---

## Common Development Tasks

### After Pulling Changes
Always regenerate if `configure` changed:
```bash
./autogen.sh
cd build && make
```

### Clean Build
```bash
rm -rf build
mkdir build && cd build
../configure
make
```

### Incremental Build
From within `build/`:
```bash
make  # Rebuilds only changed files
```

### Debug Build
```bash
../configure --enable-debug --prefix=/tmp/teckit-debug
make
make check  # Verify with tests
```

### Release Build
```bash
../configure --enable-final --prefix=/tmp/teckit-release
make
```

---

## Important Implementation Details

### Language Standards
- **C**: Uses POSIX APIs (stdlib.h, string.h checked)
- **C++**: C++11 required for `sfconv` tool (sfconv_CXXFLAGS = -std=c++11)

### Compiler Warnings
When debug mode is enabled, compilation enforces:
- `-Wall -Wextra -Werror`: Treat warnings as errors
- `-Wno-unknown-pragmas`: Allow pragma directives

### Windows-Specific Notes
- Version 2.5.7+ includes both 32-bit and 64-bit builds
- 32-bit needs `libgcc_s_sjlj-1.dll`; 64-bit needs `libgcc_s_seh-1.dll`
- No longer requires `libwinpthread-1.dll` (2.5.7+)
- Resource compilation (RC) support for version info files

### Library Naming
- Modern (default): `libTECkit.la`, `libTECkit_Compiler.la`
- Legacy Windows mode (--with-old-lib-names): `TECkit_x86.la`, `TECkit_Compiler_x86.la`

### Dependency Management
- **zlib** is required; either bundled or system (auto-detected)
- **libexpat** is optional but recommended; bundled as fallback
- **Unicode data** is baked into compiled libraries (updated with new Unicode versions)

---

## Troubleshooting & Known Issues

### Missing configure Script
**Error**: `./configure: No such file or directory`
**Solution**: Run `./autogen.sh` first

### Autotools Not Available
**Error**: `libtoolize: command not found`
**Solution**: Install autotools package (macOS: use MacPorts or Homebrew; Linux: use apt/yum)

### zlib Conflicts
**Error**: Linking fails due to zlib symbols
**Solution**: Use `--with-system-zlib` if system zlib is available, or rebuild with bundled version

### Test Script Permissions
**Error**: `test-driver: Permission denied`
**Solution**: Ensure `chmod +x test/dotests.pl`; automake handles this on reconfigure

### Out-of-Tree Build Requirement
**Note**: In-tree builds pollute source directory; always use separate build directory

---

## Trust These Instructions

**Important**: Follow the sequences documented above exactly as written. They have been validated for:
- Successful build on Linux, macOS, and Windows (cross-compile)
- All test cases passing
- Correct prerequisite handling
- Proper dependency resolution

If you encounter issues not covered here or suspect documentation is incorrect:
1. Verify the error matches exactly what's documented
2. Check if following the exact sequence resolves it
3. Only then search for additional information—but flag the discrepancy

**Documentation Last Validated**: Repository commit `524cc4c` (2025-12-16)
