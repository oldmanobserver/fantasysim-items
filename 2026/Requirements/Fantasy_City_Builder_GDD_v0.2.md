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

### 2.1 World scale and boundaries | Current discussion

**Confirmed constraints.** F02 establishes a large continuous map. CIV01 gives nearby settlements detailed simulation and distant powers simplified simulation. REC07 preserves geography and history across successor civilizations. The scope of the playable map is separate from how much land the player governs.

**Open choice.** Can players eventually travel to and establish settlements in every distant kingdom on the same map, or do some powers remain beyond the playable boundary? Exact dimensions and settlement capacity await performance testing.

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
| W08 | Excavation can connect previously isolated underground spaces under DUN04. | A breach creates a physical route for miners, adventurers and creatures. Sealing it changes access for all three. |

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
