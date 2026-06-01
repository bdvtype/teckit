# expat XML parser static library build for Meson

expat_sources = [
  'xmlparse/xmlparse.c',
  'xmlparse/hashtable.c',
  'xmltok/xmlrole.c',
  'xmltok/xmltok.c',
]

expat_lib = static_library(
  'expat',
  expat_sources,
  include_directories : [
    include_directories('xmlparse'),
    include_directories('xmltok'),
  ],
  c_args : [
    '-DXML_DTD',
    '-D_WINDOWS',
  ],
  pic : true,
  install : false,
)

# Export expat as a dependency
expat_dep = declare_dependency(
  link_with : expat_lib,
  include_directories : [
    include_directories('xmlparse'),
    include_directories('xmltok'),
  ],
  compile_args : ['-DXML_DTD'],
)
