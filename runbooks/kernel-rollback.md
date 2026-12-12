# Kernel rollback

Assumes Ubuntu with GRUB and an installed previous kernel.

1. Save work; ensure package transactions are finished.
2. Record uname -r and ls /boot/vmlinuz-*.
3. Reboot into GRUB Advanced options for Ubuntu; select previous kernel in normal mode.
4. Verify running kernel and affected service.

If the menu is hidden, back up /etc/default/grub before editing GRUB_TIMEOUT_STYLE=menu and GRUB_TIMEOUT=10. Run sudo update-grub and stop on errors. Inspect shutdown inhibitors before overriding them.

## Proposed retention for incident 001 (not verified)
```bash
sudo apt-mark manual linux-image-7.0.0-44-generic linux-modules-7.0.0-44-generic
apt-mark showmanual | grep '7.0.0-44'
apt-get -s autoremove
```
Review additional required modules and simulated removal plan before actual cleanup.

## Persistent selection (pending)
Inspect actual GRUB menu entries, back up configuration, select the intended default, regenerate GRUB and verify after reboot. Keep receiving security updates and test newer kernels before retiring the fallback.
