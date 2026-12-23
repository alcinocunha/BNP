# LiveTracking · Specification

GPT-6.1 Sol · [Original conversation](https://chatgpt.com/share/e/6b23e297-56b8-8328-9db3-7ae39ef0c8cd) · [Interaction index](../README.md)

## User

I'm designing a app with the Concept Design methodology first proposed by Daniel Jackson's in his book "The essence of software". I want you to specify a reusable concept **LiveTracking** whose purpose is to "Allow an entity to share their position with others." For more information about how to specify a concept check https://61040.github.io/fa26/background/defining-concepts/, https://61040.github.io/fa26/background/specifying-concepts/, https://61040.github.io/fa26/background/specifying-concept-state/ and https://61040.github.io/fa26/background/flaws-in-concept-definitions/. Return a markdown with the purpose, operational principle, types (including external types), state, and actions, each in a separate section. Use code blocks for the types, state, and action specifications.

## Assistant

### LiveTracking

#### Purpose

Allow an entity to share their position with others.

#### Operational principle

If an entity *starts* tracking with an initial position and *shares* access with a recipient, that recipient can read the position. As the entity *updates* its position, subsequent reads return the latest accepted report and its observation time. The entity can *revoke* a recipient’s access or *stop* tracking to end access for everyone.

Position reports enter through the actions. “Live” refers to the latest accepted report; its observation time lets recipients assess its age.

#### Types

```text
types
  external Entity
    // Opaque identity of an entity sharing its position.

  external Recipient
    // Opaque identity of a party receiving access.

  external Position
    // Immutable position value supplied at instantiation.
    // Its representation and reference system are unconstrained.
    // This concept stores and returns it without inspecting fields.

  // Built-in value type: DateTime, an ordered observation timestamp.
  // Internal individual type: Tracking, introduced by the state below.
```

Entity and Recipient can be instantiated with the same identity type. Identity inputs identify the entity or recipient on whose behalf an invocation occurs; establishing that identity belongs to the surrounding application.

#### State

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

The position and observedAt relations hold the latest accepted report for each active tracking period. All its recipients read that same report. Replacing a report retains no position history.

#### Actions

An action can occur only when its `where` conditions hold. State not explicitly changed remains unchanged. The final declaration is a query, distinguished by its leading underscore and lack of preconditions.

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

Sharing grants access to the current report and subsequent updates. Revocation and stopping prevent subsequent reads through `_position`; they cannot withdraw information already obtained. Starting again creates a fresh Tracking with no recipients. Updates referring to a stopped Tracking, or carrying an equal or earlier observation time, cannot occur.

Notation follows the supplied guidance on [concept specifications](https://61040.github.io/fa26/background/specifying-concepts/) and [state declarations](https://61040.github.io/fa26/background/specifying-concept-state/).

---

**File shown in the chat** · `LiveTracking.md` · [Generated LiveTracking specification](../../Assistant/LiveTracking.md)
