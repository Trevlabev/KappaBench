# KB-001-B — Execution boundary review
2026-12-13 (Eastern) | static development evidence | v1.9.0

Reopened the original ZIP and verified CRC, archive SHA-256 3d86ca249e3b6c50cf0ae2f5fd1e0ad5c80ebbacdf41df6ca989fe51ffb51ea8 and script SHA-256 f02e50a5642bf69cab49ddc4e865c4e668528489855093c9596f604a40963775. All 14 non-directory entries are text/source; no bundled PresentMon executable. Narrow lexical scan across all 14 entries found no candidate literal credential assignments, private key headers or literal named-user Windows paths matching the scan patterns. This is not a comprehensive secret/data or rights review. No legacy source imported or executed.

## Targeted manual review
| Original source lines | Boundary | Disposition |
|---|---|---|
| 12–16, 1623, CMD launcher | Elevated process and policy bypass | Replace entirely; no modern bypass |
| 59, 629, 735, 792, 1052, 1088, 1438 | Shell launches from selected paths | Restrict report opens to approved non-executable formats under verified local report root; external folder opens explicit |
| 276–277, 898, 924, 1717 | GPU executable lookup via PATH | Require verified tool identity, bounded execution, exit status, explicit unsupported data; never infer FPS |
| 343–345, 1537, 1821–1824 | Windows integrity checks | Privilege/cost-aware observations; native exit and localization validation |
| 504 | Scriptblock created from task text and invoked | Replace with fixed collector ID dispatch; no arbitrary task text |
| 640 | Process termination by name expansion | Block; selection must identify exact process and revalidate identity and impact |
| 552, 586, 796–797, 804–805 | Startup and gaming registry mutation | Block pending validated targets, backup type and readback |
| 765, 1430 | File deletion via VisualBasic recycle API | Block pending path identity and survivor verification; cancellation/partial receipts |
| 810 | DISM/SFC repair sequence | Block pending per-stage authorization/result handling; dependent stages stop on failure |
| 816–851, 935–937 | PresentMon wildcard discovery, named capture session and stop | Tool provenance and unique owned session required; never terminate unrelated session; avoid unvalidated pre-existing file removal |
| 1090–1113 | Registry uninstall string parsed, launched and recorded | Prefer explicit Windows Installed Apps handoff; no registry-supplied executable dispatch; exit status alone is not verification |
| 1304, 1311, 1317 | Dynamic vendor URLs | Explicit external navigation; destination allowlist |
| 1327–1340 | Windows Update COM search | Separate network action from default local audit; distinguish failed from zero results |
| 1369–1384 | Restore point, search, EULA, download, install | Block. Scan records revision at 1336 but installation selects only UpdateID at 1375; bind revision and explicit EULA authorization; checkpoint failure and download/install codes must affect outcome |
| 1391 | Restore point | Explicit action; verify created checkpoint; no guarantee of recovery |
| 1508, 1518–1519, 1527, 1693, 1730, 1791, 1805 | Native configuration queries | Fixed trusted command resolution, bounded output, privilege/error status, sensitive output handling |
| 1554–1587 | Embedded C# RAM allocation/stress | Opt-in bounded load test only; no PASS without verified test coverage |
| 1589 | Repair-Volume scan / CHKDSK fallback | Privilege/cost-aware explicit diagnostic; confirm filesystem behavior before classifying as non-mutating |
| 1593 | Kernel/filter command execution | Read-only adapter; handle denied/unavailable and redact driver paths |
| 1606–1631 | Generated debugger helper, dynamic CDB/WinDbg and symbol commands | Block helper launch; validate binary identity, isolate dump content, require separate network consent |
| 1637, 1641, 1645 | CIM/registry pagefile and Defender writes | Block pending per-step receipts, policy checks, verification and partial-failure recovery |
| 1651–1652, 2221–2268 | Native utilities and Settings/browser handoffs | Separate explicit handoff from automatic operation; no reboot or implicit cleanup |

Important additional findings: update revision drift, fixed PresentMon session ownership ambiguity, and report shell-association trust. The table is a targeted review of known high-impact paths, not an exhaustive semantic call graph. Embedded C#, native behavior and all remaining command/data-flow edges still require qualification. No license or redistribution clearance inferred.

## Next evidence
Prepared a private parser-only PowerShell inventory utility in the 0.2-P memory candidate. It parses the supplied script without importing or running it and reports command/member names and source locations. It has not run in this environment; its output requires privacy review. No PowerShell parser or Windows runtime available. Full KB-001 gate remains open.
