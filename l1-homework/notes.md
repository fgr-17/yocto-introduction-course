# l1-hw dynamic linking

All the tools used (readelf, nm, etc) are used with the prefix `aarch64--linux-`

## `NEEDED` entry for the library

`readelf -d build/hello` shows this NEEDED entry:

```bash

$TC-readelf -d build/hello

Dynamic section at offset 0xd70 contains 30 entries:
  Tag        Type                         Name/Value
 0x0000000000000001 (NEEDED)             Shared library: [libmessage.so]
 0x0000000000000001 (NEEDED)             Shared library: [libc.so.6]

```

Linking with `-Lbuild -lmessage` writes that NEEDED name. It does not choose the directory used at run time.

## print_message

`nm build/main.o` and `nm -D build/main` mark `print_message` as `U` (undefined). The executable refers to it and does not contain the function.

```bash
$TC-nm build/main.o
0000000000000000 T main
                 U print_message
```

`nm build/message.o` and `nm -D build/libmessage.so` mark it as `T` (defined in the text section). In this build the definition in `libmessage.so` is at address `0x5c4`.

```bash
$TC-nm build/message.o
                 U printf
0000000000000000 T print_message

froux@server ~/cursos/yocto-iomico/tasks/l1-hw 18:54:51
$ $TC-nm build/libmessage.so
00000000000004e0 t call_weak_fn
0000000000002008 b completed.0
                 w __cxa_finalize@GLIBC_2.17
0000000000000500 t deregister_tm_clones
0000000000000570 t __do_global_dtors_aux
0000000000001db0 d __do_global_dtors_aux_fini_array_entry
0000000000002000 d __dso_handle
0000000000001db8 a _DYNAMIC
00000000000005e4 t _fini
00000000000005c0 t frame_dummy
0000000000001da8 d __frame_dummy_init_array_entry
00000000000006f0 r __FRAME_END__
0000000000001fd8 a _GLOBAL_OFFSET_TABLE_
                 w __gmon_start__
0000000000000620 r __GNU_EH_FRAME_HDR
0000000000000470 t _init
                 w _ITM_deregisterTMCloneTable
                 w _ITM_registerTMCloneTable
                 U printf@GLIBC_2.17
00000000000005c4 T print_message
0000000000000530 t register_tm_clones
0000000000002008 d __TMC_END__
```

## C output routine

`message.c` calls `printf`. `nm -D build/libmessage.so` shows `printf@GLIBC_2.17` as undefined, and `readelf -d build/libmessage.so` has one NEEDED entry: `libc.so.6`. That library supplies `printf`.

## How the loader finds libmessage.so

The executable is linked with `-Wl,-rpath,'$ORIGIN'`. `readelf -d build/main` reports:

    (RPATH)  Library rpath: [$ORIGIN]

`$ORIGIN` is the directory that contains the executable. After `main` and `libmessage.so` are copied together to another machine, the dynamic loader looks beside the binary. The RPATH does not contain a host absolute path.

`LD_LIBRARY_PATH` would also work, but it has to be set in every shell that runs the program. `$ORIGIN` travels inside the ELF file, so the pair of files is enough.


## Emulation on QEMU on ARM

Running the binary on ARM emulated over QEMU

```bash
qemu-aarch64 -L /usr/aarch64-linux-gnu ./build/hello
Hello from a shared library!
```
