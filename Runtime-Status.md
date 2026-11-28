# Runtime Status

Updated: 2026-11-27

## Staging environment

- Site: `https://staging.laseraesthetics.org/`
- WordPress: 7.1.5
- PHP: 8.3.37
- MariaDB: 11.8.10
- Presto Player: 4.5.7
- Gravity Forms: 3.2.3.1
- Gravity PDF: 6.18.1
- Beaver Builder: 2.10.3.1
- Beaver Themer: 1.6.1.1

## Acceptance summary

| Surface | Status | Evidence |
| --- | --- | --- |
| Native CPT inventory | Pass | 10 published courses and 26 published lessons are present and publicly addressable. |
| Course archive routing | Partial | Native URLs resolve and list courses, but the active presentation is not the native course-card shortcode. |
| Single course | Blocked | Native post content renders, but no curriculum or lesson links appear. |
| Lesson with course context | Blocked | Lesson content and video ID exist, but no Presto player renders. |
| Lesson without course context | Blocked | Lesson content renders, but no Presto player renders. |
| Logged-out account gating | Pass | The existing login form appears. |
| Native account dashboard | Blocked | SimpleLMS assets load, but the Beaver tabs contain no native account container. |
| Direct certificate link | Blocked | The Gravity Form column is hidden by legacy referrer rules, leaving the page blank. |
| Gravity PDF URL mapping | Suspected blocker | Field 18 and conditional rules use `/course/...`; native URLs use `/courses/...`. |
| Authenticated learner flow | Not run | Requires an approved learner test account and implemented learner-facing components. |

## Key blockers

1. No curriculum renderer or SimpleLMS Beaver Builder module library.
2. No Presto player renderer or completion UI. The REST endpoint and event tracker alone cannot complete playback.
3. The account page still uses legacy Pods relations and a `Coming Soon!` certificate tab.
4. The certificate page still depends on legacy referrer slugs.
5. Gravity Forms and Gravity PDF still contain legacy course URL prefixes.
6. Legacy Pods and WPComplete remain active, so rewrite and presentation collisions can continue.

## Decommission readiness

Not ready. Runtime acceptance must pass before legacy-plugin deactivation, migrator removal, permalink cleanup, or production rollout.
