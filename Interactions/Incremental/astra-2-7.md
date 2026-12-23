# Astra · Run 2 · Step 7 · MapLayering

GPT-6.3 Astra · [Original conversation](https://chatgpt.com/share/e/6b2ad294-bb3c-8326-8797-3411597c43cc) · [Interaction index](../README.md)

## User

I would like to design a app for a nature park (see requirements at <https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7>) using Daniel Jackson's Concept Design theory, as introduced by his book "The Essence of Software". More specifically, I want to focus on the sharing spottings (minus notifications), park management and control center, and visitor overloading prevention functionalities (assume visitor is a vehicle). For the moment I would like to identify which concepts to use. More information about the process of identifying concepts be found at <https://61040.github.io/fa26/background/what-a-concept-is/> <https://61040.github.io/fa26/background/identifying-concepts/>. I am already thinking of using a **SmartCollection[Item]** concept whose purpose is to "Allow users to maintain an up-to-date collection of items satisfying specified criteria, preventing collections from becoming outdated or requiring continuous manual maintenance.", a <strong>LocationLogging[Subject]</strong>concept whose purpose is to "Allow users to keep a historical record of where and when subjects were observed, preventing information about previous observations from being lost as new observations are made.",  a <strong>OccupancyMonitoring[Occupant]</strong>concept whose purpose is to "Allow users to monitor the current occupancy of designated geographical areas against specified capacity limits, preventing overcrowding from going unnoticed.",  a **LiveLocationTracking[Subject]** whose purpose is to "Allow users to continuously follow the current geographical location of subjects, preventing decisions from being based on outdated location information or requiring repeated manual location updates.",  a **SelectiveSharing[Item, Audience]** concept whose purpose is to "Allow users to selectively make items available to particular audiences and subsequently withdraw that availability, preventing unintended disclosure of information or the need to delete items to restrict access.", and a <strong>Geofencing[Item]</strong>concept whose purpose is to "Allow users to define geographical boundaries and automatically determine which items are located within them, preventing the need for repeated manual verification of geographical membership as item locations or boundaries change.". If these concepts are not enough, suggest one more reusable concept that you think would be really useful to implement the desired functionalities, identifying its name, parameters, purpose, operational principle, and uses of that concept in other apps.

## Assistant

I would keep your six concepts and suggest **`MapLayering[Feature]`** as a seventh reusable concept.

Your existing concepts cover the information management and sharing rules in the [Nature Park Wildlife App requirements](https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7). However, there is an opportunity to introduce a concept that addresses how users explore and compare geographical information.

#### 1. Assessment of your existing concepts

| Concept | Application in the nature park |
| --- | --- |
| `SmartCollection[Sighting]` | Maintain a continuously updated collection of sightings from the last 24 hours. |
| `LocationLogging[AnimalType]` | Record animal sightings with their geographical location and timestamp, preserving longitudinal data. |
| `OccupancyMonitoring[Vehicle]` | Maintain real-time vehicle counts for each region and determine when capacity limits are reached. |
| `LiveLocationTracking[Vehicle]` | Continuously maintain the current geographical position of each vehicle. |
| `SelectiveSharing[Sighting, Audience]` | Make sightings available to visitors and park management, allowing visitor access to be withdrawn independently. |
| `Geofencing[Item]` | Determine which vehicles and sightings are located within management-defined regions. |

Together, these concepts can satisfy the visitor overload prevention requirements through **synchronizations**.

For example, when a region reaches its capacity, visitor access to sightings within that region is withdrawn, while management retains access and the historical records remain intact.

This follows Jackson's principle of composing independent concepts by coordinating their behaviors while preserving their independence. [6.1040 Software Design](https://61040.github.io/fa26/background/identifying-concepts/)

#### 2. Suggested additional concept

##### `MapLayering[Feature]`

**Parameters**

- `Feature` — An item with a geographical representation, such as a point, line or polygon.

**Purpose**

Allow users to selectively visualize and compare multiple sets of geographically referenced information on a common map, preventing information overload and the need to mentally correlate information presented on separate maps.

**Operational principle**

A user adds geographically referenced features to separate layers of a map. The user displays multiple layers simultaneously, allowing the geographical relationships between their features to be observed. The user can independently hide and redisplay layers without losing their contents or affecting the visibility of other layers. As the user navigates or zooms the map, the visible layers remain geographically aligned.

##### Uses in other applications

| Application | Use of the concept |
| --- | --- |
| **Google My Maps** | Users organize places, lines and shapes into separate layers that can be independently displayed or hidden. [My Maps Help](https://support.google.com/mymaps/answer/3024933?co=GENIE.Platform%3DDesktop&hl=en-GB) |
| **ArcGIS Online** | Users combine geographical datasets into layers, controlling their visibility and display order to explore spatial relationships. [Documentation](https://doc.arcgis.com/en/arcgis-online/create-maps/organize-layers-mv.htm) |
| **Watch Duty** | Users visualize wildfire information through layers representing active fire perimeters, historical fires and satellite hotspots. [Watch Duty Support +2](https://support.watchduty.org/hc/en-us/articles/14002701969165-What-are-the-red-areas-on-the-map) |

#### 3. Application to the nature park

The control center could maintain the following layers within a single map.

| Layer | Information displayed | Supporting concepts |
| --- | --- | --- |
| Animal sightings | Geographical markers representing reported sightings | `LocationLogging`, `SmartCollection` |
| Vehicles | Current positions of vehicles | `LiveLocationTracking` |
| Management regions | Geographical boundaries defined by management | `Geofencing` |
| Regional occupancy | Current vehicle counts, capacity limits and overcrowding indicators | `OccupancyMonitoring` |

For example, a park manager could display the animal sightings and vehicle layers simultaneously to identify concentrations of vehicles around recently spotted animals. They could then enable the regional occupancy layer to determine whether those concentrations are approaching capacity limits.

Visitors could use the same concept with a different set of available features, determined by `SelectiveSharing`.

#### 4. Why this deserves to be a separate concept

According to Jackson's approach, a concept should embody an independently understandable behavior motivated by a particular purpose. [6.1040 Software Design +1](https://61040.github.io/fa26/background/what-a-concept-is/)

`MapLayering` has a distinct responsibility from your existing concepts.

| Concept | Question it answers |
| --- | --- |
| `LocationLogging` | Where and when was something observed? |
| `LiveLocationTracking` | Where is something now? |
| `Geofencing` | Which items are inside a particular region? |
| `OccupancyMonitoring` | How many occupants are present, and has capacity been reached? |
| `SmartCollection` | Which items currently satisfy particular criteria? |
| `SelectiveSharing` | Who is allowed to access particular items? |
| **`MapLayering`** | **How can I selectively visualize and compare geographically related information?** |

Importantly, hiding a map layer is a visualization decision, whereas withdrawing sharing is an access-control decision. Keeping these behaviors independent prevents a visitor from obtaining restricted sightings simply by enabling a layer.

**My recommendation:** Adopt `MapLayering[Feature]` if you want interactive geographical exploration to be part of the application. The original requirements specify a combined map display but do not explicitly require independent layer controls. If the maps have fixed contents and no such interaction is desired, your original six concepts, appropriately synchronized, are sufficient at this stage of concept identification.
