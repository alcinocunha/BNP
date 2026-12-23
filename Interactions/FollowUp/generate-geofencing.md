# Geofencing · Specification

[Original conversation](https://chatgpt.com/share/e/6b2ba4b3-47f8-832a-936e-f173403b854a) · [Interaction index](../README.md)

## User

I'm designing a app with the Concept Design methodology first proposed by Daniel Jackson's in his book "The essence of software". I want you to specify a reusable concept Geofencing whose purpose is to "Recognize which items lie within designated geographic areas." For more information about how to specify a concept check https://61040.github.io/fa26/background/defining-concepts/, https://61040.github.io/fa26/background/specifying-concepts/, https://61040.github.io/fa26/background/specifying-concept-state/ and https://61040.github.io/fa26/background/flaws-in-concept-definitions/. Return a markdown with the purpose, operational principle, types (including external types), state, and actions, each in a separate section. Use code blocks for the types, state, and action specifications.

## Assistant

The proposed specification uses the supplied concept structure and Simple State Form notation. [6.1040 Software Design +1](https://61040.github.io/fa26/background/specifying-concepts/)

### Geofencing

#### Purpose

Recognize which items lie within designated geographic areas.

#### Operational principle

After an area is designated as a fence and positions are supplied for two items, one inside the area and one outside, querying the fence returns only the inside item. If a new position is supplied for the second item inside the area, querying the fence then returns both items. Subsequent position updates or changes to the fence’s area are reflected in subsequent queries.

#### Types

```text
external Item
  An opaque identity for an item whose geographic membership is evaluated.
  Items are supplied to this concept rather than created by it.

internal Fence
  An identity created by this concept for a designated geographic area.

value Position
  A point on Earth's surface, using a fixed, shared spatial reference.
  Each item is evaluated as a point.

value Region
  A nonempty, closed geographic set of Positions in that spatial reference.
  Regions are values: equal geographic sets are equal Regions.

Membership is INSIDE or OUTSIDE or UNKNOWN

contains(region: Region, position: Position): Flag
  A pure value predicate: true exactly when position belongs to region.
  Points on the region's boundary are included.
```

#### State

```text
a set of Fences with
  a region Region

a set of Items with
  a position Position

Rule: Both sets are initially empty.

Rule: region(fence) and position(item) denote the relations declared above,
      maintained within this concept.

Rule: An item in Items has exactly one recorded position: the most recently
      supplied position in action order. It remains recorded until replaced
      or forgotten. An item absent from Items has unknown membership.

Rule: For each fence in Fences, within(fence) denotes the derived set
      {item in Items | contains(region(fence), position(item))}.
      This is a definition, not an additional stored relation.

Rule: Fences may overlap, and an item may belong to within(fence) for
      any number of fences.
```

#### Actions

```text
Conventions:
  Each action is atomic. State not explicitly changed remains unchanged.
  An action is enabled only when its preconditions hold.
  Query actions return results without changing state.

designate(region: Region): returns (fence: Fence)
  requires: true
  effect:
    Create a fresh fence, add it to Fences, and associate it with region.
  returns: fence

reshape(fence: Fence, region: Region)
  requires: fence is in Fences
  effect:
    Replace region(fence) with region.
    Subsequent queries use the replacement region for all recorded items.

removeFence(fence: Fence)
  requires: fence is in Fences
  effect:
    Remove fence and its region association from Fences.

recordPosition(item: Item, position: Position)
  requires: true
  effect:
    Include item in Items and associate it with position,
    replacing any previous position association for that item.

forgetPosition(item: Item)
  requires: item is in Items
  effect:
    Remove item and its position association from Items.
    Its membership is subsequently UNKNOWN until another position is supplied.

classify(item: Item, fence: Fence): returns (membership: Membership)
  requires: fence is in Fences
  returns:
    UNKNOWN, if item is absent from Items;
    INSIDE, if item is in within(fence);
    OUTSIDE, otherwise.

itemsWithin(fence: Fence): returns (items: set of Item)
  requires: fence is in Fences
  returns:
    items = within(fence).
    Items with unknown positions are excluded.
```

geofencing.md
