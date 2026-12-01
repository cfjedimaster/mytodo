# Changelog

## 2026-12-01

### Changed
- Made adding a task optimistic when online so new tasks appear and clear the input immediately, reconciling with the server response in the background (with rollback on server error, offline queueing on network drop, and coordination for immediate follow-up edits).
- Removed the redundant list-ownership pre-check `SELECT` query in `/api/todos` endpoints, relying on the database's composite foreign key constraint (`todos_list_owner_fkey`) to enforce ownership in a single round-trip.

## 2026-11-24

### Added
- Added an offline support and automatic sync highlights card to the landing page.
- Added `CHANGES.md` to track notable project updates.

### Changed
- Pinned the "Add a task" bar to the bottom of the main tasks panel and smoothly scroll to the top of the list when adding a task.
- Replaced the landing page footer call-to-action with author and GitHub source code links.

### Fixed
- Fixed the **List** dropdown in the task detail panel always displaying **Tasks** instead of the task's actual list when opening a task for editing.
