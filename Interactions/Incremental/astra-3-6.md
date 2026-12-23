# Astra · Run 3 · Step 6 · MapLayering

GPT-6.3 Astra · [Original conversation](https://chatgpt.com/share/e/6b2a7962-eb30-8326-b265-b4c3003a63a2) · [Interaction index](../README.md)

## User

I would like to design a app for a nature park (see requirements at <https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7>) using Daniel Jackson's Concept Design theory, as introduced by his book "The Essence of Software". More specifically, I want to focus on the sharing spottings (minus notifications), park management and control center, and visitor overloading prevention functionalities (assume visitor is a vehicle). For the moment I would like to identify which concepts to use. More information about the process of identifying concepts be found at <https://61040.github.io/fa26/background/what-a-concept-is/> <https://61040.github.io/fa26/background/identifying-concepts/>. I am already thinking of using a FilteredSharing[Item, Audience] concept whose purpose is to "Allow different audiences to access information according to predefined conditions, preventing inappropriate disclosure while preserving the original information.", a <strong>OccupancyMonitoring[Entity, Region]</strong>concept whose purpose is to "Allow managers to monitor the occupancy of designated regions against predefined capacity limits, preventing overcrowding from going unnoticed.",  a **ObservationLogging[Subject, Location]** whose purpose is to "Allow users to record and subsequently retrieve observations of subjects across locations and time, preventing valuable historical information from being lost and enabling the identification of patterns over time.",  a <strong>LocationTracking[Entity, Location]</strong>concept whose purpose is to "Allow users to determine the current or last known location of moving entities, preventing decisions from being based on outdated or unavailable positional information.", and a **Geofencing[Region, Location]** whose purpose is to "Allow users to define geographical boundaries and consistently determine whether locations fall within them, preventing incorrect or inconsistent classification of locations across geographical areas.". If these concepts are not enough, suggest one more reusable concept that you think would be really useful to implement the desired functionalities, identifying its name, parameters, purpose, operational principle, and uses of that concept in other apps.

## Assistant

I would keep your five concepts and suggest adding **`MapLayering[Item, Geometry]`** as a sixth reusable concept.

Having reviewed the [Nature Park Wildlife App requirements](https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7), I think your existing concepts cover the principal information management and sharing rules. The remaining opportunity concerns how users explore and interpret geographically distributed information.

#### 1. Assessment of your existing concepts

Following Daniel Jackson's approach, each concept should capture an independently understandable behavior that serves a particular purpose and can be reused in different applications. [6.1040 Software Design +1](https://61040.github.io/fa26/background/what-a-concept-is/)

Your proposed concepts provide a good separation of responsibilities.

| Concept | Responsibility in the nature park app |
| --- | --- |
| `FilteredSharing[Item, Audience]` | Restrict visitor access to sightings based on their age and regional occupancy, while preserving management access. |
| `OccupancyMonitoring[Entity, Region]` | Define capacity limits, maintain real-time vehicle counts and determine when regions reach capacity. |
| `ObservationLogging[Subject, Location]` | Record animal sightings with their locations and timestamps and maintain longitudinal data. |
| `LocationTracking[Entity, Location]` | Maintain the latest known position of each vehicle. |
| `Geofencing[Region, Location]` | Define geographical regions and determine which regions contain particular vehicles or sightings. |

However, none of these concepts explicitly captures the activity of **combining different kinds of geographical information into a common spatial representation**.

This activity is relevant to all three functionalities you selected.

#### 2. Suggested additional concept

##### `MapLayering[Item, Geometry]`

**Parameters**

| Parameter | Description |
| --- | --- |
| `Item` | The type of object or information to be represented geographically. |
| `Geometry` | The type of spatial representation associated with an item, such as a point, line or polygon. |

**Purpose**

> Allow users to explore and compare geographically distributed information by organizing it into independently manageable layers on a common map, preventing spatial relationships and patterns from being overlooked when information is examined separately.

**Operational principle**

> A user creates a map and organizes geographically referenced items into separate layers. The user can display multiple layers simultaneously to examine the spatial relationships between their items, or temporarily hide individual layers to focus on particular information. When an item's geographical representation changes, its position on the map is updated. Hidden layers can subsequently be displayed again without losing their contents.

This operational principle follows Jackson's recommendation of describing an archetypal usage scenario that demonstrates how the concept achieves its purpose. [6.1040 Software Design](https://61040.github.io/fa26/background/identifying-concepts/)

##### Uses in other applications

| Application | Use of the concept |
| --- | --- |
| **Google My Maps** | Users organize places, routes and geographical areas into layers that can be independently displayed or hidden. [My Maps Help](https://support.google.com/mymaps/answer/3024933?hl=en-uk) |
| **ArcGIS Online** | Users combine geographical datasets into layers to explore spatial relationships, such as those between different utility networks. [Documentation](https://doc.arcgis.com/en/arcgis-online/create-maps/organize-layers-mv.htm) |
| **Watch Duty** | Users view wildfire incidents alongside active and historical fire perimeters and other geographical information. [Watch Duty Support +1](https://support.watchduty.org/hc/en-us/articles/14002701969165-What-are-the-red-areas-on-the-map) |

#### 3. Application to the nature park

The concept could be instantiated as `MapLayering[ParkItem, GeographicGeometry]`, with several kinds of items organized into layers.

| Layer | Geographical representation | Intended audience |
| --- | --- | --- |
| Animal sightings | Points with animal symbols | Visitors and management |
| Vehicle positions | Moving points | Management |
| Monitored regions | Polygons | Management |
| Regional occupancy | Annotated or colour-coded polygons | Management |

The visitor map would contain only sightings that satisfy the sharing conditions. The control centre could superimpose all these layers to understand the relationship between animal sightings, vehicle movements and overcrowding.

I would consider independently showing and hiding layers a useful design enhancement, although the requirements do not explicitly demand it.

#### 4. How the six concepts work together

Consider a region with a maximum capacity of ten vehicles.

1. Management defines the region using `Geofencing` and establishes its capacity using `OccupancyMonitoring`.
2. A visitor records a lion sighting using `ObservationLogging`.
3. Nine vehicles are currently inside the region, so `FilteredSharing` permits the sighting to be shared with visitors.
4. `MapLayering` represents the sighting on both the visitor and management maps.
5. A tenth vehicle enters the region. `LocationTracking` records its new position, `Geofencing` determines its regional membership, and `OccupancyMonitoring` determines that capacity has been reached.
6. `FilteredSharing` withdraws visitor access to sightings in that region.
7. `MapLayering` reflects the change on the visitor map, while management retains access to the sightings and their historical records.

These interactions would be expressed through **synchronizations**, preserving the independence of the individual concepts.

#### 5. Why I would choose this concept

An important distinction in Jackson's theory is that a concept should embody a purposeful activity. Simply displaying a map could be considered a user-interface concern. `MapLayering` becomes a stronger concept because it introduces an independently understandable behavior through organizing, superimposing, hiding and restoring geographical information.

It also has a distinct purpose from your other concepts.

- **`LocationTracking`** answers *Where is an entity?*
- **`Geofencing`** answers *Which regions contain this location?*
- **`OccupancyMonitoring`** answers *How many entities occupy this region, and has its capacity been reached?*
- **`MapLayering`** answers *How are these different geographically distributed items spatially related?*

I would also keep the **24-hour visibility restriction** and the **occupancy-dependent sharing restriction** within the application-specific conditions governing `FilteredSharing`. Both serve its existing purpose.

Strictly speaking, your five concepts are sufficient for the core domain rules if the maps are treated purely as presentation. However, given the prominence of geographical visualization across all three selected functionalities, **`MapLayering` is the sixth concept I would recommend developing**, particularly if you want to make the spatial exploration behavior explicit and reusable.
