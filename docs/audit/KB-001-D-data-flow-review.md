# KB-001-D — Legacy data-flow and report boundary review

2026-12-16 ET | Static evidence, not release qualification

Exact legacy v1.9.0 archive and 0.13-P candidate reverified against recorded hashes; CRCs and all 51 candidate manifest entries passed. Fresh Python discovery passed 28/28 methods. PowerShell/.NET unavailable in this Linux session. Focused source recovery searches did not recover later-version bytes; absence not established.

| Family | Required disposition |
|---|---|
| Activity receipts | Sanitize target/detail, bound retention, distinguish persistence failure |
| System identity | Minimize hardware fingerprint and identifiers |
| Process/startup/software | Omit command strings and account identity from default export |
| Device, disk, DIMM, pagefile | Anonymous measurements and coverage, no serials or paths |
| Event messages | Default metadata only, explicit failed/unavailable states |
| Deep storage/library scan | Scoped traversal and aggregate exports |
| Historical import | Typed schema, machine/source provenance, units and comparability |
| Report packaging | Exact allowlist, unique output, integrity and partial-result verification |
| Startup backup/restore | Typed verified backup, exact trusted target and separate authorization |
| Dedup plans/clipboard | Private paths and hashes; stale plan cannot authorize deletion |
| Performance/PresentMon | Finite owned capture and verified tool provenance |
| Report opening/uninstaller | Internal data viewer and explicit trusted handoffs |
| Windows Update | Separate network consent, exact revision and verified outcome |
| Pre-reboot evidence | No default raw dump bundle; separate dump consent, integrity and capacity checks |
| Debugger outputs | Scoped local analysis, explicit symbol-network boundary, private output |

Priority static findings: legacy source lines 1538–1549 package copied minidumps and optionally full dumps; full-copy status is based on destination existence. Lines 543–589 persist startup commands and restore registry targets from file-backed records without demonstrated typed backup integrity. Lines 1048–1052 list and shell-open arbitrary immediate report-folder files. Lines 456–469 import prior reports without binding source provenance. Lines 167 and 480–481 suppress errors and force-write an archive before reporting completion. These are potential failure/privacy paths, not evidence of an actual incident.

Current private 0.13-P retains a narrowly allowlisted numeric report projection and explicit create-new JSON save. Parent reparse checks precede file open; race, native permission and partial-write behavior still require Windows qualification. Numeric profiles may identify a machine. No new candidate or code imported. Detailed private evidence archived with hash verification. Review is not exhaustive AST/reachability, semantic or rights clearance. KB-000 partial, KB-001 in progress, KB-002 pending; authorized Windows preflight remains next. No hosted jobs deliberately initiated, no OS changes or executable release.
