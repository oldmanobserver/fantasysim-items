# Development Roadmap

> **19 December 2026 | Desktop revision 2.** Start with §13 and the sibling game PLAN and TASKS. Requirements AV01–AV16 override earlier trial assumptions. P02 applies to East Ford. File names retain the original version for existing references. The dated Review 46 text below supplies background where consistent.

**Fantasy City Builder  •  v0.1  •  December 18, 2026**  
Design baseline • GDD v0.2 Review 46 and TDD v0.1 revision 2. Trial values require validation.

**Approved direction • Review 46**  |  Custom Rust engine with wgpu rendering. Windows desktop first. Phase G tests the procedural asset pipeline and stylized, hand-painted fantasy look before the first playable village. Browser delivery through WebAssembly and WebGPU depends on G12. This revision covers design only.

**04 of 04  /  Delivery plan**  
This is a proposed sequence for AI-led development with the player directing design and reviewing outcomes. Scope, staffing, cost and dates remain open. Implementation requires a separate request.

## 1. Release strategy

The first useful outcome is a small market town whose residents can find homes, obtain food and recover from a blocked delivery. The long-term differentiators are vertical cities, traceable lives and centuries of consequences. Test a narrow example of each early. Defer the full catalogs of people, buildings, spells and scenarios until their underlying rules prove usable.

| Decision point | What the player can do | Investment decision |
| --- | --- | --- |
| Design baseline | Walk through paper scenarios and compare costs | Decide whether to authorize technical experiments |
| Technical viability | Observe repeatable time, identity, save and layered-world experiments | Measure scale and storage limits |
| G • Graphical feasibility | Explore a generated village from the windmill to a front door | Decide desktop readiness and record browser scope separately |
| A • First playable | Build and feed a settlement, follow a family and repair a route | Determine whether the basic city loop is enjoyable |
| B • Vertical village | Connect three levels and diagnose a failed transfer | Set practical limits on vertical construction and camera reach |
| C • Integrated demonstration | Follow a taxed shipment into a changing marketplace | Evaluate a closed external playtest and remaining scope |
| D • Fantasy systems | Site a castle, observe its staff, discover a cavern, handle a breach | Prove peaceful and dangerous paths are both worthwhile |
| E • Generational campaign | Govern settlements, watch citizens age and recover an artifact | Establish supported history and world sizes |
| F • Release candidate | Import, create, play, save, recover and export a world | Decide release readiness from evidence and remaining risks |

A is a first playable. C is the proposed integrated demonstration. Neither establishes commercial readiness. Do not treat the full vision as a fixed first-release promise.

## 2. How to use the backlog

Each ID below is a proposed work package. Within each phase the prerequisites are the earliest meaningful dependencies. A phase gate includes every listed package in that phase unless a scope change is explicitly recorded. A small experiment may use synthetic data ahead of its parent feature. It cannot substitute for the integrated acceptance test.

**Effort bands** describe uncertainty and coordination, not calendar duration. S is one bounded interaction or rule. M connects several records or screens. L crosses systems and should be split after its first experiment. X is an unresolved feasibility question that requires a decision before scaling. Limit active work to one main player journey and one bounded investigation.

**Reference key.** DA references the Data Architecture Document. SIM refers to the Simulation Design Document. UI refers to the User Interface Design Document. V01–V15 refer to the TDD acceptance suite. A signed-off gate includes a dated demonstration note, comparison to the expected result, known defects and an explicit proceed, revise or reduce-scope decision.

## 3. Phase 0 • Design and feasibility

### Work possible before programming

| ID | Design package | Exit evidence |
| --- | --- | --- |
| P01 | Freeze the baseline and record assumptions | GDD Review 46 and TDD v0.1 revision 2 linked to the four supporting drafts. Distinguish player decisions from proposals. |
| P02 | Paper-test the founding economy | Reconcile 24 residents, 8 households, 720 person-days, 1,000 crowns and a proposed hold of 600. Confirm the player can see 30 days of initial food and 400 uncommitted crowns. |
| P03 | Walk through the five interface mockups | A reviewer explains a blocked lot, a road phase, a gate receipt and a historical knowledge gap from the proposed screens. |
| P04 | Select measurement conditions | Record proposed hardware, active citizen count, normal day duration, test path, save size budget and maximum tolerable pause before performance claims. |
| P05 | Record scope exclusions and authorization boundary | Local single-player first. Separate later decisions for multiplayer, cloud services, dependency procurement and implementation. |

