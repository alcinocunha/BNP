# Sol · Run 3 · Step 6 · Expiring

GPT-6.1 Sol · [Original conversation](https://chatgpt.com/share/e/6b2a3a62-0624-8325-a3b8-6d9cf76961fe) · [Interaction index](../README.md)

## User

I would like to design a app for a nature park (see requirements at <https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7>) using Daniel Jackson's Concept Design theory, as introduced by his book "The Essence of Software". More specifically, I want to focus on the sharing spottings (minus notifications), park management and control center, and visitor overloading prevention functionalities (assume visitor is a vehicle). For the moment I would like to identify which concepts to use. More information about the process of identifying concepts be found at <https://61040.github.io/fa26/background/what-a-concept-is/> <https://61040.github.io/fa26/background/identifying-concepts/>. I am already thinking of using a <strong>Geofencing[Entity]</strong>concept whose purpose is to "Let users determine which tracked entities are within designated geographic areas, avoiding the need to inspect individual positions manually.", a <strong>EventLogging[Event]</strong>concept whose purpose is to "Let users preserve and consult a history of occurrences, preventing past information from being lost when it ceases to be current.", a <strong>Publishing[Item]</strong>concept whose purpose is to "Let publishers make selected items available to readers and withdraw them without deleting the underlying records, preventing information from remaining publicly available simply because it must be retained.",  a **ThresholdMonitoring[Subject]** whose purpose is to "Let users determine when a monitored quantity has reached a chosen limit and when it returns below that limit, avoiding the need to compare changing values manually.", and a **LocationTracking[Entity]** concept whose purpose is to "Let users follow the latest known whereabouts of moving entities, avoiding repeated manual location checks and confusion about how recently a position was observed.". If these concepts are not enough, suggest one more reusable concept that you think would be really useful to implement the desired functionalities, identifying its name, parameters, purpose, operational principle, and uses of that concept in other apps.

## Assistant

I would keep your five concepts and add **`Expiring[Item]`** to represent the required **24-hour lifetime of sightings on the visitor map**. Your concepts already distinguish retained history from public availability; expiration adds the behavior that changes automatically as time passes.

This follows the supplied guidance: identify a purposeful activity with a characteristic scenario, then generalize it independently of the application. [6.1040 Software Design](https://61040.github.io/fa26/background/identifying-concepts/)

Your proposed set divides the responsibilities well:

| Concept instance | Responsibility in the park app |
| --- | --- |
| `LocationTracking[Vehicle]` | Maintain each vehicle’s latest known position and observation time. |
| `Geofencing[Vehicle]` | Define regions and determine which vehicles are inside each. The regional vehicle count is a query over this membership. |
| `EventLogging[Sighting]` | Preserve sightings with animal type, observation time, and recorded coordinates for management’s historical analysis. |
| `Publishing[Sighting]` | Make sightings available to visitors and withdraw them while retaining their records. |
| `ThresholdMonitoring[Region]` | Determine whether each region’s vehicle count has reached its configured limit. |
| **`Expiring[Sighting]`** | Determine when a sighting has passed its period of current relevance. |

The control centre can compose these concepts into a map and historical views. Its existence does not itself require an additional concept: Jackson’s concepts describe purposeful behavior, rather than screens or domain entities. [6.1040 Software Design](https://61040.github.io/fa26/background/what-a-concept-is/)

**Name and parameters:** `Expiring[Item]`, where `Item` is an identifiable thing whose validity has a deadline. An expiration timestamp is a state value, rather than another type parameter.

**Purpose:** “Let users give items a limited period of validity, preventing outdated items from continuing to be treated as current and avoiding the need to retire them manually.”

**Operational principle:** A user assigns an expiration time to an item. Before that deadline, the item is unexpired. When the deadline arrives, it automatically becomes expired, even if nobody takes another action. Expiration changes its validity without requiring deletion of the item.

Keep this concept independent: it knows about items, deadlines, and expiration status. The application coordinates its consequences with `Publishing` and `EventLogging`.

For the park, I would compose the concepts as follows:

1. **Record a sighting.** Preserve it immediately in `EventLogging`, including its observation time and fixed coordinates. Assign expiration at observation time plus 24 hours.
2. **Determine visitor availability.** Publish an unexpired sighting only when none of the regions containing its recorded location has reached its vehicle limit.
3. **Respond to crowding.** When a region reaches its limit, withdraw its existing visitor-visible sightings and withhold new ones. Continue recording every sighting for management.
4. **Respond to expiration.** Withdraw an expired sighting from visitor availability while preserving management’s historical record.

I would assume that sightings can become visible again when vehicle counts fall below the limit, provided they remain unexpired. The requirements do not explicitly settle that recovery policy. For overlapping regions, suppress a sighting whenever **any** containing region is at capacity.

The reusable deadline behavior appears in other apps:

- **Dropbox:** shared links can expire, ending access through that link. [Dropbox Help](https://help.dropbox.com/share/set-link-permissions)
- **Slack:** users can choose when a status automatically clears.
- **Microsoft Forms:** a configured end time stops further response collection. [Microsoft Support](https://support.microsoft.com/en-us/forms/adjust-your-form-or-quiz-settings-in-microsoft-forms)

You could implement the 24-hour condition as a query without introducing another concept. I recommend making `Expiring` explicit because it gives time-limited validity a reusable purpose and principle of its own.
