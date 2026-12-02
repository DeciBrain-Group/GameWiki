# Civilization — Interface Specification

<div class="badge-row"><span class="badge badge-turnbased">Turn-based</span></div>

Engine: **civrealm**, through the Gymnasium environment `civrealm/FreecivLLM-v0` (registered in `civrealm/__init__.py:31-34`), which wraps a Freeciv-web server with civrealm's `LLMWrapper` on top of `FreecivBaseEnv` (`civrealm/envs/freeciv_llm_env.py:24-40`). The thin DSGBench wrapper is `CivEnv` (`games/civ/civ_env.py:3-32`). Freeciv-web is an open-source, turn-based strategy game played against the computer or other players (`games/civ/readme.md:1-8`). Source: `DSGBench/games/civ/` and `DSGBench/agent_manager/`. For game mechanics see the [Civilization game page](../../environments/civ/civ.md).

## Evaluation scenes

All three scenes use the same agent setup — a single `MastabaAgent` driven by an `LLMModel`, with a Pinecone key and a `text-embedding-ada-002` embedding endpoint for manual retrieval — and differ only in the savegame that is loaded. The savegame is selected by `game_map` and injected through the Freeciv server debug command `debug.load_game`, together with a turn cap of 400 (`game_turn: 400`) set via `max_turns` (`games/civ/civ_env.py:18-20`). All three combinations are defined in `configs/eval_config_base/eval_civ_agent_vs_agent_scene1-3.yaml`:

| Scene | Savegame map (`game_map`) | Turn cap (`game_turn`) | Matches per model (`num_matches`) |
|-------|---------------------------|------------------------|-----------------------------------|
| 1 | `myagent_T1_WORLDSMALL` | 400 | 10 |
| 2 | `myagent_T1_FRANCE` | 400 | 10 |
| 3 | `myagent_T1_BRITISHAISLES` | 400 | 10 |

- **One nation under LLM control**: the agent plays the `myagent` nation; the evaluation loop only logs metrics for the player named `myagent` / `Myagent` (`agent_eval.py:958-959`).
- **Opponents**: the opposing nations and their difficulty are baked into the savegame files, which live inside the Freeciv server image and are not part of the repository — TODO: opponent count and difficulty cannot be verified from code.
- **Fixed seed**: every match starts with `self.env.reset(10)`, so all matches of a scene replay the same savegame (`agent_eval.py:930`).
- The per-scene YAML also pins the default model config (`agent_model_config: deepseek-v25.yaml`) and the retrieval settings (`pinecone_key`, `agent_embedding_model_name: text-embedding-ada-002`, `agent_embedding_api_url`) (`configs/eval_config_base/eval_civ_agent_vs_agent_scene1.yaml:12-20`).

## Decision cadence

Civilization is turn-based, but the environment advances **one action at a time**: every `env.step(action)` executes exactly one `(ctrl_type, actor_id, action_name)` triple through `turn_manager.perform_action` (`civrealm/freeciv/turn_manager.py:165-169`), and the evaluation loop calls `agent.act(observations, info)` once per step (`agent_eval.py:933-938`). The agent batches its LLM work per game turn:

1. **Turn detection.** `act()` compares `info['turn']` with the stored turn; when it changes, the turn is marked new and the conflict-resolution depth counter is reset (`language_agent.py:89-95, 160-165`).
2. **One advisor call per turn.** At the start of each new turn, `generate_general_advise()` builds a global text summary of the situation (unit counts by type, own/enemy/other city counts, and a hand-written war-state verdict), sends it to a dedicated advisor worker, and stores the returned suggestion string in `self.general_advise` (`mastaba_agent.py:153-175`; summary construction at `mastaba_agent.py:60-120`). This is one LLM dialogue of its own, separate from the per-entity dialogues.
3. **One decision per entity, in parallel.** `make_decisions()` spawns **one thread per controllable unit and city** listed in `info['llm_info']`; each thread runs `make_single_decision`, which fills the per-entity prompt and calls that entity's own persistent worker (`mastaba_agent.py:177-199`, `baselang_agent.py:68-91`). Each worker keeps its own long-lived dialogue across turns. Cities are limited to one decision per turn: a city that already acted this turn is skipped (`mastaba_agent.py:185-191`); units may act several times per turn.
4. **Action queue and conflict re-planning.** Chosen actions are pushed into a queue; `act()` pops one action per environment step and validates it against the *current* `available_actions` of that entity (`language_agent.py:151-158, 172-180`). Invalid actions are collected into a conflict list, and when the queue runs dry the agent re-runs the whole decision pass for the conflicting situation, up to `max_deconflict_depth = 3` times per turn (`language_agent.py:50, 166-181`; `mastaba_agent.py:210-216`). After that, `act()` returns `None`.
5. **Two commands per decision, up to 10 attempts.** Every entity decision is a small command loop: the model may first issue `manualAndHistorySearch` (manual + history lookup, which consumes an attempt and loops) and must eventually issue `finalDecision`. Each decision allows at most `max_try_times = 10` LLM generations; if all fail, a **random action from the entity's available list** is executed (`base_worker.py:114-166`).

