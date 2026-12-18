# Logging

## Purpose

Enable retrospective examination of which events were recorded and when.

## Principle

If you log an event and subsequently log another, you can always see both events in the order they were logged, together with the time each was logged.

## Types

```types
external Event
  The event being recorded.
```

## State

```state
a seq of Entries with
  an Event
  a loggedAt DateTime
```

## Actions

```actions
log(event: Event): returns (entry: Entry)
  then
    create a new entry with the given event and loggedAt now
    append the entry to Entries
    return entry
```

## Notes

- Initially, the sequence of entries is empty.
- Each invocation of `log` creates a distinct entry, even when the same event is logged repeatedly.
- `loggedAt` denotes the time at which the entry was created.
- Entries are permanent and cannot be modified or removed.
