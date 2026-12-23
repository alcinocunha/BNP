# Geofencing

## Purpose

Help people determine which items are in each designated area based on the last reported position of each item.

## Operational principle

Draw a fence around a depot and start tracking two vans, one inside and one outside. The depot list shows only the first van. When the second van reports a position inside, the list shows both. Redraw the same fence to exclude the first van while keeping the second inside. The list now shows only the second van, even though neither van has sent another report.

## Types

```text
external Item
  An identity supplied to Geofencing for tracking.

internal Fence
  An identity for a designated area that persists when the area changes.

Membership is INSIDE or OUTSIDE or UNKNOWN
  Used only by the optional classification query.
```

### Geographic values

`Position` and `Area` are domain value types used here as an extension to Simple State Form. A position is a geographic point. An area is a geographic footprint with a defined interior and boundary, such as a polygon. Both use the same spatial reference. The predicate `contains(a, p)` holds exactly when point `p` is in the interior of area `a` or on its boundary.

## State

```text
a set of Fences with
  an area Area

a set of Items with
  a position Position
```

Both sets start empty. `Items` consists of the items currently being tracked. Each position is the last one accepted in action order.

For each existing fence `f`, its members are given by

```text
within(f) = { i in Items | contains(area(f), position(i)) }
```

This definition applies independently to every fence. An item can belong to several overlapping fences. Defining or reshaping a fence immediately accounts for all tracked items.

## Actions

```text
define(a: Area): returns (f: Fence)
  then create a fresh fence f in Fences with area a and return f

reshape(f: Fence, a: Area)
  where f is in Fences
  then set the area of f to a

removeFence(f: Fence)
  where f is in Fences
  then remove f and its area association from Fences

track(i: Item, p: Position)
  where i is absent from Items
  then add i to Items with position p

update(i: Item, p: Position)
  where i is in Items
  then set the position of i to p

untrack(i: Item)
  where i is in Items
  then remove i and its position association from Items
```

## Query

```text
_itemsWithin(f: Fence): many (item: Item)
  Return one row for each item in within(f), in any order.
  Return no rows if f is absent from Fences.
```

## Optional query for an individual item

Include this query when callers need to distinguish an item known to be outside from one whose position is unknown.

```text
_classify(i: Item, f: Fence): optional (membership: Membership)
  If f is absent from Fences, return no row.
  Otherwise return one row with
    UNKNOWN if i is absent from Items
    INSIDE  if i is in within(f)
    OUTSIDE otherwise
```

## Design notes

- **Stopping tracking.** Once tracking stops, an ordinary update is disabled until tracking starts again. If every report should start or resume tracking, replace `track` and `update` with a single `recordPosition` action that adds the item if necessary and sets its position.
- **Meaning of membership.** A position remains in effect until replaced or removed. A change in the list can result from a fence edit or a tracking decision. The list alone cannot establish that an item physically crossed a boundary.
- **Fence identity.** Two fences can cover the same area. Reshaping or removing one leaves the other unchanged.

## Behavioral checks

| Scenario | Expected result |
| --- | --- |
| Track an item before defining a fence around it. | The first query for that fence includes the item. |
| Track an item on the shared boundary of two adjacent fences. | Both lists include it. |
| Update that item to a point inside only the second fence. | Only the second list includes it. |
| Stop tracking the item, then attempt an ordinary update. | The update is disabled. Neither list includes the item. |
| Query an existing empty fence and a removed fence. | Both lists have zero rows. The optional classification query returns a status only for the existing fence. |
