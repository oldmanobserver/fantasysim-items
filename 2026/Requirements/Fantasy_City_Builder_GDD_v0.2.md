# Fantasy City Builder
## Game design document • Foundations • v0.2

December 18, 2026 | Working draft for design review | Companion to the v0.1 requirements outline

**Review status** • Six foundations confirmed on December 18, 2026. Chapter 1, Game Vision, is complete at the vision level. Chapter 2, World Structure, is in discussion. Chapters 3 through 6 await detailed review. “From the brief” records the original direction. Specific mechanics, examples, tests and prototype scope remain proposals unless marked confirmed.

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

**Confirmed goal.** Players can keep developing their city indefinitely and choose a relaxed sandbox. GV04.1 defines the available modes and difficulty options.

| ID | Question | Status |
| --- | --- | --- |
| GV01.1 | Who is the player, and how do they experience the city? | Confirmed |
| GV01.2 | How directly can the player intervene in the lives of citizens and the operation of businesses? | Confirmed |
| GV02.1 | How does civilization progress, and who directs research? | Confirmed |
| GV02.2 | How should the game recognize success in an open-ended city? | Confirmed |
| GV03.1 | How common is magic in everyday city life? | Confirmed |
| GV03.2 | How should adventure and danger affect city life? | Confirmed |
| GV04 | What setbacks should be possible, and which pressures can sandbox players turn off? | Confirmed |
| GV05 | What should the player accomplish and feel in the first hour? | Confirmed |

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

**Confirmed under GV03.2e.** Standard civic progression must remain attainable in one peaceful city. Any milestone requiring conquest or multiple settlements must be optional or have a peaceful single-city alternative.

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

### GV03.1 • Everyday magic | Confirmed

**Evolving magical civilization.** The world begins in traditional high fantasy. Healers, druids and enchanters can practice their crafts before a town has a mana network. Research, discoveries and investment allow magic to become part of public infrastructure and industry. The player decides how far to take that transformation. Traditional, magical and mixed approaches must remain viable throughout the game.

**Mana as a managed utility.** The player manages generation, storage, distribution and consumption. A city can have enough mana overall while a particular district lacks delivery capacity. The player should be able to trace a shortage from an affected service to its cause and see the consequences of relying on magic.

**Individual magical aptitude.** Every citizen has a naturally generated degree of magical aptitude. Ancestry, education, training and practical experience influence how successfully it develops. Aptitude describes potential. A farmer’s child could become an archmage if given the opportunity. The citizen retains the freedom to choose a profession under GV01.2.

#### Proposed playtest • The hill district

A town uses a well in the valley and a mana-powered pump uphill. At dusk, enchanted streetlights start drawing power and the uphill cistern stops filling. Selecting the pump shows that the local supply line is at capacity even though the town has reserves. The player could improve distribution, add local storage or retain a mechanical pump as backup. The valley well keeps working.

**Checks for later chapters**

- A player can maintain essential services and grow a prosperous city without adopting a mana network.
- The utility view distinguishes insufficient generation, depleted storage and a local distribution bottleneck.
- A citizen’s profile distinguishes natural aptitude from acquired skill. Following a favorite citizen reveals how training and practical work affected their development.

**Open details.** Decide which activities draw from public mana, how individual spellcasting works, how schools of magic differ, and how players discover promising students. Specific technologies and balancing values remain proposals.

### GV03.2 • Adventure and danger | Confirmed

#### GV03.2a • Adventurers and parties | Confirmed

| Decision | Player experience |
| --- | --- |
| Expedition authority | Independent parties form and choose contracts. The government may post bounties, commission expeditions and sponsor parties of volunteers. The player can set budgets, objectives, preferred composition and risk tolerance. Parties handle navigation, tactics and retreat autonomously. |
| Individual careers | Each adventurer has a persistent level, experience, skills and equipment. These belong to the individual across expeditions and party changes. The optional ruler remains free of RPG progression. |
| Party favorites and observation | Favorite an entire party and follow its journey, including exploration inside dungeons and live combat. Both independent and sponsored parties can be observed. |
| Death and resurrection | Death becomes permanent unless resurrection succeeds within a limited window. Resurrection is expensive and requires a sufficiently powerful cleric and magical resources. Exact costs and timing remain open. |

##### Spectating an expedition • Core experience

A player following a favorite party can watch its members cross the city, travel to a ruin, descend into the dungeon, explore rooms and fight creatures. The player can leave the encounter to manage the city and return to the party while the expedition continues. Watching is optional. The party makes its own decisions whether the player is present or away.

**Proposed acceptance checks**

1. Select a favorite party already underground. The camera finds its current location without requiring the ruler to travel there. The player can see the members, their opponents and the surrounding room.
2. Return to the city during a fight. When the player checks again, elapsed simulation time is reflected in the party’s location, injuries and progress. Switching views never restarts a fight or grants combat commands.
3. Follow a party that loses a member. The player can see the remaining resurrection window, cost and any missing requirements. If the window expires, the death remains part of the adventurer’s history.

**Open details.** Decide camera controls, visibility of unexplored rooms, combat alerts, time controls while watching, and whether resurrection requires recovering the body.

#### GV03.2b • Dungeons and exploration | Confirmed

| ID | Decision | Effect on play |
| --- | --- | --- |
| DUN01 | Three ways for dungeons to arise | Sites can exist when the world is generated, emerge through events such as an earthquake or magical accident, or develop through player actions and neglect, such as abandoning a mine. Discovering an existing site and creating a new one are distinct events. |
| DUN02 | Cleared sites have lasting consequences | Some threats can be eliminated permanently. Creatures can reclaim abandoned territory. Active magical sources can produce recurring threats until sealed or destroyed. Suitable cleared spaces can become settlements, mines or outposts. |
| DUN03 | Persistent layouts and shared exploration | Parties contribute to a common record of surveyed passages, hazards, discoveries and previous expeditions. A retreat preserves progress. A mapped route can become unsafe again. |
| DUN04 | One connected underground world | Dwarven neighborhoods, workings, natural caves and dungeons occupy the same physical space. Excavation can breach a dungeon wall and open a route in both directions. Creatures can reach inhabited districts through connected passages. |
| DUN05 | Rescue and recovery | Parties can rescue stranded adventurers and recover bodies and equipment from earlier expeditions. Whether resurrection requires a recovered body remains open under GV03.2a. |

##### Worked example • The breach at Copperdeep

**Proposed sequence for design review.** A dwarven crew follows a rich ore seam. Its next cut opens a passage into a spider cavern. The cavern existed before the miners found it. The new passage connects it to a freight tunnel beneath a residential district.

1. **Discovery.** Alert the player at the breach. Show the known route to the nearest homes and the last reported positions of the crew. Leave the unexplored chambers hidden.
2. **Containment.** The player can close the inner gate immediately. Doing so protects the district but cuts off the ore carts and may strand miners. Preview who would be isolated before the order is issued.
3. **Response.** Post a rescue contract or send a sponsored party with a rescue objective. The player can watch the party follow the haul road into the cavern. Its members decide how to handle the encounter.
4. **Recovery.** A second party can use the first party’s map to locate missing people and retrieve equipment. The forge may run short of ore while the gate is shut. Restoring deliveries and clearing the cavern are separate objectives.
5. **Aftermath.** Reopen the mine, seal the breach or convert the secured chambers into a guarded outpost. Record the discovery, rescue and outcome in the city chronicle when those events occur.

**Proposed checks.** Before excavation, no creature can cross intact rock. After the breach, closing the gate blocks only routes through that gate. If another tunnel bypasses it, show that route when known. After saving and reloading, the breach, gates, surveyed passages and recovery sites retain their state. A newly arriving party can use shared maps without acquiring knowledge of unseen rooms.

#### GV03.2c • Monsters, wildlife and civic life | Confirmed

| ID | Decision | Example consequence |
| --- | --- | --- |
| ECO01 | Wildlife and monsters participate in living ecosystems with reproduction, migration, hunting and possible regional extinction. | Logging displaces prey and draws predators toward farms. |
| ECO02 | Individual behavior varies. Peaceful coexistence is possible. | One spider colony defends its nest while another follows prey through a mining breach. |
| ECO03 | Intelligent dragons have persistent identities, histories, relationships and diplomatic capabilities. | A dragon remembers an agreement to keep mining away from its nesting grounds. |
| ECO04 | Suitable fantasy species can be domesticated, bred and trained. | A breeder raises griffins for aerial patrols. |
| ECO05 | Players can manage populations and protect habitats through public policy. | Seasonal hunting restrictions help a depleted population recover. |
| ECO06 | Creature resources support specialized industries and professions. | Spider silk supplies weavers and venom supplies alchemists. |

##### Residents, Draconians and dragons

**Confirmed.** Intelligent creatures can become residents, own property, accumulate wealth, pay taxes and participate in government. Draconians are human–dragon hybrids who can live in town and participate in civic life. They are a distinct population from full dragons.

**Preferred portrayal.** A full dragon typically lives in its own lair, such as a mountain cavern guarding a hoard of gold. It can negotiate and maintain relationships with the city from there. Whether a full dragon can ever become a legal resident remains open. A lair within city boundaries alone should not be treated as an application for town housing.

**Proposed review scenario.** A Draconian owns a house in Copperdeep, pays property tax and serves on the council. A dragon in the mountain negotiates a mining boundary with that same council. The city records the Draconian as a resident and the dragon as a diplomatic contact. The agreement appears in the city chronicle and the dragon’s history. The hoard does not enter the municipal treasury.

#### GV03.2d • Military and city defenses | Confirmed

| ID | Decision | What the player can do or observe |
| --- | --- | --- |
| DEF01 | Freeform fortifications | Draw walls and moats, position gates and defensive structures, and shape the perimeter around terrain and roads. |
| DEF02 | Modular castle construction | Design a castle by selecting and arranging individual components. Castle design is a particular creative priority. |
| DEF03 | Citizen military careers | Follow a citizen through service, promotions and retirement while preserving family ties. A full-time recruit leaves a civilian job vacant. |
| DEF04 | Strategic control (Option B) | Assign forces to districts, set patrols and priorities, call reserves, order evacuation, reinforcement or retreat. Commanders choose formations, individual targets and battlefield maneuvers. The player has no direct tactical takeover. |
| DEF05 | Physical evacuation | Citizens travel to safety through the actual street and gate network. Congestion, blocked exits and shelter access influence outcomes. |
| DEF06 | Military logistics | Forces depend on equipment, resources and deliveries. An isolated fortress must draw down its reserves. |
| DEF07 | Observable battles | Watch individual soldiers or entire engagements, from underground defenses to sieges, aerial encounters and naval battles. Changing the camera leaves command authority unchanged. |
| DEF08 | Military history and remembrance | Record battles and losses in the civilization chronicle. Players can build memorials honoring fallen citizens. |

##### Designing a castle • Creative priority

**Confirmed scope.** The player decides how the castle is laid out and which components it contains. The level of interior detail and the construction tools remain open.

**Proposed design exercise.** Build a keep on a rocky ridge above a river crossing. Draw the curtain wall along the cliff, add towers where the approaches are exposed and place a gatehouse where the road meets the bridge. Arrange the barracks, armory and stables around a courtyard. Later, expand the original stronghold with a second enclosure and a protected supply entrance.

**Proposed review scenario.** During an evacuation, residents cross the drawbridge while supply wagons approach the same gate. The player orders the garrison to hold the crossing and opens a side entrance for deliveries. Commanders deploy their soldiers. Compare both layouts by watching the queue, time to shelter and remaining supplies. A player should be able to identify which design decision made a difference.

**Open for the construction chapter.** Choose how much control players have over rooms, floors, stairs and interiors, whether they can tour the completed castle as their ruler, and whether reusable plans help beginners get started.

#### GV03.2e • Rival civilizations and warfare | Confirmed

**Player choice.** Warfare and empire building are independently optional. A player can develop one peaceful city indefinitely, govern several settlements through peaceful agreements, or engage in strategic conflicts without annexing territory. Standard play must support a peaceful single city with a working economy and normal progression. A player who opts out of warfare cannot be forced into combat by a neighbor or treaty.

| ID | Decision | Player experience |
| --- | --- | --- |
| CIV01 | Hybrid regional simulation (Option C) | Nearby civilizations build and operate visible settlements on the continuous map. Distant powers use a simplified simulation of population, economy, resources, diplomacy and military strength. |
| CIV02 | Independent governments | Neighbors have rulers, personalities, economies and political priorities. Leadership changes can alter their policies. |
| CIV03 | Economic, political and cultural diplomacy | Negotiate trade, borders, alliances, research cooperation and cultural exchanges. |
| CIV04 | Multiple routes to expansion | Acquire territory peacefully through settlement, purchase or negotiation. Military acquisition is available when warfare is enabled. |
| CIV05 | Multiple settlements and appointed governors | Found additional settlements and choose which to manage personally and which to delegate. |
| CIV06 | Strategic wars and negotiated peace | Set objectives and negotiate terms. Commanders execute operations under DEF04. Peace need not involve annexation. |
| CIV07 | Continuity after conquest | Preserve surviving residents, families, buildings, businesses, wealth, culture and local history when control changes. |
| CIV08 | Independent world history | Other powers evolve even without player involvement. A World Chronicle records events such as succession, treaties and the founding or collapse of kingdoms. |

##### Multiple settlements and governors • Design priority

**Confirmed scope.** The player can personally design a capital and appoint governors to other settlements. Delegation is a choice for each settlement. A city-state needs no governor or second settlement to thrive.

**Proposed example.** The player manages a riverside capital, appoints a governor to a dwarven mining town and sets a local spending limit. The governor hires staff and maintains ore deliveries. When the settlement needs a second bridge beyond its budget, the governor presents the cost, expected benefit and consequences of waiting. The player can inspect the crossing before deciding.

**Proposed checks.** Run a prosperous city through late-game research without recruiting an army, acquiring foreign territory or founding another settlement. In a second game, delegate the mining town while keeping warfare disabled. Verify that its workers, goods and treasury remain accounted for when switching back to direct management. Confirm that distant rulers retain their identities and agreements when their settlements become nearby.

**Open for the government chapter.** Decide who qualifies to serve, how governors are appointed and replaced, which powers can be delegated, and when a governor must seek approval.

#### GV03.2f • Good, evil and moral alignment | Confirmed

