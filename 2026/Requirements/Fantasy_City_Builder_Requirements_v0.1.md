# Fantasy city builder | Design and requirements v0.1

> **19 December 2026 | Desktop revision 2.** Section 2 governs normal play and prototype compatibility. The Development Roadmap governs sequencing. File names retain the original version for existing references. The dated Review 46 text below supplies background where consistent.

Working concept for discussion • December 18, 2026

**Approved direction • Review 46**  |  Custom Rust engine with wgpu rendering. Windows desktop first. Phase G tests the procedural asset pipeline and stylized, hand-painted fantasy look before the first playable village. Browser delivery through WebAssembly and WebGPU depends on G12. This revision covers design only.

## 1. The promise

Draw a road to a mountain, encourage a dwarven settlement, and watch a mining town grow inside the cliff. Follow the ore cart down to a shared market and see what the town has done to the city around it.

The player is a city planner. They decide where growth can happen, pay for public works and respond to problems. Households choose homes, businesses choose sites, and guilds choose contracts. The player can inspect any of those choices.

**From the brief** • Player-drawn roads, automatic development, mixed and specialized districts, distinct peoples and habitats, a working economy, adventurers and creatures, a gentle start with room for mastery.

**Proposed defaults** • Single-player PC sandbox, one persistent city, pause and variable speed, optional threats, indirect control of adventurers. These are design choices to test. All numbers below are prototype targets.

## 2. Default game and acceptance tests

**Owner direction, 19 December 2026.** The main experience is watching a city respond to decisions. The player shapes roads, districts, public sites and priorities. Residents, businesses, guilds and public institutions organize routine work. Spend development effort on their choices, relationships, constraints and consequences before adding more construction tools. These decisions supersede earlier requirements for manual castle design and repeated construction approvals in ordinary play. Detailed plans may still describe how the simulation builds or restores a site.

Alder Vale is the reference for ordinary new games. These decisions supersede conflicting opening examples in SET02, FND01–09, OPEN01–08, UI04, UI06 and A02/A06. Expedition budgets, camps and visible arrivals belong only to explicitly chosen scenarios. East Ford remains a separate test scene. A new city needs no founding ceremony, mandatory tutorial, entry road or pre-existing settlement. Preserve world history, advanced origins and later campaign options as separate design goals.

