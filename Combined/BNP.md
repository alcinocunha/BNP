# BNP

Final concept composition for sharing animal sightings without notifications, the park management and control center, and visitor overload prevention. Visitor sightings are an application-level derived view of Logging, Thresholding, and the current time. Regions may overlap.

The composition uses the supplied Requesting, LiveTracking, Geofencing, Thresholding, and Logging specifications with their original action APIs. Thresholding's quantity is `Area`. Beaconing is omitted.

## Types

```text
concrete Vehicle
    A private vehicle used to visit the park

concrete Species
    A species living in the park

concrete Sighting
    An immutable record with a Species and a Position

value Position
    A geographic point
```

`Area` and `contains` are the geographic value type and predicate supplied by Geofencing. Positions and areas use the same spatial reference. `contains(a, p)` includes the area's boundary. Geographic area equality means equal footprints.

## Concepts

```text
instantiate Requesting

instantiate LiveTracking with
    Entity is Vehicle
    Position as Position

instantiate Geofencing with
    Vehicle as Item

instantiate Thresholding with
    Quantity is Area

instantiate Logging with
    Event is Sighting
```

## Execution model

- **Serialized requests.** Only Requesting actions initiate interactions. A new request may occur only after all reactions from the preceding request have settled.
- **Arbitrary reaction order.** Any pending reaction may execute next. Causal order is preserved: a reaction is scheduled only after its triggering action occurs.
- **Pre-state conditions.** Each rule has one triggering action and one consequent action. Its `where` clause reads concept state immediately before the trigger. Each matching binding schedules one invocation; consequent arguments are captured when scheduled.
- **Time may advance.** Concept actions are atomic state transitions, but waiting between actions can take time. A cascade does not need a constant logical timestamp or an expiration deadline.
- **Settled-state consistency.** The state invariants must hold when reactions are settled. View evaluation reads a coherent global snapshot. During a cascade, threshold statuses can temporarily lag position changes; all observations must finish before the next request.

A view evaluation is a read operation, not a Requesting action or a concept mutation. None of the concepts instantiated here requires a system expiration action.

## Application policies

- All concept collections start empty, including LiveTracking's tracks.
- Capacity limits count **vehicles**. Counting individual people would require occupancy data or a different tracked entity type.
- Regions may overlap, including at their boundaries. A vehicle is counted independently in every region containing its last reported position.
- `limitRegion` configures a previously unmonitored, nonempty area with a nonnegative integer vehicle limit. Identical existing areas and invalid limits have no effect. An overlapping but different area is accepted.
- Limits are fixed for each monitoring period, as in the supplied Thresholding specification. This composition does not change an existing area's limit, remove a region, or reshape it; those operations would need additional interface behavior.
- Sharing a sighting requires an active visit. Ending a visit deletes its track, while permanently logged sightings remain available to park management.
- Sighting age is measured from Logging's `loggedAt`, matching the original BNP invariant. Requesting provides no separate sighting-observation timestamp.

## Invariants

The following hold at settlement:

1. Each vehicle has at most one LiveTracking track.
2. Geofencing tracks exactly the vehicles whose LiveTracking tracks have a last position, with the same position. Consequently, the vehicles within each fence are exactly those whose tracks have a last position contained in that fence's area.
3. Fence areas are unique, and the set of Geofencing fence areas equals the set of areas monitored by Thresholding. Different areas may overlap.
4. Each monitored area uses comparison `AT_LEAST` and a nonnegative integer vehicle limit. Its status is `MET` exactly when its current vehicle count is at least that limit, and `NOT_MET` otherwise. No monitored area remains `UNKNOWN` at settlement.
5. The visitor display is exactly the derived `VisitorSightings(now)` view defined below: a log entry is visible if and only if it is less than 24 hours old and every monitored area containing its position has status `NOT_MET`.

The fifth property is obtained by evaluating the view; there is no independently stored collection of visible sightings to synchronize.

## Derived views

These definitions belong to the application composition. They read concept state without adding mutable application state or making one concept query another.

### Visitor sightings

```text
monitored(a) = a is in Thresholding.Quantities

OK(a) = monitored(a) and Thresholding.status(a) = NOT_MET

allowed(p) =
  for every monitored area a:
    contains(a, p) implies OK(a)

recent(x, at) =
  x is in Logging.Entries
  and at < Logging.loggedAt(x) + 24h

VisitorSightings(at) =
  { x in Logging.Entries |
      recent(x, at)
      and allowed(Logging.event(x).position) }
```

`VisitorSightings(at)` uses the log and threshold states from one snapshot and the supplied evaluation time. The current visitor map uses `at = now` and plots each returned entry's species and position.

The universal condition handles overlapping regions: one full containing region hides the sighting; all containing regions must be OK for it to be visible. Outside every monitored region, the condition is vacuously true. `UNKNOWN` does not count as OK while initialization is pending.