| ID | Decision | Illustrative effect |
| --- | --- | --- |
| MOR01 | Cultures have historical tendencies that can evolve. Individuals retain moral freedom regardless of ancestry. | A citizen raised in a warrior culture can become a pacifist diplomat. |
| MOR02 | Personality and moral traits influence individual choices. | Two governors with different loyalties and ambitions react differently to a bribe. |
| MOR03 | Civilizations have reputations across several dimensions. Different observers value different conduct. | A kingdom can earn respect for honoring treaties while drawing criticism for its treatment of workers. |
| MOR04 | Players may build dark fantasy civilizations. | A necromancer kingdom can pursue peaceful trade and coexistence. |
| MOR05 | Laws govern controversial magic, with social and political consequences. | Permitting necromancy under strict conditions may satisfy some guilds while alarming religious communities. |
| MOR06 | Political alliances are independent of racial identity. | Two kingdoms with the same founding people may join opposing alliances. |
| MOR07 | Historical events can shape friendships, grievances and diplomatic relationships across generations. | Aid given during a famine can open negotiations long after the original rulers have died. |

##### How history shapes relationships • Design priority

**Confirmed direction.** Friendships and grudges can outlive the people who first formed them. Subsequent generations may strengthen, reinterpret or resolve those relationships. Personal freedom under MOR01 still applies.

**Proposed chronicle example.** In year 18, the river town of Alderford sends its last grain barges to Copperdeep during a famine. In year 64, Copperdeep’s new council cites that aid when offering Alderford favorable iron prices. In year 91, Alderford breaks a promise to keep the mountain road open through winter. Copperdeep’s merchants demand compensation while its older families argue for preserving the friendship. Both events remain visible.

**Proposed review checks**

- Select a diplomatic reaction to see the relevant dated chronicle entries, the parties involved and why the current decision-maker cares.
- Replace both rulers. Shared history persists, but a successor can weigh the same events differently. A descendant can disagree with a family grievance.
- Repair the road and negotiate restitution. The grievance can ease without deleting the broken promise from the record.
- With warfare disabled, disputes can still affect trust, trade and diplomacy without forcing combat.

**Open for later design.** Decide which events become shared memories, who passes them on and what causes their influence to fade or return.

### GV04 • Difficulty, challenges and failure | Confirmed

#### GV04.1 • Modes, presets and customization | Confirmed

| Mode | Player experience |
| --- | --- |
| Standard | Manage a city economy, guide progression and choose a difficulty preset or customize individual challenges. |
| Sandbox | Set simulation rules, resources and unlocks freely while keeping the city simulation active. |
| Scenario | Begin with a defined situation and pursue explicit victory conditions. |
| Creative | Design terrain, cities and castles without requiring a functioning economy or population. |

**Difficulty presets.** Standard offers Relaxed, Easy, Normal (default), Hard and Legendary. Relaxed keeps economic management accessible. Unlimited funds are a separate option. Warfare remains independently optional at every difficulty.

**Independent controls.** Customize economic conditions, population, environment, fantasy systems, military and diplomacy, and progression. For example, a player can keep scarce resources and harsh winters while disabling war. Specific slider ranges, preset values and scenario restrictions remain to be designed.

**Changes after founding.** Most difficulty settings can change during play. Settings that fundamentally determine world generation are locked once the world exists. Explain the lock and preview the consequences of editable changes before applying them.

**Achievements.** Preserve eligibility for unrelated achievements. Unlimited funds affect a treasury challenge but leave a first canopy settlement eligible. Reserve a separate set of achievements for unmodified presets. Always retain civilization history. The detailed rules for reverting a modifier remain open.

**Custom profiles.** Players can create, save, import, export and share named configurations. The sharing platform remains open.

##### Live graphical challenge preview | Confirmed feature

Show an estimate of overall difficulty as players customize settings. Update it immediately in the setup screen so players can compare combinations before founding a city.

**Proposed presentation.** Use a labeled gauge aligned with the five presets and a marker for the starting preset. Show smaller bars for the six control categories so that a peaceful city with a demanding economy looks different from a wealthy city in dangerous wilderness. Explain the largest changes in plain language. Include text labels so color is never the only cue. Keep achievement eligibility visible separately.

**Proposed checks**

- Start with Normal. Change only resource scarcity. The economy indicator reflects the change, and the preview explains it even if the overall rating stays within the Normal range.
- Disable warfare while keeping a harsh winter. The preview still shows environmental risk. A custom profile with a Normal estimate does not automatically qualify as an unmodified Normal game.
- Export and reimport a profile using the same game version. Verify that the settings and estimate match. Reset to the initial preset and verify that the original preview returns.

The weighting formula and treatment of interacting settings need playtesting. The gauge estimates challenge and does not predict a player's likelihood of success.

#### GV04.2 • Disasters, emergencies and challenges | Confirmed

| ID | Decision | Illustrative outcome |
| --- | --- | --- |
| DIS01 | Include natural, fantasy and citizen-created emergencies. | A flood, a mana storm and a neglected mine support each create different response needs. |
| DIS02 | Allow consequences to cascade through connected systems. | Losing a bridge delays grain shipments. The market runs low if its reserves run out before deliveries resume. |
| DIS03 | Geography, environmental conditions and player decisions influence risk. | A floodplain is vulnerable during heavy rain. Levees reduce exposure. |
| DIS04 | Support preparedness, forecasting and preventive infrastructure. | An upstream station gives the town time to compare shelter capacity with the population at risk. |
| DIS05 | Make automatic emergency responses individually configurable. | A player can automate dispatch and pausing while keeping evacuation orders manual. |
| DIS06 | Support reconstruction by building or district, including restoration of prior city layouts and custom castles. | Queue a castle reconstruction using its original layout and prioritize the gatehouse before the great hall. |
| DIS07 | Preserve disaster history and support memorials. | A memorial links to the chronicle entry with casualties, rescues and rebuilding milestones. |
| DIS08 | Allow players to trigger disasters manually in Sandbox and Creative modes. | Test an evacuation plan by triggering a flood. An automatic restore point before the test is proposed. |

##### Independent disaster controls | Confirmed

Each individual disaster type has its own enabled state, frequency and severity. Players can make dragon attacks rare but severe, allow frequent minor floods, and disable earthquakes and plagues in the same world. Changing one type leaves all others untouched. Include these controls in saved difficulty profiles and the challenge preview under GV04.1.

**Proposed rule for cascading events.** A disabled disaster cannot begin indirectly through another event. Ordinary consequences of damage can still occur. If a flood cuts the water supply while plague is disabled, residents still need clean water and repairs, but the simulation cannot start a plague. Explain that distinction in the settings panel.

**Proposed review checks**

- Increase flood severity alone. Confirm that the frequency setting and other disaster rows stay unchanged. Export and reimport the profile to verify that each setting survives.
- Compare two identical flood scenarios with and without an alternate bridge. Check that carts use the remaining route when available and that the market reports the actual cause of any delay.
- Rebuild a damaged castle from its original plan. If the terrain has changed, flag affected sections before committing resources. Preserve the flood chronicle and memorial after reconstruction.

#### GV04.3 • Bankruptcy, collapse and recovery | Confirmed

| ID | Decision | Gameplay consequence |
| --- | --- | --- |
| REC01 | Financial distress develops in stages. | Forecast income, expenses, debt payments, credit and time until reserves run out. Distinguish a temporary deficit from missed obligations and bankruptcy. |
| REC02 | Multiple routes to recovery | Players can adjust budgets, borrow, issue bonds, privatize public businesses or seek foreign assistance. |
| REC03 | Private and government banking | Both forms of bank can support households, businesses and public finance. Specific lending and default rules remain open. |
| REC04 | Government and private finances remain separate. | A default can damage public services and creditworthiness. Solvent private businesses can keep trading while facing the consequences of lost customers or unpaid contracts. |
| REC05 | Abandoned settlements persist physically. | Roads deteriorate, buildings become ruins and creatures may occupy old settlements, creating new dungeons. |
| REC06 | Settlements can fail independently. | Losing a mining settlement need not end the kingdom. Other towns may send relief, take in residents or support resettlement. |
| REC07 | A world can outlive its civilizations. | Restore an abandoned settlement or establish a successor civilization elsewhere on the same map. Adventurers can explore surviving structures centuries later. |
| REC08 | Permanent defeat is optional and configurable. | Standard play defaults to continued recovery or succession. Scenarios may define their own failure conditions. |
| REC09 | The World Chronicle preserves fallen civilizations. | Accomplishments, artifact origins and historical relationships with surviving powers remain traceable across changes of government and civilization. |

##### Rediscovering a player-built castle • Design priority

The ruins should be recognizable as the castle the player built. Its location and surviving layout connect castle design (DEF02), persistent dungeons (DUN03), live observation (GV03.2a) and the World Chronicle. The player can watch a successor civilization’s adventurers explore those ruins without taking tactical control.

**Proposed example • The return to Greywatch**

| Year | What changes in the world |
| --- | --- |
| 42 | The player builds Greywatch above a river bend, with an unusual triangular courtyard and a narrow stair from the kitchens to the east tower. |
| 173 | The kingdom falls. The last garrison leaves its banner in the tower. The castle remains at the river bend. |
| 181 | The player founds a new civilization downriver. Greywatch slowly deteriorates while the new capital grows. |
| 462 | A party reaches Greywatch. The gatehouse has collapsed, but the triangular courtyard survives. Watching the party discover the kitchen stair, the player recognizes the route they designed 420 years earlier. |
| 463 | The party returns with the banner. Its chronicle entry links the original kingdom, the castle and the adventurers who recovered it. |

**Proposed review checks**

- Save and reload after founding the successor civilization. Verify that surviving rooms and passages still match the original castle and that collapsed sections affect travel.
- Keep the player's historical records accessible. Track what the new expedition has actually discovered separately from what the player remembers.
- If an earlier expedition removed the banner, a later party cannot recover it again. Preserve its history even if it changes hands.
- Allow a peaceful single-city player to experience succession and rediscovery without requiring conquest.

**Open decisions.** Determine what records, maps, skills and claims pass to a successor, how quickly ruins change, and whether a player can let centuries pass before founding again.

### GV05 • First-time player experience | Confirmed

#### GV05.1 • Starting a new game | Confirmed

| ID | Decision | Player experience |
| --- | --- | --- |
| SET01 | Main menu | Continue, start or load a game, enter Scenarios or Creative Mode, manage persistent worlds in World Manager and revisit past civilizations in Civilization Archives. Include community content, achievements, settings, credits and exit. |
| SET02 | Quick Start and Advanced Setup | Quick Start offers a few choices and sensible defaults. Advanced Setup exposes world selection, civilization identity, founders, government, resources, difficulty, location and a final review. |
| SET03 | Civilization identity | Customize names, colors, heraldry, flags and banners. Import personal images for heraldry. Carry the designs through to castles, ships and shields. |
| SET04 | Optional ruler customization | Customize the ruler’s identity, appearance, clothing and mount, or generate a ruler automatically. |
| SET05 | Selectable ruler succession | Choose an immortal ruler, a cosmetic player avatar or historical succession. In historical mode rulers age, die and are succeeded according to their government. Leadership changes preserve the player’s control of the civilization. |
| SET06 | Government choice | Government forms affect leadership, policy and citizen expectations. A monarchy can pass to an heir while a republic holds elections. Specific forms and modifiers remain open. |
| SET07 | World age | Generate a new world with a chosen historical depth, including thousands of years of existing history. Explore its past in the World Chronicle. |
| SET08 | Reusable civilization templates | Save, edit, duplicate, import, export and share civilization configurations for future games. |

##### A world with a past • Design priority

When the player arrives, earlier generations have already shaped the landscape and its inhabitants. The World Chronicle connects people, places and events before and after the founding date. Starting a successor civilization in an existing world preserves that world’s actual history.

**Proposed setup.** Offer Primordial, Young, Established, Ancient, Mythical and Custom. Let a player preview a region’s history before settling there. Show a brief local summary first, with the full chronology available on demand. Exact age ranges, generation time and the level of simulation for distant centuries require testing.

**Proposed example • A valley with 2,000 years of history**

| Year | Chronicle entry | Evidence at founding |
| --- | --- | --- |
| 312 | Dwarven engineers cut a trade road through the pass. | The lower road survives. A collapsed tunnel blocks the upper route. |
| 1186 | A river kingdom built a toll castle at the southern entrance. | Its crest remains carved above the gate. |
| 1794 | The kingdom fell. Two merchant cities disputed ownership of the pass. | Both still claim toll rights under different charters. |
| 2001 | The player’s founding party arrives. | Repairing the road could restore trade and reopen the dispute. |

**Proposed checks.** Follow a landmark back to its builders, trace a dispute to its original event and verify that choosing a new ruler does not rewrite the world’s past. Keep undiscovered rooms and treasure hidden even if the chronicle mentions the castle. A beginner can found a settlement without reading the archive.

#### GV05.2 • Founding the civilization | Confirmed

| ID | Decision | Player experience |
| --- | --- | --- |
| FND01 | Distinct founding origins | New Frontier is the default. Origins change the starting circumstances. A reclamation expedition might return to an ancestral home with different supplies from a merchant expedition. |
| FND02 | Configurable population | Start with one people or a mixed population. Choose demographics and professions or accept a generated expedition. |
| FND03 | Reusable citizens and families | Customize individuals and family relationships. Save and reuse individual citizens or family templates. Record every original settler as a Founding Citizen. |
| FND04 | Expedition budget | Accept a suggested loadout or allocate the available budget among supplies, equipment, livestock and funds. |
| FND05 | Location selection | Choose a recommended site, select a location manually or request a random eligible site. |
| FND06 | Visible arrival | Watch the expedition arrive or skip to the same founding state. Skipping preserves the roster, supplies and historical record. |
| FND07 | Temporary encampment to permanent Town Hall | The camp provides shelter, storage, food distribution and administration. Build the Town Hall at a chosen location, transfer civic functions and dismantle, repurpose or preserve the original camp. |
| FND08 | Permanent founding record | Preserve the original settlement map, date, location, founding families, ruler, government, heraldry, treasury and expedition inventory. Link the record to the civilization chronicle. |
| FND09 | Annual Founder’s Day | Celebrate the founding anniversary with customizable activities, duration and budget. |

##### Tracing a family back to the founding camp • Design priority

**Confirmed experience.** Hundreds of years after founding, a player can select a citizen and follow the generations connecting them to the original settlers. Founding Citizen identifies people who actually arrived with the expedition. Descendants can trace their connection without inheriting that designation.

**Proposed walkthrough.** On the 400th Founder’s Day, select Elara Reed, a bridge engineer in a coastal town. Her family tree shows two founding lines. Follow one through generations of marriages, surname changes and moves to Mara Stone, a mason on the original expedition. Open Mara’s entry in the founding roster, locate her camp on the original map and compare that site with the present town square. Return to Elara and explore the other branch.

**Proposed review checks**

