# Astra · Run 2 · Step 8 · Sufficient

GPT-6.3 Astra · [Original conversation](https://chatgpt.com/share/e/6b2ad2b6-074c-832f-9d4d-12c270aad678) · [Interaction index](../README.md)

## User

I would like to design a app for a nature park (see requirements at <https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7>) using Daniel Jackson's Concept Design theory, as introduced by his book "The Essence of Software". More specifically, I want to focus on the sharing spottings (minus notifications), park management and control center, and visitor overloading prevention functionalities (assume visitor is a vehicle). For the moment I would like to identify which concepts to use. More information about the process of identifying concepts be found at <https://61040.github.io/fa26/background/what-a-concept-is/> <https://61040.github.io/fa26/background/identifying-concepts/>. I am already thinking of using a **SmartCollection[Item]** concept whose purpose is to "Allow users to maintain an up-to-date collection of items satisfying specified criteria, preventing collections from becoming outdated or requiring continuous manual maintenance.", a <strong>LocationLogging[Subject]</strong>concept whose purpose is to "Allow users to keep a historical record of where and when subjects were observed, preventing information about previous observations from being lost as new observations are made.",  a <strong>OccupancyMonitoring[Occupant]</strong>concept whose purpose is to "Allow users to monitor the current occupancy of designated geographical areas against specified capacity limits, preventing overcrowding from going unnoticed.",  a **LiveLocationTracking[Subject]** whose purpose is to "Allow users to continuously follow the current geographical location of subjects, preventing decisions from being based on outdated location information or requiring repeated manual location updates.",  a **SelectiveSharing[Item, Audience]** concept whose purpose is to "Allow users to selectively make items available to particular audiences and subsequently withdraw that availability, preventing unintended disclosure of information or the need to delete items to restrict access.",  a <strong>Geofencing[Item]</strong>concept whose purpose is to "Allow users to define geographical boundaries and automatically determine which items are located within them, preventing the need for repeated manual verification of geographical membership as item locations or boundaries change.", and a <strong>MapLayering[Feature]</strong>concept whose purpose is to "Allow users to selectively visualize and compare multiple sets of geographically referenced information on a common map, preventing information overload and the need to mentally correlate information presented on separate maps.". If these concepts are not enough, suggest one more reusable concept that you think would be really useful to implement the desired functionalities, identifying its name, parameters, purpose, operational principle, and uses of that concept in other apps.

## Assistant

I think your **seven concepts are sufficient to cover the explicitly stated requirements**, provided that they are composed through appropriate synchronizations. However, there is an eighth reusable concept that I would seriously consider, particularly for visitor overload prevention.

#### 1. Assessing your existing concepts

Following Jackson’s approach, each concept should embody an independently understandable behavior, have its own purpose and be reusable outside the application in which it was identified. Application-specific behavior can emerge from coordinating several concepts. [6.1040 Software Design +1](https://61040.github.io/fa26/background/what-a-concept-is/)

Based on the [Nature Park Wildlife App requirements](https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7), I would map your concepts as follows.

| Concept instantiation | Responsibility in the nature park app |
| --- | --- |
| `LocationLogging[AnimalType]` | Record animal sightings with their geographical location and timestamp, preserving longitudinal data. |
| `SmartCollection[Sighting]` | Maintain a dynamically updated collection of sightings from the last 24 hours. |
| `LiveLocationTracking[Vehicle]` | Maintain the current geographical position of each vehicle. |
| `Geofencing[Vehicle]` | Determine which vehicles are inside each management-defined region. |
| `Geofencing[Sighting]` | Determine which sightings belong to each management-defined region. |
| `OccupancyMonitoring[Vehicle]` | Maintain the current number of distinct vehicles in each region and determine whether its capacity has been reached. |
| `SelectiveSharing[Sighting, Audience]` | Control the availability of sightings to visitors and park management. |
| `MapLayering[Feature]` | Display sightings, vehicle positions, geographical regions and occupancy information on the same map. |

I particularly like the fact that **`Geofencing` can be instantiated twice**, serving two different requirements without introducing another concept.

I would also consider generalizing `OccupancyMonitoring` to `OccupancyMonitoring[Occupant, Space]`, allowing it to work independently of geography. This would make it reusable for meeting rooms, parking facilities and virtual spaces, while leaving geographical membership to `Geofencing`.

#### 2. A potential gap in the current design

Consider the following scenario, assuming management-defined regions can overlap.

1. A visitor reports a lion sighting in a location belonging to both region A and region B.
2. Region A reaches its capacity. The sighting becomes unavailable to visitors.
3. Region B also reaches its capacity.
4. A vehicle leaves region A, bringing its occupancy below capacity.
5. The sighting must remain unavailable because region B is still at capacity.

Your `SelectiveSharing` concept allows availability to be granted and withdrawn. However, its current purpose does not explicitly address the existence of **multiple independent reasons for temporarily restricting availability**.

This behavior can be achieved through synchronizations and reevaluating the sharing conditions whenever occupancy changes. Jackson explicitly allows synchronizations to depend on the states of participating concepts. [groups.csail.mit.edu](https://groups.csail.mit.edu/sdg/pubs/2022/nfm-jackson.pdf#page=6)

Nevertheless, the behavior is sufficiently recognizable and reusable to merit consideration as an independent concept.

#### 3. Suggested additional concept

##### `PlacingHolds[Item, Reason]`

**Parameters**

| Parameter | Meaning |
| --- | --- |
| `Item` | The object or activity whose normal use or progression can be temporarily suspended. |
| `Reason` | An independently identifiable reason for imposing a hold. |

**Purpose**

Allow users to temporarily suspend the availability or progression of items for one or more independent reasons, preventing their premature release while any reason for suspension remains in effect.

**Operational principle**

A user places a hold on an item for a particular reason, temporarily suspending its normal availability or progression. Additional holds may be placed on the same item for different reasons. When a reason ceases to apply, its corresponding hold is released. The item becomes eligible to resume its normal availability or progression only when all outstanding holds have been released.

This follows the principle-writing approach described in the material you provided, using an archetypal scenario that demonstrates how the concept achieves its purpose. [6.1040 Software Design](https://61040.github.io/fa26/background/identifying-concepts/)

##### Uses in other applications

| Application | Instantiation | Usage |
| --- | --- | --- |
| Shopify | `PlacingHolds[FulfillmentOrder, HoldReason]` | An order can have several independent fulfillment holds. Releasing one hold leaves the others active. [Shopify developer changelog](https://shopify.dev/changelog/posts/apply-multiple-holds-to-a-single-fulfillment-order) |
| Microsoft Purview | `PlacingHolds[Mailbox, RetentionReason]` | Multiple holds can prevent an inactive mailbox from being permanently deleted until all applicable holds have been removed. [Microsoft Learn](https://learn.microsoft.com/en-us/purview/delete-an-inactive-mailbox) |
| Oracle Order Management | `PlacingHolds[OrderLine, HoldReason]` | Processing or shipping an order line can be suspended for multiple reasons that must be resolved independently. [docs.oracle.com](https://docs.oracle.com/en/cloud/saas/supply-chain-and-manufacturing/26a/fauom/using-order-management.pdf#page=172) |

These are examples of the same underlying behavior, although the applications do not necessarily use Jackson's terminology.

#### 4. Application to the nature park

I would instantiate the concept as **`PlacingHolds[VisitorPublication, Region]`**, where a `VisitorPublication` represents the availability of a particular sighting to visitors.

The following example illustrates its behavior.

| Event | Active holds on sighting S | Visible to visitors | Retained by management |
| --- | --- | --- | --- |
| Sighting S is reported | None | Yes | Yes |
| Region A reaches capacity | A | No | Yes |
| Region B reaches capacity | A, B | No | Yes |
| Region A falls below capacity | B | No | Yes |
| Region B falls below capacity | None | Yes | Yes |
| Sighting becomes 24 hours old | None | No | Yes |

This assumes that sharing resumes when occupancy falls below capacity, provided the sighting is still recent. The case study does not explicitly specify when sharing should resume.

The corresponding synchronizations would ensure that:

- When a region reaches its capacity, holds are placed on all relevant visitor publications.
- When a new sighting occurs inside an already full region, its visitor publication is immediately placed on hold.
- When a region falls below capacity, only the holds associated with that region are released.
- When the last hold is released, sharing can resume if the sighting still satisfies the other visibility conditions.
- Every sighting is recorded in the historical log regardless of its publication status.

##### Why distinguish it from your existing concepts?

| Concept | Question it answers |
| --- | --- |
| `SmartCollection` | Which items currently satisfy the specified criteria? |
| `SelectiveSharing` | Which audiences are permitted to access an item? |
| `OccupancyMonitoring` | Has a space reached its capacity? |
| `PlacingHolds` | Which outstanding reasons currently prevent an item from being available? |

Each has a distinct purpose and can be understood independently.

#### 5. Final recommendation

I would retain your seven concepts and consider `PlacingHolds` the strongest candidate for an eighth concept, especially if overlapping regions or additional reasons for restricting sightings are anticipated.

If the application only ever needs a single fixed occupancy-based sharing rule, I would keep the seven-concept design and express that rule through synchronizations. This avoids introducing unnecessary conceptual complexity.

**The main advantage of `PlacingHolds` is that it makes temporary, independently reversible restrictions an explicit and reusable behavior**, while preserving the original responsibilities of `SelectiveSharing`, `SmartCollection` and `OccupancyMonitoring`.
