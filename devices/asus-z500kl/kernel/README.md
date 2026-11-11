# Kernel for ASUS_P00I — buildable from source

ASUS published the kernel sources for this tablet
([mirror](https://github.com/6ccg/android_kernel_asus_z500kl)), and for years that
looked like a dead end: a fresh checkout cannot even be configured.

This directory is the fix. Two files and two scripts, and the tree builds.

## Why a plain checkout cannot be configured

`arch/arm64/configs` holds defconfigs for msm8994 and two generic `msm` targets.
There is **none** for the MSM8956 family this tablet uses. That is not an oversight:
ASUS replaced the upstream `%_defconfig` rule in `scripts/kconfig/Makefile` with one
of their own.

```make
%_defconfig: $(obj)/conf
	@echo " Make kernel configs with diffconfig ++"
	cat $(ANDROID_BUILD_TOP)/kernel/arch/$(SRCARCH)/configs/$@ \
	    $(ANDROID_BUILD_TOP)/vendor/asus/bsp/${TARGET_PROJECT}/${TARGET_PROJECT}_diffconfig \
	    > $(OUT)/merge_config.tmp
	$(Q)$< --defconfig=$(OUT)/merge_config.tmp $(Kconfig)
```

Every configuration target goes through a per-project `_diffconfig` under
`vendor/asus/bsp/`. Nothing under `vendor/asus` was ever published, so the file does
not exist, and `make <anything>_defconfig` dies with

```
/bin/sh: 1: cannot create /merge_config.tmp: Permission denied
```

So the published sources are real sources, but the configuration that turns them
into *this tablet's* kernel was kept back.

## Where the configuration came from instead

The shipped kernel is built with `CONFIG_IKCONFIG=y`, which embeds the kernel's own
configuration into the image as a gzip blob between the markers `IKCFG_ST` and
`IKCFG_ED`. `CONFIG_IKCONFIG_PROC` is *not* set, so there is no `/proc/config.gz` to
read on the device — the configuration has to be taken out of the kernel binary, which
is what the kernel's own script does:

```sh
# the kernel out of the stock boot image, decompressed to arch/arm64/boot/Image form
scripts/extract-ikconfig Image.stock > Z500KL_running.config   # 4134 lines, 1307 options
```

That is the real thing — not a reconstruction, the configuration the shipped kernel
was compiled with. Fed back into the published tree it checks out exactly:

```
$ make ARCH=arm64 listnewconfig
(nothing)
```

Zero new symbols: the published sources cover the shipped kernel's configuration
space with nothing missing and nothing left over. `savedefconfig` then reduces it to
the 607 lines of `asus_P00I_defconfig`, and that round-trips back to the full
configuration byte for byte.

With a complete defconfig in hand the missing `_diffconfig` has nothing left to
contribute, so `patches/0001-*` simply restores the upstream rule.

## Building

```sh
tools/setup-kernel.sh      # clone, fetch two drivers, apply patches, install the defconfig
tools/build-kernel.sh      # -> out/arch/arm64/boot/Image.gz-dtb
```

`setup-kernel.sh` has been run from nothing: a fresh clone of ASUS' sources, the WLAN
and exFAT drivers fetched at their pinned commits, the thirteen patches applied in
order. What comes out has the same kernel code, file for file, as the tree the ROM on
the tablet is built from. Run again on a prepared tree it applies only what is new.

Set `KERNEL_TREE` and `KERNEL_TOOLCHAIN` in `local.conf` first. Two traps, both
handled by the script but worth knowing:

- **`TARGET_PROJECT=Z500KL` is mandatory.** The DTS Makefile builds
  `msm8956-v1.1-cdp-$(TARGET_PROJECT).dtb`. Without it the tablet's own device tree
  is never compiled, and a kernel with no matching DTB does not boot.
- **`CC` has to be overridden.** The top-level Makefile routes every compiler
  invocation through `scripts/gcc-wrapper.py`, which is Python 2. Pointing `CC`
  straight at gcc skips it; all it does is promote some warnings to errors.

The toolchain is the AOSP prebuilt `aarch64-linux-android-4.9`. A current gcc will
not compile a 3.10 kernel, and those prebuilts are x86_64-only, so the build needs an
x86_64 host — the same one used for TWRP.

`CONFIG_BUILD_ARM64_APPENDED_DTB_IMAGE_NAMES` is left empty, as in the stock
configuration, so all 100 DTBs are appended to `Image.gz` and the bootloader picks
the matching one by `qcom,msm-id`/`qcom,board-id`. For this tablet (MSM8956 **rev
1.1**) that is `msm8956-v1.1-cdp-Z500KL.dtb`.

### Gotcha on a modern distribution

The host tools (`scripts/dtc`, `scripts/mod`, ...) are compiled with the *system* gcc,
and a 2015 tree does not survive a 2026 one untouched. Since gcc 10 the default is
`-fno-common`, while `scripts/dtc` declares `yylloc` in both the lexer and the parser:

```
/usr/bin/ld: scripts/dtc/dtc-parser.tab.o:(.bss+0x50): multiple definition of `yylloc'
```

`build-kernel.sh` adds `-fcommon` to `HOSTCFLAGS`, which fixes that whole class of
breakage without patching anything. Note this is the *host* compiler only; the kernel
itself is built by gcc 4.9, which predates the change.

## It reproduces ASUS's own output

The compiled kernel cannot be byte-identical to the shipped one — different compiler
build, different timestamps, and `CONFIG_LOCALVERSION_AUTO` stamps in the git hash.
The device tree blob, however, can be, and is:

```
0bc816c660d6572255460a78d00f636f162a7bdd045f6e24d7d90be29f689864  our msm8956-v1.1-cdp-Z500KL.dtb
0bc816c660d6572255460a78d00f636f162a7bdd045f6e24d7d90be29f689864  DTB #80 pulled out of the stock boot image
```

Same sha256. That settles three things at once: the published sources really are the
ones the shipped kernel was built from, `TARGET_PROJECT=Z500KL` is the right value,
and the DTB this tablet runs is the one we now build.

The configuration travels inside the image, so it can be compared the same way, and
it matches as well:

```sh
scripts/extract-ikconfig <our Image>      # 4134 lines
scripts/extract-ikconfig <stock Image>    # 4134 lines, identical
```

The kernel image lands in the same place too — `Image` is 20 047 744 bytes against the
stock 20 048 024, a difference of 280 bytes — and the build appends 100 DTBs, exactly
as the stock boot image does.

### Confirmed on the tablet

`payne_14`, a TWRP image identical to the released `payne_13` except for this kernel,
boots and runs:

```
Linux version 3.10.84-perf-g68a4f29d-dirty (user@host)
  (gcc version 4.9.x 20150123 (prerelease) (GCC)) #1 SMP PREEMPT
```

against the stock kernel's `3.10.84-perf-g3eaf16a77f6-00007-g55252291255
(android@mec7)`. The `-dirty` comes from the kconfig patch and is a useful marker: it
tells the two apart at a glance in `/proc/version`. Touch probes and registers, the
partitions mount, `/data` decrypts, `adb` works, and `dmesg` holds no new failures.

`tools/patch-kernel.py` from the recovery tree found the `mxt_probe` guard in this
build too, at `0x5b7ee8` where the stock had it at `0x5b7b18` — the same instruction
at a different address. Locating it by scanning for code rather than at a fixed offset
turned out to be worth the trouble.

For the record: 7 minutes 21 seconds on two cores of an i5-7200U, 0 errors, 20
warnings, all of them from the host tools.

## What changed on top of ASUS's configuration

The patches and eight configuration options below. All of it is in `patches/` and
`asus_P00I_defconfig`, and all of it is confirmed running on the tablet.

`patches/0002` moves the touchscreen fix out of the compiled image and into the driver,
and makes it narrower while it is there. `patches/0003` fixes a genuine bug in the tree:
`mm/memcontrol.c` defines `mem_cgroup_allow_attach()` three times, so `CONFIG_MEMCG`
does not compile at all. Nobody had hit it because no ASUS configuration for this board
turns MEMCG on, which means that file had never been built.

`patches/0004` gives the kernel what Android 8 and later need from binder: three
devices instead of one, and the scatter-gather and file-descriptor-array transactions
that HIDL sends over `/dev/hwbinder`. It is LineageOS' own backport for the Xiaomi
Redmi Note 3 Pro (kenzo), which has the same SoC and the same Qualcomm CAF 3.10 base:
fourteen commits replayed in order on the ASUS files, with no conflicts, giving kenzo's
files exactly. The patch header lists them and explains why this source and not
Google's `deprecated/android-3.10` branch.

The first version of this patch stopped at the three devices, and that looked like
enough until LineageOS actually booted: every HIDL service failed to register, healthd
crashed four times and init sent the tablet to the bootloader. Having `/dev/hwbinder`
is not the same as speaking its protocol. The devices part, confirmed on the tablet:

```
$ ls /dev/*binder*
/dev/binder  /dev/hwbinder  /dev/vndbinder
$ grep -i binder /proc/misc
 56 vndbinder
 57 hwbinder
 58 binder
```

Verification, with `CONFIG_IKCONFIG_PROC` now in place so the device can be asked
directly:

```
$ adb exec-out cat /proc/config.gz | gunzip - | diff - <(scripts/extract-ikconfig out/.../Image)
(nothing)
$ adb shell cat /proc/cgroups
#subsys_name	hierarchy	num_cgroups	enabled
cpuset	0	1	1
cpu	0	1	1
cpuacct	1	9	1
memory	0	1	1
freezer	0	1	1
```

`cpuset` and `memory` were absent before. Touch, mounts, `/data` decryption and `adb`
all still work, and `dmesg` has nothing new in it.

`patches/0005` and `patches/0006` are build fixes for LineageOS (`O_TMPFILE` in the uapi
headers; `__BITS_PER_LONG` keyed on `__LP64__`, because the arm64 kernel headers reach
32-bit HALs too). Their headers explain both.

`patches/0007` adds sdcardfs, with the VFS hooks it needs (`d_canonical_path`, private
mount data, `permission2`/`setattr2`/`truncate2`, remount propagation). Pie's `sdcard`
daemon has no FUSE path left: without sdcardfs it aborts, and apps get no `/sdcard` at
all. Same source as 0004, LineageOS' kenzo kernel, where sdcardfs begins with "port to
3.10"; 89 commits replayed with no conflicts, and the result matches kenzo's in
`fs/sdcardfs/`, `magic.h`, `mount.h` and `pnode.[ch]`. The defconfig sets
`CONFIG_SDCARD_FS=y`. `patches/0008` is ours: it fixes a double free in the private mount data
that kenzo's port carries and Pie's sdcard daemon triggers (its first mount attempts fail
by design); without it the first sdcardfs boot crash-looped. The patch header has the
whole trail, from the oops to the two numbers in it that were the mount options.

`patches/0009` and the prima fetch in `tools/setup-kernel.sh` add the WiFi driver.
ASUS built `wlan.ko` out of tree from sources they did not publish, and their module
does not load on a kernel we build. This is Qualcomm's prima for the WCNSS Pronto core
as LineageOS carries it in the kenzo kernel (CAF `LA.BR.1.3.6_rb1.19`), built in. It is
28 MB, so it is fetched at a pinned commit instead of living in a patch; 0009 is the
two lines that wire it into `drivers/staging`. The defconfig gains kenzo's eight prima
options (`PRONTO_WLAN`, roaming, OKC, 11ac, 11w, 11r, Linux regulatory, TDLS -- the
driver does not compile without TDLS).

`patches/0010` is ambient capabilities (Linux 4.3), as kenzo backported them. Pie's
init grants a service its declared capabilities that way; without them it starts the
service with none. The WiFi HAL needs `NET_ADMIN` to bring `wlan0` up, so WiFi could
not be switched on although the driver and the radio worked.

`patches/0011` is a CAF commit to the video driver (`msm_vidc`) that kenzo carries:
the I-frame size hint, a V4L2 control the Venus encoder in `media-caf/msm8952` sets
and the ASUS headers do not define, so the encoder did not compile. It brings the
control and its handling in the driver together, rather than a definition the
driver would then reject.

`patches/0012` is the getrandom(2) system call (Linux 3.17), as kenzo backported it:
Pie's bionic asks for every random number that way, and on this kernel each call hit
the unknown-syscall path, which dumps registers to the log ("syscall 384") -- dmesg
was flooded from early boot. One hunk of `random.c` is adapted to the ASUS file; the
patch header says which.

`patches/0013` and the exfat fetch in `tools/setup-kernel.sh` add exFAT, the format
every SD card over 32 GB is sold in. Stock read it with Tuxera's closed `texfat.ko`,
lost like every other stock module, and Linux has a driver of its own only from 5.4
(5.7 for the current one), too far from 3.10 to backport. This is exfat-nofuse 1.2.9,
the GPLv2 driver Samsung published in its Android kernels: fetched at a pinned commit
into `fs/exfat`, wired in by the two lines of 0013, built in with `CONFIG_EXFAT_FS=y`.
It registers as `exfat`, the name LineageOS' vold looks for in `/proc/filesystems`,
and takes vold's mount options; `fsck.exfat` and `mkfs.exfat` LineageOS already ships.
Checked on the tablet with a 6 GB exFAT image handed to vold as its virtual disk:
checked and mounted by Android itself, a 4.2 GB file written and read back, Unicode
names, and a clean `fsck` after unmounting. On 25 October, with LineageOS 20, a real
256 GB card, sold in exFAT: mounted by Android as portable storage, files copied to it
and read back.

`CONFIG_RT_GROUP_SCHED` is off, which stock had on. With it a thread may be made
real-time only if its cpu cgroup has a real-time budget. Android 13's init gives none
to the groups it makes, each of them reads 0 in `cpu.rt_runtime_us`, and every request
fails with EPERM: SurfaceFlinger logs it and goes on, the Bluetooth stack aborts on
its first timer (`timer_create_internal unable to create timer with clock 7: Operation
not permitted`). Android's own base kernel configuration has the option off
(`kernel/configs/*/android-base.config`). LineageOS 16 ran with it on, and has not been
run on a kernel built without it.

`CONFIG_FIPS_ENABLE` is off, which stock had on. In this tree it takes the Qualcomm
random number generator (`msm_rng`) and crypto engine drivers (`qcrypto`, `qcedev`)
out of the build, expecting certified binaries ASUS did not publish, so there was no
`/dev/hw_random` and the kernel's entropy came from interrupts alone. Android 13 runs
BoringSSL's self-test early in the boot, and it waits until the kernel's random pool is
ready: usually under a second, but one morning, started with no USB cable, 152 s on the
ASUS logo. With the option off, the generator registers and the tree's hwrng thread
feeds the pool from it; the same boot without a cable then took 0.1 s there.
Samsung's kernel for the MSM8976 has it off as well. LineageOS 16 has not been run on a
kernel built without it.

`patches/0016` is about the modules the configuration builds (test and debug drivers,
nothing this tablet loads). The kernel signs them with a key pair it makes at build
time and only loads signed ones, and it accepts its own certificate at boot only if it
carries two extensions; a current OpenSSL writes one of them into a self-signed
certificate only when asked "always". Without the patch every boot logs *Problem
loading in-kernel X.509 certificate (-129)* and no module can be loaded at all. Every
boot log kept of a kernel built from here has that line, LineageOS 16's and TWRP's
among them; `payne_31` was built the same way, so it is in the same state.
With it, on the tablet under LineageOS 20, the certificate loads and a module from
the image goes in and out with `insmod` and `rmmod`. An output directory from before
the patch keeps its old key until `x509.genkey` and `signing_key.*` are removed from it.

`patches/0014` and `patches/0015` are for LineageOS 20. Neither should matter to 16, which
asks for nothing they add, but 16 has not been run on a kernel that has 0015. 0014
lets `make O=dir` create its output directory, which the Android 13 build expects. 0015
makes binder hand a server the SELinux context of its caller
(`FLAT_BINDER_FLAG_TXN_SECURITY_CTX`, Linux 5.0): Android 12 and later ask for it, and
without it keystore2 answers nobody and `system_server` dies a second after the boot
completes. It is two commits from the 3.10 kernel of the Galaxy Tab S2 (MSM8976), with
one hunk rewritten for this tree; the patch says which.

`patches/0017` is for LineageOS 20 as well. With no cgroup v2 in this kernel, Android
13's per-process groups go into a cgroup v1 hierarchy (cpuacct), and there moving
another user's task into a group needs every controller of the hierarchy to allow it.
Only `cpu` did, for a process with `CAP_SYS_NICE`; the patch gives `cpuset` and
`cpuacct` the same rule, so that `system_server` can move apps between cpusets and
create the process groups of WebView and app zygote children. For 16 it can only
allow more than before; 16 has not been run on a kernel that has it.

`patches/0018` is for both. ASUS' charger driver sets every cable insertion aside
until Qualcomm's `hvdcp_opti` says that Quick Charge 3 is supported, and retries only
for a cable present at power-on: a cable plugged in later gave neither charging nor
USB until the daemon had run. On stock it ran within seconds of every start. Without
the wait the insertion is handled at once, whether the daemon has started or not; on
LineageOS 20, with and without `hvdcp_opti` in the image, a cable unplugged and
plugged back is charged from and seen by the computer. 16 has not been run on a kernel
that has it.

`patches/0019` is for both. With an adapter it takes for ASUS' own 9 V one, ASUS'
charger driver reports the battery as "Quick charging", or "Not Quick charging" above
70%, for the "+" that ASUS' system drew on the battery icon. Android knows neither:
it took the status for unknown and stopped showing that the tablet was charging. The
fuel gauge, which is told the same status, looks for Charging too. Charging is now
reported as Charging, as ASUS' engineering builds did.

`patches/0020` is for both. The video driver unloads the Venus firmware 15 s after the
last session and loads it again into a 5 MB CMA region it needs whole, which after a
while in use the kernel can no longer free: from then on every hardware codec failed.
The firmware now stays loaded. 16 and the first LineageOS 20 builds set the same from
init, through debugfs.

`patches/0021` is for LineageOS 20. Android 13 marks the output buffers of a hardware
video decoder with a usage bit this platform's gralloc reads as "take them from the
camera ION heap", which this kernel did not have: VP9 in the browser stopped on the
first frame. The heap is now declared, as plain system memory.

`patches/0022` is for LineageOS 20. The kernel looked for firmware files only under
`/lib/firmware`, which Android does not have, and asked `ueventd` for every one. At
each suspend the kernel caches again the firmware it has handed out, and those
uevents aborted it: on a night on standby the tablet never suspended. It now looks in
`/system/etc/firmware` too. `patches/0023` goes with it: a driver often asks for its
firmware on behalf of a process (the GPU's for the composer HAL, the WiFi's for the
WiFi HAL), and the file was read as that process, which SELinux does not let read
firmware. It is now read as the kernel, as upstream does since "firmware_loader: use
kernel credentials when reading firmware". With both, the GPU's and the WiFi's
firmware load straight from the file system, with nothing denied, and the tablet
suspends: a night on standby, 19 to 20 October, took about 1%. On 16 they should
change nothing but where the files are read from; they have not been tried there.

`patches/0025` is for both. Every Qualcomm subsystem had the restart level SYSTEM, so
a crash of the modem restarted the whole tablet. Stock set the modem's to RELATED from
user space (`ssr_setup`); a property in the device tree now does it when the modem
registers, and the audio DSP, WiFi and video cores stay at SYSTEM as on stock. On the
tablet the modem's level reads RELATED and the others SYSTEM; a modem crash has not
been provoked to see it restart.

`patches/0026` is for both, and for the recovery. Some 16 s after every start the
touch driver writes its configuration into the controller again, and before doing so
it unregistered the touchscreen and registered a new one afterwards. Android copes;
TWRP logged "Reloading input devices" and from then on ignored the touch, although the
touches reached the new device. The input device now stays across that update. In
TWRP `payne_17` the touchscreen registers once, at 1.2 s, the update at 16 s still runs,
and TWRP no longer reloads its input devices. The touch kept working through a restart
and twenty minutes in the recovery.

`patches/0027` and `0028` are for LineageOS 20, and give its runtime a JIT in every
process. Android 13 creates the JIT of the 64-bit zygote only on a kernel of 3.12 or
later, because older arm64 kernels took a cache maintenance fault on a read-only page
for a write and killed the process; this one did ("Zygote memory only works with dual
mappings"). Without it no 64-bit app, nor system_server or SystemUI, had a JIT, and
code not compiled ahead of time ran in the interpreter: a pure-Java loop took 52 s
where it takes 0.25 s with a JIT. 0027 is the upstream fix, one line ("arm64: Do not
report cache maintenance faults as writes", 3.11), and `rom/device/asus/ASUS_P00I/
tools/tree-patches/art/0001` tells the runtime this 3.10 has it. With the zygote's JIT
back, every process it forks needs a code region of its own, a memfd mapped twice;
system_server may not fall back to writable and executable pages, and crashed at the
first method compiled. 0028 is the series that added `memfd_create()` and shmem file
sealing in 3.17, with two hunks of `mmap_region()` adapted to this older version of it
and `cond_resched_rcu()` from 3.13; BoardConfig sets LineageOS'
`TARGET_HAS_MEMFD_BACKPORT` so that the runtime uses it. On the tablet every process
forked from the zygote then has its JIT thread and its `/memfd:jit-cache`, and
system_server runs.

`patches/0029` gives SD cards a read-ahead of 512 KB instead of the 128 KB every block
device starts with. Measured with that 256 GB card, its bus at UHS SDR104 and 160 MHz:
40 MB/s read with 128 KB, from exFAT and from the raw device alike, 68 MB/s with 512 KB
and no more with 2048 KB. Stock left it at 128 KB. The eMMC keeps 128 KB: Android reads
the system and the apps in small scattered pieces, and a larger read-ahead there only
reads more of what is not needed.

`patches/0030` stops arm64 from logging calls to syscalls the kernel does not have.
The caller gets `ENOSYS` either way; 3.10 also printed the syscall number, the
instruction and every register, ten times every five seconds. Android 13 asks for
`bpf()` whenever it reads the traffic counters, twice a second from system_server
with the screen off, and the dumps pushed everything else out of the kernel log
within a minute and a half.

`patches/0031` fixes connection tracking for the hotspot. Qualcomm's SIP helper added
a list to every conntrack, which `destroy_conntrack()` walks for each one it frees,
but only `init_conntrack()` set it up; the templates the `CT` target makes for its
rules kept it zeroed. Android 13's netd adds `-j CT --helper ftp` and `pptp` rules
when a hotspot starts and deletes them when it stops, and the kernel followed a NULL
pointer and restarted the tablet as the hotspot went off. The list is now set up where
every conntrack is allocated.

`CONFIG_NETFILTER_XT_TARGET_TCPMSS=y` and `CONFIG_IP6_NF_MATCH_RPFILTER=y` were
missing from ASUS's configuration, and Android 13's netd sets up tethering with both.
Without the `TCPMSS` target there were no tethering counters; without the IPv6
`rpfilter` match netd could not add the forwarding rules for the hotspot, and Android
switched the access point off a second after it came up. Of the netfilter options in
Android's base configuration for 4.14, the ones this kernel still lacks are for eBPF,
or are named differently in 3.10 and present under the old name.

NTFS needed no kernel work. Stock had Tuxera's `tntfs.ko` for it; LineageOS mounts
NTFS with ntfs-3g over FUSE, which this kernel already has.

## A note for anyone building the recovery

With the kernel built from these sources, `tools/patch-kernel.py` in the TWRP device
tree is no longer needed: the digitiser fix is `patches/0002`. That script stays for the
other route, where you take the stock kernel off your own tablet and patch the binary.

Building the kernel is the better route, and not only for tidiness: it removes the
kernel from the list of things you need a working tablet to obtain. What still has to
come off the device is the vendor firmware and the Nougat `property_contexts`.

## What the stock configuration lacks for a newer Android

Checked against the running configuration. All five are additive, so a kernel with
them still boots the stock Android 7:

| option | why |
|---|---|
| `CONFIG_CPUSETS` | Android 8+ init mounts `/dev/cpuset` and writes task profiles into it |
| `CONFIG_MEMCG` | used by `lmkd` from Android 8 on |
| `CONFIG_FHANDLE` | expected by an Android 8+ userspace |
| `CONFIG_TMPFS_POSIX_ACL` | expected by a modern userspace |
| `CONFIG_SECURITY_SELINUX_BOOTPARAM` | adds a `selinux=0` kernel parameter, an escape hatch for bring-up if a policy turns out to be unloadable |
| `CONFIG_IKCONFIG_PROC` | makes `/proc/config.gz` exist, so the running kernel's configuration can be checked on the device instead of only in the image |

A note on SELinux, because it is easy to get backwards: **permissive mode needs no
kernel change here.** `CONFIG_SECURITY_SELINUX_DEVELOP=y` is already set in the stock
configuration, and that is the option that allows permissive mode and toggling through
`/sys/fs/selinux/enforce`. `androidboot.selinux=permissive` is read by Android's `init`
in userspace, not by the kernel. `CONFIG_SECURITY_SELINUX_BOOTPARAM` is a different and
blunter thing — `selinux=0` keeps the LSM from registering at all — which is worth
having for bring-up but is not what makes permissive possible.

These are enabled because an Android 8+ userspace exercises them, they are additive,
and they cost little: `MEMCG_KMEM` and `MEMCG_SWAP`, the expensive parts, stay off. The
honest caveat is that AOSP's `android-base.config` requirements target kernels 4.4 and
newer, so there is no authoritative list for a 3.10, and the real verification is M3,
where `init` says out loud what it cannot find.

And what was not in this kernel at all:

- **no `fs/sdcardfs`.** Written before the ROM booted, this said Pie could fall back on
  the FUSE `sdcard` daemon. It cannot: in LineageOS 16 the daemon has no FUSE path left
  and aborts. `patches/0007` backports sdcardfs, above.
- **no `bpf()` syscall.** It arrived in Linux 3.18. Android 10's `netd` requires eBPF
  for traffic accounting. This one is what sets the ceiling.

That is the honest reason the first ROM target here is Android 9 and not something
newer: on 3.10 the wall is not the bootloader, it is `bpf()`.