- Show each generation connecting a citizen to a founder. Shared surnames alone never establish kinship. If a branch begins with a later immigrant, identify the earliest recorded ancestor honestly.
- Preserve family connections through deaths, moves, settlement renaming and the loss of the original camp. A save and reload centuries later must retain the same connections.
- Start another game using the same family template. Each world records its own births, deaths and accomplishments without mixing the two histories.
- Keep the original map available after the Town Hall moves. A Founder’s Day link can open the founding roster even if no original buildings survive.

#### GV05.3 • Tutorials, advisors and onboarding | Confirmed

| ID | Decision | Player experience |
| --- | --- | --- |
| ADV01 | Four assistance levels | Choose Guided Tutorial, Contextual Assistance (default), Experienced Player or No Assistance. Switch at any time. The guided settlement remains playable after the tutorial. |
| ADV02 | Government council | Appoint advisors to council positions covering areas such as finance, agriculture, construction and magic. |
| ADV03 | Advisors are simulated citizens | Follow a child into adulthood, review their experience and appoint them to office. They retain their identity, family ties, skills, personality and career history. |
| ADV04 | Actionable recommendations | Explain what happened, where, why, who is affected and what happens if it continues. Link to the evidence and offer responses with estimated costs. |
| ADV05 | Optional council meetings | Configure meeting frequency, review proposals and approve, defer or dismiss them. Skipping meetings leaves essential information available. |
| ADV06 | Searchable encyclopedia | Open relevant help directly from a tool, building, resource or citizen attribute. Search for explanations and revisit lessons independently. |
| ADV07 | Configurable notifications | Prioritize and group related events. Configure categories, sounds, popups, pauses and updates for favorite citizens, families, parties and individual settlements. |
| ADV08 | Bounded delegation | Delegate routine work by task and location. Set spending limits and approval rules, inspect the activity log and withdraw authority. |

##### From founding child to council member • Design priority

**Confirmed experience.** The player can recognize and appoint someone they have watched grow up. A citizen’s profile connects their childhood, work, family and public appointments. Advising the player does not automatically confer authority to act. Factual alerts and essential help remain available with an empty council seat or an inexperienced advisor.

**Proposed example.** Elara arrives at the founding camp aged eight. The player favorites her family. As an adult she works as a surveyor and helps build a second river crossing. Years later the player reviews her experience and appoints her Master Architect. When a flood damages the crossing, Elara recommends a repair. Selecting her name in the report opens the same profile the player first saw at the camp.

**Proposed review checks**

- Open Elara from the founding roster, family tree, favorites and council. All four routes show one person with the same history, including after retirement.
- Authorize repairs up to 500 gold. A 650-gold repair awaits approval. If a governor also oversees the district, show who has authority and prevent duplicate spending.
- Leave the architect position vacant and turn off tutorials. A bridge closure remains visible in the road inspector and alert log. Players can still open help manually.

#### GV05.4 • First 30 to 60 minutes | Confirmed

| ID | Decision | Player experience |
| --- | --- | --- |
| OPEN01 | A flexible opening sequence | Arrive, draw a road, zone homes, establish food and trade, encounter local fantasy, solve a manageable problem and choose a direction for growth. Timing is guidance. Players can pause, skip guidance or pursue another order. |
| OPEN02 | Manage the city while paused | Place and edit construction, roads and zones, inspect citizens and make management decisions without advancing simulation time. |
| OPEN03 | An early, optional fantasy encounter | Use geography, founding population and world history to offer a relevant discovery. Allow investigation, postponement or dismissal. |
| OPEN04 | A first problem grounded in the simulation | Prefer an actual bottleneck or shortage. Explain the cause and offer multiple responses. A well-planned settlement can avoid it. |
| OPEN05 | Progressive introductions | Introduce advanced features as they become useful. Experienced players can bypass guidance. Introduction timing does not change unlock requirements. |
| OPEN06 | Configurable early protection | Allow players to disable or customize an initial grace period that eases pressure from major threats and temporary shortages. |
| OPEN07 | Reversible construction and planning | Offer undo, refunds and a planning mode to preview layouts and costs for roads, districts and castles before committing funds. |
| OPEN08 | Immediate personal exploration | From founding, the player can walk or ride through camp and return to planning at will. No Town Hall or tutorial completion is required. |

**Illustrative New Frontier session**

| Approximate time | What a player might experience |
| --- | --- |
| 0–5 minutes | Watch or skip the arrival, inspect supplies, favorite a family and walk through camp. |
| 5–10 | Pause, sketch a dirt road to the river, revise the curve and commit the route. |
| 10–15 | Zone the first homes. Watch a founding household move out of camp and open its new address from the chronicle. |
| 15–25 | Establish water access, farmland and a market. Follow a food cart from the farm to the stalls. |
| 25–35 | In a mountain valley, dwarves find a cavern. In a forest, elves propose a canopy neighborhood. |
| 35–45 | If the mine opens and ore carts delay grain deliveries, trace the queue and compare a new crossing with relocating future workshops. |
| 45–60 | Choose a specialization, plan the permanent Town Hall or continue refining the settlement. |

**Proposed checks.** Pause and revise a road while a cart is moving. The cart stays put until play resumes. Cancel a district plan and verify that funds and existing homes are untouched. Skip all tips and decline the encounter. Verify that normal development continues and that the simulation does not manufacture a shortage to advance a lesson.

**Open for detailed design.** Balance the grace period and its clock, determine how far undo extends once citizens move in, and set refund rules for completed work. Disabled threats remain disabled after protection expires.

### Success and recovery

- **V01.** A beginner can feed and house the first families using the default zoning brush. Advanced district controls remain optional.
- **V02.** A growing city should present at least two sensible responses to a major shortage. Every serious warning leads to a location, a cause and an action.
- **V03.** In Standard play, warn of projected insolvency and keep recovery options accessible. A deficit alone never ends a default game. Emergency grant terms remain open.
- **V04.** In a customized Sandbox game, allow unlimited construction funds and disabled hostile events. Retain household demand and visible trips so development still makes sense.
- **V05.** Continue after milestones. A small, prosperous trading town and a dense, layered capital are both valid outcomes.

The first review covers the decisions that shape a city. Detailed combat, spell lists, diplomacy, tax rates and production recipes belong in later chapters. Their effects on routes, land and residents can already be tested with simple scenarios.

## 2. World structure | GDD-003

**From the brief.** Forests can support elven homes, mountains can hold dwarven settlements, and wilderness can contain creatures and dungeons. The surroundings should give the player reasons to draw different cities on different maps.

### WS01 • World size, scale and boundaries | Confirmed

| ID | Decision | Player experience |
| --- | --- | --- |
| WS01.1 | Seamless continuous world (Option C) | Every civilization occupies a physical location the player can eventually visit. A cross-border journey proceeds without switching regional maps. Travel access and permission to build remain separate. |
| WS01.2 | Selectable world sizes | Offer multiple sizes, including very large worlds if technical testing supports them. |
| WS01.3 | Detail by distance and importance | Follow an individual journey in detail while distant economies and ecosystems advance at lower detail. Preserve identities, locations and consequences across transitions. |
| WS01.4 | Configurable boundaries | Default to natural boundaries on conventional maps. Offer east-west wrapping for circumnavigation. |
| WS01.5 | Selectable geography | Offer configurations such as continents, archipelagos, inland seas, mountain kingdoms and riverlands. |
| WS01.6 | Consistent physical scale | Buildings, people, vehicles, roads and terrain use compatible real-world proportions across planning and street views. Travel pacing is a separate balancing decision. |
| WS01.7 | Shared vertical space | Underground, surface and elevated environments occupy the same physical world. Actual entrances and connections determine travel between elevations. |
| WS01.8 | Cameras and bookmarks | Support world, regional, city, district, street and underground views, first- and third-person ruler exploration, citizen and caravan following, party and military spectating, overlays and saved camera locations. |

**Simulation continuity.** CIV01 governs how much detail is simulated. WS01.1 governs where the player can go. Use five levels of detail for the viewed area, its surroundings, distant settlements, distant kingdoms and uninhabited wilderness. A foreign city remains geographically present even when its economy is summarized. Following a subject brings its surroundings into detailed view. Preserve the identities of favorite citizens, families, parties and historical figures.

**Unvalidated size targets.** Explore square maps with sides of 4, 8, 16, 32, 64, 128 and 256 km, plus custom sizes. Begin evaluation at 16 and 32 km. Maximum dimensions, settlement capacity, detail thresholds and travel speeds require testing.

#### Follow a merchant caravan from market to market • Design priority

**Confirmed experience.** Select a caravan leaving a home market and follow it continuously through the countryside, across a border and into a foreign city. The far end of the route is a working city that the player can inspect. Observing it confers no governing authority.

**Proposed review journey.** A caravan loads twelve crates of tools at Copperdeep. Follow the wagons over the river and through a mountain pass. Bookmark the pass, jump back to the capital to approve a bridge repair, then resume following the caravan. A delay at the foreign gate has left the wagons queued outside. Follow them through the streets to the receiving market and inspect the delivery.

- The camera can stay with the caravan for the whole journey. Crossing a simulation boundary never substitutes a generic wagon or ends the trip.
- Leaving the camera elsewhere does not stop travel. Returning shows the correct elapsed progress, including delays. Jumping to a bookmark moves only the camera.
- With no losses or intermediate sales, twelve crates leave the source once and reach the destination once. During transit they belong to the shipment. A blocked route delays arrival even when nobody is watching.
- For a wrapping map, repeat the trip across the east-west seam. Camera tracking and route distance remain continuous.

### WS02 • Procedural world generation | Confirmed

| ID | Decision | Player experience |
| --- | --- | --- |
| WS02.1 | Reproducible seeds | Enter or generate a master seed. Override individual seeds for geography, terrain, climate, resources, underground features, magic, creatures, civilizations or history. Preserve the settings and generator version needed to reproduce a world. |
| WS02.2 | Presets and advanced settings | Start with a world preset or customize environmental, magical, settlement and historical parameters. |
| WS02.3 | Connected generation rules | Geology and elevation influence rivers, climate and resources. Those conditions shape habitats, settlement sites and trade routes. Magical exceptions can have identifiable causes. |
| WS02.4 | Interactive preview | Inspect regions, compare candidate sites and switch among terrain, climate, resources, politics, history, trade, threats and settlement suitability overlays. Allow limited information for discovery-focused play. |
| WS02.5 | Component locks | Preserve a favorite landscape while rerolling civilizations or history. Preview dependent changes. If requested changes conflict with a lock, explain the conflict before proceeding. |
| WS02.6 | Validation and warnings | Check connectivity, founding viability, terrain conflicts and access to essentials. Distinguish a challenging but playable start from a broken map. Offer adjustments or regeneration. |
| WS02.7 | Portable world creation | Save, import, export and share seeds with reproduction settings, reusable generation templates and complete generated worlds before player settlement. |
| WS02.8 | Share living worlds | Download a world another player has developed and found a new civilization within its existing geography, settlements and history. |

#### Founding a civilization in another player’s world • Design priority

**Confirmed experience.** A shared living world includes the consequences of play. Its settlements, abandoned works and recorded events give the next player a distinct starting point. Founding a new civilization adds a chapter to that world’s history while preserving earlier civilizations and their accomplishments.

**Proposed flow.** Open an imported world in World Manager. Preview its age, founding opportunities and known neighbors. Choose a starting site and founding party through GV05.2. Start an independent local copy. Existing kingdoms continue under simulation control. The original creator’s save remains unchanged. Live multiplayer and synchronization are separate decisions.

**Example for review.** A player exports a world in year 700. Greywatch Castle stands abandoned on the river bend. A second player founds a port downstream, trades with a surviving mountain kingdom and sends adventurers upriver. They enter the original triangular courtyard and find the kitchen stair. If the first player already recovered the royal banner, its history remains available but the banner cannot be looted twice.

**Proposed checks**

- Compare the export and import before founding. Verify the date, borders, buildings, rulers, chronicle and location of unique artifacts. A seed alone cannot restore these player-made changes.
- Advance the imported copy and verify that the source save is unchanged. Check that a chronicle search distinguishes the original founding from the new arrival.
- When no viable site remains, explain the constraint before setup. Never clear an existing settlement silently to make room.
- Reproduce a generated world with the same seeds, settings and generator version. Reroll history with geography locked and verify that coastlines, rivers and mountain passes remain in place.

**Open details.** Decide how to handle missing custom assets, version compatibility, attribution, resharing permissions and what imported history a newly founded civilization can see.

### WS03 • Continents, oceans, islands and waterways | Confirmed

| ID | Decision | Gameplay consequence |
| --- | --- | --- |
| WS03.01 | Diverse landmasses and coastlines | Continents, islands, archipelagos, sheltered bays and straits offer different founding and trade opportunities. Entire landmasses may remain undiscovered until explored. |
| WS03.02 | Navigable seas | Depth, currents, reefs and hazards influence ship routes and viable harbor sites. A shallow crossing suitable for a ferry may block a loaded merchant ship. |
| WS03.03 | Working rivers | Rivers support commerce, passenger travel, irrigation, industry and settlement growth. |
| WS03.04 | Simplified dynamic water (Option B) | Represent changes in flow and water level from rainfall, snowmelt, drought, withdrawals, storage and diversions. Add local detail where it affects decisions. |
| WS03.05 | Shared watersheds | Upstream dams, withdrawals and releases can affect downstream farms, shipping and relations between civilizations. |
| WS03.06 | Player-built waterways | Excavate ponds and lakes, draw canals and build dams and reservoirs. Terrain and water supply determine whether they fill and remain usable. |
| WS03.07 | Water quality | Track contamination separately from volume. Show sources, affected users and options for prevention or treatment. |
| WS03.08 | Modular ports and harbors | Arrange waterfront facilities individually. Berths, access depth, workers, storage and inland connections determine throughput. |
| WS03.09 | Persistent individual ships | Follow a named vessel, inspect its crew and cargo, and trace voyages and changes of ownership throughout its life. |
| WS03.10 | Maritime exploration | Fund expeditions, discover new lands and routes, dispatch rescue missions and revisit wrecks for investigation or salvage. |
| WS03.11 | Underwater civilizations | Include aquatic populations, submerged settlements and trade with surface ports in the long-term vision. This feature may be deferred to a later development phase. |
| WS03.12 | Configurable maritime emergencies | Apply GV04.2 controls to each maritime threat. Players can independently enable, disable and adjust the frequency and severity of individual hazards. |

#### A ship’s life from launch to final voyage • Design priority

**Confirmed experience.** Select a ship at the dock, follow its journey to a foreign port and inspect the same vessel years later under a different owner. The ship retains its history across voyages, owners and crews. Its past belongs to the vessel and remains accessible after a sale.

**Proposed ship register.** Favorite a vessel from its profile. The overview shows the builder, launch date, home port, owner, captain, crew, condition and current destination. The voyage log links departures and arrivals to routes, cargo manifests and significant incidents. The ownership timeline shows who held the ship during each voyage. A name change preserves the former name for searches.