Thresholding owns the capacity comparisons. The view reads its statuses and does not compare vehicle counts with limits itself.

| State of a logged sighting | Visible to visitors? |
| --- | --- |
| Less than 24 hours old; outside all monitored areas | Yes |
| Less than 24 hours old; every containing area is OK | Yes |
| Less than 24 hours old; any containing area is full | No |
| Exactly 24 hours old or older | No |

As time passes, an entry leaves the view at `loggedAt + 24h`. A suppressed recent entry re-enters the view when all its containing areas become OK. Both changes follow from reevaluating the view; they require no drop, withdrawal, restoration, or cleanup action. Every log entry remains archived.

The UI refreshes this projection when the log, monitored areas, or threshold statuses change, and when a displayed sighting reaches its 24-hour boundary. A timer may request a fresh read at that boundary; it does not mutate a concept. A delayed refresh simply evaluates the view using the current time, with no action precondition that can become invalid.

Logging entries retain their distinct identities, including repeated reports with identical species, position, and timestamp.

### Control center

| Information | Projection |
| --- | --- |
| Vehicle positions | Each LiveTracking track's `_position` result |
| Vehicle count in fence `f` | Number of rows from `Geofencing._itemsWithin(f)` |
| Region limit and status | Thresholding fields indexed by `Geofencing.area(f)` |
| Recent animal sightings | All Logging entries satisfying `recent(entry, now)`, regardless of overload status |
| Longitudinal archive | All Logging entries, without an age or overload filter |

A new track without a first position is shown as awaiting a report. An ended visit disappears because its track is deleted. Region counts reflect last accepted positions; a vehicle in overlapping areas contributes once to each area's count.

## Reactions

### Notation

`Sighting(s, p)` is the pure constructor for the immutable concrete sighting record. The following helpers are pure definitions:

```text
N(a) = number of v in Geofencing.Items
       for which contains(a, Geofencing.position(v))

newRegion(a, limit) =
  a is a valid, nonempty Area
  and limit is a nonnegative integer
  and not monitored(a)
  and no f in Geofencing.Fences has Geofencing.area(f) = a

[P] = 1 when predicate P holds, and 0 otherwise
```

`N(a)` is defined for any area, even before its fence or monitoring record exists. `newRegion` checks area equality, not spatial intersection.

### Visits and positions

```text
reaction BeginVisit
when Requesting.initiateVisit(v)
where no t in LiveTracking.Tracks has entity v
then LiveTracking.start(v)

reaction AcceptPosition
when Requesting.updatePosition(v, p)
where
  t in LiveTracking.Tracks has entity v and active true
  and (LiveTracking.observedAt(t) is undefined
       or LiveTracking.observedAt(t) < now)
  and reportTime = now
then LiveTracking.update(v, p, reportTime)

reaction EndVisit
when Requesting.endVisit(v)
where t in LiveTracking.Tracks has entity v
then LiveTracking.delete(v, t)

reaction StartGeofencingVehicle
when LiveTracking.update(v, p, reportTime)
where v is absent from Geofencing.Items
then Geofencing.track(v, p)

reaction MoveGeofencingVehicle
when LiveTracking.update(v, p, reportTime)
where v is in Geofencing.Items
then Geofencing.update(v, p)

reaction RemoveGeofencingVehicle
when LiveTracking.delete(v, t)
where v is in Geofencing.Items
then Geofencing.untrack(v)
```

A repeated initiation has no effect. A track awaiting its first position is absent from Geofencing. End visits delete tracks rather than freezing their last positions, so ended visits do not remain in region counts and the vehicle can later begin a fresh visit.

`reportTime` is captured at the position request. LiveTracking's strict timestamp rule is preserved: a request stamped no later than the previous accepted observation is ignored. Time advancing while the update waits does not invalidate its captured timestamp; another request cannot alter that vehicle's track during the cascade.

### Recording sightings

```text
reaction ArchiveSighting
when Requesting.shareSighting(v, p, s)
where some t in LiveTracking.Tracks has entity v and active true
then Logging.log(Sighting(s, p))
```

Every accepted sighting is logged, including those in full regions. Logging assigns `loggedAt` when its action executes. The visitor view determines whether the resulting entry is currently visible. There is no reaction to `Logging.log` and no notification behavior.

### Defining a monitored region

```text
reaction DefineRegionFence
when Requesting.limitRegion(a, limit)
where newRegion(a, limit)
then Geofencing.define(a)

reaction MonitorRegion
when Requesting.limitRegion(a, limit)
where newRegion(a, limit)
then Thresholding.start(a, limit, AT_LEAST)

reaction InitializeRegionCount
when Thresholding.start(a, limit, AT_LEAST)
where n = N(a)
then Thresholding.observe(a, n)
```

