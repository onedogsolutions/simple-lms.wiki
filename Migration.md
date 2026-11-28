# Migration

The separate `simple-lms-migrator` plugin converts the legacy hierarchical `course` schema into native SimpleLMS records. It is a disposable utility and is not a runtime dependency of SimpleLMS.

## Safety model

- Content and learner analyses are read-only.
- Every write batch requires an exact confirmation phrase and reviewed hash.
- Content and relationship writes are idempotent through legacy ownership meta.
- Batch 3 rechecks learner state under a user-meta row lock and rejects stale plans.
- Batch 3 stores `_slms_native_migrator_backup` before changing learner meta.
- Failed locks, writes, or commits roll back that user's backup and learner-state changes.
- Nontransactional user-meta tables fail closed.
- Migration writes do not fire SimpleLMS completion hooks or issue certificates.

## Batches

| Batch | Confirmation | Result |
| --- | --- | --- |
| 1 | `MIGRATE_CONTENT` | Creates or updates native courses and canonical lessons. |
| 2 | `MIGRATE_RELATIONSHIPS` | Saves ordered curricula, reverse lookups, and commerce/membership links. |
| 3 | `MIGRATE_PROGRESS` | Remaps enrollment, lesson completion, course completion, and verification records. |

## Completed staging migration

```text
Batch 1: 10 courses created; 26 canonical lessons created
Batch 2: 10 courses linked; 57 curriculum links; 0 products; 0 levels
Batch 3: 70 users updated; 57 lesson records; 10 course records
         37 enrollment records; 0 verification records
```

Post-Batch-3 verification confirmed:

- 70 valid `_slms_native_migrator_backup` rows.
- 280 native learner-meta rows matching the canonical plans.
- Preserved legacy Pods enrollment rows.
- Unchanged ordered curricula and reverse lookups.
- Zero users or learner-state records requiring further writes.
- Certificate settings remained `aalp-certificate` with template ID `324`.

Stable reviewed hashes:

```text
plan_hash:        c6b4c57b0fd8b55843906ee983ad6bcab4038b037e99c9a318bee6b9cf0bfc1e
relationship_hash: 9668dd366b9b3c94bd876834825a67b7b24b976c02a2f90b5c383bcfe65ad0ae
progress_hash:    9ea219f55ef0ed15e161291f784cf5374fcbcc411f4845919afb7f385ca10840
```

## Validation

- Migrator integration suite: 301 assertions passed.
- Core SimpleLMS integration suite: 69 assertions passed.
- PHP syntax checks passed for both plugin bootstraps and all includes.
- The migrator ZIP passed archive-integrity and source-content comparisons.
- Public REST currently confirms 10 published native courses and 26 published native lessons.

## Remaining gates

Migration completion does not mean runtime acceptance or decommission readiness.

- Implement native curriculum rendering, Presto player rendering, completion UI, and Beaver Builder modules.
- Integrate the native account dashboard and replace certificate-page legacy referrer gating.
- Reconcile Gravity Forms field 18 and Gravity PDF rules that still use `/course/...` with native `/courses/...` URLs.
- Run authenticated playback, completion, verification, and certificate acceptance with an approved learner test account.
- Deactivate WPComplete, Pods, and the migrator only after runtime acceptance and explicit approval.

See [[Runtime Status]] for the current acceptance blockers.