**Illustrative history of The Wandering Star**

| Year | Event | What a player can revisit |
| --- | --- | --- |
| 84 | Silverwater Trading commissions the ship at Eastport. | Shipyard, first owner and launch record |
| 85 | Captain Elara Stormwind delivers iron to Port Azure. | Original captain, crew, route and delivered cargo |
| 103 | The Harbor Guild buys the vessel and renames it Dawn Treader. | Both names, transfer date and the voyages of each owner |
| 109 | The ship rescues a stranded expedition. | Survivors and the rescue entry in the World Chronicle |
| 132 | A reef collision ends its final voyage. | Last known position, wreck and subsequent salvage history |

**Proposed review checks**

- Follow a departure through a canal lock, across open water and into a foreign berth. Switch to the capital mid-voyage and return. The ship’s position, delays, crew and cargo reflect elapsed simulation time.
- Sell and rename a favorite ship, then reload the save. The favorite still points to the same vessel. Earlier manifests retain their original owner and captain. The new owner appears on later voyages.
- After a wreck, retain the voyage log and link recovered artifacts to the wreck. A salvaged item cannot be recovered twice.

#### Proposed watershed test

A town fills a reservoir upriver from a foreign port. Falling water leaves a cargo ship unable to clear a shallow reach while ferries pass. Let the player trace the delay to the reservoir and compare slower filling with a controlled release. Once the channel is deep enough, the same ship can resume its journey. Test pollution separately so navigable water can still be unsafe to drink.

### WS04 • Terrain, elevation and terraforming | Confirmed

| ID | Decision | Player experience |
| --- | --- | --- |
| WS04.01 | Hybrid terrain representation (Option C) | Use conventional surfaces for broad landscapes and localized three-dimensional terrain for excavation, overhangs, tunnels and chambers. This is the preferred direction pending technical validation. |
| WS04.02 | Precise terrain tools | Raise, lower, flatten, smooth, grade, terrace, excavate, fill and restore selected ground. Support adjustable brushes, drawn boundaries, contours, snapping, numeric elevations and slopes, previews and undo. |
| WS04.03 | Hybrid earthworks (Option C) | Plan instantly, including while paused. Preview labor, hauling, materials, cost, duration and affected structures. Once authorized, crews perform the work over time. Allow optional instant completion through settings. |
| WS04.04 | Recover excavated materials | Use suitable stone from a castle site in its own walls. Reuse materials on site, stockpile them, sell them or transport them to other projects and settlements. |
| WS04.05 | Foundations for uneven ground | Suggest a suitable foundation and show its cost. Allow compatible alternatives such as stepped foundations, stilts, retaining walls and excavated platforms. |
| WS04.06 | Roads across difficult terrain | Offer automatic terrain adjustment, manual elevation and grade controls, bridges, tunnels, switchbacks and cut-and-fill. Slope and load affect travel. |
| WS04.07 | Configurable stability and erosion | Excavation and drainage can change slope stability and erosion risk. Preview known risks and mitigation. Honor individual disaster settings. |
| WS04.08 | Property and preservation | Check land rights, borders, protected habitats and historic sites. Identify affected parties and available permissions or negotiations before work begins. |
| WS04.09 | Magical earthworks | Offer trained specialists and mana-powered terrain shaping alongside conventional crews. Keep traditional methods viable. |
| WS04.10 | Historical landscapes | Record major works in the chronicle and let players compare historical maps of terrain, river courses, coastlines and construction sites. |

#### Building Greywatch from the mountain • Design priority

**Confirmed experience.** Cutting the castle plateau produces usable material. The player can direct suitable recovered stone into the modular castle project. Local stone reduces the need to purchase or haul stone from elsewhere.

**Proposed project workflow.** Select the plateau and draw the castle footprint. The preview separates estimated usable stone from soil, rubble and other materials. Choose “Reserve stone for Greywatch” and a surplus destination. Crews expose stone as they excavate. Masons prepare blocks, and builders use them as each section becomes ready. The player can inspect the source of the blocks and compare the final yield with the survey.

| Illustrative project ledger | Usable stone blocks |
| --- | ---: |
| Produced from the excavation after processing | 1,200 |
| Used in the curtain wall | 700 |
| Used in the keep | 400 |
| Remaining in the town stockpile | 100 |

**Proposed review checks**

- Preview and cancel the plateau. No stone enters inventory. Actual production begins with excavation.
- Reserve the stone for the castle. Other projects cannot spend the same blocks. If the yield falls short, show the deficit and allow the player to wait, import stone or revise the design.
- Route the surplus into storage. Verify that only 100 blocks remain available in the example and that restoring the slope requires fill. Repeated excavation cannot duplicate stone.
- Open Greywatch’s chronicle entry and compare the original mountainside with the finished plateau, keep and walls. Preserve that comparison after the castle becomes a ruin.

**Open for detailed design.** Determine surveying accuracy, processing yields, handling costs and how undo works once materials have been sold or incorporated into buildings.

### WS05 • Biomes, climates and ecosystems | Confirmed

| ID | Decision | Gameplay consequence |
| --- | --- | --- |
| WS05.01 | Diverse natural and fantasy biomes | Regional landscapes offer different resources, hazards and opportunities, from coastal mangroves to enchanted woodlands. |
| WS05.02 | Distinct underground and aquatic biomes | Cavern forests, subterranean lakes, reefs and deep waters can support distinct ecosystems. Playable aquatic settlements remain a long-term feature under WS03.11. |
| WS05.03 | Local environmental conditions and microclimates | Elevation, light, rainfall, soil, groundwater and mana can make two nearby sites suitable for different activities. |
| WS05.04 | Flexible environmental preferences | Peoples have typical preferences and individuals can differ. Physical requirements determine whether a home is feasible. |
| WS05.05 | Ecosystems evolve across generations | Forests mature, species migrate, habitats decline and damaged landscapes can recover. |
| WS05.06 | Hybrid vegetation simulation (Option C) | Track developed areas, important forests and significant trees in detail. Simulate distant ordinary woodland in aggregate while preserving individual landmarks and historic changes. |
| WS05.07 | Named and protected trees | Name individual trees, grant protection and inspect their histories across centuries. |
| WS05.08 | Crop suitability | Climate, soil and local growing conditions influence yields, encouraging regional specialization and trade. |
| WS05.09 | Environmental history | Compare past and current landscapes to trace changes caused by logging, farming, mining, urban growth and magic. |
| WS05.10 | Active restoration | Undertake projects such as reforestation, wetland repair, soil recovery or magical purification. Recovery can take generations. |
| WS05.11 | Optional long-term climate change | Configure long-term climate shifts independently of ordinary seasons and weather. |
| WS05.12 | Environmental overlays | Inspect climate, soil, water, vegetation age and density, biodiversity, pollution, erosion, mana, corruption and historical changes. |

#### The life of a named tree • Design priority

**Confirmed experience.** Players can name a particular tree, protect it and return hundreds of years later to inspect its history. Its identity must survive distant simulation, changes to the surrounding district, and saving and reloading the world.

**Proposed example • Founders’ Oak**

| Year | Tree history |
| --- | --- |
| 1 | The founding families plant a silver oak beside their temporary camp. |
| 86 | A descendant names it Founders’ Oak. The council grants protection. |
| 214 | The road authority reroutes a boulevard around the oak. The player can compare both street layouts on the historical map. |
| 408 | The first canopy walkway opens in its branches. The tree record links to the builders and the district it connects. |
| 536 | During Founder’s Day, a visitor opens the oak’s history and sees the original camp map beside the modern square. |

**Proposed behavior and checks**

- Keep naming and protection independent. The inspector shows species, age, health, protection status, supported structures and dated events. Distinguish estimated age from the first documented sighting.
- Exclude protected trees from automatic clearing. When a road or excavation would remove one, highlight the conflict and offer an alternate route or an explicit protection review before work begins.
- Move the camera to another continent for decades, then reload. The original oak retains its name, age, protection and history even if the surrounding forest has changed.
- Protection governs development. Whether the tree can succumb to age, disease or an enabled disaster remains a design choice. If lost, preserve its location and history in the chronicle. A replacement tree begins its own record.

### WS06 • Underground world and geological layers | Confirmed

| ID | Decision | Player experience |
| --- | --- | --- |
| WS06.01 | Continuous elevations (Option C) | Excavate at any supported height. Name and bookmark working elevations for quick navigation. A sloping road can cross several of them without a floor transition. |
| WS06.02 | Local geology | Material hardness, stability, permeability and yield affect tools, time, cost and recoverable resources. Geological formations vary by location. |
| WS06.03 | Precision excavation | Draw tunnels, chambers, ramps, shafts and stairs. Specify elevation, dimensions and slope. Reserve support pillars, seal openings and refill excavations. |
| WS06.04 | Three excavation modes | In the default hybrid mode the player lays out main routes and halls while developers excavate individual lots. Automatic and manual modes allow more or less private excavation within permitted boundaries. |
| WS06.05 | Underground transport | Connect districts with stairs, ramps, lifts, mine carts, freight tunnels, canals and ferries. Capacity and cargo limits affect jobs, trade and evacuation. |
| WS06.06 | Configurable stability | Inspect spans and weak points. Preserve natural pillars or add reinforcement. Apply the selected cave-in and subsidence settings. |
| WS06.07 | Configurable air and temperature | Model district ventilation, smoke, air quality and heat at a simplified level. Allow players to disable ventilation requirements. |
| WS06.08 | Lighting and visibility | Light affects residents according to their needs. A player-only visibility aid illuminates known spaces on screen without changing living conditions or revealing secrets. |
| WS06.09 | Dynamic underground water | Extend WS03 to aquifers, lakes and underground rivers. Excavation can cause flooding. Pumps, barriers, floodgates and drainage provide responses. |
| WS06.10 | Discoveries grounded in the world | Excavation exposes actual geological features, ruins, dungeons and neighboring settlements consistent with the world and its history. |
| WS06.11 | Underground viewing tools | Use precise elevation controls, cutaways, vertical sections, isolated chambers and overlays for infrastructure, hazards, resources and connections. |
| WS06.12 | Monumental architecture | Design vaulted halls, cliff dwellings, multilevel bridges, palaces, statues, harbors and strongholds within the excavated space. |
| WS06.13 | Fully underground civilization | Found and sustain a civilization indefinitely without discovering or settling the surface. Reaching it can be an accidental historic event. |

#### First light above Stonehold • Design priority

**Confirmed experience.** A dwarven civilization can thrive for centuries underground. An ordinary mining project can become the first expedition ever to reach the surface. Discovery depends on where the crew digs. Players who stay below can keep playing indefinitely.

**Proposed playthrough**

| Year | What happens |
| --- | --- |
| 1 | Families arrive by a cavern passage beside a freshwater lake. The camp supplies the first mushroom growers, fishers and builders. |
| 147 | Freight lifts connect deep forges to terraced housing. A canal carries food across the lake. Generations know the vaulted market as the heart of their world. |
| 386 | A surveyor follows a seam uphill. The gallery breaks through a thin hillside into daylight. The player can follow the crew to the opening and see the valley from the miners’ position. |
| 387 | The council may seal the entrance, guard it or sponsor a surface expedition. The chronicle records the breakthrough, its location and the crew, even if the opening is resealed. |

**Proposed checks**

- Generate an isolated start with no surface road, imports or open sky. Verify local food, water, building materials, light and viable air circulation when enabled. Basic progression must not require a surface-only resource, crop or tutorial action.
- Under restricted discovery, check previews, cross sections, advisor messages, bookmarks and historical records for accidental disclosure of the surface. Simulate events above ground independently. The breakthrough reveals the immediate surroundings, leaving distant geography undiscovered.
- Compare two routes through the same mountain. A tunnel that stays inside the rock triggers no discovery. A gallery that opens onto the valley creates a real route in both directions. Record first discovery once, including across save and reload.
- Preserve the opening as a historical location. A later generation can visit the exact place where its ancestors first saw daylight.

### WS07 • Treetop and elevated civilizations | Confirmed

| ID | Decision | Player experience |
| --- | --- | --- |
| WS07.01 | Full elevated settlements | Plan housing, markets, public services, industry and civic spaces throughout forests, cliff faces and suspended districts. |
| WS07.02 | Measurable tree capacity | Inspect each supporting tree’s size, species, health, existing loads and remaining capacity before adding structures. |
| WS07.03 | Three construction modes | Hybrid is the default. The player builds main routes, major platforms and public works. Developers add individual platforms and buildings within zones. Manual mode lets players prepare every platform. Automatic mode allows developers to create local connections and platforms throughout suitable zones. |
| WS07.04 | Continuous elevations | Name and bookmark working heights. Build between them and follow trips across the canopy. |
| WS07.05 | Elevated transport | Connect districts with footbridges, freight lifts, suspended routes and aerial services. Show which connections can carry people, heavy cargo or both. |
| WS07.06 | Living architecture | Druids can guide growth into bridges, rooms and other structures. Traditional construction, accelerated growth and combinations remain available. |
| WS07.07 | Living supports | Tree health, structural loads and damage to roots affect safety. Show which platforms, routes and residents are exposed. |
| WS07.08 | Long-term cultivation | Plant and tend trees for future development. A protected grove can become a neighborhood generations later. |
| WS07.09 | World Trees | Rare, configurable World Trees can sustain entire civilizations and preserve the ruins of earlier societies in their branches and trunks. |
| WS07.10 | Floating settlements | Develop naturally floating islands. Artificial floating cities are a later-phase goal, with magical supply and maintenance requirements to be designed. |
| WS07.11 | Configurable emergencies | Apply disaster and response controls to canopy hazards. Plan alternate bridges, evacuation lifts and safe gathering areas. |
| WS07.12 | Independent elevated civilizations | Sustain housing, food, water, construction and transport entirely above the surface. No mandatory trip to the forest floor. |
| WS07.13 | Independent vertical territories | Different governments may occupy the canopy, surface and underground at the same location. A single multicultural government may also administer all three. Shared routes and services are possible. |

#### Reclaiming the elven city inside a World Tree • Design priority

**Confirmed experience.** A new civilization can discover and reclaim the surviving platforms, chambers and temples of an ancient elven civilization within a living World Tree. Its history connects the earlier builders, the tree’s own growth and the new settlements.

**Proposed playthrough • The bells of Aeltharion**

