# Anonymized incident log excerpt
Selected SATA/RAID messages from archived owner-supplied SSH transcripts, separated by ellipses; not a continuous log. Kernel monotonic intervals are computed from the recovery and unplug markers, not wall clock times. Physical bay mapping was checked against the archived kernel/sysfs evidence.

| Before the adapter swap | Selected logged signal | Approx. from recovery start |
|---|---|---|
| Drive A, bay 3 | `ata1: device unplugged` … `SATA link down` … `I/O error` … `md2: recovery interrupted` | 95m 51s |
| Drive B, bay 1 | `ata3` / bay 1 … `SATA link down` … I/O error / interrupted recovery | 69m 34s |

In both traces the affected link later negotiated 6.0 Gbps again. Host uptime after the second event remained about 20 days 20 hours. Node names are intentionally omitted and are not a substitute for the bay mapping. No original path, SATA member identifier, address or disk serial is included.
