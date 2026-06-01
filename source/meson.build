# TECkit core libraries

# Get rc.exe for resource compilation on Windows
rc = find_program('rc', required : host_machine.system() == 'windows')

# TECkit_Engine library (Engine.cpp + zlib)
engine_sources = [
  'Engine.cpp',
]

# RC file handling for Engine
engine_rc_file = 'Engine_ver.rc'
if host_machine.system() == 'windows' and rc.found()
  # Compile RC file to object file
  engine_rc_obj = custom_target(
    'engine_rc',
    input : engine_rc_file,
    output : 'engine_ver.o',
    command : [rc, '@INPUT@', '-o', '@OUTPUT@'],
  )
  engine_sources += engine_rc_obj
endif

libTECkit_Engine = library(
  'TECkit_Engine',
  engine_sources,
  include_directories : [
    include_directories('.'),
    include_directories('Public-headers'),
  ],
  dependencies : [zlib_dep],
  install : true,
  install_dir : get_option('libdir'),
)

# Make Engine library exportable
libTECkit_Engine_dep = declare_dependency(
  link_with : libTECkit_Engine,
  include_directories : include_directories('Public-headers'),
)

# TECkit_Compiler library (Compiler.cpp + UnicodeNames.cpp + zlib)
compiler_sources = [
  'Compiler.cpp',
  'UnicodeNames.cpp',
]

# RC file handling for Compiler
compiler_rc_file = 'Compiler_ver.rc'
if host_machine.system() == 'windows' and rc.found()
  # Compile RC file to object file
  compiler_rc_obj = custom_target(
    'compiler_rc',
    input : compiler_rc_file,
    output : 'compiler_ver.o',
    command : [rc, '@INPUT@', '-o', '@OUTPUT@'],
  )
  compiler_sources += compiler_rc_obj
endif

libTECkit_Compiler = library(
  'TECkit_Compiler',
  compiler_sources,
  include_directories : [
    include_directories('.'),
    include_directories('Public-headers'),
  ],
  dependencies : [zlib_dep],
  install : true,
  install_dir : get_option('libdir'),
)

# Make Compiler library exportable
libTECkit_Compiler_dep = declare_dependency(
  link_with : libTECkit_Compiler,
  include_directories : include_directories('Public-headers'),
)

# Install public headers
install_headers(
  'Public-headers/TECkit_Common.h',
  'Public-headers/TECkit_Compiler.h',
  'Public-headers/TECkit_Engine.h',
  subdir : 'teckit',
)
