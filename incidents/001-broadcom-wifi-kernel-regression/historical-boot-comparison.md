# Historical boot comparison

## Method
Retrospective comparison of eleven retained kernel journals. Kernel version obtained from Linux version messages; counts are matching journal messages for wireless PCI device DMA read faults, firmware command timeouts, and commonring reservation failures. Boot offsets are relative to the collection session.

| Boot | Kernel | DMA faults | Timeouts | Ring failures |
| --- | --- | ---: | ---: | ---: |
| -10 | 7.0.0-44 | 0 | 0 | 0 |
| -9 | 7.0.0-48 | 3 | 54 | 9224 |
| -8 | 7.0.0-48 | 3 | 54 | 318 |
| -7 | 7.0.0-48 | 3 | 31 | 0 |
| -6 | 7.0.0-48 | 3 | 54 | 94 |
| -5 | 7.0.0-48 | 3 | 55 | 6127 |
| -4 | 7.0.0-48 | 3 | 55 | 55 |
| -3 | 7.0.0-48 | 3 | 55 | 95 |
| -2 | 7.0.0-48 | 3 | 55 | 82 |
| -1 | 7.0.0-44 | 0 | 0 | 0 |
| 0 | 7.0.0-44 | 0 | 0 | 0 |

## Findings
All eight observed -48 boots contain DMA faults and command timeouts; seven contain commonring reservation failures. Totals: 24 DMA read fault messages, 413 command timeout messages, 15995 commonring failure messages. All three -44 boots have zero matches for these signatures. This establishes a strong retrospective A-B-A association with the kernel transition and rollback. The first post-upgrade boot is confirmed as -48.

## Limitations
Journal counts are not unique events; rate limiting, retention and unequal boot durations affect counts. Timeout and ring matches are not independently device-filtered. A retrospective comparison is not a controlled patch-isolation experiment. Exact upstream patch inclusion in Ubuntu and a fixed release remain unverified. No further failure-inducing reboot is required to establish repeatability in the historical sample.

Identifiers, raw addresses and boot IDs excluded. Persistent mitigation remains validated. Publication pending security review.