Which entities appear at all is decided by civrealm's `LLMWrapper`: a unit is skipped when it is of one hard-coded type that is not idle, fortified, on sentry, or fortifying (`llm_wrapper.py:120-122`); a city is only offered when its production has stalled (`prod_process == 0`) or it finished building something last turn (`llm_wrapper.py:138-139`); and any actor whose valid-action list is empty (or contains only `keep_activity`) is dropped (`llm_wrapper.py:167-169`).

## Raw observation space

At every step, civrealm delivers a structured text/numeric dictionary (no pixels) plus an `info` dict. `CivEnv` passes both through unchanged (`games/civ/civ_env.py:23-25`); the agent consumes them in `baselang_agent.py:48-50` and `mastaba_agent.py:60-151`. The observation has four parts — units, cities, diplomacy, and the map — and `info` carries the per-actor language interface.

### 1. Units (`obs['unit']`)

One entry per visible unit, keyed by unit ID (`civrealm/freeciv/units/unit_state.py:44-86`):

| Field | Content |
|-------|---------|
| `owner` | Player number of the owner |
| `health`, `veteran` | Hit points and veteran level |
| `x`, `y` | Tile coordinates |
| `type_rule_name` | Unit type name (for example `Settlers`, `Explorer`, `Warriors`) |
| `type_attack_strength`, `type_defense_strength`, `type_firepower` | Combat statistics of the unit type |
| `type_build_cost`, `type_convert_time`, `type_converted_to`, `type_obsoleted_by` | Production and conversion data of the unit type |
| `type_hp`, `type_move_rate`, `type_vision_radius_sq`, `type_worker`, `type_can_transport` | More type data: maximum hit points, movement points, vision, whether it is a worker-type unit, transport capacity flag |
| `home_city`, `moves_left`, `upkeep_food`, `upkeep_shield`, `upkeep_gold` | Own units only; foreign units get `-1` for all five (`unit_state.py:74-86`) |

### 2. Cities (`obs['city']`)

One entry per known city, keyed by city ID (`civrealm/freeciv/city/city_state.py:49-57, 63-88`):

| Field group | Fields |
|-------------|--------|
| Common (all cities) | `name`, `id`, `owner`, `size`, `x`, `y` |
| Own cities only | `food_stock`, `granary_size`, `granary_turns`, `production_kind`, `production_value`, `city_radius_sq`, `buy_cost`, `shield_stock`, `disbanded_shields`, `caravan_shields`, `last_turns_shield_surplus`, `can_build_unit`, `improvements`, `turn_last_built`, `luxury`, `science`, `prod_food`, `surplus_food`, `prod_gold`, `surplus_gold`, `prod_shield`, `surplus_shield`, `prod_trade`, `surplus_trade`, `bulbs`, `city_waste`, `city_corruption`, `city_pollution`, `state`, `growth_in`, `turns_to_prod_complete`, `prod_process`, `ppl_angry`, `ppl_unhappy`, `ppl_content`, `ppl_happy` |
| Foreign cities | All own-city fields are set to `-1`, and the bit vectors `can_build_unit` / `improvements` are zeroed (`city_state.py:77-84`) |

The advisor heuristic exploits this: a city with `granary_size >= 0` is counted as own (foreign cities carry `-1`), and `obs['map']['status'][x, y] <= 1` filters out cities that are only remembered in fog (`mastaba_agent.py:86-98`).

### 3. Diplomacy (`obs['dipl']`)

One entry per player with three keys: `diplomatic_state` (an integer; `-1` when unknown, `1` = war per `DS_WAR`, full text list `["Armistice", "War", "Ceasefire", "Peace", …]` in `player_const.py:47-55`), `diplomacy_clause_map` (treaty clauses under negotiation), and `meeting_initializers` (`civrealm/freeciv/players/diplomacy_state_ctrl.py:41-57`). The agent reads only `diplomatic_state == 1` to count enemy units and cities (`mastaba_agent.py:83-97`). No diplomacy action is ever issued by this agent.

### 4. Map and fog of war (`obs['map']`)

Whole-map arrays (`civrealm/freeciv/map/map_state.py:36-44`):

| Key | Content |
|-----|---------|
| `status` | Fog of war per tile: `0` unexplored, `1` explored but fogged, `2` currently seen (`map_state.py:62, 120-134`; constants `TILE_KNOWN_UNSEEN = 1`, `TILE_KNOWN_SEEN = 2` in `map/tile.py:18-19`) |
| `terrain`, `extras` | Terrain type and map extras (resources, roads, rivers, …) per tile; only updated for seen or fogged tiles (`map_state.py:121-134`) |
| `output`, `tile_owner` | Tile yields and tile ownership |
| `unit`, `unit_owner` | Per-tile counts of units by type and the owner of the units on the tile |
| `city_owner` | Owner of the city on the tile, if any |

