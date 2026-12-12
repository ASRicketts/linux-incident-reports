# Incident 001 | Wireless failure following a Linux kernel upgrade

**Status: Mitigated | Awaiting vendor remediation**

## Summary
Following a system update, my Linux workstation stopped discovering wireless networks. I investigated radio status, hardware detection, driver binding, firmware logs and package history before testing a previous installed kernel. Wireless service returned and end-to-end connectivity passed. A persistent rollback was subsequently validated through an unattended reboot.

## Relevant environment
Ubuntu Linux; Broadcom BCM43602; brcmfmac driver. Affected kernel: 7.0.0-48-generic. Working fallback: 7.0.0-44-generic.

## Findings
Both kernels reported missing firmware files and the same fallback firmware version. Across eleven retained boot journals, all eight affected-kernel boots showed DMA read permission faults and firmware command timeouts; seven showed commonring reservation failures. All three fallback-kernel boots showed none of these signatures. Totals on the affected kernel were 24 DMA fault messages, 413 timeout messages and 15,995 ring failure messages.

The retrospective A-B-A comparison strongly supports a kernel-specific regression. Upstream reports and a corrective patch are consistent with the suspected DMA mapping mechanism, but exact patch attribution in the Ubuntu build remains unverified. Journal counts are matching messages, not necessarily unique events.

## Recovery and operational decision
Retained the working kernel and configured GRUB to select it by default. Validated wireless association, addressing, routing, ICMP, DNS and HTTPS, including after an unattended reboot. IOMMU protection remains enabled and future kernel updates are not blocked. Refreshed APT metadata on December 12, 2026; no newer supported kernel was advertised by the configured repositories. Running the older kernel is a temporary security tradeoff.

## Progress
- [x] Restore and validate connectivity
- [x] Confirm fallback package retention
- [x] Configure and verify persistent GRUB selection
- [x] Establish historical repeatability without another disruptive reboot
- [x] Investigate upstream reports and supported kernel availability
- [ ] Identify and validate a supported corrective kernel
- [ ] Restore standard boot selection and verify unattended boot
- [ ] Complete final postmortem and publication security review

## Investigation records
- [Timeline](timeline.md)
- [Diagnostic evidence](diagnostic-evidence.md)
- [Recovery validation](recovery-validation.md)
- [Fallback retention](fallback-retention.md)
- [Persistent rollback validation](persistent-rollback-validation.md)
- [Unattended boot confirmation](unattended-boot-confirmation.md)
- [Root cause investigation](root-cause-investigation.md)
- [DMA fault analysis](dma-fault-analysis.md)
- [Historical boot comparison](historical-boot-comparison.md)
- [Remediation status and exit criteria](remediation-status.md)

## Runbooks
- [Wireless troubleshooting](../../runbooks/linux-wireless-troubleshooting.md)
- [Kernel rollback](../../runbooks/kernel-rollback.md)

Personal identifiers and raw network addresses are excluded from this summary. Screenshot upload and final publication security review remain pending.
