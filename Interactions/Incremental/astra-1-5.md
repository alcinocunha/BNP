# Astra · Run 1 · Step 5 · SelectivePublishing

GPT-6.3 Astra · [Original conversation](https://chatgpt.com/share/e/6b23b461-c704-8330-9107-edc1ee81984d) · [Interaction index](../README.md)

## User

I would like to design a app for a nature park (see requirements at <https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7>) using Daniel Jackson's Concept Design theory, as introduced by his book "The Essence of Software". More specifically, I want to focus on the sharing spottings (minus notifications), park management and control center, and visitor overloading prevention functionalities (assume visitor is a vehicle). For the moment I would like to identify which concepts to use. More information about the process of identifying concepts be found at <https://61040.github.io/fa26/background/what-a-concept-is/> <https://61040.github.io/fa26/background/identifying-concepts/>. I already thinking of using a OccupancyMonitoring[Zone, Occupant] concept whose purpose is to "Enable operators to determine how many occupants are currently present in a zone and whether its capacity has been reached, helping prevent overcrowding.", a concept ObservationSharing[Reporter, Subject, Location] whose purpose is to "Enable people to benefit from observations made by others by sharing what was observed, where and when, preventing potentially useful information from remaining known only to those who witnessed it.", a concept LocationTracking[Entity, Location] whose purpose is to "Enable people to determine the current or most recently known location of moving entities, preventing uncertainty about their whereabouts as they move.", and a concept Geofencing[Location] whose purpose is to "Enable people to determine consistently whether locations fall within geographical areas of interest, preventing uncertainty and inconsistent decisions about which areas contain them.". If these concepts are not enough, suggest one more reusable concept that you think would be really useful to implement the desired functionalities, identifying its name, parameters, purpose, operational principle, and uses of that concept in other apps.

## Assistant

I would keep your four concepts and introduce one additional concept, **`SelectivePublishing[Item, Audience]`**, to address the distinction between recording information and making that information available to particular audiences.

#### 1. Assessment of your existing concepts

Considering the [Nature Park Wildlife App requirements](https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7), excluding notifications and treating each vehicle as a visitor, I would distribute responsibilities as follows.

| Concept | Responsibilities in the park app |
| --- | --- |
| `ObservationSharing[Reporter, Subject, Location]` | Register animal sightings, including their time and location, and maintain their historical records. |
| `LocationTracking[Entity, Location]` | Maintain the latest known position of each vehicle in the park. |
| `Geofencing[Location]` | Allow management to define geographical regions and determine which regions contain a vehicle or sighting. |
| `OccupancyMonitoring[Zone, Occupant]` | Define regional capacities, maintain real-time vehicle counts and determine when regions reach capacity. |
| **`SelectivePublishing[Item, Audience]`** | Control which sightings are visible to visitors while preserving management's access to them. |

The main gap in your existing concepts concerns **information visibility**. The requirements establish three important expectations.

- Visitors can only see sightings from the last 24 hours.
- Visitors cannot see sightings in regions that have reached their capacity.
- Park management retains access to all sightings for longitudinal analysis, including those withheld from visitors.

Although these rules could be incorporated into `ObservationSharing`, separating visibility into an independent concept would make both concepts more reusable.

#### 2. Proposed additional concept

##### `SelectivePublishing[Item, Audience]`

**Parameters**

| Parameter | Meaning | Instantiation in the park app |
| --- | --- | --- |
| `Item` | An identifiable piece of information that can be published. | Animal sighting |
| `Audience` | A group of recipients to whom information can be made available. | Visitors, park management |

**Purpose**

Enable publishers to control which audiences can access particular items of information, preventing their inappropriate disclosure while preserving their availability to other audiences.

**Operational principle**

A publisher makes an item available to one or more audiences. Members of those audiences can then access the item. The publisher subsequently withdraws the item from a particular audience, whose members can no longer access it, while members of the remaining audiences retain access. The publisher can later make the same item available to the excluded audience again without having to recreate it.

**Uses in other applications**

| Application | Application of the concept |
| --- | --- |
| **eBird** | Sightings of sensitive species have their precise locations withheld from public outputs while remaining accessible to reviewers and qualified researchers. [support.ebird.org](https://support.ebird.org/en/support/solutions/articles/48000803210-sensitive-species-in-ebird) |
| **Canvas LMS** | Instructors can publish and unpublish course pages, controlling their visibility to students while retaining the pages themselves. [Instructure Community](https://community.instructure.com/en/kb/articles/660946-unknown) |
| **Shopify** | Merchants can selectively make products available through different sales channels and withdraw them from individual channels. [Product status and availability](https://help.shopify.com/en/manual/products/product-status) |
| **ArcGIS Online** | Organizations can expose different subsets of the same geographical dataset to different audiences through hosted feature layer views. [Documentation](https://doc.arcgis.com/en/arcgis-online/manage-data/set-view-definition.htm) |

eBird is a particularly interesting precedent because its motivation is closely related to wildlife protection.

#### 3. How the five concepts would work together

Following Jackson's approach, each concept should remain independent, with application-specific behavior resulting from their composition through synchronizations. [6.1040 Software Design](https://61040.github.io/fa26/background/identifying-concepts/)

Consider the following scenario.

1. Park management defines a region through `Geofencing` and establishes a maximum capacity of 10 vehicles through `OccupancyMonitoring`.
2. A visitor reports a leopard sighting through `ObservationSharing`.
3. Since the region currently contains eight vehicles, `SelectivePublishing` makes the sighting available to both visitors and management.
4. Two additional vehicles enter the region. Their positions are updated through `LocationTracking`, their geographical membership is determined through `Geofencing`, and `OccupancyMonitoring` registers that capacity has been reached.
5. `SelectivePublishing` withdraws all sightings within that region from visitors. Management retains access, and newly reported sightings continue to be recorded.
6. When a vehicle leaves, sightings less than 24 hours old become visible to visitors again.
7. Once a sighting reaches 24 hours of age, it ceases to be visible to visitors but remains available to management.

Step 6 is a design assumption, since the requirements do not explicitly specify what happens when occupancy falls below capacity again.

The resulting visibility policy would be:

| Sighting age | Region status | Visible to visitors | Available to management |
| --- | --- | --- | --- |
| Less than 24 hours | Below capacity | Yes | Yes |
| Less than 24 hours | At or above capacity | No | Yes |
| 24 hours or older | Below capacity | No | Yes |
| 24 hours or older | At or above capacity | No | Yes |

For overlapping regions, I would withhold a sighting whenever **any** containing region has reached capacity.

#### 4. Why this is a good concept in Jackson's sense

The identification guides emphasize that a concept should embody an independently understandable behavior, have a clear purpose and be generalizable beyond its original application. [6.1040 Software Design +1](https://61040.github.io/fa26/background/what-a-concept-is/)

`SelectivePublishing` satisfies these criteria because it:

- **Has an independent purpose** — preventing inappropriate disclosure of information.
- **Has a recognizable behavior** — publishing, withdrawing and republishing information for particular audiences.
- **Is reusable** — it makes no assumptions about animals, vehicles, geographical regions or occupancy.
- **Is independently understandable** — its operational principle can be explained without referring to any of the other four concepts.

Importantly, the 24-hour restriction and the occupancy-based restriction belong to the **application's synchronizations**. Embedding these particular rules in `SelectivePublishing` would unnecessarily specialize it.

I would therefore proceed with these five concepts at this stage. I would also slightly refine the boundary of `ObservationSharing` to ensure that it maintains a persistent history of observations, leaving audience-specific availability to `SelectivePublishing`. This gives you a clean separation between what has been observed, where entities are, which regions contain them, how crowded those regions are, and who can access the resulting information.
