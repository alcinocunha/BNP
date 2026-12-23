# Astra · Run 3 · Step 8 · Sufficient

GPT-6.3 Astra · [Original conversation](https://chatgpt.com/share/e/6b2a7ab5-a158-832f-b2e5-9a1e2a87eb9c) · [Interaction index](../README.md)

## User

I would like to design a app for a nature park (see requirements at <https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7>) using Daniel Jackson's Concept Design theory, as introduced by his book "The Essence of Software". More specifically, I want to focus on the sharing spottings (minus notifications), park management and control center, and visitor overloading prevention functionalities (assume visitor is a vehicle). For the moment I would like to identify which concepts to use. More information about the process of identifying concepts be found at <https://61040.github.io/fa26/background/what-a-concept-is/> <https://61040.github.io/fa26/background/identifying-concepts/>. I am already thinking of using a FilteredSharing[Item, Audience] concept whose purpose is to "Allow different audiences to access information according to predefined conditions, preventing inappropriate disclosure while preserving the original information.", a <strong>OccupancyMonitoring[Entity, Region]</strong>concept whose purpose is to "Allow managers to monitor the occupancy of designated regions against predefined capacity limits, preventing overcrowding from going unnoticed.",  a **ObservationLogging[Subject, Location]** whose purpose is to "Allow users to record and subsequently retrieve observations of subjects across locations and time, preventing valuable historical information from being lost and enabling the identification of patterns over time.",  a <strong>LocationTracking[Entity, Location]</strong>concept whose purpose is to "Allow users to determine the current or last known location of moving entities, preventing decisions from being based on outdated or unavailable positional information.",  a **Geofencing[Region, Location]** whose purpose is to "Allow users to define geographical boundaries and consistently determine whether locations fall within them, preventing incorrect or inconsistent classification of locations across geographical areas.",  a **MapLayering[Item, Geometry]** concept whose purpose is to "Allow users to explore and compare geographically distributed information by organizing it into independently manageable layers on a common map, preventing spatial relationships and patterns from being overlooked when information is examined separately.", and a <strong>TimeWindowing[Item]</strong>concept whose purpose is to "Allow users to maintain an automatically updated view of recent information, preventing outdated information from influencing current decisions while preserving historical records.". If these concepts are not enough, suggest one more reusable concept that you think would be really useful to implement the desired functionalities, identifying its name, parameters, purpose, operational principle, and uses of that concept in other apps.

## Assistant

#### 1. Are your seven concepts sufficient?

**Yes, I believe your seven concepts are sufficient to cover the three functionalities as currently specified.** However, I would consider an eighth concept to support the analysis of historical sightings.

According to the [Nature Park Wildlife App requirements](https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7), overcrowding prevention works by suppressing the sharing of sightings once a region reaches its capacity. The system does not explicitly have to prevent vehicles from entering that region.

This distinction is important because your existing concepts can implement that behaviour through **synchronizations**.

Following Jackson's Concept Design approach, each concept should capture an independently understandable behaviour with its own purpose, while application-specific behaviour emerges from their composition. [6.1040 Software Design +1](https://61040.github.io/fa26/background/what-a-concept-is/)

#### 2. Coverage of the requirements

The following table illustrates how I would instantiate your concepts.

| Concept | Responsibility in the nature park app |
| --- | --- |
| `ObservationLogging[AnimalType, GPSLocation]` | Record sightings with their location and timestamp and preserve them for historical consultation. |
| `LocationTracking[Vehicle, GPSLocation]` | Maintain the latest known position of each vehicle. |
| `Geofencing[Region, GPSLocation]` | Allow managers to define geographical regions and determine which vehicles and sightings fall within them. |
| `OccupancyMonitoring[Vehicle, Region]` | Maintain the number of distinct vehicles in each region and determine whether its capacity has been reached. |
| `FilteredSharing[Sighting, Audience]` | Control which sightings are accessible to visitors and park management. |
| `MapLayering[MapItem, Geometry]` | Display sightings, vehicles, region boundaries and occupancy information on a common map. |
| `TimeWindowing[Sighting]` | Maintain a continuously updated selection of sightings from the previous 24 hours. |

##### Concept participation by functionality

| Concept | Sharing spottings | Management and control centre | Overload prevention |
| --- | --- | --- | --- |
| `ObservationLogging` | ✓ | ✓ | ✓ |
| LocationTracking |  | ✓ | ✓ |
| Geofencing |  | ✓ | ✓ |
| OccupancyMonitoring |  | ✓ | ✓ |
| FilteredSharing | ✓ | ✓ | ✓ |
| MapLayering | ✓ | ✓ | ✓ |
| TimeWindowing | ✓ |  |  |

#### 3. My recommended additional concept

Although the existing concepts cover the explicit requirements, I see an opportunity to distinguish between **recording historical information** and **analysing historical information**.

Park management wants to use longitudinal data to monitor animal populations. Your ObservationLogging concept provides the necessary historical records, but you could introduce a separate concept that enables managers to systematically explore changes over time.

##### `TrendReporting[Event, Category]`

###### Parameters

| Parameter | Meaning | Nature park instantiation |
| --- | --- | --- |
| `Event` | A timestamped occurrence whose frequency can be analysed. | `Sighting` |
| `Category` | A classification used to group and compare events. | `AnimalType` |

###### Purpose

> Allow users to identify and compare changes in the frequency of events across categories and time periods, preventing significant trends and recurring patterns from going unnoticed in large collections of historical information.

###### Operational principle

> A user selects a collection of events, a time period, a grouping category and a time interval. The system groups the events according to their category and interval of occurrence and presents the resulting frequencies as comparable time series. The user can change the selected period, categories or interval to examine trends at different levels of detail.

###### Example in the nature park

Consider the instantiation `TrendReporting[Sighting, AnimalType]`.

1. A park manager selects sightings recorded during the previous year.
2. The manager selects lions, leopards and giraffes as the categories of interest.
3. The manager chooses a monthly reporting interval.
4. The system presents the number of sightings of each animal type per month.
5. The manager switches to a weekly interval to investigate a particular decrease in leopard sightings.

Importantly, this analysis would include sightings withheld from visitors because of overcrowding.

A decrease in reported sightings alone would not establish a decrease in animal population. Visitor activity, observation effort and repeated sightings of the same animal would also influence the results.

###### Uses in other applications

| Application | Possible instantiation | Application of the concept |
| --- | --- | --- |
| **eBird** | `TrendReporting[BirdObservation, BirdSpecies]` | Compare bird reporting frequencies across species, dates and years. [support.ebird.org](https://support.ebird.org/en/support/solutions/articles/48001255130-ebird-bar-charts-and-graphs) |
| **Amplitude** | `TrendReporting[UserEvent, ProductCategory]` | Compare event totals over time, grouped by product category. [Amplitude Docs](https://www.amplitude.com/docs/analytics/charts/metric-explorer/metric-explorer-build) |
| **PostHog** | `TrendReporting[Interaction, Feature]` | Investigate changes in feature usage and recurring behavioural patterns. [PostHog +1](https://posthog.com/docs/product-analytics/trends/overview) |

These are examples of equivalent behaviours in existing applications. The concept name and parameterizations are my proposed abstractions.

##### Why does it deserve to be a separate concept?

The three apparently related concepts address different problems.

| Concept | Question it answers | Problem it prevents |
| --- | --- | --- |
| `ObservationLogging` | What happened, where and when? | Loss of historical information. |
| `TimeWindowing` | Which events are still recent enough to be considered? | Decisions based on outdated information. |
| `TrendReporting` | How has the frequency of events changed over time? | Overlooking significant historical patterns. |

Each can be understood, designed and reused independently. This is consistent with Jackson's emphasis on concept independence and generalization. [6.1040 Software Design](https://61040.github.io/fa26/background/identifying-concepts/)

If you adopt `TrendReporting`, I would slightly refine the purpose of `ObservationLogging` to make the separation clearer.

> Allow users to record and subsequently retrieve observations of subjects across locations and time, preventing valuable historical information from being lost.

#### 4. How the concepts work together

I would implement the overload prevention functionality through synchronization between your existing concepts.

```mermaid
flowchart TD
    LT[LocationTracking] -->|Vehicle position| GF[Geofencing]
    GF -->|Region membership| OM[OccupancyMonitoring]
    OM -->|Capacity status| FS[FilteredSharing]

    OL[ObservationLogging] -->|Recorded sightings| TW[TimeWindowing]
    OL -->|Sighting locations| GF
    GF -->|Sighting regions| FS
    TW -->|Recent sightings| FS

    FS -->|Permitted sightings| VM[Visitor map]
    OL -->|All sightings| CM[Control centre map]
    LT -->|Vehicle positions| CM
    OM -->|Regional occupancy| CM
    OL -->|Historical sightings| TR[TrendReporting]
```

Both maps are constructed using `MapLayering`. The arrows represent application-level coordination between concepts.

For example, consider the following scenario.

1. Management defines a region with a capacity of 20 vehicles.
2. A visitor records a lion sighting while 19 vehicles occupy the region.
3. The sighting appears on the visitor map and is retained in the historical records.
4. Another vehicle enters the region, bringing its occupancy to 20.
5. Sightings within that region become inaccessible to all visitors.
6. Subsequent sightings continue to be recorded and remain available to management for historical analysis.

I would assume that once occupancy drops below 20, sightings that are still within the 24-hour window become visible again. The requirements leave this particular behaviour unspecified.

The important design decision here is that `OccupancyMonitoring` does not need to know about sightings, and `FilteredSharing` does not need to know about vehicles. The synchronization establishes the relationship between them.

#### 5. Final recommendation

I would retain your seven concepts and consider adding **`TrendReporting[Event, Category]`** if historical analysis is intended to be performed within the application.

I would also reserve the following behaviours for synchronizations:

- Suppressing sightings when regional capacity is reached.
- Restoring visibility when overcrowding subsides.
- Restricting the visitor map to sightings from the previous 24 hours.
- Preserving every sighting regardless of its visibility to visitors.

This gives you a collection of eight reusable concepts with distinct purposes, while keeping the nature-park-specific business rules in their composition.
