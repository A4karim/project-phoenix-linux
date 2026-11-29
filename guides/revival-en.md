# Project Phoenix — Linux revival guide (English)

Draft v0.1. Tested observations relate to our MacBook Air case study, not every computer.

## 1. Prepare
Back up and verify your files. Record your exact model, RAM, CPU and OS version. Check 64-bit compatibility and Wi-Fi, graphics and storage support. Obtain a supported Linux Mint XFCE ISO from https://linuxmint.com/download.php and follow the official installation guide at https://linuxmint-installation-guide.readthedocs.io/. Verify the ISO and test a live USB before installing. Erasing a disk destroys its contents.

## 2. Establish a baseline
Run:
```sh
free -h
systemd-analyze
systemd-analyze critical-chain
```
Record boot measurements under comparable conditions. Do not disable AppArmor or other security services to improve boot time.

## 3. Optional memory optimization
On compatible Mint releases, check whether zram is already configured:
```sh
zramctl
apt policy zram-tools
```
If no competing zram configuration exists and the package is available:
```sh
sudo apt install zram-tools
zramctl
```
Recheck after reboot. To undo a newly installed package, use sudo apt remove zram-tools and reboot. Do not disable existing disk swap blindly.

## 4. Desktop customization
Install Plank if available:
```sh
sudo apt install plank
```
Launch it from the application menu. In XFCE panel preferences move the panel to the top if desired. Add Plank through Session and Startup > Application Autostart. Remove that autostart entry to undo. Avoid duplicate docks.

## 5. Browser and startup
Review optional startup applications one at a time; retain updates, networking, accessibility and security components. Test Firefox hardware acceleration both ways via Settings > Performance, and restore the original setting if performance worsens.

## 6. SSD maintenance
Check whether periodic TRIM is enabled:
```sh
systemctl is-enabled fstrim.timer
```
On a supported SSD, if disabled, consider enabling it with sudo systemctl enable --now fstrim.timer. Record the original state first. Keep backups regardless of SMART results.

## 7. Validate
Test Wi-Fi, audio, suspend, keyboard, graphics, browser and required applications. For Citrix use a supported client from the official vendor and comply with employer IT policy. Do not publish patient information or credentials.

See [our first case study](../case-studies/macbook-air.md). Exact hardware and distribution versions still need verification. No automatic installer is provided.