### Technical investigations after separate implementation authorization

| ID | Band | Requires | Experiment and decision |
| --- | --- | --- | --- |
| X01 | X | P01, P04, P05 | Define a repeatable capture route and comparison criteria for overhead, street, tunnel and canopy views. G01 supplies the renderer. |
| X02 | X | P01, P02, P05 | Repeat a delivery with a paused clock, accelerated clock, different worker ordering and no camera. Require equivalent normalized outcomes. |
| X03 | X | P01, P04, P05 | Measure compact current state, history growth, branch restore and one interrupted save. Choose the storage candidate and recording budget. |
| X04 | X | X01, X02 | In a headless spatial fixture, cut a tunnel under a shop with a protected canopy above. Move across the cell boundary. Confirm independent access, permissions and shared anchor coordinates. G10 checks visual continuity. |
| X05 | X | X02, X03 | Estimate distant simulation cost and compare repeated household updates with safe interval advancement. Document the first workload where time stops keeping up. |

**Stop conditions.** If the camera changes outcomes, fix simulation authority. If world history grows unsustainably, measure each retention class separately. If the engine cannot present stacked geometry at the trial scale, compare a smaller loaded area and a second presentation approach before producing additional artwork.

### Phase G • Graphical feasibility before the first playable

**Scope.** Establish the custom Rust engine and wgpu renderer against the ten approved concept references. Use the farming village as the first integrated scene. Pair graphics work with the headless X02, X03 and X05 experiments. Use X01 to define the camera route and X04 to check connectivity across layers. One developer can alternate those tasks. No production economy, combat, government or complete town simulation is required for G10.

| ID | Band | Requires | Experiment and acceptance evidence |
| --- | --- | --- | --- |
| G01 | X | X01 | Native Rust and wgpu frame, input, camera and repeatable capture. Record adapter, graphics limits, resolution and baseline frame cost. |
| G02 | M | G01 | Stylized sun, shadows, ambient color and fog. Verify roof and entrance readability in sunlight and shade. |
| G03 | L | G01 | Stream seeded terrain and animated river. Cross a cell boundary at street height without a crack or shifted bank. |
| G04 | M | G02 | Generate painted stone, timber and roof surfaces. Compare repeated tiles, color consistency and distant shimmer. |
| G05 | L | G04 | Generate cottage kits through the internal asset preview. Lock a door, reroll a roof, regenerate after reload and preserve the footprint. |
| G06 | M | G03, G04 | Vary trees, grass, crops and flowers. Demonstrate instancing, wind and distance changes without obstructing paths. |
| G07 | L | G03, G04 | Fit fences, dirt roads and a stone bridge to uneven ground. Check approach grade, visible gaps, alignment and clearance. |
| G08 | L | G02 | Combine curated character bases, rigs and motion with generated appearance. Show two distinct silhouettes walking and one livestock type moving. |
| G09 | M | G02, G05 | Transition daylight to dusk and night. Keep windows, lanterns and magical lights distinct without losing the lane. |
| G10 | X | G05, G06, G07, G08, G09, X04 | Integrate the village walkthrough below. Record native images, camera path, preparation time, memory and visual defects. |
| G11 | X | G10, X05 | Repeat districts at increasing density. Compare cold and warm runs, on-screen objects and simulated residents independently. Identify the first bottleneck and retest one mitigation. |
| G12 | X | G10 | Evaluate the shared scene through WebAssembly and WebGPU. Check loading, storage, memory, camera controls, visual losses and export. Record full, reduced, viewer-only or deferred scope. |

**G10 review route.** Survey ten to twenty varied cottages, a working windmill, fields, fences, animated vegetation, livestock, dirt roads, a river and bridge. Descend from an overhead view, cross the bridge, approach one marked cottage and return at night. Repeat after unloading the region. Try a road preview over grass. Preserve the same doors, route, structural features and identities. Use concept 02 as the principal reference and 01, 08, 09 and 10 for secondary checks.

**Native gate.** Review the fixed-route captures alongside the references. Record silhouette readability, material repetition, obvious intersections and abrupt detail changes. Apply TDD §§17.1 and 17.4 trial budgets. Compare headless outcomes with observed runs. Archive measurements and a proceed, revise or reconsider decision. A01 requires G11 and a successful native gate. G12 can continue independently and does not block Windows. If browser testing defers, preserve its rationale and never promise browser delivery.

