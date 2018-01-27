# Compiler Architecture

## Components
- Common -> "TyCommon.lib" [STATIC LIB]
  - common library utilities
- Token -> "TyToken.lib" [STATIC LIB]
  - consumes .tyc code
  - produces list of tokens
- Parse -> "TyParse.lib" [STATIC LIB]
  - consumes list of tokens
  - produces AST
  - classes
    - SymbolTable - map of symbol identifiers to ASTs
    - AST_Program
- CGen -> "TyCGen.lib" [STATIC LIB]
  - consumes (SymbolTable const&)
  - produces LLVM-IR code
    - class 
- TestSystem -> "TyTestSystem.lib" [STATIC LIB]
  - consumes .tytest files
  - namespace "testsystem"

- DevConsole -> "tyx.exe" [EXECUTABLE]
  - tyx [options] target [...other-targets]
  - if unspecified, determines operation to perform based on file extension