1. **Find a way in.** While restoring a lower freight landing, workers uncover an elven stair enclosed by centuries of new growth. The tree’s history names a lost city but gives no map of its interior.
2. **Follow the explorers.** Watch a party ascend the stair to a silent bell tower. Its balcony overlooks abandoned homes and a temple across a broken bridge. The expedition records the route and returns with a bell bearing the old city’s crest.
3. **Choose what to restore first.** The surviving branch can support a light footbridge. A freight crossing requires another support. Grow a living arch over time or route supplies through a longer chain of existing platforms.
4. **Bring residents back.** Once access and structural capacity permit, reopen a residential terrace. Preserve the temple, restore it to public use or defer work. Unexplored chambers remain available to later expeditions.
5. **Connect both histories.** A newly appointed bell keeper can trace the tower to its original builders. Record the first ringing in centuries as a separate event linked to the restoration. Keep the original settlement and the new civilization distinct in the chronicle.

**Proposed review checks**

- Revisit a partially reclaimed tree after several generations. Repaired routes, occupied homes, unopened rooms and recovered artifacts retain their states. A second expedition cannot retrieve the same bell.
- Protect the tree while permitting an approved restoration. Preview root or branch damage before work begins. A new occupant does not erase a structure’s earlier history.
- Place an independent surface settlement beneath the canopy. Switching layers shows who governs each site. Zoning an elevated market leaves the surface town’s zoning untouched. Specific permits and shared access agreements remain open for WS10.

### WS08 • Natural resources and resource distribution | Confirmed

| ID | Decision | Gameplay consequence |
| --- | --- | --- |
| WS08.01 | Broad resource categories | Natural, agricultural, industrial and magical materials supply construction, households, trade and manufacturing. Specific materials and recipes remain open. |
| WS08.02 | Regional distribution | Geography, geology, climate and magical conditions shape availability. A recommended start provides the essentials while regional differences encourage trade. |
| WS08.03 | Physical deposits | A mineral vein occupies a three-dimensional formation. Mines approaching it from opposite sides draw from the same remaining quantity. |
| WS08.04 | Configurable depletion and regeneration (Option C) | Default to finite mineral deposits, ecological renewal of biological resources and resource-specific magical renewal. Offer abundance, depletion and regeneration controls, including unlimited deposits. |
| WS08.05 | Discovery and uncertainty | Prospecting and surveys reveal estimated location, depth, quantity and confidence. Exploration and extraction refine the estimates. |
| WS08.06 | Extraction industries | Private and public operators can use methods suited to the site, from surface gathering and quarrying to deep mining and magical extraction. |
| WS08.07 | Material quality | Grade, purity and condition affect processing yield, suitability and value. Automate routine selection while allowing detailed inspection. |
| WS08.08 | Separate mineral rights | Surface ownership and underground extraction rights can belong to different parties. Show the applicable rights before work begins. WS10 will cover permissions. |
| WS08.09 | Salvage, recycling and reuse | Recover useful material from abandoned settlements, wrecks, demolition and discarded goods. Condition affects what can be reused directly, reprocessed or sold. |
| WS08.10 | Strategic reserves | Set minimum stocks, surplus exports, emergency imports and release policies. Delegate execution to governors or advisors within their authority and budgets. |
| WS08.11 | Legendary resources | Configure the occurrence of rare or unique materials during world generation. Their discovery can shape trade and diplomatic relations. |
| WS08.12 | Resource maps and history | Inspect survey coverage, quality, depth, remaining supply, extraction and depletion estimates, renewal, rights, routes, stockpiles, shortages and historical production. Distinguish survey estimates from confirmed finds. |

#### A second life for abandoned settlements and shipwrecks • Design priority

**Confirmed experience.** Recover and reuse materials from physical remains in the world. A successor civilization can use the stone of a fallen settlement or the surviving timbers and fittings of a wreck in its own construction.

**Proposed workflow.** Survey the site, inspect likely yields and transport costs, mark features to preserve, then assign recovery crews and destinations. Show how removing material affects the remaining structure and what later restoration would require. Recovered cargo, reusable components, recyclable scrap and unique artifacts have separate outcomes.

| Site | Player decision | Lasting result |
| --- | --- | --- |
| Greywatch Castle | Preserve the gatehouse and recover fallen wall blocks for a riverside quay. | The gatehouse remains explorable. The cleared rubble no longer supplies stone. Restoring the wall later requires replacement blocks. |
| Wreck of the Dawn Treader | Recover bronze fittings for a ferry, send damaged metal to a foundry and preserve the ship’s bell. | The ferry uses the recovered fittings. The bell retains its link to the vessel and its earlier name, The Wandering Star. The wreck remains a marked site. |

**Proposed review checks**

- Recover 120 usable blocks. Deliver 80 to the quay, hold 30 in reserve and sell 10. The original site and available inventory cannot supply those blocks again. Verify the same balances after saving and reloading.
- Recover the bell once. Its history links to the final voyage, wreck, recovery crew and current location. A second expedition can retrieve only what remains.
- Load a shared living world after partial salvage. Preserve the altered ruins, any remaining cargo and the historic record. The new civilization inherits no duplicate materials.
- Compare salvage against quarrying using usable yield, labor, hauling and processing cost. Exact recovery rates, ownership of wrecks and historical protection rules remain open.

### WS09 • Time, seasons, weather and calendar | Confirmed

#### WS09.1 • Simulation time, calendar and speed controls | Confirmed

| ID | Decision | Player experience |
| --- | --- | --- |
| TIME01 | Unified calendar with historical advancement (Option D) | One timeline governs citizen routines, journeys, construction, wages, harvests, aging and historical dates. Acceleration changes how quickly the world advances. |
| TIME02 | 360-day year | Twelve 30-day months form four 90-day seasons. Each day has 24 hours. |
| TIME03 | Custom calendar displays | Choose familiar, fantasy, custom or numeric month labels. Show world and civilization dates together. Changing labels preserves the underlying date. |
| TIME04 | Variable speed | Pause, use slow motion, observe at real time or accelerate. Normal day duration and maximum sustained speed require performance testing. |
| TIME05 | Historical advancement | Advance to a date or event, including jumps of years, decades and centuries. Preserve ongoing activity, resource use and historical continuity during faster simulation. |
| TIME06 | Configurable interruptions | Choose events that stop advancement, such as a favorite citizen’s wedding, a ship’s arrival, a treasury threshold or a threat to a settlement. Return at the event so the player can respond. |
| TIME07 | Advancement reports | Compare starting and ending conditions and review significant events with links to the chronicle. An interrupted report covers only elapsed time. |
| TIME08 | Automatic restore point | Save the pre-advance world before a historical jump. Provide a way to return to that exact state. |
| TIME09 | Spectator time controls | Retain time controls while watching citizens, caravans, ships, expeditions and battles. Changing cameras preserves speed by default. |
| TIME10 | Long-term retention | Preserve ancestry, founders, rulers, favorites, notable people, landmarks, ships, artifacts, property ownership and occupancy histories, treaty records and significant events permanently. Summarize routine transactions and statistics over time. |

**Proposed continuity checks.** Start a voyage on the last day of a year. Advance 25 years with an arrival interruption enabled. Verify that the calendar rolls over, the ship arrives only once and the report ends on its arrival date. Restore the pre-advance save and verify the ship is still at sea with its cargo. Compare normal and accelerated runs for missed scheduled events, duplicate payments and resource imbalances.

##### Visual historical replays • Confirmed feature

Players can revisit significant events visually from the chronicle. The experience should remain useful when players missed the event during historical advancement or discovered its significance centuries later.

**Proposed example • The first daylight at Stonehold.** In year 800, select the mining crew’s breakthrough in year 386. See the hillside as it stood before the present city existed. Follow the surveyor through the final cut, pause as daylight enters the gallery and switch to an exterior view. Select the surveyor to open the family record. Return to the same location in the present to compare the two landscapes.

**Proposed playback rules**

- Pause the live world during playback. Give the replay its own timeline, speed controls, viewpoint selection and an option to hide the interface. Exiting restores the prior date, camera and speed. Watching a disaster cannot create fresh casualties or rewrite history.
- Label a scene **Recorded replay** when preserved simulation detail supports the original sequence. Label a scene **Historical reconstruction** when the chronicle supplies the participants, location and outcome but intermediate movement is approximate. Show a written record alone if even a reconstruction lacks sufficient evidence.
- Keep the permanent historical record independent of high-detail replay storage. Test event capture, storage costs, player-pinned replays, compatibility after game updates and inclusion in shared worlds before promising exact playback coverage.

**Confirmed under WS12.4.** Hybrid recording combines automatic capture, player preferences and labeled reconstruction. Players can protect recordings and export cinematic videos. Specific capture defaults and storage budgets remain open.

#### WS09.2 • Citizen aging, lifespans and generational progression | Confirmed

| ID | Decision | Player experience |
| --- | --- | --- |
| LIFE01 | Distinct maturation and lifespans | Different peoples mature and age at different rates on the same calendar. Exact age ranges remain balancing decisions. |
| LIFE02 | Visible aging | Recognize the same citizen through childhood, adulthood and old age as appearance, activities and responsibilities change. |
| LIFE03 | Organic family formation | Citizens form relationships and households, marry, have children and adopt according to their circumstances and preferences. |
| LIFE04 | Configurable compatibility (Option C) | World rules define compatible lineages and recognized hybrid populations. Family trees also represent adoptive relationships and households independently of biological ancestry. |
| LIFE05 | Inherited traits | Physical features, magical potential and selected talents can run in families with individual variation. Citizens develop their own values and choose careers. |
| LIFE06 | Interactive genealogy | Trace ancestors and descendants across settlements and civilizations. Select two citizens to see their recorded relationship and the path connecting them, or indicate when no link is known. |
| LIFE07 | Inheritance | Wealth, property, businesses, vessels, artifacts and other possessions may pass to heirs. Ownership histories preserve each transfer. |
| LIFE08 | Death records | Preserve identity, age, date, cause, surviving family, occupation, place of remembrance and historical distinctions. |
| LIFE09 | Municipal death care | Provide burial facilities, cemeteries and culturally distinct memorial traditions. A named memorial tree can connect future generations with an ancestor. |
| LIFE10 | Configurable magical longevity | Extend limited resurrection to eligible citizens. Support life extension and exceptionally rare, optional immortality. Eligibility, costs and legal restrictions await detailed design. |
| LIFE11 | Personal historical memory | Long-lived witnesses can contribute knowledge from events and places they personally experienced. Their testimony can influence exploration, diplomacy and research. |
| LIFE12 | Independent controls | Configure aging, maturation and lifespan settings, births, mortality and related systems. Biological modifiers share the unified calendar and preserve dated events. |

##### The elf who remembered the lost city • Design priority

**Confirmed experience.** A living citizen can remember a city destroyed centuries ago and help an expedition rediscover it. A player's ability to inspect the World Chronicle is separate from what an expedition knows.

**Proposed example.** In year 214, an elven courier named Sylvara delivered letters to the hillside city of Vaelora. She used a stair behind the western mill when the main bridge was closed. In year 263 a landslide buried the city. In year 907, an expedition finds the bridge foundations, but every surviving map ends at the river.

The guild identifies Sylvara as a former visitor. Her recollection places the stair above a fork in the old millrace. The river has changed course. Comparing her account with the historic river map reveals a search area. The party uncovers the stair and records which passages are still safe. Vaelora’s rediscovery entry credits both the explorers and Sylvara, linking back to her original journey 693 years earlier.

**Proposed review checks**

- Tie firsthand knowledge to a recorded experience. Another elf of the same age who never visited gains no automatic knowledge of the stair.
- Distinguish a remembered route from a verified current route. A buried stair may require excavation. Testimony reveals no unvisited chambers or current occupants.
- Preserve the memory through historical advancement and save/reload. If Sylvara dictates her account to an archivist, later generations can consult the dated testimony after her death.
- Keep a separate route to discovery through ordinary surveys and excavation so the city remains discoverable if no witness survives.

**Open details.** Decide how memories fade, who can request testimony, and how inheritance interacts with a pending resurrection.

#### WS09.3 • Seasons, agriculture and environmental cycles | Confirmed

| ID | Decision | Gameplay consequence |
| --- | --- | --- |
| SEAS01 | Regional seasons | Regions share one calendar but experience local seasonal conditions, including opposite seasons across hemispheres where applicable. |
| SEAS02 | Visible change | Vegetation, rooftops, clothing, streets and daily activities reflect local seasons. |
| SEAS03 | Crop cycles | Farmers plant, tend and harvest according to crop requirements, weather, labor and growing conditions. |
| SEAS04 | Hybrid agricultural management (Option C) | Private farms make routine production decisions. Players guide them through zoning, subsidies, contracts and trade policies. Government farms allow direct management. Automatic operation remains available. |
| SEAS05 | Soil and rotation | Track fertility and recovery. Automate routine crop rotation and soil care by default. |
| SEAS06 | Livestock | Simulate breeding, feed, shelter and health. Significant animals can have individual identities and pedigrees. |
| SEAS07 | Storage and preservation | Food spoils at different rates depending on storage and processing. Smoking, drying, cooling and magical preservation extend usable life. |
| SEAS08 | Seasonal preparation | Forecast local needs such as winter fuel, monsoon supplies or dry-season water. Compare available and usable reserves against expected consumption. |
| SEAS09 | Seasonal labor | Harvests and other demand peaks attract temporary workers. Citizens can seek alternative work in quieter periods. |
| SEAS10 | Seasonal transport | Weather and seasonal conditions alter capacity and route availability. Caravans may switch from a mountain pass to an underground route. |
| SEAS11 | Player-created traditions | Create holidays and recurring festivals commemorating selected events in the civilization’s own history. |
| SEAS12 | Seasonal living costs | Local conditions influence clothing, heating, cooling and building maintenance needs. |
| SEAS13 | Adaptation | Research and magic both offer ways to extend growing seasons, protect harvests and sustain production in difficult climates. |

##### Turning a chronicle entry into an annual festival • Design priority

**Confirmed experience.** Players can create their own annual festivals commemorating historical events in their civilization. The original event remains available to later generations through the chronicle.

**Proposed workflow.** Select an event in the chronicle and choose “Create commemoration.” Suggest its anniversary, original location and participants. Let the player name the festival, choose the date, duration, participating settlements, venues, activities and budget, and decide whether it is a public holiday. Preview expected attendance, supplies and staffing conflicts before confirming.

**Illustrative festival • Stonehold’s Festival of First Light**

In year 386, a mining crew reached daylight for the first time. Each anniversary, families gather at the old mine entrance. A lantern procession follows the crew’s route to the surface. At the opening, the lanterns go out so children can see the sunrise. The ceremony ends with a feast in the underground market.

On the 500th anniversary in year 886, select a miner’s name on the festival program to open their biography, trace living descendants and revisit the discovery through the chronicle. The page distinguishes the original discovery from later celebrations.

**Proposed review checks**