**Package count.** 62 total across preparation (5), technical investigations (5), graphics (12) and A through F (40). X01 establishes the evaluation conditions. G01–G12 provide the graphics evidence. A remains the first playable city simulation.

## 4. Milestone A • The Market Road

**Demonstration.** Start paused on empty terrain with zero residents. Draw a dirt road, paint homes, open a market, grow a first crop and watch a local delivery replace an import. Close one route, explain the shortage and recover. Save in the middle of the problem.

| ID | Band | Requires | Deliverable and observable acceptance |
| --- | --- | --- | --- |
| A01 | M | X02, X03, G11 | Shared clock, identity, commit history and save boundary. A pending action survives loading once. DA01, SIM01. |
| A02 | M | A01, X04 | Empty paused valley in Free Build. Keep the original expedition as an optional scene. AV01–03. |
| A03 | L | A02 | Dirt and cobblestone roads, one junction, manual closure and connected entrances. A wall prevents physical access. DA02. |
| A04 | L | A02, A03 | Households, jobs, home selection, zoning and site reservations. Two applicants cannot claim one vacancy. DA03, SIM03–04. |
| A05 | L | A04 | Farm, outside supplier, market, stock reservations and reachable customers. A missed delivery leaves goods with the carrier. SIM05–07. |
| A06 | M | A03, A05 | Available funds, work orders, automatic progression and cancellation. Completed work and consumed material stay accounted for. UI06. |
| A07 | M | A04, A05 | Inspector, alerts, family favorites, overhead and street observation. The same resident can be found after moving. UI05, UI08, UI14. |
| A08 | M | A06, A07, X05 | Repeat the village with 100 synthetic residents, a save during closure and accelerated recovery. Record load and response times. |

**Gate A.** Run V01, V04 and V06 using the small fixture, including a minimum stair and material-sale case where needed. Observe a newcomer attempting to house and feed a family in ten active minutes. Treat hesitation as a design finding. If players need a narrated explanation, revise the controls before adding systems.

## 5. Milestone B • Three Neighborhoods

| ID | Band | Requires | Deliverable and observable acceptance |
| --- | --- | --- | --- |
| B01 | L | A08 | Layer selection, cutaways, streamed cells and origin changes. A named traveler crossing a seam stays selectable. |
| B02 | L | B01 | Excavation, material recovery, support, protected trees, stairs and canopy platforms. A cut cannot duplicate stone. |
| B03 | L | B02 | Humans, dwarves and elves in layered mixed-use parcels. Test strict, preferred and open districts with one mixed household. |
| B04 | L | B02, B03 | Multileg transfers and freight lifts. Closing a stair affects workers and leaves an independent freight route open. |
| B05 | M | B03, B04 | Wear paths, formalization, tree naming, conservation and natural recovery. No unauthorized frontage appears. |
| B06 | M | B04, B05 | Walk and ride through connected districts. Run a 1,000-resident trial and compare loading, clarity and journey consistency. |

**Gate B.** Run V02 and V03. Verify a ship or route fixture at the wrapping seam. Find a forge, an upstairs tenant and a mine beneath the same address. Confirm each has the correct authority. Failure to read stacked space calls for better isolation and guided selection before expanding world height.

## 6. Milestone C • Lantern Street

| ID | Band | Requires | Deliverable and observable acceptance |
| --- | --- | --- | --- |
| C01 | L | B06 | Editable road sections, phase comparisons, variable width and legal widening. Lock a historic frontage and preserve its entrances. |
| C02 | L | C01 | Scheduled street, rerouting, working stalls, event override and clearing. Test the 08:58 obstruction through evening use. |
| C03 | L | B06 | Named merchant, foreign town, twelve crates, actual route, staff, queue and receiving depot. |
| C04 | L | C03 | Treaty terms, tariff assessment, bridge concession and balanced receipt. Reload before release with a paid assessment. |
| C05 | M | C02, C04 | Cargo splits and porter handoffs. Inspect eight delivered crates, four remaining and eleven paid crowns. UI09, DA-C. |
| C06 | L | C03 | Acquire a forge, assume disclosed debt, honor a pending order and resell it. Inspect both dated titles. |
| C07 | L | C01 | Water, sanitation, service coverage, mana networks, outages and emergency priority. Diagnose a seven-unit local deficit. |
| C08 | X | C05, C06, C07 | Run integrated V05 and V07. Benchmark 10,000 active residents plus distant obligations and compare results to the smaller scenes. |

