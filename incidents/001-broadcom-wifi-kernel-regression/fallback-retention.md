# Fallback kernel retention

## Verified change
The working kernel image and runtime modules were marked manually installed using apt-mark manual. Subsequent apt-mark showmanual output confirmed the generic headers, image and modules for 7.0.0-44-generic are manual.

This protects these packages from normal automatic removal without holding future kernel updates. Additional module requirements and simulated autoremove results remain to be reviewed.

## GRUB baseline
The default was entry 0, menu visibility was enabled, and timeout was 20 seconds. Both affected and working kernel entries were present under Advanced options for Ubuntu.

## Proposed next change
Select the working kernel by explicit submenu and entry title rather than numerical index. Back up configuration, regenerate GRUB, check syntax, review simulated autoremove and verify the running kernel and connectivity after reboot. Implementation and reboot validation are pending.

Filesystem identifiers and personal identifiers omitted.
