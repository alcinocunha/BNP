# LiveTracking

## Purpose

Allow an entity to share their position with others.

## Operational principle

If an entity *starts* tracking with an initial position and *shares* access with a recipient, that recipient can read the position. As the entity *updates* its position, subsequent reads return the latest accepted report and its observation time. The entity can *revoke* a recipient's access or *stop* tracking to end access for everyone.

Position reports are supplied through the actions. “Live” refers to the latest accepted report; the observation time lets recipients assess its age.

## Types

```text
types
  external Entity
    // Opaque identity of an entity sharing its position.
  external Recipient
    // Opaque identity of a party receiving access.
  external Position
    // Immutable position value supplied at instantiation.
    // Its representation and reference system are unconstrained;
    // this concept stores and returns it without inspecting fields.

  // Built-in value type: DateTime, an ordered observation timestamp.
  // Internal individual type: Tracking, introduced by the state below.
```

Entity and Recipient can be instantiated with the same identity type. Identity inputs identify the entity or recipient on whose behalf the invocation occurs; establishing that identity belongs to the surrounding application.

## State

```text
state
  a set of Trackings with
    a unique entity Entity
    a position Position
    an observedAt DateTime
    a recipients set of Recipients

  Rule: Initially the set of Trackings is empty.
  Rule: Each Tracking represents one active tracking period.
        The unique entity relation permits at most one active
        tracking period for each entity.
```

The position and observedAt relations hold the latest accepted report for each active tracking period. Recipients all read that same report. Replacing a report retains no position history.

## Actions

The specifications use `where` for preconditions and `then` for effects. An action can occur only when its preconditions hold. All state not explicitly changed remains unchanged. The final declaration is a query, distinguished by its leading underscore and lack of preconditions.

```text
start (entity: Entity, position: Position, observedAt: DateTime)
  : returns (tracking: Tracking)
  where no Tracking exists whose entity is entity
  then
    create a fresh Tracking with the given entity, position,
      and observedAt, and an empty recipients set
    return the created Tracking as tracking

share (entity: Entity, tracking: Tracking, recipient: Recipient)
  where tracking exists
    and entity of tracking = entity
    and recipient is not in recipients of tracking
  then
    add recipient to recipients of tracking

update (entity: Entity, tracking: Tracking,
        position: Position, observedAt: DateTime)
  where tracking exists
    and entity of tracking = entity
    and observedAt > observedAt of tracking
  then
    replace position and observedAt of tracking with the given values

revoke (entity: Entity, tracking: Tracking, recipient: Recipient)
  where tracking exists
    and entity of tracking = entity
    and recipient is in recipients of tracking
  then
    remove recipient from recipients of tracking

stop (entity: Entity, tracking: Tracking)
  where tracking exists
    and entity of tracking = entity
  then
    remove tracking and all its associated relations

_position (recipient: Recipient, entity: Entity)
  : optional (position: Position, observedAt: DateTime)
  Returns the position and observedAt of the Tracking whose entity
  is entity, if one exists and recipient is in its recipients set.
  Otherwise returns no result, including for unknown identities.
  Does not change state.
```

Sharing grants access to the current report and subsequent updates. Revocation and stopping prevent subsequent reads through `_position`; they cannot withdraw information already obtained. Starting again creates a fresh Tracking with no recipients, and updates referring to a stopped Tracking cannot occur. Reports with an observation time equal to or earlier than the current report cannot replace it.

Notation follows the supplied guidance on [concept specifications](https://61040.github.io/fa26/background/specifying-concepts/) and [state declarations](https://61040.github.io/fa26/background/specifying-concept-state/), with the lifecycle and independence checks described in [defining concepts](https://61040.github.io/fa26/background/defining-concepts/) and [common flaws](https://61040.github.io/fa26/background/flaws-in-concept-definitions/).
