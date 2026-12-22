# Dell Precision A34 F1 skip

This x86-64 UEFI driver automatically supplies F1 to the Dell Precision T5810
and T7810 A34 firmware error screen. It needs no keyboard, operating-system
service, network connection, AMT configuration, or BIOS modification.

**Status:** Live-tested through unattended warm and cold boots on a T5810 A34,
and through unattended warm reboots on a T7810 A34.

## Compatibility

- Dell Precision Tower 5810 or 7810
- BIOS A34 only
- UEFI boot
- Secure Boot disabled, or a binary signed by a key in the firmware trust store
- SATA Operation set to AHCI. In RAID On mode the firmware never loads the
  driver entry (observed on a T7810 A34). From Linux,
  `sudo smbios-token-ctl --activate --token-id=0x0138` selects AHCI for the
  next boot.

Do not use this driver with another model or BIOS version. Remove it before a
BIOS update. It acknowledges every soft halt routed through the matching Dell
A34 event, not only fan and front-I/O warnings.

## How it works

Dell A34 queries a private 16-byte input protocol before reading a physical
keyboard. The firmware contains a consumer but no provider. This driver
installs that provider for protocol `292DF98D-748C-419E-8B6E-FECEBA3FCF63`.

Dell signals event group `1A4D8E9F-BF05-454B-8E01-B4AF9B86C086` immediately
before its error callback. The driver enables its provider at TPL 16 and queues
cleanup at TPL 8. During Dell's callback, `Query(1)` returns repeating
`TRUE, FALSE` pairs. Dell discards the first F1 read, accepts the next one, and
continues booting. Cleanup then disables the provider.

## Build

Install Clang, LLD, LLVM tools, GNU Make, and GNU-EFI headers. The validated
build used Clang/LLD 22.1.8 and GNU-EFI 4.0.4.

```sh
make clean
make
make inspect
sha256sum build/DellF1Skip.efi
```

The expected SHA-256 is:

```text
c68fea0c4f79d36636e788860610e8f4766a6ac800e7154042479faa789a0afe
```

## Install

These commands write a persistent UEFI driver entry. Replace `/dev/sda`, `1`,
and `/boot/efi` with the target's boot disk, ESP partition number, and mounted
EFI System Partition.

```sh
sudo install -D -m 0644 DellF1Skip.efi \
  /boot/efi/EFI/DellF1Skip/DellF1Skip.efi
sudo efibootmgr --create --driver --full-dev-path --index 0 \
  --disk /dev/sda --part 1 --label 'Dell F1 skip' \
  --loader '\EFI\DellF1Skip\DellF1Skip.efi'
sudo efibootmgr --driver --verbose
```

Confirm that the new number is first in `DriverOrder`, is active, and starts
with the platform's complete hardware path. An abbreviated
`HD(...)/File(...)` entry did not load on the tested T5810.

Reboot through the real warning screen without pressing a key. Reaching the
configured boot target is the only compatibility test that matters.

## Cover every SATA port

The full path names the SATA port of the disk. `Sata(2,65535,0)` is port 2,
which Linux calls `ata3`: Linux counts ports from 1, the device path from 0.
When the disk or its cable moves to another port, the firmware finds no file at
the path, loads no driver, and the F1 screen waits again (issue #1). Copy the
entry once for every other port, and keep the port in use first in
`DriverOrder`. The firmware skips an entry whose port does not hold this disk;
on a T7810 A34 such an entry added no measurable start time.

The T7810 has six SATA connectors on `Pci(0x1f,0x2)`, ports 0 to 5: HDD-0 to
HDD-3, ODD-0 and ODD-1. Each copy differs from the created entry in one byte,
the port. Set `src` to the number that efibootmgr created, leave its port out
of the list, and give every other port an unused number:

```sh
v=/sys/firmware/efi/efivars
g=8be4df61-93ca-11d2-aa0d-00e098032b8c
src=0000
for pair in 0:0001 1:0003 3:0004 4:0005 5:0006; do
	port=${pair%:*} new=${pair#*:}
	sudo xxd -p -c 4096 "$v/Driver$src-$g" |
		sed -E "s/03120a00..00ffff0000/03120a000${port}00ffff0000/" |
		xxd -r -p > "/tmp/Driver$new"
	sudo cmp -l "$v/Driver$src-$g" "/tmp/Driver$new" | wc -l    # prints 1
	sudo dd if="/tmp/Driver$new" of="$v/Driver$new-$g" bs=4096 status=none
done
sudo efibootmgr --driver --bootorder 0000,0001,0003,0004,0005,0006
sudo efibootmgr --driver --verbose
```

Two copies load only when two attached disks hold a partition with the same
GPT unique GUID, such as a clone of the boot disk. That is harmless. Each loaded
copy keeps its own state and installs the protocol on a new handle. Dell's event
enables every copy and each queues its own cleanup, and whichever copy Dell
queries answers the same `TRUE, FALSE` pairs.

## Check that it loads

`tools/probe.c` is an observer driver that installs no protocol. It writes the
non-volatile variables `F1SkipLoad` when the firmware loads it and `F1SkipEvent`
when the Dell error event fires. Build it with `make probe`, install
`build/probe.efi` as a second driver entry the same way, with copies for every
port, and look for both names in `/sys/firmware/efi/efivars` after a boot.

The variables stay until deleted. The probe can stay installed: delete both
variables before a restart and look for them after it. When a start stops at
the F1 screen, a missing `F1SkipLoad` means that no entry path matched the disk.

```sh
sudo chattr -i /sys/firmware/efi/efivars/F1Skip*-6b4d1c2e-1f0a-4d3b-9a2c-5e7f1d2a3b4c
sudo rm /sys/firmware/efi/efivars/F1Skip*-6b4d1c2e-1f0a-4d3b-9a2c-5e7f1d2a3b4c
```

## Remove

Use `efibootmgr --driver` to obtain the four-digit number of every entry
labelled `Dell F1 skip` or `Dell F1 skip probe`, and delete each:

```sh
sudo efibootmgr --driver --bootnum NNNN --delete-bootnum
sudo rm /boot/efi/EFI/DellF1Skip/DellF1Skip.efi
sudo rm -f /boot/efi/EFI/DellF1Skip/probe.efi
sudo rmdir /boot/efi/EFI/DellF1Skip 2>/dev/null || true
```

## Size and contents

- `f1.c`: 82 raw lines
- `Makefile`: 28 raw lines
- Total code and build definition: 110 raw lines
- `tools/probe.c`: 59 raw lines, diagnostics only
- `DellF1Skip.efi`: 2,048 bytes
- No imports, firmware blobs, console hooks, private state variables, or network dependency

This project is not affiliated with or supported by Dell Technologies.
