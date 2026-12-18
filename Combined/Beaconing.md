# Beaconing

## Purpose

Draw attention to a subject at a particular position without leaving outdated signals behind.

## Operational principle

If you *drop* a beacon for a subject at a position, anyone looking there can tell that the subject warrants attention. The beacon *expires* automatically at the chosen time, unless you *withdraw* it sooner.

## Types

```text
external Subject
  The subject to which attention is drawn.

external Position
  The position at which attention is drawn.
```

## State

```text
a set of Beacons with
  a Subject
  a Position
  an expiration DateTime

Rule: Initially, there are no beacons.

Rule: A beacon is active exactly when it exists
      and now < its expiration.
```

## Actions

```text
drop(subject: Subject, position: Position, expiration: DateTime)
  : returns (beacon: Beacon)
  where
    expiration > now
  then
    create a new beacon with the given subject,
      position and expiration
    return beacon

withdraw(beacon: Beacon)
  where
    beacon is active
  then
    remove beacon

system expire(beacon: Beacon)
  where
    beacon exists and now >= its expiration
  then
    remove beacon
```

## Notes

**Time.** `now` denotes the current instant. The system automatically performs `expire` when a beacon reaches its expiration or shortly afterward. A beacon ceases to be active at its expiration regardless of when it is removed.

**Multiple beacons.** Each drop creates an independent beacon. Multiple beacons may refer to the same subject and position. A subject remains marked for attention at a position while at least one such beacon is active.

**Presentation.** The surrounding application determines how active beacons are made perceptible.