| ID | Player experience | Acceptance test |
| --- | --- | --- |
| AV01 | Start paused on natural terrain with room to expand. The current trial is 96 × 96 editable squares. World size remains a scaling question. | Start twice. Verify zero people, buildings, roads, zones, camp, store and well. Wait, move the camera and edit. No clock, construction, upkeep or migration advances. |
| AV02 | Draw roads anywhere legal. Preview the whole drag and show its committed result immediately, including junctions. | While paused, lay intersecting dirt and stone roads. Paint homes green, commerce blue, industry yellow and agriculture orange. Provide labels as well as color. Undo and redraw before playing. |
| AV03 | Draw private zones. Let builders choose legal sites and progress automatically when time runs. | Resume with homes by a road. Households arrive without approvals, spending prompts or a founder quota. Unserved land stays zoned. Restore access and observe growth without repainting. Inspect demand and site constraints separately. |
| AV04 | One property can span multiple squares. Give each a road entrance, setbacks and usable grounds. | Inspect from opposite corners. Show one identity, one project and its footprint. Count a service or household once. Overlaps, map-edge wrapping, roads through occupied yards and partial demolition are invalid. Recompute access after a road change. |
| AV05 | Housing capacity and arrivals determine population. Household sizes vary. Residents create demand for food, shops, employment, industry and specialized services. | Compare two neighborhoods on separate road networks. Change access and show who is served, pending or short. Explain the cause, units and remedy. Extra zone paint alone creates no customers. |
| AV06 | Agriculture grows as an entire working farm. Reserve a farmhouse, barn, access yard, storage and cropped ground together. | A thin strip cannot become independent crop businesses. A fitting roadside site can develop with demand. Removing any constituent clears one farm. A farmhouse adds no residents unless explicitly occupied in the simulation. |
| AV07 | Specialized buildings are individual player decisions. Keep the catalog extensible by service and local environmental need. | Preview one footprint and its entrance. Allow a clinic, school or complete castle on bare land or over any mix of unclaimed zoning without erasing first. Replace only the footprint. Protect roads, projects and occupied properties. Undo restores the prior paint. An invalid placement changes nothing. Click or drag once to reserve one site even before roads exist. Show the entire pending site while paused. Build automatically when running with road access at the entrance. Diagnose missing access or capacity. |
| AV08 | Undo and redo a complete gesture. Preserve the prototype's whole-world rewind while it is used. | Erase from the garden, undo, redo and undo again. Restore the property, occupants, time and service totals consistently. Pause on restore. A new edit clears redo. Explain any intervening simulation rewind. Future economic compensation requires an explicit design change to this behavior. |
| AV09 | Show camera and time controls in play. Keep scale believable from planning height down to doors and pedestrians. | Rotate, tilt, pan, zoom and reset. Picking stays under the cursor. A human fits through a doorway, dwarves are visibly shorter, and people remain grounded. Review intersections for overlaps and buildings for usable yards. |
| AV10 | Input must remain responsive while paused and under growth. | Measure input to visible preview, commit latency, frame times and simulation work separately on Alder Vale. Compare like-for-like empty and populated runs at normal and accelerated speed. Record workload, hardware and outliers. A frame counter alone cannot establish responsiveness. |
| AV11 | Support a fresh start on every build. Cross-version map and save support is suspended until the owner explicitly requests it. | Round-trip current state, including pending work. Reject incompatible or damaged input without modifying the live world or source file. No old-format readers, converters, upgrade fixtures or compatibility-only branches are required. This also governs later migration tasks until reactivated. |
| AV12 | Build underground and canopy neighborhoods directly in Alder Vale Free Build. | Start empty. Choose the addresses, extend tunnels and decks, connect roads, place services and grow households. Switch layers in the same town. Share time, population, undo, save and load. A separate prepared scenario cannot substitute for player construction. |
| AV13 | Build Lantern Street directly in Alder Vale Free Build. | Mark streets in the existing town, set trade sites, inspect receipts and manage utilities across the shared city. Keep the empty paused start, layer controls, common clock, undo and save. Use populated examples for verification only. |
| AV14 | Choose a castle type as a special building alongside clinics and schools. Play The Breach in Alder Vale. | One placement reserves the whole site. Generate the layout, entrance, defenses and upper rooms automatically. No separate approvals, component placement or scenario. Observe patrols, shelter or supplies, discover a cavern, sponsor an expedition and keep building during peaceful or armed responses. Share time, undo and save. |
| AV15 | Prioritize simulation and observation throughout ordinary play. | After choosing a site, policy or objective, let time run while watching another district. Confirm that agents undertake routine work independently. Identify who did what, what changed and why. Interrupt a required resource or route, inspect the cause and restore it. Eligible activity resumes without reissuing routine orders. Reload and replay the same interval. |
| AV16 | Let players intervene at meaningful decisions. | Keep roads, zoning, civic siting, policy changes, opt-in risks and strategic overrides available. Provide a working default for recurring tasks. Ask for a decision when goals conflict, risks change or an irreversible commitment needs consent. Routine shifts, supply allocation and construction stages proceed automatically under the chosen policy. |

### Current trial values

| Use | Frontage × depth in squares | Grounds and capacity |
| --- | --- | --- |
| Homes | 1×1, 1×2 or 1×3 | Set back the cottage even on compact sites. Use deeper land for lawns, gardens, paths and trees. One household of 1–6 in this trial. |
| Commerce / industry | 1×1 through 2×3 as space permits | Stall, store or workshop with a working yard. Current coverage is 12 / 16 residents respectively. |
| Farms | 3×2 or 2×3 minimum, up to 4×4 | One business serves 36 residents in the capacity model. |
| Clinic / school | 2×2 / 3×2 | One building serves 30 / 24 residents respectively. |
| Keep / Refuge / Citadel | 3×3 / 5×5 / 7×7 | One surface property each. One worker patrols, two open 24 extra shelter places or three prepare supplies for the connected district. |

Treat these as tuning values. Alder Vale's current capacity counters and sample walkers demonstrate demand and movement. They do not establish actual goods delivery, staffing, wages or individual trips. The next playable test must make a shortage traceable from a household to a specific supplier and route.

## 3. Planning tools

### Land use and development

