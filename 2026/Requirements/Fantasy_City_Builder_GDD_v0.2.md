# Fantasy City Builder
## Game design document • Foundations • v0.2

December 18, 2026 | Working draft for design review | Companion to the v0.1 requirements outline

**Review status** • Six foundations confirmed on December 18, 2026. Chapter 1 is in discussion. Chapters 2 through 6 await detailed review. “From the brief” records the original direction. Specific mechanics, examples, tests and prototype scope remain proposals unless marked confirmed.

### Confirmed foundations

| ID | Area | Approved direction |
| --- | --- | --- |
| F01 | Game mode | Open-ended city management with an optional relaxed sandbox. |
| F02 | World | A large continuous map with surrounding countryside and external trade. |
| F03 | Vertical construction | Fully buildable underground, surface and treetop layers. |
| F04 | Roads | Freeform roads with optional grid snapping. |
| F05 | Community zoning | Players can choose a preference or a strict eligibility rule for a people or group. |
| F06 | Citizens | Named individuals with homes, jobs, families and daily activities. |

## 1. Game vision | GDD-001

**From the brief.** Build a fantasy city by laying out streets and zoning land. Watch different peoples create distinctive neighborhoods. Welcome newcomers to the genre while giving experienced players meaningful decisions about land, traffic, growth and society.

### Game vision review

**Confirmed goal.** Players can keep developing their city indefinitely and choose a relaxed sandbox. The detailed rules for each mode are still open.

| ID | Question | Status |
| --- | --- | --- |
| GV01.1 | Who is the player, and how do they experience the city? | Confirmed |
| GV01.2 | How directly can the player intervene in the lives of citizens and the operation of businesses? | Confirmed |
| GV02.1 | How does civilization progress, and who directs research? | Confirmed |
| GV02.2 | How should the game recognize success in an open-ended city? | Confirmed |
| GV03.1 | How common is magic in everyday city life? | Current discussion |
| GV03.2 | How should adventure and danger affect city life? | Open |
| GV04 | What setbacks should be possible, and which pressures can sandbox players turn off? | Open |
| GV05 | What should the player accomplish and feel in the first half hour? | Open |

### GV01.1 • Hybrid ruler and optional exploration | Confirmed

The player governs from the overhead planning view and can enter the city as a customizable ruler to walk its streets or ride a horse. The purpose is to experience the city the player built. The player can return to planning at any time.

- Every city management function, milestone and unlock remains available to players who never enter exploration mode.
- Walking and riding require no personal quest, character level or riding skill. The ruler has no RPG progression, survival needs or required combat.
- The ruler's optional presence is separate from the lives and professions of simulated citizens and adventurers.

**Acceptance checks.** Build a settlement and reach the same city milestones entirely from overhead. Enter a familiar market street on foot, ride through the city gate on horseback, then return to planning immediately without a trip back to the castle. Streets and buildings match the player's current city.

### GV01.2 • Citizen autonomy and business ownership | Confirmed

Citizens choose where to live, where to work and whether to start a business. The player can combine three approaches in the same city.

| Approach | Example response to a shortage of tools | Financial responsibility |
| --- | --- | --- |
| Private development | Zone workshop land near an iron supplier and let a smith decide whether to open. | The private owner bears the costs and earns the proceeds. |
| Government incentives | Offer a grant, tax break, subsidy or purchase contract to attract a smith. | The government funds the agreed incentive. The smith retains ownership. |
| Government ownership | Build and operate a public forge or purchase an existing private one. | The treasury receives operating income and covers expenses, including wages and losses. |

**Transfers.** The player can purchase an existing private business for the government and sell a government-owned business to a private citizen. Owning the forge lets the player offer jobs. Citizens still decide whether to accept them.

**Favorites.** Players can favorite an individual citizen or an entire family and return to follow their lives. Favoriting someone grants no authority over their decisions.

**Proposed checks.** Buy a working forge, run it at a loss to maintain tool supplies, then sell it to a citizen. Verify that each transfer changes ownership and records payment once. Future income and expenses follow the new owner. Favorite the smith and their family separately. After a job change, both favorites should still lead to the correct people.

**Open details for later chapters.** Decide which businesses qualify for transfer, how prices and offers work, what happens to employees and contracts, and which family events merit optional notifications.

### Examples of player and simulation decisions | Proposed

