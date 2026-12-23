# Astra · Run 1 · Step 3 · LocationTracking

GPT-6.3 Astra · [Original conversation](https://chatgpt.com/share/e/6b23b118-0bfc-8333-845b-ede2c91dbf7c) · [Interaction index](../README.md)

## User

I would like to design a app for a nature park (see requirements at <https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7>) using Daniel Jackson's Concept Design theory, as introduced by his book "The Essence of Software". More specifically, I want to focus on the sharing spottings (minus notifications), park management and control center, and visitor overloading prevention functionalities (assume visitor is a vehicle). For the moment I would like to identify which concepts to use. More information about the process of identifying concepts be found at <https://61040.github.io/fa26/background/what-a-concept-is/> <https://61040.github.io/fa26/background/identifying-concepts/>. I already thinking of using a OccupancyMonitoring[Zone, Occupant] concept whose purpose is to "Enable operators to determine how many occupants are currently present in a zone and whether its capacity has been reached, helping prevent overcrowding." and a concept ObservationSharing[Reporter, Subject, Location] whose purpose is to "Enable people to benefit from observations made by others by sharing what was observed, where and when, preventing potentially useful information from remaining known only to those who witnessed it.". If these concepts are not enough, suggest one more reusable concept that you think would be really useful to implement the desired functionalities, identifying its name, parameters, purpose, operational principle, and uses of that concept in other apps.

## Assistant

I would keep both of your proposed concepts and introduce a third one, **`LocationTracking[Entity, Location]`**.

After reviewing the [nature park requirements](https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7), I think these three concepts provide a good starting point for the functionalities you selected.

#### 1. Why your existing concepts are insufficient

Consider the three questions that park management needs to answer.

| Question | Concept |
| --- | --- |
| What animals have been spotted, where and when? | `ObservationSharing` |
| How many vehicles are currently inside a particular region, and has its capacity been reached? | `OccupancyMonitoring` |
| Where is each vehicle currently located? | **`LocationTracking`** |

The third question reveals an independent purpose.

For example, a vehicle might move several kilometres within the same region without reporting any animal sightings. Its occupancy status remains unchanged, and no new observation is shared. Nevertheless, the control centre needs to know its updated position.

This distinction is consistent with Jackson's approach of identifying independently motivated behaviours that can subsequently be composed to achieve more complex functionality. [6.1040 Software Design +1](https://61040.github.io/fa26/background/what-a-concept-is/)

#### 2. Proposed concept

##### `LocationTracking[Entity, Location]`

**Parameters**

| Parameter | Description | Nature park instantiation |
| --- | --- | --- |
| `Entity` | A distinguishable entity whose location can change over time. | `Vehicle` |
| `Location` | A position in some spatial reference system. | `GPSCoordinate` |

**Purpose**

Enable people to determine the current or most recently known location of moving entities, preventing uncertainty about their whereabouts as they move.

**Operational principle**

An entity begins being tracked, and its location is recorded. As the entity moves, successive location updates replace its previously known position. Anyone entitled to track the entity can consult its latest known location and when it was recorded, following its movement over time.

**Uses in other applications**

| Application | Instantiation | Usage |
| --- | --- | --- |
| Apple Find My | `LocationTracking[Device, GPSCoordinate]` | Allows owners to locate their devices using their current or last known position. [Apple Support](https://support.apple.com/guide/iphone/locate-a-device-iph09b087eda/27/ios/27) |
| Google Maps | `LocationTracking[Person, GPSCoordinate]` | Allows people to follow the changing location of someone who has shared it with them. [Google Maps Help](https://support.google.com/maps/answer/15437054?co=GENIE.Platform%3DAndroid&hl=en) |
| Transit | `LocationTracking[Vehicle, GPSCoordinate]` | Allows passengers to follow the movement of public transport vehicles in real time. [Transit Support](https://help.transitapp.com/article/91-what-is-go-crowdsourcing) |

I deliberately generalized the concept so that it knows nothing about vehicles, animals, geographical regions, capacity limits or even GPS.

#### 3. How the three concepts would work together

I would instantiate the concepts as follows.

| Concept | Responsibility |
| --- | --- |
| `ObservationSharing[Vehicle, AnimalType, GPSCoordinate]` | Record and share animal sightings, including their time and location. |
| `LocationTracking[Vehicle, GPSCoordinate]` | Maintain the latest known position of each vehicle. |
| `OccupancyMonitoring[Region, Vehicle]` | Maintain the occupancy of management-defined regions and determine whether their configured capacities have been reached. |

Following Jackson's theory, the relationships between these concepts should be expressed through **synchronizations and application-specific rules**, preserving their independence. [6.1040 Software Design](https://61040.github.io/fa26/background/identifying-concepts/)

For example, consider the following scenario.

1. Park management defines a region with a capacity of ten vehicles.
2. Nine vehicles are currently inside that region.
3. A visitor reports a lion sighting, which becomes visible to other visitors.
4. A tenth vehicle enters the region. `LocationTracking` records its new position.
5. The corresponding change in region membership updates `OccupancyMonitoring`, which determines that capacity has been reached.
6. Sightings in that region become unavailable to visitors, while remaining accessible to park management and preserved in the historical record.

In this scenario, none of the three concepts needs to know about the existence of the other two. The application coordinates their behaviour.

#### 4. Do we need any additional concepts?

For the current scope, I would initially treat the remaining requirements as follows.

| Requirement | Design decision |
| --- | --- |
| Display sightings from the last 24 hours | A time-based query over `ObservationSharing`. |
| Preserve sightings for longitudinal analysis | Retain the observation history independently of its public visibility. |
| Display vehicle positions in the control centre | A query over `LocationTracking`. |
| Display real-time regional occupancy | A query over `OccupancyMonitoring`. |
| Suppress sightings in overcrowded regions | A visibility rule combining observation locations and regional occupancy. |

This assumes that `ObservationSharing` retains observations even after they cease to be publicly visible. I would also assume that sightings become visible again when occupancy drops below capacity, provided they are still within the 24-hour window. The requirements leave that particular behaviour unspecified.

One important detail is that the case study addresses overcrowding by withholding sightings from visitors. It does not require physically restricting vehicle admission. Consequently, I would avoid introducing reservation, queuing or admission-control concepts at this stage.

**My recommendation is therefore to start with these three concepts.** They each address a distinct problem, have a recognizable operational principle, and can be reused independently in other applications, which makes them a good fit for Jackson's concept design theory.
