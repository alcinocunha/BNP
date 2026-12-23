# Astra · Run 2 · Step 2 · LocationLogging

GPT-6.3 Astra · [Original conversation](https://chatgpt.com/share/e/6b2a3da3-95a4-832d-a097-41669dd68667) · [Interaction index](../README.md)

## User

I would like to design a app for a nature park (see requirements at <https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7>) using Daniel Jackson's Concept Design theory, as introduced by his book "The Essence of Software". More specifically, I want to focus on the sharing spottings (minus notifications), park management and control center, and visitor overloading prevention functionalities (assume visitor is a vehicle). For the moment I would like to identify which concepts to use. More information about the process of identifying concepts be found at <https://61040.github.io/fa26/background/what-a-concept-is/> <https://61040.github.io/fa26/background/identifying-concepts/>. I am already thinking of using a **SmartCollection[Item]** concept whose purpose is to "Allow users to maintain an up-to-date collection of items satisfying specified criteria, preventing collections from becoming outdated or requiring continuous manual maintenance.". If this concept is not enough, suggest one more reusable concept that you think would be really useful to implement the desired functionalities, identifying its name, parameters, purpose, operational principle, and uses of that concept in other apps.

## Assistant

I would keep **`SmartCollection[Item]`** and complement it with **`LocationLogging[Subject]`**.

Your proposed concept is particularly useful because many of the park's requirements involve maintaining collections whose membership changes over time. However, it assumes that the items and their associated information already exist.

The missing behavior is the ability to record and preserve observations of subjects in space and time.

Following Daniel Jackson's approach, these two behaviors have independent purposes and can be designed, understood and reused separately. [6.1040 Software Design +1](https://61040.github.io/fa26/background/what-a-concept-is/)

#### 1. Proposed concept

##### `LocationLogging[Subject]`

**Parameters**

- `Subject` — the type of thing whose presence at a particular location is recorded.

Location and time are standard values associated with each observation.

**Purpose**

Allow users to keep a historical record of where and when subjects were observed, preventing information about previous observations from being lost as new observations are made.

**Operational principle**

A user or device records the observation of a subject at a particular location and time. Later, another observation of the same subject is recorded at a different location and time. Users can retrieve both observations in chronological order, as well as determine the most recently reported location of that subject.

**Uses in other applications**

| Application | Use of the concept |
| --- | --- |
| **iNaturalist** | Records observations of organisms along with their geographical location and observation time. [help.inaturalist.org](https://help.inaturalist.org/en/support/solutions/articles/151000192921-how-to-make-an-observation) |
| **MyGeotab** | Records vehicle locations, allowing fleet managers to inspect current positions and historical activity within geographical areas. [Geotab Support Center +1](https://support.geotab.com/help/mygeotab/fleet-activity/map/area-activity) |
| **ArcGIS Field Maps** | Records the geographical positions of mobile workers, supporting access to their last known locations and historical tracks. [Documentation](https://doc.arcgis.com/en/field-maps/12.1/prepare-maps/enable-location-sharing.htm) |

#### 2. Application to the nature park

I would instantiate the proposed concept twice.

| Concept instance | Responsibility |
| --- | --- |
| `LocationLogging[AnimalType]` | Record animal spottings, including their location and timestamp, preserving the longitudinal data required by park management. |
| `LocationLogging[Vehicle]` | Record vehicle positions as they move through the park, allowing their latest reported positions to be determined. |

Using `AnimalType` avoids assuming that visitors can uniquely identify individual animals.

For vehicles, the park only requires current positions, so retaining their complete movement history would be an optional design decision.

#### 3. Combining both concepts

The two concepts could support the [nature park requirements](https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7) as follows.

| Functionality | `LocationLogging` | `SmartCollection` |
| --- | --- | --- |
| Sharing spottings | Records each animal observation. | Maintains the collection of spottings from the last 24 hours that are eligible for sharing. |
| Control centre | Provides animal observations and the latest vehicle positions. | Maintains collections of vehicles currently inside the park and its regions. |
| Longitudinal data | Preserves historical animal observations. | Allows management to maintain collections satisfying particular research criteria. |
| Visitor overload prevention | Provides the geographical positions of vehicles and spottings. | Maintains the vehicles inside each region and excludes spottings from regions that have reached their capacity. |

For example, consider the following smart collections.

##### `SmartCollection[Vehicle]` — Vehicles inside a region

Park management draws a region and specifies its maximum capacity.

The collection criterion is:

```math
VehiclesIn(R)=\{v\mid latestPosition(v)\in R\}
```

The size of this collection provides the real-time occupancy of the region, counting each vehicle once.

##### `SmartCollection[Spotting]` — Shareable spottings

A spotting belongs to this collection whenever both conditions hold.

- It occurred within the last 24 hours.
- Its location does not belong to any region whose vehicle count has reached or exceeded its maximum capacity.

Suppose a region has a maximum capacity of 10 vehicles. When the tenth vehicle enters, all spottings in that region disappear from the visitors' collection, while remaining available to park management.

I would assume that once occupancy falls below the limit, those spottings become visible again if they are still within the 24-hour window. The requirements leave this particular behavior unspecified.

#### 4. Why these concepts belong together

The distinction between their purposes is particularly valuable from a Concept Design perspective.

| Concept | Fundamental question |
| --- | --- |
| `LocationLogging[Subject]` | What was observed, where and when? |
| `SmartCollection[Item]` | Which items currently satisfy my criteria? |

Neither concept needs to know about the existence of the other. Their coordination can be expressed through synchronizations and the application-specific collection criteria.

I would therefore start with these two concepts. They provide a reusable foundation for all three requested functionalities, while leaving map presentation, region definition and capacity policies open for further conceptual refinement.