| The player decides | The simulation decides | How the player learns the result |
| --- | --- | --- |
| Where roads, bridges, paths and entrances go | Which routes people and cargo take | Trip tracing, queues and travel times |
| Where development is allowed | Which household or private business applies for a vacant site | Lot history and competing site comparisons |
| What communities a district welcomes | Whether eligible applicants want to settle there | Application counts and reasons for declining |
| Where to place public works | Which citizens can reach them and whether capacity suffices | Coverage by actual journey and waiting time |
| How to respond to a threat | Which adventurers accept a contract | Guild reports, changes in risk and restored trade |

### GV02.1 • Hybrid progression and research | Confirmed

Civilizations progress through a combination of population milestones, research, accomplishments and prestige. A sandbox option makes all unlocks available from the start. Availability is separate from the resources and workers needed to build and operate a facility.

| Source of progress | What it reflects | Illustrative example |
| --- | --- | --- |
| Population | Settlement growth | A growing town gains access to larger civic buildings. |
| Research | Knowledge acquired through practice and directed study | Smiths learn to produce stronger tools. |
| Accomplishments | What the community has achieved | Operating a successful port opens advanced shipbuilding opportunities. |
| Prestige | The civilization’s reputation | A renowned center of learning attracts scholars. |

**Research has two simultaneous sources of direction.** Citizens develop knowledge organically through their activities. The player can prioritize specific research areas while learning continues elsewhere. Players who leave priorities unset still benefit from citizens’ work.

**Example for review.** In a mining town, smelting and forging advance metallurgy. The player prioritizes agriculture to address a food shortage. Farmers still contribute through their daily work, and the town directs additional study toward improving yields. The smiths keep learning. The research view should show which activities contributed and what the priority changed.

**Proposed checks.** Compare two identical towns over the same season. Leave one undirected and prioritize agriculture in the other. Both should gain knowledge in fields their citizens practice. With capacity for directed study, the second should make more progress in agriculture. Switching priorities should preserve accumulated knowledge.

**Open for detailed design.** Decide how priorities allocate effort, how many can be active, how institutions contribute and which unlocks require multiple conditions. Population figures, prestige thresholds, technology costs and unlock examples remain illustrative.

### GV02.2 • Goals and measures of success | Confirmed

Standard play is open-ended. No achievement, title or completed project forces the game to end. Players can pursue several goals at once or concentrate on a single community. All six systems below belong to the long-term vision. The examples illustrate possible content.

| System | Confirmed purpose | Example |
| --- | --- | --- |
| Civilization achievements | Record lasting accomplishments within a playthrough. | A fishing village completes its first winter without imported food. |
| Specializations and titles | Recognize what a civilization excels at. Several titles can coexist. | A port earns recognition for both trade and scholarship. |
| Wonders and legendary projects | Offer ambitious, long-term construction goals. | Several generations of craftspeople build the Great Dwarven Forge. |
| Rankings and historical statistics | Show trends and allow comparison across playthroughs. | Compare life expectancy and household wealth in two towns of different sizes. |
| Dynamic goals and challenges | Offer optional opportunities rooted in current world conditions. Players may accept, decline or ignore them. | A neighboring kingdom asks a farming community for grain during a famine. |
| Civilization history | Automatically write a chronological account of the people, places and events that shaped each civilization. | A humble ferry crossing grows into the busiest port in the realm. |

#### Civilization history • Special design emphasis

The chronicle should give the player a way to remember what made this particular city theirs. Record founding events, discoveries, major construction, political decisions, disasters, recoveries and the contributions of notable residents and families. A small settlement should accumulate a rich history even if it never reaches a population milestone.

**Proposed experience.** Open the chronicle from a city, district, landmark or favorite family. Selecting an entry reveals its date, location and participants. Preserve the names used at the time if a place is renamed or a business changes hands. Let players filter routine events and bookmark personal favorites.

**Illustrative chronicle from a single playthrough**

| Year | Entry |
| --- | --- |
| 7 | Mara Ironbeard opened the first smithy beside the east ferry. |
| 19 | The spring flood swept away the ferry landing. The town purchased Mara’s forge to supply tools for reconstruction. |
| 22 | The first carts crossed Eastbridge. The bridge crew used tools from the town forge. |
| 31 | Mara’s daughter Lenna bought the forge from the town. |

**Proposed review check.** If a player favorites the Ironbeards in year 31, they can discover Mara’s original shop and both changes of ownership. If the bridge later falls, its opening remains in the record. The chronicle attributes tools to the forge only when the simulation recorded the supply relationship.

