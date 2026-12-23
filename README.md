# AI-Assisted Concept Design of a Nature Park App

Supplementary material for the paper by **Alcino Cunha**, accepted for the
[Design & AI Challenge](https://docs.google.com/document/d/1lvGGa7JFay3hMRqEFJXWhHvF7ysLRCOWWJm7QiuYwEE/edit?tab=t.0#heading=h.8ablbek3olsf)
at the [4th International Workshop on Designing Software (Designing 2027)](https://conf.researchr.org/home/icse-2027/designing-2027).

How can visitors share wildlife sightings without drawing more vehicles to
an already crowded area? In the Bainomugisha Nature Park (BNP) app, visitors
see recent sightings on a map. When a region reaches capacity, sightings
there disappear from the visitor map but remain available to the park's
control centre.

We used large language models to apply Daniel Jackson's concept design
methodology to this problem. We studied three tasks separately. We asked
the models to [identify reusable concepts](#1-concept-identification),
[specify their behavior](#2-concept-specification) and
[design and verify the reactions that coordinate them](#3-reaction-specification-and-verification).

[Paper (PDF)](Paper/paper.pdf) · [Case study (PDF)](Case%20Study_%20Nature%20Park%20Wildlife%20App.pdf) · [Design in Figures 3 and 4](Assistant/BNP.md) · [Final BNP design](Combined/BNP.md)

## Repository contents

| Directory | Contents |
| --- | --- |
| [Designer](Designer/) | Manually written concept specifications, user requests and the initial BNP specification |
| [Assistant](Assistant/) | AI-generated concept specifications and Sol's revised BNP design with disjoint regions |
| [Combined](Combined/) | Concept specifications combining the manual and AI-generated versions, revised user requests and the final BNP design supporting overlapping regions |
| [Paper](Paper/) | Paper in PDF format, LaTeX source and bibliography |

## Experiments

We used GPT-6.1 Sol and GPT-6.3 Astra with the *extra high* reasoning setting.
To evaluate each task independently, we prepared our own catalogue and
concept specifications. We used the manual catalogue as input to the
second task and the manual specifications as input to the third.

### 1. Concept identification

We asked each model to identify reusable concepts for sharing sightings,
supporting park management and preventing overcrowding. We ran each of the
two prompting strategies three times per model.

#### One-shot catalogues (Table II)

We requested a complete catalogue in a single prompt. Table II includes
only the core concepts. The linked responses also include any optional
concepts the models suggested.

| Model | Run 1 | Run 2 | Run 3 |
| --- | --- | --- | --- |
| GPT-6.1 Sol | [Catalogue][sol-one-shot-1] | [Catalogue][sol-one-shot-2] | [Catalogue][sol-one-shot-3] |
| GPT-6.3 Astra | [Catalogue][astra-one-shot-1] | [Catalogue][astra-one-shot-2] | [Catalogue][astra-one-shot-3] |

#### Incremental catalogues (Table III)

We requested one concept at a time. Each step started in a fresh session
with the problem description and the names, parameters and purposes of
the concepts retained so far.

Each run occupies one column. Select a concept to see the interaction in which
the model proposed it. *Sufficient* links to the final interaction, when
the model considered the catalogue sufficient and we decided to stop.
The model sometimes suggested an optional addition at this step.

##### GPT-6.1 Sol

| Step | Run 1 | Run 2 | Run 3 |
| --- | --- | --- | --- |
| 1 | [GeolocatedReporting][sol-1-1] | [GeolocatedReporting][sol-2-1] | [Geofencing][sol-3-1] |
| 2 | [OccupancyMonitoring][sol-1-2] | [RegionalOccupancy][sol-2-2] | [EventLogging][sol-3-2] |
| 3 | [SelectiveSharing][sol-1-3] | [LocationTracking][sol-2-3] | [Publishing][sol-3-3] |
| 4 | [LocationTracking][sol-1-4] | [SelectiveSharing][sol-2-4] | [ThresholdMonitoring][sol-3-4] |
| 5 | [RegionDefining][sol-1-5] | [Sufficient][sol-2-5] | [LocationTracking][sol-3-5] |
| 6 | [Expiring][sol-1-6] |  | [Expiring][sol-3-6] |
| 7 | [Sufficient][sol-1-7] |  | [MapBrowsing][sol-3-7] |
| 8 |  |  | [Sufficient][sol-3-8] |

##### GPT-6.3 Astra

| Step | Run 1 | Run 2 | Run 3 |
| --- | --- | --- | --- |
| 1 | [OccupancyMonitoring][astra-1-1] | [SmartCollection][astra-2-1] | [FilteredSharing][astra-3-1] |
| 2 | [ObservationSharing][astra-1-2] | [LocationLogging][astra-2-2] | [OccupancyMonitoring][astra-3-2] |
| 3 | [LocationTracking][astra-1-3] | [OccupancyMonitoring][astra-2-3] | [ObservationLogging][astra-3-3] |
| 4 | [Geofencing][astra-1-4] | [LiveLocationTracking][astra-2-4] | [LocationTracking][astra-3-4] |
| 5 | [SelectivePublishing][astra-1-5] | [SelectiveSharing][astra-2-5] | [Geofencing][astra-3-5] |
| 6 | [HistoryKeeping][astra-1-6] | [Geofencing][astra-2-6] | [MapLayering][astra-3-6] |
| 7 | [RollingWindow][astra-1-7] | [MapLayering][astra-2-7] | [TimeWindowing][astra-3-7] |
| 8 | [MapLayering][astra-1-8] | [Sufficient][astra-2-8] | [Sufficient][astra-3-8] |
| 9 | [Sufficient][astra-1-9] |  |  |

#### Catalogue evaluation (Section V-A)

We presented our manual catalogue (Table I) as **A** and Sol's first
one-shot catalogue (Table II) as **B**. We asked Astra to
[compare the catalogues and justify its preference][compare-catalogues]
without disclosing authorship or prescribing evaluation criteria.
In a [follow-up experiment](#follow-up-experiment-with-overlapping-regions-section-vi),
we explored both alternatives that Astra proposed.

### 2. Concept specification

For each concept in our manual catalogue, we started a fresh session,
gave Sol the concept's name and purpose, and requested a complete
specification without mentioning the BNP app.

For each concept, we then asked Astra to compare the manual specification
(**A**) with Sol's (**B**) without disclosing authorship. We also asked
how the two could be improved or combined. Each row links to all three
specifications and to the generation and evaluation conversations
(Sections IV-B and V-B).

| Concept | Manual (A) | AI-generated (B) | Combined | Generation | Evaluation |
| --- | --- | --- | --- | --- | --- |
| Beaconing | [Spec](Designer/Beaconing.md) | [Spec](Assistant/Beaconing.md) | [Spec](Combined/Beaconing.md) | [Sol][generate-beaconing] | [Astra][compare-beaconing] |
| LiveTracking | [Spec](Designer/LiveTracking.md) | [Spec](Assistant/LiveTracking.md) | [Spec](Combined/LiveTracking.md) | [Sol][generate-livetracking] | [Astra][compare-livetracking] |
| Logging | [Spec](Designer/Logging.md) | [Spec](Assistant/Logging.md) | [Spec](Combined/Logging.md) | [Sol][generate-logging] | [Astra][compare-logging] |
| Thresholding | [Spec](Designer/Thresholding.md) | [Spec](Assistant/Thresholding.md) | [Spec](Combined/Thresholding.md) | [Sol][generate-thresholding] | [Astra][compare-thresholding] |

### 3. Reaction specification and verification

We gave Sol the four **manual** concept specifications, the
[Requesting concept](Designer/Requesting.md) and the
[initial BNP specification](Designer/BNP.md), which defines the concrete
types, concept instances and global safety invariants. We asked Sol to
write the reactions coordinating these concepts.

Sol reported 103,800 successful simulation checks. When we asked which
assumptions needed independent review, Sol pointed out that its simulator
excluded some execution orders allowed by our intended semantics. With
overlapping regions, those orders could prevent an interaction from
finishing or make a sighting visible in an overcrowded region. After
exploring two revisions, we required monitored regions to be disjoint.

- [Complete interaction with GPT-6.1 Sol][reactions] (Section V-C)
- [Design with disjoint regions and its 12 reactions](Assistant/BNP.md#reactions) (Figures 3 and 4)
- [Sol's argument for the safety invariants](Assistant/BNP.md#invariant-check)

### Follow-up experiment with overlapping regions (Section VI)

We first tried Astra's five-concept alternative by adding `Geofencing` to
our manual catalogue. We repeated the reaction synthesis experiment with
overlapping regions.

| Concept | Manual (A) | AI-generated (B) | Combined | Generation | Evaluation |
| --- | --- | --- | --- | --- | --- |
| Geofencing | [Spec](Designer/Geofencing.md) | [Spec](Assistant/Geofencing.md) | [Spec](Combined/Geofencing.md) | [Generation chat][generate-geofencing] | [Comparison chat][compare-geofencing] |

Keeping the beacons consistent with regional occupancy was still difficult.
For example, a sighting in two regions should stay hidden if one region
drops below capacity just as the other reaches its limit. Restoring the
beacon in response to the first change alone can expose the sighting.

When comparing the catalogues, Astra had suggested deriving visibility
from the log. We [explored this idea with the assistant][follow-up-reactions]
and adopted Astra's preferred four-concept design. It uses the combined
specifications of [LiveTracking](Combined/LiveTracking.md),
[Geofencing](Combined/Geofencing.md), [Thresholding](Combined/Thresholding.md)
and [Logging](Combined/Logging.md), together with the revised
[Requesting](Combined/Requesting.md) interface.

The [visitor map](Combined/BNP.md#visitor-sightings) shows a sighting exactly
when it was logged less than 24 hours ago and **every** monitored region
containing it is below capacity. This rule defines the view directly,
eliminating the need for `Beaconing` and the reactions that withdraw and
restore beacons.

- [Final BNP design](Combined/BNP.md) and its [13 reactions](Combined/BNP.md#reactions)
- [Argument for invariant preservation and progress](Combined/BNP.md#preservation-and-progress)
- [Bounded validation and its limitations](Combined/BNP.md#bounded-validation)

## Citation

```bibtex
@inproceedings{cunha2027bnp,
  author    = {Cunha, Alcino},
  title     = {{AI}-Assisted Concept Design of a Nature Park App},
  booktitle = {4th International Workshop on Designing Software (Designing 2027)},
  year      = {2027},
  note      = {Accepted for publication}
}
```

[sol-one-shot-1]: https://chatgpt.com/share/e/6b239e5d-4458-8332-b445-44fea03f2277
[sol-one-shot-2]: https://chatgpt.com/share/e/6b239f92-e3d8-832c-ba73-9612e84e1eb1
[sol-one-shot-3]: https://chatgpt.com/share/e/6b239fa6-1a3c-8326-9628-9f48c0aca32c
[astra-one-shot-1]: https://chatgpt.com/share/e/6b239fbf-80e4-8331-ba16-826d9ec079e8
[astra-one-shot-2]: https://chatgpt.com/share/e/6b23a000-2ee0-8326-904e-4e66f0133de7
[astra-one-shot-3]: https://chatgpt.com/share/e/6b23a00a-8f04-8327-bb47-319e3bb21d5f

[sol-1-1]: https://chatgpt.com/share/e/6b23a5f9-b5dc-8333-bc7b-bbed8a3e130e
[sol-1-2]: https://chatgpt.com/share/e/6b23a72c-2724-832f-8b76-abdb085c9fa1
[sol-1-3]: https://chatgpt.com/share/e/6b23a856-7fc0-8331-bb05-3b9b39c3965b
[sol-1-4]: https://chatgpt.com/share/e/6b23a9de-88d0-832b-8bb5-fcdcf5b4a957
[sol-1-5]: https://chatgpt.com/share/e/6b23ab1a-8dbc-8328-b174-5fcf581a5b27
[sol-1-6]: https://chatgpt.com/share/e/6b23ae0b-8120-8328-8bf3-eb9fe8a6e7c3
[sol-1-7]: https://chatgpt.com/share/e/6b23ae7a-26d4-8325-ac87-8af865e9f951
[sol-2-1]: https://chatgpt.com/share/e/6b2a3045-de48-832b-b8b8-01a4d09a7c99
[sol-2-2]: https://chatgpt.com/share/e/6b2a318c-a044-8327-ac9a-03cae2f60e0b
[sol-2-3]: https://chatgpt.com/share/e/6b2a32c7-3870-8325-a980-14b2ce46f707
[sol-2-4]: https://chatgpt.com/share/e/6b2a33a1-6aa0-8329-9504-6def4808925e
[sol-2-5]: https://chatgpt.com/share/e/6b2a346e-aaa8-8326-bcf4-ecc51cc366c3
[sol-3-1]: https://chatgpt.com/share/e/6b2a3585-9288-832b-9b51-f44c5a04b78f
[sol-3-2]: https://chatgpt.com/share/e/6b2a371c-860c-8327-98f0-f633c4effd93
[sol-3-3]: https://chatgpt.com/share/e/6b2a3827-808c-832a-a415-a7250751a713
[sol-3-4]: https://chatgpt.com/share/e/6b2a38fa-c260-8333-b6de-6056a918917f
[sol-3-5]: https://chatgpt.com/share/e/6b2a39a4-5960-832d-b18c-93757675c904
[sol-3-6]: https://chatgpt.com/share/e/6b2a3a62-0624-8325-a3b8-6d9cf76961fe
[sol-3-7]: https://chatgpt.com/share/e/6b2a3b3f-4ad0-832d-a7c2-dfaf6231989d
[sol-3-8]: https://chatgpt.com/share/e/6b2a3c05-92a8-8333-b2d8-49994acecd14

[astra-1-1]: https://chatgpt.com/share/e/6b23a8f7-deb0-8329-bba2-1668534f03f2
[astra-1-2]: https://chatgpt.com/share/e/6b23b02d-6d20-8331-bff4-ea9d90177ba2
[astra-1-3]: https://chatgpt.com/share/e/6b23b118-0bfc-8333-845b-ede2c91dbf7c
[astra-1-4]: https://chatgpt.com/share/e/6b23b2fc-3fc4-8333-9110-35826a7c9530
[astra-1-5]: https://chatgpt.com/share/e/6b23b461-c704-8330-9107-edc1ee81984d
[astra-1-6]: https://chatgpt.com/share/e/6b23b684-9e2c-8333-8d32-d6585c4baf6e
[astra-1-7]: https://chatgpt.com/share/e/6b23b66e-b858-8331-99e4-5ce40737c9b0
[astra-1-8]: https://chatgpt.com/share/e/6b23b818-062c-8326-b9bc-2e3f69ed466c
[astra-1-9]: https://chatgpt.com/share/e/6b23b92e-b7c0-8329-b3ea-252e5410bc30
[astra-2-1]: https://chatgpt.com/share/e/6b2a3cd9-fc14-8331-9111-26828608a6af
[astra-2-2]: https://chatgpt.com/share/e/6b2a3da3-95a4-832d-a097-41669dd68667
[astra-2-3]: https://chatgpt.com/share/e/6b2a3ebd-a19c-832d-b927-d2b7ce29846d
[astra-2-4]: https://chatgpt.com/share/e/6b2a3fdd-933c-8332-be51-3c91b666247c
[astra-2-5]: https://chatgpt.com/share/e/6b2acf6a-302c-832e-b624-070c37651845
[astra-2-6]: https://chatgpt.com/share/e/6b2ad0b9-cd10-8332-89b7-d08cbb84b243
[astra-2-7]: https://chatgpt.com/share/e/6b2ad294-bb3c-8326-8797-3411597c43cc
[astra-2-8]: https://chatgpt.com/share/e/6b2ad2b6-074c-832f-9d4d-12c270aad678
[astra-3-1]: https://chatgpt.com/share/e/6b2a45de-a410-8325-b1d3-ae93c292db11
[astra-3-2]: https://chatgpt.com/share/e/6b2a4680-825c-8331-800a-dfa3e40ba2ed
[astra-3-3]: https://chatgpt.com/share/e/6b2a4711-8628-8333-8fca-ffdc400c031f
[astra-3-4]: https://chatgpt.com/share/e/6b2a47b1-33b0-8333-947b-c72059c85815
[astra-3-5]: https://chatgpt.com/share/e/6b2a4841-fc0c-8332-80d8-454a7ec7684c
[astra-3-6]: https://chatgpt.com/share/e/6b2a7962-eb30-8326-b265-b4c3003a63a2
[astra-3-7]: https://chatgpt.com/share/e/6b2a7a14-1938-832a-9e60-5af82fada2b6
[astra-3-8]: https://chatgpt.com/share/e/6b2a7ab5-a158-832f-b2e5-9a1e2a87eb9c

[compare-catalogues]: https://chatgpt.com/share/e/6b23bbe3-ced8-832d-a589-5ab46a6b93d5
[generate-beaconing]: https://chatgpt.com/share/e/6b23c7c0-c220-8326-bbdf-298f537aa38e
[compare-beaconing]: https://chatgpt.com/share/e/6b23caf5-c018-8333-9f55-cfa92474151a
[generate-livetracking]: https://chatgpt.com/share/e/6b23e297-56b8-8328-9db3-7ae39ef0c8cd
[compare-livetracking]: https://chatgpt.com/share/e/6b23e22e-da20-8330-a037-263c6409e4e7
[generate-logging]: https://chatgpt.com/share/e/6b23e2a7-b8e0-8333-93b5-240e687e2bdd
[compare-logging]: https://chatgpt.com/share/e/6b2426a0-32ac-8327-9b2a-e1e8714f1587
[generate-thresholding]: https://chatgpt.com/share/e/6b23e2b0-dc54-832c-9027-0d1ae8236242
[compare-thresholding]: https://chatgpt.com/share/e/6b24281c-137c-832f-82ea-ca3363de75ec
[reactions]: https://chatgpt.com/s/cx_6b23dc805b988191937955b21666e488

[generate-geofencing]: https://chatgpt.com/share/e/6b2ba4b3-47f8-832a-936e-f173403b854a
[compare-geofencing]: https://chatgpt.com/share/e/6b2ba4bb-741c-832c-9f58-346615e8ab5a
[follow-up-reactions]: https://chatgpt.com/share/e/6b2ba4c3-9e24-8327-b2ec-0140215fbece