**Gate C.** A reviewer can explain both tariff beneficiaries, verify the actual recipient of each lot and solve a market closure using two different remedies. The slower hardware profile gets its own result. Reduce the proposed active area or simulation speed if measured budgets fail. Preserve transaction correctness.

## 7. Milestone D • The Breach

| ID | Band | Requires | Deliverable and observable acceptance |
| --- | --- | --- | --- |
| D01 | L | C08 | Place a whole castle from the special buildings palette. Verify site protection, automatic construction, recovered stone, local staff and distinct effects on patrols, shelter and supplies. |
| D02 | M | D01 | Geological survey, connected cavern, habitat and discovered evidence. An unobserved chamber remains undisclosed. |
| D03 | L | D02 | Research through work and directed study, independent adventurers, retreat, party spectating and recovery. |
| D04 | L | D03 | Injury, care, timed revival and estate. One person cannot simultaneously revive and pass assets to heirs. |
| D05 | L | D01, D03 | Optional strategic defense, evacuation, logistics, commander decisions and nonviolent equivalents. |
| D06 | M | D04, D05 | Repeat the same site with threats disabled, observed combat and offscreen combat. Validate V08, V09 and peaceful progress. |

**Gate D.** The mine's discovery has a physical cause. Voluntary exploration works without war. The player can keep building while the party travels and return to the same encounter. If combat production threatens city-building quality, limit encounter variety before sacrificing safe routes, agency or city management.

## 8. Milestone E • Generations

| ID | Band | Requires | Deliverable and observable acceptance |
| --- | --- | --- | --- |
| E01 | L | D06 | Family trees, long-lived witnesses, succession, adoption, advisors and mandate limits. Recover a founder through both family and property views. |
| E02 | L | E01 | Multiple settlements, trade fleets, governors, treaties, changing borders and independent town failure. Preserve signatories after succession. |
| E03 | L | E01, E02 | Material provenance, museum display, knowledge transmission, official accounts and commemorations. Trace a miner's lantern without inventing a missing owner. |
| E04 | X | E03 | Time advancement and archives. Measure ten years, a century and a millennium separately. Stop at a selected event and verify branch integrity. |
| E05 | L | E04 | Procedural historical eras, watchable generation, founding checkpoints, successor civilizations and reclaimed castles. Compare generated estimates with live records. |
| E06 | M | E05 | Validate V10, V11 and V14. Publish supported depth, storage estimates and representation limits to the design team. |

**Gate E.** A second civilization can visit a ruin, recover an object, consult a surviving witness and compare what was known against what happened. An earlier branch cannot inherit future facts. History retention must be measured before selecting public world-age options.

## 9. Milestone F • Creation and release readiness

| ID | Band | Requires | Deliverable and observable acceptance |
| --- | --- | --- | --- |
| F01 | L | E06 | World editor, templates, reusable roads, authoring history, validation and isolated tests. Publishing cannot change a source world. |
| F02 | L | F01 | Visual scenario rules, persistent timers and objectives. Interrupt The Last Ferry on day 89 and prevent an obsolete reward. |
| F03 | L | F01 | World packages, asset dependencies, attribution, independent branches and safe current-format copies. An incompatible import leaves the original intact. |
| F04 | L | E06 | Illustrated histories, labeled reconstruction, selectable time-lapse coverage, progress, cancellation and export validation. |
| F05 | M | F02, F03, F04 | Repeat onboarding, large text, keyboard navigation, audio-off tasks, localization layout and immersive return controls. |
| F06 | X | F05 | Long-session performance, disk exhaustion, interrupted saves, regression fixtures, recovery and release decision. Run V12, V13, V15 and the full prior suite. |

**Gate F.** A second user can open a permitted shared world, start an independent civilization, understand missing assets, complete a scenario and export an account of play. Require current-format integrity. Cross-version upgrades remain deferred. Recovery and accessibility are ongoing work from A, with a final integrated check here.

## 10. Dependencies and scheduling