### 5. Per-actor language interface (`info['llm_info']`)

civrealm's `LLMWrapper` adds `info['llm_info']` on every reset and step (`llm_wrapper.py:91-104`). It is a dict of dicts: `llm_info[ctrl_type][actor_id]`, where `ctrl_type` is `unit` or `city` (the only two entries in `ctrl_types`, `llm_wrapper_settings.yaml:59`). Each actor entry (`get_actor_info`, `llm_wrapper.py:154-190`) contains:

| Key | Content |
|-----|---------|
| `name` | `"<UnitType> <id>"` for units, `"city <id>"` for cities (`llm_wrapper.py:160-165`) |
| `available_actions` | The entity's currently valid action names in readable string form; for cities the list is masked to the `produce` category (`llm_wrapper.py:167-176`; `llm_wrapper_settings.yaml:61-63`) |
| `observations['minimap']` | Zoomed-in view: 25 individual tiles in a 5×5 area around the actor, each a list of strings such as `'1 Grassland'`, `'2 Settlers'`, `'unit owners are: myself player_0'` (tile template `llm_wrapper_settings.yaml:16-42`; rendering `llm_wrapper.py:202-298`) |
| `observations['upper_map']` | Zoomed-out view: 9 blocks (`current_block` plus 8 neighbours) covering a 15×15 area, each block a summarized string list over its 5×5 tiles — count of unexplored tiles, terrain counts, extras counts, unit counts by type, unit owners with diplomatic state, and city owners (`llm_wrapper_settings.yaml:44-58`; rendering `llm_wrapper.py:202-298`) |
| `observations['producing']` | Cities only: the unit type or improvement currently in production (`llm_wrapper.py:184-200`) |

`info` additionally carries `turn` (the turn counter used for cadence), `my_player_id` (injected by the wrapper, `llm_wrapper.py:92, 104`), and the raw `available_actions` bitmask per controller that `is_action_valid` checks against (`language_agent.py:151-158`).

## Raw action space

The engine accepts one action per step as a triple `(ctrl_type, actor_id, action_name)`, where `action_name` is a snake-case key such as `goto_1` or `produce_Settlers`. civrealm exposes these keys to the LLM in a readable form produced by `make_action_list_readable`: the wrapper first maps movement keys through a fixed table (`goto_0` → `move_NorthWest` … `goto_7` → `move_SouthEast`, `llm_wrapper_settings.yaml:1-11`), then swaps underscores and spaces, so `build_city` becomes `build city` and `move_North` becomes `move North` (`civrealm/freeciv/utils/language_agent_utility.py:47-64`). On execution the readable name is converted back (`get_action_from_readable_name`, `llm_wrapper.py:96-99`) and dispatched as a single Freeciv order packet (`turn_manager.py:165-169`).

The complete unit directive vocabulary is defined by the `action_key` constants in `civrealm/freeciv/units/unit_actions.py` and the activity map `ACTIVITY_ACTION_MAP` (`fc_types.py:70-81`); shown here in readable form:

| Category | Directives (readable form) |
|----------|----------------------------|
| Movement | `move NorthWest`, `move North`, `move NorthEast`, `move West`, `move East`, `move SouthWest`, `move South`, `move SouthEast` (`unit_actions.py:1639-1645`) |
| Combat | `attack <dir>`, `conquer city <dir>`, `nuke`, `pillage` (`unit_actions.py:1927-1931, 1952-1956, 1885, 1057`) |
| City founding | `build city`, `join city` (`unit_actions.py:889, 951`) |
| Terrain work | `mine`, `irrigation`, `cultivate`, `plant`, `transform terrain`, `build road`, `build railroad`, `fortress`, `airbase`, `fallout` (`unit_actions.py:568-806, 1001-1029`; `fc_types.py:70-81`) |
| Standing orders | `fortify`, `sentry`, `wait`, `no orders`, `disband`, `action selection`, `keep activity`, `cancel order` (`unit_actions.py:393-539, 981`) |
| Automation | `autosettlers`, `explore` (`unit_actions.py:847, 860`) |
| Transport | `board`, `deboard`, `unit unload`, `embark <dir> <unit>`, `disembark <dir>`, `airlift`, `paradrop`, `upgrade` (`unit_actions.py:1232-1329, 876, 2009-2053, 1247`) |
| Trade and diplomacy units | `set homecity`, `trade route <dir>`, `marketplace <dir>`, `hut enter <dir>`, `embassy stay <dir>`, `investigate spend <dir>`, `spy steal tech`, `spy steal tech esc`, `sply steal tech targeted` (misspelled in the code), `spy steal tech targeted esc`, `spy sabotage city`, `spy sabotage city esc`, `spy incite city`, `spy incite city esc`, `spy bribe unit` (`unit_actions.py:1144-1561, 1706-1711, 1898-1902, 1982-1986`) |
| City production | `produce <unit type>` and `produce <improvement>` — one per buildable item, e.g. `produce Settlers` (`civrealm/freeciv/city/city_actions.py:370-378`) |

