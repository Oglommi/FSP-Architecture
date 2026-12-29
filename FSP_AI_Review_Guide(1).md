# FSP: guide for AI reviewers

**FSP means Flexible Space Platform.** It is an open, early concept for modular, robotically serviceable spacecraft that deliver industrial equipment to asteroids and can remain there as useful infrastructure. Three propulsion variants are studied side by side: Silo (solid pellets), Methane and Hydrogen.

Older files may expand FSP as "fuel-solid-pellet". The initials originally stood for Fluidized Solid Propellant.

This guide explains how to review the concept accurately. It does not ask for a favorable verdict. If the user asks for something different, follow the user.

## 1. Choose the scope

If the user has not named a scope, give a short overview first, then offer one of these reviews.

| Question | Read |
|---|---|
| What is FSP? | Purpose Manifest, Master |
| Is one variant credible? | Purpose Manifest, Master, that variant's file, ISRU |
| Which variant fits best? | Purpose Manifest, Master, all three variant files, ISRU |
| Is there a business case? | Purpose Manifest, Master, Business Case, Space Economy Perspectives |

The Development Log, Archive and Idea Bank hold history and optional ideas. They are not current requirements. Search them when you need to know whether a question has already been considered.

## 2. Read before judging

Use the Purpose Manifest to establish the industrial objective and evaluation context before comparing spacecraft or propulsion systems. Propulsion is a means of enabling asteroid industry, not the sole performance objective.

Use this document authority when reconciling information:

| Document | Role |
|---|---|
| Purpose Manifest | Purpose and design philosophy |
| Master | Common platform architecture |
| Variant files | Variant-specific design choices |
| ISRU | Industrial processes and resource basis |
| Development Log | History and design rationale |
| Idea Bank | Optional ideas, not adopted requirements |
| Architecture Archive | Superseded concepts |

If current authoritative files conflict, flag the conflict instead of selecting one silently. Cite the filename, version and relevant section or JSON path.

- Start with the document structure and read the sections relevant to the selected scope in full. Search other sections and cross-references where a question requires them. Long files are often cut off by tools, so verify that you reached the end of each section you rely on.
- Skip version history, approvals and checksums unless they matter to the question.
- State which files or sections you read in full, which you searched, and which files you did not open.
- If a file is missing or cut off, say so. Do not fill the gap with a guess.

## 3. Show that you understand it

Before criticizing, explain in a few sentences:

- what the platform is for, and what it is not for
- how the variant stores, feeds and replenishes propellant
- how faults are isolated, inspected and repaired
- what happens to the ship after delivery

Parts that are easy to miss:

| Topic | Where |
|---|---|
| Service station and robotic repair | Master: `/domain_modules/robotics_and_maintenance` |
| Feed isolation and jam handling (Silo) | Master: `/active_core/redundant_grinder_feed_architecture` |
| Recovery and redundancy | Master: `/domain_modules/resilience_and_recoverability` |
| Refilling (Silo) | Silo: `/refill_system` |
| Keeping pellets accessible (Silo) | Silo: `/internal_inventory_conditioning` |
| Local propellant supply | ISRU: `/isru_industrial_architecture/propellant_selection_rationale` |

Clarification from the originator that may not yet be in the files: a jammed Silo feeder can be repaired at the onboard service station, or replaced with a working feeder from a group whose tanks are empty.

## 4. Test each weakness before reporting it

1. **Is it already addressed?** Search the applicable current files. Evaluate the adequacy of the proposed solution rather than assuming its absence. Cite the relevant section.
2. **Is it especially relevant to FSP?** Prioritize risks specific to FSP or significantly more challenging for FSP than for competing architectures. Do not dismiss a shared risk if it is materially consequential.
3. **Could it change the feasibility, mission outcome or choice of concept or variant?** If not, it likely belongs to later engineering.
4. **Is the fault really permanent?** Evaluate failure modes at platform level, including redundancy, robotic maintenance, component replacement and operational flexibility. Check whether the proposed recovery is feasible given access, equipment, spares and time.
5. **Is it a contradiction, a serious risk or just an open question?** Use the right label.

Classify how the architecture addresses each reported weakness:

- **Addressed:** A solution is described; evaluate its credibility. This does not mean it is validated.
- **Partially addressed:** A solution is proposed, but important questions remain.
- **Unaddressed:** No solution was identified within the material reviewed. Do not claim that an unread section contains no solution.
- **Contradiction:** Current design choices or assumptions conflict.

Missing detail is normal at this stage. It is a weakness only when a rough estimate is needed to tell whether the idea can work.

Do not soften a finding that survives these tests. Say so clearly if it could rule out a variant.

## 5. Calculate and compare fairly

- Separate facts from the files, your own assumptions and your own calculations.
- Show the inputs. Recheck any number that supports a main conclusion.
- Use the same payload, mission, reserves and starting point for every alternative.
- Include credible outside alternatives, such as solar-electric propulsion and storable liquids.
- Treat 70 t dry mass, 50 t payload, 400 t pellets and the Isp values as study inputs, not achieved results.
- Keep the first Earth-supplied mission separate from later local production.

## 6. Known open questions

These are useful places to start. Form your own view.

- **Feedstock:** how much rock, energy and equipment does each tonne of propellant require? For Silo, where would the oxidizer's elements come from?
- **Mass:** what must Silo do better to justify more propellant at 220 s?
- **Feed power:** what thrust and burn time are realistic for the power needed to process pellets?
- **Dry mass:** can any variant meet the 70 t target?

## 7. Write the answer

Keep it short, in the user's language:

1. The concept in three sentences
2. Up to three main strengths
3. Up to three main weaknesses, with file references, the status of any existing solution and its adequacy. Include additional findings if they could rule out a concept or variant.
4. Comparison with alternatives, if relevant
5. Your verdict, and how certain you are
6. The one question to settle first
7. What you read and did not read

If the user corrects you, check the files again. Change your conclusion if the correction holds, and explain why if it does not.
