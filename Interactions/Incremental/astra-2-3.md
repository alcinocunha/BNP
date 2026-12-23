# Astra · Run 2 · Step 3 · OccupancyMonitoring

GPT-6.3 Astra · [Original conversation](https://chatgpt.com/share/e/6b2a3ebd-a19c-832d-b927-d2b7ce29846d) · [Interaction index](../README.md)

## User

I would like to design a app for a nature park (see requirements at <https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7>) using Daniel Jackson's Concept Design theory, as introduced by his book "The Essence of Software". More specifically, I want to focus on the sharing spottings (minus notifications), park management and control center, and visitor overloading prevention functionalities (assume visitor is a vehicle). For the moment I would like to identify which concepts to use. More information about the process of identifying concepts be found at <https://61040.github.io/fa26/background/what-a-concept-is/> <https://61040.github.io/fa26/background/identifying-concepts/>. I am already thinking of using a **SmartCollection[Item]** concept whose purpose is to "Allow users to maintain an up-to-date collection of items satisfying specified criteria, preventing collections from becoming outdated or requiring continuous manual maintenance." and a <strong>LocationLogging[Subject]</strong>concept whose purpose is to "Allow users to keep a historical record of where and when subjects were observed, preventing information about previous observations from being lost as new observations are made.". If these concepts are not enough, suggest one more reusable concept that you think would be really useful to implement the desired functionalities, identifying its name, parameters, purpose, operational principle, and uses of that concept in other apps.

## Assistant

I would keep both of your proposed concepts and introduce a third one, **`OccupancyMonitoring[Occupant]`**.

Having reviewed the [Nature Park Wildlife App requirements](https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7), I think the main missing behavior is the ability to monitor how many distinct occupants are currently present within a geographical area and determine when its capacity has been reached.

#### 1. Are your existing concepts sufficient?

Your two concepts already address a substantial part of the requirements.

| Requirement | Concept | Application |
| --- | --- | --- |
| Register animal spottings | `LocationLogging[AnimalType]` | Record each observation with its location and timestamp. |
| Display spottings from the last 24 hours | `SmartCollection[Sighting]` | Automatically maintain a collection of recent sightings. |
| Maintain longitudinal animal data | `LocationLogging[AnimalType]` | Preserve all observations independently of their visibility. |
| Display vehicle positions | `LocationLogging[Vehicle]` | Retrieve the latest recorded position of each vehicle in the park. |
| Define regions and monitor their capacity | **Missing concept** | Define geographical boundaries, count vehicles and establish occupancy limits. |
| Suppress sightings in overcrowded regions | `SmartCollection[Sighting]` + **missing concept** | Dynamically exclude sightings located in regions that have reached capacity. |

You could potentially implement occupancy monitoring through sufficiently complex criteria in `SmartCollection`. However, doing so would obscure a distinct user-facing activity with its own purpose.

Following Jackson's theory, this is a good reason to introduce an independent concept. A concept should encapsulate a recognizable behavior serving a particular purpose and remain independently understandable and reusable. [6.1040 Software Design +1](https://61040.github.io/fa26/background/what-a-concept-is/)

#### 2. Proposed concept

##### `OccupancyMonitoring[Occupant]`

**Parameters**

- `Occupant` — The type of entity whose presence contributes to the occupancy of an area. Examples include vehicles, people, animals and equipment.

Geographical regions and their respective capacity limits are configurable elements of the concept's state.

**Purpose**

Allow users to monitor the current occupancy of designated geographical areas against specified capacity limits, preventing overcrowding from going unnoticed.

**Operational principle**

A user defines a geographical area and specifies its maximum occupancy. As occupants enter and leave the area, the system automatically updates the number of distinct occupants currently present. When the number reaches or exceeds the specified capacity, the area is identified as full. When the number falls below that capacity, the area is identified as having available capacity again.

**Example scenario**

A manager defines an area with a maximum occupancy of ten vehicles.

1. Nine vehicles are currently inside the area, which has available capacity.
2. Another vehicle enters, bringing the occupancy to ten. The area becomes full.
3. An eleventh vehicle enters. The area remains full, and its occupancy is eleven.
4. Two vehicles leave. The occupancy returns to nine, and the area has available capacity again.

This operational principle deliberately remains independent of animal sightings, sharing policies and notification mechanisms.

##### Uses in other applications

| Application | Instantiation | Use |
| --- | --- | --- |
| **FleetASSIST** | `OccupancyMonitoring[Vehicle]` | Detects when the number of vehicles within a geofence exceeds a configured limit. [Intrinsic Choice Solutions](https://intrinsicchoice.com.au/help/fleet-assist/alert/geofence-overcrowding/) |
| **Cisco Spaces – Right Now** | `OccupancyMonitoring[Person]` | Monitors real-time occupancy and configurable thresholds for buildings, floors and individual zones. [Cisco Spaces](https://spaces.cisco.com/density-monitoring/) |
| **Juniper Mist** | `OccupancyMonitoring[Device]` | Monitors occupancy across defined zones, displaying counts, available capacity and congestion levels. [Juniper Networks](https://www.juniper.net/documentation/us/en/software/mist/mist-analytics/topics/topic-map/standard-analytics-occupancy.html) |

These examples demonstrate that the concept can be adopted in substantially different application domains while preserving its underlying behavior.

#### 3. How the three concepts work together

I would instantiate the concepts as follows.

| Concept instance | Responsibility |
| --- | --- |
| `LocationLogging[AnimalType]` | Maintain the complete history of animal sightings. |
| `LocationLogging[Vehicle]` | Record vehicle positions over time. |
| `OccupancyMonitoring[Vehicle]` | Maintain current regional occupancy and capacity status. |
| `SmartCollection[Sighting]` | Maintain the collection of sightings eligible for sharing with visitors. |

The most interesting part of this design is the **composition of the concepts through synchronizations**.

Whenever a vehicle's location is updated, the corresponding occupancy information is updated. Whenever a region's capacity status changes, the visitor-facing smart collection is reevaluated.

The membership criterion for that collection could be expressed as follows.

> A sighting belongs to the collection if it occurred within the last 24 hours and its location does not belong to any region that has reached or exceeded its maximum occupancy.

This gives the following behavior.

| Situation | Visitor map | Control centre | Historical archive |
| --- | --- | --- | --- |
| Recent sighting in an available region | Visible | Visible | Preserved |
| Recent sighting in a full region | Hidden | Visible | Preserved |
| Sighting older than 24 hours | Hidden | Available to management | Preserved |
| Region becomes available again | Visible if still recent | Visible | Preserved |

I have assumed that previously hidden sightings become visible again when occupancy falls below the limit, provided they are still recent. The requirements leave this particular behavior unspecified.

#### 4. Why this is a good conceptual decomposition

Each concept addresses a different undesirable situation.

| Concept | Undesirable situation prevented |
| --- | --- |
| `LocationLogging` | Losing information about previous observations. |
| `SmartCollection` | Collections becoming outdated or requiring continuous manual maintenance. |
| `OccupancyMonitoring` | Overcrowding going unnoticed. |

Crucially, `OccupancyMonitoring` does not need to know that animal sightings exist, and `SmartCollection` does not need to understand how vehicle occupancy is calculated.

The park-specific decision to suppress sightings when a region becomes full belongs to the **composition of the concepts**. This preserves the independence and reusability that Jackson's concept design methodology encourages.

I would therefore consider these **three concepts, with four instantiations**, a sufficient starting point for the requested functionality at the concept-identification stage.
