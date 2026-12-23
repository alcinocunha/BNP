# Geofencing · Comparison and revision

[Original conversation](https://chatgpt.com/share/e/6b2ba4bb-741c-832c-9f58-346615e8ab5a) · [Interaction index](../README.md)

> [Manual specification (A)](../../Designer/Geofencing.md) · [Generated specification (B)](../../Assistant/Geofencing.md) · [Combined specification](../../Combined/Geofencing.md)

## User

I'm designing an app using Daniel Jackson's Concept Design theory, introduced in his book "The Essence of Software". How would you rate the following two alternative specifications of a Geofencing concept? Give clear reasons why you prefer one to the other, and if none is ideal how would you combine or improve them. For more information about Concept Design see <https://61040.github.io/fa26/resources/>.

A)

**# Geofencing**

**## Purpose**

Recognize which items lie within designated geographic areas.

**## Principle**

If a region is defined by a polygon, and an item starts being tracked it will be reported as contained in that region if its position is inside the region's polygon. Subsequent updates to
the position will also update the contained items in every region accordingly.

**## Types**

```types
external Item
  The items being tracked.

internal Region
  The regions being monitored.
```

**## State**

```state
a set of Regions with
  a polygon seq of Positions
  a contains set of Items

a set of tracked Items with
  a Position

Rule: the contains of each region is the set of items whose position is inside its polygon
```

**## Actions**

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

B)

**# Geofencing**

**## Purpose**

Recognize which items lie within designated geographic areas.

**## Operational principle**

After an area is designated as a fence and positions are supplied for two items, one inside the area and one outside, querying the fence returns only the inside item. If a new position is supplied for the second item inside the area, querying the fence then returns both items. Subsequent position updates or changes to the fence's area are reflected in subsequent queries.

**## Types**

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

**## State**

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

**## Actions**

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

Specification conventions follow the supplied guidance on `[defining concepts]\([https://61040.github.io/fa26/background/defining-concepts/](https://61040.github.io/fa26/background/defining-concepts/)), [specifying concepts]\([https://61040.github.io/fa26/background/specifying-concepts/](https://61040.github.io/fa26/background/specifying-concepts/)), [Simple State Form]\([https://61040.github.io/fa26/background/specifying-concept-state/](https://61040.github.io/fa26/background/specifying-concept-state/)), and [avoiding flaws in concept definitions]\([https://61040.github.io/fa26/background/flaws-in-concept-definitions/](https://61040.github.io/fa26/background/flaws-in-concept-definitions/)).`

## Assistant

**I would rate A 7/10 and B 8.5/10.** I would use B as the foundation, while borrowing A’s simplicity and, depending on the intended behavior of your app, its explicit tracking lifecycle.

B is stronger primarily because it makes a better distinction between what the concept needs to remember and what it can deduce from that information. However, B also introduces some unnecessary complexity and departs from the specification conventions in the supplied guidance.

#### 1. Comparative assessment

I'm applying the criteria in the MIT 6.1040 materials, particularly purpose, independence, precision and avoidance of unnecessary complexity. The numerical ratings are my own assessment. [6.1040 Software Design](https://61040.github.io/fa26/rubrics/concept-design/)

| Criterion | A | B | Preferred |
| --- | --- | --- | --- |
| Name and purpose | 8 | 8 | Tie |
| Operational principle | 7 | 9 | B |
| Concept independence | 9 | 9 | Tie |
| Types and abstraction | 6 | 9 | B |
| State minimality | 5 | 10 | B |
| Action design | 7 | 8 | B |
| Precision and completeness | 6 | 9 | B |
| Simplicity and readability | 9 | 7 | A |
| **Overall** | **7** | **8.5** | **B** |

#### 2. Where B is better

##### 2.1. State minimality — the most important difference

A declares three pieces of information.

- The polygon associated with each region.
- The position associated with each tracked item.
- The items contained in each region.

The third is completely determined by the first two.

This introduces redundant state and consequently requires every relevant action to maintain an additional invariant. Notice how much of A's action specifications consists of maintaining `contains`.

B eliminates this redundancy by defining membership as a derived relation.

```math
within(f)=\{i\in Items\mid contains(region(f),position(i))\}
```

This is an excellent application of Jackson's approach. The course guidance explicitly identifies redundant state components and the resulting obligation to maintain invariants as a design flaw. [6.1040 Software Design](https://61040.github.io/fa26/background/flaws-in-concept-definitions/)

The practical difference becomes especially apparent when adding a `reshape` action.

**In A**, reshaping a region requires specifying how its contained items are recalculated.