| Use | Grows automatically | Demand signal | Main constraint |
| --- | --- | --- | --- |
| Residential | Cottages, burrows, tree homes, halls | Households looking for homes | Access, habitat, food and employment |
| Commerce | Stalls, shops, inns, taverns | Unmet purchases and visitors | Customers and deliveries |
| Agriculture | Homesteads, fields, pastures | Food and fiber orders | Soil, water and freight access |
| Extraction | Mines, quarries, woodcutters | Raw material orders | Deposits, forest health and access |
| Workshops | Mills, smithies, breweries, enchanters | Orders for finished goods | Inputs, skills, traffic and disturbance |
| Civic sites | Player places wells, bridges, gates, guard posts and guild halls | Coverage gaps | Capital, staffing and upkeep |

Offer homes, commerce, industry and farms immediately. Add extraction when suitable resources exist. Later allow homes above shops. Mixed land use and a mix of peoples are independent settings.

### A zone has four independent choices

1. **Use** determines which activities can develop.
2. **Community** defaults to open. Choose a single people, a saved group such as Humans + Elves + Dwarves, or a custom list including Orcs and Goblins. A preference favors applicants. A restriction limits eligibility. Start with open and restricted only.
3. **Habitat** defaults to automatic. Surface, canopy and underground sites have different access rules. A dwarf can rent a surface cottage. A deep hall requires suitable rock and an entrance.
4. **Intensity** starts at village scale. Later allow town and city densities if freight and public services can support them.

For housing, community applies to incoming households. For commerce it applies to operators. Customers, workers and through traffic remain welcome by default. A change governs future vacancies. Preview affected lots and preserve existing occupants. Keep diplomatic alliances separate so a treaty change cannot silently invalidate a neighborhood.

### Development rules

Check legal use, space, road or path access, habitat and community eligibility first. Rank eligible sites by expected travel cost, local services, affordability and preferences. Show the strongest blocker when none qualify. Show why a winning site was chosen. Delay closure after a temporary shortage and display a recovery timer.

### Graphical feasibility • Phase G

Before milestone A, evaluate G01–G12 from the Development Roadmap. Use the approved ten images as style references. The G10 village includes a working windmill, ten to twenty modular cottages, river, bridge, fields, livestock, fences, lanes, animated vegetation and a day/night cycle. Keep the same building entrances while moving between planning and street views.

Retain generator revisions, seeds, locked parts and authored modifications. Use curated character bases and animation where appropriate. Run rendering-independent simulation tests alongside graphics work. G11 evaluates desktop scale. G12 considers a browser edition separately. The P identifiers below refer to the original playable requirements, distinct from the roadmap preparation tasks.

## 4. Original playable targets and later integration

Use a valley with two peoples. Add trade links and slopes for the relevant economy and habitat tests. Reuse validated village assets where available. Use simple stand-ins for unrelated tests. Each row is a feature that can be demonstrated independently.

| ID | Requirement | Acceptance check |
| --- | --- | --- |
| P01 | Pause, resume, accelerate and inspect the city. | While paused, inspect a cart and plan a road without spending upkeep or moving goods. |
| P02 | Draw dirt roads with cost previews, snapped junctions, demolition and cobblestone upgrades. | Crossing roads create a usable junction. Upgrading retains adjoining lots. Removing a link triggers rerouting or a warning. |
| P03 | Paint and erase land use along roads. | Occupied lots cannot overlap. A disconnected parcel shows its missing link. Reconnect it and watch it develop without repainting. |
| P04 | Simulate private development. | With demand, money and access, homes and shops appear without manual placement. Extra zoning alone cannot create customers. |
| P05 | Apply open, human, dwarven or combined eligibility independently of land use. | A human household cannot take a vacant dwarven-only lot. Changing it to open admits either people. |
| P06 | Support one hillside entrance serving underground homes. | Residents reach surface jobs through the entrance. Blocking the only exit shows stranded households and stops impossible commutes. |
| P07 | Bootstrap the economy. | Starting supplies, arriving households and outside trade allow the first farm and market to open without circular dependencies. |
| P08 | Track food, ore and tools. | A farm supplies a market. A mine supplies a smith. A smith exports tools. Delivered units leave the source inventory exactly once. |
| P09 | Route workers and carts over a capacity-limited network. | In the busy-road scenario a bypass reduces delivery time. A disconnected cart never delivers through empty terrain. |
| P10 | Charge for construction, road upkeep and emergency imports. Collect taxes and trade income. | Opening treasury plus income less expenses equals closing treasury. A preview shows the recurring cost of an upgrade. |
| P11 | Explain demand and shortages. | Selecting an empty lot or struggling market reveals a cause, highlights the relevant location and suggests a remedy. |
| P12 | Save and reload a city. | Save during a delivery. Reload with the same zoning, occupants, balances, cargo and destination. The delivery completes once. |