#### Optional scenario mode | Confirmed

Players can select a separate mode with predefined starting conditions and explicit victory criteria. An optional request during standard play never converts that save into a scenario.

**Example for review.** Inherit a river town after a flood. Restore a freight crossing and maintain reliable food deliveries to both banks for one full season. The objective panel shows which bank is short of food and how long service has been maintained.

**Open details.** Decide how titles can be lost, how chronicle entries are selected, and whether players can continue a completed scenario as an open-ended city.

### GV03.1 • Everyday magic | Open

How common should magic be when a town is founded, and how much should its use depend on local resources, research and player investment?

### First half hour in the valley

**Arrival.** A road descends into a river valley. A rocky ridge shelters the north side. Tall trees line the south bank. The player can see the price of reaching each site before spending anything. A guided start suggests a road, a residential strip and a market. A player who skips guidance can make the same choices independently.

**First growth.** A small founding party builds temporary shelter. A merchant opens a stall. The first visible cart brings food. Selecting the stall shows where it came from and what the town paid. Farming nearby would cost less, but the most fertile land is also the easiest place to expand housing.

**A second community.** Several dwarven households want to move in. They could rent surface homes now. A hillside entrance creates additional space for underground housing. The player can develop either option or postpone expansion without losing access to basic tools.

**The first strain.** A mine opens. Loaded carts compete with food deliveries at the old bridge. The market starts drawing down its stocks. The player can trace the delay, build a crossing, move future industry to the mine side or accept higher import costs. Compare the next week's delivery times and food availability with the prior week.

**A reason to keep building.** An elven proposal would turn the woodland across the river into a canopy district. The cheapest new crossing would require clearing its mature trees. The player has enough information to plan a different approach before committing.

### Success and recovery

- **V01.** A beginner can feed and house the first families using the default zoning brush. Advanced district controls remain optional.
- **V02.** A growing city should present at least two sensible responses to a major shortage. Every serious warning leads to a location, a cause and an action.
- **V03.** In the suggested management mode, a deficit limits new construction. Keep inspection, planning and recovery options available. Test an emergency grant with reduced discretionary spending before adding forced defeat.
- **V04.** In relaxed play, allow unlimited construction funds and disabled hostile events. Retain household demand and visible trips so development still makes sense.
- **V05.** Continue after milestones. A small, prosperous trading town and a dense, layered capital are both valid outcomes.

The first review covers the decisions that shape a city. Detailed combat, spell lists, diplomacy, tax rates and production recipes belong in later chapters. Their effects on routes, land and residents can already be tested with simple scenarios.

## 2. World structure | GDD-003

**From the brief.** Forests can support elven homes, mountains can hold dwarven settlements, and wilderness can contain creatures and dungeons. The surroundings should give the player reasons to draw different cities on different maps.

### Before founding

Offer a readable starter valley and later a choice of generated maps with reusable seeds. Preview water, fertile land, rock, mature woodland, external routes and known risks. Flag a challenging start explicitly. A standard start needs buildable land, a food source or dependable imports, a reachable arrival route and enough funds to connect them. It must work without magic or a particular people.

| ID | World rule | Player-facing result |
| --- | --- | --- |
| W01 | Terrain has elevation, grade, soil, water access, tree maturity and underlying geology. | Hovering with a chosen tool explains suitability in plain language. |
| W02 | Surface, underground and canopy can occupy the same horizontal location. Each has its own occupancy and access. | A surface street above a tunnel leaves the tunnel intact unless excavation intersects it. |
| W03 | Entrances, stairs, ramps and lifts connect specific places and transport modes. | A stair solves a walking problem. It cannot take an ox cart. |
| W04 | Select one layer to edit. Fade others, label connectors and keep a visible layer indicator. | Painting canopy housing never overwrites the market beneath it. |
| W05 | Outside routes bring migrants and imports and carry exports. All arrivals use a valid connection. | Cutting the sole road stops new cart arrivals. Existing stock remains usable. |
| W06 | Major changes preview direct and indirect losses. | Felling one tree may remove a home and strand a neighboring platform. Both appear in the preview. |
| W07 | Discoveries reveal opportunities and risks. | A newly found dungeon may create demand for lodging or raise travel risk. Threat-free play retains exploration and trade. |

### Boundaries and expansion

