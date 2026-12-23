# Astra · Run 2 · Step 4 · LiveLocationTracking

GPT-6.3 Astra · [Original conversation](https://chatgpt.com/share/e/6b2a3fdd-933c-8332-be51-3c91b666247c) · [Interaction index](../README.md)

## User

I would like to design a app for a nature park (see requirements at <https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7>) using Daniel Jackson's Concept Design theory, as introduced by his book "The Essence of Software". More specifically, I want to focus on the sharing spottings (minus notifications), park management and control center, and visitor overloading prevention functionalities (assume visitor is a vehicle). For the moment I would like to identify which concepts to use. More information about the process of identifying concepts be found at <https://61040.github.io/fa26/background/what-a-concept-is/> <https://61040.github.io/fa26/background/identifying-concepts/>. I am already thinking of using a **SmartCollection[Item]** concept whose purpose is to "Allow users to maintain an up-to-date collection of items satisfying specified criteria, preventing collections from becoming outdated or requiring continuous manual maintenance.", a <strong>LocationLogging[Subject]</strong>concept whose purpose is to "Allow users to keep a historical record of where and when subjects were observed, preventing information about previous observations from being lost as new observations are made.", and a <strong>OccupancyMonitoring[Occupant]</strong>concept whose purpose is to "Allow users to monitor the current occupancy of designated geographical areas against specified capacity limits, preventing overcrowding from going unnoticed.". If these concepts are not enough, suggest one more reusable concept that you think would be really useful to implement the desired functionalities, identifying its name, parameters, purpose, operational principle, and uses of that concept in other apps.

## Assistant

I would keep your three concepts and introduce one additional concept, **`LiveLocationTracking[Subject]`**, to support the real-time tracking of vehicles in the park.

Having reviewed the [Nature Park Wildlife App requirements](https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7), I think this provides a good separation of responsibilities while preserving the independence and reusability advocated by Daniel Jackson's Concept Design methodology. [6.1040 Software Design +1](https://61040.github.io/fa26/background/what-a-concept-is/)

#### 1. Suggested additional concept

##### `LiveLocationTracking[Subject]`

**Parameters**

- `Subject` — The type of entity whose current geographical location is tracked, such as a vehicle, person, animal or package.

**Purpose**

Allow users to continuously follow the current geographical location of subjects, preventing decisions from being based on outdated location information or requiring repeated manual location updates.

**Operational principle**

When tracking of a subject begins, its current geographical location becomes available to users. As the subject moves, its reported location is automatically updated, replacing its previously reported location. Users can consult the subject's most recent location and the time of its last update. When tracking ends, the subject is no longer presented as being actively tracked.

**Uses in other applications**

| Application | Instantiation | Usage |
| --- | --- | --- |
| Google Maps | `LiveLocationTracking[Person]` | Follow another person's location in real time for a specified duration. [Google Maps Help](https://support.google.com/maps/answer/15437054?co=GENIE.Platform%3DAndroid&hl=en) |
| Uber | `LiveLocationTracking[Vehicle]` | Follow the current location of a vehicle during a trip. [Uber Help](https://help.uber.com/riders/article/sharing-eta-and-trip-status?nodeId=20e8c951-36ac-450a-90aa-738d467d023a) |
| Apple Find My | `LiveLocationTracking[Person]` | Follow the changing location of friends and family members. [Apple Support](https://support.apple.com/en-us/105104) |
| Transit | `LiveLocationTracking[Vehicle]` | Follow the real-time positions of buses and trains. [Transit Support](https://help.transitapp.com/article/91-what-is-go-crowdsourcing) |

#### 2. Why introduce a separate concept?

At first glance, `LocationLogging` might appear sufficient to implement vehicle tracking. However, the two concepts have distinct purposes and consequently different behavioral expectations.

| Aspect | `LocationLogging` | `LiveLocationTracking` |
| --- | --- | --- |
| Fundamental question | Where has the subject been observed? | Where is the subject now? |
| Primary purpose | Historical preservation | Real-time awareness |
| New location update | Adds an observation | Replaces the current position |
| Historical information | Essential | Unnecessary for its purpose |
| Park application | Animal sightings | Vehicle positions |

Their independence is particularly valuable in this application. Park management explicitly requires longitudinal data about animal sightings, whereas the requirements only call for the current positions of vehicles.

Introducing a separate concept also allows the application to track vehicles without unnecessarily retaining their entire movement history.

Similarly, `OccupancyMonitoring` has a distinct purpose. A vehicle can move within a region, changing its geographical position without changing that region's occupancy.

This follows Jackson's recommendation to separate behaviors that serve different purposes, even when their underlying mechanisms appear similar. [6.1040 Software Design](https://61040.github.io/fa26/background/identifying-concepts/)

#### 3. Proposed set of concepts

I would therefore adopt the following four concepts.

| Concept instantiation | Responsibility in the nature park |
| --- | --- |
| `LocationLogging[AnimalType]` | Record every animal sighting, together with its geographical location and timestamp, preserving the complete history. |
| `LiveLocationTracking[Vehicle]` | Maintain the current geographical position of every vehicle being tracked in the park. |
| `OccupancyMonitoring[Vehicle]` | Allow management to define geographical regions, establish capacity limits and monitor the number of distinct vehicles inside each region. |
| `SmartCollection[Sighting]` | Maintain an automatically updated collection of sightings eligible for display to visitors. |

I have assumed that sightings identify animal types, such as lions or elephants, since the requirements do not demand identification of individual animals.

#### 4. How the concepts work together

An important benefit of Concept Design is that application-specific behavior can emerge through **synchronizations between independent concepts**. [6.1040 Software Design](https://61040.github.io/fa26/background/identifying-concepts/)

##### Sharing spottings

- A visitor reports an animal sighting.
- `LocationLogging` records the observation, including its GPS coordinates and timestamp.
- `SmartCollection` includes the sighting in the visitor-facing collection whenever it satisfies the visibility criteria.

##### Park management and control center

- `LocationLogging` provides the complete historical record of animal sightings.
- `LiveLocationTracking` provides the current positions of all vehicles.
- `OccupancyMonitoring` provides the current vehicle count and capacity limit of each designated region.

The control center combines this information in a single map.

##### Visitor overload prevention

When a vehicle's position changes, a synchronization updates its presence in the relevant monitored regions. Changes in regional occupancy subsequently cause the visitor-facing collection to be reevaluated.

The membership criterion for that collection can be expressed as follows.

> A sighting is visible to visitors if it occurred within the last 24 hours and every monitored region containing the sighting's location is below its capacity limit.

For example, consider a region with a capacity of 20 vehicles.

| Event | Occupancy | Visitor map | Management archive |
| --- | --- | --- | --- |
| A lion is spotted | 19/20 | Visible | Recorded |
| Another vehicle enters | 20/20 | Hidden | Preserved |
| An elephant is spotted | 20/20 | Hidden | Recorded |
| A vehicle leaves | 19/20 | Both sightings visible again, if recent | Preserved |
| A sighting becomes older than 24 hours | 19/20 | Expired | Preserved |

Here, I assume that suppression is temporary and that eligible sightings become visible again when occupancy drops below the limit. The requirements leave this particular behavior open to interpretation.

#### 5. Why I would stop at four concepts

I would avoid introducing a separate `VisitorOverloadPrevention` concept at this stage. Its desired behavior is already achievable through the composition of `OccupancyMonitoring` and `SmartCollection`.

Likewise, the control center's map is primarily a presentation of information maintained by the four concepts.

**The resulting design has four distinct purposes — preserving observations, tracking current positions, monitoring capacity and maintaining relevant collections.** Each can be understood, designed and reused independently of the nature park application.
