# macos-vmware-oc4vm-guide
# macOS in VMware with OC4VM — a tested guide

**English and italian version on releases**

A step-by-step guide to running macOS in a VMware Workstation Pro virtual
machine on a Windows PC, using the OC4VM templates, with the real-world
pitfalls we hit and how to get past them.

*Sequoia running full screen in VMware Workstation Pro (OC4VM Intel template).*
<img width="1919" height="1032" alt="Screenshot 2026-12-18 204125" src="https://github.com/user-attachments/assets/75a95509-ceb7-4d82-976d-f70dd052ee25" />


<img width="1219" height="757" alt="Screenshot 2026-12-18 203148" src="https://github.com/user-attachments/assets/bbc81b99-acac-4553-894d-72da2b2aa389" />

## Tested on

| Component | Tested |
|---|---|
| CPU | Intel Core Ultra 7 270K Plus · Intel Core Ultra 5 245KF |
| GPU | NVIDIA GeForce RTX 5060 8 GB · NVIDIA GeForce RTX 5060 Ti 8 GB |
| Host RAM | 16 GB · 32 GB |
| Guest RAM | 8 GB · 16 GB |
| Host OS | Windows 11 |
| macOS | Sequoia 15.8.4 tested end to end |


## Which macOS version?

`recoveryOS` lets you choose which macOS recovery image to download from
Apple. OC4VM templates are designed for a wide range, from Big Sur to
Tahoe. The procedure in this guide is the same; only the version you pick
in step 2 changes.

| macOS | Status in this guide | Notes |
|---|---|---|
| Big Sur 11 | Untested here | Older VMware Tools and app compatibility |
| Monterey 12 | Untested here | |
| Ventura 13 | Untested here | |
| Sonoma 14 | Untested here | |
| **Sequoia 15** | **Tested by us, end to end** | Reference path for this guide |
| Tahoe 26 | Untested here | Most experimental; expect rough edges |

If you try another version, please open an issue or PR with your hardware,
VMware and OC4VM versions, and what differed. That is how the untested
rows become tested.

## Honest expectations

- **Safe rehearsal:** Windows and your real disks are untouched. The VM
  lives in a folder; delete the folder or restore a snapshot and it is gone.
- **No Metal acceleration:** macOS sees VMware's virtual GPU with 128 MB,
  not your RTX and not the Intel iGPU. The UI is usable and smooth with
  VMware Tools, but dynamic wallpapers and some pages (About This Mac)
  may render blank.
- **Siri and Apple dictation do not answer for now** in this VM (microphone works,
  Apple voice services are refused with the VM's generic identity).
  Offline alternative: Voice Control in Settings → Accessibility.
- **Networking via NAT** through the Windows connection, Wi-Fi included.
  No LAN cable needed.
- The installer downloads several GB from Apple. On slow Wi-Fi this can
  take hours; installer time estimates are pessimistic and jumpy. Watch
  the progress bar, not the clock.

## Prerequisites

- Windows 11, virtualization enabled (Task Manager → Performance → CPU →
  "Virtualization: Enabled"; otherwise enable it in BIOS)
- At least 100 GB free on the disk that will host the VM
- Internet connection for the online installer

## Step 1 — Downloads (official sources only)

1. **VMware Workstation Pro** from the Broadcom portal: free for personal
   use, free account required. Install with default options.
2. **OC4VM** from the official GitHub releases:
   https://github.com/DrDonk/OC4VM
   Extract the zip. Do **not** download ready-made macOS ISO/VMDK images
   from third-party sites: unknown provenance, malware risk.
3. **QEMU for Windows** from https://qemu.weilnetz.de/w64/ (linked from
   qemu.org): latest `qemu-w64-setup-....exe`. The installer asks for
   admin rights and is unsigned; extracted, it runs with no issues and leaves
   nothing in the system.

## Step 2 — Template and recovery image from Apple

