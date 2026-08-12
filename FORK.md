# MightyWeek fork of device_calendar

Based on upstream [`builttoroam/device_calendar`](https://github.com/builttoroam/device_calendar) **v4.3.3**.

## Why

On iOS 17+:

1. The Flutter `requestPermissions` channel used deprecated `requestAccess(to: .event)`, which grants **write-only** access. MightyWeek needs **full access** to read calendars/events.
2. After a grant, the existing `EKEventStore` instance can stay stale until process restart (upstream [#561](https://github.com/builttoroam/device_calendar/issues/561) / [PR #605](https://github.com/builttoroam/device_calendar/pull/605)).

## Changes (4.3.3+mw.1)

- `eventStore` is `var` so it can be recreated
- Flutter `requestPermissions` routes through the helper that calls `requestFullAccessToEvents` on iOS 17+
- Recreate `EKEventStore` after a successful grant (and when already granted)
