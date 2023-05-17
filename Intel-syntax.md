# The AT&T syntax for x86 is a horrible mistake. The decision to put up with that piece of evilness is even more horrible.

1. `xmm0 = xmm1 * xmm2 + xmm3`
    * should read `vfmaddpd xmm0, xmm1, xmm2, xmm3`,
    * instead of `vfmaddpd %xmm3, %xmm2, %xmm1, %xmm0`.
2. `IF eax IS GREATER THAN ecx THEN GO TO label`
    * should read `cmp eax, ecx; jg label`,
    * instead of `cmpl %ecx, %eax; jg label` which Plan 9 dogs [seem to have been aware](https://cmc.gitbook.io/go-internals/chapter-i-go-assembly) but they refuse to correct all the others.
3. `st(3) -= st`
    * should read `fsub st(3), st`,
    * instead of `fsubr %st, %st(3)` which has [the bug only because of its retardness about order of operands](https://sourceware.org/binutils/docs/as/i386_002dBugs.html).
4. `eax = ecx + edx * 2 + 42`
    * should read `lea eax, dword ptr [rcx + rdx * 2 + 42]`,
    * instead of `leal 42(%rcx,%rdx,2), %eax`.

And [Why no one should use the AT&T syntax ever, for any reason, under any circumstances](https://outerproduct.net/2021-02-13_att-asm.html).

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
