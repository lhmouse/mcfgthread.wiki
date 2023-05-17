# The AT&T syntax for x86 is a horrible mistake. The decision to put up with that piece of evilness is even more horrible.

## GCC and Clang

### ~/.bashrc

```sh
alias gcc='gcc -masm=intel'
alias g++='g++ -masm=intel'
alias clang='clang -masm=intel'
alias clang++='clang++ -masm=intel'
```

## GDB

### ~/.gdbibit

```text
set pagination off
set disassembly-flavor intel
tui new-layout hsplit {-horizontal src 1 asm 1 } 2 cmd 1
layout hsplit
focus cmd
set pagination on
```

## objdump & kcachegrind

### ~/.bashrc

```sh
alias objdump='objdump -Mintel'
OBJDUMP='objdump -Mintel'
```

### (and globally; you need root) /etc/environment 

```sh
OBJDUMP='objdump -Mintel'
```

## autotools

### configure.ac

```m4
AC_CHECK_DECL([__i386__], AS_VAR_SET([host_asm_opt], ["-masm=intel -msse2 -mfpmath=sse"]))
AC_CHECK_DECL([__amd64__], AS_VAR_SET([host_asm_opt], ["-masm=intel"]))
```

### Makefile.am

```makefile
AM_CPPFLAGS = @host_asm_opt@
```