Start with a surveyed valley and an outlined boundary. Show nearby opportunities before the player expands. A proposed land grant adds one connected area at a visible cost. Do not charge again for the same land simply because the player switches layers. The player still pays for excavation, platforms and access.

For the first playable valley, use one hillside entrance with an inspectable housing capacity. Reserve room in the design for a second entrance and internal routes. This is a limited test of connectivity. The full game includes player-built underground streets and canopy networks under F03. The entrance-only prototype tests one part of that goal.

**World review.** Can someone find a good farm, explain why a tree home cannot go on a sapling and trace a route from underground housing to a surface job without losing their position when switching views?

## 3. Road construction | GDD-006

**From the brief.** Draw roads, choose surfaces including dirt and cobblestone, and see development follow the network. Carts, horses and oxen give the streets a different rhythm from modern traffic.

### The road tool

Pick a road, click a start, stretch the preview and click to commit a segment. Continue from the endpoint or cancel the remaining preview. Show an optional curve handle, angle guides, snapping to existing roads and a way to turn snapping off. Allow planning while paused. A first-time player should be able to draw a useful street with two clicks.

| ID | Proposed behavior | How to verify it |
| --- | --- | --- |
| R01 | The preview shows distance, grade, construction cost, recurring upkeep and affected buildings. Highlight invalid stretches and explain the reason. | Cross a steep bank. The preview identifies the bank. Canceling leaves terrain, funds and trees unchanged. |
| R02 | Joining a road midway splits it at the junction. A crossing at the same height creates turns. Different heights require a ramp or entrance. | Draw the same crossing once at ground level and once on a bridge. Only the ground crossing allows a turn. |
| R03 | A parcel needs a usable entrance. Roads behind a wall or directly overhead provide no access. | Place a continuous wall between a lot and the street. A gate and a connected path restore access. |
| R04 | Repaving within the same width keeps entrances, addresses and buildings. Widening previews exact losses and requires a separate decision when occupied land is affected. | Repave a market street. All traders remain. Preview widening and cancel. No stalls close. |
| R05 | Removing a road previews households, workplaces and facilities losing their last connection. Existing travelers seek another route or wait at a safe point. | Cut a bridge with an ore cart en route. Its cargo remains accounted for. Reconnect the road and watch the delivery finish once. |
| R06 | Selecting a segment shows traffic by travel mode, average trip delay and common destinations. Highlight a route in both directions. | Trace a bakery shortage to carts queuing outside a gate even though the road beyond is clear. |

### Travel rights

| Link | Walkers | Mounted riders | Loaded carts | Planning consequence |
| --- | --- | --- | --- | --- |
| Footpath | Yes | Dismount | No | Homes can have short walks. Shops still need unloading access. |
| Dirt road | Yes | Yes | Yes | Cheap first connection. Slow loaded traffic. |
| Cobblestone street | Yes | Yes | Yes | Faster travel at higher upkeep. A narrow gate still limits throughput. |
| Canopy walk or stairs | Yes | No | No | Goods change hands at a landing. |
| Freight lift | Yes | By design | By weight | Queues can make a second entrance worthwhile. |
| Haul tunnel | Yes | Yes | Yes | An expensive connection can take heavy traffic around a town center. |

Treat surface, width and allowed traffic as separate properties. Start with two road presets. Add traffic restrictions only after players have a reason to divert carts. A walking route alone cannot satisfy a bulk delivery. A staffed landing can receive goods from a cart and send them up by porter. Show both legs when tracing cargo.

**Decision to test.** Put a farm and a mine on one side of a bridge and their customers on the other. A wider approach should help only if the approach is the bottleneck. Compare a second crossing with an alternative workshop location. Both should be viable in at least one layout.

## 4. Zoning | GDD-007

**From the brief.** A player can paint an elven residential area, a dwarven commercial street, or a district shared by several peoples. The common case must be as easy as selecting Homes and dragging along a road.

### What the player paints

| ID | Selection | Starting behavior | Advanced choice |
| --- | --- | --- | --- |
| Z01 | Land use | One use per parcel | Shops with homes above, with separate applicants |
| Z02 | Community | Everyone | One people, a named alliance or a custom group |
| Z03 | Habitat | Suitable sites on the visible layer | Require a specific building form, such as a tree dwelling |
| Z04 | Density | Village scale | Set a maximum size. Demand determines what gets built. |

