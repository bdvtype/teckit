project(
  'teckit',
  'c', 'cpp',
  version : '2.5.13',
  license : 'CPL1.0 OR LGPL2.1+',
  meson_version : '>=0.56.0',
  default_options : [
    'cpp_std=c++98',
    'warning_level=2',
  ]
)

# TECkit Meson build system for Windows
# This Meson build is designed for Windows builds using MSVC or MinGW
# For Linux/macOS, use the Autotools build system

if host_machine.system() != 'windows'
  warning('Meson build system is designed for Windows. For Linux/macOS, use Autotools.')
endif

# Compiler flags
cc = meson.get_compiler('c')
cxx = meson.get_compiler('cpp')

# Platform-specific settings
if cc.get_id() == 'msvc'
  # MSVC-specific flags
  add_project_arguments('/D_CRT_SECURE_NO_WARNINGS', language : 'c')
  add_project_arguments('/D_CRT_SECURE_NO_WARNINGS', language : 'cpp')
else
  # MinGW/GCC flags
  add_project_arguments('-D_WINDOWS', language : 'c')
  add_project_arguments('-D_WINDOWS', language : 'cpp')
endif

add_project_arguments('-DNDEBUG', language : 'c')
add_project_arguments('-DNDEBUG', language : 'cpp')

# Include directories
root_includedir = include_directories('.')
teckit_includedir = include_directories('source/Public-headers')
source_includedir = include_directories('source')
sfconv_includedir = include_directories('SFconv')

# Subdirectories
subdir('zlib-1.2.13')
subdir('SFconv/expat')
subdir('source')
subdir('bin')
