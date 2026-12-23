# Astra · Run 2 · Step 5 · SelectiveSharing

GPT-6.3 Astra · [Original conversation](https://chatgpt.com/share/e/6b2acf6a-302c-832e-b624-070c37651845) · [Interaction index](../README.md)

## User

I would like to design a app for a nature park (see requirements at <https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7>) using Daniel Jackson's Concept Design theory, as introduced by his book "The Essence of Software". More specifically, I want to focus on the sharing spottings (minus notifications), park management and control center, and visitor overloading prevention functionalities (assume visitor is a vehicle). For the moment I would like to identify which concepts to use. More information about the process of identifying concepts be found at <https://61040.github.io/fa26/background/what-a-concept-is/> <https://61040.github.io/fa26/background/identifying-concepts/>. I am already thinking of using a **SmartCollection[Item]** concept whose purpose is to "Allow users to maintain an up-to-date collection of items satisfying specified criteria, preventing collections from becoming outdated or requiring continuous manual maintenance.", a <strong>LocationLogging[Subject]</strong>concept whose purpose is to "Allow users to keep a historical record of where and when subjects were observed, preventing information about previous observations from being lost as new observations are made.",  a <strong>OccupancyMonitoring[Occupant]</strong>concept whose purpose is to "Allow users to monitor the current occupancy of designated geographical areas against specified capacity limits, preventing overcrowding from going unnoticed.", and a **LiveLocationTracking[Subject]** whose purpose is to "Allow users to continuously follow the current geographical location of subjects, preventing decisions from being based on outdated location information or requiring repeated manual location updates.". If these concepts are not enough, suggest one more reusable concept that you think would be really useful to implement the desired functionalities, identifying its name, parameters, purpose, operational principle, and uses of that concept in other apps.

## Assistant

I would keep your four concepts and introduce one additional concept, **`SelectiveSharing[Item, Audience]`**.

The main gap I see in your current design concerns the distinction between **maintaining information and controlling its visibility**. This distinction is particularly important for the visitor overload prevention requirement.

#### 1. Assessment of your existing concepts

Based on the [Nature Park Wildlife App requirements](https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7), I would assign the following responsibilities.

| Concept instantiation | Responsibility |
| --- | --- |
| `LocationLogging[AnimalType]` | Register animal sightings with their geographical location and timestamp, preserving the complete historical record. |
| `SmartCollection[Sighting]` | Automatically maintain a collection of sightings recorded within the last 24 hours. |
| `LiveLocationTracking[Vehicle]` | Maintain the current geographical position of every vehicle in the park. |
| `OccupancyMonitoring[Vehicle]` | Allow management to define geographical regions, establish capacity limits and monitor vehicle occupancy in real time. |
| **`SelectiveSharing[Sighting, Audience]`** | Control which audiences can access particular sightings, allowing their visibility to change independently of their existence. |

Your four concepts could technically support the requirements through appropriate filtering and coordination. However, I would make sharing an explicit concept because it represents an independently useful behavior with its own purpose.

This follows Jackson's design approach, in which concepts embody purposeful, independently understandable behaviors that can be composed to provide more complex functionality. [6.1040 Software Design +1](https://61040.github.io/fa26/background/what-a-concept-is/)

#### 2. Proposed additional concept

##### `SelectiveSharing[Item, Audience]`

**Parameters**

| Parameter | Description |
| --- | --- |
| `Item` | The type of information or resource whose visibility can be controlled. |
| `Audience` | The type of individual or group with whom items can be shared. |

**Purpose**

Allow users to selectively make items available to particular audiences and subsequently withdraw that availability, preventing unintended disclosure of information or the need to delete items to restrict access.

**Operational principle**

> A user shares an item with one or more audiences. Members of those audiences can subsequently access the item. The user can later withdraw the item from a particular audience, making it inaccessible to that audience while preserving the original item and its availability to other authorized audiences. The user can share the item again at a later time.

The withdrawal of access is central to the operational principle because it directly supports the concept's purpose. This is consistent with the identification guidelines, which explicitly allow negative actions in an operational principle when they contribute to its purpose. [6.1040 Software Design](https://61040.github.io/fa26/background/identifying-concepts/)

##### Uses in other applications

| Application | Example instantiation | Application of the concept |
| --- | --- | --- |
| Google Drive | `SelectiveSharing[File, UserGroup]` | A file owner shares a document with particular groups and can subsequently revoke access without deleting the document. [Google Workspace Learning Center](https://support.google.com/a/users/answer/9310248?hl=en) |
| Google Photos | `SelectiveSharing[Photo, AlbumMembers]` | A user makes photographs available through a shared album and can remove them from that album while retaining them in their personal library. [Google Photos Help](https://support.google.com/photos/answer/6131416?hl=en-en) |
| eBird | `SelectiveSharing[Observation, Audience]` | Detailed observations of sensitive species are restricted in public outputs while remaining available to reviewers and qualified researchers. [support.ebird.org](https://support.ebird.org/en/support/solutions/articles/48000803210-sensitive-species-in-ebird) |

**eBird is a particularly interesting precedent** because it addresses a closely related conservation problem by controlling access to wildlife observations.

#### 3. Application to the nature park

The proposed concept would be instantiated as `SelectiveSharing[Sighting, Audience]`, with two relevant audiences.

- **Visitors** have access to eligible recent sightings.
- **Park management** has access to all sightings, including those withheld from visitors.

Consider the following scenario, in which a region has a maximum capacity of ten vehicles.

| Event | Visitor visibility | Management visibility | Historical record |
| --- | --- | --- | --- |
| A lion is spotted while there are nine vehicles in the region. | Visible | Visible | Preserved |
| A tenth vehicle enters the region. | Hidden | Visible | Preserved |
| A leopard is spotted in the same region. | Hidden | Visible | Preserved |
| One vehicle leaves the region. | Visible again | Visible | Preserved |
| The sightings become more than 24 hours old. | Hidden | Available in history | Preserved |

I have assumed that sightings become visible again when occupancy drops below the limit, provided they are still less than 24 hours old. The requirements leave this behavior unspecified.

#### 4. Why separate `SelectiveSharing` from `SmartCollection`?

This is the most important design consideration in my recommendation.

The two concepts answer different questions.

| Concept | Question |
| --- | --- |
| `SmartCollection[Item]` | Which items currently satisfy the specified criteria? |
| `SelectiveSharing[Item, Audience]` | Who is currently allowed to access a particular item? |

A sighting can still belong to the collection of sightings from the last 24 hours while being temporarily inaccessible to visitors.

I would therefore express the park-specific behavior through **synchronizations between concepts**:

- When a sighting is registered, preserve it in the historical log and make it available to management.
- When a sighting belongs to the recent collection and its region is below capacity, share it with visitors.
- When a region reaches capacity, withdraw all its sightings from visitors.
- When a region falls below capacity, restore visitor access to its eligible sightings.
- When a sighting leaves the recent collection, withdraw visitor access.

This keeps `SelectiveSharing` independent of geographical regions, occupancy limits, animals and time windows. Similarly, `OccupancyMonitoring` remains independent of the consequences of reaching a capacity limit.

That independence is precisely what makes the five concepts reusable and allows the park's overload prevention policy to evolve without requiring changes to their individual purposes or operational principles.