```mermaid
flowchart TD
    P["Design review"] --> X["X • Parallel simulation trials"]
    P --> G["G01–G10 • Village"]
    X --> G
    G --> N["G11 • Desktop decision"]
    G --> W["G12 • Browser decision"]
    N --> A["A • Market Road"]
    A --> B["B • Three Neighborhoods"]
    B --> C["C • Lantern Street"]
    C --> D["D • The Breach"]
    D --> E["E • Generations"]
    E --> F["F • Creation and release"]
    X --> R["Save and history fixtures"]
    R --> C
    R --> E
    A --> U["Accessibility and usability checks"]
    U --> C
    U --> F
```

For one developer, work down the main chain and repeat the supporting checks at each milestone. If specialists join, interface studies, art direction and sound sketches can proceed from a frozen scene brief. Require the same identity and state contracts across streams.

**Forecast method.** After A, record actual effort per package, separating design, implementation, content, validation and rework. Estimate subsequent packages using observed comparable tasks. Maintain optimistic, likely and adverse ranges. Keep unresolved X items separate until timeboxed investigation yields a decision. Reforecast after B and C. No date can be justified yet from this design alone.

## 11. Scope pressure and decision rights

| Pressure | First reduction to consider | Preserve |
| --- | --- | --- |
| Excessive world memory | Fewer simultaneously rendered cells, lower decorative variety | Identity, route continuity and branch ownership |
| Expensive history | Reduce optional recordings, summarize routine closed orders | Protected ancestry, significant facts, occupancy and provenance |
| Too many complex controls | Collapse low-use tools and supply stronger presets | A path to advanced editing and clear explanations |
| Content production | Fewer cosmetic sets, examples and creature variants | Distinct planning choices and one complete example per supported system |
| Unreliable acceleration | Offer a lower maximum speed or shorter jumps | Correct deadlines, food use and event stops |
| Unproven distribution | Start with local package exchange | Independent copies, attribution and validation |

Any removal of approved gameplay, reduction in permanent records or change to multiplayer assumptions requires an explicit scope decision. Log the affected GDD section, evidence, alternatives and consequence before changing the baseline.

## 12. Evidence and closure

For each gate retain the smallest reproducing world, relevant settings, action sequence, expected and observed outcomes, machine profile and summary metrics. Avoid accumulating repeated captures and lengthy logs. Keep one minimal reproducer for the current format. Classify irreversible data loss, duplicated transactions, inaccessible mandatory controls and missing protected histories as blockers.

## 13. Desktop delivery sequence

**Owner direction, 20 December 2026.** The current graphics are sufficient to continue gameplay development. Keep the original PDF as a visual reference. Prioritize simulation and player decisions in Alder Vale.

**Priority across milestones.** Apply AV15–16 to new work. Demonstrate autonomous progress, a disruption, an observable consequence and recovery in the shared city. Prefer richer resident, institutional and economic behavior over additional placement controls. Preserve strategic choices and optional authoring. In Generations, observe households forming ties, inheriting and adapting to change without directing each family event.

Each row is a substantial integrated review. Work through packages inside the row without asking the player to approve individual IDs. Treat B–F as dependency groups with separate acceptance gates, not estimates of how much fits into one chat. Continue unfinished work in a fresh session using the game tracker. Run the relevant gate above before claiming completion. Keep human observation and sign-off separate from automated evidence.

| Review | Scope and dependency | What the player should be able to demonstrate |
| --- | --- | --- |
| A extension • A17–A24 | Next. Build on Properties and reconcile A01–A16 trials. | Start from empty land, watch a neighborhood supply itself, interrupt delivery and correct the shortage. See the detailed game PLAN. Gate A remains open. |
| B • Three Neighborhoods | After A, B01–B06 | Travel between surface, mine and canopy. Block one link and verify independent access, habitat and eligibility. Run V02–03 and the 1,000-resident trial. |
| C • Lantern Street | After B, C01–C08 | Change a busy road, trace actual freight, tariffs and ownership, then recover a water or mana outage. Run V05, V07 and the 10,000-resident trial. |
| D • The Breach | After C, D01–D06 | Observe a staffed castle, discover a site, follow an expedition, compare peaceful play and resolve injury or inheritance once. Run V08–09. |
| E • Generations | After D, E01–E06 | Follow a family, governors and a traced artifact across settlements, succession and historical branches. Run V10, V11, V14. |
| F • Creation and release | After E, F01–F06 | Author, validate and share a world, replay a scenario and export history. Check accessibility, recovery, V12, V13, V15 and regression gates. Apply AV11 until explicitly lifted. |
| G12 • Conditional investigation | Independent after G10, only if browser work is requested | Record measured scope before promising browser play. Windows desktop remains primary. |

