# Remediation status — December 12, 2026

Status: mitigated; permanent remediation pending.

APT metadata refreshed successfully. Installed and candidate linux-generic-hwe-26.04 version: 7.0.0-48.48. The generic metapackage candidate is the same version. No linux package upgrades were listed, and the highest listed 7.0.0 generic kernel image was -48. No package upgrade was performed. The supported repositories configured on the workstation do not currently advertise a newer kernel.

External corroboration: Ubuntu package changelog lists 7.0.0-48.48 as current in resolute security/updates (https://www.ubuntuupdates.org/package/core/resolute/main/security/linux). Upstream correction 7ed5dce55fa8 exists, and an independent report describes a successful locally patched driver (https://lore-kernel.gnuweeb.org/linux-wireless/179685254360.14720.15079084960438100500%40vollbio.de/). No supported fixed Ubuntu build has been verified for this workstation.

## Operational decision
Keep the validated fallback, preserve IOMMU, retain the kernel metapackage and continue reviewing security updates. Older running kernel may lack security fixes present in newer builds; this is a temporary risk tradeoff, not a permanent solution. Avoid experimental packages or disabling memory protection. Review other pending updates separately.

## Exit criteria
Identify a supported kernel carrying the relevant correction; retain working fallback; install supported update; boot it once manually; validate wireless association, connectivity, absence of matching DMA faults, command timeouts and ring errors; test ordinary reboot and suspend/resume as appropriate; restore default kernel selection and verify unattended boot. Document final status and perform publication security review. No further affected-kernel reboot required.

Repository remains private; raw repository URLs from local APT output and system identifiers excluded.
