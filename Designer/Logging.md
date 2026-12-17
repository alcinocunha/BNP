# Logging

## Purpose

Preserve a dated history of events.

## Principle

If you record an event it remains in the log forever.

## Types

```types
external Event
  The event being recorded.
```

## State

```state
a set of Entries with
  a Event
  a loggedAt DateTime
```

## Actions

```actions
log(event: Event) : returns (entry: Entry)
  then
    create a new entry with the given event and loggedAt now
    returns entry
```