- Create the holiday directly from the discovery entry. Changing month names or crossing hemispheres preserves the selected date. Historical advancement records each scheduled occurrence once.
- If the original passage is sealed, offer a new route, a commemorative venue or a skipped year. Keep the link to the original site.
- Compare a harvest-week public holiday with an evening observance. Show labor and food costs, then account for actual consumption once. Pausing or ending the tradition preserves earlier records.

#### WS09.4 • Weather, forecasting and atmospheric conditions | Confirmed

| ID | Decision | Player experience |
| --- | --- | --- |
| WX01 | Simplified atmospheric simulation (Option B) | Regional systems move across the map and respond to terrain, seasons, humidity, temperature and prevailing winds. Settlements can experience different conditions simultaneously. |
| WX02 | Natural and magical weather | Weather can help or hinder travel, agriculture, infrastructure and magical services. Individual hazards respect disaster settings. |
| WX03 | Forecasting progression | Observation, research, instruments and magic improve forecast range and confidence. |
| WX04 | Interactive weather map | Inspect current conditions, projected paths, uncertainty and estimated arrival times by settlement or route. |
| WX05 | Visible local effects | Terrain, rooftops, transport, clothing and outdoor activity reflect local conditions. |
| WX06 | Configurable skies | Support celestial features including multiple moons, lunar phases, eclipses and other astronomical events. |
| WX07 | Celestial influences | Events can affect magic, creatures, tides, navigation, holidays and cultural traditions. |
| WX08 | Magical weather control | Advanced civilizations can manipulate weather. Diverting a storm can affect neighboring settlements and diplomatic relations. |
| WX09 | Autonomous responses | Citizens, merchants and authorities can act on forecasts, such as harvesting early or delaying a sailing. Government responses follow standing policies. |
| WX10 | Historical records | Preserve significant events and regional weather records with dates, places and links to the chronicle. |
| WX11 | Independent controls | Separate simulation frequency and intensity, gameplay consequences and audiovisual effects. Reducing flashes or thunder leaves the underlying forecast unchanged. |

##### Custom recurring celestial portals • Confirmed feature

During world generation, players can create recurring celestial events that temporarily open routes to other civilizations or dimensions. Use the unified world calendar so the schedule can outlive its creators and continue across successor civilizations.

**Proposed event editor.** Set the name, celestial trigger, first occurrence, interval, open duration, entrance, destination and warning period. Preview the next three occurrences. Distinguish settings known to the world creator from discoveries available to the current civilization.

**Illustrative event • The Twin Moon Crossing.** Every 250 years the moons align above a ruined observatory. For seven days, a gate connects it to a harbor in another dimension. In year 250, an expedition negotiates permission to trade. In year 500, descendants of the original merchants return with a copy of the treaty. The far harbor has a new government. The player can inspect the original agreement and discover whether its terms still hold.

**Proposed review checks**

- Advance past multiple cycles. Each crossing opens and closes once per scheduled occurrence. An enabled alert stops advancement before the next opening. Loading a shared world preserves the next date.
- Link each visit to the recurring event in the chronicle. Preserve travelers, cargo, artifacts and ownership across crossings. A second visit cannot duplicate a unique artifact.
- Respect disabled warfare and disaster settings even when a portal opens. Let players commemorate a crossing with a recurring festival.

**Open decisions.** Determine who controls each endpoint, what happens to travelers and cargo when the gate closes, how far-side settlements evolve between openings, and whether portals support permanent colonies. The example’s dates and treaty rules are illustrative.

### WS10 • Territory, borders and land ownership | Confirmed

#### WS10.1 • National territory and territorial expansion | Confirmed

| ID | Decision | Gameplay consequence |
| --- | --- | --- |
| TERR01 | Hybrid territorial management (Option D) | Combine drawn claims, acquisitions, diplomacy and organic influence from settlements and infrastructure. |
| TERR02 | Configurable founding territory | Choose an initial claim size and preview its boundary before settling. Exact sizes remain open. |
| TERR03 | Distinct territorial statuses | Distinguish claims, effective control and recognized sovereignty. Show disputes, leases, protections and shared arrangements where applicable. |
| TERR04 | Multiple routes to expansion | Settle, buy, exchange or negotiate land. Military acquisition requires warfare to be enabled. Peaceful single-city progression remains viable. |
| TERR05 | Wilderness claims | Explore and survey land, declare a claim and establish a physical presence such as an outpost before full recognition. |
| TERR06 | Optional administrative hierarchy | Organize and name provinces, counties, settlements, districts and neighborhoods as needed. A small city can omit intermediate levels. |
| TERR07 | Border tools | Draw freeform or polygon boundaries, follow rivers, ridges, coasts or roads, snap to existing borders and preview conflicts. |
| TERR08 | Acquisition and upkeep | Preview one-time costs separately from ongoing administration, access and service expenses. |
| TERR09 | Noncontiguous territory | Establish overseas colonies, distant outposts and enclaves. Transport and administration can connect holdings without a continuous land corridor. |
| TERR10 | Voluntary withdrawal | Transfer or sell territory, relinquish a claim or grant independence. Preserve residents, built structures and history through the change. |
| TERR11 | Persistent place names | Name geographical features and administrative areas. Retain earlier names and the periods when they were used. |
| TERR12 | Animated historical political map | Select a date or replay thousands of years of changing territory, including the rise, expansion, fragmentation, union and collapse of civilizations. |

##### Watching civilizations rise and fall • Design priority

**Confirmed experience.** From the world map, select a historical period and watch political boundaries change over centuries or millennia. A fallen kingdom remains available for historical inspection. Include generated history before the player arrived and subsequent events in the same world.

**Proposed controls.** Play, pause, scrub, change playback speed, jump to the next border change or follow a civilization. Select a border to inspect the dated claim, treaty, succession or other event that changed it. Use period-appropriate labels and distinguish disputed claims from recognized territory. Switch between surface, underground and canopy jurisdictions while retaining the selected date.

**Proposed review example.** Begin a 2,000-year replay with a mountain city-state. Pause as it establishes an island colony, then follow the colony through independence, a name change and a union with another kingdom. Search by its original name to find the island centuries after the founding state disappears.

**Proposed checks**

- Step backward and forward across independence. The island changes government on the recorded date. Its settlement and local history continue. The mainland’s underground neighbor retains its own borders.
- A claim appears before recognition. A viewer can tell when effective control changed and inspect the reason. Never invent intermediate conquests to smooth the animation.
- Save, reload and compare the same historical dates. Playback leaves the live world unchanged. Under restricted discovery, the replay must respect what the player can see.
- Prototype replay performance across millennia using dated boundary changes and periodic map snapshots. Storage strategy and measured limits remain open.

#### WS10.2 • Private property, land parcels and ownership | Confirmed

| ID | Decision | Player experience |
| --- | --- | --- |
| PROP01 | Identifiable owners | Inspect who owns developed land and structures, including public, private, institutional and shared ownership. |
| PROP02 | Hybrid parcel generation (Option D) | Roads and zoning generate suitable lots automatically. Players can draw, merge, subdivide, adjust, reserve and preserve parcels. Preview affected occupants and rights before committing. |
| PROP03 | Separate interests | Land, buildings and individual units can have different owners and tenants. Inspect a ground lease, shop operator and upstairs household independently. |
| PROP04 | Dynamic valuation | Access, amenities, scenery, services, hazards, condition, supply and demand influence value. Explain major changes. |
| PROP05 | Housing and investment markets | Households can rent, share, buy, build, invest or move. Businesses and landlords can offer homes and commercial space. |
| PROP06 | Public works on private land | Preview acquisition, compensation, relocation and construction costs. Negotiate, use lawful compulsory purchase where permitted or choose an alternative route. |
| PROP07 | Generational estates | Property can pass to heirs. Preserve family ownership history across divisions, sales and transfers. |
| PROP08 | Comprehensive property history | Select a building to trace every owner, resident household, tenant and business, with dates, units, old addresses and significant events across centuries. |
| PROP09 | Taxes and housing policies | Governments can set property taxes, rent controls and housing policies across applicable jurisdictions. |
| PROP10 | Preservation | Protect individual buildings, parcels and entire neighborhoods. Flag conflicts before redevelopment or demolition. |
| PROP11 | Maintenance and decay | Condition responds to upkeep, materials and exposure. Neglect can lead to declining value, unsafe occupancy, abandonment and ruin. |
| PROP12 | Property industries | Citizens and businesses can pursue development, speculation, appraisal, property management and restoration. |

##### Eight centuries at 14 Royal Market Street • Design priority

**Confirmed experience.** The building inspector opens a dated record of every owner, business and family that occupied the building. Preserve simultaneous uses, vacancies and changes in ownership even when occupants stay. Keep these records when routine payments are summarized under TIME10.

**Proposed interaction.** Choose a year to see who owned the land, who owned the structure and who occupied each unit. Select a name to open the corresponding family, citizen or business history. Filter by unit or event type. Search by current or former address.

| Year | Selected entries in the building record |
| --- | --- |
| 12 | Mara Stone builds a home on land leased from the town at 6 East Lane. |
| 74 | Mara’s heirs lease the ground floor to Riverbend Bakery. The Stone family remains upstairs. |
| 118 | The Merchant Guild buys the building. Both leases continue. The town retains the land. |
| 203 | The rear garden becomes a separate parcel. East Lane becomes Royal Market Street. The house receives number 14. |
| 812 | A player inspecting the present tavern opens its earliest entry and finds Mara in the founding roster. |

**Proposed review checks**

- Compare years 117 and 118. A new building owner appears without creating false move-out or move-in events. The landowner remains unchanged.
- Search the old address after subdivision. Show the same building and link the garden’s new parcel to its former parent. Future tenants of a new garden cottage never appear as occupants of the original house.
- If the house is demolished and rebuilt, retain the first building’s record. Link both structures through the site history and distinguish their occupants.
- Advance centuries, save and reload, then import a shared world. Verify that short tenancies, overlapping uses and ordinary families remain searchable alongside celebrated owners.

#### WS10.3 • Vertical territory, mineral rights and airspace | Confirmed

| ID | Decision | Gameplay consequence |
| --- | --- | --- |
| VRT01 | Hybrid vertical ownership (Option D) | Use familiar layers for everyday decisions. Define exact horizontal and vertical limits for a chamber, corridor or overlapping claim when needed. |
| VRT02 | Independent rights | Manage surface, mineral, excavation, water, timber, canopy, transit and magical rights separately. Permission to tunnel does not automatically include permission to sell the ore. |
| VRT03 | Transferable interests | Sell, lease, inherit or transfer eligible rights. Preserve the holder, scope, term and history of each interest. |
| VRT04 | Underground permissions | Preview conflicting foundations, infrastructure, protected sites and borders. Show required permissions, easements and compensation before authorizing excavation. |
| VRT05 | Canopy and root protection | Separate tree stewardship, root protections, platforms and buildings from ownership of the ground below. |
| VRT06 | Consequences across layers | Damage to protected roots or rock formations can threaten structures, harm ecosystems and violate treaties. Respect configured hazards and peaceful play. |
| VRT07 | Airspace | Designate flight corridors, restricted zones and international overflight agreements. |
| VRT08 | Maritime and seabed rights | Distinguish shipping, fishing, salvage, underwater sovereignty and seabed extraction. A surface shipping agreement alone grants no seabed mining rights. |
| VRT09 | Shared infrastructure | Multiple civilizations can jointly fund and operate facilities, divide maintenance obligations and share proceeds by agreement. |
| VRT10 | Three-dimensional inspection | Select a location and inspect known jurisdictions, owners, rights, restrictions and disputes using overlays and vertical cross sections. |
| VRT11 | Three administrative settings | Simplified automates most permissions. Standard leaves significant conflicts to the player. Advanced exposes detailed permits, contracts and negotiations. Delegated authority follows spending and approval limits. |

##### The Three Kingdoms Grand Lift • Design priority

**Confirmed experience.** Build a shared transportation hub connecting a dwarven underground city, a human surface settlement and an elven canopy civilization. Each retains its government and territory. Players can follow a person or shipment through connected transport systems and inspect who operates each segment.

**Proposed layout**

| Stop | Passenger connection | Freight connection |
| --- | --- | --- |
| Deepstone below ground | Mine cart station and passenger lift | Foundry sidings feed a heavy freight lift. |
| Riverhaven at the surface | A common concourse links both lifts to streets and ferries. | A transfer warehouse divides heavy loads among carts and smaller canopy lifts. |
| Silverleaf in the canopy | Elevated bridges lead to homes and the market. | A reinforced landing limits loads to the capacity of the supporting trees. |

**Proposed journey.** A dwarven engineer rides from Deepstone to supervise a bridge repair in Silverleaf. Twelve crates of fittings follow by freight. The lower lift carries all twelve. The upper lift carries four at a time. When the engineer reaches the worksite, the remaining crates may still be queued at Riverhaven. Selecting the bridge project shows which crates are in storage, in transit or delivered.

**Proposed review checks**

- Close the upper freight lift after one load. Four crates have arrived and eight remain at the transfer warehouse. Passenger service and surface deliveries can continue if their routes remain open. Resuming service delivers the remaining eight exactly once.
- For a sample agreement, divide 1,000 gold of fares and 250 gold of upkeep in shares of 40% for Riverhaven, 35% for Deepstone and 25% for Silverleaf. Verify net receipts of 300, 262.50 and 187.50 gold respectively. The agreement determines shares. They need not match construction contributions.
- Preview a lift shaft crossing protected roots. Show the relevant authority and alternate alignments without revealing undiscovered chambers. Simplified administration must still respect the protection agreement.
- Record the joint opening in all three chronicles with a shared event reference. Later changes in ownership or border policy preserve the original agreement in the historical record.

#### WS10.4 • International borders, crossings and disputes | Confirmed

| ID | Decision | Player experience |
| --- | --- | --- |
| BDR01 | Independent border policies | Set different entry rules for each neighboring or distant civilization. |
| BDR02 | Physical crossings | Build and staff checkpoints, customs houses and international terminals. Inspections and queues affect actual journeys. |
| BDR03 | Transit rights | Allow passage along an agreed route without granting general entry. A traveler may transfer between Grand Lift platforms without permission to enter Riverhaven. |
| BDR04 | Citizenship records | Track birthplace, citizenship, residence, immigration and naturalization separately and preserve changes over time. |
| BDR05 | International employment | Citizens can live in one kingdom and work in another. Commuting depends on available routes and permissions. |
| BDR06 | Customs and trade | Set tariffs, exemptions, quotas, import restrictions and export policies. Show which agreement or policy affects a shipment. |
| BDR07 | Illegal commerce | Simulate smuggling and customs enforcement as part of the economy. |
| BDR08 | Refugees | Preserve personal identities, occupations, family ties and histories through displacement, resettlement and return. |
| BDR09 | Emerging disputes | Historical claims, scarce resources and shared geography can create disagreements between governments. |
| BDR10 | Peaceful resolution | Support negotiation, compensation, arbitration, mediation and shared rights. Keep meaningful resolution available with warfare disabled. |
| BDR11 | Permanent treaty documents | Inspect the original text and signatories, dated amendments, recorded violations, renewals, expiration terms and current status across generations. |
| BDR12 | Persistent infrastructure | Former crossings remain available for reuse, preservation or abandonment as borders move. Retain earlier functions in property history. |
| BDR13 | Configurable administration | Simplified automates routine management. Standard escalates important decisions to the player. Advanced exposes crossing-specific controls for staffing, tariffs and agreements. |

