Not necessarily in order:

 - Add a defconfig.

 - SDHCI is broken. At least `sdhci@78000600` should work and have internal storage attached. It appears commands are timing out, though.

 - Can't start additional CPU cores. Need to investigate.

 - Can't initialize CPU L2 cache. Need to investigate. (Tried a quick hack to init through Trusted Foundations, didn't seem to work.)

 - Poweroff simply panics. Rebooting works, though.

 - Test video?

 - Test audio?

 - Arch PKGBUILD

 - Arch rootfs