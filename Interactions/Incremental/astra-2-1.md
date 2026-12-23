# Astra · Run 2 · Step 1 · SmartCollection

GPT-6.3 Astra · [Original conversation](https://chatgpt.com/share/e/6b2a3cd9-fc14-8331-9111-26828608a6af) · [Interaction index](../README.md)

## User

I would like to design a app for a nature park (see requirements at <https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7>) using Daniel Jackson's Concept Design theory, as introduced by his book "The Essence of Software". More specifically, I want to focus on the sharing spottings (minus notifications), park management and control center, and visitor overloading prevention functionalities (assume visitor is a vehicle). For the moment I would like to identify which concepts to use. More information about the process of identifying concepts be found at <https://61040.github.io/fa26/background/what-a-concept-is/> <https://61040.github.io/fa26/background/identifying-concepts/>. Suggest one reusable concepts that would be useful to implement the desired functionalities, identifying its name, parameters, purpose, operational principle, and uses of that concept in other apps.

## Assistant

#### Concept — `SmartCollection[Item]`

I would suggest **SmartCollection** because it provides a reusable way of determining which items belong to a collection as circumstances change. This is particularly useful across all three functionalities of the [nature park case study](https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7).

##### 1. Parameters

- **`Item`** — the type of object whose membership in a collection is determined by a rule.

Each collection has a membership condition that can be evaluated against items. In the park application, `Item` could be instantiated as `Sighting` or `Vehicle`.

##### 2. Purpose

Allow users to maintain an up-to-date collection of items satisfying specified criteria, preventing collections from becoming outdated or requiring continuous manual maintenance.

##### 3. Operational principle

A user creates a collection by specifying a membership condition. All existing items satisfying that condition automatically appear in the collection. When a new item satisfies the condition, it appears in the collection. When an item ceases to satisfy the condition, it disappears from the collection while continuing to exist independently of it.

##### 4. Application to the nature park

The same concept could be instantiated several times.

| Functionality | Instantiation | Membership condition |
| --- | --- | --- |
| Sharing spottings | `SmartCollection[Sighting]` | Sightings less than 24 hours old that are outside overloaded regions. |
| Control centre | `SmartCollection[Vehicle]` | Vehicles currently inside the park. |
| Visitor overload prevention | `SmartCollection[Vehicle]` | Vehicles currently inside a particular management-defined region. |

For example, suppose management defines a region with a maximum capacity of 20 vehicles.

1. There are 19 vehicles in the region. A visitor reports a lion sighting, which appears on the visitors' map.
2. A twentieth vehicle enters the region. The regional vehicle collection automatically grows to 20 members.
3. The region reaches its capacity. All sightings within that region disappear from the visitors' map.
4. The control centre retains access to the sightings, and the historical records remain intact.
5. A vehicle leaves. Sightings that are still less than 24 hours old become visible again.

The fifth step is a design assumption, since the requirements do not explicitly specify what happens when congestion subsides.

##### 5. Uses in other applications

| Application | Use of the concept |
| --- | --- |
| **iNaturalist** | Collection Projects automatically display observations satisfying geographical, taxonomic and temporal criteria. [help.inaturalist.org](https://help.inaturalist.org/en/support/solutions/articles/151000176472) |
| **Apple Music** | Smart Playlists automatically maintain collections of songs satisfying user-defined criteria. [Apple Support (UK)](https://support.apple.com/en-gb/guide/music/-mus1712973f4/mac) |
| **Shopify** | Automated collections can hide products when inventory reaches zero and display them again when stock is replenished. [Hiding out of stock products](https://help.shopify.com/en/manual/inventory-and-locations/setup/hide-out-of-stock) |

##### 6. Why this qualifies as a concept in Jackson's theory

The proposed concept satisfies several characteristics described in the two MIT Concept Design guides. [6.1040 Software Design +1](https://61040.github.io/fa26/background/what-a-concept-is/)

- **Behavioral** — it describes the activity of maintaining a collection through rules.
- **Purposeful** — it prevents collections from becoming inconsistent with their selection criteria.
- **Independent** — it can be understood without knowing anything about animals, vehicles, GPS or nature parks.
- **Reusable** — the same behavior applies across substantially different application domains.

Importantly, **SmartCollection should remain ignorant of the park's specific overload policy**. The coordination between regional vehicle counts and sighting visibility belongs in the application's synchronizations. Recording sightings, tracking positions and maintaining historical records would remain separate design concerns.

This separation preserves conceptual independence, one of the central principles of Jackson's approach.
