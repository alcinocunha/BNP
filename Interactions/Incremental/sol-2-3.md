# Sol · Run 2 · Step 3 · LocationTracking

GPT-6.1 Sol · [Original conversation](https://chatgpt.com/share/e/6b2a32c7-3870-8325-a980-14b2ce46f707) · [Interaction index](../README.md)

## User

I would like to design a app for a nature park (see requirements at <https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7>) using Daniel Jackson's Concept Design theory, as introduced by his book "The Essence of Software". More specifically, I want to focus on the sharing spottings (minus notifications), park management and control center, and visitor overloading prevention functionalities (assume visitor is a vehicle). For the moment I would like to identify which concepts to use. More information about the process of identifying concepts be found at <https://61040.github.io/fa26/background/what-a-concept-is/> <https://61040.github.io/fa26/background/identifying-concepts/>. I already thinking of using a <strong>GeolocatedReporting[Source, Subject]</strong>concept whose purpose is to "Make observations available as a shared history, allowing others to discover what was reported, where, and when." and a <strong>RegionalOccupancy[Entity]</strong>whose purpose is to "Enable operators to recognize when geographic regions have reached their occupancy limits, so they can respond to crowding.". If these concepts are not enough, suggest one more reusable concept that you think would be really useful to implement the desired functionalities, identifying its name, parameters, purpose, operational principle, and uses of that concept in other apps.

## Assistant

I would **keep your two concepts and add `LocationTracking[Entity]`**. The missing behavior is knowing each vehicle’s latest position, even when nobody in it reports an animal sighting.

This gives three distinct purposes:

| Concept | Question it answers |
| --- | --- |
| `GeolocatedReporting[Source, Subject]` | What was observed, where, and when? |
| `LocationTracking[Entity]` | Where was each tracked entity most recently located? |
| `RegionalOccupancy[Entity]` | How many entities occupy each region, and has its limit been reached? |

Separating these behaviors follows the guidance’s emphasis on independently useful concepts that work together through coordination. The distinction rests on their purposes, despite their shared use of geographic information. [6.1040 Software Design](https://61040.github.io/fa26/background/identifying-concepts/)

**Name and parameters:** `LocationTracking[Entity]`

`Entity` is the kind of identifiable thing being tracked: a vehicle, person, device, or shipment. For this application, instantiate it as `LocationTracking[Vehicle]`. Coordinates and timestamps are ordinary values used by the concept; they need not be type parameters.

**Purpose:** “Enable observers to locate moving entities using their most recently reported positions.”

**Operational principle:** An entity begins being tracked, and its position is recorded. As further position updates arrive, newer observations replace its current recorded position. An observer can look up the entity and obtain its latest known position and the time it was observed. This continues independently of whether the entity produces any other reports; tracking can subsequently be ended.

For example, a vehicle moves from location A to B without anyone reporting an animal. The control centre’s vehicle marker moves to B, while previously recorded animal sightings remain at their original locations.

The timestamp matters: a last known position should not silently be presented as a fresh observation. Losing updates also does not establish that a vehicle has left the park.

**Uses in other apps:** These are examples of the same recognizable behavior, rather than claims about their internal software decomposition.

| App | Instantiation and use |
| --- | --- |
| Uber | `LocationTracking[Vehicle]`: riders follow their approaching driver on a map. [uber.com](https://www.uber.com/pt/en/ride/how-it-works/) |
| Apple Find My | `LocationTracking[Device]`: users locate devices and can see a last known location when a current one is unavailable. [Apple Support (UK)](https://support.apple.com/en-gb/104978) |

For the park, I would coordinate the three concepts as follows:

1. **Record sightings:** Instantiate `GeolocatedReporting[Reporter, AnimalType]`. Preserve every sighting with its observation time and location for longitudinal analysis. The 24-hour restriction applies to the visitor view, rather than the stored history.
2. **Locate vehicles:** Feed position updates into `LocationTracking[Vehicle]`. Use one vehicle identity across its associated phones, so several passengers do not create several counted visitors.
3. **Maintain occupancy:** Let operators define regions and capacities in `RegionalOccupancy[Vehicle]`. Coordinate location updates with regional membership changes. Count distinct vehicles, and consider a region full when `occupancy >= capacity`. Redrawing a region must also update its membership.
4. **Compose the displays:** The control centre combines sightings, vehicle positions, and regional counts. The visitor map shows only sightings from the last 24 hours whose locations are outside every currently full region. Suppressed sightings remain available in management’s history.

The suppression rule belongs in the **application’s coordination**, so neither reporting nor tracking needs to know about park crowding.

One policy remains unspecified in the requirements: what happens when occupancy falls below the limit. I would initially choose **current visibility**: hide both existing and new sightings while their region is full, then allow still-recent sightings to reappear when it is below capacity. That is a proposed interpretation to record explicitly during design.
