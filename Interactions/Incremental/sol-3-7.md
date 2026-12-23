# Sol · Run 3 · Step 7 · MapBrowsing

GPT-6.1 Sol · [Original conversation](https://chatgpt.com/share/e/6b2a3b3f-4ad0-832d-a7c2-dfaf6231989d) · [Interaction index](../README.md)

## User

I would like to design a app for a nature park (see requirements at <https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7>) using Daniel Jackson's Concept Design theory, as introduced by his book "The Essence of Software". More specifically, I want to focus on the sharing spottings (minus notifications), park management and control center, and visitor overloading prevention functionalities (assume visitor is a vehicle). For the moment I would like to identify which concepts to use. More information about the process of identifying concepts be found at <https://61040.github.io/fa26/background/what-a-concept-is/> <https://61040.github.io/fa26/background/identifying-concepts/>. I am already thinking of using a <strong>Geofencing[Entity]</strong>concept whose purpose is to "Let users determine which tracked entities are within designated geographic areas, avoiding the need to inspect individual positions manually.", a <strong>EventLogging[Event]</strong>concept whose purpose is to "Let users preserve and consult a history of occurrences, preventing past information from being lost when it ceases to be current.", a <strong>Publishing[Item]</strong>concept whose purpose is to "Let publishers make selected items available to readers and withdraw them without deleting the underlying records, preventing information from remaining publicly available simply because it must be retained.",  a **ThresholdMonitoring[Subject]** whose purpose is to "Let users determine when a monitored quantity has reached a chosen limit and when it returns below that limit, avoiding the need to compare changing values manually.",  a **LocationTracking[Entity]** concept whose purpose is to "Let users follow the latest known whereabouts of moving entities, avoiding repeated manual location checks and confusion about how recently a position was observed.", and a **Expiring[Item]** concept whose purpose is to "Let users give items a limited period of validity, preventing outdated items from continuing to be treated as current and avoiding the need to retire them manually.". If these concepts are not enough, suggest one more reusable concept that you think would be really useful to implement the desired functionalities, identifying its name, parameters, purpose, operational principle, and uses of that concept in other apps.

## Assistant

Your six concepts cover the core recording, tracking, freshness, and visibility rules. I would add **`MapBrowsing[Item]`** to make geographic exploration explicit in the design.

This is a proposed decomposition: the guidance calls for an independently understandable activity with a purpose and a characteristic scenario, rather than a concept for every entity or screen. [6.1040 Software Design +1](https://61040.github.io/fa26/background/what-a-concept-is/)

Your existing concepts fit the [park requirements](https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit) as follows:

| Functionality | Concepts and responsibilities |
| --- | --- |
| Sharing spottings | `EventLogging[Sighting]` preserves observations; `Publishing[Sighting]` controls visitor availability; `Expiring[Sighting]` limits currency to 24 hours. |
| Park management and control centre | `LocationTracking[Vehicle]` maintains current vehicle positions; `EventLogging[Sighting]` provides the longitudinal history. |
| Overload prevention | `Geofencing[Vehicle]` determines regional membership; its cardinality gives occupancy; `ThresholdMonitoring[Region]` detects capacity; synchronization with `Publishing[Sighting]` suppresses sharing. |

**Name and parameters:** `MapBrowsing[Item]`, where `Item` is the type of thing represented geographically. Each item has supplied geographic geometry—a point, line, or area—and information available for inspection. The concept does not need to understand what the item represents.

**Purpose:**<br>“Let users explore items by geographic position and inspect their details, avoiding the need to interpret coordinate lists and reconstruct spatial relationships manually.”

**Operational principle:**<br>“A provider places items at their geographic positions on a map. A reader pans and zooms to explore an area, sees the items situated there, and selects an item to inspect its information. When the provider updates an item’s position or information, its representation changes accordingly; removing it stops its representation from appearing.”

This principle describes a recognizable activity that can stand independently: it works with manually supplied, stationary items as well as changing ones. Its purpose concerns spatial understanding; deciding which items are available remains the responsibility of the surrounding application.

In your app, visitors would browse sighting items. The control centre would browse a combined item type containing sightings, vehicles, and regions, with occupancy included in region information.

**Uses in other apps:** These are examples of the behavior I am naming `MapBrowsing`, rather than claims about those products’ internal architecture.

| App | Reusable behavior |
| --- | --- |
| Airbnb | Readers explore accommodation listings geographically, move or zoom the map, and inspect listings. [airbnb.com](https://www.airbnb.com/help/article/252) |
| Google My Maps | Users represent geographic items as places, lines, and regions, then select them to inspect associated information. [My Maps Help +1](https://support.google.com/mymaps/answer/3024925?hl=en) |

To preserve the independence of your concepts, express the park-specific connections as **synchronizations**. Record every sighting regardless of publication. Set its expiry from observation time. Derive occupancy from distinct vehicles. When occupancy reaches the limit, withdraw affected sightings from visitor publication while retaining their records and management access.

One policy remains unspecified: what happens when occupancy falls below the limit. I would restore only sightings still within their original validity period, and only when no overlapping region containing the sighting remains full. That would be an explicit design choice.
