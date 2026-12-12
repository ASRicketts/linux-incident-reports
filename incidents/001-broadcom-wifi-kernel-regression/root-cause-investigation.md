# Root cause investigation

## Local evidence
Both kernel image and module packages are installed (7.0.0-44.44 and 7.0.0-48.48). Kernel metapackage remains installed. No newer kernel appeared in the local package cache; freshness not verified.

The brcmfmac srcversion differs: 78D571CB41F30A386483D79 versus F50087E9515446086F9A568. Compressed module SHA-256 fingerprints differ, as expected across builds. Dependencies remain brcmutil,cfg80211. Source fingerprints indicate a difference in source inputs but do not isolate the causal change. Main firmware metapackage history shows installation on August 26; separate Broadcom firmware history remains to be checked.

## External corroboration (December 12, 2026)
A December 7 linux-wireless report describes the same chipset, kernel transition, wireless failure and successful rollback, with Intel IOMMU DMA read faults. A December 9 reply describes a related chipset. https://lore-kernel.gnuweeb.org/linux-wireless/bc905c5f-b7e3-470a-b89d-e983619acd1c%40gmx.de/t/

Suspected upstream change f0ba5fd51ff2: https://kernel.googlesource.com/pub/scm/linux/kernel/git/wireless/wireless-next/+/f0ba5fd51ff23077ce66cb9be79d41a4b7c19c5e

Corrective upstream commit 7ed5dce55fa8393972b1bf2bf5af1c818c5e7dc2 restores bidirectional RX DMA mapping; commit description names BCM4364. https://git.ti.com/cgit/ti-linux-kernel/ti-linux-kernel/commit/drivers/net?id=7ed5dce55fa8393972b1bf2bf5af1c818c5e7dc2

## Next validation
Inspect historical kernel journal for DMA read faults correlated with brcmfmac timeouts and the adapter PCI address. Inspect Broadcom firmware package history. Verify Ubuntu-specific patch inclusion before testing an updated kernel. No IOMMU bypass or custom driver changes planned at this stage.

Status: strong regression hypothesis; local causal mechanism and distribution fix not yet verified. Persistent mitigation remains operational. Identifiers omitted.
