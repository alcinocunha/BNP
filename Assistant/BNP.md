# BNP

## Types

```
concrete Region
    A polygon defined by a sequence of Positions, with function inside(region,position) returning true if position is inside region.

concrete Vehicle
    A private vehicle used to visit the park

concrete Species
    A species living in the park

concrete Sighting
    A record with a Species and a Position
```

## Concepts

```
instantiate Requesting

instantiate LiveTracking with
    Entity is Vehicle

instantiate Thresholding with
    Quantity is Region

instantiate Beaconing as VisitorMap with
    Subject is Species

instantiate Logging with
    Event is Sighting
```

## Invariants

* Each vehicle has at most one track
* Monitored regions do not overlap: for any two distinct regions r and q in Thresholding.Monitored, there is no Position p such that both inside(r, p) and inside(q, p). Thus every position belongs to at most one monitored region, including boundary positions.
* The amount of vehicles in each monitored region is the number of tracks in LiveTracking whose last position is inside that region
* For each species, position, and expiration, a beacon with those values is displayed in VisitorMap iff expiration > now, Logging contains a sighting with that species and position and loggedAt = expiration - 24h, and either the position is outside every monitored region or its unique containing monitored region has status OK.

## Reactions

These reactions implement sharing sightings, the control centre, and overload prevention. They follow the [reaction guidance](https://61040.github.io/fa26/background/decomposing-into-concepts/): concepts change only through their own actions, and reactions coordinate those actions. No notification concept is needed.

### Interpretation and execution

* Only `Requesting` actions initiate user interactions. All other ordinary actions are accessible only through these reactions. `VisitorMap.expire` remains the autonomous system action already declared by Beaconing.
* Each reaction has one triggering action and one consequent action. Evaluate its entire `where` clause in the triggering action's pre-state, capture the resulting bindings, and execute the consequent after the trigger. An output such as `changed` comes from the triggering action's result; it is not a post-state query.
* For a given trigger, fire once for each distinct binding selected by its `where` clause. In particular, counting fires once per track, withdrawal once per beacon, and restoration once per distinct sighting tuple, even if multiple log entries describe that tuple.
* Complete the whole interaction before accepting another request or displaying its results, as guaranteed by the runtime. Within an interaction, any pending consequent may execute next: descendants need not finish before sibling consequents. Treat the interaction as one transaction, with a fixed `now`; time advances and autonomous expirations are handled between these interactions. The global invariants hold at completed, observable states. Separate concept actions necessarily have intermediate states in which their counts and map contents have not yet been synchronized.
* A track represents an active vehicle visit. A newly created track has no position and contributes to no region until its first position update. A positioned vehicle contributes to at most one monitored region. Moving between two monitored regions schedules one exit and one entry, affecting disjoint sets of beacon positions.
* The PDF says sharing stops when the limit is **reached**, whereas Thresholding uses `amount > threshold`. Interpret the UI's `limit` as a positive integer vehicle count and pass `limit - 1` to Thresholding. Thus `ABOVE` means `amount >= limit`, and `OK` means `amount < limit`. `Threshold` in Requesting is taken to be a numeric limit. A zero limit cannot be represented with the supplied non-negative thresholds.
* Display only beacons whose expiration is greater than `now`, including at the exact expiration instant; the declared `expire` action can then remove expired records. Logging retains expired sightings for management. Also assume `Beaconing.drop` stores its supplied `position`, which its written effect currently omits.

### Notation

The following are read-only abbreviations used in `where` clauses, not additional state or actions. Field names follow the supplied concept definitions.

```text
tracks(vehicle) =
    { t in LiveTracking.Tracks | t.entity = vehicle }

inRegion(track, region) =
    track.last exists and inside(region, track.last)

safe(position) =
    position is outside every region in Thresholding.Monitored,
    or its unique containing monitored region has status OK

recentSightings =
    { (e.event.species, e.event.position, e.loggedAt + 24h)
      | e in Logging.Entries and e.loggedAt + 24h > now }

shown(species, position, expiration) =
    some b in VisitorMap.Beacons has subject = species,
        position = position, and expiration = expiration
```

`recentSightings` is a set of distinct `(species, position, expiration)` tuples. In `shown`, the fields on the left belong to the beacon, and the values on the right are the arguments. Absence of a last position makes `inRegion` false; `safe` is true outside all monitored regions.

### Visits and live positions

```reactions
reaction initiateVisit
when Requesting.initiateVisit(vehicle)
where
    tracks(vehicle) is empty
then LiveTracking.create(vehicle)

reaction endVisit
when Requesting.endVisit(vehicle)
where
    track is in tracks(vehicle)
then LiveTracking.delete(track)

reaction updatePosition
when Requesting.updatePosition(vehicle, position)
where
    tracks(vehicle) is not empty
then LiveTracking.update(vehicle, position)
```

Repeated initiation requests do not create duplicate tracks. Ending an absent visit or updating its position has no effect. The control centre reads the current tracks directly to show each vehicle's last known position and update time; no extra concept action is needed for that view.

### Recording and sharing sightings

```reactions
reaction recordSighting
when Requesting.shareSighting(vehicle, position, species)
where
    tracks(vehicle) is not empty
then Logging.log(Sighting(species, position))

reaction displayNewSighting
when Logging.log(sighting) : returns (entry)
where
    species = sighting.species
    position = sighting.position
    expiration = now + 24h
    safe(position)
    not shown(species, position, expiration)
then VisitorMap.drop(species, position, expiration)
```

Every accepted sighting is logged, including sightings in overloaded regions. The second rule uses the supplied sighting value and the logging action's time; it does not query the newly created entry in the pre-state. Logging sets that entry's `loggedAt` to the same `now`.

The control centre reads Logging independently of VisitorMap. It can show sightings in overloaded regions and retain the complete history for population monitoring. The visitor view reads only the unexpired VisitorMap beacons. Withdrawing or expiring a beacon never deletes a log entry.

### Monitoring regions and maintaining counts

```reactions
reaction limitNewRegion
when Requesting.limitRegion(region, limit)
where
    region is not in Thresholding.Monitored
    limit is an integer and limit >= 1
    for every q in Thresholding.Monitored, there is no Position p
        with inside(region, p) and inside(q, p)
then Thresholding.start(region, limit - 1)

reaction countVehiclesAlreadyInside
when Thresholding.start(region, threshold)
where
    track is in LiveTracking.Tracks
    inRegion(track, region)
then Thresholding.increase(region)

reaction countEntry
when LiveTracking.update(vehicle, position)
where
    track is in tracks(vehicle)
    region is in Thresholding.Monitored
    not inRegion(track, region)
    inside(region, position)
then Thresholding.increase(region)

reaction countExit
when LiveTracking.update(vehicle, position)
where
    track is in tracks(vehicle)
    region is in Thresholding.Monitored
    inRegion(track, region)
    not inside(region, position)
then Thresholding.decrease(region)

reaction countEndedVisit
when LiveTracking.delete(track)
where
    track is in LiveTracking.Tracks
    region is in Thresholding.Monitored
    inRegion(track, region)
then Thresholding.decrease(region)
```

The entry and exit rules compare the pre-state's last position with the new action argument. The first update counts an entry into its containing monitored region, if any; updates within a region do not change its count. Moving between regions updates both counters. The deletion rule can still read the track's last position because its guard is evaluated before deletion.

Monitoring starts at zero, so `countVehiclesAlreadyInside` fires once for every existing track inside the new region. It deliberately does not test that the region is already monitored in the pre-state of `start`. Its consequent runs after `start`, when `increase` is enabled. This initializes the correct count even if management defines a region around vehicles already present. The control centre reads each monitored region's amount and status directly.

The `limitNewRegion` guard rejects a region sharing any inside position with an existing monitored region. Touching boundaries are allowed only when `inside` does not assign a boundary position to both regions. Since requests finish one at a time and monitoring starts only through this reaction, the guard preserves the non-overlap invariant.

With the supplied action signatures, `limitRegion` defines a previously unmonitored region. Repeating it for an existing region has no effect: Thresholding has no action to change a threshold. There is also no UI request to remove monitoring, so `Thresholding.stop` is unreachable in this composition. Supporting revised limits or removing regions would require extending the supplied interface/actions and adding corresponding map reactions.

### Hiding and restoring sightings without ordering constraints

React directly to the status changes reported by Thresholding. With disjoint monitored regions, only one region can affect a given beacon position; no completion guard or calculation of future counts is needed.

```reactions
reaction hideOverloadedRegion
when Thresholding.increase(region) : returns (changed)
where
    changed = True
    beacon is in VisitorMap.Beacons
    beacon.expiration > now
    inside(region, beacon.position)
then VisitorMap.withdraw(beacon)

reaction restoreRecoveredRegion
when Thresholding.decrease(region) : returns (changed)
where
    changed = True
    (species, position, expiration) is in recentSightings
    inside(region, position)
    not shown(species, position, expiration)
then VisitorMap.drop(species, position, expiration)
```

For `increase`, `changed = True` identifies an `OK` to `ABOVE` transition, so withdraw the region's unexpired beacons. This includes beacons that predate monitoring: when counting vehicles already inside a new region crosses its threshold, the same reaction applies. Further increases do not report another status change.

For `decrease`, `changed = True` identifies an `ABOVE` to `OK` transition, so restore all unexpired logged sightings in that region, including sightings logged while hidden. The pre-state still labels this region `ABOVE`; the action result establishes its recovery. No other region needs checking because no position belongs to two monitored regions. Original expiration times are preserved.

Within one request, movement changes any given region's count at most once, visit ending only decreases counts, and starting monitoring only increases its new region's count. A region therefore cannot both hide and restore the same beacon during one interaction. A move from one region to another may trigger both kinds of reaction, but their beacon positions are disjoint. Pending counter and map actions can execute in any order without duplicate withdrawals or competing drops and withdrawals.

If a movement affects no monitored membership, or a visit ends without contributing to any region, there is no eligibility change. Starting monitoring around zero vehicles produces an `OK` region and requires no map change. No reaction to `VisitorMap.expire` recreates a beacon.

### Invariant check

* **One track per vehicle:** creation is reachable only through `initiateVisit`, whose guard requires no existing track, and interactions are serialized.
* **No overlapping monitored regions:** `limitNewRegion` checks every existing monitored region before starting a new one. No other reachable action introduces a monitored region or changes its geometry.
* **Exact regional amounts:** starting monitoring counts all existing positioned tracks. Each subsequent movement increments precisely the regions entered and decrements precisely those left. Ending a visit decrements every region containing its last position. Positionless tracks contribute nothing.
* **Visitor map matches eligible logs:** logging produces a beacon when safe. Thresholding reports an overload or recovery, and the corresponding reaction withdraws or restores exactly that region's sightings. Outside all monitored regions, sightings stay visible for their normal lifetime. Expiration removes visibility at `loggedAt + 24h`, while the history remains available to management.
* **Consequent order does not matter within an interaction:** counters reach the same amounts in any order. There is at most one relevant status transition per region, and reactions for distinct regions affect disjoint beacon positions. Selected map actions therefore remain enabled and reach the same visitor map in any order, under the request serialization and time assumptions above.

These checks apply after each complete interaction. They implement information suppression to discourage further crowding; the supplied concepts do not prohibit a vehicle from physically entering an overloaded region.