The original P, X, G and A01–A08 tables describe objectives. The game TASKS log records actual trial coverage. A09–A16 added immediate editing, cached rendering, zoning, frontage, demand, automatic work, movement and responsiveness checks. Alder Vale and Properties supersede the small fixed roster and single-tile assumptions. Experiments and screenshots do not close the production gates. Preserve the original B–F package descriptions and use the revised entry and save rules throughout.


## 14. Living civilization | P43–P66

Continue in Alder Vale Free Build. Keep the normal 20,000 crown treasury, automatic private development and shared levels. Test decisions, consequences, recovery and current-build save replay. Record evidence in the game tracker. These are planned outcomes. Earlier prototypes and automated checks leave player acceptance open.

| Milestone | Playable outcome |
|---|---|
| P43 Population | Births, aging and deaths change the live population, mouths to feed and available workers. |
| P44 Families | Follow marriages, parents, heirs and household inheritance through a generational change. |
| P45 Housing | See neighborhood desirability, overcrowding and homelessness create demand and watch families find housing. |
| P46 Careers | Observe education and employment develop skilled labor and improve productivity. |
| P47 Wealth | Track poverty, class distribution and mobility through changing family accounts. |
| P48 Justice | Trace crime, policing, case outcomes and public safety back to local conditions. |
| P49 Production | Follow raw materials through multiple industries and diagnose a missing input. |
| P50 Regional markets | Trade imports and exports at changing commodity prices. |
| P51 Enterprises | Follow firms from formation to expansion, competition and possible bankruptcy. |
| P52 Institutions | Expand specialist services in response to new needs. |
| P53 Public budgets | Allocate departmental funding and observe maintenance backlogs and recovery. |
| P54 Economic cycles | Respond to recessions, prosperity and credit crises. |
| P55 Cultures | Distinguish the needs, preferences and traditions of different peoples and mixed communities. |
| P56 Magic | Sustain magical professions and institutions through the mana economy. |
| P57 Culture | Follow religion, festivals and changing traditions across generations. |
| P58 Neighbors | Observe neighboring civilizations grow and respond autonomously. |
| P59 Diplomacy | Pursue alliances and treaties and resolve competing interests. |
| P60 Optional conflict | Compare peace with war, sieges, territorial changes and reconstruction. |
| P61 Seasons | Adapt to weather and seasonal agriculture. |
| P62 Crises | Contain disease and respond to disasters and emergencies. |
| P63 Politics | Follow factions, elections, changes of leadership and rebellion. |
| P64 Objectives | Pursue dynamic goals and achievements shaped by the civilization. |
| P65 Continuity | Carry live generational change and its consequences through historical time. |
| P66 Scale and balance | Profile long large-city sessions, saves and memory, then balance diverse funded campaigns. |

P43–48 cover living residents. P49–54 deepen economic management. P55–60 expand the fantasy world. P61–66 address long-term play. Keep the release and independent observation gates in section 13.

## 15. Road to 1.0 | Alder Vale Free Build

These are review milestones. Keep the existing city, normal 20,000-crown opening, automatic development and AV11 fresh starts. Run funded regression checks and record evidence for every local main commit. Use section 13 for the release decision. Keep open gates visible even when an implementation lands.

| Review | Work and exit evidence |
| --- | --- |
| R4 Design audit | Map the original GDD, AV01–16 and V01–15 to playable paths and unproven details. Establish a funded baseline. |
| R5 Management | Make a recurring city dilemma actionable, show its costs and alternatives and verify autonomous response and recovery. |
| R6 Economic balance | Give mature towns a meaningful budget constraint. Compare normal and challenging conditions over multiple years, including reload. |
| R7 Food and infrastructure | Exercise rapid expansion, freight interruption and recovery. Trace missed portions, custody and staffing without free relief. |
| R8 Population and performance | Measure active population, simulation time, memory, save and continuation at scale. Target 10,000 active residents and record any limits. |
| R9 Civilizations and late game | Introduce distinct cultural choices with long-term consequences and verify divergent outcomes. |
| R10 Onboarding and accessibility | Guide the first household through live evidence and recovery. Test keyboard and grayscale and observe an unaided newcomer. |
| R11 Presentation and sound | Improve visible feedback, provide optional audio and preserve silent play. Check captures and audition on hardware. |
| R12 Extended beta | Run repeatable funded campaigns across seeds and disruptions, stress saves and fix regressions. Record independent human impressions separately. |
| R13 Release candidate | Package and retest the extracted Windows build. Decide go or hold against A–F, accessibility, scale, independent player and clean-machine evidence. Do not declare 1.0 with open release gates. |

