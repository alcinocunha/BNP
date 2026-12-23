# Astra · Run 3 · Step 2 · OccupancyMonitoring

GPT-6.3 Astra · [Original conversation](https://chatgpt.com/share/e/6b2a4680-825c-8331-800a-dfa3e40ba2ed) · [Interaction index](../README.md)

## User

I would like to design a app for a nature park (see requirements at <https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7>) using Daniel Jackson's Concept Design theory, as introduced by his book "The Essence of Software". More specifically, I want to focus on the sharing spottings (minus notifications), park management and control center, and visitor overloading prevention functionalities (assume visitor is a vehicle). For the moment I would like to identify which concepts to use. More information about the process of identifying concepts be found at <https://61040.github.io/fa26/background/what-a-concept-is/> <https://61040.github.io/fa26/background/identifying-concepts/>. I am already thinking of using a FilteredSharing[Item, Audience] concept whose purpose is to "Allow different audiences to access information according to predefined conditions, preventing inappropriate disclosure while preserving the original information.". If this concept is not enough, suggest one more reusable concept that you think would be really useful to implement the desired functionalities, identifying its name, parameters, purpose, operational principle, and uses of that concept in other apps.

## Assistant

I would keep your `FilteredSharing[Item, Audience]` concept and introduce **one additional concept, `OccupancyMonitoring[Entity, Region]`**.

Your concept addresses the problem of controlling information disclosure. However, the [nature park requirements](https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7) introduce another independent problem — determining how crowded a geographical region is at any given moment.

Following Daniel Jackson's Concept Design approach, these are two distinct purposes that can evolve independently and be coordinated through synchronizations. [6.1040 Software Design +1](https://61040.github.io/fa26/background/what-a-concept-is/)

#### 1. Proposed concept

##### Name

`OccupancyMonitoring[Entity, Region]`

##### Parameters

| Parameter | Description | Nature park instantiation |
| --- | --- | --- |
| `Entity` | A uniquely identifiable entity whose presence is monitored. | Vehicle |
| `Region` | A spatial area within which occupancy is monitored. | Geographical region of the park |

##### Purpose

Allow managers to monitor the occupancy of designated regions against predefined capacity limits, preventing overcrowding from going unnoticed.

##### Operational principle

> A manager defines a region and establishes its maximum occupancy. As entities move, their positions are updated, and the number of distinct entities within the region is continuously determined. When the occupancy reaches or exceeds the established limit, the region is considered full. When enough entities leave, the region becomes available again. At any time, the manager can consult the current occupancy and positions of monitored entities.

##### Uses in other applications

| Application | Instantiation | Use |
| --- | --- | --- |
| **Cisco Spaces** | `OccupancyMonitoring[Person, Zone]` | Monitors real-time occupancy of buildings, floors and zones against configurable capacity thresholds. [Cisco Spaces](https://spaces.cisco.com/smart-spaces-apps-live-occupancy/) |
| **Blecon** | `OccupancyMonitoring[Asset, Zone]` | Monitors the number of tracked assets within designated zones and detects capacity violations. [Blecon Documentation](https://docs.blecon.net/rules/zone-asset-count/) |
| **Wialon** | `OccupancyMonitoring[Vehicle, Geofence]` | Allows fleet managers to define geographical areas and consult the number of tracked units currently inside them. [Help center](https://help.wialon.com/en/wialon-platform/user-guide/geofences/managing-geofences) |

These applications demonstrate the reusability of the underlying behavior, although their responses to occupancy changes differ.

#### 2. How the two concepts work together

For the nature park, I would instantiate the concepts as follows.

| Concept | Responsibility |
| --- | --- |
| `FilteredSharing[Spotting, Audience]` | Determines which spottings each audience can access while preserving the original information. |
| `OccupancyMonitoring[Vehicle, Region]` | Maintains vehicle positions, regional occupancy counts and capacity status. |

The audiences would be `Visitors` and `ParkManagement`.

The following table illustrates how the requirements could be distributed across the two concepts.

| Requirement | `FilteredSharing` | OccupancyMonitoring |
| --- | --- | --- |
| Make reported spottings available to visitors | ✓ |  |
| Restrict visitor access to the last 24 hours | ✓ |  |
| Preserve all spottings for longitudinal analysis | ✓ |  |
| Allow management to access all spottings | ✓ |  |
| Monitor vehicle positions in real time |  | ✓ |
| Define geographical regions and capacity limits |  | ✓ |
| Determine the number of vehicles in each region |  | ✓ |
| Suppress visitor access to spottings in full regions | ✓ | ✓ |

This assumes that `FilteredSharing` retains the original submitted items, as suggested by your purpose, and supports conditions that can change over time.

#### 3. Example of synchronization

Imagine that park management defines a region called *Lion Valley*, with a maximum occupancy of 10 vehicles.

| Event | `OccupancyMonitoring` | FilteredSharing |
| --- | --- | --- |
| A lion is spotted while nine vehicles are present. | 9/10 — Available | Spotted lion visible to visitors and management. |
| A tenth vehicle enters. | 10/10 — Full | Spottings in Lion Valley become hidden from all visitors. |
| Another lion is spotted. | 10/10 — Full | Spotting is preserved and accessible to management only. |
| A vehicle leaves. | 9/10 — Available | Eligible spottings become visible to visitors again. |
| A spotting becomes 24 hours old. | Unchanged | Spotting remains accessible to management only. |

I have assumed that sharing resumes when occupancy falls below the limit, including previously hidden spottings that are still within the 24-hour window. The requirements leave this particular decision open.

The synchronization between the concepts would establish the following application-specific rule:

> A spotting is visible to visitors if it is less than 24 hours old and no monitored region containing its location has reached its occupancy limit.

#### 4. Why this is a good decomposition

One of the important properties of Jackson's approach is that concepts should remain independently understandable and reusable, even when their behaviors are coordinated. [6.1040 Software Design](https://61040.github.io/fa26/background/identifying-concepts/)

This decomposition satisfies that property.

- FilteredSharing can operate without knowing anything about vehicles, geographical regions or occupancy.
- `OccupancyMonitoring` can operate without knowing anything about animal spottings, audiences or information disclosure.
- The synchronization captures the particular policy adopted by the nature park to discourage overcrowding.

I would also deliberately choose the name **OccupancyMonitoring over `CapacityControl`**. The requirements describe an indirect overcrowding prevention mechanism through information suppression. They do not require the application to physically prevent vehicles from entering a full region or guarantee that capacity is never exceeded.

At this stage of concept identification, these two concepts provide a strong starting point for the three functionalities you selected.