Offer a frontage brush, rectangle, fill enclosed block, erase and eyedropper. Preview boundaries, eligible lots, unsuitable land and the active layer. A painted area reserves permission to develop. It creates no jobs, homes or demand until something actually opens.

### Land use catalog

| Use | Examples | What brings a developer | Site requirement |
| --- | --- | --- | --- |
| Homes | Cottages, tree homes, hillside burrows, halls | Households seeking housing | Safe walking route and a compatible footprint |
| Commerce | Stalls, shops, taverns, inns | Unmet purchases, travelers or visitors | Reachable customers and a delivery point |
| Agriculture | Smallholdings, fields, pastures, orchards | Food demand or export orders | Suitable contiguous land and a farm entrance |
| Extraction | Quarry, mine, timber camp | Orders for raw materials | Reachable deposit or harvestable trees |
| Industry | Mill, smithy, brewery, tannery | Buyers for finished goods | Inputs, labor and freight access |
| Civic reservation | Well, guard post, castle, guild hall | Player action | Land remains free of private development |

Keep agriculture separate from industry. A farmer needs land, a mill needs grain and customers, and a bakery wants foot traffic. The player can see all three develop from one food shortage. A farm needs one service entrance, so a large field does not need a street along every edge.

### Community rules

Z05. A community selection applies to **households moving in** and **business owners opening premises**. Customers, employees and travelers may still enter. A dwarven smithy can employ a human apprentice and sell to an elven ranger. Show this distinction in the tool preview.

Z06. Let players save groups, name them and preview members. For example, a Crown Alliance might include humans, elves, dwarves, gnomes and halflings. A second group might include orcs and goblins. The list defines eligibility without assuming relationships between factions.

Z07. Apply the district default until a parcel has an explicit override. Show the source of the current rule in the inspector. Clearing an override restores the district setting. Warn when editing a shared group would affect multiple districts.

Z08. Show a label and pattern for each land use. Switch to a community overlay for eligibility. The player can inspect both on a single lot without learning a color for every combination.

### Edits to an occupied neighborhood

| Action | Proposed consequence |
| --- | --- |
| Change a community rule | Existing occupants stay. The next application uses the new rule. |
| Change homes to shops | Mark existing housing for conversion after vacancy. Offer separately confirmed clearance for immediate redevelopment. |
| Erase zoning | Prevent new construction. Existing occupied buildings remain until vacated or explicitly cleared. |
| Lower density | Keep existing buildings. Apply the cap when a replacement is proposed. |
| Remove a tree supporting homes | Show affected homes and paths before confirmation, including disconnected neighboring trees. |

**Acceptance example.** Paint a shared market. Give one block a dwarven override. With one human merchant and one dwarf merchant seeking leases, only the dwarf qualifies for that block under a strict rule. Both may open elsewhere. Removing the override changes the next lease without displacing either merchant.

## 5. Automatic development | GDD-007 and GDD-008

**From the brief.** People and businesses build in areas the player designates. A city's appearance should tell the story of who lives there, what they make and how prosperous the neighborhood has become.

### From demand to an open door

| ID | Step | Rule the player can observe |
| --- | --- | --- |
| D01 | Identify demand | Count households still seeking housing, unmet purchases and unfilled orders. Subtract suitable vacancies and committed projects before offering new construction. |
| D02 | Find a site | Consider vacant buildings before new construction. Check use, community, physical fit, habitat, access and any mandatory resource. Exclude invalid sites and explain why. |
| D03 | Compare choices | Households weigh rent, travel time, amenities and habitat. Businesses compare expected sales against wages, rent, inputs and delivery costs. Show the two strongest reasons for a choice. |
| D04 | Reserve | Reserve one site and its expected capacity. Release it if the project loses access and is canceled. No second developer can claim the same lot. |
| D05 | Construct | Show foundation, frame and completion. A site waiting on supplies displays the missing item and source. Private developers pay private costs. Public works draw from the treasury. |
| D06 | Occupy | Recheck access before opening. Register real homes, jobs and deliveries only when usable. Release unused capacity to other applicants. |
| D07 | Expand | Sustained demand and profitability can justify a larger building within density and habitat limits. Show the expansion and new service demand before completion. |
| D08 | Decline and recover | An interruption first causes a warning, then reduced activity, then vacancy if prolonged. A suitable new tenant can reuse the building. Clear it only through a visible redevelopment decision. |