The first two rules use the same admission guard in the same request pre-state, so either both schedule or neither does. Either branch may finish first. `InitializeRegionCount` computes the count directly from Geofencing's tracked items, without requiring the new fence identity to be available. The area and limit are already inputs of `Thresholding.start`; no retained request context is needed.

Geofencing automatically includes existing tracked vehicles when a fence is defined. At settlement, its unique area is monitored with an initialized status.

### Maintaining counts

```text
reaction CountTrackedVehicle
when Geofencing.track(v, p)
where
  monitored(a)
  and contains(a, p)
  and n = N(a) + 1
then Thresholding.observe(a, n)

reaction CountMovedVehicle
when Geofencing.update(v, p)
where
  monitored(a)
  and wasInside = contains(a, Geofencing.position(v))
  and willBeInside = contains(a, p)
  and wasInside differs from willBeInside
  and n = N(a) - [wasInside] + [willBeInside]
then Thresholding.observe(a, n)

reaction CountUntrackedVehicle
when Geofencing.untrack(v)
where
  monitored(a)
  and contains(a, Geofencing.position(v))
  and n = N(a) - 1
then Thresholding.observe(a, n)
```

Each match for `a` schedules one observation. A vehicle entering, moving within, or leaving overlapping regions can therefore update several quantities. Each affected area is observed at most once in the cascade, in any order.

The formulas explicitly compute the triggering action's post-state count from its pre-state. Passing `N(a)` unchanged would be one vehicle behind on entry and exit. A position update that preserves membership in an area needs no observation for that area.

`AT_LEAST` makes `MET` mean full: suppression begins when the count reaches the limit, including equality. `NOT_MET` means the count is below the limit and the area is OK. A zero limit makes the area full even when empty.

No reaction is attached to `Thresholding.observe`. Its status changes affect the visitor view directly. The initial observation is effective even though Thresholding reports no crossing from `UNKNOWN`; the view does not depend on the `crossed` flag.

## Preservation and progress

The initial empty state satisfies the invariants. The following is an informal argument over complete interactions.

1. **Track uniqueness.** Only `BeginVisit` starts a track, and its guard requires absence of any track for that vehicle. Requests are serialized. End visits delete the track, so at most one track exists per vehicle.
2. **Positions and membership.** Each accepted position causes exactly one Geofencing track or update. Deleting a positioned track causes an untrack. The two concepts therefore agree on positions at settlement. Geofencing's membership definition applies independently to every fence, including overlapping fences and those created after vehicles were tracked.
3. **Regions and thresholds.** The two region-creation branches are admitted together and complete independently. Initial monitoring observes existing items. The count reactions supply correct post-action counts for every affected area. Since no later request changes positions or monitoring configuration during the cascade, these observations remain current regardless of their execution order.
4. **Visibility.** The view's age and status tests establish the visibility property by definition. At settlement, threshold statuses also agree with vehicle counts. Overlaps combine through the universal status test. Time passing changes view membership without scheduling any action, and every entry remains in the longitudinal log.
5. **Enabled consequent actions.** Time advancing cannot disable the remaining pending actions. Their guards depend on stable track or item membership, monitored-area existence, or the captured observation timestamp. Serialized requests prevent competing changes; parent actions establish the state required by their follow-up actions. There are no scheduled visibility mutations or expiration-dependent guards.
6. **Termination.** The reaction graph is acyclic. A request causes finitely many actions and each query has finitely many matches. If the scheduler continues selecting pending actions, the cascade finishes in finitely many steps. Arbitrary ordering does not create permanently disabled pending work in this composition.

Rendering during a cascade can reveal transient threshold statuses. The settled-state guarantee applies after all count observations complete. The view itself is always computed from its selected snapshot and evaluation time; it does not need a later reconciliation cascade.

## Bounded validation

A handwritten model of this design passed the settled invariants, the derived visibility check, and all consequent action preconditions across **2,690 tested requests and 5,136 scheduler states**. It explored every pending-action choice within each tested request, merging identical scheduler states.

Tests covered overlapping regions, opposite status changes, both fence/start branch orders, threshold initialization, exact and zero limits, suppressed entries becoming visible when all containing regions clear, time-only expiration, expiration while count observations are pending, duplicate log entries, repeated visits, independent track identities, and unchanged existing-region limits. Time advances between actions in the positive-delay tests; some tested action delays exceed the entire 24-hour visibility window. No cancellation of disabled work is used.

This is bounded validation, not a formal proof. Geometry is represented by finite sets of positions. Request histories include targeted cases and seeded random sequences; subsequent requests extend one representative settled outcome. Track uniqueness is checked over independently represented track identities. The actual visitor view reads threshold statuses; a separate checker compares its settled result with an age-and-capacity reference computed from vehicle positions and limits.

## References

- [Nature park requirements](https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7)
- [Concept decomposition and reaction guidance](https://61040.github.io/fa26/background/decomposing-into-concepts/)