1. In the extracted OC4VM folder, copy the **Intel or AMD** template
   (under `vmware\`) matching your CPU to your own folder, e.g.
   for exaple `Documents\Virtual Machines\macOS-VM`. Do not put it inside VMware's
   program folder. The template folder is the one containing the `.vmx`
   file; a folder containing only `config.plist` is a configuration
   subfolder, not the template. If in doubt, search the extracted OC4VM
   folder for `*.vmx`.
   - This guide was tested on Intel. The AMD template exists in OC4VM,
     but AMD results are untested here: reports welcome.
    - Keep this layout in mind: one VM folder containing the template
     folder (`intel` or `amd`) and, next to it in Step 3, the recovery
     disk file. The `.vmdk` goes **beside** the template folder, not
     inside it:

     ```text
     macOS-VM\
       intel\                  <- template folder (contains the .vmx)
       macos-recovery.vmdk     <- recovery disk, added in Step 3
     ```
     
2. In the OC4VM tools for Windows, run **`recoveryOS.exe`** and download
   the recovery image of your chosen macOS version from Apple's servers.
   You get a `.dmg` file 
   - Windows Defender might block `recoveryOS` because it is unsigned. If
     it came from the official GitHub release, this is a false positive.

## Step 3 — Convert the .dmg to a VMware disk

If `recoveryOS` already produced a `.vmdk` file for you, use that and
skip to Step 4. Otherwise install QEMU and convert the `.dmg`:

1. Run the QEMU setup downloaded in Step 1
   (`qemu-w64-setup-....exe`) and complete the installation with default
   options.
2. Open PowerShell in the folder containing the `.dmg` and run the conversion
    with the installed `qemu-img`:

```powershell
& "C:\Program Files\qemu\qemu-img.exe" convert -p -O vmdk -o compat6 <your-file-name>.dmg macos-recovery.vmdk
```

## Step 4 — Configure the VM

1. VMware → File → Open → select the `.vmx` in the Intel or AMD template folder.
2. Edit virtual machine settings:
   - **RAM:** half your host RAM is a good rule (32 GB host → 16 GB guest;
     16 GB host → 8 GB guest)
   - **Processors:** 8 vCPU on a large host, 4 on a smaller one. Even
     numbers.
   - **Network Adapter: NAT**
   - The template disk (500 GB) is dynamic, not preallocated: it only
     grows as needed and does not consume 500 GB of real space.
3. Add → Hard Disk → **Use an existing virtual disk** → select
   `macos-recovery.vmdk` from the VM folder,without removing
    the template's OpenCore disk.
   
## Step 5 — Install macOS

1. Power on this virtual machine. At the OpenCore menu choose
   **macOS Base System**.
2. Choose your language → **Disk Utility** → Show All Devices → select the
   large virtual disk (500 GB).
3. Erase: name `Macintosh HD`, format **APFS**, scheme
   **GUID Partition Map**.
4. Quit Disk Utility → **Install macOS** → destination Macintosh HD. The
   rest downloads from Apple over NAT: this takes time.
5. At every reboot, choose **Macintosh HD** (or macOS Installer) at the
   OpenCore menu, never Base System again.
6. During setup: **skip Apple ID sign-in** for now and leave
   **automatic updates off**. On Hackintosh/VM setups.

The VM only sees its own `.vmdk` files: it cannot overwrite data on your
real disks. Everything macOS writes lands inside the virtual disk file.

## Step 6 — VMware Tools

1. With the VM off: Edit settings → CD/DVD (SATA) → Use ISO image file →
   `darwin.iso` from the OC4VM folder. Alternatively, inside macOS the
   **OPENCORE** volume contains the OC4VM folder with `darwin.iso`:
   double-click it to mount the VMware Tools disk.
2. Start the VM, open the **VMware Tools** disk, Install VMware Tools.
3. When macOS blocks the system extension: System Settings → Privacy &
   Security → **Allow** for VMware software (there may be two prompts:
   allow both).
4. **Known trap:** the first attempt may end with "Installation failed"
   precisely because of the extension block. Do not reboot: close the
   installer, reopen the disk, and run the installation a second time.
   Only reboot once it completes successfully.
5. After reboot: display resolution follows the window, pointer is
   smooth, drag-and-drop works between Windows and macOS.
6. Take a snapshot with the VM powered off.

## License

Guide text: [CC BY 4.0](LICENSE). Software and trademarks referenced
remain property of their respective owners.



     
