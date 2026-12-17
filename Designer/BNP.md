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

* Each vehicle has at most one track.
* The amount of vehicles in each monitored region is the number of tracks whose last position is inside that region.
* For each species, position, and expiration, a beacon with those values is displayed iff there exists a sighting with that species and position and loggedAt = expiration - 24h, and either the position is outside every monitored region or its  monitored regions are still under the limit.

## Reactions
