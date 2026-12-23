# Astra · Run 1 · Step 8 · MapLayering

GPT-6.3 Astra · [Original conversation](https://chatgpt.com/share/e/6b23b818-062c-8326-b9bc-2e3f69ed466c) · [Interaction index](../README.md)

## User

I would like to design a app for a nature park (see requirements at <https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7>) using Daniel Jackson's Concept Design theory, as introduced by his book "The Essence of Software". More specifically, I want to focus on the sharing spottings (minus notifications), park management and control center, and visitor overloading prevention functionalities (assume visitor is a vehicle). For the moment I would like to identify which concepts to use. More information about the process of identifying concepts be found at <https://61040.github.io/fa26/background/what-a-concept-is/> <https://61040.github.io/fa26/background/identifying-concepts/>. I already thinking of using a OccupancyMonitoring[Zone, Occupant] concept whose purpose is to "Enable operators to determine how many occupants are currently present in a zone and whether its capacity has been reached, helping prevent overcrowding.", a concept ObservationSharing[Reporter, Subject, Location] whose purpose is to "Enable people to benefit from observations made by others by sharing what was observed, where and when, preventing potentially useful information from remaining known only to those who witnessed it.", a concept LocationTracking[Entity, Location] whose purpose is to "Enable people to determine the current or most recently known location of moving entities, preventing uncertainty about their whereabouts as they move.", a concept Geofencing[Location] whose purpose is to "Enable people to determine consistently whether locations fall within geographical areas of interest, preventing uncertainty and inconsistent decisions about which areas contain them.", a SelectivePublishing[Item, Audience] whose purpose is to "Enable publishers to control which audiences can access particular items of information, preventing their inappropriate disclosure while preserving their availability to other audiences.", a HistoryKeeping[Subject, Event] whose purpose is to "Enable people to examine what has happened to or concerning a subject over time, preventing the loss of historical information needed to understand past occurrences and identify patterns or changes.", and a RollingWindow[Event] whose purpose is to "Enable people to access a continuously updated collection of recent events, preventing outdated information from influencing decisions that depend on current circumstances.". If these concepts are not enough, suggest one more reusable concept that you think would be really useful to implement the desired functionalities, identifying its name, parameters, purpose, operational principle, and uses of that concept in other apps.

## Assistant

I would keep your seven concepts and consider adding **`MapLayering[Feature, Geometry]`** as an eighth concept.

After reviewing the [nature park requirements](https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7), I think your existing concepts cover the essential business rules. However, there is a recurring activity across all three functionalities that deserves consideration as an independent concept — understanding geographical relationships between different kinds of information.

#### 1. Proposed concept

##### `MapLayering[Feature, Geometry]`

**Parameters**

| Parameter | Meaning | Examples in the nature park |
| --- | --- | --- |
| `Feature` | An identifiable item to be represented geographically. | Animal sighting, vehicle, region |
| `Geometry` | A geographical representation associated with a feature. | GPS point, polygon |

**Purpose**

Enable people to understand geographical relationships between different collections of information by viewing them together or separately on a common map, preventing relevant spatial relationships and patterns from being overlooked.

**Operational principle**

> A user organizes geographically located features into separate layers. The user can superimpose several layers on the same map to examine the spatial relationships between their features, temporarily hide individual layers to focus on particular information, and subsequently restore them without losing their contents.

This follows the approach described in the MIT concept identification guide, where an operational principle captures an archetypal scenario demonstrating how a concept achieves its purpose. [6.1040 Software Design](https://61040.github.io/fa26/background/identifying-concepts/)

##### Uses in other applications

| Application | Use of the concept |
| --- | --- |
| **Google My Maps** | Users organize places, routes and geographical areas into independently visible layers. [My Maps Help](https://support.google.com/mymaps/answer/3024933?hl=EN) |
| **ArcGIS Online** | Users superimpose geographical datasets, such as water, sanitation and drainage networks, to examine their relationships. [Documentation](https://doc.arcgis.com/en/arcgis-online/create-maps/organize-layers-mv.htm) |
| **ForeFlight** | Pilots and dispatchers overlay weather information, aircraft traffic and aeronautical charts to assess flying conditions. [cloudfront.foreflight.com](https://cloudfront.foreflight.com/docs/ff/15.2/ForeFlight%20Dispatch%20Guide.pdf#page=240) |

#### 2. Application to the nature park

The concept could support the following layers.

| Layer | Contents | Audience |
| --- | --- | --- |
| Animal sightings | Eligible sightings from the last 24 hours | Visitors |
| Animal sightings | Sightings, including those in overloaded regions | Park management |
| Vehicles | Current vehicle positions | Park management |
| Regions | Geographical boundaries defined by management | Park management |
| Occupancy | Current vehicle counts and regional capacities | Park management |

For example, an operator could superimpose the sightings, vehicles and occupancy layers to determine whether vehicles are concentrating around a recently spotted leopard. The operator could then temporarily hide the sightings layer to examine vehicle distribution independently.

The ability to toggle layers is a suggested design enhancement. The requirements explicitly call for displaying this geographical information together.

#### 3. Why it deserves consideration as an independent concept

There is a meaningful distinction between the purposes of your existing concepts and the proposed one.

| Concept | Question it answers |
| --- | --- |
| `LocationTracking` | Where is this entity currently located? |
| `Geofencing` | Which geographical regions contain this location? |
| `OccupancyMonitoring` | How many occupants are in this region? |
| `MapLayering` | How do different collections of geographically distributed information relate to one another? |

`MapLayering` can be understood, designed and used independently of the other three concepts. For example, someone could use it to compare geological formations with vegetation distributions without tracking any moving entities or monitoring occupancy.

This independence is particularly important in Jackson's theory of concept design. [6.1040 Software Design +1](https://61040.github.io/fa26/background/what-a-concept-is/)

#### 4. How your concepts collectively cover the requirements

| Functionality | Concepts involved |
| --- | --- |
| Register animal sightings | `ObservationSharing` |
| Display recent sightings on a map | `ObservationSharing`, `RollingWindow`, `SelectivePublishing`, `MapLayering` |
| Display vehicle positions | `LocationTracking`, `MapLayering` |
| Collect longitudinal sighting data | `HistoryKeeping` |
| Define geographical regions | `Geofencing` |
| Define regional capacities | `OccupancyMonitoring` |
| Monitor regional occupancy in real time | `LocationTracking`, `Geofencing`, `OccupancyMonitoring`, `MapLayering` |
| Suppress sightings in overloaded regions | `Geofencing`, `OccupancyMonitoring`, `SelectivePublishing` |
| Preserve suppressed sightings | `HistoryKeeping` |

#### 5. An important observation about concept composition

I would resist introducing a separate `OvercrowdingPrevention` concept at this stage. The required behaviour emerges naturally through **synchronizations between your existing concepts**.

Consider the following scenario.

1. A visitor reports a lion sighting in region A.
2. The sighting is recorded in the historical collection and becomes available to visitors.
3. A vehicle enters region A, bringing its occupancy to its capacity of 20 vehicles.
4. All sightings within region A become unavailable to visitors, regardless of the visitors' own locations.
5. Park management retains access to those sightings and their historical records.
6. When occupancy falls below capacity, sightings that are still within the 24-hour window become available again.

Step 6 is my interpretation of the intended behaviour, since the requirements leave the restoration policy unspecified.

The geographical containment, occupancy, publication and temporal validity decisions each remain the responsibility of their respective concepts. Their coordination implements the park-specific policy.

One further distinction is worth preserving. The specified overload prevention mechanism discourages additional vehicles from travelling to crowded regions. It cannot guarantee that the maximum occupancy will never be exceeded.

**My recommendation** is therefore to retain your seven concepts and add `MapLayering[Feature, Geometry]` if spatial exploration is intended to be a meaningful user activity. If the maps are purely fixed visual representations of information produced by the other concepts, your original seven are sufficient, and map rendering can remain a presentation concern.