Two directives are stripped before prompting: the agent removes `keep activity` and `cancel order` from every entity's available list (`baselang_agent.py:75-79`). Cities see only the `produce` category because of the `ctrl_action_categories: {city: ['produce']}` mask (`llm_wrapper_settings.yaml:61-63`); the current production is added back manually as an option (`produce <current>`) so the city can explicitly keep building it (`mastaba_agent.py:132-133`).

## Wrapped observation space

What each LLM dialogue actually receives is pure text, assembled in two layers (`mastaba_agent.py:60-199`).

**Layer 1 — the advisor's global summary.** Once per turn, the advisor worker receives a hand-built global sketch (`get_advisor_input_prompt`, `mastaba_agent.py:60-120`): the number of own units broken down by type, the split into military and working units (a unit with `type_attack_strength == 0` counts as working), the count of visible enemy units, the number and total size of own cities, the number of visible enemy cities and neutral cities, and a war-state verdict computed by fixed rules (`mastaba_agent.py:101-109`):

| Condition | Verdict |
|-----------|---------|
| enemy units > own military units / 5 and enemy cities < enemy units | `We are under attack.` |
| enemy cities >= 3 and enemy units < own military units | `We are attacking other players.` |
| no enemy units and fewer than 4 enemy cities | `We are in peace.` |
| otherwise | `We are roughly safe.` |

The advisor answers with a free-text `suggestion`, which is stored as `self.general_advise` and injected into every entity prompt of that turn as `Message from advisor: …` (`mastaba_agent.py:164-175, 142, 150`).

**Layer 2 — the per-entity prompt.** Each unit or city gets one user message built from a template with four slots: the zoomed-out block statistics (`upper_map`), the zoomed-in 5×5 tiles (`minimap`), the available actions, and the advisor message (`get_obs_input_prompt`, `mastaba_agent.py:122-151`). The templates, verbatim (`civ_prompts/unit_obs_action.txt` and `civ_prompts/city_obs_action.txt`):

??? example "Per-entity templates (verbatim)"
    ```text
    # unit_obs_action.txt
    You are controlling <% ctrl_type %>: <% actor_name %>.
    The zoomed-out observation is <% zoom_out_obs %>.
    The zoomed-in observation is <% zoom_in_obs %>.
    The available actions are <% available_actions %>.
    You should choose one of these actions according to the above observations.
    Message from advisor: <% general_advise %>

    # city_obs_action.txt
    You are controlling <% ctrl_type %>: <% actor_name %>.
    The zoomed-out observation is <% zoom_out_obs %>.
    The zoomed-in observation is <% zoom_in_obs %>.
    This city is producing <% producing %>.
    The available actions are <% available_actions %>.
    You should choose one of these actions according to the above observations.
    Message from advisor: <% general_advise %>
    ```

Two code-level quirks are visible here. The city call passes the keyword `producint` (a typo) instead of `producing` (`mastaba_agent.py:140`), so the producing slot always renders empty — the handler replaces missing slots with an empty string (`base_prompt_handler.py:117-125`). And although a scenario message is read from `info['llm_info'].get("message", "")` (`mastaba_agent.py:126-128`), neither template has a slot for it, so it never reaches the prompt; the wrapper does not populate a `message` key in this pipeline anyway (`llm_wrapper.py:107-152`).

**Per-entity memory.** Each entity owns a persistent worker with a running `dialogue` list (`base_worker.py:31-34`). The instruction and task prompts are the first two user messages of that dialogue (`mastaba_worker.py:59-75`); every turn's observation prompt and every assistant reply are appended. When the dialogue exceeds the model's token limit from `TOKEN_LIMIT_TABLE` (`civ_autogpt/utils/const.py:1`), the oldest messages are dropped and replaced by a running summary produced by a `ConversationSummaryBufferMemory` with `max_token_limit = 500` (`base_worker.py:214-232`; `mastaba_worker.py:46-47`). This memory lives for the whole match but is not carried across matches.

## Prompt structure

