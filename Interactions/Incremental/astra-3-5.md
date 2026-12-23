# Astra · Run 3 · Step 5 · Geofencing

GPT-6.3 Astra · [Original conversation](https://chatgpt.com/share/e/6b2a4841-fc0c-8332-80d8-454a7ec7684c) · [Interaction index](../README.md)

## User

I would like to design a app for a nature park (see requirements at <https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7>) using Daniel Jackson's Concept Design theory, as introduced by his book "The Essence of Software". More specifically, I want to focus on the sharing spottings (minus notifications), park management and control center, and visitor overloading prevention functionalities (assume visitor is a vehicle). For the moment I would like to identify which concepts to use. More information about the process of identifying concepts be found at <https://61040.github.io/fa26/background/what-a-concept-is/> <https://61040.github.io/fa26/background/identifying-concepts/>. I am already thinking of using a FilteredSharing[Item, Audience] concept whose purpose is to "Allow different audiences to access information according to predefined conditions, preventing inappropriate disclosure while preserving the original information.", a <strong>OccupancyMonitoring[Entity, Region]</strong>concept whose purpose is to "Allow managers to monitor the occupancy of designated regions against predefined capacity limits, preventing overcrowding from going unnoticed.",  a **ObservationLogging[Subject, Location]** whose purpose is to "Allow users to record and subsequently retrieve observations of subjects across locations and time, preventing valuable historical information from being lost and enabling the identification of patterns over time.", and a <strong>LocationTracking[Entity, Location]</strong>concept whose purpose is to "Allow users to determine the current or last known location of moving entities, preventing decisions from being based on outdated or unavailable positional information.". If these concepts are not enough, suggest one more reusable concept that you think would be really useful to implement the desired functionalities, identifying its name, parameters, purpose, operational principle, and uses of that concept in other apps.

## Assistant

I would keep your four concepts and introduce **`Geofencing[Region, Location]`** as a fifth reusable concept.

After reviewing the [nature park requirements](https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7), I identified one responsibility that your existing concepts leave implicit — the ability to define arbitrary geographical regions and determine which locations belong to them.

#### 1. Assessment of your existing concepts

| Concept | Responsibility in the nature park app |
| --- | --- |
| `FilteredSharing[Item, Audience]` | Restrict visitor access to sightings according to their age and regional occupancy, while preserving management access. |
| `OccupancyMonitoring[Entity, Region]` | Maintain real-time vehicle counts for each region and compare them against configurable capacity limits. |
| `ObservationLogging[Subject, Location]` | Record animal sightings with their location and timestamp, preserving longitudinal data for management. |
| `LocationTracking[Entity, Location]` | Maintain the latest known position of each vehicle for the control centre. |
| **`Geofencing[Region, Location]`** | **Allow managers to define geographical regions and determine which vehicle and sighting locations fall within them.** |

The distinction is important because both occupancy monitoring and sighting filtering require geographical membership information.

#### 2. Proposed concept

##### `Geofencing[Region, Location]`

**Parameters**

| Parameter | Description | Nature park instantiation |
| --- | --- | --- |
| `Region` | An identifiable geographical area whose boundaries can be defined. | Park region |
| `Location` | A geographical position that can be tested for containment within a region. | GPS coordinates |

**Purpose**

Allow users to define geographical boundaries and consistently determine whether locations fall within them, preventing incorrect or inconsistent classification of locations across geographical areas.

**Operational principle**

A user defines a region by specifying its geographical boundaries and gives it an identifier. Subsequently, whenever a location is provided, the user can determine which defined regions contain that location. If the user modifies a region's boundaries, subsequent determinations reflect the updated boundaries.

**Uses in other applications**

| Application | Use of the concept |
| --- | --- |
| **iNaturalist** | Users define geographical places and retrieve wildlife observations that fall within their boundaries. [help.inaturalist.org](https://help.inaturalist.org/en/support/solutions/articles/151000175028) |
| **MyGeotab** | Fleet managers define geographical zones and determine which zones vehicles have visited or stopped in. [Geotab Support Center +1](https://support.geotab.com/help/mygeotab/fleet-activity/zones/zones) |
| **Shopify** | Merchants define geographical delivery zones and determine whether customer addresses qualify for local delivery. [help.shopify.com](https://help.shopify.com/en/manual/fulfillment/setup/delivery-methods/local-delivery) |

#### 3. Why should this be an independent concept?

Following Jackson's Concept Design approach, a concept should represent an independently understandable behavior with a distinct purpose. Concepts should also be capable of being designed and reused independently of one another. [6.1040 Software Design +1](https://61040.github.io/fa26/background/what-a-concept-is/)

Consider the different questions each concept answers.

| Concept | Question |
| --- | --- |
| `LocationTracking` | Where is an entity? |
| `Geofencing` | Which regions contain this location? |
| `OccupancyMonitoring` | How many entities are in this region, and has its capacity been reached? |
| `ObservationLogging` | What was observed, where and when? |
| `FilteredSharing` | Who is allowed to see this information? |

You could incorporate geographical boundaries into `OccupancyMonitoring`, but doing so would reduce its generality. For example, occupancy monitoring could also be used to monitor the capacity of an online meeting room, where geographical boundaries are irrelevant.

Similarly, `Geofencing` is useful in applications that have no capacity restrictions whatsoever.

This independence makes a strong case for separating the two concepts.

#### 4. How the five concepts work together

Consider the following illustrative scenario.

1. A park manager draws a region around a watering hole using `Geofencing`.
2. The manager establishes a maximum capacity of 20 vehicles using `OccupancyMonitoring`.
3. `LocationTracking` maintains the positions of all vehicles.
4. `Geofencing` determines which vehicle positions fall within the designated region.
5. `OccupancyMonitoring` determines that the region has reached its capacity.
6. A visitor records a lion sighting using `ObservationLogging`.
7. `Geofencing` determines that the sighting occurred within the full region.
8. `FilteredSharing` prevents visitors from accessing that sighting, while management retains access to the original observation.

The coordination between these concepts would be expressed through **synchronizations**. The individual concepts remain independent.

In particular, I would express the visitor visibility policy through two conditions:

- The sighting occurred within the last 24 hours.
- None of the regions containing the sighting has reached or exceeded its capacity.

I would also apply these conditions dynamically, so that previously visible sightings disappear when a region reaches capacity and become visible again when occupancy decreases, provided they are still within the 24-hour window. This is a design assumption because the requirements do not explicitly specify when sharing should resume.

#### 5. Final recommendation

I would proceed with the following five concepts.

- `FilteredSharing[Item, Audience]`
- `OccupancyMonitoring[Entity, Region]`
- `ObservationLogging[Subject, Location]`
- `LocationTracking[Entity, Location]`
- **`Geofencing[Region, Location]`**

Together, they provide a coherent conceptual foundation for your selected functionalities, excluding notifications.

One important distinction is that the specified overload prevention mechanism discourages additional vehicles from travelling to crowded regions by suppressing sightings. It cannot guarantee that vehicles will stay below capacity, since visitors remain physically free to enter those regions. Your five concepts are sufficient for the prevention mechanism described in the requirements.
