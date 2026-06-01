# TECkit tools: teckit_compile, txtconv, sfconv

# Get rc.exe for resource compilation on Windows
rc = find_program('rc', required : host_machine.system() == 'windows')

# teckit_compile tool
teckit_compile_sources = ['../source/Sample-tools/TECkit_Compile.cpp']

# RC file for teckit_compile
teckit_compile_rc = '../source/Sample-tools/TECkit_Compile_ver.rc'
if host_machine.system() == 'windows' and rc.found()
  teckit_compile_rc_obj = custom_target(
    'teckit_compile_rc',
    input : teckit_compile_rc,
    output : 'teckit_compile_ver.o',
    command : [rc, '@INPUT@', '-o', '@OUTPUT@'],
  )
  teckit_compile_sources += teckit_compile_rc_obj
endif

executable(
  'teckit_compile',
  teckit_compile_sources,
  include_directories : [
    include_directories('../source/Public-headers'),
    include_directories('../source'),
  ],
  dependencies : [libTECkit_Compiler_dep],
  install : true,
  install_dir : get_option('bindir'),
)

# txtconv tool
txtconv_sources = ['../source/Sample-tools/TxtConv.cpp']

# RC file for txtconv
txtconv_rc = '../source/Sample-tools/TxtConv_ver.rc'
if host_machine.system() == 'windows' and rc.found()
  txtconv_rc_obj = custom_target(
    'txtconv_rc',
    input : txtconv_rc,
    output : 'txtconv_ver.o',
    command : [rc, '@INPUT@', '-o', '@OUTPUT@'],
  )
  txtconv_sources += txtconv_rc_obj
endif

executable(
  'txtconv',
  txtconv_sources,
  include_directories : [
    include_directories('../source/Public-headers'),
    include_directories('../source'),
  ],
  dependencies : [libTECkit_Engine_dep],
  install : true,
  install_dir : get_option('bindir'),
)

# sfconv tool
sfconv_sources = [
  '../SFconv/SFconv.cpp',
  '../SFconv/UtfCodec.cpp',
]

# RC file for sfconv
sfconv_rc = '../SFconv/SFconv_ver.rc'
if host_machine.system() == 'windows' and rc.found()
  sfconv_rc_obj = custom_target(
    'sfconv_rc',
    input : sfconv_rc,
    output : 'sfconv_ver.o',
    command : [rc, '-I../source/Sample-tools', '@INPUT@', '-o', '@OUTPUT@'],
  )
  sfconv_sources += sfconv_rc_obj
endif

executable(
  'sfconv',
  sfconv_sources,
  include_directories : [
    include_directories('..'),
    include_directories('../source/Public-headers'),
    include_directories('../source'),
    include_directories('../SFconv'),
    include_directories('../SFconv/expat/xmlparse'),
    include_directories('../SFconv/expat/xmltok'),
  ],
  cpp_args : ['-std=c++11'],
  dependencies : [libTECkit_Engine_dep, expat_dep],
  install : true,
  install_dir : get_option('bindir'),
)
