**Q**: *I can't compile because of linker errors `seccomp` & `cap`.*

**A**: Use `LIBS="-lcap -lseccomp"` as parameter in your `./configure` command. We support TOR and this package needs some extra libraries. Additionally, `libcap-dev` and `libseccomp-dev` should be available on your system.

----

**Q**: *I tried to compile with buildall.sh but it keeps throwing errors!*

**A**: `buildall.sh` is for **Windows Subsystem for Linux** (WSL) only. Linux users must compile Actinium by using the standard procedure: `./autogen.sh`, `./configure`, and `make`.

----

**Q**: *I'm getting error messages when trying to compile v0.18.0.0*!

**A**: You're probably missing the **libcap-dev** and **libseccomp-dev** libraries. Also, add **LIBS="-lcap -lseccomp"** to your `./configure` command.

---

**Q**: *I can't build a DMG under macOS. The deploy script says it's missing the `libc++.1.dylib`.*

**A**: `sudo install_name_tool -change @rpath/libc++.1.dylib /usr/lib/libc++.1.dylib src/qt/Actinium-qt`

---

**Q**: *I can't compile Actinium-qt under macOS. The configuration script is missing openssl, libevent and crypto libraries.*

**A**: `./configure --disable-shared --with-gui=qt5 LDFLAGS="-L/usr/local/opt/openssl@1.1/lib -lcrypto -lssl -lz -levent" CPPFLAGS="-I/usr/local/opt/openssl@1.1/include"`

----

**Q**: I'm getting errors like 

```shell
Undefined symbols for architecture x86_64:
"_CRYPTO_num_locks", referenced from:
CInit::CInit() in libbitcoin_util.a(libbitcoin_util_a-util.o)
"_RAND_cleanup", referenced from:
CInit::~CInit() in libbitcoin_util.a(libbitcoin_util_a-util.o)
"_CRYPTO_set_locking_callback", referenced from:
CInit::CInit() in libbitcoin_util.a(libbitcoin_util_a-util.o)
CInit::~CInit() in libbitcoin_util.a(libbitcoin_util_a-util.o)
"_OPENSSL_no_config", referenced from:
CInit::CInit() in libbitcoin_util.a(libbitcoin_util_a-util.o)
ld: symbol(s) not found for architecture x86_64
```

**and/or**


```shell
"_inflateEnd", referenced from:
      _tor_zlib_compress_free_ in libtor-compress.a(compress_zlib.o)
  "_deflate", referenced from:
      _tor_zlib_compress_process in libtor-compress.a(compress_zlib.o)
  "_inflate", referenced from:
      _tor_zlib_compress_process in libtor-compress.a(compress_zlib.o)
  "_zlibVersion", referenced from:
      _tor_zlib_get_version_str in libtor-compress.a(compress_zlib.o)
  "_deflateInit2_", referenced from:
      _tor_zlib_compress_new in libtor-compress.a(compress_zlib.o)
  "_deflateEnd", referenced from:
      _tor_zlib_compress_free_ in libtor-compress.a(compress_zlib.o)
  "_inflateInit2_", referenced from:
```

**A**: Add **LIBS="-lcrypto -lssl -lz"** to your *./configure* call.

----