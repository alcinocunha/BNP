# LiveTracking · Comparison and revision

GPT-6.3 Astra · [Original conversation](https://chatgpt.com/share/e/6b23e22e-da20-8330-a037-263c6409e4e7) · [Interaction index](../README.md)

> [Manual specification (A)](../../Designer/LiveTracking.md) · [Generated specification (B)](../../Assistant/LiveTracking.md) · [Combined specification](../../Combined/LiveTracking.md)

## User

I'm designing an app using Daniel Jackson's Concept Design theory, introduced in his book "The Essence of Software". How would you rate the following two alternative specifications of a LiveTracking concept? Give clear reasons why you prefer one to the other, and if none is ideal how would you combine or improve them. For more information about Concept Design see <https://61040.github.io/fa26/resources/>.

A)

**# LiveTracking**

**## Purpose**

Allow an entity to share their position with others.

**## Principle**

If an entity creates a track t, creates another track u, updates their position to p, stop track t, update their position to q, then the last position of track t will be p and the last position of track u will be q.

**## Types**

```types
external Entity
  The entity sharing live tracks.
```

**## State**

```state
a set of Tracks with
  an Entity
  an optional last Position
  an optional updatedAt DateTime

Rule: the last of a track exists iff the updatedAt also exists
```

**## Actions**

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

B)

**# LiveTracking**

**## Purpose**

Allow an entity to share their position with others.

**## Operational principle**

If an entity <em>\*starts\*</em> tracking with an initial position and <em>\*shares\*</em> access with a recipient, that recipient can read the position. As the entity <em>\*updates\*</em> its position, subsequent reads return the latest accepted report and its observation time. The entity can <em>\*revoke\*</em> a recipient's access or <em>\*stop\*</em> tracking to end access for everyone.

Position reports are supplied through the actions. “Live” refers to the latest accepted report; the observation time lets recipients assess its age.

**## Types**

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

**## State**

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

**## Actions**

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

Notation follows the supplied guidance on `[concept specifications]\([https://61040.github.io/fa26/background/specifying-concepts/](https://61040.github.io/fa26/background/specifying-concepts/)) and [state declarations]\([https://61040.github.io/fa26/background/specifying-concept-state/](https://61040.github.io/fa26/background/specifying-concept-state/)), with the lifecycle and independence checks described in [defining concepts]\([https://61040.github.io/fa26/background/defining-concepts/](https://61040.github.io/fa26/background/defining-concepts/)) and [common flaws]\([https://61040.github.io/fa26/background/flaws-in-concept-definitions/](https://61040.github.io/fa26/background/flaws-in-concept-definitions/)).`

## Assistant

#### Overall assessment

I would rate **A at 5/10 and B at 8/10** as they currently stand.

I would choose B as the starting point for an application that allows people to share their live location with selected recipients. However, **A contains an interesting design idea that B loses**, namely the ability to maintain multiple independently stoppable tracks for the same entity.

The distinction matters because these are actually two different behavioral designs, despite having identical stated purposes.