Templates are plain `.txt` files under `agent_manager/prompts/civ_prompt_collections/`, loaded by `BasePromptHandler` (`prompt_handlers/base_prompt_handler.py:26-175`): each folder declares its parents in `__settings__.conf` (for example `parents: civ_prompts, base_prompts`), parent templates are loaded first and child templates override them, and `<% name %>` slots are filled at call time. The unit type selects the folder: the first word of the actor name (for example `Settlers` from `Settlers 103`) is looked up in `PROMPT_SOLUTIONS_DICT` — `Settlers` → `test_prompts_01_settlers`, `Explorer` → `test_prompts_02_explorers`, `Workers` → `test_prompts_03_workers`, everything else falls back to `civ_prompts` (`config.py:3-13, 16-31`; `mastaba_agent.py:48-54`). The per-type folders override only `hierarchical_instruction_prompt.txt` — same rules and JSON contract, different worked examples. There is no system role: instruction and task prompts are added as the first two **user** messages of each worker dialogue (`gpt_worker.py:64-70`; `mastaba_worker.py:59-75`).

**Controller instruction prompt** (`civ_prompts/hierarchical_instruction_prompt.txt`), verbatim up to the examples, which are abbreviated:

??? example "Controller instruction prompt (verbatim, examples abbreviated)"
    ```text
    You are a professional player of the game FreeCiv.
    Choose best action from the list.

    ## Rules
    - You can see the following information: actor name, zoomed out observation, zoomed in observation, and available actions. Suggestion from advisor, and message from the game scenario.
    - You should reason and plan based on the given information, and should respond by **strictly following the JSON format below**:
    - The action chosen should be **one of the available actions provided**.

    {
        "thoughts": {
            "thought": "<your current thought>",
            "review": "<important information to be repeated before decision>",
            "reasoning": "<self reflect on why you made this decision>",
            "plan": "- short bulleted\n- list that conveys\n- long-term plan"
        },
        "command": {"name": "<command name>", "input": {"action": "<action following the thoughts>"}},
    }

    Here are available **command_name**:
      manualAndHistorySearch:
        use: search the Freeciv official manual and your important history interaction message for relevent information. Use sparsingly.
        input: "look_up": "<search terms>"
        output: list of search results
      finalDecision:
        use: make a decision for the user to perform an action in the game.
        input: "action": "<final decision>"
        output: nothing

    Your chosen action should be in the available actions provided by the user.

    ## Examples
    … (three worked examples follow: a Settlers unit that answers "build city", a city
    that answers "change unit prod Settlers 0", and a Warriors unit that answers
    "move east" to defend a city — hierarchical_instruction_prompt.txt:31-95)
    ```

**Controller task prompt** (`civ_prompts/hierarchical_task_prompt.txt`), verbatim:

??? example "Controller task prompt (verbatim)"
    ```text
    You are controlling an entity in Freeciv game. Information including observations and available actions are provided. Observation contains the name, together with zoomed-out information of 3*3 blocks (each block contains summarized statistics about 5*5 tiles), and zoomed-in information of 5*5 tiles centered at the entity. You navigate in terms of directions (east, west, north, south) and distance. E.g., unit can get 'tile_north_1_east_2' by 'move NorthEast' once and 'move east' once. The unit is on 'current_tile'.
    Available actions are given as a list.
    ```

**Advisor prompts.** The advisor worker (`role="advisor"`) loads `advisor_instruction_nomap.txt` and `advisor_task.txt` instead (`mastaba_worker.py:59-75`). The instruction prompt, verbatim up to the examples:

??? example "Advisor instruction prompt (verbatim, examples abbreviated)"
    ```text
    You are an AI that plays the FreeCiv game with operations. You play as an advisor who can see a sketch of the current game status and give advice to all other folks who can control one entity but has a restricted observation sights around it.
    Sometimes you may receive **game instructions** at the beginning, follow it.

    ## Rules
    - **Game instructions** may be provided, remember to follow it.
    - Each turn you'll be provided the following information: number of cities and their sizes, list of current units, number of visible enemy cities and units, and other visible cities.
    - You should reason and plan based on the given information, and should respond **strictly following the JSON format below**:

    {
        "thoughts": {
            "thought": "<your current thought>",
            "reasoning": "<self reflect on why you made this decision>",
            "plan": "- short bulleted\n- list that conveys\n- long-term plan"
        },
        "command": {"name": "suggestion", "input": {"suggestion": "<suggestion prompt to other agents controlling units>"}},
    }
    Your suggestion will be broadcast to all other agents.

    ## Examples
    … (three worked examples: opening expansion, defending under attack, and
    rough safety — advisor_instruction_nomap.txt:20-64)
    ```

    ```text
    # advisor_task.txt (verbatim)
    Can you guide me to play the Freeciv game? You will be provided a global observation of all the units / cities, together with their owner. You must find a general strategy of this turn for all other agents each controlling an entity. Please use your policy history carefully.
    ```

**A filled user prompt** looks like this (recorded example, `games/civ/readme.md:103-109`):

