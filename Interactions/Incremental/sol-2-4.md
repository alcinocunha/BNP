# Sol · Run 2 · Step 4 · SelectiveSharing

GPT-6.1 Sol · [Original conversation](https://chatgpt.com/share/e/6b2a33a1-6aa0-8329-9504-6def4808925e) · [Interaction index](../README.md)

## User

I would like to design a app for a nature park (see requirements at <https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7>) using Daniel Jackson's Concept Design theory, as introduced by his book "The Essence of Software". More specifically, I want to focus on the sharing spottings (minus notifications), park management and control center, and visitor overloading prevention functionalities (assume visitor is a vehicle). For the moment I would like to identify which concepts to use. More information about the process of identifying concepts be found at <https://61040.github.io/fa26/background/what-a-concept-is/> <https://61040.github.io/fa26/background/identifying-concepts/>. I already thinking of using a <strong>GeolocatedReporting[Source, Subject]</strong>concept whose purpose is to "Make observations available as a shared history, allowing others to discover what was reported, where, and when.", a **RegionalOccupancy[Entity]concept** whose purpose is to "Enable operators to recognize when geographic regions have reached their occupancy limits, so they can respond to crowding.", and a <strong>LocationTracking[Entity]</strong>concept whose purpose is to "Enable observers to locate moving entities using their most recently reported positions.". If these concepts are not enough, suggest one more reusable concept that you think would be really useful to implement the desired functionalities, identifying its name, parameters, purpose, operational principle, and uses of that concept in other apps.

## Assistant

I recommend keeping your three concepts and adding **`SelectiveSharing[Item, Audience]`**.

The gap is the requirement to **withhold sightings from every visitor when a region reaches its limit, while retaining those sightings for park management**. Your concepts cover recording observations, locating vehicles, and recognizing crowding; selective disclosure deserves its own behavior.

**Proposed concept: `SelectiveSharing[Item, Audience]`**

| Parameter | Meaning | Use in the park app |
| --- | --- | --- |
| `Item` | An information item whose visibility can be controlled | A sighting report |
| `Audience` | A category or group of readers | Visitors; park management |

**Purpose:** “Enable information holders to share items with selected audiences and withdraw that access while preserving the information.”

**Operational principle:** An information holder shares an item with an audience. Members of that audience can then retrieve it. The holder can subsequently withdraw access from that audience, preventing further retrieval while preserving the item and access granted to other audiences. Access can later be granted again.

This is a reusable activity with its own purpose and recognizable action sequence. Its definition remains independent of animals, geographic regions, and occupancy limits. That follows the supplied guidance’s emphasis on independent concepts whose behaviors are coordinated through composition. [6.1040 Software Design](https://61040.github.io/fa26/background/identifying-concepts/)

**How the four concepts would work together**

| Concept | Responsibility |
| --- | --- |
| `GeolocatedReporting[Source, Subject]` | Record sightings with source, subject, location, and time; retain the longitudinal history. |
| `LocationTracking[Vehicle]` | Maintain each vehicle’s latest reported position. |
| `RegionalOccupancy[Vehicle]` | Let management define regions and limits; maintain distinct vehicle counts and identify regions at or above their limits. |
| `SelectiveSharing[Report, Audience]` | Determine which audiences may retrieve each retained sighting. |

The [park requirements](https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit) would then be realized through application-level coordination:

- **Record every sighting**, including sightings inside crowded regions. Give park management continued access to the complete history.
- Update regional membership from vehicle positions. Count each vehicle once per region, regardless of how many phones its occupants use.
- Make a report available to visitors only while it is within the last 24 hours and its reported location lies outside every region currently at or above its limit.
- When a region becomes full, withdraw visitor access to its existing sightings and withhold new ones. Management access continues.

For example, when a region reaches its limit of 20 vehicles, its recent lion sighting disappears from visitors’ maps but remains available in the control centre and longitudinal history.

I would assume that sightings can reappear when occupancy falls below the limit, provided they are still within the 24-hour window. The requirements leave that recovery behavior unspecified.

The occupancy conditions and 24-hour window belong in the **application’s synchronization rules**. Keeping them there allows `SelectiveSharing` to remain useful in unrelated applications.

**The same sharing behavior appears in other apps**

| App | Reusable behavior |
| --- | --- |
| Google Drive / Docs | Share a retained file with particular people or groups, then remove their access. [Google Drive Help](https://support.google.com/drive/answer/7166529?hl=en) |
| Flickr | Make photos visible to selected audiences—such as friends, family, or everyone—and subsequently change that visibility. [Flickr Help Center](https://www.flickrhelp.com/hc/en-us/articles/4404078163732-Change-your-privacy-settings) |

One boundary to preserve in your original design: the **24-hour map window should restrict visitor visibility, not delete reports from `GeolocatedReporting`**, because management needs the full history.
