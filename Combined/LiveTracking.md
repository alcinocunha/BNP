# LiveTracking

## Purpose

Allow others to follow an entity's changing position over independently controlled periods, without requiring the entity to report its position separately for each period.

## Operational principle

If an entity *starts* two tracks, *t* and *u*, and *updates* its position to *p*, observers of both tracks see *p*. If the entity then *stops* *t* and *updates* its position to *q* with a later observation time, observers of *t* still see *p*, while observers of *u* see *q*.

## Types

```text
external Entity
  The entity whose position is being tracked.

external Position
  An opaque position supplied by the environment.
```

## State

```text
a set of Tracks with
  an Entity
  an active Flag
  an optional last Position
  an optional observedAt DateTime

Rule: A track has a last position if and only if it has an observedAt.
```

## Actions

```text
start (entity: Entity) : returns (track: Track)
  then
    create a fresh track associated with entity
    set active to true
    leave last and observedAt undefined
    return track

update (entity: Entity, position: Position, observedAt: DateTime)
  where
    some active track of entity has no position
    or has an observation time earlier than observedAt
  then
    for each active track of entity whose observation time
    is absent or earlier than observedAt
      set last to position
      set its observation time to observedAt

stop (entity: Entity, track: Track)
  where
    track exists
    entity of track = entity
    track is active
  then
    set active of track to false

delete (entity: Entity, track: Track)
  where
    track exists
    entity of track = entity
  then
    remove track
```

## Queries

```text
_position (track: Track)
  : optional (position: Position, observedAt: DateTime)

  Returns the last position and observation time of track,
  or no result if track does not exist or has no position.
```

## Notes

- Stopping a track freezes its last reported position and observation time.
- Deleting a track removes it entirely.
- A track may exist before receiving its first position.
- The surrounding application supplies positions and controls access to the position query.
- A new track can accept a delayed report observed before the track started. To exclude such reports, add a `startedAt` timestamp to each track and require `observedAt >= startedAt` for that track.
