# Sol · Run 1 · Step 4 · LocationTracking

GPT-6.1 Sol · [Original conversation](https://chatgpt.com/share/e/6b23a9de-88d0-832b-8bb5-fcdcf5b4a957) · [Interaction index](../README.md)

## User

I would like to design a app for a nature park (see requirements at <https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7>) using Daniel Jackson's Concept Design theory, as introduced by his book "The Essence of Software". More specifically, I want to focus on the sharing spottings (minus notifications), park management and control center, and visitor overloading prevention functionalities (assume visitor is a vehicle). For the moment I would like to identify which concepts to use. More information about the process of identifying concepts be found at <https://61040.github.io/fa26/background/what-a-concept-is/> <https://61040.github.io/fa26/background/identifying-concepts/>. I already thinking of using a GeolocatedReporting[Reporter, Subject, Location] concept whose purpose is to "Allow people to preserve observations and make them available to others, preventing useful information from being lost or remaining known only to the observer.", a OccupancyMonitoring[Entity, Location] concept whose purpose is to "Allow operators to recognize when an area has reached its intended occupancy limit, preventing overcrowding from going unnoticed.", and a SelectiveSharing[Item, Audience] concept whose purpose is to "Allow information to be made available to selected audiences and subsequently withheld, preventing unwanted disclosure while preserving the information for continued use.". If these concepts are not enough, suggest one more reusable concept that you think would be really useful to implement the desired functionalities, identifying its name, parameters, purpose, operational principle, and uses of that concept in other apps.

## Assistant

I would keep your three concepts and add **`LocationTracking[Entity, Location]`**. The gap is maintaining the latest known position of each vehicle, which the [requirements](https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit) need for both the control-centre display and regional occupancy counts.

Your existing purposes do not explicitly promise this behavior. You could incorporate it into `OccupancyMonitoring`, but separating it gives tracking a useful purpose of its own.

**Name and parameters:** `LocationTracking[Entity, Location]`

| Parameter | Meaning | Park instantiation |
| --- | --- | --- |
| `Entity` | An identifiable thing whose whereabouts can change | Vehicle, identified consistently across updates |
| `Location` | A position in the relevant spatial system | Geographic coordinates |

**Purpose:** “Allow observers to follow the latest known whereabouts of moving entities, preventing decisions from relying on outdated location information.”

**Operational principle:** “Once tracking begins for an entity, successive location observations update its latest known position. An observer can consult that position and its observation time as the entity moves. When tracking ends, the entity ceases to appear among actively tracked entities.”

The observation time matters because the latest *known* position may become stale when updates stop.

This fits the supplied guidance: a concept describes an independently meaningful behavior with a purpose and an archetypal course of action. Its definition can stand without referring to wildlife, occupancy limits, or sharing rules. The application then coordinates it with other concepts. [6.1040 Software Design +1](https://61040.github.io/fa26/background/what-a-concept-is/)

The distinction from your existing concepts is:

| Concept | Responsibility in the park app |
| --- | --- |
| `GeolocatedReporting` | Preserve timestamped sightings as historical observations, including those withheld from visitors |
| `LocationTracking` | Maintain each vehicle’s latest known position for the control-centre map |
| `OccupancyMonitoring` | Maintain distinct vehicle counts within management-defined regions and recognize when their limits are reached |
| `SelectiveSharing` | Grant or withdraw audience access to sightings while preserving their records |

A sighting records **what was observed at a particular place and time**. Tracking answers **where an identified entity was most recently located**. Likewise, vehicles can move within a region without changing its occupancy, so tracking and occupancy have distinct behaviors.

For this application, I would coordinate the concepts as follows:

1. Vehicle-location updates refresh the control-centre map and update membership in the relevant occupancy regions. Count each vehicle once, even if several occupants have phones.
2. When a region’s count reaches or exceeds its limit, withdraw visitor access to sightings located in that region. Continue preserving all sightings for management.
3. Build the visitor map from sightings that are both shareable with visitors and less than 24 hours old. Aging out of that view does not delete the historical report.

These are application coordination rules; `LocationTracking` itself need not know about occupancy or sightings. Restoring visitor visibility when occupancy falls below the limit is a reasonable policy, but the requirements do not explicitly specify it.

The same tracking behavior appears in other applications—these are my conceptual interpretations of their documented features:

| Application | Reuse of the behavior |
| --- | --- |
| Apple **Find My** | Locate an identified friend on a map using their shared location. [support.apple.com](https://support.apple.com/en-nz/guide/iphone/ipha24eb4a37/ios) |
| **Samsara** fleet management | Follow identified vehicles through successive location updates and refresh their positions on an operational map. [developers.samsara.com](https://developers.samsara.com/docs/tms-gps-tracking) |

With timestamps and historical retention in `GeolocatedReporting`, and configurable regions in `OccupancyMonitoring`, these four concepts form a coherent initial set for your selected scope.
