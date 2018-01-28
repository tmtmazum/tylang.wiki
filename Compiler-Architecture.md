## Folder Structure
- tylang/  
  - src/  
    - common/ {..}
    - token/ {..}
    - parse/ {..}
    - cgen/ {..}
    - testsystem/ {..}
    - CMakeLists.txt
  - external/  
    - cppcoretools/ {..}
    - tinyxml2/ {..}
  - tests/
  - bin/

# Compiler Architecture

## Components
- common -> "tycommon.lib" [STATIC LIB]
  - common library utilities
- token -> "tytoken.lib" [STATIC LIB]
  - consumes .tyc code
  - produces list of tokens
- parse -> "typarse.lib" [STATIC LIB]
  - consumes list of tokens
  - produces AST
  - classes
    - SymbolTable - map of symbol identifiers to ASTs
    - AST_Program
- cgen -> "tycgen.lib" [STATIC LIB]
  - consumes (SymbolTable const&)
  - produces LLVM-IR code
    - class 
- testsystem -> "tytestsystem.lib" [STATIC LIB]
  - consumes .tytest files
  - namespace "testsystem"

- devconsole -> "tyx.exe" [EXECUTABLE]
  - tyx [options] target [...other-targets]
  - if unspecified, determines operation to perform based on file extension