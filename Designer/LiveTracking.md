# LiveTracking

## Purpose

Allow an entity to share their position with others.

## Principle

If an entity creates a track t, creates another track u, updates their position to p, stop track t, update their position to q, then the last position of track t will be p and the last position of track u will be q.

## Types

```types
external Entity
  The entity sharing live tracks.
```

## State

```state
a set of Tracks with
  an Entity
  an optional last Position
  an optional updatedAt DateTime

Rule: the last of a track exists iff the updatedAt also exists
```

## Actions

```actions
create(entity: Entity) : returns (track: Track)
  then
    create a new track with no last nor updatedAt
    returns track
  
delete(track: Track) : returns ()
  where
    track is in the set of tracks
  then
    remove track from the set of tracks

update(entity: Entity, position: Position) : returns ()
  where
    there is some track associated with entity
  then
    update all tracks of entity with last as the given position and updatedAt now
```
