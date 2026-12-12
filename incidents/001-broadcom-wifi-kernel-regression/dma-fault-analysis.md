# DMA fault analysis

## Local evidence
Historical kernel logs show repeated Intel DMAR DMA read permission faults (reason 0x06, PTE Read access is not set) attributed to the wireless adapter. Earliest observed fault: December 8 18:39:17 local time, 35 seconds after the first journal entry of the post-upgrade boot. At 18:41:16 brcmf_msgbuf_tx_ioctl reported failure to reserve space in commonring. Further DMA faults occurred on December 9. Prior captured logs show command timeouts and scan failures (-5, then -12). The current wireless adapter IOMMU domain type is DMA-FQ. Broadcom firmware package history shows no December package update in retained logs.

## Interpretation
Strong evidence of a DMA mapping regression consistent with upstream commit f0ba5fd51ff2 and corrective commit 7ed5dce55fa8. The IOMMU is enforcing permissions; the observed permission fault is not evidence that IOMMU itself is defective. Exact causal patch attribution and distribution fix validation remain open. Historical boot-specific kernel attribution and comparison of fault counts are next. Do not disable IOMMU or install experimental modules for this investigation.

## References
- https://bugs.launchpad.net/bugs/2191149
- https://bugs.launchpad.net/bugs/2191374
- https://lore-kernel.gnuweeb.org/linux-wireless/bc905c5f-b7e3-470a-b89d-e983619acd1c%40gmx.de/t/
- https://git.ti.com/cgit/ti-linux-kernel/ti-linux-kernel/commit/drivers/net?id=7ed5dce55fa8393972b1bf2bf5af1c818c5e7dc2

Raw addresses, boot IDs and workstation identifiers omitted. No corrected Ubuntu kernel release verified yet.
