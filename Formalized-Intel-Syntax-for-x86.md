# Motivation

The assembly language for x86 and x86-64 involves two major variations of syntax: the _Microsoft assembler (MASM) syntax_ and the _GNU assembler (GAS) syntax_. The MASM syntax, also known as the _Intel syntax_, is prescriptive in Intel Software Developer Manual, and is used extensively by many non-GNU tools. The GNU syntax, also known as the _AT&T syntax_, derives from PDP-11 assembly to create Unix, and is default and dominant in the post-Unix world.

The advantages of the MASM syntax are:
1. It looks more modern, closer to many other assembly languages, such as ARM, MIPS and RISC-V.
2. It is the syntax in Intel and AMD documentation.

The disadvantages of the MASM syntax are:
1. MASM is proprietary software.
2. The syntax has not been formally defined, and causes ambiguity sometimes.

For instance, the Intel Software Developer Manual contains this line:
```asm
MOV EBX, RAM_START
```

This is ambiguous in two ways. First, it could be interpreted as either of
```asm
MOV EBX, OFFSET RAM_START        ; movl $RAM_START, %ebx
MOV EBX, DWORD PTR [RAM_START]   ; movl RAM_STAR, %ebx
```

Second, on x86-64 the address might be RIP-relative or absolute, as in
```text
8B 1D    78 56 34 12        ; movl 0x12345678(%rip), %ebx
8B 1C 25 78 56 34 12        ; movl 0x12345678, %ebx
```


[^1]: https://gcc.gnu.org/bugzilla/show_bug.cgi?id=53929
[^2]: https://sourceware.org/binutils/docs/as/i386_002dBugs.html
