I can not compile lamiae, and this is my error output  ( yes I installed codeblocks X86_64, and got mingw with sjl bindings! ):

objs64\engine\aa.o:aa.cpp:(.text+0x97): undefined reference to `ovr::enabled'
.objs64\engine\aa.o:aa.cpp:(.text+0x31c): undefined reference to `ovr::enabled'
.objs64\engine\aa.o:aa.cpp:(.text+0xe38): undefined reference to `__cxa_guard_acquire'
.objs64\engine\aa.o:aa.cpp:(.text+0xe64): undefined reference to `__cxa_guard_release'
.objs64\engine\aa.o:aa.cpp:(.text+0x14f9): undefined reference to `__cxa_guard_acquire'
.objs64\engine\aa.o:aa.cpp:(.text+0x1525): undefined reference to `__cxa_guard_release'
.objs64\engine\aa.o:aa.cpp:(.text+0x5668): undefined reference to `__cxa_guard_acquire'
.objs64\engine\aa.o:aa.cpp:(.text+0x5694): undefined reference to `__cxa_guard_release'
.objs64\engine\aa.o:aa.cpp:(.text+0x6e2a): undefined reference to `__cxa_guard_acquire'
.objs64\engine\aa.o:aa.cpp:(.text+0x6e57): undefined reference to `__cxa_guard_release'
c:/mingw64/bin/../lib/gcc/x86_64-w64-mingw32/4.7.1/../../../../x86_64-w64-mingw32/bin/ld.exe: .objs64\engine\aa.o: bad reloc address 0x0 in section `.pdata'
c:/mingw64/bin/../lib/gcc/x86_64-w64-mingw32/4.7.1/../../../../x86_64-w64-mingw32/bin/ld.exe: final link failed: Invalid operation
collect2.exe: error: ld returned 1 exit status
Process terminated with status 1 (2 minutes, 26 seconds)
10 errors, 0 warnings (2 minutes, 26 seconds)


Can you help with this ,,I had to contact you this way as I  could not find your email address.

thx
lee
