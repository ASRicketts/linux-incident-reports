# Incident 001 | Wireless failure following a Linux kernel upgrade

Status: service restored; root cause investigation open.

## Summary
Following a system update, my Linux workstation stopped discovering wireless networks. I worked through radio status, hardware detection, driver binding, firmware logs and package history before testing a previous installed kernel. Wireless service returned and end-to-end connectivity passed.

## Relevant environment
Ubuntu Linux; Broadcom BCM43602; brcmfmac driver. Suspected affected kernel: 7.0.0-48-generic. Working fallback: 7.0.0-44-generic.

## Findings
Both boots reported missing firmware files and the same fallback firmware version. The failing boot showed command timeouts and scan errors; the working boot successfully scanned and associated. A kernel-specific regression is the leading hypothesis, not a confirmed root cause. Rebooting also resets hardware state.

## Recovery
Selected the previous kernel through GRUB. Validated wireless association, addressing, routing, ICMP, DNS and HTTPS.

## Outstanding work
- [ ] Confirm fallback package retention
- [ ] Configure and verify persistent GRUB selection
- [ ] Reproduce failure when disruption is acceptable
- [ ] Investigate fixes and validate an updated kernel
- [ ] Complete final security review before publication

## Records
- [Timeline](timeline.md)
- [Diagnostic evidence](diagnostic-evidence.md)
- [Recovery validation](recovery-validation.md)
- [Wireless runbook](../../runbooks/linux-wireless-troubleshooting.md)
- [Rollback runbook](../../runbooks/kernel-rollback.md)

Personal identifiers, network addresses, exact workstation model and screenshots are excluded.
