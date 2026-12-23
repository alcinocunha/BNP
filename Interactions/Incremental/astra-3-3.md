# Astra · Run 3 · Step 3 · ObservationLogging

GPT-6.3 Astra · [Original conversation](https://chatgpt.com/share/e/6b2a4711-8628-8333-8fca-ffdc400c031f) · [Interaction index](../README.md)

## User

I would like to design a app for a nature park (see requirements at <https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7>) using Daniel Jackson's Concept Design theory, as introduced by his book "The Essence of Software". More specifically, I want to focus on the sharing spottings (minus notifications), park management and control center, and visitor overloading prevention functionalities (assume visitor is a vehicle). For the moment I would like to identify which concepts to use. More information about the process of identifying concepts be found at <https://61040.github.io/fa26/background/what-a-concept-is/> <https://61040.github.io/fa26/background/identifying-concepts/>. I am already thinking of using a FilteredSharing[Item, Audience] concept whose purpose is to "Allow different audiences to access information according to predefined conditions, preventing inappropriate disclosure while preserving the original information." and a <strong>OccupancyMonitoring[Entity, Region]</strong>concept whose purpose is to "Allow managers to monitor the occupancy of designated regions against predefined capacity limits, preventing overcrowding from going unnoticed.". If these concepts are not enough, suggest one more reusable concept that you think would be really useful to implement the desired functionalities, identifying its name, parameters, purpose, operational principle, and uses of that concept in other apps.

## Assistant

I would keep both of your proposed concepts and introduce a third one, **`ObservationLogging[Subject, Location]`**.

After reviewing the [nature park requirements](https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7), I think there is an important responsibility that neither of your existing concepts explicitly addresses — recording observations and preserving their history for future consultation and analysis.

#### 1. Evaluating your existing concepts

Following Jackson’s Concept Design approach, each concept should embody an independently understandable behavior, have a clear purpose and remain reusable across applications. Concepts can then be composed to achieve more complex functionality. [6.1040 Software Design +1](https://61040.github.io/fa26/background/what-a-concept-is/)

| Requirement | Responsible concept |
| --- | --- |
| Register animal sightings with time and GPS coordinates | **Missing concept** |
| Display sightings from the last 24 hours | `FilteredSharing` |
| Define geographical regions and capacity limits | `OccupancyMonitoring` |
| Monitor vehicle positions and regional occupancy in real time | `OccupancyMonitoring` |
| Suppress sightings in overcrowded regions | Composition of `OccupancyMonitoring` and `FilteredSharing` |
| Allow park management to access all sightings | `FilteredSharing` |
| Maintain longitudinal data for wildlife monitoring | **Missing concept** |

Although your `FilteredSharing` concept explicitly mentions preserving original information, preserving information while filtering it and maintaining a historical record of observations serve two distinct purposes.

A useful test of independence is to imagine that the park decides to discontinue public sharing altogether. Park management would still benefit from recording animal sightings and studying them over time.

#### 2. Proposed additional concept

##### `ObservationLogging[Subject, Location]`

**Parameters**

| Parameter | Meaning | Nature park instantiation |
| --- | --- | --- |
| `Subject` | The type of thing being observed | `AnimalType` |
| `Location` | The type representing where an observation occurred | `GPSCoordinate` |

Time is an intrinsic part of the concept and can be represented using a standard `DateTime` type.

**Purpose**

> Allow users to record and subsequently retrieve observations of subjects across locations and time, preventing valuable historical information from being lost and enabling the identification of patterns over time.

**Operational principle**

> When a user observes a subject, they record an observation associated with a location and a timestamp. Subsequent observations of the same subject are recorded independently, preserving previous observations. Users can later retrieve observations concerning a particular subject, location or time interval to examine how occurrences vary over time.

**Example in the nature park**

1. A visitor spots a leopard near a watering hole at 09:00 and registers the observation.
2. Another visitor spots a leopard at the same location at 15:00.
3. Both observations are preserved independently.
4. Several months later, park management retrieves all leopard observations recorded near that watering hole to investigate changes in sighting patterns.

This behavior remains meaningful independently of whether observations are publicly shared, whether a region is overcrowded or whether the application displays a map.

##### Uses in other applications

| Application | Concept instantiation | Usage |
| --- | --- | --- |
| **iNaturalist** | `ObservationLogging[Organism, GeographicLocation]` | Users record encounters with organisms at particular times and locations and can subsequently search historical observations. [help.inaturalist.org +1](https://help.inaturalist.org/en/support/solutions/articles/151000169927-what-is-an-observation-%C2%A0) |
| **USGS Did You Feel It?** | `ObservationLogging[EarthquakeExperience, GeographicLocation]` | People report earthquake experiences, which are retained and made available through historical searches and geographical analysis. [earthquake.usgs.gov](https://earthquake.usgs.gov/data/dyfi/) |

These are examples of the recognizable behavior being reused, without assuming that either application internally implements Jackson's concept architecture.

#### 3. How the three concepts work together

I would instantiate the three concepts in the nature park application as follows.

| Concept | Responsibility |
| --- | --- |
| `ObservationLogging[AnimalType, GPSCoordinate]` | What has been observed, where and when? |
| `FilteredSharing[Observation, Audience]` | Who is allowed to see which observations? |
| `OccupancyMonitoring[Vehicle, GeographicRegion]` | How many vehicles are currently in each region, relative to its capacity? |

Consider a region with a maximum capacity of **10 vehicles**.

| Event | Observation logging | Occupancy monitoring | Filtered sharing |
| --- | --- | --- | --- |
| A lion is spotted while 8 vehicles are present | Records sighting | 8/10 | Visible to visitors and management |
| Two more vehicles enter | Unchanged | 10/10 | Sightings in the region become hidden from visitors |
| A leopard is spotted | Records sighting | 10/10 | Visible only to management |
| Three vehicles leave | Both sightings preserved | 7/10 | Both sightings become visible to visitors again, provided they are less than 24 hours old |
| More than 24 hours pass | Both sightings preserved | Unaffected | Both disappear from the visitor map |

Here, I assume that visibility is restored when occupancy falls below capacity, since the requirements do not explicitly specify what happens when overcrowding ends. I also assume that `OccupancyMonitoring` maintains the latest position of each vehicle, allowing the control center to display individual vehicle positions as well as aggregate counts.

An important aspect of this design is that **the overcrowding prevention rule belongs to the composition of the concepts**. `OccupancyMonitoring` does not need to know about animal sightings, and `FilteredSharing` does not need to understand vehicle counting. The application coordinates them through a synchronization that changes sharing eligibility when a region reaches or falls below its capacity.

This preserves the independence that Jackson emphasizes in Concept Design.

#### 4. Why I would choose this concept

`ObservationLogging` is particularly valuable because it separates three fundamentally different concerns.

- **Recording** preserves knowledge of past events.
- **Sharing** controls the disclosure of that knowledge.
- **Occupancy monitoring** maintains awareness of current conditions.

Each has an independent purpose, a recognizable operational principle and applications outside the nature park domain.

I would therefore consider these three concepts a strong starting point for the functionality you have selected, before proceeding to the detailed specification of their states, actions and synchronizations.
