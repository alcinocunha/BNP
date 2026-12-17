# Beaconing

## Purpose

Draw attention to a subject in a position for a limited time.

## Principle

If you drop a beacon the system will automatically expire it when the current datetime reaches its expiration, if the beacon is not withdrawn first.

## Types

```types
external Subject
  The subject beacons are drawing attention to.
```

## State

```state
a set of Beacons with
  a Subject
  a Position
  an expiration DateTime
```

## Actions

```actions
drop(subject: Subject, position: Position, expiration: DateTime) : returns (beacon: Beacon)
  where
    expiration is greater than now
  then
    create a new beacon with the given subject, position, and expiration.
    returns beacon
  
withdraw(beacon: Beacon) : returns ()
  where
    beacon is in the set of beacons
  then
    remove beacon from the set of beacons.

system expire(beacon: Beacon) : returns ()
  where
    beacon is in the set of beacons and has expiration earlier than now
  then
    remove beacon from the set of beacons.
```