### The first families problem

An empty valley needs workers for its farms, food for its workers and customers for its merchants. Give the founding party temporary shelter, provisions and a small construction supply. Allow a basic stall to buy food from outside at a premium. Show how long reserves will last. Founding households can take farm jobs while permanent homes are under construction.

When local production is cheaper and reliable, merchants switch suppliers. If local deliveries fail, allow costly imports when an outside connection still works. A broken external route should make local stores more valuable. Show the cost and timing of each option.

### Empty-lot inspector

**Copper Lane • Residential • Three households seeking homes**

- Two households cannot afford the current rent.
- One can afford it, but the nearest reachable entrance is on the opposite side of the ridge.
- Selecting the third household highlights its job, the blocked route and the entrance.
- If a new walkway restores access, that household can apply on the next review. Eligibility does not guarantee it will prefer this lot.

Distinguish a hard obstacle from a less attractive site. An invalid site needs a repair. A valid site that lost to cheaper housing needs a comparison. A site with no applicants may simply need time.

### Checks before expanding the economy

1. **No double building.** With demand for four homes and a four-home building reserved, do not start another identical project for those same households.
2. **No false demand.** An empty shop across town cannot serve a household if there is no way to get there. Show unmet local demand even when citywide capacity looks adequate.
3. **No instant collapse.** A missed grain cart briefly affects stocks. Restore access during the warning period and verify that the bakery recovers without rebuilding.
4. **No permanent lockout.** Cancel a stalled project. Its site and unspent resources must become available again.
5. **No forced architecture change.** A new tenant can occupy a suitable existing building. A change of owner alone does not replace the building overnight.

## 6. Population simulation | GDD-009 through GDD-012

**From the brief.** Humans, dwarves, elves and other peoples share a city. Farmers harvest, merchants sell, adventurers visit taverns and people have reasons to travel between neighborhoods.

**Confirmed under GV01.2.** Players can favorite citizens and families independently. The population view should let players revisit both while preserving citizen autonomy.

### Who is in town?

| Population | Counts toward permanent population? | Example |
| --- | --- | --- |
| Housed resident | Yes | A smith renting a room above the market |
| Resident in temporary shelter | Yes | A family displaced by a collapsed entrance |
| Commuter from another settlement | In the home settlement only | A mill worker crossing the river |
| Visitor or traveling adventurer | No | A cleric staying at an inn for three nights |
| Prospective migrant | No | A gnome looking for a workshop and housing |

A resident can be a farmer, wizard, warrior, cleric, rogue or druid. Keep people, profession, household and faction separate. A visiting adventurer who takes a permanent home changes residency once. Their occupation need not change.

### Everyday decisions

| ID | Rule | What to inspect |
| --- | --- | --- |
| PPL01 | A household shares housing costs, provisions and a home. Reserve space for the whole household when moving. | Members, income, rent, food, current home and reason for seeking a move |
| PPL02 | Employers offer jobs by skill, wage and shift. Residents compare pay and travel burden. Avoid immediate job switching for a trivial gain. | Open positions, missing qualifications, wages and commute |
| PPL03 | A person can be in one place at a time. Travel takes time. A late worker can reduce output. | Current activity, destination, path, expected arrival and delay |
| PPL04 | Check essentials before discretionary spending. A household can skip an evening at the tavern to afford food. | Needs met, need at risk and what prevents fulfillment |
| PPL05 | Distinguish temporary frustration from prolonged hardship. Let a household try a closer job or cheaper home before leaving the area. | Recent history and intended next action |
| PPL06 | Immigration considers available homes, livelihood and access. A regional applicant stays outside the resident count until arrival. | Interest, accepted offers, arrivals, departures and reasons |
| PPL07 | A blocked route starts a search for alternatives. A stranded resident remains visible. Restore the route and the resident can resume travel. | Last reachable point, blocked link and alternate destinations |
| PPL08 | Sum residents by their home, including temporary accommodation. Track daytime presence separately. | A town center can be crowded at noon despite few permanent homes. |

### Habitat and culture

| People | Housing example | Interesting planning choice |
| --- | --- | --- |
| Humans | Roadside cottages and townhouses | A longer trade street or a shorter walk to work |
| Dwarves | Surface lodgings and underground halls | A second entrance versus a longer haul through the market |
| Elves | Woodland houses and canopy homes | Timber income versus mature trees supporting homes |
| Gnomes | Compact workshop courtyards | Close access to tools versus noisy neighbors |
| Halflings | Hillside burrows and farmsteads | Preserve productive soil or build near a growing market |
| Orcs and goblins | Fortified compounds, urban homes and workshops | Shared services versus distinct district priorities |

