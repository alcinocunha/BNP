# Geofencing

## Purpose

Recognize which items lie within designated geographic areas.

## Principle

If a region is defined by a polygon, and an item starts being tracked it will be reported as contained in that region if its position is inside the region's polygon. Subsequent updates to 
the position will also update the contained items in every region accordingly.

## Types

```types
external Item
  The items being tracked.

internal Region
  The regions being monitored.
```

## State

```state
a set of Regions with
  a polygon seq of Positions
  a contains set of Items

a set of tracked Items with
  a Position

Rule: the contains of each region is the set of items whose position is inside its polygon
```

## Actions

```actions
define (boundary : seq Position) : returns (region : Region)
  where
    boundary is a sequence of positions that defines a polygon
  then
    create a new region with the polygon equal to the given boundary
    and contains equal to all items i such that inside(boundary, i.position) 
    return region

track (item: Item, position: Position) : returns ()
  where
    item is not in tracked
  then
    add item to tracked with the given position
    add item to the contains of every region where inside(region.polygon, position)

update (item: Item, position: Position) : returns ()
  where
    item is in tracked
  then
    update the item position to the given position
    add item to the contains of every region where inside(region.polygon, position)
    remove item from the contains of every region where not inside(region.polygon, position)

untrack(item: Item) : returns ()
  when
    item is in tracked
  then
    remove item from the contains of every region
    remove item from tracked
```
