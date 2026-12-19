# Evidence register / 技術母源
Incident: 2026-12-16 to 2026-12-19, Asia/Taipei (UTC+08:00). Exact timestamps are included only where supported. Hardware: one four-bay Synology DS920+, two distinct Toshiba N300 22 TB units of the same reported model family (HDWG62CUZSVA for A), external adapter. Exact original adapter label, measured voltages under load, and official support status for this capacity on this NAS: **UNKNOWN**. Incident DSM minor build is not asserted without a matching capture. Inventory beyond this incident is intentionally omitted.

| ID | When (Taipei) | Observation and provenance | Does not establish |
|---|---|---|---|
| E01 | Dec 16 ~16:45 | Owner incident history: DSM degraded with Drive A at about 838 h. Quick SMART passed. The subsequent warranty request records A moved from bay 1 to bay 3 and repair failing about 1 h 36 min later. | Drive-level root cause, exact first disconnect timestamp. |
| E02 | Dec 16 evening | [Selected transcript](../evidence/incident_excerpt.md). Archived user-supplied SSH diagnostic transcription: A in bay 3 was logged unplugged, SATA link down, I/O error and recovery interruption. The link later came back. Kernel monotonic times put the first recovery-to-disconnect interval at approximately 95m 51s; the exact transfer time is UNKNOWN. At a degraded snapshot the two data md sets were each `[3/2]`. | Two different pools, proof of media damage, or proof that the host lost its AC supply. |
| E03 | Dec 16 evening | Archived SSH transcription: B, distinct near-new same-model unit, produced a similar loss of SATA link in bay 1; host uptime after the event was about 20 days 20 h. The second recovery-to-disconnect interval was approximately 69m 34s. Archived physical slot mapping confirms different controller paths for these two disconnects; OS device node names changed and must not be used as physical bay labels. | Exact electrical source, B recovery under replacement power, or both drives dropping at the same instant. |
| E04 | Dec 16–18 | Archived SMART: A at 838 h was PASSED, with raw attrs 5/197/198/199 = 0. A after swap: 838 h, power cycles 6, power-off retracts 5, CRC 0; at 851 h on Dec 18 the three counters remained 6/5/0. B at 0–1 h: cycles 1→2, retracts 0→1, CRC 0 at captures. The raw counters are supporting observations, not a power trace. | Proof that media or devices are fault-free; count causation. |
| E05 | Dec 17 ~18:57 | Owner reported swapping the external adapter; A was reinstalled, corroborated by matching private SMART identity across captures. Owner reported noticing possible looseness at the four-pin connection. | Verified electrical looseness, approved part equivalence, measured loading, or an isolated single-variable test. |
| E06 | Dec 19 ~22:06 | Owner confirmed repair and Data Scrubbing success, with a private DSM screenshot supplied in the incident thread. Treat this as owner-reported operation history; the screenshot is not distributed. | Every file independently restored or checked, all system members present, or long-term stability. |
| E07 | Dec 19 22:18 | Fresh read-only SSH `/proc/mdstat` and md sysfs. Data sets md2/md4 `[3/3] [UUU]`, degraded=0, idle. System sets md0/md1 `[4/3] [UUU_]`, degraded=1, idle. See [excerpt](../evidence/md_status_20261219.md). | How long stability lasted, what caused a missing system member, or individual files being intact. |
| E08 | Dec 16, 17, 19 | Warranty inquiry, distributor registration confirmation and repair options, owner paused shipment for validation, owner sent final engineering follow-up/thanks. Correspondence verifies reporting and decisions, not vendor endorsement or bench results. | Manufacturer diagnosis or acknowledgment of the final report. |
| E09 | Separate retired drive | Archived 2026-11-14 SMART for an old WD Gold 10 TB at 41,781 hours: 8 pending sectors, 851 interface CRC errors, 0 offline uncorrectable at that snapshot. Its last four logged ICRC/ABRT errors were at 1,963 power-on hours. Historical disconnects were also reported. Retired; current health, erase state and relationship to the N300 event are UNKNOWN. | 851 bad sectors, safe reuse, proof of the same root cause. |

## Cross-check matrix
| Unit and condition | Observed result | Evidence |
|---|---|---|
| A, original power, bay 1 | Degraded; quick SMART passed | E01 |
| A, original power, bay 3 | SATA loss and repair interrupted | E01–E02 |
| B, original power, bay 1 | Similar disconnect/I/O pattern on another controller path | E03–E04 |
| A, replacement power, reinstalled | Pool repair and scrub reported complete; data md membership verified | E05–E07 |
| B, replacement power | **UNKNOWN / not confirmed** | — |
| Original adapter tested under calibrated load, or deliberately reinstalled | **NOT PERFORMED** | — |

Evidence levels: raw contemporaneous excerpts (E02–E04), current verified point sample (E07), attributed owner reports (E01/E05/E06), a separately verified archival SMART snapshot (E09), and correspondence (E08, including the owner's sent message at Dec 19 22:14). Old kernel logs could not be re-exported with the current read-only identity: retained rotated files were permission-restricted, so original chat exports are used instead. Public excerpts are limited to these labels, status words and array member counts. No hostnames, account details, serials, paths containing user names or raw artifacts are required to understand the claims.

## Hypotheses
1. Shared power delivery (adapter, cable, or connection) is the leading explanation: two units on different paths before swap, A restored after swap.
2. Reseating and intermittent host-side power distribution/backplane faults remain plausible. No isolated connector or load test was performed.
3. A defect in either unit is not ruled out; an A-only or bay-3-only explanation does not account well for B's separate event.