??? example "Filled per-entity user prompt (recorded example)"
    ```text
    You are controlling unit: Explorer 120.
    The zoomed-out observation is {'current_block': ['4 tiles unexplored', '10 Ocean', '8 Grassland', '3 Plains', '1 River', '3 Resources', '2 Settlers', '2 Workers', '1 Explorer', 'unit owners are: myself player_0'], 'block_north_1': ['25 tiles unexplored'], …}.
    The zoomed-in observation is {'current_tile': ['1 Grassland', '2 Settlers', '2 Workers', '1 Explorer', 'unit owners are: myself player_0'], 'tile_north_1': ['1 Grassland', '1 Resources'], 'tile_south_1': ['1 Ocean'], …}.
    The available actions are ['fortify', 'move North', 'move NorthEast'].
    You should choose one of these actions according to the above observations.
    Message from advisor: Explorer should focus on exploring the map to find a suitable location for our first city. Workers should start improving resources and building roads in potential city areas. Settlers should be prepared to settle down once a good location is identified.
     CAUTION: You should strictly follow the JSON format as described above!
    ```

The trailing `CAUTION` line is appended to **every** generation call: `generate_command` always concatenates `insist_json` (` CAUTION: You should strictly follow the JSON format as described above!`) to the prompt (`gpt_worker.py:148-150`; `civ_prompts/insist_json.txt`).

**Pinecone manual retrieval.** Every worker connects to the hosted Pinecone index `civrealm-mastaba` with `text-embedding-ada-002` embeddings served through the OpenAI-compatible endpoint from the scene YAML (`mastaba_worker.py:49-58`; `configs/eval_config_base/eval_civ_agent_vs_agent_scene1.yaml:17-20`). Per the instruction prompt, the index holds "the Freeciv official manual and your important history interaction message"; the corpus itself is not in the repository — TODO: index contents cannot be verified from code. A `manualAndHistorySearch` command embeds the model's `look_up` string, retrieves the top-2 similar documents (`get_similiar_docs`, `base_worker.py:173-178`), and runs them through a langchain "stuff" QA chain that answers the query (`get_answer_from_index`, `base_worker.py:180-194`; chain built at `mastaba_worker.py:45`). The answer is appended to the dialogue as a user message, the query/answer pair is also saved into the summary memory, and with probability 0.5 the nudge `finish_look_for` ("Now you get the needed information from the manual, give me your action answer.") is appended (`gpt_worker.py:87-95`; `civ_prompts/finish_look_for.txt`).

## Wrapped action space — two commands plus the advisor's `suggestion`

Every worker registers three commands (`gpt_worker.py:72-77`):

| Command | Input | Effect |
|---------|-------|--------|
| `manualAndHistorySearch` | `"look_up": "<search terms>"` | Pinecone retrieval described above; returns nothing to the game and the decision loop continues |
| `finalDecision` | `"action": "<final decision>"` | The game action; `input.action` must match one of the entity's `available_actions` strings (case-insensitive check, `gpt_worker.py:110-120`), otherwise the insist prompt `insist_avail_action` is appended and the worker retries |
| `suggestion` | `"suggestion": "<suggestion prompt>"` | Advisor only: the returned string becomes the `Message from advisor` broadcast (`gpt_worker.py:103-106`; `mastaba_agent.py:164-165`) |

The final decision is one of the entity's readable directive strings from the raw action space: for units a movement (`move North` …), combat (`attack 2`, `conquer city …`), city-founding (`build city`, `join city`), terrain-work (`irrigation`, `mine`, `build road`, …), standing-order (`fortify`, `sentry`, …), automation (`explore`, `autosettlers`), transport, or spy directive; for cities a production switch `produce <unit or improvement>`. Two anti-stuck heuristics constrain the choice (`gpt_worker.py:79-95, 124-129`): repeated `manualAndHistorySearch` calls are cut off with the `finish_look_for` nudge (`taken_actions_list_needs_update`, `base_worker.py:96-112`), and if the last 15 recorded actions of an entity all share the same four-character prefix as a `move` action, the worker rejects the choice and appends `insist_various_actions` ("You have chosen too much … operation. You should try various kind of action.", `civ_prompts/insist_various_actions.txt`). Choosing `produce <current production>` is treated as "keep building" and simply queues no environment action (`baselang_agent.py:90-91`).

## LLM output structure and parsing

