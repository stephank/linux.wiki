Not necessarily in order:

 - Add a defconfig.

 - SDHCI is broken. At least `sdhci@78000600` should work and have internal storage attached. It appears commands are timing out, though.

 - Can't start additional CPU cores. Need to investigate.

 - Can't initialize CPU L2 cache. Need to investigate. (Tried a quick hack to init through Trusted Foundations, didn't seem to work.)

 - Poweroff simply panics. Rebooting works, though.

 - Test video?

 - Test audio?

 - What kind of stuff can the AVP do?

 - Arch PKGBUILD

 - Arch rootfs

Probably too difficult for me:

 - CPU frequency scaling (DVFS / devfreq) support for Tegra seems to currently not be supported in mainline. (It's present in Ouya's kernel / Linux4Tegra.)