**In B**, reshaping a fence simply replaces its region. Everything else follows from the definition of membership.

An implementation could still maintain a spatial index or cache membership for performance. That decision belongs to the implementation.

##### 2.2. Distinguishing individuals from values

B makes a particularly good distinction between `Fence` and `Region`.

| Type | Nature | Meaning |
| --- | --- | --- |
| `Item` | External individual | Something being tracked |
| `Fence` | Internal individual | A particular designated geographic area |
| `Region` | Value | The geographic extent of a fence |
| `Position` | Value | A geographic point |

Consider two fences covering exactly the same geographic area. They may have distinct identities and subsequently be modified or removed independently.

Similarly, a fence can change its geographic extent while retaining its identity.

This follows the distinction between individuals and values explained in the guidance on defining concepts. [6.1040 Software Design](https://61040.github.io/fa26/background/defining-concepts/)

A's model is perfectly defensible, since its `Region` is also an individual. However, B communicates the distinction more clearly.

B also avoids unnecessarily committing the concept to polygonal geometry. Unless drawing polygons is essential to your application's behavior, I would allow the geometry to remain abstract.

##### 2.3. Operational principle

A's principle is understandable, but reads somewhat like a description of its state invariant.

B tells a more convincing story. It establishes a situation, demonstrates an observable result, changes the situation and demonstrates the new result.

This is closer to Jackson's notion of an archetypal scenario that explains how the concept achieves its purpose. [6.1040 Software Design](https://61040.github.io/fa26/background/specifying-concepts/)

I would make B's principle even more concrete, as shown below.

##### 2.4. Semantic precision

B resolves several questions that A leaves open.

| Question | A | B |
| --- | --- | --- |
| Is a point on the boundary inside? | Unspecified | Yes |
| Can fences overlap? | Implicitly | Explicitly |
| What happens when an item has no known position? | Implicitly excluded | Explicitly unknown |
| Can an existing fence change shape? | Unspecified | Yes |
| Can a fence be removed? | Unspecified | Yes |
| Which position is authoritative? | Implied | Last supplied in action order |

B provides a more reliable foundation for implementation and testing.

#### 3. Where A is better

##### 3.1. Tracking has an explicit lifecycle

This is a behavioral difference between the specifications that deserves more attention than it might initially receive.

A provides three actions.

```text
track(item, position)
update(item, position)
untrack(item)
```

B provides two.

```text
recordPosition(item, position)
forgetPosition(item)
```

Consider the following scenario.

| Event | A | B |
| --- | --- | --- |
| Start tracking an item | Tracked | Recorded |
| Receive a new position | Updated | Updated |
| Stop tracking the item | Untracked | Forgotten |
| Receive a delayed position update | Update disabled | Recorded again |

In B, an incoming position implicitly starts or resumes tracking.

In A, starting tracking is a distinct decision.

**I prefer A's approach if tracking is something that can be deliberately enabled and disabled.** It captures a meaningful distinction in the behavior of the concept.

If every position report should automatically make an item eligible for geographic classification, B's simpler approach is preferable.

This is a genuine design decision. Neither alternative is universally superior.

##### 3.2. Simplicity

A is considerably easier to read.

B contains several statements that repeat information already expressed by the notation or established conventions.

For example, B specifies:

- That unchanged state remains unchanged.
- That an action is enabled when its preconditions hold.
- That each recorded item has exactly one position.
- That relations declared within the concept are maintained within that concept.
- That actions without restrictions have a precondition of `true`.

Most of this can be removed. The specification conventions already provide an implicit frame condition, and the multiplicity of a scalar state relation expresses the single-position constraint. [6.1040 Software Design +1](https://61040.github.io/fa26/background/specifying-concepts/)

Precision is valuable, but repetition can make the essential design harder to see.

#### 4. Where both could improve

##### 4.1. Sharpen the purpose

Both specifications use the same purpose.

> Recognize which items lie within designated geographic areas.

This is reasonable, although it could apply equally well to a stateless geographic containment function.

What distinguishes this concept is its ability to maintain an understanding of membership as positions and designated areas change over time.

I would use:

> **Help people determine which items are in each designated area based on the last reported position of each item.**

This also avoids promising knowledge of an item's actual physical location when the concept only knows its last reported position.

##### 4.2. Correct the treatment of queries

This is an area where B deviates from the supplied course conventions.

In Concept Design, the state is observable at the design level. Consequently, **A's omission of explicit queries is not inherently a flaw**.

The current course guidance recommends that explicitly defined queries:

- Begin with an underscore.
- Have no preconditions.
- Specify their result multiplicity.
- Explain what happens when an input refers to an unknown individual. [6.1040 Software Design +1](https://61040.github.io/fa26/background/specifying-concepts/)

B's `classify` and `itemsWithin` both have preconditions and are presented as ordinary actions.

I would instead write:

```text
_itemsWithin(fence: Fence): many (item: Item)
  Return one item for each member of within(fence),
  in unspecified order.
  Return no rows if the fence does not exist.
```

And, if individual classification is required:

```text
_classify(item: Item, fence: Fence): optional (membership: Membership)
  Return no result if the fence does not exist.
  Otherwise return
    UNKNOWN if the item is not tracked
    INSIDE  if the item belongs to within(fence)
    OUTSIDE otherwise
```

This also distinguishes an unknown fence from an unknown item.

##### 4.3. Clarify the use of Simple State Form

B's `Position` and `Region` value types are conceptually appropriate. However, they are extensions to the documented SSF notation, whose standard primitive types are `Number`, `String`, `Flag`, `Date` and `DateTime`. A also uses an undeclared `Position` type. [6.1040 Software Design](https://61040.github.io/fa26/background/specifying-concept-state/)

I would retain geographic value types and explicitly document them as domain-specific extensions. Decomposing every position into latitude and longitude would add little conceptual value here.

#### 5. My proposed specification C

I would combine the alternatives as follows.

### Geofencing

##### Purpose

Help people determine which items are in each designated area based on the last reported position of each item.

##### Operational principle

Draw a fence around a depot and start tracking two vans, one inside and one outside. The depot list shows only the first van. When the second van reports a position inside, the list shows both. Redraw the same fence to exclude the first van while keeping the second inside. The list now shows only the second van, even though neither van has sent another report.

##### Types

```text
external Item
  An individual whose position is tracked.

internal Fence
  A designated geographic area with a persistent identity.

value Position
  A geographic point.

value Area
  A geographic area in the same spatial reference as Position.

contains(area: Area, position: Position): Flag
  True when the position lies inside the area or on its boundary.
```

##### State

```text
a set of Fences with
  an area Area

a set of Items with
  a position Position

Rule: Both sets are initially empty.

Rule: Items is the set of currently tracked items.
```

For each existing fence, define the derived relation:

```text
within(f) = { i in Items | contains(area(f), position(i)) }
```

Fences may overlap. An item can therefore belong to several fences simultaneously.

##### Actions

```text
define(area: Area): returns (fence: Fence)
  then
    create a new fence with the given area
    return fence

reshape(fence: Fence, area: Area)
  where
    fence is in Fences
  then
    set the area of fence to the given area

removeFence(fence: Fence)
  where
    fence is in Fences
  then
    remove fence and its area association

track(item: Item, position: Position)
  where
    item is not in Items
  then
    add item to Items with the given position

update(item: Item, position: Position)
  where
    item is in Items
  then
    set the position of item to the given position

untrack(item: Item)
  where
    item is in Items
  then
    remove item and its position association
```

##### Queries

```text
_itemsWithin(fence: Fence): many (item: Item)
  Return one row for each item in within(fence),
  in unspecified order.
  Return no rows if fence is absent from Fences.
```

I would include `_classify` as an additional query only if the application needs to distinguish unknown membership from known absence.

I've also prepared this version as a reusable Markdown specification, including design notes, the optional classification query and behavioral checks.

#### 6. One deeper design question

There is a potentially important distinction between two purposes that the name *Geofencing* might suggest.

| Geographic membership | Geographic crossing detection |
| --- | --- |
| Which items are inside this area? | Which items have entered or left this area? |
| Concerned with current state | Concerned with transitions |
| Membership can be derived from current positions | Requires reasoning about previous and subsequent membership |
| Reshaping a fence changes membership | Reshaping raises questions about what constitutes an entry or exit |

Both A and B address the first purpose successfully.

Neither explicitly addresses the second. For example, if a fence is enlarged to encompass a stationary item, has the item *entered* the fence?

If your app requires entry and exit events, that question becomes fundamental. I would resolve it before adding event generation or notification behavior. Notifications themselves would be a good candidate for a separate concept connected through synchronizations.

**My overall recommendation** is to adopt B's conceptual model, A's economy of expression and A's explicit tracking lifecycle if stopping tracking is meaningful in your application. The most valuable improvement is eliminating redundant membership state. That single decision makes the concept simpler, more extensible and easier to reason about.

---

**File shown in the chat** · `Geofencing(1).md` · [Combined specification](../../Combined/Geofencing.md)
