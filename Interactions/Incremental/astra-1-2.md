# Astra · Run 1 · Step 2 · ObservationSharing

GPT-6.3 Astra · [Original conversation](https://chatgpt.com/share/e/6b23b02d-6d20-8331-bff4-ea9d90177ba2) · [Interaction index](../README.md)

> The shared conversation shows two successive replies to the same prompt.

## 1. User

I would like to design a app for a nature park (see requirements at <https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7>) using Daniel Jackson's Concept Design theory, as introduced by his book "The Essence of Software". More specifically, I want to focus on the sharing spottings (minus notifications), park management and control center, and visitor overloading prevention functionalities (assume visitor is a vehicle). For the moment I would like to identify which concepts to use. More information about the process of identifying concepts be found at <https://61040.github.io/fa26/background/what-a-concept-is/> <https://61040.github.io/fa26/background/identifying-concepts/>. I already thinking of using a OccupancyMonitoring[Zone, Occupant] concept whose purpose is to "Enable operators to determine how many occupants are currently present in a zone and whether its capacity has been reached, helping prevent overcrowding.". If this concept is not enough, suggest one more reusable concept that you think would be really useful to implement the desired functionalities, identifying its name, parameters, purpose, operational principle, and uses of that concept in other apps.

## 2. Assistant

Google Docs showed me only the case study title. Could you paste the three relevant sections, especially any rule for what happens when a zone fills up? I can still make a recommendation from your summary.

## 3. Assistant

I would keep your **`OccupancyMonitoring[Zone, Occupant]`** concept and introduce one additional concept, **`ObservationSharing[Reporter, Subject, Location]`**.

Your existing concept addresses an important part of park management and overcrowding prevention. However, sharing observations constitutes a separate activity with its own purpose and behavior.

For example, a vehicle might report three different animal sightings and subsequently leave the area. The three observations should remain available, while the vehicle should no longer contribute to the area's occupancy.

This distinction is consistent with Jackson's approach of identifying independently meaningful behaviors that can subsequently be composed. [6.1040 Software Design +1](https://61040.github.io/fa26/background/what-a-concept-is/)

*I could access both concept-design guides, but Google Docs only exposed the requirements document's title. The following proposal is therefore based on your description and a publicly available version of the wildlife park assignment.* [studeersnel.nl](https://www.studeersnel.nl/nl/document/technische-universiteit-eindhoven/advanced-software-engineering/assignment-1-2025-wildlife-spotting-in-bainomugisha-nature-park/131693862)

#### 1. Proposed concept

##### `ObservationSharing[Reporter, Subject, Location]`

**Purpose**

Enable people to benefit from observations made by others by sharing what was observed, where and when, preventing potentially useful information from remaining known only to those who witnessed it.

**Parameters**

| Parameter | Meaning | Nature park instantiation |
| --- | --- | --- |
| `Reporter` | An entity that contributes an observation | Vehicle |
| `Subject` | The type of thing observed | Animal species |
| `Location` | The place where the observation occurred | Geographic coordinates |

Time is an intrinsic property of an observation and can be represented using a standard timestamp type.

**Operational principle**

> A reporter observes a subject at a particular location and time and shares this observation. Other users can subsequently discover the observation when exploring a location or searching for that subject, and determine where and when it was observed.

**Example scenario**

A visitor spots a leopard near a river at 10:15 and shares the observation. At 10:25, another visitor exploring the area on the map discovers the leopard sighting and can assess its relevance based on its location and age.

No subscription or notification mechanism is required.

#### 2. Uses in other applications

The concept captures a recognizable activity that already exists across different application domains.

| Application | Reporter | Subject | Location | Use |
| --- | --- | --- | --- | --- |
| **iNaturalist** | Naturalist | Organism | Geographic coordinates | Share and explore observations of wildlife and plants. [help.inaturalist.org +1](https://help.inaturalist.org/en/support/solutions/articles/151000169927-what-is-an-observation-%C2%A0) |
| **eBird** | Birdwatcher | Bird species | Observation site | Discover recent bird sightings within a geographic area. [support.ebird.org](https://support.ebird.org/en/support/solutions/articles/48001255128-find-birds-with-ebird) |
| **Waze** | Driver | Road hazard | Road location | Share observations of accidents, obstacles and other road conditions. [Waze Help](https://support.google.com/waze/answer/13739290) |

Waze is particularly interesting because it demonstrates the concept's applicability outside wildlife observation.

#### 3. How the two concepts work together

For your nature park application, I would instantiate the concepts as follows.

- `OccupancyMonitoring[ParkZone, Vehicle]`
- `ObservationSharing[Vehicle, AnimalSpecies, Coordinates]`

| Functionality | OccupancyMonitoring | `ObservationSharing` |
| --- | --- | --- |
| Register animal spottings |  | ✓ |
| Share spottings on a map |  | ✓ |
| Monitor vehicle distribution | ✓ |  |
| Identify overcrowded zones | ✓ |  |
| Identify areas attracting visitors because of recent sightings | ✓ | ✓ |
| Reduce the risk of visitors congregating around popular sightings | ✓ | ✓ |

##### A possible synchronization

Suppose a park zone has a capacity of five vehicles.

1. A visitor reports a lion sighting in that zone.
2. Other visitors can discover the sighting on their maps.
3. Vehicles arrive, and the zone's occupancy reaches five.
4. The application temporarily hides the sighting's precise location from additional visitors while keeping it available to the control center.
5. When occupancy falls below capacity, the application makes the location available again, provided the sighting is still relevant.

This is a proposed park-specific policy. It illustrates how the two concepts can cooperate while preserving their independence.

ObservationSharing does not need to understand capacities or vehicles, and `OccupancyMonitoring` does not need to understand animals or sightings. The synchronization defines the relationship between them.

There is also a real-world precedent for controlling the visibility of observations. iNaturalist automatically obscures the locations of certain sensitive species to reduce risks associated with public disclosure. [help.inaturalist.org](https://help.inaturalist.org/en/support/solutions/articles/151000233080)

#### 4. Are these two concepts sufficient?

They provide a good starting point for the three functionalities you identified. However, there is an important distinction between **monitoring overcrowding, discouraging overcrowding and guaranteeing its prevention**.

Your existing concept supports monitoring. Its composition with `ObservationSharing` can help discourage overcrowding. Guaranteeing that capacity is never exceeded would require additional behavior governing admission.

For the current concept-identification exercise, I would prioritize **`ObservationSharing`** because it introduces a genuinely independent, reusable activity, covers an essential functionality that your existing concept cannot provide, and creates opportunities for addressing overcrowding through concept composition.
