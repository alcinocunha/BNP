# Sol · Run 2 · Step 5 · Sufficient

GPT-6.1 Sol · [Original conversation](https://chatgpt.com/share/e/6b2a346e-aaa8-8326-bcf4-ecc51cc366c3) · [Interaction index](../README.md)

## User

I would like to design a app for a nature park (see requirements at <https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7>) using Daniel Jackson's Concept Design theory, as introduced by his book "The Essence of Software". More specifically, I want to focus on the sharing spottings (minus notifications), park management and control center, and visitor overloading prevention functionalities (assume visitor is a vehicle). For the moment I would like to identify which concepts to use. More information about the process of identifying concepts be found at <https://61040.github.io/fa26/background/what-a-concept-is/> <https://61040.github.io/fa26/background/identifying-concepts/>. I already thinking of using a <strong>GeolocatedReporting[Source, Subject]</strong>concept whose purpose is to "Make observations available as a shared history, allowing others to discover what was reported, where, and when.", a **RegionalOccupancy[Entity]concept** whose purpose is to "Enable operators to recognize when geographic regions have reached their occupancy limits, so they can respond to crowding.", a <strong>LocationTracking[Entity]</strong>concept whose purpose is to "Enable observers to locate moving entities using their most recently reported positions.", and a **SelectiveSharing[Item, Audience]** concept whose purpose is to "Enable information holders to share items with selected audiences and withdraw that access while preserving the information.". If these concepts are not enough, suggest one more reusable concept that you think would be really useful to implement the desired functionalities, identifying its name, parameters, purpose, operational principle, and uses of that concept in other apps.

## Assistant

**Your four concepts can cover the selected requirements**, provided their operational principles include the responsibilities below. I would not add a fifth simply to increase the concept count. An optional fifth, **`LayeredMapping[Feature]`**, would be useful if you want to design the control-centre map interaction explicitly.

This follows the supplied guidance: concepts describe purposeful behavior, and application-specific coordination connects them while preserving their independence. [6.1040 Software Design](https://61040.github.io/fa26/background/identifying-concepts/)

| Your concept | Responsibility in this app |
| --- | --- |
| `GeolocatedReporting[Source, Subject]` | Record sightings with reporter, animal type, observation location and time; retain a queryable history for management. |
| `LocationTracking[Entity]` | Maintain each vehicle’s latest reported position. Multiple phones in one vehicle must resolve to the same vehicle identity. |
| `RegionalOccupancy[Entity]` | Let management define geographic regions and limits; maintain distinct vehicle membership and counts; expose whether each region has reached its limit. |
| `SelectiveSharing[Item, Audience]` | Grant or withdraw visitor access to sightings while preserving management access and the underlying records. |

I would make three composition decisions explicit:

- **Recent sightings:** select reports from the last 24 hours for the map. Reports that leave this window remain in the longitudinal history; disappearing from a view does not mean deletion.
- **Crowding:** coordinate vehicle-position updates with regional occupancy. When a region’s count reaches or exceeds its limit, withdraw visitor access to sightings located there, including previously visible sightings. Reports remain available to management.
- **Recovery:** I would restore access to still-recent sightings when occupancy falls below the limit. This is a proposed policy—the [requirements](https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit) do not specify recovery behavior. If regions overlap, I would suppress a sighting whenever **any** containing region is full.

These rules belong in the coordination between concepts. For example, `SelectiveSharing` should not itself know about vehicle counts.

For the optional additional concept, I suggest this outline:

| Element | Proposed definition |
| --- | --- |
| **Name** | `LayeredMapping[Feature]` |
| **Parameters** | `Feature`: the kind of item represented geographically. Geographic geometry—points, lines or areas—is supplied when placing a feature. |
| **Purpose** | Enable people to compare different kinds of geographic information in a shared spatial context while controlling visual clutter. |
| **Operational principle** | A map author creates named layers and places geographic features in them. A viewer displays several layers together, then hides or reveals individual layers to focus on particular information. Revealing a layer restores its features in the same geographic alignment with the other layers. |
| **Use in your app** | Separate layers contain sightings, current vehicle positions and management-defined regions. Operators can compare vehicle concentrations with sightings and region limits, or temporarily hide a layer to inspect another. |

The reusable behavior here is **organizing and selectively displaying geographic overlays**. That gives it a clearer concept identity than merely “drawing a map,” consistent with the guidance’s distinction between purposeful behavior and entities or implementation components. [6.1040 Software Design](https://61040.github.io/fa26/background/what-a-concept-is/)

Other applications already use this pattern:

- **Google My Maps:** users organize places, lines and shapes into layers and show or hide each layer. [My Maps Help](https://support.google.com/mymaps/answer/3024933?hl=EN)
- **ArcGIS Map Viewer:** users organize geographic layers, change their drawing order and toggle their visibility. [ArcGIS Online](https://doc.esri.com/en/arcgis-online/latest/create-maps/organize-layers-mv.html)

Keep layer visibility separate from sharing permission: a visitor’s map should receive only permitted sightings. Also, the specified crowding response suppresses information that might attract vehicles; it does not enforce a hard limit on vehicle entry.
