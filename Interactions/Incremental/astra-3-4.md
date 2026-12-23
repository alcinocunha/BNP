# Astra · Run 3 · Step 4 · LocationTracking

GPT-6.3 Astra · [Original conversation](https://chatgpt.com/share/e/6b2a47b1-33b0-8333-947b-c72059c85815) · [Interaction index](../README.md)

## User

I would like to design a app for a nature park (see requirements at <https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7>) using Daniel Jackson's Concept Design theory, as introduced by his book "The Essence of Software". More specifically, I want to focus on the sharing spottings (minus notifications), park management and control center, and visitor overloading prevention functionalities (assume visitor is a vehicle). For the moment I would like to identify which concepts to use. More information about the process of identifying concepts be found at <https://61040.github.io/fa26/background/what-a-concept-is/> <https://61040.github.io/fa26/background/identifying-concepts/>. I am already thinking of using a FilteredSharing[Item, Audience] concept whose purpose is to "Allow different audiences to access information according to predefined conditions, preventing inappropriate disclosure while preserving the original information.", a <strong>OccupancyMonitoring[Entity, Region]</strong>concept whose purpose is to "Allow managers to monitor the occupancy of designated regions against predefined capacity limits, preventing overcrowding from going unnoticed.", and a **ObservationLogging[Subject, Location]** whose purpose is to "Allow users to record and subsequently retrieve observations of subjects across locations and time, preventing valuable historical information from being lost and enabling the identification of patterns over time.". If these concepts are not enough, suggest one more reusable concept that you think would be really useful to implement the desired functionalities, identifying its name, parameters, purpose, operational principle, and uses of that concept in other apps.

## Assistant

I would keep your three concepts and introduce a fourth one, **`LocationTracking[Entity, Location]`**.

After reviewing the [Nature Park Wildlife App requirements](https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7), I think the main missing functionality is the ability to continuously determine the current position of individual vehicles.

#### 1. Assessing your existing concepts

| Concept | Requirements addressed |
| --- | --- |
| `ObservationLogging[Subject, Location]` | Recording animal sightings with timestamps and GPS coordinates, preserving historical records and supporting longitudinal analysis. |
| `FilteredSharing[Item, Audience]` | Sharing sightings with visitors for 24 hours, restricting visibility in overcrowded regions and preserving unrestricted management access. |
| `OccupancyMonitoring[Entity, Region]` | Allowing managers to designate regions, establish capacity limits and monitor vehicle counts in real time. |
| **`LocationTracking[Entity, Location]`** | Maintaining the current position of each vehicle, supporting the control centre's live map and providing location information for occupancy monitoring. |

#### 2. Proposed additional concept

##### `LocationTracking[Entity, Location]`

**Parameters**

- `Entity` — The type of object whose position is tracked, such as a vehicle, person, device or shipment.
- `Location` — The type used to represent a position, such as geographic coordinates, a building floor or a named place.

**Purpose**

Allow users to determine the current or last known location of moving entities, preventing decisions from being based on outdated or unavailable positional information.

**Operational principle**

> An entity reports its location, which becomes its last known position. As the entity moves and reports subsequent locations, each newer report supersedes the previous position. A user can consult the entity's latest known location and when it was recorded, allowing them to follow its movement and assess how current the information is.

**Uses in other applications**

| Application | Instantiation | Usage |
| --- | --- | --- |
| Apple Find My | `LocationTracking[Device, Coordinates]` | Locating devices using their current or last known position. [Apple Support](https://support.apple.com/en-mide/guide/iphone/iph09b087eda/27/ios/27) |
| Transit | `LocationTracking[Vehicle, Coordinates]` | Following buses and trains on a live map and checking the freshness of location updates. [Transit Support](https://help.transitapp.com/article/445-how-to-track-departures-on-your-transit-line) |
| Samsara | `LocationTracking[Asset, Coordinates]` | Tracking the last detected position of physical assets. [Samsara Help Center](https://kb.samsara.com/hc/en-us/articles/27961170140557-Bluetooth-Location-Tracking-for-Asset-Tags) |

#### 3. Why should this be an independent concept?

Following Daniel Jackson's Concept Design approach, each concept should capture an independently meaningful behavior motivated by a specific purpose. Concepts should also be capable of being designed and reused independently. [6.1040 Software Design +1](https://61040.github.io/fa26/background/what-a-concept-is/)

Although `LocationTracking` might initially appear to overlap with two of your existing concepts, each answers a different question.

| Concept | Fundamental question |
| --- | --- |
| `ObservationLogging` | What was observed, where and when? |
| `LocationTracking` | Where is this entity now? |
| `OccupancyMonitoring` | How many entities are currently inside this region, and has its capacity been reached? |
| `FilteredSharing` | Who is allowed to see this information under the current conditions? |

Consider a vehicle moving from one side of a region to another without spotting any animals.

- Its tracked location changes.
- The region's occupancy remains unchanged.
- No animal observation is recorded.
- No sharing conditions necessarily change.

This scenario illustrates why location tracking deserves its own concept. It has an independent purpose and observable behavior, even when the other three concepts remain unaffected.

#### 4. How the four concepts work together

For the nature park, I would instantiate them as follows.

| Concept | Park-specific instantiation |
| --- | --- |
| `ObservationLogging` | `ObservationLogging[AnimalType, GPSCoordinates]` |
| `LocationTracking` | `LocationTracking[Vehicle, GPSCoordinates]` |
| `OccupancyMonitoring` | `OccupancyMonitoring[Vehicle, ParkRegion]` |
| `FilteredSharing` | `FilteredSharing[Sighting, Audience]` |

Their behaviors would be coordinated through **synchronizations**, preserving the independence of each concept.

For example, consider the following scenario.

1. Park management defines a region with a maximum capacity of ten vehicles.
2. Nine vehicles are currently inside the region.
3. A visitor records a lion sighting. The observation is archived and made visible to visitors.
4. A tenth vehicle enters the region. Its position is updated and the region reaches its capacity.
5. Sightings within that region become hidden from all visitors.
6. Subsequent sightings continue to be recorded and remain accessible to park management.
7. When a vehicle leaves, the region falls below capacity and sightings from the last 24 hours become visible again.

The final step assumes that sharing restrictions are lifted when occupancy falls below the limit, which the requirements leave implicit.

#### 5. Why I would stop at four concepts

The requirements specify that overload prevention is achieved by suppressing the sharing of sightings once a region reaches capacity. They do not require physically restricting vehicle entry or reserving spaces.

Consequently, I would treat overload prevention as an **emergent behavior of the composition** of `LocationTracking`, `OccupancyMonitoring` and `FilteredSharing`. Similarly, the control centre's map can present information supplied by the existing concepts.

My recommendation is therefore to proceed with these four concepts. They each address a distinct undesirable situation, have a clear independent purpose and offer meaningful opportunities for reuse outside the nature park application.