##### A thousand years of the Treaty of the Three Kingdoms • Design priority

**Confirmed experience.** Select an agreement still in effect a millennium after signing and inspect the original document, individual signatories, amendments and historical violations. The original wording and earlier versions remain accessible after renewal or expiration.

**Proposed interaction.** Select a toll on a Grand Lift shipment and open the governing clause. Compare the original wording with the version in force on any chosen date. Select a signature to inspect that ruler’s biography and descendants. Select a violation to see the clause in force at the time, the affected parties and the outcome.

| World year | Illustrative treaty history |
| --- | --- |
| 284 | Queen Elara of Riverhaven, King Thrain of Deepstone and Speaker Sylvara of Silverleaf sign a 500-year transit agreement. Article IV guarantees toll-free passage for relief grain. |
| 612 | Riverhaven collects a toll on relief grain. The archive links the shipment, the finding that Article IV was violated and the refund. |
| 701 | The signatories’ successors amend Article IV to include medicine. The original grain exemption remains intact. |
| 784 | The three governments renew the agreement for 500 years. The renewal records its own representatives. |
| 1283 | The governments approve an extension through year 1784. |
| 1284 | A merchant challenges a toll on medicine. The player can open the 701 amendment and verify that the exemption still applies. |

**Proposed checks.** Inspect a medicine shipment dated 612. The later amendment cannot apply retroactively. Verify that the original three signatories remain distinct from renewal representatives. Advance a millennium, save and reload, then import the living world. The historic violation, refund and original text remain inspectable after routine commercial records have been summarized.

### WS11 • Exploration, mapping and undiscovered regions | Confirmed

| ID | Decision | Player experience |
| --- | --- | --- |
| WS11.01 | Configurable visibility (Option D) | Default to knowledge-based exploration. Offer full visibility and traditional fog of war, with independent controls for geography, resources, politics, threats and other layers. |
| WS11.02 | Dated knowledge | Track discovery level, source, accuracy and observation date separately for each type of information. A well-charted coast may have outdated political borders. |
| WS11.03 | Citizen discoveries | Farmers, hunters, merchants and other residents contribute alongside professional explorers. Preserve who discovered what and when. |
| WS11.04 | Physical maps | Maps can be created, copied, traded, collected, inherited, lost and recovered. Preserve authorship, date and provenance. |
| WS11.05 | Cartography | Skilled cartographers can accompany expeditions, update charts and operate mapmaking businesses. Skill affects accuracy. |
| WS11.06 | Sponsored expeditions | Set objectives, destination, personnel, supplies, budget and risk tolerance. Follow the expedition during its journey. |
| WS11.07 | First contact | Observe encounters and preserve the date, participants, location and outcome in history. |
| WS11.08 | Hybrid transmission (Option C) | Players can witness events immediately. Official knowledge updates when a report reaches the appropriate institution. Offer instant communication as a setting. |
| WS11.09 | Loss and rediscovery | Active civilizations may lose access to knowledge through destroyed records, lost witnesses or collapse. The permanent player archive preserves the historical record. |
| WS11.10 | Archaeology | Employ archaeologists, fund digs and research, recover artifacts and develop museums and related industries. |
| WS11.11 | Naming discoveries | Retain local names or choose new ones. Record discoverers, dates and later changes without erasing earlier usage. |
| WS11.12 | Historical comparison | Replay actual world history and the selected civilization’s knowledge at the same historical date. |

#### Two maps of the same day • Design priority

**Confirmed experience.** Compare what existed with what a civilization knew at the time. A later discovery must never rewrite what the civilization previously believed. Keep the actual event date, eyewitness observation date and official receipt date distinct.

**Proposed interface.** Synchronize the date, zoom, camera position and elevation across two maps. Select a difference to inspect the latest report available on that date, its source and the next update. Let the player advance to the event, observation or arrival of the news. Offer a spoiler warning before revealing previously unknown areas in an unrestricted historical comparison. Viewing the archive never transmits information to a civilization.

**Example • The missing capital of Blackstone**

| Year | What existed | What Eldoria knew |
| --- | --- | --- |
| 410 | A visiting merchant finds Blackstone Keep thriving. | The merchant returns that year with a chart showing the occupied capital. |
| 432 | A landslide destroys the keep. | The chart still shows the capital. Eldoria has received no new report. |
| 447 | A market town opens across the river. | The keep remains the last known capital, with an aging source date. |
| 460 | Eldorian explorers survey the ruins and find the town. The player can watch. | The survey is still aboard the expedition ship. The capital’s chart remains unchanged. |
| 461 | The ship reaches Eldoria and submits the survey. | The official map now shows the ruins and town, observed in 460 and reported in 461. |

**Proposed review checks**

- Rewind to 447 after receiving the survey. Verify that the old chart appears in Eldoria’s view and the new town appears only in the actual-world view.
- If the ship sinks before reporting, keep the chart unchanged until another source arrives. A salvaged journal retains its original observation date.
- In instant communication mode the 460 observation updates Eldoria’s knowledge immediately. In either mode, spectating alone cannot change trade routes or unlock diplomacy.
- After save, reload or a historical jump, reproduce both views on the same date. Respect restricted discovery in ordinary maps and replays. The precise spoiler controls for the comparison view remain open.

### WS12 • World history generation | Confirmed

#### WS12.1 • Historical generation, world ages and simulation depth | Confirmed

| ID | Decision | Player experience |
| --- | --- | --- |
| HIST01 | Hybrid historical simulation (Option C) | Simulate broad developments in distant eras and increasingly detailed settlements, households and economic activity closer to play. Preserve significant people, places, artifacts and events across eras. |
| HIST02 | Configurable world age | Select a young world or generate millennia of history. Tens of thousands of years are a design target subject to generation time and storage tests. |
| HIST03 | Dynamic historical eras | Identify eras from consequential events. Global and local histories can mark different turning points. |
| HIST04 | Connected causes and consequences | A fallen capital can leave physical ruins, displaced families, disrupted trade, successor states and rival claims. |
| HIST05 | Generation controls | Adjust population, politics, technology, magic, disasters, warfare and other historical influences. |
| HIST06 | Independent historical depth | Choose generation detail separately from world age. A short, richly documented history and a long, broadly simulated one are both valid. |
| HIST07 | Watch history unfold | Observe an animated political map during generation. Inspect emerging settlements, changing borders and fallen civilizations. |
| HIST08 | Control generation | Pause, save, resume, extend the target date or stop early and begin founding in the current world. |
| HIST09 | Historical checkpoints | Preserve selected moments as playable starting points. Create alternate timelines while retaining the original history. |
| HIST10 | Distinct historical perspectives | Distinguish actual events, official accounts, witness memories, archaeological evidence, religious interpretations, legends, myths and lost knowledge. |
| HIST11 | Consistency validation | Check dates, ancestry, ownership, signatories, artifacts, geography, routes and surviving consequences before play, including when starting from an earlier checkpoint. |

##### Choosing when to enter history • Design priority

**Confirmed experience.** Watch the world develop before choosing when to establish a civilization. Stop at the current moment or return to a saved checkpoint. Starting a new timeline preserves the original world and gives the player a chance to change what happens next.

**Proposed walkthrough.** Set a target of 5,000 years. In year 2,183, an empire’s floating capital is drawing heavily on a regional mana source. Pause, inspect the surrounding valley and save a checkpoint. Resume generation. In year 2,246, the capital falls. Its surviving citizens found three rival kingdoms. When generation ends, compare three starts.

| Starting point | Situation on arrival |
| --- | --- |
| Year 2,183 | Found a settlement while the capital is still airborne. Trade or research could change its fate. |
| Year 2,246 | Start from a checkpoint saved after the disaster. Survivors need shelter and the valley’s routes have changed. |
| Year 5,000 | Settle beside ancient ruins. Local accounts disagree about what caused the fall. |

**Proposed review checks**

- Clearly distinguish dates available for historical viewing from playable checkpoints. Mark the current generation year and let the player save it before continuing.
- Prepare the chosen year at playable detail. Respect earlier facts when filling gaps. A person already recorded as dead cannot become a living governor. A bridge built in a later year must not exist yet.
- Keep future outcomes out of the new civilization’s maps, archives and diplomatic knowledge. Events after the branch can change. Keep the original timeline available for comparison.
- Validate a founding site against conditions in that year. If a valley is occupied, offer alternative sites without erasing its residents or advancing time.
- Save during generation, reload and resume. Check the year, selected settings, existing checkpoints and historical continuity.

**Open details.** Decide automatic checkpoint frequency, whether arbitrary dates can be reconstructed for play, how to handle missing records in older eras and how much disk space to reserve. No maximum age or generation speed is guaranteed.

#### WS12.2 • Ancient civilizations, dynasties and historical figures | Confirmed

| ID | Decision | Player experience |
| --- | --- | --- |
| LEG01 | Permanent civilization profiles | Inspect a fallen kingdom’s founding, rulers, territory, culture, achievements, decline, surviving sites and successors. |
| LEG02 | Geographically accurate remains | Find a former capital beneath a later city or follow a surviving aqueduct back to its builders. |
| LEG03 | Persistent dynasties | Trace royal and noble families through reigns, marriages, exile, branching lines, extinction and restoration across kingdoms. |
| LEG04 | Configurable succession | Governments can select and reform succession laws. Evaluate historical transfers under the laws in force at the time. |
| LEG05 | Emergent historical figures | Citizens become significant through their actions. Later discoveries can change how their lives are understood. |
| LEG06 | Evidence-based biographies | Generate biographies from recorded events and link to people, places, works and sources. Leave unsupported details unknown. |
| LEG07 | Family reputations | Families develop traditions, specialties and standing over generations. Individuals can choose different careers and earn their own reputations. |
| LEG08 | Cultural evolution | Trade, migration and contact can transform or combine customs, architecture, language and artistic traditions. |
| LEG09 | Survival after collapse | People, families, religions and customs can continue in other communities after a government falls. |
| LEG10 | Restoration | Research, descendants and recovered artifacts can support restoration of an ancient civilization. Ancestry can establish a claim. Present ownership and recognition still require resolution. |
| LEG11 | Influential nonroyal families | Merchant, artisan, banking and other families can accumulate property, wealth and political influence across generations. |
| LEG12 | Commemoration | Honor individuals through monuments, holidays, memorial trees, named landmarks and cultural traditions. Link honors to their biographies. |

##### The last descendant of House Ironcrest • Design priority

**Confirmed experience.** An ordinary citizen can be the last surviving descendant of a dynasty whose kingdom vanished thousands of years ago. Discovering the connection can bring a forgotten civilization back into political life.

**Proposed investigation.** In year 4,721, Durgan Vale repairs freight lifts in Deepstone. Ironcrest fell in year 1,842, exactly 2,879 years earlier. An excavation beneath a freight station uncovers an evacuation register listing the last monarch’s daughter under the surname Vale. An old guild ledger connects her to a family of engineers. The player opens Durgan’s family tree and asks the archivist to reconcile the two records.

1. **Follow the evidence.** Show the documented descent and highlight gaps. Let players inspect individual links and jump between the two family trees. A shared surname or possession of the crown alone cannot prove descent.
2. **Test the claim.** Research surviving branches, including families that emigrated. Use “last known descendant” when records are incomplete. Reserve “last surviving descendant” for cases where the simulation can establish it and the player has sufficient evidence. A shallow historical simulation must not treat missing people as dead.
3. **Respect citizen autonomy.** Durgan may accept a public role, support a cultural restoration or remain an engineer. Record lineage separately from succession eligibility, willingness to govern and diplomatic recognition.
4. **Connect the discovery to the world.** The ruins may be occupied. A museum, negotiated restoration or a new settlement honoring Ironcrest can preserve the discovery without displacing residents or forcing war.

**Proposed checks.** Reveal a second living branch through a foreign archive. Update the current claim while preserving the earlier report as a dated belief. Test a separate world with a verified sole survivor. Advancing history must preserve that citizen’s original family, occupation and property records. A restored kingdom does not automatically inherit current territory or reactivate expired treaties.

#### WS12.3 • Legendary artifacts, lost technologies and historical mysteries | Confirmed

| ID | Decision | Player experience |
| --- | --- | --- |
| ART01 | Permanent artifact identities | Trace a significant object through creation, ownership, custody, locations, repairs, loss and recovery. Preserve its record even if the object is destroyed. |
| ART02 | Significance earned through events | An ordinary possession can become a national treasure because of who carried it and what happened. |
| ART03 | Independent measures of value | Assess material rarity and historical significance separately. A common iron lantern can outrank a jeweled replica in a museum collection. |
| ART04 | Authentication | Investigate inscriptions, illustrations, materials, provenance and testimony. Track replicas, deliberate counterfeits and mistaken attributions separately from the actual object. |
| ART05 | Lost knowledge | Civilizations can lose advanced techniques and rediscover them through surviving works, records, other societies or witnesses. |
| ART06 | Staged recovery | Move from discovery through translation, study, reconstruction and testing before a recovered technique becomes usable at scale. |
| ART07 | Generated historical mysteries | Derive unanswered questions and discoverable clues from the world’s actual past. |
| ART08 | Investigation management | Assign researchers and budgets. Track evidence, competing explanations, witnesses, active expeditions and unresolved questions. |
| ART09 | Working cultural institutions | Museums, archives and libraries support preservation, research, education, tourism and local economic activity. |
| ART10 | Modular museums | Design galleries, place exhibits and walk through the completed museum in first person. Inspect an object at its display case. |
| ART11 | Configurable deterioration | Storage, exposure and materials influence condition. Fund restoration or disable decay. |
| ART12 | Functional magical artifacts | Some items confer abilities, costs or curses. Discovering how to use them can require research. |
| ART13 | Player-created heritage | Name and preserve objects from the player’s own civilization and choose how to exhibit them. |
| ART14 | Continuity across civilizations | Surviving objects retain their identities and histories through political collapse, succession and shared living-world exports. |

##### The Lantern of First Light • Design priority

**Confirmed experience.** An ordinary lantern carried by a dwarven miner when Stonehold first discovered daylight can become a priceless exhibit thousands of years later. Its value comes from its place in history. It needs no enchantment or rare material.

