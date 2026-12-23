# Astra · Run 3 · Step 7 · TimeWindowing

GPT-6.3 Astra · [Original conversation](https://chatgpt.com/share/e/6b2a7a14-1938-832a-9e60-5af82fada2b6) · [Interaction index](../README.md)

## User

I would like to design a app for a nature park (see requirements at <https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7>) using Daniel Jackson's Concept Design theory, as introduced by his book "The Essence of Software". More specifically, I want to focus on the sharing spottings (minus notifications), park management and control center, and visitor overloading prevention functionalities (assume visitor is a vehicle). For the moment I would like to identify which concepts to use. More information about the process of identifying concepts be found at <https://61040.github.io/fa26/background/what-a-concept-is/> <https://61040.github.io/fa26/background/identifying-concepts/>. I am already thinking of using a FilteredSharing[Item, Audience] concept whose purpose is to "Allow different audiences to access information according to predefined conditions, preventing inappropriate disclosure while preserving the original information.", a <strong>OccupancyMonitoring[Entity, Region]</strong>concept whose purpose is to "Allow managers to monitor the occupancy of designated regions against predefined capacity limits, preventing overcrowding from going unnoticed.",  a **ObservationLogging[Subject, Location]** whose purpose is to "Allow users to record and subsequently retrieve observations of subjects across locations and time, preventing valuable historical information from being lost and enabling the identification of patterns over time.",  a <strong>LocationTracking[Entity, Location]</strong>concept whose purpose is to "Allow users to determine the current or last known location of moving entities, preventing decisions from being based on outdated or unavailable positional information.",  a **Geofencing[Region, Location]** whose purpose is to "Allow users to define geographical boundaries and consistently determine whether locations fall within them, preventing incorrect or inconsistent classification of locations across geographical areas.", and a **MapLayering[Item, Geometry]** concept whose purpose is to "Allow users to explore and compare geographically distributed information by organizing it into independently manageable layers on a common map, preventing spatial relationships and patterns from being overlooked when information is examined separately.". If these concepts are not enough, suggest one more reusable concept that you think would be really useful to implement the desired functionalities, identifying its name, parameters, purpose, operational principle, and uses of that concept in other apps.

## Assistant

I would **keep your six concepts and consider adding a seventh, `TimeWindowing[Item]`**. Your existing concepts are sufficient to implement the requested functionalities, but there is an opportunity to separate a reusable behavior that currently falls implicitly under `FilteredSharing`.

#### 1. Assessment of your existing concepts

Having reviewed the [Nature Park Wildlife App requirements](https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7), I would assign responsibilities as follows.

| Concept | Responsibility in the nature park app |
| --- | --- |
| `ObservationLogging[Subject, Location]` | Record animal sightings with their location and timestamp, preserving them for longitudinal analysis. |
| `LocationTracking[Entity, Location]` | Maintain the current or last known position of each vehicle. |
| `Geofencing[Region, Location]` | Allow managers to define geographical regions and determine which vehicles and sightings fall within them. |
| `OccupancyMonitoring[Entity, Region]` | Define regional capacity limits, maintain vehicle counts and determine when regions reach capacity. |
| `FilteredSharing[Item, Audience]` | Restrict visitor access to sightings in overcrowded regions while preserving management access. |
| `MapLayering[Item, Geometry]` | Display sightings, vehicles, geographical regions and occupancy information together on a map. |

The requirement that deserves particular attention is **the automatic disappearance of sightings from the visitor map after 24 hours**.

Although this could be implemented as another condition of `FilteredSharing`, it represents a behavior with its own motivation and potential for reuse.

#### 2. Suggested additional concept

##### `TimeWindowing[Item]`

**Parameters**

| Parameter | Description |
| --- | --- |
| `Item` | The type of timestamped information whose inclusion in a time window is managed. |

The duration of the window is a configurable value of the concept. In the nature park application, this would be 24 hours.

**Purpose**

Allow users to maintain an automatically updated view of recent information, preventing outdated information from influencing current decisions while preserving historical records.

**Operational principle**

A user defines a time window of a given duration. Whenever an item is registered with a timestamp that falls within that window, it becomes part of the current view. As time progresses, items automatically leave the view when their timestamps fall outside the window. The original items remain available for historical consultation.

**Example in the nature park**

1. A visitor records a lion sighting on Monday at 10:00.
2. The sighting becomes eligible for display on the visitor map.
3. On Tuesday at 10:00, the sighting automatically leaves the current view.
4. Park management can still retrieve the sighting for historical analysis.

**Uses in other applications**

| Application | Application of the concept |
| --- | --- |
| **USGS Latest Earthquakes** | Displays earthquakes occurring within moving periods of one, seven or thirty days, with automatic updates and access to a historical catalogue. [earthquake.usgs.gov](https://earthquake.usgs.gov/earthquakes/map/) |
| **Grafana** | Allows users to configure automatically refreshed dashboards showing measurements from the last hour, six hours or 24 hours. [Grafana Labs](https://grafana.com/docs/learning-paths/visualization-metrics/time-range-refresh/) |
| **NASA FIRMS** | Provides regularly updated information about recent fire detections over different time windows alongside archived data. [Earthdata Forum](https://forum.earthdata.nasa.gov/viewtopic.php?t=5161) |

#### 3. Why separate it from `FilteredSharing`?

Following Daniel Jackson's Concept Design approach, each concept should capture an independently understandable behavior motivated by a particular purpose. Generalization can reveal distinct activities that initially appeared to belong together. [6.1040 Software Design](https://61040.github.io/fa26/background/identifying-concepts/)

These two concepts address different problems.

|  | `FilteredSharing` | `TimeWindowing` |
| --- | --- | --- |
| **Central question** | Who is allowed to see this information? | Is this information still recent enough? |
| **Bad situation prevented** | Inappropriate disclosure | Reliance on outdated information |
| **Underlying behavior** | Conditional access | Automatic inclusion and expiration |
| **Park-specific reason for exclusion** | Regional overcrowding | Sighting older than 24 hours |

Both concepts can be used independently. A confidential document-sharing application might need `FilteredSharing` without `TimeWindowing`, while a public earthquake map might need `TimeWindowing` without audience restrictions.

#### 4. How the seven concepts work together

The visitor map would display a sighting when both conditions hold.

- `TimeWindowing` considers the sighting recent.
- `FilteredSharing` permits visitors to access the sighting.

For example, consider a region with a capacity of ten vehicles.

| Sighting age | Vehicles in region | Visible to visitors | Available to management |
| --- | --- | --- | --- |
| 2 hours | 8 | Yes | Yes |
| 2 hours | 10 | No | Yes |
| 2 hours | 12 | No | Yes |
| 26 hours | 8 | No | Yes |
| 26 hours | 12 | No | Yes |

I would assume that sightings become visible again when occupancy drops below the limit, provided they are still recent. The requirements leave this particular behavior unspecified.

Importantly, the relationship between regional occupancy and sighting visibility should be expressed through **synchronizations between concepts**. This preserves their independence, as advocated by Concept Design. [6.1040 Software Design](https://61040.github.io/fa26/background/identifying-concepts/)

**My recommendation is to adopt `TimeWindowing[Item]` as the seventh concept.** It captures a recognizable, reusable behavior with a distinct purpose and operational principle, while keeping temporal relevance, information disclosure and historical preservation independently manageable.
