# GCC and Clang

### command line

```text
gcc -masm=intel  ...
clang -masm=intel  ...
```

# GDB

### .gdbibit

```text
set pagination off
set disassembly-flavor intel
tui new-layout hsplit {-horizontal src 1 asm 1 } 2 cmd 1
layout hsplit
focus cmd
set pagination on
```

# objdump

### command line

```
objdump -M intel  ... 
```

# autotools

### configure.ac

```m4
AC_CHECK_DECL([__i386__], AS_VAR_SET([host_asm_opt], ["-masm=intel -msse2 -mfpmath=sse"]))
AC_CHECK_DECL([__amd64__], AS_VAR_SET([host_asm_opt], ["-masm=intel"]))
```

### Makefile.am

```makefile
AM_CPPFLAGS = @host_asm_opt@
```
