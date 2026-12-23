# Astra · Run 1 · Step 7 · RollingWindow

GPT-6.3 Astra · [Original conversation](https://chatgpt.com/share/e/6b23b66e-b858-8331-99e4-5ce40737c9b0) · [Interaction index](../README.md)

## User

I would like to design a app for a nature park (see requirements at <https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7>) using Daniel Jackson's Concept Design theory, as introduced by his book "The Essence of Software". More specifically, I want to focus on the sharing spottings (minus notifications), park management and control center, and visitor overloading prevention functionalities (assume visitor is a vehicle). For the moment I would like to identify which concepts to use. More information about the process of identifying concepts be found at <https://61040.github.io/fa26/background/what-a-concept-is/> <https://61040.github.io/fa26/background/identifying-concepts/>. I already thinking of using a OccupancyMonitoring[Zone, Occupant] concept whose purpose is to "Enable operators to determine how many occupants are currently present in a zone and whether its capacity has been reached, helping prevent overcrowding.", a concept ObservationSharing[Reporter, Subject, Location] whose purpose is to "Enable people to benefit from observations made by others by sharing what was observed, where and when, preventing potentially useful information from remaining known only to those who witnessed it.", a concept LocationTracking[Entity, Location] whose purpose is to "Enable people to determine the current or most recently known location of moving entities, preventing uncertainty about their whereabouts as they move.", a concept Geofencing[Location] whose purpose is to "Enable people to determine consistently whether locations fall within geographical areas of interest, preventing uncertainty and inconsistent decisions about which areas contain them.", a SelectivePublishing[Item, Audience] whose purpose is to "Enable publishers to control which audiences can access particular items of information, preventing their inappropriate disclosure while preserving their availability to other audiences.", and a HistoryKeeping[Subject, Event] whose purpose is to "Enable people to examine what has happened to or concerning a subject over time, preventing the loss of historical information needed to understand past occurrences and identify patterns or changes.". If these concepts are not enough, suggest one more reusable concept that you think would be really useful to implement the desired functionalities, identifying its name, parameters, purpose, operational principle, and uses of that concept in other apps.

## Assistant

I would keep your six concepts and suggest adding one more: **`RollingWindow[Event]`**.

After reviewing the [Nature Park Wildlife App requirements](https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7), I think the main behavior missing from your current conceptualization is the automatic disappearance of sightings from the visitor map after 24 hours, while preserving them for historical analysis.

#### 1. Proposed concept

##### `RollingWindow[Event]`

**Parameters**

| Parameter | Description |
| --- | --- |
| `Event` | The type of occurrence whose temporal relevance is being maintained. |

The window duration is a configurable value, such as 24 hours, rather than a type parameter.

**Purpose**

> Enable people to access a continuously updated collection of recent events, preventing outdated information from influencing decisions that depend on current circumstances.

**Operational principle**

> A user establishes a time window of a given duration. When an event is recorded with its occurrence time, it becomes part of the window if it occurred within that duration. As time passes, events automatically leave the window when they become older than the specified duration, without requiring anyone to remove them manually or destroying the underlying information.

**Uses in other applications**

| Application | Instantiation | Usage |
| --- | --- | --- |
| USGS Latest Earthquakes | `RollingWindow[Earthquake]` | Displays earthquakes occurring within the past day, seven days or thirty days, with automatic updates. [earthquake.usgs.gov](https://earthquake.usgs.gov/earthquakes/map/?about=true&help=missing) |
| NASA FIRMS | `RollingWindow[FireDetection]` | Provides recent fire detections from the last 24 hours, 48 hours or seven days, alongside historical archives. [firms.modaps.eosdis.nasa.gov](https://firms.modaps.eosdis.nasa.gov/content/active_fire/) |
| Google Analytics | `RollingWindow[UserActivity]` | Displays activity and event counts during the preceding 30 minutes. [Analytics Help](https://support.google.com/analytics/answer/9322688?hl=en) |

#### 2. Why it deserves to be an independent concept

According to Jackson's concept design approach, a concept should embody an independently understandable behavior with a clear purpose, which can be generalized and reused across applications. [6.1040 Software Design +1](https://61040.github.io/fa26/background/what-a-concept-is/)

Consider the following distinction between three of your existing concepts and the proposed one.

| Concept | Question it answers |
| --- | --- |
| `ObservationSharing` | What has been observed, where and when? |
| `SelectivePublishing` | Who is allowed to access this information? |
| `HistoryKeeping` | What has happened over time? |
| **`RollingWindow`** | Which events are still recent enough to be considered relevant? |

These responsibilities can evolve independently. For example, park management could change the visibility period from 24 to 12 hours without changing how observations are reported, how audiences are selected or how historical information is retained.

Although the 24-hour requirement could technically be implemented as a query over `HistoryKeeping`, I would favor making it a separate concept because it captures a distinct, reusable behavior.

#### 3. Application to the nature park

The resulting set of concept instantiations would be:

| Concept instantiation | Responsibility |
| --- | --- |
| `ObservationSharing[Reporter, AnimalType, GPSLocation]` | Report and share animal sightings. |
| `LocationTracking[Vehicle, GPSLocation]` | Maintain the latest known position of each vehicle. |
| `Geofencing[GPSLocation]` | Define geographical regions and determine whether locations belong to them. |
| `OccupancyMonitoring[Region, Vehicle]` | Maintain vehicle counts and determine whether regional capacity has been reached. |
| `SelectivePublishing[Sighting, Audience]` | Control the availability of sightings to visitors and park management. |
| `HistoryKeeping[AnimalType, Sighting]` | Preserve sightings for longitudinal analysis of animal populations. |
| **`RollingWindow[Sighting]`** | Maintain the collection of sightings from the preceding 24 hours. |

##### Example of their composition

Suppose a visitor spots a lion at 10:00 on Monday in a region with a capacity of ten vehicles.

| Time | Behavior |
| --- | --- |
| Monday, 10:00 | The sighting is reported, archived and included in the rolling window. Nine vehicles are present, so visitors can see it. |
| Monday, 10:30 | A tenth vehicle enters the region. All sightings in that region become unavailable to visitors. |
| Monday, 11:00 | A vehicle leaves. The lion sighting becomes available again because it is still within the rolling window. |
| Tuesday, 10:00 | The sighting leaves the rolling window and disappears from the visitor map. |
| Tuesday, 10:01 | Park management can still retrieve the sighting from the historical archive. |

Here, I am assuming that sightings become visible again when occupancy drops below capacity, since the requirements do not explicitly specify this behavior.

#### 4. A note on visitor overload prevention

I would avoid introducing a separate `OverloadPrevention` concept at this stage. The required behavior can be achieved through **synchronizations between existing concepts**.

- `LocationTracking` and `Geofencing` establish which vehicles are inside each region.
- `OccupancyMonitoring` determines whether a region has reached its limit.
- `SelectivePublishing` restricts visitor access to sightings located inside any full region.
- `HistoryKeeping` continues recording every sighting regardless of its publication status.

This preserves the independence of the concepts, consistent with Jackson's approach to composition. [6.1040 Software Design](https://61040.github.io/fa26/background/identifying-concepts/)

The requirements seek to discourage overcrowding by withholding information. They do not require the application to physically prevent vehicles from entering a region.

**My recommendation is therefore to proceed with these seven concepts.** They provide a coherent conceptual decomposition of the three requested functionalities, with each concept having a distinct purpose and potential for reuse outside the nature park domain.
