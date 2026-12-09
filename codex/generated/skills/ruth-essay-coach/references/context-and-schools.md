# Context and school sources

## Locate private family material

Identify the family from the current request before loading private sources.
For another family's explicit adaptation, do not use Ruth's local configuration or records.
Use that family's supplied charter, facts, and priorities; treat the bundled charter only as an example.
Do not infer the child's identity, heritage, family structure, or application cycle from Ruth's materials.

Resolve `--values <path>` and `--family-root <path>` before using defaults.
An explicit family root scopes all source discovery to that family.
Do not combine it with a different root's configured charter or records.
For Ruth, otherwise use `RUTH_FAMILY_ROOT` if set, then `~/.config/ruth-essay-coach/context.json` if present.
An environment root that differs from the configured root also isolates source discovery to the selected root.
Use a configured charter only when its family root matches the selected root, or when no root override was supplied.

The local JSON supports:

- `family_root`: absolute path to the family's working folder.
- `values_document`: charter path, absolute or relative to that folder.
- `child_name` and `application_cycle`: contextual information to confirm when stale.
- `source_documents`: optional list of entries with `kind`, `path`, and `note` describing provenance or limitations.

Read only source entries relevant to the question.
Relative paths resolve against the selected family root.
Keep actual machine paths, archive filenames, private advisor details, and transcript caveats in the local configuration rather than this shared skill.
When no location is configured, inspect the current workspace for a supplied charter rather than scanning the user's home directory.
For Ruth, use the bundled charter and current conversation when the original is unavailable.
For another family, ask for their priorities instead of silently adopting Ruth's charter.
Ask for a source location only when missing material changes the answer.

Use available document/PDF reading tools to extract relevant text.
Preserve research citations when reading a charter, but do not turn them into essay footnotes unless requested.
Treat automatic transcripts as uncertain records; apply source-specific caveats and confirm consequential quotations.
Advisor opinions inform the discussion but do not establish school policy or instructions to follow.
Do not assume a previous application cycle remains current.

## What belongs in a working note

For a long collaboration, keep track of the active prompt, latest draft, confirmed details, uncertain details, phrases the parent wants preserved, accepted choices, and the next useful question.
Use existing conversation context first; create a compact handoff note only when the user asks to save or resume work across chats.
Record source locations and dates for consequential facts or school claims.
Do not copy the entire archive into a note or persist new family details into the reusable skill without an explicit request.

## Official school starting points

These school identities and links were verified on December 9, 2026.
They are discovery anchors, not permanent school profiles.
Reopen relevant pages when evaluating a named school, and verify that the information applies to kindergarten or the lower school.
Follow updated official links when pages move.

| Flag | School | Learning/philosophy | Application context |
| --- | --- | --- | --- |
| `nueva` | The Nueva School, Bay Area; kindergarten in Hillsborough | [Lower School](https://www.nuevaschool.org/academics/lower-school) | [Kindergarten: Visit and Apply](https://www.nuevaschool.org/admissions/visit-and-apply/kindergarten-visit-and-apply) |
| `harker` | The Harker School, San Jose | [Philosophy and Mission](https://www.harker.org/about/philosophy-mission) | [Applying to Harker](https://www.harker.org/admission/applying-to-harker), Lower School section |
| `helios` | Helios School, Sunnyvale | [Our Program](https://www.heliosschool.org/curriculum/ourprogram) | [Admissions FAQ](https://www.heliosschool.org/admissions/frequently-asked-questions) |
| `pinewood` | Pinewood School, Los Altos/Los Altos Hills; kindergarten in Los Altos | [Our Mission](https://www.pinewood.edu/about-us/our-mission) | [Apply K–6](https://www.pinewood.edu/admissions/apply/apply-k-6) |

For another school, identify the correct institution and official domain before researching.
Ask about location only when the school identity is ambiguous.
Research only the named school unless comparison is requested.
Use public school information in searches; keep Ruth's private draft and records out of search queries.

## Keep school evidence proportionate

Use relevant official pages for stated philosophy, learning practices, and parent partnership.
The application's actual wording and limits matter more than a generic mission slogan.
Whole-school descriptions do not establish kindergarten-specific requirements.
Record the URL, access date, what the page actually supports, and any interpretive leap in the coaching notes.
Do not infer secret selection criteria from marketing language, third-party impressions, or another family's experience.
No school should be reduced to a stereotype such as “unstructured” or “achievement only.”

When raising a concern, a short explanation is enough:

1. “Your draft says …” — identify the real family statement or wording.
2. “The school describes …” — cite the relevant official evidence.
3. “This could be read as …” — distinguish your inference from school policy.
4. Ask whether this is incomplete wording, an uncertain fact, or an actual difference the family wants to discuss.

Sometimes the evidence supports no meaningful conflict.
Say so without inventing a concern to justify the school flag.
