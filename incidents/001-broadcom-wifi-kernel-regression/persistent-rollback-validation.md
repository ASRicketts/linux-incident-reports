# Persistent rollback validation

## Configuration
Backed up /etc/default/grub. Selected the working kernel by explicit submenu and entry title. An initial duplicated assignment passed syntax validation but was caught during semantic review and corrected. Regenerated GRUB; both kernel images and initramfs files were detected. Verified generated default and grub-script-check PASS. Menu timeout retained at 20 seconds.

APT autoremove simulation did not propose removal of working kernel packages. No actual autoremove performed.

## Post-reboot results
- Running kernel: 7.0.0-44-generic
- Uptime: 1 minute
- Wi-Fi connected
- ICMP: 4/4 replies, 0% loss; min/avg/max 7.968/9.496/11.205 ms
- DNS: ubuntu.com resolved
- HTTPS: HTTP/2 200
- Four previously observed missing firmware requests returned ENOENT (-2). No communication timeouts or scan failures appeared in supplied filtered output.

The intended kernel booted and connectivity was restored after reboot. Unattended menu selection is pending explicit operator confirmation. This is a persistent mitigation, not a confirmed root cause or permanent fix. Retain newer kernel for investigation and continue security updates.

Identifiers and full HTTP headers excluded. Screenshots pending security review.