Use the revised Development Roadmap for sequencing. These P IDs describe feature tests, separate from Roadmap P01–P05. Hillside access and community eligibility belong to B. The economy tests span A and C.

## 5. Depth to add in stages

### Second playable build | The forest

Add elves, mature trees, canopy housing and a stair or lift connecting to surface paths. Preview lost homes and access before clearing trees. Test a timber shortage where logging is cheap but reduces canopy capacity. Allow conservation, imports and a longer route around the grove. Give the player layer visibility controls and a way to trace an entire trip across layers.

### Third playable build | The dungeon

A spider nest threatens a trade route. The player can fund a bounty, pay for patrols or divert carts. Adventurers meet at a tavern, buy supplies and decide if the reward is worth the risk. Resolve the expedition offscreen and show a report. Success restores access and brings silk to workshops. Failure increases demand for healing and leaves the bypass useful. With threats disabled, the same site offers voluntary exploration for silk.

### Longer-term candidates

| System | Planning decision |
| --- | --- |
| Gnomes and halflings | Fit compact workshops into busy blocks or preserve fertile hills for burrows and gardens. |
| Orcs and goblins | Create independent towns, trading partners or mixed districts. Assign hostility by faction and events. |
| Warriors, rogues, clerics, wizards and druids | Fund protection, scouting, healing, magical transport or forest restoration according to local needs. |
| Horses, oxen and ships | Choose fast couriers, heavy carts or port freight. Account for stables, fodder and loading queues. |
| Castles, walls, moats and dragons | Balance defense against gate congestion, upkeep and the cost of rebuilding. |
| Public services | Compare wells and aqueducts, sanitation, fire response, temples, schools and magical wards by travel time and capacity. |
| Government | Set tax rates, grant district charters, negotiate trade agreements and manage relations between guilds. |

## 6. Make complexity optional to inspect

Every alert should answer three questions. What happened? Why here? What can I change?

**Example** • The west market ran out of food. The farm has 42 units ready, but carts spend most of the trip waiting at the east gate. Selecting the warning opens the route. The player can widen the gate, add a second crossing or stock a warehouse nearby.

Show citywide trends for housing, food, jobs and treasury first. Offer overlays for traffic, fertility, habitat and service reach. Detailed panels show stock history, travel times, rent, migration and business profitability. Automate job assignment and ordinary deliveries. Introduce one new decision at a time.

## 7. Playtest and decision log

- Can a new player attract a household and feed it within ten minutes without spoken coaching?
- Can the player explain why a hillside lot is empty and make it develop?
- Can two players solve the same traffic problem differently and verify the result?
- After thirty minutes, does the player want to expand the same city? Ask what they would build next.
- Record where players guessed, which overlays they used and whether a favorite neighborhood emerged.

| Decision still open | Recommended starting point | What would change it |
| --- | --- | --- |
| Full underground map or entrances? | Entrances with inspectable interiors | Players want to design tunnel routes and second entrances more than surface expansion. |
| Hard restrictions or preferences? | Open by default, explicit restrictions available | Players repeatedly block growth accidentally. Test a preference option. |
| How much combat? | Optional threats and guild contracts | Playtests show players want to direct battles even when that interrupts city planning. |
| How large should cities become? | Benchmark a small town before promising a metropolis | Measure simulation speed, route recalculation and readability at increasing populations. |

## 8. Template for future requirements

Copy this for each feature. Keep examples of content separate from rules that apply across the whole game.

- ID, priority and milestone
- Player decision and intended benefit
- Preconditions and default behavior
- Rule and visible outcome
- Costs, tradeoffs and failure recovery
- Explanation shown to the player
- Acceptance check with a starting state, action and observable result
- Dependencies and questions to test