A preference for a setting is different from a building's physical requirement. A canopy house needs support even if its occupant is human. A dwarf seeking a short commute may prefer a surface apartment. These examples are proposals for variety. They do not assign universal jobs or moral alignment.

### Follow a resident

Borin lives beneath a hill and works at a surface forge. He normally uses the east stair. When it closes, he leaves through the freight entrance and reaches work late. The forge has iron but misses a tool order. The inspector connects the missed order to late staffing. A second stair shortens his commute. Widening the ore road would have little effect.

At the end of the day, the player should be able to follow this story from either direction, starting with Borin or the missed order. Selecting a person should reveal only the key facts at first, with household accounts and trip history available on request.

**Population check.** Begin with 40 residents. Six arrive, two permanently depart and five adventurers visit. The resident total is 44. Moving three residents to a different district changes district counts only. If one visiting adventurer settles, the resident total rises to 45 and four visitors remain.

## Design review and playtest scenarios

These are proposed checks for future prototypes. They can also be walked through on paper before development.

| Scenario | Set up and action | Expected evidence |
| --- | --- | --- |
| A. A first village | Start with temporary supplies. Draw one road, paint open housing and commerce, then add a farm. | The first families settle without detailed policies. The stall can open before the first harvest. A local shipment replaces an import. |
| B. An empty hillside | Put housing over suitable rock with no accessible entrance. Add a stair. | The lot first identifies missing access. The warning clears. A household with a reachable job can apply. |
| C. Two merchants | Offer one preferred dwarven site and one open site. Introduce a human merchant first, then a dwarven merchant. Repeat under a strict rule. | Preference gives a suitable dwarf priority when applications compete. A lone eligible human can lease a preferred site. A strict site waits for a dwarf. No existing tenant is displaced. |
| D. The silent forge | Close Borin's stair while the forge has ore. Trace an overdue order. | The forge cites missing staff. The route identifies the detour. A second stair improves attendance, while adding iron does not. |
| E. Three neighborhoods | Place a surface shop, tunnel below and tree path above. Erase a canopy zone. | Only the targeted layer changes. Trips on the other layers continue. |
| F. Growth without gridlock | Send mine carts and grain across a narrow bridge. Compare a bypass, a road upgrade and a local smithy. | Queue length, food stocks and delivery times explain which solution helped and why. |
| G. A city under stress | Break the only trade connection for a short period and restore it. | The player sees reserves falling. Existing cargo persists. Deliveries recover without duplicated stock or instant mass abandonment. |

### Later design topics

Revisit each topic when its chapter comes up. These questions do not block the Game Vision review.

1. **Founding.** Does a player pick a founding people, create a mixed expedition or wait for immigration? This determines starting housing, available skills and the first tutorial.
2. **Time.** Should a player watch a complete daily routine while families age over many in-game years? Decide which clock governs births, harvests, wages and construction.
3. **Ownership.** Which businesses can change hands, and how should purchase offers, sale prices and outstanding obligations work under GV01.2?
4. **Growth.** Should new territory be purchased, earned through population milestones or available immediately? Check whether a player can reach essential resources without a forced growth strategy.
5. **Scale.** Is the desired endgame a detailed town of thousands or a metropolis of hundreds of thousands? Choose a target before promising a particular level of individual detail.

### Draft history

- **v0.1** established the concept, candidate systems and initial playable scope.
- **v0.2** separates the six foundational areas, records proposed choices and adds observable checks. The initial alternatives are retained in the file history.
- **v0.2, review 1** records F01 through F06 as confirmed and opens the Game Vision review with GV01.
- **v0.2, review 2** confirms optional ruler exploration on foot and horseback without RPG progression. Citizen and business autonomy remain open.
- **v0.2, review 3** confirms GV01.2, including private development, incentives, public ownership, two-way business transfers and favorites. GV02 is next.
- **v0.2, review 4** confirms hybrid progression, optional sandbox unlocks and citizen-driven research with player priorities. GV02.2 remains open.
- **v0.2, review 5** confirms all six measures of success and separate scenario play. Civilization history receives special emphasis. GV03.1 is next.
