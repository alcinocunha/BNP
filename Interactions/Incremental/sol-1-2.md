# Sol · Run 1 · Step 2 · OccupancyMonitoring

GPT-6.1 Sol · [Original conversation](https://chatgpt.com/share/e/6b23a72c-2724-832f-8b76-abdb085c9fa1) · [Interaction index](../README.md)

## User

I would like to design a app for a nature park (see requirements at <https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7>) using Daniel Jackson's Concept Design theory, as introduced by his book "The Essence of Software". More specifically, I want to focus on the sharing spottings (minus notifications), park management and control center, and visitor overloading prevention functionalities (assume visitor is a vehicle). For the moment I would like to identify which concepts to use. More information about the process of identifying concepts be found at <https://61040.github.io/fa26/background/what-a-concept-is/> <https://61040.github.io/fa26/background/identifying-concepts/>. I already thinking of using a GeolocatedReporting[Reporter, Subject, Location] concept whose purpose is to "Allow people to preserve observations and make them available to others, preventing useful information from being lost or remaining known only to the observer.". If this concept is not enough, suggest one more reusable concept that you think would be really useful to implement the desired functionalities, identifying its name, parameters, purpose, operational principle, and uses of that concept in other apps.

## Assistant

**I would keep `GeolocatedReporting` and add `OccupancyMonitoring[Entity, Location]`.** Your concept preserves observations; the additional concept addresses a different need: knowing how many vehicles currently occupy each region and whether its limit has been reached.

This follows the guidance’s approach: identify an independent behavior with a clear purpose, then generalize it beyond the motivating application. [6.1040 Software Design](https://61040.github.io/fa26/background/identifying-concepts/)

**Name and parameters:** `OccupancyMonitoring[Entity, Location]`

| Parameter | Meaning | Nature-park instance |
| --- | --- | --- |
| `Entity` | A distinct occupant whose position is tracked | A vehicle, counted once regardless of how many phones its passengers use |
| `Location` | A position supporting containment within a defined area | GPS coordinates |

Areas and their occupancy limits are managed within the concept.

**Purpose:** Allow operators to recognize when an area has reached its intended occupancy limit, preventing overcrowding from going unnoticed.

**Operational principle:** An operator defines an area and sets its occupancy limit. As position updates arrive for tracked entities, the concept maintains each entity’s latest position and the number of distinct entities inside the area. When that count reaches or exceeds the limit, the area is marked *at capacity*. When entities leave and the count falls below the limit, that status clears. Operators can inspect current positions, counts, and capacity status.

For example, an area with a limit of 20 becomes *at capacity* when its twentieth occupant enters and returns below capacity when the count falls to 19. This behavior makes sense independently of animals, sightings, or visitor maps.

The two concepts would support your selected [park requirements](https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0) as follows:

| Required behavior | Responsibility |
| --- | --- |
| Record an animal sighting with its time and location | `GeolocatedReporting` |
| Preserve sightings for longitudinal analysis | Retain the reporting history |
| Show current vehicle positions | `OccupancyMonitoring`, fed by regular vehicle GPS updates |
| Define regions, set limits, and show current vehicle counts | `OccupancyMonitoring` |
| Hide sightings in regions that have reached their limit | An application rule combining both concepts |

**Keep the sighting-visibility rule in the application’s composition.** `OccupancyMonitoring` should know nothing about animal reports, and `GeolocatedReporting` should know nothing about vehicle limits. This preserves the independence emphasized by the guidance. [6.1040 Software Design](https://61040.github.io/fa26/background/identifying-concepts/)

A suitable rule is:

> Show a sighting to visitors only while it is within the last 24 hours and no region containing its location is currently at capacity. Preserve the sighting in the management history regardless.

I recommend interpreting this as a current visibility filter: existing sightings also disappear when capacity is reached, and eligible sightings reappear when occupancy falls. That reopening behavior is a design choice to make explicit.

**Uses in other apps:** Existing analogues include Density’s displays, which show current occupancy and fullness relative to configured capacity, and VergeSense’s workplace platform, which provides live occupancy views and capacity-usage analysis. These illustrate the reusable behavior, with different sensing mechanisms. [Density +2](https://support.density.io/hc/en-us/articles/1260804543510-How-to-set-up-Directory-View-for-Display) The same concept could also support parking management or monitoring robot congestion in warehouse zones.
