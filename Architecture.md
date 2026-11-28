# Architecture

## Runtime modules

`simple-lms.php` loads the core modules and registers the activation hook.

| Module | Responsibility |
| --- | --- |
| `Post_Types` | Registers `slms_course`, `slms_lesson`, taxonomy, meta, admin columns, and rewrite rules. |
| `Relationships` | Stores ordered course curricula and synchronized reverse lesson lookups. |
| `Access` | Resolves native, WooCommerce, PMPro, or logged-in access. |
| `Progress` | Stores canonical completion and resolves active-course navigation. |
| `Gravity_Forms` | Pre-populates verification, maps course URLs, and resolves conditional PDF configurations. |
| `Rest_API` | Exposes completion, curriculum, and settings endpoints. |
| `Shortcodes` | Renders course, account, and certificate views. |
| `Admin` | Registers the React Settings and Curriculum Builder screen. |

## Native data model

- Courses: `slms_course`, archive and rewrite slug `/courses/`.
- Lessons: `slms_lesson`, rewrite slug `/lessons/`.
- Ordered curriculum: `_slms_lesson_ids` on each course.
- Reverse lookup: `_slms_course_ids` on each lesson.
- Native enrollment: `_slms_enrolled_courses` on each user.
- Canonical lesson completion: `_slms_completed_lessons`.
- Course completion: `_slms_completed_courses`.
- Verification records: `_slms_verified_courses`.

A canonical lesson can belong to multiple courses without duplicating its post or Presto video. Lesson URLs include `?course_id={id}` when the lesson belongs to that course, keeping completion and next-step navigation in the active course.

## Access and progress flow

1. `Access::can_access()` validates the native course and configured access method.
2. Native access requires enrollment in `_slms_enrolled_courses`.
3. `Progress` intersects the ordered curriculum with canonical completed lesson IDs.
4. Completing a shared lesson updates every related course through the canonical lesson ID.
5. The active course controls the next lesson or verification URL.

## Completion and frontend boundary

The REST completion endpoint and `player-tracker.js` exist. The tracker listens for Presto Player's `endedMedia` event and submits `lesson_id` plus `course_id` to `/wp-json/simple-lms/v1/complete`.

The end-to-end learner mechanism is incomplete because the plugin does not currently render:

- a course curriculum or lesson list;
- a Presto player from `_lms_presto_video_id`;
- lesson navigation or a completion button;
- SimpleLMS Beaver Builder modules.

The tracker cannot complete a player that is absent from the page.

## REST API

Namespace: `/wp-json/simple-lms/v1/`

- `POST /complete` — records canonical lesson completion in course context.
- `GET /courses` — lists courses for the Curriculum Builder.
- `GET /lessons` — searches canonical lessons.
- `POST /courses/{id}/lessons` — saves an ordered curriculum and reverse lookups.
- `GET /settings` — returns settings and system status for administrators.
- `POST /settings` — validates and saves administrator settings.

Cookie-authenticated requests use the standard `X-WP-Nonce` header.

## Integration boundary

Core SimpleLMS does not require Pods, WPComplete, WooCommerce, PMPro, Gravity Forms, or Gravity PDF to load. Those integrations are used only when their features are selected or invoked. The separate migrator reads legacy Pods and WPComplete data only during conversion.
