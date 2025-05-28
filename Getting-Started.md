# Get the Source Code
## Clone the dev branch of the SELinux kernel tree

Traditionally one names the Linux kernel tree “linux”. Don’t leave it as selinux or it will conflict with the userspace clone below. The dev branch is where all new development happens.

    git clone -b dev https://git.kernel.org/pub/scm/linux/kernel/git/pcmoore/selinux.git linux

## Clone the SELinux kernel testsuite

    git clone https://github.com/SELinuxProject/selinux-testsuite.git

## (Optional) Clone the Git Verification Scripts

This repository has some tooling used by Paul Moore, LSM/SELinux/audit kernel maintainer, to validate patches. Running these scripts on your patches may help catch things up front that he would otherwise complain about.

    git clone https://github.com/pcmoore/git-verification_scripts
    # Install dependencies - need clang-format, codespell, and python3 git module (used by spdxcheck from checkpatch.pl)
    sudo dnf install clang-tools-extra codespell python3-GitPython
    # Kernel scripts are under verify.linux.d directory.
    # From a kernel tree with your patch applied, can run the script to check the top-most commit.
    # Paul integrates the scripts into stacked git to apply to all patches.
    # 10-linux_checkpatch just runs checkpatch.pl, which you should already be doing.
    # 20-linux_build just tests a build, which you should already be doing.
    # 30-linux_style checks formatting via clang-format and outputs a diff of differences.
    # You should only be concerned with new diffs introduced by your patch, not pre-existing ones.
    # 40-linux_codespell runs codespell to check spelling.
    # You should only be concerned with new spelling errors introduced by your patch.

## (Optional) Clone the SELinux userspace

You only need this if you plan on using/testing a feature that depends on a newer version of the selinux userspace than your distribution provides, or if you plan on making a change to the selinux userspace too e.g. introducing support for a new policy capability or version into the policy compiler.

    git clone https://github.com/SELinuxProject/selinux.git
    # If you need a feature that depends on newer selinux userspace than your distribution package,
    # follow the instructions in the README.md to build and install the userspace components.
    # NB Make sure you specify your LIBDIR and SHLIBDIR so that you don't accidentally install
    # 64-bit libraries to /lib instead of /lib64.`

## (Optional) Clone the SELinux reference policy

You only need to do this if you plan on making a change to the SELinux reference policy too, e.g. defining new permissions. However, even for defining new permissions, you can often achieve that locally without needing to rebuild the entire policy through a local policy module or by extracting and patching the base module (e.g. semodule -c -E base; vi base.cil; semodule -i base.cil), see [Fix policy problems].

    git clone https://github.com/SELinuxProject/refpolicy.git

# Build the Kernel

NB You must have installed the build dependencies for building the kernel, e.g.

    sudo dnf build-dep kernel

Then you can configure and build your kernel:

    cd linux
    # Use the configuration of the kernel you are running.
    cp /boot/config-$(uname -r) .config
    # Generate a reduced configuration with only locally-installed modules; accept the defaults for all.
    yes "" | make localmodconfig
    # Merge this reduced configuration with the requirements for the selinux testsuite.
    ./scripts/kconfig/merge_config.sh .config ../selinux-testsuite/defconfig
    # Optionally, customize your config - see below.
    make menuconfig
    # Compile the kernel
    make
    # Install the kernel and its modules
    sudo make modules_install install

NB You may want to do a make menuconfig after the merge_config.sh and selectively enable debugging options under "Kernel hacking". I typically enable many debugging options to automatically catch memory corruption or leaks, locking bugs, etc. Some good ones to make sure you have enabled in your .config when testing your changes:

    CONFIG_PROVE_LOCKING=y
    CONFIG_DEBUG_OBJECTS=y
    CONFIG_DEBUG_OBJECTS_RCU_HEAD=y
    CONFIG_DEBUG_KMEMLEAK=y
    CONFIG_DEBUG_KMEMLEAK_AUTO_SCAN=y
    CONFIG_DEBUG_SPINLOCK=y
    CONFIG_DEBUG_MUTEXES=y
    CONFIG_DEBUG_LOCK_ALLOC=y
    CONFIG_DEBUG_ATOMIC_SLEEP=y
    CONFIG_DEBUG_LIST=y
    CONFIG_UBSAN=y
    CONFIG_KASAN=y # This imposes significant overhead so only use for testing
    CONFIG_KCSAN=y # Ditto

# Boot your kernel

Before rebooting, make sure you have unhidden the GRUB menu or know how to unhide it at boot so you can select your new kernel, see https://hansdegoede.livejournal.com/19081.html and/or https://fedoraproject.org/wiki/Changes/HiddenGrubMenu

    sudo reboot

# Test your kernel

Verify that you are running the kernel you built.

    # Check that the correct version and your username@hostname is listed along with the build timestamp.
    cat /proc/version

Build and run the SELinux kernel testsuite. NB This requires that you have installed the dependencies mentioned in the README, ala:

    sudo dnf install perl-Test perl-Test-Harness perl-Test-Simple selinux-policy-devel gcc libselinux-devel net-tools netlabel_tools iptables lksctp-tools-devel attr libbpf-devel keyutils-libs-devel quota xfsprogs-devel libuuid-devel   e2fsprogs jfsutils dosfstools rdma-core-devel

The above list may be incomplete; always check the README for the most current list.
Then you can run the testsuite.

    cd selinux-testsuite
    sudo make test

Confirm that there are no failures.

# Debug your kernel

Refer to https://docs.kernel.org/process/debugging/index.html


