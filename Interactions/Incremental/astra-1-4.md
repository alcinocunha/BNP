# Astra · Run 1 · Step 4 · Geofencing

GPT-6.3 Astra · [Original conversation](https://chatgpt.com/share/e/6b23b2fc-3fc4-8333-9110-35826a7c9530) · [Interaction index](../README.md)

## User

I would like to design a app for a nature park (see requirements at <https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7>) using Daniel Jackson's Concept Design theory, as introduced by his book "The Essence of Software". More specifically, I want to focus on the sharing spottings (minus notifications), park management and control center, and visitor overloading prevention functionalities (assume visitor is a vehicle). For the moment I would like to identify which concepts to use. More information about the process of identifying concepts be found at <https://61040.github.io/fa26/background/what-a-concept-is/> <https://61040.github.io/fa26/background/identifying-concepts/>. I already thinking of using a OccupancyMonitoring[Zone, Occupant] concept whose purpose is to "Enable operators to determine how many occupants are currently present in a zone and whether its capacity has been reached, helping prevent overcrowding.", a concept ObservationSharing[Reporter, Subject, Location] whose purpose is to "Enable people to benefit from observations made by others by sharing what was observed, where and when, preventing potentially useful information from remaining known only to those who witnessed it.", and a concept LocationTracking[Entity, Location] whose purpose is to "Enable people to determine the current or most recently known location of moving entities, preventing uncertainty about their whereabouts as they move.". If these concepts are not enough, suggest one more reusable concept that you think would be really useful to implement the desired functionalities, identifying its name, parameters, purpose, operational principle, and uses of that concept in other apps.

## Assistant

I would keep your three concepts and introduce **`Geofencing`** as a fourth reusable concept.

After reviewing the [nature park requirements](https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7), I think the main missing functionality is the ability to define geographical regions and determine which locations fall within them.

This fits Daniel Jackson's approach because it represents an independently valuable behavior, with its own purpose and operational principle, that can be reused across applications. [6.1040 Software Design +1](https://61040.github.io/fa26/background/what-a-concept-is/)

#### 1. Assessment of your existing concepts

| Concept | Responsibility | Assessment |
| --- | --- | --- |
| `OccupancyMonitoring[Zone, Occupant]` | Maintain occupancy counts and determine whether capacity has been reached. | Keep |
| `ObservationSharing[Reporter, Subject, Location]` | Record and share observations, including their time and location. | Keep |
| `LocationTracking[Entity, Location]` | Maintain the latest known position of moving entities. | Keep |
| **`Geofencing[Location]`** | Define geographical regions and determine which regions contain a given location. | **Add** |

The distinction is important because knowing a vehicle's coordinates and knowing the occupancy of a region still leaves an unanswered question: **which regions does that vehicle currently belong to?**

The same question arises independently for animal sightings.

#### 2. Proposed concept

##### `Geofencing[Location]`

**Parameters**

| Parameter | Description |
| --- | --- |
| `Location` | A geographical position, such as a pair of GPS coordinates. |

The concept would introduce its own internal type, `Zone`, representing a geographical region created through the concept. This type could subsequently instantiate the `Zone` parameter of `OccupancyMonitoring`.

This follows the concept-design convention that square brackets contain external types, while types created by the concept itself are internal. [6.1040 Software Design](https://61040.github.io/fa26/background/specifying-concepts/)

**Purpose**

> Enable people to determine consistently whether locations fall within geographical areas of interest, preventing uncertainty and inconsistent decisions about which areas contain them.

**Operational principle**

> A user defines a geographical zone by specifying its boundary. Subsequently, whenever a location is provided, the user can determine whether it lies within that zone. If the user changes the boundary, subsequent determinations reflect the new boundary. When multiple zones overlap, a location can belong to more than one zone.

**Uses in other applications**

| Application | Use of the concept |
| --- | --- |
| **iNaturalist** | Users define geographical places and identify wildlife observations that fall within their boundaries. [help.inaturalist.org](https://help.inaturalist.org/en/support/solutions/articles/151000175028) |
| **MyGeotab** | Fleet managers define geographical zones to determine where vehicles stop and how much time they spend within particular areas. [Geotab Support Center](https://support.geotab.com/help/mygeotab/fleet-activity/zones/zones) |
| **Delivery applications** | Businesses can define delivery areas and determine whether a customer's address falls within a supported area. |
| **Home automation applications** | Users can define geographical areas around their homes or workplaces and determine whether someone is present within them. |

The first two examples are particularly relevant because they demonstrate the concept's applicability to both stationary observations and moving entities.

#### 3. Why it deserves to be an independent concept

One of the most important characteristics of Jackson's theory is that concepts should remain independent and be coordinated through synchronizations or reactions. [6.1040 Software Design](https://61040.github.io/fa26/background/decomposing-into-concepts/)

Consider the following questions.

| Question | Concept responsible |
| --- | --- |
| Where is vehicle V currently located? | `LocationTracking` |
| Which geographical regions contain that location? | `Geofencing` |
| How many vehicles are currently in region R? | `OccupancyMonitoring` |
| Has region R reached its capacity? | `OccupancyMonitoring` |
| What animals have been observed, where and when? | `ObservationSharing` |
| Which geographical regions contain a particular sighting? | `Geofencing` |

Each concept can exist independently.

- `OccupancyMonitoring` could monitor the occupancy of a concert venue using entry and exit tickets, without any geographical coordinates.
- `LocationTracking` could track a delivery vehicle without defining geographical regions.
- `Geofencing` could determine whether an address belongs to a delivery area without tracking anything.
- `ObservationSharing` could support a birdwatching community without imposing occupancy limits.

This independence is a strong argument for the proposed decomposition.

#### 4. How the four concepts would work together

For the nature park, I would instantiate them as follows.

| Concept | Instantiation |
| --- | --- |
| LocationTracking | `LocationTracking[Vehicle, GPSLocation]` |
| Geofencing | `Geofencing[GPSLocation]` |
| OccupancyMonitoring | `OccupancyMonitoring[Zone, Vehicle]` |
| ObservationSharing | `ObservationSharing[Vehicle, AnimalType, GPSLocation]` |

##### Visitor overload prevention

Suppose park management defines a region called *North Savannah*, with a maximum capacity of 10 vehicles.

1. Management defines the region using `Geofencing`.
2. Management establishes its capacity using `OccupancyMonitoring`.
3. A vehicle provides a new position through `LocationTracking`.
4. `Geofencing` determines which regions contain that position.
5. The corresponding occupancy information is updated.
6. When the tenth vehicle enters North Savannah, sightings within that region cease to be shared with visitors.
7. Management continues to receive and retain those sightings.

The last two steps represent an **application-specific coordination rule** between concepts.

I would express the visitor visibility rule informally as:

> A sighting is visible to visitors if it was recorded within the last 24 hours and none of the geographical zones containing its location has reached its capacity.

This also handles overlapping regions.

I would assume that previously hidden sightings become visible again when occupancy drops below capacity, provided they are still within the 24-hour window. The requirements leave this particular behavior unspecified.

#### 5. A small refinement to your existing design

I would make one important distinction within `ObservationSharing` between **recording an observation** and **making that observation available to visitors**.

The requirements establish three different expectations.

- Every sighting must be recorded.
- Only eligible sightings from the last 24 hours should be available on the visitor map.
- All sightings must remain available to management for longitudinal analysis, including those recorded in overcrowded regions.

At this stage, these can be accommodated through retained observation records and coordinated visibility rules.

**My recommendation is therefore to proceed with these four concepts.** `Geofencing` fills a genuine behavioral gap, is reusable outside the nature park, and allows your existing three concepts to retain their original purposes without acquiring park-specific responsibilities.