The model must answer with one JSON object: a `thoughts` block with `thought`, `review`, `reasoning`, and `plan`, plus a `command` block with `name` and `input` (the `review` field appears in the hierarchical prompt sets; the advisor's format omits it). A recorded answer (`games/civ/readme.md:86-96`):

??? example "LLM output (recorded example)"
    ```json
    {
        "thoughts": {
            "thought": "I am controlling Explorer 136. My surrounding blocks have unexplored tiles, so I need to explore these areas.",
            "review": Available actions are [fortify, move North, move South, move West, move East].
            "reasoning": "Block_south_1 has the most unexplored tiles: 25 tiles, so I should move to this block to explore the most unknown area of the map.",
            "plan": "Explorer\'s top priority is to explore unknown areas of the map. I should move Explorer to the most unexplored areas, like move South because block_south_1 has the most unexplored tiles."
        },
        "command": {"name": "finalDecision", "input": {"action": "move South"}}
    }
    ```

The worker turns this text into an executable action in six steps (`gpt_worker.py:148-193`, `base_worker.py:114-166`):

1. **Slice and repair the JSON.** Take everything from the first `{` to the last `}`, count the brace imbalance, and append the missing closing braces; then `json.loads` (`parse_response`, `gpt_worker.py:157-167`).
2. **Failure → insist and retry.** If slicing or parsing throws, the worker appends `insist_json` and generates again (`gpt_worker.py:173-181`).
3. **Validate the command name.** The name must be one of the registered handlers (`manualAndHistorySearch`, `finalDecision`, `suggestion`); otherwise `insist_available_commands` with the list of valid commands is appended (`gpt_worker.py:184-189`; `civ_prompts/insist_available_commands.txt`).
4. **Execute the command.** A search command appends the retrieval answer and loops for another generation; a `finalDecision` is checked case-insensitively against the entity's `available_actions` and rejected with `insist_avail_action` if absent (`gpt_worker.py:108-120`).
5. **Anti-repetition check.** A repeated-move verdict (`taken_actions_list_needs_update(move_name, 15, 4)`) rejects the action with `insist_various_actions` (`gpt_worker.py:124-129`).
6. **Attempt limit.** The loop allows up to `max_try_times = 10` generations per decision; after that the worker executes `random.choice(avail_action_list)` — a uniformly random action from the entity's own available list (`base_worker.py:121-124, 161-165`). Because the fallback is drawn from the available list, it normally still passes the later validity check and is not what lowers `grounding_acc` (see Metrics).

One model-specific patch: when the configured model name contains `llama3.1:70b`, every response is first sent through an extra reformatting call that converts it into the JSON contract before parsing (`base_worker.py:128-148`). For `o1-mini`, the dialogue is sent through a single-turn query with the first message's role rewritten to `user` (`gpt_worker.py:136-139`).

## Evaluation data

| Capability dimension | Status | Data source and gaps |
|----------------------|--------|----------------------|
| Strategic planning | ✅ Available | Per-turn `env.evaluate_game()` series for the `myagent` player — score, population, economics, production, gold, cities, land area, settled area, military units, wonders, units killed, units lost, researched techs, research speed (`agent_eval.py:946-975`) — plus the six derived indices EGI / UI / MPI / CER / TPI / CVP logged every turn (`agent_eval.py:994-1062`); explicit goal annotation (settle here, research X) is not present |
| Real-time decision | ➖ Not applicable | Strictly turn-based; the environment waits for the agent's single action each step (`agent_eval.py:933-938`) |
| Social reasoning | ⚠️ Needs probes | Diplomatic states are observed (`obs['dipl']`, `diplomacy_state_ctrl.py:41-57`) and enemy/friend classification drives the advisor's war verdict, but the agent never issues diplomacy actions and there is no negotiation channel; probes could ask for the current diplomatic state per player, ground truth from `obs['dipl']` |
| Team collaboration | ➖ Not applicable | One agent controls one nation; the advisor and entity workers are internal components of that single agent, not cooperating players |
| Adaptive learning | ⚠️ Partial | `grounding_acc` per turn (`agent_eval.py:948`), full per-turn metric series, action-failure feedback through the insist prompts, and persistent per-entity dialogue memory with summarization within a match (`base_worker.py:214-232`); no cross-match memory or learning |

## Metrics

All per-turn numbers come from the Freeciv scorelog: `env.evaluate_game()` requests the score history from the server and parses it into per-player time series tagged by `EVALUATION_TAGS` — `score`, `population`, `economics`, `production`, `cities`, `researched_techs`, `military_units`, `wonders`, `research_speed`, `land_area`, `settled_area`, `gold`, `units_built`, `units_killed`, `units_lost`, `units_used` (`civrealm/envs/freeciv_base_env.py:205-207`; `civrealm/freeciv/game/game_ctrl.py:175-216`; `civrealm/freeciv/utils/eval_tags.py:19-22`). The evaluation loop takes the latest value of each series for `myagent` and computes six derived indices every turn (`agent_eval.py:962-1026`):

| Metric | Formula in code | File:line |
|--------|-----------------|-----------|
| EGI (Economics Growth Index) | `economics + production + gold` | `agent_eval.py:995` |
| UI (Urbanization Index) | `0.5 * (population / cities) + 0.3 * (settled_area / cities) + 0.2 * (land_area / cities)`, `0` if `cities == 0` | `agent_eval.py:1000` |
| MPI (Military Power Index) | `military_units` | `agent_eval.py:1006` |
| CER (Combat Efficiency Ratio) | `units_killed / (units_lost + 1)` | `agent_eval.py:1009` |
| TPI (Technology Progress Index) | `researched_techs * research_speed` | `agent_eval.py:1003` (recomputed identically at line 1012) |
| CVP (Cultural Victory Potential) | `wonders` | `agent_eval.py:1015` |
| score | latest value of the `score` series | `agent_eval.py:962` |
| grounding_acc | `1 − invalid_action_num / gen_action_num`, defined as `1` when `gen_action_num == 0` | `agent_eval.py:948`; counters incremented in `language_agent.py:174, 179` |

All thirteen base series and the six indices are logged to wandb every turn under `<player>/…` keys (`agent_eval.py:1029-1062`), together with six lowercase convenience copies (`egr = economics`, `cer = cities`, `trp = researched_techs * research_speed`, `lur = settled_area / land_area`, `mgr = military_units`, `wbr = wonders` at `agent_eval.py:980-992`; note that the local variable `cer` is first assigned `cities` at line 982 and then overwritten by the combat ratio at line 1009, so the logged `myagent/CER` and `myagent/cer` both carry the combat value).

`grounding_acc` counts queue-level validity: `gen_action_num` increments for every action popped from the decision queue, and `invalid_action_num` when that action is no longer in the entity's current `available_actions` at execution time (`language_agent.py:151-158, 172-180`).

At match end, `env.get_game_results()` returns the server's per-player result — a dict with `winner`, `score`, and `category_score` per player (`civrealm/envs/freeciv_base_env.py:201-203`; `civrealm/freeciv/game/game_ctrl.py:137-140`) — which is stored verbatim as the match's `civ_eval_matrix` (`agent_eval.py:1078-1079, 1189-1192`). There is **no explicit aggregated win field** for Civilization: unlike StarCraft II, no win-rate or per-match result flag is computed, and `calc_eval_ret` in `multiprocess_eval_tasks.py` has branches only for Starcraft, Stratego, StreetFight, and WereWolf — nothing for Civ (`multiprocess_eval_tasks.py:116-240`).

## Source code

| Part | File |
|------|------|
| Environment wrapper (`CivEnv`) | `games/civ/civ_env.py` |
| Evaluation loop (`civ_play`), metric formulas, wandb logging | `agent_eval/agent_eval.py:929-1082` |
| Match-result storage (`HistoryTracker`, civ branch) | `agent_eval/agent_eval.py:1189-1192` |
| Agent: advisor, threads, per-entity prompts | `agent_manager/agents/civ_agent/mastaba_agent.py` |
| Turn handling, action queue, validity counters | `agent_manager/agents/civ_agent/language_agent.py` |
| Single-decision flow, directive filtering | `agent_manager/agents/civ_agent/baselang_agent.py` |
| Workers: commands, JSON parsing, retry loop, Pinecone retrieval | `agent_manager/agents/civ_agent/workers/gpt_worker.py`, `base_worker.py`, `mastaba_worker.py` |
| Prompt-folder selection per unit type | `agent_manager/agents/civ_agent/config.py` |
| Template loader (`<% %>` slots, parent folders) | `agent_manager/agents/civ_agent/prompt_handlers/base_prompt_handler.py` |
| Prompt templates (instruction, task, advisor, obs/action, insist texts) | `agent_manager/prompts/civ_prompt_collections/` (`civ_prompts/`, `base_prompts/`, `test_prompts_01_settlers/`, `test_prompts_02_explorers/`, `test_prompts_03_workers/`) |
| Evaluation scene configs | `configs/eval_config_base/eval_civ_agent_vs_agent_scene1-3.yaml` |
| Raw observation (`LLMWrapper`, minimap/upper-map rendering) | civrealm library: `civrealm/envs/freeciv_wrapper/llm_wrapper.py`, `civrealm/configs/llm_wrapper_settings.yaml` |
| Raw observation (unit / city / diplomacy / map state) | civrealm library: `civrealm/freeciv/units/unit_state.py`, `civrealm/freeciv/city/city_state.py`, `civrealm/freeciv/players/diplomacy_state_ctrl.py`, `civrealm/freeciv/map/map_state.py` |
| Raw action (directive keys, execution) | civrealm library: `civrealm/freeciv/units/unit_actions.py`, `civrealm/freeciv/city/city_actions.py`, `civrealm/freeciv/utils/fc_types.py`, `civrealm/freeciv/turn_manager.py` |
| Readable-name conversion | civrealm library: `civrealm/freeciv/utils/language_agent_utility.py` |
| Score parsing and game results | civrealm library: `civrealm/envs/freeciv_base_env.py`, `civrealm/freeciv/game/game_ctrl.py`, `civrealm/freeciv/utils/eval_tags.py` |
| Metric aggregation (`calc_eval_ret`, no Civ branch) | `multiprocess_eval_tasks.py:116-240` |
