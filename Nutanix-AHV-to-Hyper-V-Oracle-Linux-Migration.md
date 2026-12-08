# Cross Hypervisor Migration: Oracle Linux ERP Workloads from Nutanix AHV to Microsoft Hyper-V

**Author:** Muhammad Sadique, Lead Infrastructure Engineer

**Technical support and consultancy:** [Muhammad Rizwan Zazi](https://www.linkedin.com/in/muhammad-rizwan-zazi-m-s-in-project-management-professional%E2%84%A2-5a8876215/)

**Engagement type:** Cold migration of production ERP infrastructure

**Source platform:** Nutanix AHV (Acropolis, KVM based)

**Target platform:** Microsoft Hyper-V, Generation 1 virtual machines

**Guest operating systems:** Oracle Linux 8.4, Oracle Linux 6.5

**Tooling:** Open source. `qemu-img` for extraction and conversion, after Nutanix Move proved unsupported for this direction and a StarWind V2V conversion failed.

---
## Executive summary

A client needed to move the Oracle Linux virtual machines behind their core ERP platform off a Nutanix AHV cluster and onto Microsoft Hyper-V. Three machines were in scope: one Oracle Linux 8.4 database server, one Oracle Linux 8.4 application server, and one Oracle Linux 6.5 server running Oracle Database 11g.

Nutanix Move does not support this direction, and a trial conversion with StarWind V2V Converter produced a disk that would not work, so the work was done by hand. Disks were extracted from the Nutanix storage layer, converted to VHDX with command line tooling, and attached to freshly built Generation 1 virtual machines on Hyper-V.

Every one of the three machines failed its first boot, and each one failed differently.

| Machine | Guest OS | First boot result | Root cause | Resolution |
|---|---|---|---|---|
| ORA-DB-01 | Oracle Linux 8.4 | Dropped to `dracut` emergency shell | `initramfs` was pinned to the source platform controllers, no Hyper-V storage driver | Driver injection into the correct kernel image, then clean boot |
| ORA-APP-01 | Oracle Linux 8.4 | Dropped to `dracut`, and stayed there through repeated repair attempts | `lvm2` was not installed in the guest, so no rebuild could ever include the LVM stack | Installed the missing packages, then rebuilt `initramfs` |
| ORA-DB-02 | Oracle Linux 6.5 | Kernel panic inside `dtrace_psinfo_alloc` | UEK kernel of that vintage is not stable on Hyper-V | Promoted the Red Hat compatible kernel to default |

All three machines were delivered into production service. The most valuable finding of the whole engagement was not a command, it was a principle: a `dracut` rebuild can only package what already exists inside the target root filesystem. We lost roughly a working day to that lesson before we found it.

---

## 1. Why this was not a lift and shift

Anyone who has moved virtual machines off VMware has a mental model for this work. Browse the datastore, find the VMDK, run it through a V2V converter, attach the output somewhere else. That model does not transfer to Nutanix, and the gap is wider than it first appears.

Nutanix AHV presents storage as a distributed object store rather than a browsable datastore. Guest virtual disks live inside a storage container as blocks, reachable over an internal NFS path under a hidden `.acropolis` directory, named by UUID with no file extension. There is no "export VM" button that hands you a portable disk image.

Underneath that, the platform differences are what actually break the guest:

| Concern | Nutanix AHV | Microsoft Hyper-V |
|---|---|---|
| Hypervisor lineage | KVM | Hyper-V |
| Guest storage path | SATA bus on these guests, handled by `ahci` and `libata` | Emulated IDE at boot, then `hv_storvsc` over `hv_vmbus` |
| Guest network driver | `virtio_net` | `hv_netvsc` |
| Paravirtual driver package | VirtIO | Linux Integration Services (LIS) |
| Disk format on disk | Raw blocks in an NDFS container | VHD or VHDX file |
| Boot firmware of these guests | Legacy BIOS | Must be matched with Generation 1 |

The storage row deserves a closer look, because the usual shorthand for this problem is "VirtIO versus LIS" and that is not quite what happened here. The `acli` output showed every guest disk attached on the **SATA** bus rather than on a VirtIO SCSI controller, so these particular guests were not using VirtIO for storage at all. They were using the AHCI and libata path.

That should, in theory, have made the move easier, since Hyper-V Generation 1 also presents an emulated ATA controller at boot. It did not, and the reason is `initramfs` host only mode. A boot image built in host only mode contains the module set for the **exact controller present when it was built**, not for the general family. AHV presents one SATA controller model, Hyper-V emulates an Intel PIIX IDE controller, and a boot image pinned to the first has nothing to say about the second. Then, once Hyper-V's integration drivers load, `hv_storvsc` takes over the IDE attached disk for performance, so the guest really needs both the legacy ATA path for early boot and the synthetic path for everything after.

That is why the generic, `--no-hostonly` boot image ended up being the reliable answer rather than a nicety, and it is covered properly in section 6.3.

The network side is the more familiar story. These guests used `virtio_net` on AHV and needed `hv_netvsc` on Hyper-V.

Either way the practical outcome is the same. A guest built on AHV carries a boot image that knows how to talk to the hardware AHV showed it and nothing else. Move the disk to Hyper-V and the kernel loads, looks for its root device, finds no storage controller it recognises, and gives up. That single fact drove most of the work described below.

![Contrast between the Nutanix AHV source platform and the Hyper-V target platform, showing where the storage format and the guest driver stack diverge](https://raw.githubusercontent.com/wiki/git-muhammad-sadique-i987/projects/report-diagrams/01-hypervisor-contrast.png)

### The tooling choice

Two options that would normally be on the table did not work out.

Nutanix Move, the vendor's own migration utility, is built around bringing workloads **into** AHV from other platforms. AHV out to Hyper-V is not a supported pairing, so Move was not an option.

StarWind V2V Converter was tried first, and it failed. The disk file extracted from the cluster could not be confirmed as raw or as a real qcow2 image, so it was renamed to `.qcow2`. StarWind accepted it and converted it to VHDX, and the VHDX did not work. Section 4.2 shows why a name proves nothing here: AHV hands back raw blocks whatever the file is called.

That is why we settled on `qemu-img`. `qemu-img info` reports a file's real format from its contents rather than its name, and `qemu-img convert` converts from either raw or qcow2. It is open source, already present on the Nutanix controller virtual machine, and available as a maintained Windows build. A command line converter can be scripted, logged, verified, and run inside a detachable session, which matters a great deal when a single disk takes hours.

Veeam was not looked into. Only a disk format conversion was needed, setting up a whole Veeam backup and restore would have cost more than it gave, and Veeam was not already set up in the client's environment.

---

## 2. Scope and environment

Three virtual machines, all Legacy BIOS, all therefore rebuilt as Hyper-V Generation 1.

| Machine | Role | Guest OS | vCPU | Memory | Disks | Provisioned capacity |
|---|---|---|---|---|---|---|
| ORA-DB-01 | ERP database tier | Oracle Linux 8.4 | 2 | 16 GB | 5 | 410 GB |
| ORA-APP-01 | ERP application tier | Oracle Linux 8.4 | 2 | 16 GB | 3 | 95 GB |
| ORA-DB-02 | Legacy database, Oracle 11g | Oracle Linux 6.5 | Matched source | Matched source | 1 | Single volume |

Both Oracle Linux 8.4 guests used LVM for the root filesystem, with an `ol` volume group holding `ol-root` and `ol-swap` on `/dev/sda2`, and a plain `/dev/sda1` boot partition. Both carried two kernels plus a rescue entry:

- UEK R6, `5.4.17-2102.201.3.el8uek.x86_64`, the default boot entry
- Red Hat compatible kernel, `4.18.0-305.el8.x86_64`
- A `0-rescue` entry built from the Red Hat compatible kernel

That kernel inventory turns out to matter enormously, for reasons covered in section 6.

### Constraints we worked under

- **Cold migration only.** The client accepted a maintenance window rather than funding a replication based cutover, which removed an entire category of risk around database consistency. Services were stopped, guests were shut down cleanly, and the disks were copied at rest. No RMAN incremental replay, no Data Guard standby, no transaction drift to reconcile.
- **No internet access on the target network, initially.** This shaped the first week of remediation work more than anything else, because the obvious fix for a missing package is a package manager and we did not have one that could reach a repository.
- **Console only access during repair.** The Hyper-V console does not accept pasted text. Enhanced session mode did not help, because the rescue environment booted from ISO does not run the guest services that enhanced mode depends on. Every repair command had to be typed by hand, character by character, including kernel version strings like `5.4.17-2102.201.3.el8uek.x86_64`.

That last constraint sounds like a footnote. It was not. It is covered properly in section 6.7.

---

## 3. The migration plan

The plan was deliberately simple and deliberately reversible. Five stages, with a verification gate at the end of each one, and the source cluster left completely untouched so that rollback was always just a matter of powering the original machine back on.

1. **Identify.** Map each guest to its underlying virtual disk UUIDs and NFS paths on the Nutanix cluster.
2. **Extract.** Produce a genuine, compressed, portable QCOW2 image of each disk on the cluster, then transfer it out.
3. **Convert.** Turn each QCOW2 image into VHDX on a staging server.
4. **Build.** Create matching Generation 1 virtual machines on Hyper-V and attach the converted disks.
5. **Remediate.** Repair the guest boot path so the Linux kernel can see Hyper-V hardware.

Stage 5 was expected to be a single step. It became the bulk of the engagement.

![The five stage migration pipeline, with the abandoned first extraction attempt shown as a dead end branch](https://raw.githubusercontent.com/wiki/git-muhammad-sadique-i987/projects/report-diagrams/02-migration-pipeline.png)

---

## 4. Stage 1 and 2: getting disks out of Nutanix

### 4.1 Mapping guests to disks

Everything starts with the Acropolis CLI on the controller virtual machine. The key flag is `include_vmdisk_paths`, without which you get disk UUIDs but no usable location.

```bash
# SSH to the cluster virtual IP or any CVM
ssh nutanix@<CVM_IP>

# Full VM definition including the NFS path of every attached disk
acli vm.get <VM_NAME> include_vmdisk_paths=1 | more
```

The output is worth reading carefully rather than skimming, because it answers three questions at once.

```text
boot {
  uefi_boot: False                      # Legacy BIOS, therefore Hyper-V Generation 1
}
disk_list {
  addr { bus: "sata" index: 0 }
  vmdisk_nfs_path: "/<CONTAINER>/.acropolis/vmdisk/<VMDISK_UUID>"
  vmdisk_size: 35433480192              # 33 GB provisioned
  vmdisk_uuid: "<VMDISK_UUID>"
}
```

`uefi_boot: False` decides the target generation before a single byte is copied. Get this wrong and you build a Generation 2 virtual machine that will never find a bootloader, and you will spend a long time blaming the disk conversion for a firmware mismatch.

### 4.2 The first approach, and why we abandoned it

Our first instinct was to use the platform's own image service. Clone each guest disk into a Nutanix image, then pull it down over the Prism v3 API.

```bash
# Create an image from a guest virtual disk
acli image.create <IMAGE_NAME> clone_from_vmdisk=<VMDISK_UUID> image_type=kDiskImage

# Retrieve the image UUID needed for the download URL
acli image.get <IMAGE_NAME>
```

```powershell
# Download the image content over the Prism API
curl.exe --insecure --user admin `
  "https://<CVM_IP>:9440/api/nutanix/v3/images/<IMAGE_UUID>/file" `
  --output disk01.qcow2
```

This works, the transfer completes, and the file lands with a `.qcow2` name because that is what we called it. The problem only surfaces when you inspect it:

```bash
qemu-img info disk01.qcow2
# file format: raw
```

It was raw the whole time. AHV stores guest virtual disks as raw blocks, and the image download API hands back exactly those blocks. Naming the output `.qcow2` changes nothing. For a 200 GB provisioned volume that means transferring 200 GB across the network, whether or not the guest has written to it, and then converting locally.

**The lesson, which cost us a transfer window to learn:** never trust a file extension you chose yourself. Run `qemu-img info` on every image before you build anything on top of it. That one command became a mandatory gate in our process from that point on.

### 4.3 The approach that worked

Rather than pull raw blocks and convert at the far end, convert **on the cluster** and transfer the compressed result. `qemu-img` on the controller virtual machine can read and write NDFS paths directly.

```bash
# Start a detachable session first. This is not optional, see below.
screen -S migration_disk01

# Convert the raw vdisk in place to compressed QCOW2, inside the same container
qemu-img convert -c -f raw -O qcow2 \
  nfs://127.0.0.1/<CONTAINER>/.acropolis/vmdisk/<VMDISK_UUID> \
  nfs://127.0.0.1/<CONTAINER>/disk01.qcow2
```

The effect on transfer volume is dramatic. A 33 GB provisioned OS disk with a normally populated Oracle Linux install came out as a 9.5 GB QCOW2 file. That is roughly a 70 percent reduction in what has to cross the wire, and the saving grows with how thinly provisioned the source volume is.

> **A word of caution.** The Nutanix controller virtual machine greets you with an explicit warning that it is a storage appliance and that unsupported alterations can cost you guest data. Running `qemu-img` against NDFS paths is using a tool that is already present rather than installing anything, but it is still hands on work inside a storage appliance. Do it only with the source guest powered off, only with a cluster snapshot already taken, and ideally with vendor support informed. We accepted this risk knowingly because the alternative was transferring several hundred gigabytes of mostly empty blocks across a production network.

### 4.4 Two practical problems during extraction

**SSH sessions died mid conversion.** A multi hour `qemu-img` run does not survive a PuTTY idle timeout, and the connection was dropping after four to five minutes. `screen` solves this properly, because the conversion keeps running on the controller virtual machine whether or not a client is attached.

```bash
screen -ls                         # list detached sessions
screen -r <session_id>             # reattach and read the progress output
ps -ef | grep qemu-img             # is the conversion still running at all
```

It is worth setting PuTTY keepalives to 30 seconds as well, but treat that as a convenience and `screen` as the actual safeguard. The practical workflow became: start the conversion inside `screen`, detach deliberately, reconnect later, and use `ps -ef` as the first check because it answers "is it finished" without touching the output file.

**Verify every image before you trust it.** Two commands, and both are cheap relative to discovering a bad image after you have built a virtual machine on it.

```bash
qemu-img info  nfs://127.0.0.1/<CONTAINER>/disk01.qcow2
qemu-img check nfs://127.0.0.1/<CONTAINER>/disk01.qcow2
```

A healthy result reports `file format: qcow2`, the expected virtual size, the compressed disk size, and crucially `corrupt: false`. Only run `check` once you have confirmed the conversion process has exited, because checking a file that is still being written tells you nothing useful.

### 4.5 Transferring the image off the cluster

Nutanix exposes the storage containers over SFTP, but not on the port or the account you would expect.

- **Protocol:** SFTP
- **Port:** 2222, not 22. Port 22 gives you the controller virtual machine shell, which cannot see into the storage containers.
- **Account:** the Prism `admin` user, not `nutanix`. Logging in as `nutanix` will not show you the container.
- **Client setting:** enable "show hidden files", because `.acropolis` is a dot directory.

Those four details together cost more time than they should have. Any one of them wrong and the container simply is not there, with no error that points at the cause.

### 4.6 Converting to VHDX

On the staging server, using the Windows build of `qemu-img`. Check the format first, always, then convert.

```powershell
# Confirm what you actually have before converting
qemu-img info disk01.qcow2

# Convert to a dynamically expanding VHDX
qemu-img convert -f qcow2 -O vhdx disk01.qcow2 disk01.vhdx
```

We kept the VHDX files on the staging server after copying them to the Hyper-V host. That decision paid for itself within days, and section 6.5 explains why.

---

## 5. Stage 3: building the target virtual machines

Three settings matter here, and getting any of them wrong produces a failure that looks like a disk problem but is not.

**Generation 1, because the source guests were Legacy BIOS.** This follows directly from `uefi_boot: False`. A Generation 2 virtual machine provides UEFI only, with no BIOS emulation, and a BIOS installed guest will never boot on it.

**The OS disk goes on IDE Controller 0, Location 0.** Hyper-V Generation 1 cannot boot from its synthetic SCSI controller. The emulated BIOS does not see that controller at boot time, so a boot disk attached to SCSI produces "no operating system found" or a network boot attempt.

This raises a fair objection for a database workload, where SCSI is normally preferred for parallel I/O. In practice it is a non issue. Once the guest loads `hv_storvsc`, the operating system talks to the Hyper-V storage bus directly and bypasses the slow IDE emulation entirely. The IDE attachment is a boot time requirement, not a runtime performance ceiling. Additional data disks added later should still go on the SCSI controller.

**Leave the network adapter disconnected for the first boot.** The source guest is still intact on Nutanix and still holds the same IP address. Bringing the converted copy up on the network before you are ready invites an address conflict with a machine you may need to roll back to.

One more item belongs in the pre flight list. The source guest interface configuration pins a MAC address that no longer exists on Hyper-V.

```bash
# On the source guest, before migration
# Remove or comment the HWADDR line
vi /etc/sysconfig/network-scripts/ifcfg-eth0

# On older releases, also clear the persistent net rules
rm -f /etc/udev/rules.d/70-persistent-net.rules
```

Leave that in place and the guest will come up with its interface renamed, its configuration unapplied, and no network, which is an unpleasant thing to diagnose from a console that does not let you paste.

---

## 6. Stage 4: what actually went wrong

This is the substance of the engagement. Every machine booted into a different failure, and the sequence in which we understood them matters, because each misdiagnosis shaped the next attempt.

![The Linux boot chain on Hyper-V, with the four failures across three machines marked at the stage where each one broke](https://raw.githubusercontent.com/wiki/git-muhammad-sadique-i987/projects/report-diagrams/03-boot-chain-failure-points.png)

### 6.1 The expected failure: `dracut` cannot find the root device

Every converted guest landed here on first boot.

```text
Warning: /dev/mapper/ol-root does not exist
dracut-initqueue timeout
Entering emergency shell
```

The cause is exactly the platform gap from section 1. `initramfs` is a small, self contained boot environment assembled at kernel install time, holding only the drivers the system believed it needed on the hardware it could see at that moment. Built on AHV in host only mode, it contains the modules for AHV's controllers and nothing else. On Hyper-V the kernel starts, looks for a storage controller it recognises, finds none, cannot locate `/dev/mapper/ol-root`, and drops to the emergency shell.

The remedy is to rebuild `initramfs` with the Hyper-V drivers added. The mechanics are straightforward. Getting them right took several attempts.

```bash
# From an ISO rescue shell, assemble and mount the guest root
lvm vgscan
lvm vgchange -ay ol
mount /dev/mapper/ol-root /mnt/sysroot
mount /dev/sda1 /mnt/sysroot/boot

# Bind the live kernel interfaces in BEFORE entering the chroot
mount --bind /proc /mnt/sysroot/proc
mount --bind /sys  /mnt/sysroot/sys
mount --bind /dev  /mnt/sysroot/dev
mount --bind /run  /mnt/sysroot/run

chroot /mnt/sysroot /bin/bash
export PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
```

That `export PATH` line is not decoration. Without it the shell inherits the rescue environment's `PATH`, still pointing at `/mnt/sysimage` directories that do not exist inside the chroot, and perfectly ordinary commands come back as "not found" while you waste time wondering what else is broken.

ORA-DB-01 was fixed by this route and by the kernel targeting correction in 6.2, and it went into service without further trouble. Had all three machines behaved like this one, the engagement would have been a quiet two days.

### 6.2 `dracut` rebuilt the wrong kernel

Our first rebuild attempt looked successful and changed nothing. Reboot, same `dracut` shell, same message.

The reason is subtle and is the single most common way this repair fails. Run bare `dracut -f` inside a rescue chroot and it defaults to `uname -r`, which reports the **kernel of the rescue ISO you booted from**, not the kernel installed on the disk you are repairing. We had carefully built a fresh boot image for the installation media's kernel and left the guest's own kernel exactly as broken as before.

The fix is to name the target explicitly, both the output path and the kernel version.

```bash
# Find out what is actually installed on the disk
ls /lib/modules

# Rebuild for that specific kernel, naming both image path and version
dracut -f -v --add-drivers "hv_vmbus hv_netvsc hv_storvsc" \
  /boot/initramfs-4.18.0-305.el8.x86_64.img 4.18.0-305.el8.x86_64
```

Worth noting that `dracut -f --regenerate-all`, which would handle every installed kernel in one pass, is not available on the `dracut` build shipped with Oracle Linux 8.4. It fails with `unrecognized option`. Per kernel invocation was the only route.

There is a second trap layered on top. Oracle Linux defaults to booting UEK, so patching the Red Hat compatible kernel produces a system that boots correctly **only if you remember to pick that entry from the GRUB menu**. To fix the default boot path you have to patch the default kernel, or change which kernel is the default, and preferably both.

### 6.3 Host only mode silently stripped the drivers back out

Even with the kernel named correctly, a rebuild can still omit what you asked for. By default `dracut` runs in host only mode, packaging drivers for hardware it can currently see. Inside a chroot on a rescue environment, what it can see is not a reliable picture of the target machine, so requested drivers can quietly fail to make the cut.

```bash
dracut -f -v --no-hostonly \
  --add-drivers "hv_vmbus hv_netvsc hv_storvsc" \
  --add "lvm" \
  /boot/initramfs-<KVER>.img <KVER>
```

`--no-hostonly` tells `dracut` to stop being clever and build a generic image containing the full driver set. The resulting file is visibly larger, which gives you a cheap sanity check before you reboot.

```bash
ls -lh /boot/initramfs-<KVER>.img
# A host-only image may be 20 MB. A generic one lands nearer 80 to 95 MB.
```

File size alone is not proof, so verify the contents directly.

```bash
lsinitrd /boot/initramfs-<KVER>.img | grep -E 'hv_|lvm|dm_mod|device-mapper'
```

### 6.4 The LVM wall, and the root cause nobody suspected

This is the part of the project worth reading twice. ORA-APP-01 absorbed around a day of effort and resisted every technique that had worked elsewhere.

The symptom chain was genuinely confusing:

- The guest dropped to the `dracut` shell with `/dev/mapper/ol-root does not exist`
- From inside that shell, `ls /dev/sd*` **listed the disks correctly**, which proves `hv_storvsc` had loaded and the Hyper-V drivers were working
- So the storage layer was fine, and the volume group simply was not being assembled
- The obvious next move, running `lvm vgchange -ay` from the `dracut` shell, failed with **command not found**
- Rebuilding `initramfs` with `--add "lvm"` failed at build time with `dracut module 'lvm' cannot be found or installed`
- Yet `/usr/lib/dracut/modules.d/90lvm` existed in the chroot, so the module directory was right there

We tried three rebuild strategies against that wall.

| Attempt | Command shape | Result |
|---|---|---|
| Add the module | `--add "lvm"` | Build failed, `module 'lvm' cannot be found or installed` |
| Force the binary in | `--install "lvm"` | Build succeeded, 95 MB image, `lsinitrd` confirmed `/usr/sbin/lvm` present, and the guest still dropped to `dracut` with `lvm` not found |
| Copy the module directory | `--include .../90lvm .../90lvm` | Build succeeded, boot behaviour unchanged |

The second result is the interesting one. The image genuinely contained the `lvm` binary and the running system still could not execute it. That points at a file without its supporting libraries rather than a missing file.

The answer came from one diagnostic run inside the chroot rather than from another rebuild:

```bash
which lvm
# which: no lvm in (/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin)
```

Then, once the guest had network access:

```bash
yum reinstall -y lvm2 lvm2-libs
# Package lvm2 available, but not installed.
# No match for argument: lvm2
# Error: No packages marked for reinstall.
```

**The `lvm2` package was not installed in the guest at all.**

Everything else follows from that single fact, and in retrospect every symptom fits:

- `dracut` could not add the `lvm` module because the tooling the module wraps was absent, regardless of the module directory existing
- `--install "lvm"` copied a binary that had no libraries behind it, which is why it was present in the image and still unusable at runtime
- The guest booted perfectly well on Nutanix for years because its **original, install time `initramfs` already had a working LVM stack baked in**. Nothing was wrong on the source platform
- Every rebuild we performed on Hyper-V replaced that good boot image with one built from a system that could no longer supply the LVM pieces. We were not failing to add LVM support. We were **actively removing** the LVM support that was already there

That is the headline lesson of this engagement, and it generalises well beyond LVM:

> A `dracut` rebuild is not a repair operation. It is a packaging operation. It can only include what currently exists inside the target root filesystem. If something has gone missing from the installed system, rebuilding the boot image makes the situation worse, not better, and it does so silently.

**The interim workaround.** Before we found the root cause we needed the machine in service, and there was a working boot entry available. The `0-rescue` GRUB entry, built from the Red Hat compatible kernel `4.18.0-305.el8.x86_64`, booted cleanly every time, because rescue images are generated with the generic driver set and carry both the Hyper-V drivers and a complete LVM stack. We promoted it to the default.

```bash
grubby --info=ALL                  # list entries and note the index of the working one
grubby --set-default-index=2       # promote it
grubby --default-kernel            # confirm
```

**The client pushed back on this**, and the objection was reasonable. "Boot to rescue" sounds like an unfinished job. The argument that settled it is worth recording, because this conversation recurs on migration work: the `0-rescue` entry is not a degraded mode. It is a fully installed kernel from the same distribution, built from the Red Hat compatible kernel, supported by Oracle for production workloads, and frequently **more** compatible with third party hypervisors than UEK, which is tuned for Oracle's own platforms. The honest version of the argument is that it was a safe place to stand while we found the real problem, and we committed to coming back and fixing the default properly. We did.

**The permanent fix,** once network access to the Oracle repositories was available:

```bash
# Install what was actually missing
yum install -y lvm2 lvm2-libs
which lvm
# /usr/sbin/lvm

# Hyper-V guest integration daemons, for host visibility and clean shutdown handling
yum install -y hyperv-daemons

# Ensure the rescue image generator is present too
yum install -y lvm2 dracut dracut-config-rescue
```

With `lvm2` present, the boot image no longer needed forcing. A plain rebuild picked up the LVM stack and the Hyper-V drivers on its own, because both were now genuinely installed and detectable.

```bash
dracut --force --verbose \
  /boot/initramfs-5.4.17-2102.201.3.el8uek.x86_64.img \
  5.4.17-2102.201.3.el8uek.x86_64

lsinitrd /boot/initramfs-5.4.17-2102.201.3.el8uek.x86_64.img \
  | grep -iE 'hv_|lvm|dm_mod'

grub2-mkconfig -o /boot/grub2/grub.cfg
```

That is a four line fix for a problem that consumed a day. The time did not go into the fix, it went into looking in the wrong place, and the reason we looked in the wrong place is that we assumed the installed system was intact and only the boot image was wrong.

### 6.5 XFS metadata corruption, twice, from two different causes

The application server's root filesystem corrupted on two separate occasions, and the two incidents have different lessons attached.

**First incident, during the repair iterations.** The console began scrolling continuously while we were working:

```text
XFS (dm-0): Metadata corruption detected at xfs_iread_extents
XFS (dm-0): Unmount and run xfs_repair
```

The filesystem had protected itself by going read only, which also meant no repair command could run and no `dracut` rebuild could write its output. The probable cause was the forced resets we had been applying to a guest whose boot we were repeatedly interrupting.

We chose not to repair it. `xfs_repair -L` zeroes the log to make a filesystem mountable again, and on a database volume that is a data loss decision rather than a clean fix. We had the converted VHDX files still sitting on the staging server, so we deleted the virtual machine, deleted the damaged disks, copied fresh VHDX files across, and rebuilt the machine from known good images. Cheaper, faster, and with no ambiguity about what state the data was in afterwards.

**This is the clearest argument for keeping staging copies** until a migration is verified and signed off. Without them, that incident becomes a restore from backup and a much longer outage.

**Second incident, after the migration was complete.** The application server had been running in production when the Hyper-V host was rebooted ungracefully. The guest came back to an emergency shell with the same XFS corruption signature, because it never got the chance to flush to its VHDX.

This time repair was the right call, and the sequence matters:

```bash
lvm vgchange -ay ol
umount /sysroot                       # this step is mandatory
xfs_repair -v -L /dev/mapper/ol-root
reboot
```

`xfs_repair` refused to run until `/sysroot` was unmounted. The boot process had already mounted the volume before failing, and `xfs_repair` will not touch a mounted filesystem. Reaching for `xfs_repair` first and concluding "repair is broken too" when it refuses is an easy way to lose another hour. Unmount first, then repair.

After the repair the machine came straight back up and stayed up.

**The uncomfortable lesson here is about our own testing.** We reboot tested every machine after migration, and every one came back cleanly. What we had not tested was an ungraceful host level outage, which is a completely different failure mode. A guest initiated reboot flushes and shuts down in order. A host pulled out from under a guest does not. If you only test the graceful path you have validated the easy case and left the hard one to discover in production.

Installing `hyperv-daemons` closes part of this loop, because the integration services give the host a supported way to request an orderly guest shutdown rather than simply stopping the virtual machine.

### 6.6 The rescue ISO version is part of your toolchain

An early attempt to rescue the Oracle Linux 8.4 guests used the matching Oracle Linux 8.4 ISO, which seems like the obviously correct choice. It reported **"No Linux partitions found"** and refused to mount anything.

Switching to the Oracle Linux 8.10 ISO resolved it immediately. The 8.10 rescue environment detected the partitions and mounted the guest root without any manual intervention. Newer installation media carries newer `lvm`, `dracut` and kernel builds, with better Hyper-V device support and more capable automatic detection.

The rule that came out of this: **rescue with media equal to or newer than the guest, within the same major release.** Newer minor version is better. Crossing a major version is not, and for the Oracle Linux 6.5 machine we specifically used 6.x media, because an Oracle Linux 8 rescue environment running kernel 4.18 or 5.4 cannot usefully `chroot` into a 2.6.32 system. Glibc mismatches and incompatible tooling make that a dead end before you start.

### 6.7 Console only access was a genuine engineering problem

This reads like a complaint about ergonomics. It was not. It materially slowed the work and introduced errors.

The Hyper-V console does not support pasting. Enhanced session mode did not help, because the rescue environment booted from ISO does not run the guest integration services that enhanced mode requires. SSH into the guest worked fine when it booted its own rescue **kernel**, and was unavailable when it booted a rescue **environment from ISO**, which is exactly the situation in which we needed to type the longest commands.

So every repair attempt meant hand typing strings like `dracut -f -v --no-hostonly --add-drivers "hv_vmbus hv_netvsc hv_storvsc" /boot/initramfs-5.4.17-2102.201.3.el8uek.x86_64.img 5.4.17-2102.201.3.el8uek.x86_64` into a console, with a typo anywhere producing a failure that looks exactly like a technical failure.

The fix is to bring up networking and start `sshd` from inside the chroot, early, before attempting any real repair work.

```bash
# In the ISO rescue shell, bring up the interface
ip link show
dhclient eth0                         # or assign a static address
ping <GATEWAY>
modprobe hv_netvsc                    # if the interface is not present

# Bind mounts, then chroot into the guest
mount --bind /proc /mnt/sysroot/proc
mount --bind /sys  /mnt/sysroot/sys
mount --bind /dev  /mnt/sysroot/dev
mount --bind /run  /mnt/sysroot/run
mount --bind /dev/pts /mnt/sysroot/dev/pts
chroot /mnt/sysroot /bin/bash

# Start the guest's own SSH daemon
ssh-keygen -A                         # only if host keys are missing
/usr/sbin/sshd
netstat -tuln | grep 22               # confirm it is listening
```

From that point the repair is done from a real terminal with paste, scrollback, and copyable error output. Five minutes of setup that should have been the first thing we did rather than something we worked around for hours.

### 6.8 Oracle Linux 6.5: a kernel panic, not a driver problem

The legacy database server failed differently. No `dracut` shell, no missing root device, just an immediate kernel panic on the default boot entry, inside:

```text
dtrace_psinfo_alloc
```

This is not a migration artifact. It is the UEK kernel of that vintage trying to initialise its DTrace support on Hyper-V hardware and failing. No amount of `initramfs` work fixes it, because the fault is in kernel code rather than in driver packaging.

Oracle Linux 6.5 installs two kernels by default, and the second one is the answer. The Red Hat compatible kernel, a `2.6.32` build, booted cleanly and ran the Oracle 11g instance without complaint. We made it the default.

```bash
# GRUB Legacy on Oracle Linux 6, not GRUB 2
cat /boot/grub/grub.conf

# Option A, edit the default index directly
vi /boot/grub/grub.conf          # change default=0 to default=1

# Option B, use grubby
grubby --info=ALL
grubby --set-default=/boot/vmlinuz-2.6.32-431.el6.x86_64
```

We recommended against attempting a UEK repair on this machine, and the reasoning was about risk rather than difficulty:

- Oracle Linux 6.5 is long past end of life, so repository availability for package level repairs is unreliable
- The machine hosts a production database, so every repair attempt is a risk taken against live data
- The Red Hat compatible kernel is fully supported for Oracle Database workloads, so there was no functional gap to close
- Oracle Linux 6 uses `mkinitrd` rather than `dracut`, a different and less forgiving toolchain

Had UEK been mandatory, the known mitigation for older kernels panicking on Hyper-V is to disable NUMA in the bootloader by appending `numa=off` to the kernel line, alongside a `mkinitrd` rebuild with the Hyper-V drivers. We documented that path for the client and did not take it, because the working kernel was the lower risk answer for a production 11g database.

The real conclusion for this machine is not technical. An end of life guest operating system running an end of life database is a migration risk in its own right, independent of hypervisor. We flagged an upgrade path as a follow on recommendation.

### 6.9 One small trap worth knowing: flush before you reboot

Late in a repair session, after a successful `dracut` run, the instinct is to `reboot -f` and see whether it worked. That instinct can destroy the work you just did.

A freshly generated `initramfs` is a file of 80 to 95 MB, and parts of it may still be sitting in page cache rather than written to the VHDX. Force a reboot at that moment and you can reboot into a half written boot image, which presents as a brand new and completely misleading failure.

```bash
sync
sync
reboot -f
```

If `reboot -f` is unavailable or hangs, which happened to us more than once in rescue environments, resetting the virtual machine from the Hyper-V console is safe **once `sync` has returned**. Two keystrokes of insurance against repeating an hour of work.

---

## 7. Workaround versus permanent fix

Migration work under a maintenance window means separating "get this into service safely" from "make this correct". Both are legitimate, and conflating them is how people end up with undocumented production systems.

| Symptom | Immediate workaround | Permanent fix |
|---|---|---|
| Guest drops to `dracut`, disks not visible | Boot the `0-rescue` entry | Inject `hv_vmbus`, `hv_netvsc`, `hv_storvsc` into the target kernel's `initramfs` |
| Disks visible, volume group not assembled | Boot the `0-rescue` entry, set as default | Install `lvm2` and `lvm2-libs`, then rebuild `initramfs` normally |
| `dracut` rebuild appears to work, changes nothing | None, the rebuild was wasted | Name the target kernel explicitly, add `--no-hostonly`, verify with `lsinitrd` |
| Rescue ISO reports no Linux partitions | Manual `lvm vgchange -ay` plus manual mounts | Rescue with newer minor release media from the same major version |
| UEK kernel panics on Hyper-V, Oracle Linux 6 | Boot the Red Hat compatible kernel | Promote the Red Hat compatible kernel as default, or `numa=off` plus `mkinitrd` rebuild if UEK is mandatory |
| Root XFS corrupted during repair iterations | None available, filesystem is read only | Rebuild from the staging VHDX copies |
| Root XFS corrupted after ungraceful host outage | None, guest will not boot | `umount /sysroot` then `xfs_repair -v -L`, and install `hyperv-daemons` to reduce recurrence |
| Cannot paste into the repair console | Type carefully and accept the error rate | Bring up networking in rescue and start `sshd` from the chroot |

---

## 8. Validation and handover

What we checked before declaring each machine done.

**Disk integrity, before building anything.** `qemu-img info` to confirm the format is what we believe it is, and `qemu-img check` to confirm `corrupt: false`. This gate exists specifically because of the raw versus QCOW2 incident in section 4.2.

**Boot image contents, before rebooting.** `lsinitrd | grep -iE 'hv_|lvm|dm_mod'` to confirm the drivers and the LVM stack are genuinely in the image, plus a file size check as a rough signal. Confidence that a rebuild worked should come from inspecting the artifact, not from the command exiting zero.

**Default boot entry, explicitly.** `grubby --default-kernel` after `grub2-mkconfig`. A machine that boots correctly only when a human picks the right GRUB entry is not finished.

**Filesystem table review.** `cat /etc/fstab` with specific attention to two things. First, that mounts are by UUID or LVM path rather than `/dev/vdX`, since device naming changes when you change hypervisor. Second, that non critical data mounts carry `nofail`.

That second point deserves credit where it is due. The source guests already had `nofail` on their `/u02` and backup volumes, set by whoever built them originally. It meant that when data disks were not yet attached during our staged testing, the machines still booted to a usable operating system instead of hanging in emergency mode. A small configuration choice made years earlier removed a whole class of interruption from our work.

**Reboot test.** Every machine, after remediation. Worth repeating the caveat from 6.5 though: this validates the graceful path only. An ungraceful host outage is a separate test, and one we did not perform.

**Clean rollback position maintained throughout.** The source guests were never modified, only powered off, with a cluster snapshot taken before any extraction work. Rollback at any point was powering the original machine back on. That is the cheapest insurance available on a cold migration and it costs nothing but discipline.

---

## 9. Lessons learned

**Verify the environment, not just the code path.** Not one of the hard problems here was a bug. They were differences between where the guest was built and where it now had to run, plus one case of a package that had quietly gone missing long before we arrived. The guest was correct. Its assumptions were not.

**A rebuild packages, it does not repair.** The central lesson. `dracut` assembles a boot image from what exists in the target root filesystem. If something has been removed from the installed system, rebuilding makes things worse while appearing to succeed. Check that the tooling exists before you rebuild anything that depends on it:

```bash
rpm -q lvm2 lvm2-libs dracut dracut-config-rescue
which lvm
ls /lib/modules/<TARGET_KVER>/kernel/drivers/md/dm-mod.ko.xz
```

Three commands. Had we run them on day one we would have found the root cause in ten minutes instead of a day.

**Name the kernel explicitly, every time.** Inside a rescue chroot, `uname -r` reports the rescue media's kernel. Any `dracut` invocation that relies on it patches the wrong thing and reports success. Pass the output path and the version string by hand.

**Verify the artifact, not the exit code.** `lsinitrd` and a file size check. A build that exits zero has proved it ran, not that it produced what you asked for. Section 6.4's second attempt is the cautionary case: a successful build containing a binary that could not execute.

**Keep staging copies until sign off.** The XFS corruption during repair iterations was a non event because clean VHDX files were still on the staging server. The same incident without them is a restore from backup.

**Test the failure mode you are actually worried about.** Graceful reboots all passed. The production incident came from an ungraceful host outage, which is a different thing and was never tested. If you only test the easy path, production tests the hard one for you.

**Fix your tooling friction early.** Hours went into hand typing long commands into a console that would not accept paste, and the fix was five minutes of bringing up networking and starting `sshd` in the chroot. When a constraint is slowing every single iteration, spending time on the constraint beats spending it on the problem.

**The file extension you typed proves nothing.** `qemu-img info` before you build on any image. An API that hands back raw blocks does not care what you named the output file.

**A working kernel is a legitimate answer, and it needs honest framing.** Promoting the `0-rescue` or Red Hat compatible kernel got production workloads running safely while the real cause was still unknown. The client's discomfort with that was fair, and the right response was not to dismiss it but to explain precisely what the entry is, commit to fixing the default properly, and then actually do it.

**End of life guests are a migration risk of their own.** Oracle Linux 6.5 with Oracle 11g was the machine where we deliberately chose not to repair things, because the repository availability, the tooling age, and the production database together made every fix riskier than the workaround.

---

## 10. What I would do differently

Most of the pain was avoidable, and almost all of the avoidable part happens on the source side, before anything moves. The single highest leverage change is to prepare the guest while it is still running on Nutanix, where it is healthy, reachable, has a package manager, and has a working SSH session you can paste into.

```bash
# On the source guest, still on AHV, while it is healthy and online

# 1. Confirm the Hyper-V drivers exist in the kernel
modinfo hv_vmbus

# 2. Make their inclusion in initramfs persistent
echo 'add_drivers+=" hv_vmbus hv_netvsc hv_storvsc hv_balloon "' \
  > /etc/dracut.conf.d/hyperv.conf

# 3. Back up the current boot image before touching it
cp /boot/initramfs-$(uname -r).img /boot/initramfs-$(uname -r).img.bak

# 4. Rebuild and verify
dracut -f -v
lsinitrd | grep hv_

# 5. Confirm the LVM stack is genuinely installed, the lesson of section 6.4
rpm -q lvm2 lvm2-libs dracut dracut-config-rescue

# 6. Install the Hyper-V guest integration daemons
yum install -y hyperv-daemons

# 7. Unpin the MAC address
vi /etc/sysconfig/network-scripts/ifcfg-eth0     # remove HWADDR
```

A guest prepared this way boots on Hyper-V on the first attempt. No rescue ISO, no chroot, no console typing, no `dracut` guesswork. The entire content of section 6 becomes unnecessary.

![Decision tree for remediating a Linux guest that will not boot after a cross hypervisor migration, covering driver injection, missing package recovery, and the kernel fallback path](https://raw.githubusercontent.com/wiki/git-muhammad-sadique-i987/projects/report-diagrams/04-remediation-decision-tree.png)

### Reusable pre flight checklist

On the source guest, before shutdown:

- [ ] Boot firmware confirmed, `ls /sys/firmware/efi` or `acli vm.get <VM> | grep uefi_boot`, which fixes the target generation
- [ ] `/etc/fstab` uses UUIDs or LVM paths, never `/dev/vdX`
- [ ] `nofail` present on non critical data mounts
- [ ] `rpm -q lvm2 lvm2-libs dracut dracut-config-rescue` all return installed
- [ ] Hyper-V drivers persisted via `/etc/dracut.conf.d/hyperv.conf`, rebuild verified with `lsinitrd | grep hv_`
- [ ] `hyperv-daemons` installed
- [ ] `HWADDR` removed from interface configuration, persistent net rules cleared on older releases
- [ ] Kernel inventory recorded, `ls /lib/modules` and `grubby --default-kernel`
- [ ] Disk and controller layout recorded, including which disk is the boot disk
- [ ] Application and database stopped cleanly, then guest shut down cleanly
- [ ] Source cluster snapshot taken after shutdown, as the rollback point

On the target, before first boot:

- [ ] Generation matches the source firmware
- [ ] Boot disk on IDE Controller 0, Location 0, data disks on the SCSI controller
- [ ] Network adapter left disconnected
- [ ] Every converted image passed `qemu-img info` and `qemu-img check`
- [ ] Rescue media of the correct major version, newest available minor, already downloaded and to hand
- [ ] Staging copies of all VHDX files retained until sign off

---

## 11. Command reference

### Nutanix extraction

```bash
# Map a guest to its disk UUIDs and NFS paths
acli vm.get <VM_NAME> include_vmdisk_paths=1 | more

# Convert a raw vdisk to compressed QCOW2, on the CVM, inside a screen session
screen -S migration_disk01
qemu-img convert -c -f raw -O qcow2 \
  nfs://127.0.0.1/<CONTAINER>/.acropolis/vmdisk/<VMDISK_UUID> \
  nfs://127.0.0.1/<CONTAINER>/disk01.qcow2

# Monitor and verify
screen -ls
screen -r <session_id>
ps -ef | grep qemu-img
qemu-img info  nfs://127.0.0.1/<CONTAINER>/disk01.qcow2
qemu-img check nfs://127.0.0.1/<CONTAINER>/disk01.qcow2
```

Transfer out over SFTP to the cluster virtual IP, **port 2222**, as the Prism **admin** user, with hidden files shown, from `/<CONTAINER>/.acropolis/vmdisk/`.

### Format conversion

```powershell
qemu-img info disk01.qcow2
qemu-img convert -f qcow2 -O vhdx disk01.qcow2 disk01.vhdx
```

### Rescue, mount, chroot

```bash
lvm vgscan
lvm vgchange -ay ol
mount /dev/mapper/ol-root /mnt/sysroot
mount /dev/sda1 /mnt/sysroot/boot

mount --bind /proc    /mnt/sysroot/proc
mount --bind /sys     /mnt/sysroot/sys
mount --bind /dev     /mnt/sysroot/dev
mount --bind /run     /mnt/sysroot/run
mount --bind /dev/pts /mnt/sysroot/dev/pts

chroot /mnt/sysroot /bin/bash
export PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
```

### Driver injection and verification

```bash
ls /lib/modules                       # find the installed kernel version

dracut -f -v --no-hostonly \
  --add-drivers "hv_vmbus hv_netvsc hv_storvsc" \
  --add "lvm" \
  /boot/initramfs-<KVER>.img <KVER>

lsinitrd /boot/initramfs-<KVER>.img | grep -iE 'hv_|lvm|dm_mod|device-mapper'
ls -lh /boot/initramfs-<KVER>.img

grub2-mkconfig -o /boot/grub2/grub.cfg        # BIOS, Generation 1
# grub2-mkconfig -o /boot/efi/EFI/redhat/grub.cfg   # UEFI, Generation 2

touch /.autorelabel                   # SELinux relabel after editing from rescue
sync
sync
```

### Missing package recovery

```bash
rpm -q lvm2 lvm2-libs dracut dracut-config-rescue
which lvm

yum install -y lvm2 lvm2-libs
yum install -y hyperv-daemons
yum install -y lvm2 dracut dracut-config-rescue
```

### Offline package source from ISO

When the guest has no internet but you have installation media, mount it and point the package manager at it.

```bash
mkdir /mnt/iso
mount /dev/cdrom /mnt/iso
```

```ini
# /etc/yum.repos.d/local-iso.repo
[local-baseos]
name=Local BaseOS
baseurl=file:///mnt/iso/BaseOS
enabled=1
gpgcheck=0

[local-appstream]
name=Local AppStream
baseurl=file:///mnt/iso/AppStream
enabled=1
gpgcheck=0
```

```bash
yum clean all
yum repolist
```

### Boot entry management

```bash
grubby --info=ALL
grubby --default-kernel
grubby --set-default-index=<N>
grubby --set-default=/boot/vmlinuz-<VERSION>

# Oracle Linux 6, GRUB Legacy
vi /boot/grub/grub.conf               # change default=0 to default=1
```

### XFS repair

```bash
lvm vgchange -ay ol
umount /sysroot                       # mandatory, repair refuses on a mounted volume
xfs_repair -v -L /dev/mapper/ol-root
```

### Diagnosing from the `dracut` shell

```bash
ls /dev/sd*                           # disks listed means the Hyper-V drivers loaded
lvm vgchange -ay                      # if this is "command not found", see section 6.4
```

Boot with the splash screen disabled to see what is actually failing. At the GRUB menu press `e`, remove `rhgb` and `quiet` from the `linux` line, optionally append `rd.debug log_buf_len=1M`, then boot with `Ctrl+X`.

---

## Acknowledgement

This project was not solved alone. **[Muhammad Rizwan Zazi](https://www.linkedin.com/in/muhammad-rizwan-zazi-m-s-in-project-management-professional%E2%84%A2-5a8876215/)**, a former colleague, gave his time generously throughout. He acted as a technical sounding board while we were still shaping the migration approach, offered consultancy on the decisions that carried real risk, and on more than one occasion joined the session hands on when we were sitting in a `dracut` shell with no obvious way forward.

Several of the turning points described above came out of those conversations rather than out of any documentation. Work like this is far easier to write up cleanly afterwards than it is to live through at the time, and having someone experienced to think out loud with is worth more than any runbook. My thanks to him.

---

## 12. Closing

The technically interesting part of this project was not the format conversion. `qemu-img` does that in one command and does it reliably. The interesting part was the boot path, and specifically how convincingly a migrated Linux guest can lie to you about why it will not start.

Three machines produced three different failures, and in two of the three cases the first diagnosis was wrong. The application server spent a day looking like an `initramfs` problem when it was a missing package problem. The legacy database server looked like the same driver issue as the others when it was a kernel bug. The only reason either got resolved is that we eventually stopped rebuilding and started asking whether the thing we were packaging existed at all.

If there is one habit worth carrying out of this engagement, it is that one. Before you rebuild a boot image, verify that everything the boot image needs is actually installed. It is three commands, and on this project it was the difference between ten minutes and a day.

---

*Cross hypervisor migration work, Nutanix AHV to Microsoft Hyper-V, Oracle Linux guests. All client identifiers, host names, addresses and storage identifiers in this document have been replaced with placeholders.*