My assessment follows the [MIT 6.1040 Concept Design rubric](https://61040.github.io/fa26/rubrics/concept-design/), particularly its emphasis on purpose, independence, precision and appropriate decomposition. The numerical ratings are my own. [6.1040 Software Design](https://61040.github.io/fa26/rubrics/concept-design/)

#### 1. Comparative evaluation

| Criterion | A | B | Preferred |
| --- | --- | --- | --- |
| Clarity of purpose | 6/10 | 6/10 | Equal |
| Operational principle | 6/10 | 9/10 | B |
| State specification | 6/10 | 9/10 | B |
| Action specification | 4/10 | 9/10 | B |
| Internal consistency | 3/10 | 9/10 | B |
| Separation of concerns | 8/10 | 7/10 | A |
| Simplicity | 9/10 | 7/10 | A |
| Reusability | 8/10 | 7/10 | A |
| **Overall** | **5/10** | **8/10** | **B** |

The overall score gives greater weight to behavioral correctness and fulfillment of purpose. I would also distinguish the quality of the underlying idea from the quality of its specification.

#### 2. Analysis of A

##### What I like

**A has an elegant underlying behavioral model.**

One position update affects multiple tracks, each of which can potentially have an independent lifetime.

This is a meaningful behavior beyond ordinary CRUD operations. It resembles Jackson's `Styling` example, in which changing a style propagates the change to every paragraph associated with that style. The course guidance specifically uses this example to illustrate why an operational principle sometimes needs multiple individuals to demonstrate its essential behavior. [6.1040 Software Design](https://61040.github.io/fa26/background/specifying-concepts/)

A also has several attractive properties:

- It is small and easy to understand.
- It makes few assumptions about the application.
- It separates position tracking from the identity of recipients.
- It allows a track to exist before the first position becomes available.
- It could be composed with different mechanisms for sharing, authorization and distribution.

I would preserve these qualities where possible.

##### Problem 1. The operational principle is impossible to execute

This is A's most serious flaw.

Consider its defining scenario.

| Action | Track t | Track u |
| --- | --- | --- |
| `create(entity)` → t | Empty | — |
| `create(entity)` → u | Empty | Empty |
| `update(entity, p)` | p | p |
| `stop(t)` | p, stopped | p |
| `update(entity, q)` | p, stopped | q |

There is no `stop` action in A. There is only `delete`.

If we substitute `delete(t)`, the final state becomes:

| Track t | Track u |
| --- | --- |
| Does not exist | q |

Furthermore, there is no state component that distinguishes active tracks from stopped tracks.

Consequently, neither the state nor the actions support the operational principle.

This is precisely the kind of inconsistency addressed in Jackson's discussions of insufficient state and missing actions. [6.1040 Software Design](https://61040.github.io/fa26/background/flaws-in-concept-definitions/)

##### Problem 2. The principle does not demonstrate the purpose

The purpose says:

> Allow an entity to share their position with others.

But the principle never mentions another party, how that party gains access to the track, or what they can observe.

The principle demonstrates **independent propagation of position updates**, while the purpose describes **position sharing**.

These can be reconciled in two ways:

- Change the purpose to capture the independent lifetime of tracks.
- Change the principle to explain how people benefit from those tracks.

I would do both.

Importantly, I would **not** automatically penalize A for lacking an explicit read query. Jackson's specification guidance treats concept state as observable at the design level. Queries become necessary when defining how implementations access that state. [6.1040 Software Design](https://61040.github.io/fa26/background/specifying-concepts/)

The absence of a recipient is a deeper question about conceptual responsibility.

##### Problem 3. Position timestamps have ambiguous semantics

A sets `updatedAt` to `now`.

Suppose a device records two positions and their reports arrive out of order.

| `Position` | Observed | Received |
| --- | --- | --- |
| p | 10:00 | 10:06 |
| q | 10:05 | 10:05 |

A ends up displaying p with a timestamp of 10:06, even though q is the more recent observation.

This may be acceptable if the intended concept records the latest received message. For live location sharing, I would generally prefer B's interpretation.

##### Problem 4. Minor specification omissions

- Position is used without being declared.
- `create` should explicitly associate the new track with the supplied entity.
- The distinction between stopping and deleting needs to be defined.
- The `update` precondition should check for an active track once stopped tracks become possible.

These are straightforward to repair.

#### 3. Analysis of B

##### What I like

B is a substantially more complete and internally coherent specification.

Its operational principle establishes a recognizable sequence of events through which the user obtains value.

- An entity starts tracking.
- A recipient receives access.
- The recipient can observe the position.
- Updates become available to the recipient.
- Access can be withdrawn.

The state directly supports this behavior, and the actions specify their effects precisely.

Several individual decisions are particularly good.

###### A. Observation time

Making `observedAt` an explicit input correctly separates the time at which the position was measured from the time at which the report was processed.

The ordering constraint also prevents delayed reports from replacing newer information.

###### B. Explicit tracking identity

Even though there can be only one active tracking per entity, retaining a distinct `Tracking` identity is useful.

Consider the following sequence:

1. Alice starts tracking session T1.
2. Alice stops T1.
3. Alice starts tracking session T2.
4. A delayed update belonging to T1 arrives.

B prevents that update from affecting T2.

I would retain this design decision.

###### C. Lifecycle completeness

B explains what happens when tracking starts, when it ends, when access is revoked and when tracking restarts.

These decisions make it possible to reason about many scenarios beyond the operational principle.

###### D. Precise access semantics

B makes a useful distinction between preventing future access and withdrawing information already obtained.

This is a meaningful behavioral guarantee for a location-sharing application.

##### What I would improve

###### Problem 1. B may conflate two concepts

This is my principal reservation about B from a Concept Design perspective.

B appears to combine two potentially independent courses of action.

|  | LiveTracking | Sharing |
| --- | --- | --- |
| Purpose | Maintain an up-to-date position | Control who can access a resource |
| Principal state | Position, observation time, tracking session | Resource, recipients |
| Actions | `start`, `update`, `stop` | `share`, `revoke` |
| Independently useful | Yes | Yes |
| Potential reuse | Vehicles, deliveries, devices, people | Documents, photos, calendars, tracks |

Jackson's guidance identifies a compelling independently reusable subconcept as a reason to consider decomposition. It also cautions against fragmentation when decomposition introduces excessive coordination. [6.1040 Software Design +1](https://61040.github.io/fa26/background/flaws-in-concept-decompositions/)

Here, sharing is a particularly strong candidate for extraction because its behavior has very little to do with positions.

For example, consider future requirements involving:

- Public sharing links.
- Expiring access.
- Group permissions.
- Recipient acceptance.
- Different permission levels.

Should every concept that exposes a shareable resource independently implement these behaviors?

I would generally prefer a reusable `Sharing` concept if the application has other shareable resources.

However, if the application exclusively supports live position sharing and its permissions remain simple, B's integrated design is perfectly defensible. Concept Design does not require maximizing the number of concepts.

###### Problem 2. B introduces a significant restriction without explaining why

```text
a unique entity Entity
```

This means an entity can have at most one active tracking session.

That might be exactly right. But it eliminates one of A's most interesting properties.

Suppose Alice shares her location with:

- Her family during an entire journey.
- A friend until they meet.
- An event organizer during a particular activity.

B supports independently revoking these recipients. However, it cannot maintain three independently identifiable tracks with separate lifetimes and retained final positions.

Whether you need that capability is a product design decision.

###### Problem 3. Starting requires an initial position

B assumes a position is available when tracking starts.

In practice, a user might initiate live sharing before their device obtains its first location fix.

A's optional position supports that scenario more naturally. I would retain A's approach if starting before the first observation is a meaningful user interaction.

###### Problem 4. B is somewhat over-explained

Some of B's text would fit better in a Notes section, particularly:

- Explanations of the specification notation.
- General rules concerning preconditions.
- Assumptions about authentication.
- Explanations of implicit frame conditions.
- Alternative interpretations of position values.

These explanations are useful, especially for implementation or AI-assisted development, but they make the essential concept harder to see.

#### 4. The fundamental design decision

Before combining the specifications, I would resolve one question.

**What should someone see after tracking stops?**

There are three distinct possibilities.

| Behavior | Last position remains available? | Further updates received? |
| --- | --- | --- |
| Freeze a track | Yes | No |
| Revoke access | No, through that permission | No |
| Delete a track | No, through that track | No |

A's operational principle suggests the first behavior. B implements the second and third behaviors.

Each supports a different user need.

For example, retaining the final position might be desirable when tracking a delivery. Withdrawing access entirely might be preferable when sharing a person's live location.

I would make this distinction explicit in the design.

#### 5. My preferred design

Assuming A's multiple-track behavior is intentional and sharing is potentially reusable elsewhere in the application, I would separate the functionality into two concepts.

```mermaid
flowchart TD
    App[Application] -->|Start, update, stop| LT[LiveTracking]
    App -->|Grant and revoke access| S[Sharing]
    LT -->|Track identity| R[Application reactions]
    S -->|Access decision| R
    R -->|Authorized position| V[Recipient]
```

`LiveTracking` owns the behavior of tracks. `Sharing` owns the behavior of granting and withdrawing access to resources.

The application coordinates them through reactions. Neither concept needs to reference the other's state or actions internally, consistent with the course's composition model. [6.1040 Software Design](https://61040.github.io/fa26/background/decomposing-into-concepts/)

##### C. Proposed LiveTracking specification

I would combine A's simplicity and independently stoppable tracks with B's temporal precision.

### LiveTracking

##### Purpose

Allow others to follow an entity's changing position over independently controlled periods, without requiring the entity to report its position separately for each period.

##### Operational principle

If an entity *starts* two tracks, t and u, and *updates* its position to p, observers of both tracks see p. If the entity then *stops* t and *updates* its position to q, observers of t still see p, while observers of u see q.

##### Types

```text
external Entity
  The entity whose position is being tracked.

external Position
  An opaque position supplied by the environment.
```

##### State

```text
a set of Tracks with
  an Entity
  an active Flag
  an optional last Position
  an optional observedAt DateTime

Rule: A track has a last position iff it has an observedAt.
```

##### Actions

```text
start (entity: Entity) : returns (track: Track)
  then
    create a fresh track associated with entity
    set active to true
    leave last and observedAt undefined
    return track
```

```text
update (entity: Entity, position: Position, observedAt: DateTime)
  where
    some active track of entity has no position
    or has an observation time earlier than observedAt
  then
    for each active track of entity whose observation time
    is absent or earlier than observedAt
      set last to position
      set its observation time to observedAt
```

```text
stop (entity: Entity, track: Track)
  where
    track exists
    entity of track = entity
    track is active
  then
    set active of track to false
```

```text
delete (entity: Entity, track: Track)
  where
    track exists
    entity of track = entity
  then
    remove track
```

##### Queries

```text
_position (track: Track)
  : optional (position: Position, observedAt: DateTime)

  Returns the last position and observation time of track,
  or no result if track does not exist or has no position.
```

##### Notes

- Stopping freezes the last reported position.
- Deleting removes the track entirely.
- A track may exist before receiving its first position.
- Position acquisition and access control belong to the surrounding application.
- The position query is intended for use through authorized application interactions.

One additional decision would be needed if reports generated before a track started must never appear on that track. In that case, I would add a `startedAt` timestamp and constrain accepted observations accordingly.

---

##### Complementary Sharing concept

The second concept could be considerably more generic.

### Sharing

##### Purpose

Allow a resource owner to selectively grant and withdraw access to a resource.

##### Operational principle

If an owner *shares* a resource with Alice and Bob, both can access it. If the owner subsequently *revokes* Alice's access, Bob retains access while Alice loses it.

##### Types

```text
external Owner
external Resource
external Recipient
```

##### State

```text
a set of Resources with
  an Owner
  a recipients set of Recipients
```

##### Actions

```text
register (owner: Owner, resource: Resource)
  where resource is not registered
  then register resource with owner and no recipients

share (owner: Owner, resource: Resource, recipient: Recipient)
  where resource is registered to owner
    and recipient is not among its recipients
  then add recipient to its recipients

revoke (owner: Owner, resource: Resource, recipient: Recipient)
  where resource is registered to owner
    and recipient is among its recipients
  then remove recipient from its recipients

unregister (owner: Owner, resource: Resource)
  where resource is registered to owner
  then remove resource and its associated relations
```

##### Query

```text
_hasAccess (recipient: Recipient, resource: Resource)
  : one (allowed: Flag)

  Returns true iff resource is registered and recipient
  is among its recipients.
```

The application would instantiate `Resource` with `Track` and `Owner` with `Entity`.

##### Composition

The essential application reactions would have the following behavior.

| When | Then |
| --- | --- |
| A track is started | Register it as a shareable resource. |
| A track is deleted | Unregister it from Sharing. |
| A recipient requests a position | Return the position only if Sharing grants access. |
| A track is stopped | Preserve existing permissions if frozen positions should remain visible. |

A different application could withdraw all permissions when tracking stops, without changing how positions are updated.

#### 6. When I would choose each design

| Application requirement | Recommended design |
| --- | --- |
| Simple live location sharing with selected people | B, simplified |
| Independently stoppable tracking periods | C |
| Retaining the final reported position | C |
| Withdrawing visibility immediately upon stopping | B |
| Reusable permissions across several application features | C + Sharing |
| One live position per entity with independently revocable recipients | B |
| Tracking before the first position becomes available | A's optional position model |

#### Final verdict

**B is the better specification as written. A contains the more interesting abstraction.**

If your application resembles a conventional live location sharing service, I would adopt B, improve its purpose, simplify its presentation and reconsider whether sharing deserves its own concept.

If the independent lifetime of tracks is a deliberate requirement, I would adopt C with a separate `Sharing` concept.

The most important improvement, in either case, is to sharpen the purpose. Both original specifications use a purpose that could equally describe sending someone a static map pin.

For B, I would propose:

> **Purpose:** Enable selected people to follow an entity's changing position for as long as the entity chooses to share it.

For C, I would propose:

> **Purpose:** Enable independently controlled periods of position tracking from a single stream of position reports.

These purposes expose the fundamental difference between the designs and provide a much better basis for evaluating their behavior, which is central to Jackson's approach to Concept Design.
