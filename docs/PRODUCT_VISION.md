# Artisan Journey — Product Vision

> A personal journal of crafting progression, trade, and adventures in World of Warcraft Forever.

| | |
| --- | --- |
| Product | Artisan Journey |
| Repository | [nick-sidorin/artisan-journey](https://github.com/nick-sidorin/artisan-journey) |
| Platform | World of Warcraft Forever |
| Addon directory | `ArtisanJourney` |
| Slash command | `/aj` |
| Document version | 1.0 |
| Date | December 15, 2026 |
| Status | Initial product vision; development had not started when this vision was recorded |

This document captures the decisions and ideas from the initial product discussion. It serves as a permanent reference for subsequent discussions, interface design, and development. It is not a technical specification of an already working addon. Proposed data providers, API functions, recipe sources, and trade tracking mechanisms must be validated in the actual Forever client. Open questions must not be treated as resolved.

All project documentation and repository content are maintained in English. This convention is independent of the language used in product discussions or in the in-game interface.

## 1. Idea and Mission

Artisan Journey is a personal in-game companion that turns profession progression and recipe collecting into a meaningful journey through Azeroth.

The player can see what their character has already learned, what knowledge is still available, which recipes they want to acquire first, and where to go to obtain them. They can track their professional achievements, analyze earnings, plan their next adventures, and exchange current game data with ChatGPT.

It is not merely a recipe encyclopedia, a speed-leveling calculator, or a tool for maximizing profit at any cost.

**Names in Red tells the story of a character's battles. Artisan Journey tells the story of their development and plans.**

The long-term vision is a personal journal of Azeroth: professions are the first domain, but the journal may eventually cover desired equipment, reputations, journeys, unfinished business, and any personal in-game goals.

## 2. Why the Product Exists

The original scenario centers on Velena Sindoriel, a night elf hunter learning Enchanting and Engineering. The player prefers slow, immersive gameplay, independent exploration, and character development rather than racing to the maximum level.

As Enchanting progressed, a separate goal emerged: collecting rare formulas, enchanting equipment for the player and their brother, and offering services to other players.

One illustrative episode was acquiring the +15 Agility enchant for two-handed weapons. It took roughly four hours of farming in Dustwallow Marsh, switching layers, and fighting Horde players over spawn locations. It almost made the player lose interest in the game. The following day, players independently found the enchanter through an external service, contacted them, and started recommending their services to others. Selling enchantments restored interest in the profession.

Trade also revealed new demand signals: customers asked for +25 Agility on two-handed weapons, +9 Defense on bracers, and enhancements for other equipment slots. It became clear that profession progression could be planned around personal needs and actual customer demand without turning it into endless farming.

Initially, the list of interesting formulas was organized in Excel (42 recipes, statuses, sources, and a route). That format did not work out: Excel was not installed, edits in the ChatGPT viewer were not saved, and manual synchronization was inconvenient. A list maintained in chat is also easy to lose as topics change and the conversation context runs out.

Existing addons partially address these needs but do not provide the desired user experience:

- Enchanting Ledger is useful as a sales ledger and recipe source catalog. While using it, the player did not find a convenient way to pin desired formulas and arrange them in a personal, ordered list of goals.
- Forever Enchanting and Recipe Collector were considered as alternatives with favorites, recipe tracking, and other features. The player disliked their interfaces because they were difficult to understand, inconvenient, and visually cluttered.
- The need is not for yet another list of every unknown recipe, but for a personal roadmap reflecting the player's own choices.

The main conclusion: progress should be stored in-game and updated automatically, while goals should be manageable, understandable, and visually pleasing.

## 3. Target Audience and Positioning

The first and primary user is the project owner. The addon is being created for their own convenience and enjoyment of the game. A public repository does not imply a commitment to releasing the addon to a broad audience.

The initial persona is Velena Sindoriel, a hunter with Enchanting and Engineering. Other members of the Sindoriel family may be supported later, including Eloria, who focuses on trading, along with their individual professions and goals.

The initial stage does not require addressing requests from the wider community, optimizing download numbers, publishing on CurseForge, supporting every version of WoW, or building a universal settings system.

Product decisions belong to the project owner. ChatGPT helps shape the vision, scenarios, design, and data analysis; Codex handles engineering implementation and technical research. The owner validates the results in the actual game and makes product decisions. Product documents are maintained separately from engineering implementation tasks.

## 4. Product Principles

1. **Personal first.** Build for the owner's convenience rather than hypothetical thousands of users.
2. **A game, not a job.** Goals help the player choose adventures; they must not impose mandatory daily tasks or require farming a recipe at any cost.
3. **Visual clarity.** Simplicity, atmosphere, careful composition, and a clear hierarchy matter more than the number of features on screen.
4. **Automate facts, let the player choose intentions.** The game determines learned recipes and actual transactions; the player chooses goals, their order, and their reasons.
5. **Reliability.** Do not present unknown or outdated information as confirmed. Do not mix Classic, Retail, and Forever data without labeling its origin.
6. **Local storage.** Everyday use must not depend on Excel, websites, ChatGPT, or a continuous connection to an external API.
7. **Portability.** Versioned JSON exchange enables communication with ChatGPT and transfer of personal plans without manual re-entry.
8. **Extensibility without premature complexity.** Start with Enchanting, but do not restrict the architecture to one profession or goal type.
9. **No gameplay automation.** Do not automate purchases, trading, movement, or farming. Do not turn recommendations into compulsory routes.

## 5. Main Navigation

The proposed interface is a standalone window in the Warcraft aesthetic, similar to Names in Red, rather than a cluttered settings panel or a mandatory modification of the default profession window.

| Section | Purpose | Horizon |
| --- | --- | --- |
| Recipes | Catalog of learned and unlearned recipes | Initial release |
| My Goals | Personal ordered list of desired recipes | Initial release |
| Trade | Transaction history, customers, and earnings statistics | Initial release, after the core roadmap |
| Journal | Custom goals, notes, and adventure plans | Future releases |

The Russian in-game interface should be complete and easy to understand. Recipe names should preferably come from the game client's locale, with the option of retaining an English name or a reference link for looking up sources. The product name is Artisan Journey, without an apostrophe. The exact visual appearance and final UI labels will be refined during design.

## 6. Recipes — Profession Catalog

### 6.1. Primary Scenario

The player opens the window, selects a profession, and sees its complete recipe catalog, including recipes they have not learned. They find a desired recipe, review its requirements and acquisition source, and add it to their personal goals in one clear action.

The catalog should be useful even before a goal list has been created. It is a reference that answers the questions: "What exists?", "What do I already know?", and "Where can I obtain what is missing?"

### 6.2. Recipe Record Contents

- Stable spell/recipe and profession identifiers; a separate formula item ID when known.
- Localized name, icon, category, equipment slot, or type of crafted item.
- Bonuses and effects, including different ranks where applicable.
- Required skill, specialization, character level, and other prerequisites when known.
- Required reagents and quantities.
- Learned status for the current character.
- One or more acquisition sources: trainer, vendor, reputation, quest, mob/boss drop, auction house, or other applicable methods.
- Zone, NPC, coordinates, reputation, formula cost, drop chance, and binding type, only when reliably known.
- Availability in the current Forever version; unavailable or unverified recipes must be clearly distinguishable.
- Reference link, data provenance, version or retrieval date, and reliability.

Names must not be used as keys: localization, text changes, and identical names must not create duplicates or break personal goals.

### 6.3. Navigation and Filters

Provide search by name and effect, filters by profession, learned status, category/slot, source type, and, where data permits, location and requirements. For Enchanting, it is important to clearly distinguish one-handed and two-handed weapons, bracers, gloves, chest, boots, cloak, and necklaces. The player should not have to guess why a desired formula is hidden by a filter.

Core states: learned, unlearned, and status not yet known. Additional states include current availability, insufficient skill, and missing source information. These states are independent: for example, an unknown source does not mean an unknown learned status.

The catalog needs a visible indicator showing that a recipe has already been added to personal goals, along with the ability to remove it. Favorites for learned recipes may be useful, but they are not a replacement for the goal list; whether separate favorites are necessary remains open.

### 6.4. Synchronization

Retrieve skill and learned recipe information from the client, update it automatically when a profession is opened and when a new recipe is learned, and provide a manual rescan. Before the first reliable scan, show an unknown state rather than a false zero-progress state. Do not disrupt the selected filters of the default interface.

## 7. My Goals — The Heart of the Product

### 7.1. Requirements

- Add any interesting unlearned recipe from the catalog to a personal list.
- Remove a goal without changing the recipe's learned status.
- Manually reorder goals, preferably by dragging and dropping; up/down buttons are a possible fallback.
- Preserve the player's chosen order independently of difficulty, alphabetical order, rarity, or objective value.
- Optionally record a reason for the goal: personal use, for the player's brother, for sale, customer demand, or another personal note.
- See the source, location, skill, reputation, and other requirements directly in the list or in its details.
- Automatically move a goal to completed when learning the recipe is confirmed, retaining its history.
- Show active, completed, and all goals; display understandable progress (for example, 2 of 7).
- Preserve the list, order, and notes between game sessions independently of catalog updates.
- Group goals by location or show related goals in the same zone without disrupting the manual order of the main list.

The "learned" checkbox in the conceptual mockup was interactive for demonstration purposes. In the actual game, the API remains the source of truth for learned status; a manual checkmark must not override that fact. For future custom goals, on the other hand, manual completion is necessary.

### 7.2. Journeys and the Map

The player can select several goals in the same zone and combine them with quests, reputation progression, and regular world exploration. A future feature could place a waypoint on the in-game map using reliable source coordinates.

Do not rely on the `/mappin` chat command: it did not work in the user's actual client. Names in Red already has a working scenario for placing a waypoint at the location of a skirmish; its technical approach can be investigated in the owner's repository and reused if applicable. Exact map API capabilities require verification. Do not display falsely precise coordinates when only the zone is known.

### 7.3. Demand Signals

A separate potential feature is the ability to manually record a customer request for an enchant the player does not yet know, for example by clicking a "Requested" control on the recipe. Store a request counter and use it as an input to prioritization. The player always decides whether to reorder their goals. A request is not a completed transaction and must not increase revenue.

Automatic parsing of trade chat is not part of the initial mandatory scope. A manual indication is sufficient at first.

### 7.4. Example Initial Enchanting Roadmap

This is an illustration of a personal list, not hardcoded data, current progress, or a verified source catalog. The effect values, skill requirements, and source locations come from previous discussions and need to be checked against the current client/catalog.

| Goal | Indicative source | Motivation |
| --- | --- | --- |
| +25 Agility on two-handed weapons | Timbermaw Hold, Felwood | Actual customer demand; personal equipment |
| +9 Defense on bracers | Trade faction, Redridge Mountains | Actual customer request; tanks |
| +16 Healing Power on bracers | Gelkis, Desolace | Inexpensive reagents; services for healers |
| +7 Agility on bracers | Deadwood furbolgs | For the player and their brother; combine with reputation progression |
| +10 Agility on gloves | Azshara or the auction house | Personal use and sales |
| +15 Strength on two-handed weapons | Naga, Feralas | Expand the service offering |
| +15 Agility on two-handed weapons | Firemane Scouts, Dustwallow Marsh | Already acquired in the gameplay episode described above |

Additional goals discussed earlier: +5/+9 Agility on bracers, +3/+5 Agility on cloak, +15 Agility on one-handed weapons, +5 Agility on necklaces, +8% movement speed on boots, Revelation, Fiery Weapon, Crusader, +7 Defense on bracers, chest attribute bonuses, high-level glove enchants, mounted movement speed bonuses, and formulas for spellcasters and healers, including new trade faction recipes. Not every formula may be available in the current phase; they should not be automatically added to personal goals.

## 8. Trade — A Personal Earnings Ledger

### 8.1. Value

The player liked Enchanting Ledger's ability to track whom they enchanted items for and how much they were paid. Artisan Journey should have its own section for this purpose, with a convenient interface and room to develop it alongside personal goals.

### 8.2. Transaction History

After a successful enchantment trade, automatically record:

- Date and time, enchanting character, and customer (name, surname/realm if available).
- Recipe ID, enchant name, item, and equipment slot, if the API allows these to be determined.
- Gold received as integer copper units; separately record outgoing money when applicable and uncertainty in mixed transactions.
- An indication of free enchantments and, when known, reagent ownership (the player's or the customer's).
- A stable record/transaction identifier, status, and a way to correct an erroneous record manually.

Count only successfully completed transactions; do not record cancellations or duplicate entries on repeated events. An ordinary exchange of money or items without an enchantment must not become an order. Enchanting one's own item is not a sale either. For an ambiguous transaction, do not attribute the entire amount to a particular formula without confirmation.

### 8.3. Statistics and Presentation

- Total revenue, order count, and unique customer count.
- Revenue over different periods and a daily chart (for example, for the past week).
- Popular recipes: number of orders, total revenue, average, minimum, and maximum payment.
- Recent transactions and detailed history with filters by period, customer, and recipe.
- Repeat customers as a possible extension of the statistics.
- Separate presentation of free services; how they are included in averages must be understandable.

The interface mockup discussed earlier featured a top row of three indicators ("Revenue", "Orders", "Customers"), followed by a compact income chart, a list of popular enchants with bars and total/average payment, and a recent transactions table. All demonstration figures in the mockups (128 gold, 24 orders, etc.) were illustrative and are not user data.

### 8.4. Revenue and Profit Are Different Things

The first implementation counts the actual money received. If a customer pays 10 gold and the enchanter uses their own reagents worth 1.2 gold, revenue is 10 and profit before other expenses is 8.8. If reagent cost is unknown, profit is unknown rather than equal to revenue.

Future improvements may include manual material costs, reagent ownership, cost and net profit calculations, and possibly integration with Auctionator or other price sources. Market price is not the same as the historical purchase price. Do not promise accurate automatic cost accounting before research. Auction house fees do not apply to ordinary direct trades, and any actual additional expenses must be accounted for separately.

### 8.5. Technical Tracking Hypothesis

Investigate `TRADE_SHOW`, `TRADE_ACCEPT_UPDATE`, `TRADE_CLOSED`, `TRADE_SKILL_CRAFT_BEGIN`, and other trade/successful enchantment events, along with `GetTargetTradeMoney()`, `GetTradeTargetItemInfo(7)`, and available equivalents in Forever.

The proposed approach is to create a temporary trade session, collect the customer, amount, item, and recipe, confirm that the enchantment and transfer were successful, and then create a single record. Closing the trade window or acceptance by both parties alone does not establish success. Exact signatures, event order, and the mechanism for distinguishing a cancellation from success require live validation.

Enchanting Ledger is a functional reference, not a source of ready-made code to copy. Its license was described as All Rights Reserved in the previous discussion; verify the license again before any use. Implement the mechanism independently, without borrowing closed-source code or graphical assets.

## 9. Exchange with ChatGPT

### 9.1. Export

A clear "Export" button opens a field containing copyable JSON. The player selects the desired scope: current profession progress, goals, trade statistics, or diagnostic data. Export must work without Excel or an external application. Within WoW, the player may need to select the text and copy it using a standard keyboard shortcut.

Information needed for useful analysis:

- Schema, addon, game build, and catalog versions, and snapshot date.
- Character, level, professions, and current and maximum skill.
- Learned recipe IDs, scan status, and unknown statuses when necessary.
- Goals, their order, notes, statuses, and completed goals.
- Optionally, trade history, aggregate statistics, and demand signals.

Customer names may be excluded from exports by default or replaced by anonymous identifiers; the exact privacy controls are a design proposal. Do not include actual user exports in the public GitHub repository without a separate decision.

Example structure (demonstration data, not an actual export):

```json
{
  "schemaVersion": 1,
  "character": "Velena Sindoriel",
  "level": 46,
  "professions": {
    "enchanting": {
      "skill": 250,
      "maxSkill": 300,
      "learnedRecipeIDs": [],
      "goals": []
    }
  },
  "tradeHistory": []
}
```

The format will be refined during implementation. An empty array before scanning must not be interpreted as a confirmed absence of learned recipes.

### 9.2. Analysis Scenarios

The player sends JSON to ChatGPT and receives recommendations: which interesting formulas remain unlearned, which are available at the current skill level, which goals can be combined in one journey, what is useful for the character and the player's brother, which enchants are in demand, how much has been earned, and what is worth learning next. The data snapshot must make it possible to continue the discussion in another chat without manually reconstructing the list.

Recommendations should take the player's gameplay style into account, not just price and the meta. Recipes with actual customer requests can be distinguished from hypotheses about demand.

### 9.3. Import

The reverse scenario: ChatGPT prepares an updated goal list in JSON, the player pastes it into the addon, and the in-game roadmap is updated. This is a key distinction from one-way export.

Technical requirements: validate the schema, types, and identifiers; show a clear preview of changes; never execute pasted Lua/code; do not reset existing goals, notes, history, or learned facts without an explicit user choice. Unknown IDs or incompatible versions must cause an understandable error or be safely skipped with an explanation. The proposed default mode is merging rather than uncontrolled replacement.

The standard in-game Lua API does not provide direct HTTP access to ChatGPT. The first release uses manual text exchange; an external bridge, server, or application is not a requirement.

## 10. Data Sources and Technical Direction

### 10.1. Separate Three Tasks

| Data | Preferred source |
| --- | --- |
| What the current character knows | Game API, profession scanning |
| What exists at all | Catalog of stable recipe IDs from API/client data/a provider |
| Where and how to obtain it | Game database sources, confirmed information, and supplements |

Client data does not necessarily contain every server-side loot table, vendor inventory, or the actual availability of formulas in a particular phase. A complete spell catalog is not the same as a complete catalog of obtainable recipes. Distinguish client-derived data from externally obtained acquisition information.

### 10.2. Game API

The initial discussion considered the `C_TradeSkillUI` namespace and the following functions:

| Candidate | Purpose |
| --- | --- |
| `C_TradeSkillUI.GetAllRecipeIDs()` | Enumerate recipes |
| `C_TradeSkillUI.GetRecipeInfo()` | Name, category, learned status |
| `C_TradeSkillUI.GetRecipeSchematic()` | Reagents and recipe structure |
| `C_TradeSkillUI.GetRecipeLink()` | Recipe link |
| `C_TradeSkillUI.GetRecipeSourceText()` | Acquisition source text |
| `NEW_RECIPE_LEARNED` | Update signal after learning |

The availability and behavior of these functions in Forever have not been established in the actual game client. In particular, enumeration, recipe link, and source text functions may have been absent from a published API list for one build. Even if the API returns many unlearned recipes, the source text may be empty or unreliable. Do not port a Retail implementation without validation. Investigate alternative default APIs and FrameXML as well.

### 10.3. Candidate Catalog Providers

The links below are retained from the initial discussion as research directions, not confirmed dependencies. Their existence, availability, Forever coverage, licensing terms, endpoints, and data formats must be validated before integration.

**A. [LibProfessionDB](https://www.curseforge.com/wow/addons/libprofessiondb)** — the preferred candidate for technical research in the first version. The discussion mentioned approximately 2,518 recipes, 12 professions, an update dated December 13, 2026, an MIT license, and support for sources and localization. These claims are not verified in this document. If the catalog is suitable and the terms permit redistribution, use it as an embedded dependency behind our own interface, with attribution. Do not assume every Vanilla record is automatically correct for Forever.

**B. [ForeverDB](https://foreverdb.net/developers)** — a candidate external structured data source. A possible REST endpoint, `https://foreverdb.net/api/v1/professions/enchanting`, was previously discussed. Its operation and terms of use must be confirmed. If a suitable API exists, an out-of-game generator can retrieve JSON and convert it into Lua tables. The in-game addon must not directly access REST.

**C. [Wago Tools](https://wago.tools/)** and client DB2 tables — an option for an independent catalog generator. [ExcEssIv3/profit](https://github.com/ExcEssIv3/profit) was mentioned as a possible example involving automated JSON/Lua generation. Investigate the actual code, availability of the required build, and license. This approach offers independence from third-party interfaces and the ability to regenerate data after patches, but does not by itself solve the problem of server-side acquisition sources.

Other reference sites used in previous discussions include Wowhead Forever, WoW-Professions, Method, and specialized Forever databases. They are potential resources for verifying individual records, not authorization for bulk copying or circumventing source restrictions.

Initial decision: investigate the ready-made library first while determining what the client API can reliably provide. If the existing provider is unsuitable, choose an alternative. Do not manually compile the entire catalog from scratch if a lawful, reproducible source can be used.

### 10.4. Architectural Principle

```mermaid
flowchart TD
    A["Game API: character and learned status"] --> D["Artisan Journey's own data model"]
    B["Catalog provider: recipes and sources"] --> D
    C["SavedVariables: goals and history"] --> D
    D --> E["Recipes"]
    D --> F["My Goals"]
    D --> G["Trade"]
    D --> H["JSON: export and import"]
```

Separate the catalog provider from the character scanner, user state, and UI. Being able to replace the library or generator without rewriting the interface is a required architectural property. Track the provenance and reliability of individual fields; in case of conflicting sources, prioritize confirmed data from the current build without deleting personal goals.

An unknown field remains unknown. Do not generate fictional recipes or successful scan results. The catalog must accommodate new game builds; updating the database version must not reset personal data.

### 10.5. Storage

Use SavedVariables with schema versioning and safe migrations. Keep the recipe catalog separate from personal progress. Store professions, goals, notes, and trade records separately for each character, taking realms and full names with surnames into account. Prefer durable identifiers where available. An aggregated view of the character family may be useful in the future, but learned recipe sets must not be mixed.

Verify persistence on logout, UI reload, character switching, and addon updates. In WoW's standard model, writing SavedVariables to disk depends on a normal logout or reload; do not promise persistence after a client crash.

## 11. Design and User Experience

The reference is the owner's own addons, especially Names in Red: a standalone window, a Warcraft-inspired atmosphere, carefully designed cards, readable typography, the minimum necessary number of elements, and clear navigation.

Early mockups used dark natural tones, muted gold, olive/green accents, and a book or journal as the visual motif. This is a design direction rather than a fixed palette or a requirement for specific textures.

For My Goals, use a compact list/cards with the name, skill, zone, source, personal reason, and a clear means of changing the order. Completed goals should have a subdued visual state while retaining history. Trade should provide an overview, chart, popular enchants, and recent transactions. The catalog must remain legible even with many recipes.

Do not display technical clutter in the normal interface: raw IDs, debug messages, or internal provider statuses. Diagnostics belong in a separate development mode. Provide clear empty states, loading states, unknown sources, and scan errors.

Exact window dimensions, grid, styling, icons, and visual states will be approved later through separate mockups. Do not delegate final design to the engineer without product approval.

## 12. Long-Term Development: Game Journal

In the future, Artisan Journey may become a single place for personal plans that are not limited to professions.

Possible goal types:

- Obtain a desired piece of equipment from a particular mob or boss.
- Earn reputation with a faction.
- Visit a zone, complete a quest chain, or explore a location.
- Complete a custom task, save a note, or create a shopping list.
- Record a personal character plan, complete it manually, and retain it in history.

Prefer extending the common goal model with different entity types and completion mechanisms. However, there is no need to build a complex universal task engine immediately. First prove the value with recipes.

## 13. Release Roadmap

The sequence below is a proposed roadmap, not a mandatory schedule. Version numbers may be revised after the prototype.

| Version | Outcome |
| --- | --- |
| 0.1.0 | API research, catalog source selection, profession scanning, diagnostics, and diagnostic JSON |
| 0.2.0 | Full recipe catalog with a custom UI |
| 0.3.0 | Personal goals, manual ordering, automatic completion, and history |
| 0.4.0 | User-facing JSON export/import and convenient exchange with ChatGPT |
| 0.5.0 | Verified transaction tracking, history, and trade statistics |
| 0.6.0 | Interface polish, localization, and expansion to other professions |
| 1.0.0 | A cohesive personal crafting companion validated in the actual game |
| Later | General game journal, custom goals, demand signals, map, and expanded profit tracking as prioritized |

Allow for other professions, maps, and custom goals in the architecture, but full implementation of those features must not block the first releases. The exact order of additional capabilities will be determined after using the core product.

## 14. First Engineering Iteration (0.1.0)

The first separate prompt for Codex focuses on a technical prototype rather than the final interface. The recorded task is to:

1. Investigate the current API and default profession interface in Forever, and find reliable enumeration of known/unknown recipes, update events, and data retrieval mechanisms.
2. Validate LibProfessionDB and alternatives, their coverage, licenses, localization, and architecture. Choose a reproducible catalog source.
3. Implement a normalized data model with durable identifiers, separate learned/availability statuses, known sources, and reliability information.
4. Implement versioned SavedVariables and separate character data.
5. Create a minimal diagnostic window opened with `/aj`: detected professions; number of catalog entries; number of learned, unlearned, and unknown recipes; list of Enchanting recipes; rescan; and JSON diagnostic export.
6. Preserve extensibility to other professions, avoid unnecessary changes to default filters, and never simulate successful operation with fictional data.
7. Report the research findings, chosen solution, implemented functionality, and specific scenarios for the owner to test in the actual client.

Do not implement final visuals, the full roadmap, trade statistics, the game journal, or third-party integrations in this iteration. Do not present static code verification as in-game testing.

## 15. Success Criteria and Validation

### 15.1. Technical Prototype

- Velena's actual professions and current skill are detected.
- Several known recipes (for example, +7 Agility on gloves and +15 Agility on two-handed weapons, if still learned) are mapped to the correct IDs.
- Unlearned recipes appear in the catalog, but unverified statuses do not become false negatives.
- A manual rescan, opening a profession, and learning a new recipe produce correct updates.
- Diagnostic JSON can be copied and read outside the game.
- Reloading the interface and switching characters do not mix data or destroy progress.
- Missing source information or an incomplete catalog does not result in fictional data.

### 15.2. User-Facing MVP

- Without an external website, the player can find a learned or unlearned recipe, understand its status, and see available source information.
- Adding a personal goal takes one clear action; ordering can be changed and is preserved.
- A confirmed learned recipe automatically completes its associated goal, and history remains available.
- Export and reverse import allow planning to continue in a new chat without Excel or manual status updates.
- The interface is not cluttered, does not require reading technical documentation, and is enjoyable for the owner to use regularly.

### 15.3. Trade

Test successful paid and free enchantments, cancellation, closure without confirmation, ordinary exchanges of money/items, repeated events, multiple trades with the same customer, an unknown recipe, and different payment/reagent arrangements. Amounts and order counts must agree with observed transactions; ambiguous cases must be explicitly marked or excluded. Correcting a record must not create duplicates.

The primary product success criterion is that the owner prefers Artisan Journey over scattered spreadsheets and inconvenient interfaces. Download counts or public growth metrics are not goals.

## 16. Outside the Initial Scope

- Support for Retail, other Classic clients, or other servers without a separate decision.
- Public release and large-scale user support.
- Automated farming, trading, purchasing, messaging, or mandatory daily tasks.
- Automatic connection of in-game Lua to ChatGPT or an external server.
- A supposedly complete catalog without documented provenance and data limitations.
- Accurate automatic net profit calculations without data on actual material costs.
- Final design during the technical iteration.
- Every type of custom game goal in the first release.

## 17. Open Questions and Risks

| Question | What needs to be established |
| --- | --- |
| Complete catalog | Which data is actually available in the current Forever build; which external source is lawful, maintained, and complete |
| Formula sources | Whether reliable coordinates, requirements, current drop chances, and availability statuses exist; how to mark conflicts |
| Scanning | Which functions and events actually work and when data is ready; whether unlearned recipes can be enumerated without changing default filters |
| Trade | A reliable completion signal and matching recipe ID, item, customer, and money; ambiguous exchanges |
| Map | How the Names in Red approach works in the current client; avoid unsupported slash commands |
| JSON | Final schema, import modes, export size, privacy, and handling of unknown IDs |
| Design | Specific dimensions, mockups, palette, ordering method, and placement of additional details |
| Other professions | Which crafting API and source differences require separate adapters |
| Data freshness | Catalog updates after patches, ID migrations, and preservation of personal goals |

## 18. Final Vision

The player returns to Azeroth, opens Artisan Journey, sees their list of goals, and chooses what they feel like doing today. They might travel to Felwood for reputation and a formula, visit a trade faction, enchant their brother's equipment, sell a service to another player, or simply close the journal and continue exploring the world.

The addon remembers the facts of progression, while the player retains the freedom to choose their own path. That is its central value.
