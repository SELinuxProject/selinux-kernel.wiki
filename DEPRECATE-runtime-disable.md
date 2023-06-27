***NOTE: The SELinux checkreqprot functionality was removed in the Linux v6.4 release.***

The ability to disable SELinux at runtime is being deprecated in favor of the existing kernel command line switch, `selinux=0`, which allows users to disable SELinux at system boot.  Continuing to support the runtime disable functionality is blocking other internal security improvements that would allow us to harden the Linux Kernel against attack, e.g. marking the kernel's LSM hooks as [`__ro_after_init`](https://medium.com/@bhumikagoyal/linux-kernel-ro-after-init-annotation-a37fc6142450).

If you are currently disabling SELinux at runtime by setting `SELINUX=disabled` in "/etc/selinux/config" or writing a `0` to "/sys/fs/selinux/disable" on boot, you will need to transition to adding `selinux=0` to your kernel command line at boot.  Documentation on how to do that for several Linux distributions can be found below:

* [Fedora](https://docs.fedoraproject.org/en-US/fedora/f35/system-administrators-guide/kernel-module-driver-configuration/Working_with_the_GRUB_2_Boot_Loader/)
* [RHEL 8.x](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html/managing_monitoring_and_updating_the_kernel/configuring-kernel-command-line-parameters_managing-monitoring-and-updating-the-kernel)
* [Gentoo](https://wiki.gentoo.org/wiki/GRUB2)
* [Ubuntu](https://help.ubuntu.com/community/BootOptions)
* [Arch](https://wiki.archlinux.org/title/kernel_parameters)

Additional information can be found in the [`CONFIG_SECURITY_SELINUX_DISABLE`](https://cateee.net/lkddb/web-lkddb/SECURITY_SELINUX_DISABLE.html) Kconfig help option or the Linux Kernel's [deprecation notice](https://github.com/SELinuxProject/selinux-kernel/blob/stable-6.2/Documentation/ABI/obsolete/sysfs-selinux-disable).