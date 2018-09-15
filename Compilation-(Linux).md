**Q**: *I can't compile because of linker errors `seccomp` & `cap`.*

**A**: Use `LIBS="-lcap -lseccomp"` as parameter in your `./configure` command. We support TOR and this package needs some extra libraries. Additionally, `libcap-dev` and `libseccomp-dev` should be available on your system.

**Q**: *I tried to compile with buildall.sh but it keeps throwing errors!*

**A**: `buildall.sh` is for **Windows Subsystem for Linux** (WSL) only. Linux users must compile Actinium by using the standard procedure: `./autogen.sh`, `./configure`, and `make`.

**A**: *I'm getting error messages when trying to compile v0.18.0.0*!

**Q**: You're probably missing the **libcap-dev** and **libseccomp-dev** libraries. Also, add **LIBS="-lcap -lseccomp"** to your `./configure` command.