## 16. Follow-up to the original design audit

Alder Vale remains a single fresh Free Build city with a normal treasury. Keep the original audit visible. Track human acceptance separately from the automated trials.

| Delivery | Evidence required |
| --- | --- |
| R14 Street works | Account for stone after sale and cancellation. Restore a stranded forge. |
| R15 Regional circuit | Follow payment, wrap, interruption and reload. |
| R16 Gate and lift safety | Exercise fault boundaries and both remedies. Reserve descent power. |
| R17 Expedition | Compare timely revival and inheritance. |
| R18 Leases | Compare stacked rent with and without foot access. |
| R19 Families | Retain parental roots through relocation. |
| R20 History | Replay dated events with camera controls and export. |
| R21 Advisors | Appoint trained residents and protect career records during a move. |
| R22 River | Balance reservoir, irrigation and cargo passage. |
| R23 Workers | Compare route builds with serial and parallel walks. |
| R24 Save recovery | Lock real slots and recover from failed writes. |
| R25 Candidate | Repeat funded endurance, capture, extraction and active-city tests. Maintain the release hold until independent acceptance. |

## 17. First settlement and landscape

R26 follows the owner playtest. Expand Alder Vale to 124 by 124 tiles per level. Retain hills beneath occupied land. Reserve the river for water, road bridges and riverside details. Lead the player through a skippable interactive opening on their actual empty map. Let dwarf and elf families start connected underground and canopy neighborhoods automatically. Keep optional player controls. These directions supersede the original fixed map size and manual-only workflow.

R27 tests the same opening with the normal treasury. Check that new players can reach every highlighted plot, visit occupied dwarf and elf settlements, return to the surface and continue for a month after saving. Retain the option to skip at any step. Show broken access on family sites and allow canopy development on existing trees while respecting root protection.

R28 keeps normal controls visible through First settlement. Highlight and enable only the requested gameplay action. Roads and zones must use the Free Build left-button drag, preview and release. A click or Enter cannot fill a road or zone. Keep unfinished tiles highlighted and retain Skip.

R29 integrates homes with each level. Set Mine entrances into the rock with lit arches and stone paths. Wrap Canopy galleries around living trunks and connect them with plank walks. Show actual occupied lots, traversable links and family landings in both First settlement and Free Build.

R30 shows real elven homes, walks and traffic above the surface town. Surface navigation reaches the galleries with Inspect and mouse wheel zoom. Keep Canopy for elevated editing. Mark dwarf entrances with illuminated stone portals and working locations for lifts. Inspect opens the corresponding underground shaft.

R31 pulses the current tutorial target while keeping every label visible. Support steady outlines, optional Windows speech, original music, location ambience, audible tool feedback and silent play. Ensure gown hems cover the moving knee and boot tops throughout the walk cycle.

R32 ships short English neural voice clips for all 26 tutorial steps and the paused reminder. Keep playback offline and leave quiet gaps between ambient events. Check pronunciation, music balance and hiss on speakers and headphones.

R33 opens Alder Vale on Home. Offer Continue for the most recent verified town, guided and empty starts, six independent local save slots with backups, persistent display, sound, gameplay and key settings, and confirmed quit. Retain the original slot. Defer Steam Cloud integration.

R34 follows the river curve with bridge-style stone retaining walls and coping along cleared residential and commercial landings. Preserve natural banks outside these sites and keep docks, boats and bridge openings clear.

R35 staggers daytime visits between nearby homes along connected roads. Keep household shoppers and staff available, preserve evening market outings and return visitors home. Rotate the residents visible at their doorsteps.

R36 allows planting across open ground, vacant zones and finished residential back gardens. Preserve zoning and reserve planted tiles until tree removal. Skip occupied and unsafe locations during drags.
