**Q**: *I can't compile because of linker errors `seccomp` & `cap`.*

**A**: Use `LIBS="-lcap -lseccomp"` in your ./configure command. We support TOR and this package needs some extra libraries. Additionally, `libcap-dev` and `libseccomp-dev` should be available on your system.
