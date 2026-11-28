# SimpleLMS

SimpleLMS is a WordPress-native LMS with separate course and lesson post types, ordered many-to-many curricula, native enrollment, context-aware progress, Presto Player event tracking, Gravity Forms verification, and Gravity PDF certificate integration. Pods is not a runtime dependency of the core plugin.

## Current status

Updated: 2026-11-27

- The approved three-batch staging migration is complete.
- Staging contains 10 published native courses and 26 published canonical lessons.
- The migrator created 57 ordered curriculum links and converted learner state for 70 users.
- Post-migration verification found 70 valid learner backups, 280 native learner-meta rows, and zero pending importer writes.
- Learner-facing runtime acceptance is blocked. Curriculum rendering, Presto player rendering, completion UI, and Beaver Builder modules are not implemented yet.
- Legacy Pods and WPComplete remain active. No decommissioning or production rollout is authorized.

## Wiki pages

- [[Architecture]]
- [[Migration]]
- [[Runtime Status]]
- [[Development]]

## Source of truth

- [Repository README](https://github.com/onedogsolutions/simple-lms/blob/main/README.md)
- [Core project state](https://github.com/onedogsolutions/simple-lms/blob/main/STATE.md)
- `STATE.md` in the separate `simple-lms-migrator` workspace records importer-specific results and remaining gates.
