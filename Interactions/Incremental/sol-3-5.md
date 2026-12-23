# Sol · Run 3 · Step 5 · LocationTracking

GPT-6.1 Sol · [Original conversation](https://chatgpt.com/share/e/6b2a39a4-5960-832d-b18c-93757675c904) · [Interaction index](../README.md)

## User

I would like to design a app for a nature park (see requirements at <https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7>) using Daniel Jackson's Concept Design theory, as introduced by his book "The Essence of Software". More specifically, I want to focus on the sharing spottings (minus notifications), park management and control center, and visitor overloading prevention functionalities (assume visitor is a vehicle). For the moment I would like to identify which concepts to use. More information about the process of identifying concepts be found at <https://61040.github.io/fa26/background/what-a-concept-is/> <https://61040.github.io/fa26/background/identifying-concepts/>. I am already thinking of using a <strong>Geofencing[Entity]</strong>concept whose purpose is to "Let users determine which tracked entities are within designated geographic areas, avoiding the need to inspect individual positions manually.", a <strong>EventLogging[Event]</strong>concept whose purpose is to "Let users preserve and consult a history of occurrences, preventing past information from being lost when it ceases to be current.", a <strong>Publishing[Item]</strong>concept whose purpose is to "Let publishers make selected items available to readers and withdraw them without deleting the underlying records, preventing information from remaining publicly available simply because it must be retained.", and a **ThresholdMonitoring[Subject]** whose purpose is to "Let users determine when a monitored quantity has reached a chosen limit and when it returns below that limit, avoiding the need to compare changing values manually.". If these concepts are not enough, suggest one more reusable concept that you think would be really useful to implement the desired functionalities, identifying its name, parameters, purpose, operational principle, and uses of that concept in other apps.

## Assistant

I recommend adding **`LocationTracking[Entity]`**. Your four concepts cover geographic membership, historical records, publication, and limits, but leave maintaining vehicles’ latest known positions implicit.

This recommendation assumes that `Geofencing` receives positions and determines regional membership. If you already intend it to maintain live positions too, this would be a decision to separate those responsibilities.

**Name and parameter:** `LocationTracking[Entity]`, where `Entity` identifies the things being tracked. In this app, instantiate it as `LocationTracking[Vehicle]`, using a stable vehicle identity.

**Purpose:**

> Let users follow the latest known whereabouts of moving entities, avoiding repeated manual location checks and confusion about how recently a position was observed.

**Operational principle:**

> A user starts tracking an entity. As successive location reports arrive, its latest known position and observation time are updated. The user can consult that position and see when it was observed. When tracking ends, the entity leaves the actively tracked set.

This describes a reusable activity with its own purpose and recognizable sequence of actions, following the identification guidance you supplied. It remains meaningful in an application with no regions, publication rules, or historical archive. [6.1040 Software Design +1](https://61040.github.io/fa26/background/what-a-concept-is/)

The five concepts would divide responsibility as follows:

| Concept | Responsibility in the park app |
| --- | --- |
| `LocationTracking[Vehicle]` | Maintain each active vehicle’s latest known position and observation time. |
| `Geofencing[Entity]` | Define regions and determine membership for vehicle positions and recorded sighting locations. |
| `EventLogging[Sighting]` | Preserve every sighting for longitudinal consultation. |
| `Publishing[Sighting]` | Make sightings available to visitors and withdraw them while retaining their records. |
| `ThresholdMonitoring[Region]` | Determine whether each region’s vehicle count has reached its configured maximum. |

The park-specific behavior belongs in **synchronizations between these concepts**, preserving their independence as the guidance recommends. [6.1040 Software Design](https://61040.github.io/fa26/background/identifying-concepts/) For the [park requirements](https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit), these would coordinate:

- Vehicle position updates with regional membership; count **distinct vehicles**, even when several phones belong to one vehicle.
- Regional counts with threshold monitoring, treating `count ≥ maximum` as reaching the limit.
- Overloaded regions with withdrawal of existing visitor-visible sightings and withholding of new ones.
- Sighting submission with logging regardless of publication, and the 24-hour age limit with withdrawal.
- The control-centre display with vehicle tracking and the complete sighting records.

I would interpret overload suppression as temporary, allowing still-recent sightings to become visible again when their regions fall below the limit. That is a proposed policy; the requirements leave restoration unspecified.

**Uses in other apps** illustrate the same reusable activity, although these products do not necessarily name it as a Jackson concept:

- **Samsara:** fleet managers follow changing vehicle and trailer locations. Here, `Entity` is a fleet asset. [developers.samsara.com](https://developers.samsara.com/docs/tms-gps-tracking)
- **Apple Find My:** users consult current or last-known locations of registered items. Here, `Entity` is an item or device. [Apple Support](https://support.apple.com/en-us/104978)
