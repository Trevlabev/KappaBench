# Action and verification contract — initial design (KB-007 preparation)
No action executor is implemented or authorized by this document.

Every mutation uses an allowlisted action ID and version, exact validated target identity, required privilege, evidence preconditions, human-readable preview, explicit action-specific authorization, plan expiry, backup/rollback capability, verification procedure and outcome receipt. Revalidate all preconditions at execution. Reject arbitrary command text, stale/changed plans, unknown privileges, ambiguous paths and unsupported rollback claims. No auto-elevation or policy bypass; privilege acquisition belongs to the narrowly scoped executor.

Outcome states: planned, authorized, rejected, started, failed, partial, cancelled, applied-unverified, verified, rollback-attempted, rollback-verified, rollback-failed. A process exit code, job completion or reboot-pending state does not imply verified success. Cancellation does not reverse changes. A failed or partial step prevents further dependent mutations. Records identify actual completed steps and evidence, without raw machine identifiers in default export.

Legacy mutation mapping: startup entries, game settings, process termination, duplicate/temp recycle, Windows repair, update installation, restore points, pagefile and Defender preference changes. All remain blocked until action-specific tests and runtime verification. No security disabling, forced reboot, firmware modification or arbitrary execution.
