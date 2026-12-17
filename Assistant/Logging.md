# Logging

A proposed specification using the supplied [concept-definition guidance](https://61040.github.io/fa26/background/defining-concepts/), [specification conventions](https://61040.github.io/fa26/background/specifying-concepts/), [state notation](https://61040.github.io/fa26/background/specifying-concept-state/), and [independence criteria](https://61040.github.io/fa26/background/flaws-in-concept-definitions/).

## Purpose

Preserve a dated history of events.

## Operational principle

If events are recorded with their occurrence dates, then requesting the history later returns every recording with its original event and date, in chronological order. Recording further events preserves the earlier recordings.

## Types

```text
types
  external Event
    // An opaque event identity; no event attributes are assumed.

  Entry
    // Internal individual type: a distinct recording created by Logging.

  DateTime
    // Built-in value type, interpreted as an absolute instant.

  HistoryItem = (entry: Entry, event: Event, occurredAt: DateTime)
    // Composite output value, containing identities and a date.
```

## State

```text
state
  a seq of Entries with
    an event Event
    an occurredAt DateTime

  Rule: Initially, Entries is empty.
  Rule: Each Entry appears exactly once in Entries.
  Rule: Sequence position represents recording order, not occurrence date.
```

## Actions

```text
actions
  record(event: Event, occurredAt: DateTime): returns (entry: Entry)
    where true
    then
      create a fresh Entry entry
      associate entry with the supplied event and occurredAt
      append entry to Entries
      leave all existing entries and their associations unchanged
      return entry

  history(): returns (items: seq of HistoryItem)
    where true
    then
      return exactly one HistoryItem for each entry in Entries,
        containing that entry and its associated event and occurredAt
      order items by occurredAt, earliest first
      break equal-date ties by position in Entries
      leave state unchanged
```

Each call to `record` creates a distinct entry, including calls with identical inputs. The supplied date denotes when the event occurred; late recordings may therefore carry earlier dates. Recorded entries and their associations are permanent.

