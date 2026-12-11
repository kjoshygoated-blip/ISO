MacFinder OS - bootable ISO kit
===============================
You do NOT need Linux. GitHub builds the ISO for you (free, about 20-40 minutes).

1. Make a free account at github.com and click New repository (any name). Private is fine.
2. Unzip this kit. Upload ALL of it to the repository: "Add file" > "Upload files" > drag everything in
   (macfinder, overlay, build-iso.sh, README.txt and the .github folder).
   If GitHub skips the hidden ".github" folder: Add file > Create new file, type
   .github/workflows/build-iso.yml  and paste in the contents of that file from this kit.
3. Click the "Actions" tab > "Build MacFinder OS ISO" > "Run workflow" > Run.
4. When it turns green, open the repository's "Releases" (right side) and download MacFinderOS.iso
   (it is also under the run's "Artifacts").
5. Use the ISO:
   - Virtual machine (easiest test): VirtualBox or VMware > new Linux 64-bit VM, 4 GB RAM, attach the ISO, start.
   - Real PC: write it to a USB stick with balenaEtcher or Rufus (choose "DD mode"), then boot from the USB.
     Works on BIOS and UEFI PCs.

SAVING YOUR DATA: a live ISO forgets everything when you turn it off. To keep your account, notes, settings and
apps, plug in a second USB stick (or use a spare disk partition), format it ext4, exFAT or NTFS, and give it the
label MACDATA before booting. It is picked up automatically.

Inside the ISO the OS runs on a Linux version of the server (macfinder/server.py): real files, real Terminal,
real system info. Shut Down in the Apple menu powers the PC off.

Build it yourself on Linux/WSL instead:  bash build-iso.sh   (output: build/MacFinderOS.iso)
