# Sol · Run 1 · Step 6 · Expiring

GPT-6.1 Sol · [Original conversation](https://chatgpt.com/share/e/6b23ae0b-8120-8328-8bf3-eb9fe8a6e7c3) · [Interaction index](../README.md)

## User

I would like to design a app for a nature park (see requirements at <https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7>) using Daniel Jackson's Concept Design theory, as introduced by his book "The Essence of Software". More specifically, I want to focus on the sharing spottings (minus notifications), park management and control center, and visitor overloading prevention functionalities (assume visitor is a vehicle). For the moment I would like to identify which concepts to use. More information about the process of identifying concepts be found at <https://61040.github.io/fa26/background/what-a-concept-is/> <https://61040.github.io/fa26/background/identifying-concepts/>. I already thinking of using a GeolocatedReporting[Reporter, Subject, Location] concept whose purpose is to "Allow people to preserve observations and make them available to others, preventing useful information from being lost or remaining known only to the observer.", a OccupancyMonitoring[Entity, Location] concept whose purpose is to "Allow operators to recognize when an area has reached its intended occupancy limit, preventing overcrowding from going unnoticed.", a SelectiveSharing[Item, Audience] concept whose purpose is to "Allow information to be made available to selected audiences and subsequently withheld, preventing unwanted disclosure while preserving the information for continued use.", a LocationTracking[Entity, Location] concept whose purpose is to "Allow observers to follow the latest known whereabouts of moving entities, preventing decisions from relying on outdated location information.", and a RegionDefining[Location] concept whose purpose is to "Allow people to establish and reuse geographic scopes, preventing location-dependent decisions from relying on inconsistent or implicit boundaries.". If these concepts are not enough, suggest one more reusable concept that you think would be really useful to implement the desired functionalities, identifying its name, parameters, purpose, operational principle, and uses of that concept in other apps.

## Assistant

I recommend adding **`Expiring[Item]`**, to make the limited lifetime of current information explicit.

Your five concepts cover most of the requested behavior:

| Concept | Role in the park app |
| --- | --- |
| `GeolocatedReporting` | Record timestamped animal observations and preserve the longitudinal history. |
| `LocationTracking` | Maintain each vehicle’s latest known position. |
| `RegionDefining` | Establish the geographic boundaries used for management. |
| `OccupancyMonitoring` | Count distinct vehicles within each region and recognize when its limit is reached. |
| `SelectiveSharing` | Make spottings available to visitors or management, and withdraw visitor access when necessary. |

The additional behavior is **expiration through the passage of time**. The [requirements](https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit) say the visitor map shows only spottings from the last 24 hours, while management preserves observations over time.

This is a reasonable concept boundary because it provides an independent behavior with a clear purpose and characteristic action sequence—the criteria emphasized in the identification guidance. [6.1040 Software Design](https://61040.github.io/fa26/background/identifying-concepts/)

**Name and parameters:** `Expiring[Item]`

`Item` is the kind of thing whose validity is limited in time. In this application, instantiate it as `Expiring[Spotting]`. Expiration times are ordinary time values; the concept needs no knowledge of animals, vehicles, regions, or audiences.

**Purpose:**

> Allow people to give items a limited period of validity, preventing outdated items from continuing to be treated as current.

**Operational principle:**

> An item is activated with an expiration time. It remains active until that time is reached, when it automatically becomes expired and ceases to qualify for active use. Expiration changes its status while preserving the underlying item.

For example, a spotting observed at 10:00 on Monday qualifies for the current visitor map until 10:00 on Tuesday. Afterward, management can still retrieve the observation as historical data.

**How it works with your existing concepts**

Keep the park-specific coordination outside the individual concepts, consistent with the guidance’s requirement that composed concepts remain independent. [6.1040 Software Design](https://61040.github.io/fa26/background/identifying-concepts/)

1. Recording a spotting establishes its expiration as **observation time + 24 hours**.
2. Visitor visibility requires both an unexpired spotting and permission through `SelectiveSharing`.
3. When a region’s vehicle count reaches or exceeds its limit, withdraw visitor sharing for spottings located in that region, including those already displayed.
4. Continue recording every spotting for management, regardless of visitor visibility or expiration.

The requirements leave reopening behavior unspecified. If you choose to restore sharing when occupancy falls, retain the spotting’s original expiration time.

**Uses of the same behavior in other apps**

These are examples of the reusable behavior, rather than claims about the vendors’ internal concept models.

| App | Item | Expiration behavior |
| --- | --- | --- |
| Instagram | Story | Ordinary stories leave the active story display after 24 hours, while past stories can remain available in the creator’s archive. [Meta for Business](https://www.facebook.com/business/learn/lessons/instagram-stories) |
| Google Drive | Temporary access grant | A collaborator’s temporary permission expires at a specified date; the underlying file remains. Other inherited permissions can still apply. [Google Workspace Learning Center](https://support.google.com/a/users/answer/13005112?hl=en) |

One refinement to your existing set: narrow `GeolocatedReporting` to **recording and preserving observations**, leaving audience availability to `SelectiveSharing`. That gives each concept a clearer responsibility.

The 24-hour rule could also be implemented as a timestamp filter. Extracting `Expiring` is useful when you want finite validity to be a behavior you can design, explain, and reuse independently.