**Illustrative history**

| World year | Event | Evidence available to a later investigator |
| --- | --- | --- |
| 386 | A miner carries a standard iron lantern through the final cut above Stonehold. | The crew’s issue ledger pairs the miner with a stamped inventory number. |
| 418 | The miner’s family lends the lantern for the Festival of First Light. | A procession sketch shows a distinctive repair to the handle. |
| 886 | Craftspeople produce replicas for the 500th anniversary. | A workshop order identifies the commemorative batch. |
| 1,204 | During an evacuation the original is sealed in the guild vault. | A surviving inventory lists its last recorded location. |
| 3,371 | Archaeologists recover a lantern from the vault. A museum already displays a supposed original. | Investigators compare the stamp, repaired handle and workshop order. |
| 3,386 | The museum opens a gallery on the 3,000th anniversary. | Visitors can inspect the original and a labeled festival replica, each with its own history. |

**Proposed museum interaction.** Open the display case record to see the miner’s name, the breakthrough site, the evidence for authentication and the object’s route to the museum. Follow links to the family tree, the annual procession and the year 386 event. Label the scene according to available replay evidence under WS09.1.

**Proposed checks**

- Capture the connection between the miner, object and expedition at the breakthrough even if the player only names the lantern years later. Do not invent missing evidence.
- A museum loan changes custody without changing ownership. Correcting a mistaken attribution preserves the old exhibit label as a dated historical belief.
- A replica cannot replace the original’s history. After a shared-world import, each object has one current location. Returning to the excavated vault cannot produce another original.
- If the original was destroyed, retain its record and allow a clearly labeled reproduction. A historical reconstruction cannot restore the physical object.

#### WS12.4 • World chronicles, historical archives and replay integration | Confirmed

| ID | Decision | Player experience |
| --- | --- | --- |
| ARC01 | Grand Archives | Open a central historical interface from gameplay or the main menu. Browse chronicles, people, families, properties, organizations, treaties, artifacts, voyages, maps and replays. |
| ARC02 | Universal search | Search across collections. Filter by date, place, people, affiliations, relationships, event type, significance and evidence quality. |
| ARC03 | Zoomable timeline | Move from an individual day to entire eras. Align tracks such as a dynasty, its territory and major public works. |
| ARC04 | Connected records | Follow links between sources, bookmark entries and retrace navigation without losing the selected date or subject. |
| ARC05 | Cinematic replay | Control time, camera position, subjects, paths and overlays where retained detail permits. Playback leaves the live world unchanged. |
| ARC06 | Hybrid historical recording (Option D) | Automatically capture major events, configure additional subjects, protect selected recordings and label reconstructions. Use written records where visual evidence is insufficient. |
| ARC07 | Retrospective time-lapse | Generate videos of development, landscapes and political change from retained history, including events that occurred before the player chose a camera. |
| ARC08 | Historical comparisons | Align dates and viewpoints for side-by-side views, sliders, former footprints and historical overlays. |
| ARC09 | Physical archives | Libraries, museums and repositories preserve knowledge available to a civilization. Their loss does not erase the permanent player archive. |
| ARC10 | Historical narratives | Generate readable accounts offline from recorded facts. Support causal claims with evidence and distinguish disputed accounts from established events. |
| ARC11 | Historical exports | Export illustrated civilization histories, biographies, family trees, maps and videos for use outside the game. |
| ARC12 | Player authorship | Write and annotate journals, proclamations, exhibit labels and lore. Preserve authorship separately from simulation records. |
| ARC13 | Anniversary notifications | Configure reminders for people, families, places, treaties, discoveries and other milestones. Link to commemoration tools. |
| ARC14 | Foundational data management | Design for historical retention from the outset. Validate links across saves, updates and shared worlds. Estimate storage, separate optional recordings from permanent history and test snapshot, change tracking and compression strategies. |

##### Illustrated history books • Design priority

**Confirmed experience.** Choose a civilization and historical period and generate an illustrated book from the Grand Archives. A player can publish the story of a civilization that has fallen or share a volume alongside a living world.

**Proposed workflow.** Choose the period, subjects and historical perspective. Preview a table of contents organized by era. Select maps, portraits, family trees, artifacts and event illustrations. Edit captions and add a foreword. Preview page breaks, source notes and missing illustrations before exporting. PDF and HTML are proposed formats.

**Example spread • The First Light of Stonehold.** The left page shows the year 386 mining gallery in cross section, with the crew’s path to daylight marked. The right page pairs the lantern’s museum portrait with the story of its recovery and the year 3,386 anniversary. Caption the museum image with its own date. A source note links the issue ledger, family records and authentication report.

##### Historical time-lapse videos • Design priority

**Confirmed experience.** Return to a location after centuries of play and create a time-lapse of its evolution using available historical data. No original live camera recording is required when sufficient snapshots or reconstruction data exist.

**Proposed workflow.** Select dates, camera, playback duration, captions, seasons, lighting and map layers. Preview a coverage timeline distinguishing recorded scenes, reconstructions and gaps. Offer a dated map or title card for a gap. Let the player preview without interface elements and estimate output size before rendering. MP4, offline rendering and high-resolution presets require technical validation.

**Example film • A Thousand Years Above the River.** Fix the camera on a ridge overlooking the founding camp. Watch a timber crossing become a stone bridge, Greywatch rise from the quarry and a harbor spread along the river. Pause on the flood year to show the former shoreline. Close on the surviving Founders’ Oak framed by the modern square.

**Proposed review checks**

- Generate a book and film for the same dates. Confirm that names, ownership, buildings and political borders agree with the selected historical period and timeline branch.
- In a civilization-knowledge edition, exclude discoveries that had not reached the civilization by the selected date. Label player commentary, uncertain claims and reconstructed imagery.
- Remove an unprotected optional recording in a test save. Preserve the chronicle, book sources and protected recordings. Offer only supported visual alternatives for the affected clip.
- Measure storage and export time on a long-lived world before committing to output limits. A canceled export leaves the save and archive unchanged.

### WS13 • World editor and custom maps | Current discussion

Decide how creators shape new geography, customize generated worlds and prepare independent scenarios without changing the source world.

### Before founding

Offer a readable starter valley and later a choice of generated maps with reusable seeds. Preview water, fertile land, rock, mature woodland, external routes and known risks. Flag a challenging start explicitly. A standard surface start needs buildable land, a food source or dependable imports, a reachable arrival route and enough funds to connect them. It must work without magic or a particular people. For an isolated underground start, use WS06.13 and check local self-sufficiency instead of requiring an external route. For WS07.12, verify that the founding party can obtain essentials and reach its first homes entirely above ground.

| ID | World rule | Player-facing result |
| --- | --- | --- |
| W01 | Terrain has elevation, grade, soil, water access, tree maturity and underlying geology. | Hovering with a chosen tool explains suitability in plain language. |
| W02 | Surface, underground and canopy can occupy the same horizontal location. Each has its own occupancy and access. | A surface street above a tunnel leaves the tunnel intact unless excavation intersects it. |
| W03 | Entrances, stairs, ramps and lifts connect specific places and transport modes. | A stair solves a walking problem. It cannot take an ox cart. |
| W04 | Select one layer to edit. Fade others, label connectors and keep a visible layer indicator. | Painting canopy housing never overwrites the market beneath it. |
| W05 | Outside routes bring migrants and imports and carry exports. All arrivals use a valid connection. | Cutting the sole road stops new cart arrivals. Existing stock remains usable. |
| W06 | Major changes preview direct and indirect losses. | Felling one tree may remove a home and strand a neighboring platform. Both appear in the preview. |
| W07 | Discoveries reveal opportunities and risks. | A newly found dungeon may create demand for lodging or raise travel risk. Threat-free play retains exploration and trade. |
| W08 | Excavation can connect previously isolated underground spaces under DUN04. | A breach creates a physical route for miners, adventurers and creatures. Sealing it changes access for all three. |

### Boundaries and expansion

Start with a surveyed valley and an outlined boundary. Show nearby opportunities before the player expands. Preview both adjacent expansion and distant holdings, including acquisition and ongoing costs under WS10.1. Changing the visible layer incurs no fee and grants no new building rights. Check the governing authority at the selected elevation under WS07.13. The player still pays for excavation, platforms and access.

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

An empty valley needs workers for its farms, food for its workers and customers for its merchants. Give the founding party temporary shelter, provisions and a small construction supply. Allow a basic stall to buy food from outside at a premium only through a known, reachable trade route. Isolated founders must have provisions and a local food source that can supply the camp before those reserves run out. Show how long reserves will last. Founding households can take farm jobs while permanent homes are under construction.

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
| Draconians | Town homes and urban estates | Human–dragon hybrids can hold property and participate in government under GV03.2c. |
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

1. **Founding.** GV05.2 confirms single or mixed expeditions. Balance starting supplies and professions for each origin.
2. **Time.** WS09.1 confirms one clock for daily routines and generational change. Validate normal day length and accelerated simulation against the same calendar.
3. **Ownership.** Which businesses can change hands, and how should purchase offers, sale prices and outstanding obligations work under GV01.2?
4. **Growth.** WS10.1 confirms multiple expansion routes. Balance initial claim sizes and costs. Check whether a player can reach essential resources without a forced growth strategy.
5. **Scale.** Is the desired endgame a detailed town of thousands or a metropolis of hundreds of thousands? Choose a target before promising a particular level of individual detail.

### Draft history

- **v0.1** established the concept, candidate systems and initial playable scope.
- **v0.2** separates the six foundational areas, records proposed choices and adds observable checks. The initial alternatives are retained in the file history.
- **v0.2, review 1** records F01 through F06 as confirmed and opens the Game Vision review with GV01.
- **v0.2, review 2** confirms optional ruler exploration on foot and horseback without RPG progression. Citizen and business autonomy remain open.
- **v0.2, review 3** confirms GV01.2, including private development, incentives, public ownership, two-way business transfers and favorites. GV02 is next.
- **v0.2, review 4** confirms hybrid progression, optional sandbox unlocks and citizen-driven research with player priorities. GV02.2 remains open.
- **v0.2, review 5** confirms all six measures of success and separate scenario play. Civilization history receives special emphasis. GV03.1 is next.
- **v0.2, review 6** confirms evolving magical civilizations, mana as a managed utility and individual magical aptitude. GV03.2 opens with expedition control.
- **v0.2, review 7** confirms expedition autonomy and sponsorship, individual careers, party favorites, live dungeon and combat observation, and limited resurrection.
- **v0.2, review 8** confirms all five dungeon decisions and adds the Copperdeep mining breach as a proposed review scenario.
- **v0.2, review 9** confirms the six ecosystem decisions and civic participation for intelligent residents, including Draconians. Full dragon residency remains open.
- **v0.2, review 10** confirms all eight defense decisions, including strategic command and player-designed modular castles.
- **v0.2, review 11** confirms the eight regional decisions, including hybrid simulation, appointed governors and independently optional warfare and empire building.
- **v0.2, review 12** confirms all seven alignment decisions, emphasizes relationships across generations and opens GV04.
- **v0.2, review 13** confirms four modes, five presets, independent modifiers, in-game changes, conditional achievements, shareable profiles and the live challenge preview.
- **v0.2, review 14** confirms disaster systems and independent controls for every disaster type. GV04.3 opens with financial recovery.
- **v0.2, review 15** confirms the nine recovery and continuity decisions, adds the Greywatch rediscovery example and opens GV05.
- **v0.2, review 16** confirms all eight new-game decisions, including selectable ruler succession and millennia of world history. GV05.2 opens with the founding expedition.
- **v0.2, review 17** confirms all nine founding decisions and highlights ancestry across centuries. GV05.3 opens with tutorial guidance.
- **v0.2, review 18** confirms all eight onboarding decisions and highlights the personal history of citizen advisors. GV05.4 is in discussion.
- **v0.2, review 19** confirms all eight first-hour decisions, completes the Game Vision review and opens World Structure with map scale and boundaries.
- **v0.2, review 20** confirms WS01, adds a continuous caravan journey and opens WS02. Map dimensions remain unvalidated.
- **v0.2, review 21** confirms procedural generation and sharing living worlds for new civilizations. WS03 opens with geography and water travel.
- **v0.2, review 22** confirms all twelve water decisions, including simplified dynamic water and persistent ship histories. WS04 opens with terrain tools.
- **v0.2, review 23** confirms all ten terrain decisions and follows excavated stone into Greywatch Castle. WS05 opens with biomes and ecological change.
- **v0.2, review 24** confirms WS05 and documents centuries of history for individual protected trees. WS06 opens with underground depth and navigation.
- **v0.2, review 25** confirms WS06, adds the Stonehold discovery and clarifies isolated founding and trade. WS07 opens with canopy planning.
- **v0.2, review 26** confirms WS07, adds the reclamation of an ancient elven city and reconciles elevated founding and vertical territory. WS08 opens with natural resources.
- **v0.2, review 27** confirms WS08, including configurable depletion and recovery from abandoned settlements and shipwrecks. WS09 opens with time progression.
- **v0.2, review 28** confirms WS09.1 and visual historical replays. WS09.2 opens with citizen aging and lifespans.
- **v0.2, review 29** confirms WS09.2, including hybrid compatibility and personal historical memory. WS09.3 opens with seasonal cycles.
- **v0.2, review 30** confirms WS09.3, including hybrid agriculture and custom annual commemorations. WS09.4 opens with weather and forecasting.
- **v0.2, review 31** confirms WS09.4 and recurring celestial portals, closes WS09 and opens WS10.
- **v0.2, review 32** confirms WS10.1 and animated political history across millennia. WS10.2 opens with private property and parcels.
- **v0.2, review 33** confirms WS10.2 and permanent property histories, including simultaneous occupants and changes in parcel boundaries. WS10.3 opens with vertical rights.
- **v0.2, review 34** confirms WS10.3 and documents the Three Kingdoms Grand Lift. WS10.4 opens with international transit.
- **v0.2, review 35** confirms all thirteen border decisions and permanent treaty histories, closes WS10 and opens WS11.
- **v0.2, review 36** confirms WS11, including hybrid transmission and historical map comparison. WS12 opens with the depth of generated history.
- **v0.2, review 37** confirms WS12.1, including watching generation and founding from historical checkpoints. WS12.2 opens with ancient civilizations and dynasties.
- **v0.2, review 38** confirms WS12.2 and adds the Ironcrest descent investigation. WS12.3 opens with legendary artifacts and lost knowledge.
- **v0.2, review 39** confirms WS12.3 and traces the Lantern of First Light across 3,000 years. WS12.4 opens with archive navigation and replay access.
- **v0.2, review 40** confirms WS12.4, prioritizes illustrated histories and retrospective time-lapse videos, closes WS12 and opens WS13.
