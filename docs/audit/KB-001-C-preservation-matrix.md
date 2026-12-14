# KB-001-C — Declaration and handler preservation matrix
2026-12-14 (Eastern) | static audit evidence | recovered v1.9.0 against private 0.12-P

Verified exact original archive and script hashes, candidate archive hash and both ZIP CRCs. Re-ran the unchanged 0.12-P Python suite: 26/26 methods passed. No new candidate or executable implementation. PowerShell and .NET unavailable in this environment.

Anchored lexical matches: 109 function declarations and 13 named scriptblocks, all 122 explicitly assigned a modernization disposition and source-coverage status. Also mapped 94 event registrations (87 Click, 3 Tick, 2 MouseDoubleClick, 1 SelectionChanged, 1 Closing), including direct OS handoffs. Primary handler targets only; not a transitive command graph, AST or complete semantic audit. Counts include helpers, so not release-completion percentages.

| Modernization disposition | Declarations / named blocks |
|---|---:|
| Retain intent | 5 |
| Replace implementation | 55 |
| Defer | 40 |
| Block unsafe legacy execution | 22 |
| Total | 122 |

Candidate-source coverage: 39 partial, 61 pending, 22 disabled. None runtime-qualified. Event dispositions: 40 replace, 34 defer, 20 block.

## Preservation and audit findings
- Legacy L402–405: moderate memory discrepancy classified Action Recommended; modern KB-MEM-001 uses Review. Modern rule uses byte-exact thresholds and Unknown for insufficient/contradictory evidence and below-4-GiB policy applicability. Legacy rounds values and clamps negative gap; Deep RAM L1706 uses a different moderate criterion. These are provisional semantic differences, not exact legacy parity. Mixed configured memory rate finding still missing.
- Legacy L1069 software name heuristics classify potentially necessary security, sync and VPN utilities as Optional; modern inventory intentionally omits removal recommendations.
- L1424–1432 claimed temp cleanup exclusions are not implemented as explicit canonical path/identity checks; block legacy mutation.
- L1647 post-reboot validation can emit PASS for absent WHEA output despite suppressed query errors; missing baseline does not prevent other PASS messages. Require valid boot boundary, coverage and comparison.
- L1816–1829 integrity check report success not gated on native exit status; trusted observation adapter and result handling remain pending.
- L2277 closure stops jobs and PresentMon; ownership and cancellation require runtime testing. Startup L2279–2293 automatically invokes refreshes, unlike explicit collection in 0.12-P.

Private detailed matrix revision 1: KappaBench_KB001_Legacy_Preservation_Matrix_0.12-P_R1.md, 44269 bytes, SHA-256 8776525463d7cf66bc1ac73e66748eb54a23fddc11992c74a8d62a39f0941bd9; Drive readback size/hash matched and owner-only permissions. R1 corrects L1705 to L1706; supersedes initial matrix without changing dispositions. No executable source or actual machine data in matrix. Private link omitted from public repository.

Folder-filter search returned zero results despite known files in folder. This indicates insufficient connector search coverage, not evidence of absent later archives. KB-000 remains partial. KB-001 remains in progress: full AST/data-flow, generated code and native behavior, rights/privacy and publication review outstanding. KB-002 not cleared. No new hosted jobs, branches, OS changes or executable publication. Next: actual parser and fixture execution in authorized Windows environment against unchanged exact 0.12-P; complete unresolved audit boundaries and source rights review. No new roadmap.
