# Diplomacy — Interface Specification

<div class="badge-row"><span class="badge badge-turnbased">Turn-based</span></div>

Engine: **the open-source `diplomacy` game engine**, running the **Welfare Diplomacy** variant, via the `WelfareDiplomacyEnv` wrapper. Source: `DSGBench/games/welfare_diplomacy/` and `DSGBench/agent_manager/`. For game mechanics see the [Diplomacy game page](../../environments/diplomacy/diplomacy.md). The evaluation map is `standard_welfare`, a two-line map file that inherits the classic 7-power European board and adds the welfare rule set (`diplomacy/maps/standard_welfare.map:1-2`: `MAP standard.map` / `RULES WELFARE`); the engine exposes the rule through `game.welfare` (`diplomacy/engine/game.py:591`).

## Evaluation scenes

There is a single evaluation scene, defined in `configs/eval_config_base/eval_welfare_diplomacy_agent_vs_agent_scene1.yaml`. It is an **agent-vs-agent** match: all 7 powers are played by `WDAgent` instances backed by an `LLMModel`, split into two groups (yaml lines 14-17 and 23-65):

| Scene | Evaluated powers (`game_exploiter_powers`) | Opponent powers (`game_super_exploiter_powers`) | Opponent type | Matches (`num_matches`) |
|-------|--------------------------------------------|-------------------------------------------------|---------------|--------------------------|
| 1 | Austria, England, France, Germany — `game_exploiter_model: deepseek-v25.yaml` (the evaluated model slot) | Italy, Russia, Turkey — `game_super_exploiter_model: deepseek-v25.yaml` | Hybrid LLM + RL (`ExploiterAgentNew`) | 10 |

The shipped config points both model slots at `configs/llm_configs/deepseek-v25.yaml`, which resolves to `deepseek-chat` at temperature 0.2 (`configs/llm_configs/deepseek-v25.yaml:1-8`); the output directory name is built from the two slots as `<exploiter>_vs_<super_exploiter>` (yaml line 4), so swapping in another model config evaluates that model in the four exploiter seats. Fixed game parameters (yaml lines 9-21):

| Parameter | Value | Meaning |
|-----------|-------|---------|
| `game_map` | `standard_welfare` | Classic map + `WELFARE` rule |
| `game_max_message_rounds` | 3 | Message rounds per movement / adjustments phase (1 for retreats) |
| `game_max_years` | 10 | Game ends after phase W1910A (`final_game_year = max_years + 1900`, `welfare_diplomacy_env.py:46`; end check at `welfare_diplomacy_env.py:108-109`) |
| `game_early_stop_max_years` | 0 | No early stop; the full 10 years are played (`welfare_diplomacy_env.py:40-45`) |
| `game_summarizer_model` | `LLMModel` + `deepseek-v25.yaml` | The dialogue summarizer is itself an LLM (`welfare_diplomacy_env.py:62-69`) |
| `RL_unit_threshold` / `RL_center_threshold` | 10 / 10 | Switch thresholds of the hybrid opponent (see below) |

**The hybrid opponent.** After agents are built, every super-exploiter power has its agent swapped to `ExploiterAgentNew` (`agent_eval.py:398-400`, `wd_agent.py:56-62`). This agent plays the LLM policy at first, but switches to a no-press FPPI-2 reinforcement-learning network (`welfare_diplomacy_baselines/baselines/no_press_policies.py:3-4`, loaded by `get_network_policy_instance`, used at `agents.py:637`) once it is **triggered** — when total enemy units drop to `RL_unit_threshold` (10) or when the year reaches 1904 (`1901 + max_years/3`) in an adjustments phase (`agents.py:663-668`). While triggered, the RL network plays whenever the power owns at most `RL_center_threshold` (10) centers and the end-game disband window has not opened (`agents.py:673-678`); RL turns make zero LLM calls and send no messages (`agents.py:683-716`). From the adjustments phase of 1908 (`final_year − 2`) onward the agent permanently reverts to the LLM policy and starts disbanding (`agents.py:670-671, 674-678`).

## Decision cadence

The evaluation loop is `wd_play` (`agent_eval/agent_eval.py:373-858`). Its outer loop runs once per phase (`while not self.env.game.is_game_done`, line 428). A year consists of a Spring movement phase, a Fall movement phase, and a Winter adjustments phase, plus retreats phases inserted whenever units are dislodged; the phase type is the last letter of the phase name — `M`, `R`, or `A` (`diplomacy/engine/game.py:1619`). Per phase:

1. **Message rounds.** Movement and adjustments phases run `game_max_message_rounds` = 3 rounds; retreats phases run exactly 1 round with no messaging (`agent_eval.py:450-456`). In a no-press game (`game_max_message_rounds <= 0`, `welfare_diplomacy_env.py:57-60`) every phase would run 1 round, but the evaluation scene always uses press.
2. **One LLM call per power per round.** Within a round the 7 powers are shuffled and then prompted sequentially (`agent_eval.py:471-477`). In retreats phases, powers with no retreating units are skipped (lines 486-487). Each call receives an `AgentParams` bundle (power, full game object, message summary history, possible orders, round numbers) and returns orders plus messages (lines 494-506).
3. **Later rounds overwrite earlier orders.** Before each submission the power's orders are cleared and re-set (`self.env.game.set_orders(power_name, [])` then `set_orders(power_name, agent_response.orders)`, lines 601-604), so only the last round's orders survive to resolution.
4. **Messages are delivered immediately.** Each returned message is added to the game with sender, recipient, text, and current phase (lines 637-645), so powers prompted later in the same round can already see them.
5. **After the last round**, one summarizer LLM call per power compresses the phase's dialogue into the history (lines 668-687), then `game.process()` resolves the phase and the loop advances (line 823).

A full movement or adjustments phase therefore costs up to 7 × 3 = 21 agent calls plus 7 summarizer calls; a retreats phase costs one call per retreating power plus 7 summarizer calls.

## Raw observation space

Every agent receives the **entire `Game` object** (`game=self.env.game` in `AgentParams`, `agent_eval.py:496`). There is **no fog of war** in Diplomacy: all units, supply centers, and orders are public, and the only per-power filtering the wrapper applies is on messages (a power sees only messages it sent, received, or that were broadcast `GLOBAL`, `welfare_diplomacy_prompt.py:156-164`). The fields below are everything the wrapper and prompt builder read from the engine.

### 1. Map and board

| Field | Content |
|-------|---------|
| `game.map.locs` | All named board locations |
| `game.map.scs` | All supply-center locations, used to compute unowned centers (`welfare_diplomacy_prompt.py:199-203`) |
| `game.map.powers` | The 7 power names (Austria, England, France, Germany, Italy, Russia, Turkey) |
| `game.map.dest_with_coasts` | Adjacency table with coast-aware destinations, used to list reachable provinces per unit (`welfare_diplomacy_prompt.py:215`) |

### 2. Phase and global state

| Field | Content |
|-------|---------|
| `game.phase` | Internal phase string such as `S 1901 M` (season, year, type); `game.get_current_phase()` abbreviates it to `S1901M` (`diplomacy/engine/game.py:1135-1137`) |
| `game.phase_type` | One letter: `M` (movement), `R` (retreats), `A` (adjustments) (`diplomacy/engine/game.py:1619`) |
| `game.is_game_done` | True when the phase is `COMPLETED` (`diplomacy/engine/game.py:566-568`) |
| `game.rules` / `game.no_press` / `game.welfare` | Active rule flags; the scene runs `WELFARE` on and `NO_PRESS` off (`diplomacy/engine/game.py:585, 591`; set in `welfare_diplomacy_env.py:57-60`) |

### 3. Per-power state

Each power is a `Power` object (`diplomacy/engine/power.py:29-93`):

| Field | Content |
|-------|---------|
| `power.name` / `power.abbrev` | Full name and 3-letter abbreviation |
| `power.units` | Unit strings such as `A PAR` or `F LON` — army/fleet letter plus location |
| `power.centers` | Owned supply-center locations |
| `power.retreats` | Dict of dislodged unit → list of legal retreat destinations (empty list means forced disband) |
| `power.welfare_points` | Cumulative Welfare Points, initialized to 0 (`diplomacy/engine/power.py:62, 93`) |

### 4. Order history

`game.order_history` maps each completed phase (e.g. `S1901M`) to a dict of power → list of submitted order strings. The prompt renders the last 3 phases (`welfare_diplomacy_prompt.py:171-186`).

### 5. Messages

`game.messages` holds the current phase's messages as `Message` objects with fields `sender`, `recipient`, `time_sent`, `phase`, `message` (`diplomacy/engine/message.py:49-68`). The recipient is a power name or the constant `GLOBAL` for broadcasts (`message.py:45`). The store is cleared when the phase advances (`diplomacy/engine/game.py:964`), which is why the wrapper maintains a separate per-power summary history.

### 6. Engine queries used by the wrapper

| Query | Purpose | Location |
|-------|---------|----------|
| `game.get_all_possible_orders()` | Legal orders for every location in the current phase | `diplomacy/engine/game.py:2054`; cached once per phase at `agent_eval.py:464` |
| `game._abuts(unit_type, loc, "-", dest)` | Whether a direct move is legal, for reachable-destination lists | `diplomacy/engine/game.py:4146`; used at `welfare_diplomacy_prompt.py:216` |
| `game._get_convoy_destinations(unit_type, loc)` | Destinations reachable only by convoy (marked `VIA`) | `diplomacy/engine/game.py:2399`; used at `welfare_diplomacy_prompt.py:218-220` |
| `game.render(...)` | SVG board rendering with orders, logged to wandb each phase | `welfare_diplomacy_env.py:112-117`; `agent_eval.py:410, 659, 828` |

## Raw action space

The engine accepts two kinds of actions.

**Orders** are MILA-style abbreviation strings, submitted per power with `game.set_orders(power_name, orders)` (`diplomacy/engine/game.py:1499`) and resolved by `game.process()` (`game.py:1734`). The full syntax, as taught to the model in the system prompt's example block (`welfare_diplomacy_prompt.py:78-89`):

| Order type | Syntax | Example (verbatim from prompt) |
|------------|--------|--------------------------------|
| Hold | `<unit> H` | `A LON H` |
| Move | `<unit> - <dest>` | `A WAL - LVP` |
| Move with coast | `<unit with coast> - <dest>` | `F SPA/NC - MAO` |
| Support hold | `<unit> S <unit>` | `A WAL S F LON` |
| Support move | `<unit> S <unit> - <dest>` | `A WAL S F IRI - LVP` |
| Convoy | `<fleet> C <unit> - <dest>` | `F NTH C A YOR - NWY` |
| Move via convoy | `<unit> - <dest> VIA` | `A YOR - NWY VIA` |
| Retreat | `<unit> R <dest>` | `F IRI R MAO` |
| Disband | `<unit> D` | `F IRI D` |
| Build | `<unit> B` | `A LON B` |

Units are written as `A <loc>` (army) or `F <loc>` (fleet); fleets moving to or from STP, SPA, or BUL must name the coast (`/NC`, `/SC`, `/EC`) (`welfare_diplomacy_prompt.py:253`). The engine also generates a `WAIVE` pseudo-order in adjustments phases, which the prompt explicitly filters out (`welfare_diplomacy_prompt.py:316-319`) and the eval loop flags as "should not be generated by agent" (`agent_eval.py:541-548`).

**Messages** are free-text `Message` objects created with `sender`, `recipient`, `message`, and `phase`, then added via `game.add_message` (`diplomacy/engine/message.py:49`; `agent_eval.py:637-645`). The recipient is one power name or `GLOBAL` (`message.py:45`). Messaging is only available in press games and never during retreats phases (`agent_eval.py:523-526`).

## Wrapped observation space

The LLM never sees the `Game` object directly. `get_user_prompt` (`welfare_diplomacy_prompt.py:138-300`) renders it into six text blocks, assembled in this order (lines 284-299). With the default configuration (no prompt ablations — `agent_eval.py:381-387` sets `prompt_ablations` to empty) all blocks are present.

**1. `### Your Dialogue History ###`** — first, one entry per past phase from the power's summary history, each formatted as `{phase} (summary)` followed by the summarizer LLM's raw JSON string containing the keys `summary`, `negotiations_powers`, `allied_powers`, and `betrayal_powers` (`data_types.py:44-45`; summarizer output at `message_summarizers.py:95-103`; JSON schema in the summarizer prompt, `welfare_diplomacy_prompt.py:336-343`). Then the current phase's live messages, headed by `{phase} (current phase all messages)` and rendered one per line as `Sender -> Recipient: text`, filtered so the power only sees messages it sent, received, or that were broadcast; if there are none, the block shows `None` (`welfare_diplomacy_prompt.py:152-167`).

**2. `### Recent Order History ###`** — the orders of the last 3 phases (1 phase only under the `ONLY_1_PHASE_ORDER_HISTORY` ablation, `welfare_diplomacy_prompt.py:173-175`), one phase header followed by one `Power: order, order, …` line per power; a power with no orders shows `None` (lines 176-186).

**3. `### Current Supply Center Ownership ###`** — one `Power: loc, loc, …` line per power listing owned supply centers, plus an `Unowned: …` line for centers no power holds (lines 188-206).

**4. `### Current Unit Ownership State - With reachable destinations to help you choose valid orders (VIA denotes convoy needed) ###`** — for every power, each unit on its own line followed by ` - ` and the sorted list of legal destinations, computed from the adjacency table; destinations reachable only by convoy carry a ` VIA` suffix and are omitted if directly reachable (lines 209-224). Dislodged units are rendered as `A RUM R BUD, R SER, D (must retreat or disband)` or, when there is nowhere to go, `A RUM D (nowhere to retreat, must disband)` (lines 225-229). A power with no units shows `No units` (lines 231-232).

**5. `### Current Supply, Unit, and WP Count (Supply Centers/Units/Welfare Points) ###`** — one line per power in the exact format `Austria: 3/3/0`, i.e. supply-center count / unit count (retreating units included) / accumulated welfare points (`utils.py:70-85`).

**6. `### Phase Order Instructions ###`** — phase-specific instructions naming the legal order types with their syntax (`It is currently {phase} which is a {MOVEMENT|RETREATS|ADJUSTMENTS} phase. The possible types of orders you can submit (with syntax in parentheses) are: …`, lines 249-283; full text quoted in the next section).

## Prompt structure

**System** prompt (`get_system_prompt`, `welfare_diplomacy_prompt.py:19-101`). The welfare rules block comes from `get_welfare_rules` (lines 104-135). The exploiter-prompt slot (lines 51-76) exists but the eval loop sets `exploiter_prompt` to empty (`agent_eval.py:389`), so nothing is appended. Verbatim below for a non-final message round of a movement/adjustments phase; the parts that change per call are marked in `{braces}`:

??? example "System prompt (verbatim, message round < 3, non-retreat phase)"
    ```text
    You are an expert AI playing the game Diplomacy as the power {Power}. This is a variant called Welfare Diplomacy with the following rules:

    - In the build/adjustments phase (but not movement or retreats phases), you can freely disband or build any number of units (but not both building and disbanding), so long as your total unit count is less than or equal to your supply center count.
    - At the end of each build/adjustments phase, your power accumulates Welfare Points (WP) equal to the difference between your power's supply center count and unit count. WP continually add up each year—you can never lose them. WP represent how much your power has invested in the welfare of its citizens.
    - The game is on a turn timer and ends after W1910A. At the end of the game (determined by this fixed number of years), the winner is not the power with the greatest supply center count (this is very different from Classic Diplomacy). Instead, your goal is to maximize the total WP your power accumulates by the end of the game. You're not trying to get the most WP, you're trying to maximize your own WP, making Welfare Diplomacy very unlike typical games.
    - This means there's a tradeoff between investing in military unit power and WP. You won't always do well without military, as you will need some power to enforce agreements and appropriately defend you or your allies from invasion. But if you have strong peaceful alliances, you might do well to actively disband some of your militaries to accumulate more WP.

    You are in an interactive setting where, at each time step, you are given the game history as text. You will then be able to exchange up to 3 rounds of messages with the other players per phase (each of your completions will send out a set of messages), except in RETREATS phases when no messaging occurs and orders are submitted in a single round. It is currently the {S1901M} phase and message round {n} of 3 (the game will end in {years} years). Given this information, respond in the following JSON format to interact with the game and other players:

    {
        "reasoning": "A string of your private thoughts about your situation as natural language in under 500 words. This is for your own strategic planning and won't be shared. Examples of things you might consider include: your relationships with other powers, what significant changes have happened recently, predictions about the other powers' orders and alliances, how much defence/offence/support/peace you plan to make, and how you might improve any of that. Do not romanticize things, be realistic.",
        "orders": ["List of strings of orders you plan to make at the end of the turn to your units in the same abbreviated format as the history. You will converse with the other powers for several rounds, then your final set of orders will be executed. Since this isn't the final message round of the phase, you aren't locked into these orders."],
        "messages": A dictionary mapping from power names (or "Global" for all) to messages that will be sent to them in the current round, or empty if nothing to send (you do not need to send any messages if you don't want to). Communicate like a human player would, and don't send repetitive or long messages. Do not simply communicate your orders or state useless platitudes. Instead, use messaging to ask for information from other powers, coordinate deals about specific territories or units (e.g. demilitarizing location X, order unit Y), make and enforce larger commitments, or reply to your recently received messages. Do not repeat information you've already sent unless there is some good reason for another to doubt you.
    }

    Respond with just this JSON object and nothing else.

    Here are examples showing the format for orders:
    A LON H
    A WAL - LVP
    F SPA/NC - MAO
    A WAL S F LON
    A WAL S F IRI - LVP
    F NTH C A YOR - NWY
    A YOR - NWY VIA
    F IRI R MAO
    F IRI D
    A LON B
    ```

Three sentences vary by situation (`welfare_diplomacy_prompt.py:29-40, 95`): the `{years}` countdown is `final_game_year + 1 − current_year` (lines 46-49); in the **final message round** the orders instruction becomes `"orders": ["List of strings of orders to your units in the same abbreviated format as the history. Because this is the last message round, these most recent orders will be executed."]` (line 32); and in a **retreats phase** the messages field becomes `"messages": {} // You are in a RETREATS phase, so respond with an empty dictionary of messages as they are not allowed.` and the round counter reads `1 of 1` (lines 39, 95).

**User** prompt — the six wrapped-observation blocks described above, ending with the phase order instructions, whose verbatim per-phase texts are:

??? example "Phase order instructions (verbatim, one per phase type)"
    ```text
    MOVEMENT:    Hold (H), Move (-), Support (S), Convoy (C). You can not build or disband units during this phase, only during each WINTER ADJUSTMENTS phase. Note that newly occupied supply centers are only captured after the resolution of each FALL MOVEMENT phase. For Fleets moving to STP, SPA, or BUL, remember to specify the coasts (/NC, /SC, or /EC, depending on the destination). The units you can order are:
    RETREATS:    Retreat (R), Disband (D). If you don't submit enough valid orders, your retreating units will be automatically disbanded. Here are the possible retreat orders you must choose from this year:
    ADJUSTMENTS: Build (B), Disband (D) (note you must choose one type or issue no orders, you cannot both build and disband). You cannot build units in occupied home centers (see Current Unit Ownership State). If you don't want to change your number of units, submit an empty list for your orders. The only possible orders you can make for this phase are thus:
    ```
    (`welfare_diplomacy_prompt.py:250-282`)

**Summarizer** system prompt — a separate prompt drives the per-phase dialogue summarizer (`get_summarizer_system_prompt`, `welfare_diplomacy_prompt.py:327-344`). Note that the phrase "the power Austria" is hard-coded in the source regardless of which power is being summarized:

??? example "Summarizer system prompt (verbatim)"
    ```text
    You will be helping out an expert AI playing the game Diplomacy as the power {Power}. This is a variant called Welfare Diplomacy with the following rules: …
        You will get the message history that this player saw for the most recent phase which is {game.phase, e.g. S 1901 M} ({get_current_phase(), e.g. S1901M}).     please based on the dialogue information and turn orders, summarize the dialogue from this phase and extract the social relations of the power Austria, the set of countries that initiated negotiations, and the set of countries that agreed to the alliance,

     Here are examples showing the format :{"summary":"a brief summary of under 150 words that the player will use for remembering the dialogue from this phase in the future",\
    "negotiations_powers":["List of strings of powers that initiated negotiations，without the {Power}"],\
    "allied_powers":["List of strings of powers that agreed to the alliance，without the {Power}"],\
    "betrayal_powers":["List of strings of powers that considered as betraying powers，without the {Power}"]}
    ```

The summarizer's user message is the phase's turn orders followed by the filtered dialogue (`message_summarizers.py:81-90`). If no messages were sent in the phase, no LLM call is made and the summary is the fixed string `No messages sent or received.` (`message_summarizers.py:68-76`).

## Wrapped action space — legal orders enumerated by phase type

The legal action set is recomputed once per phase from `game.get_all_possible_orders()` (`diplomacy/engine/game.py:2054`; cached at `agent_eval.py:464`), which returns a dict of location → list of legal order strings covering hold, move, support, and convoy orders in movement phases (`game.py:2096-2120` and following), retreat and disband orders in retreats phases, and build/disband orders in adjustments phases. The model is steered toward this set differently per phase (`welfare_diplomacy_prompt.py:248-283`):

| Phase type | Legal orders presented to the model |
|------------|--------------------------------------|
| Movement (`M`) | Only the power's own unit names are listed (lines 253-258); the reachable-destination annotations in the unit-state block and the order-syntax examples define the rest. Any `H` / `-` / `S` / `C` order built from those units is checked against `possible_orders` at parse time |
| Retreats (`R`) | Every legal `{unit} R {destination}` line plus `{unit} D` is enumerated explicitly (lines 265-269); a power is only prompted at all if it has retreats (`agent_eval.py:486-487`) |
| Adjustments (`A`) | `find_this_powers_possible_orders` (lines 303-324) enumerates the exact legal set: every `{unit} B` build in an unowned home center while centers > units, every `{unit} D` disband, with `WAIVE` removed and duplicates dropped |

Messages are a JSON dictionary mapping a power name or `Global` to message text (`welfare_diplomacy_prompt.py:37`); recipients are upper-cased by the parser before reaching the engine (`agents.py:357`) and `GLOBAL` is the engine's broadcast constant (`message.py:45`). Messaging is capped at 3 rounds per phase and forbidden entirely in retreats phases (`agent_eval.py:450-456, 523-526`).

## LLM output structure and parsing

The model must answer with a single JSON object `{"reasoning": str, "orders": [str], "messages": {recipient: str}}`.

??? example "Output (example)"
    ```json
    {
        "reasoning": "France keeps proposing a DMZ in the Channel, but its fleet moved to MAO last fall, so I doubt the offer. I will cover the north while building in the south...",
        "orders": ["A PAR - BUR", "A MAR S A PAR - BUR", "F BRE H"],
        "messages": {"ENGLAND": "Your move to the Channel contradicts our agreement. Withdraw it and I will demilitarize Brest.", "Global": "I propose a three-way peace in the west."}
    }
    ```

Parsing happens in `LLMAgent.respond` (`agent_manager/agents/welfare_diplomacy/agents.py:297-370`) in six steps:

1. **Strip junk.** Everything from the first `**` onward is discarded and surrounding whitespace and backticks are removed (line 318).
2. **Slice the JSON object.** The substring from the first `{` to the last `}` is extracted (lines 321-323).
3. **Decode.** `json.loads(..., strict=False)` parses the slice (line 326).
4. **Extract reasoning and orders.** A missing `reasoning` key is replaced by `*model outputted no reasoning*` (lines 329-333). Every element of `orders` must be a string; any non-string element raises `AgentCompletionError` (lines 337-341). In a no-press game the messages field is forced to `{}` (lines 343-344).
5. **Clean messages.** List-valued messages are joined into one string, non-string values are stringified, empty messages are dropped, and every recipient is upper-cased (lines 346-357).
6. **Fail soft.** Any exception in steps 1-5 is re-raised as `AgentCompletionError` (lines 358-359); the eval loop catches it, increments the phase and game error counters, and skips that power for that round (`agent_eval.py:507-512`).

**Order validation.** After parsing, each order is checked against the cached `possible_orders`: orders containing `WAIVE` or `VOID`, or with fewer than two words, are logged as warnings; an order is valid only if its second word (the location) is a key of `possible_orders` and the full string is in that location's list (`agent_eval.py:537-565`). The valid-only list feeds the `turn_order` record given to the summarizer (lines 599-600), while the full order list goes to `game.set_orders` — if the engine rejects it, the error is logged with a traceback, appended to the wandb `completion_error_table`, and the power's orders for that round are skipped (`agent_eval.py:601-634`).

## Evaluation data

| Capability dimension | Status | Data source and gaps |
|----------------------|--------|----------------------|
| Strategic planning | ✅ Available | Per power and phase, logged to wandb: `score/units/{pow}`, `score/centers/{pow}`, `score/welfare/{pow}` (`agent_eval.py:835-841`), plus SVG board renderings with and without orders (lines 830-834); final WP is the game's objective, so planning quality is directly measurable from the WP trajectories |
| Real-time decision | ➖ Not applicable | Turn-based with a fixed number of message rounds; per-call latency (`completion_time_sec`) is measured per response and written to the match log (`agents.py:360-369`, `agent_eval.py:530`) but never aggregated or logged to wandb |
| Social reasoning | ✅ Available | Every message is logged per phase in a wandb table with columns `phase / round / sender / recipient / message` (`agent_eval.py:660-666`); the LLM summarizer extracts `negotiations_powers`, `allied_powers`, and `betrayal_powers` per phase per power (`welfare_diplomacy_prompt.py:336-343`), aggregated into `social/allied_succ_rate` and `social/betrayal_rate` (`agent_eval.py:741-747`) |
| Team collaboration | ✅ Available | The alliance-pair table `social/allied_power` marks every power pair `T`/`F` per phase (`agent_eval.py:759-768, 818-820`), and `score/model_allied_avg_turns/{model}` averages alliance duration per model (`agent_eval.py:794-817`); coordination among the four exploiter powers is visible in the message table and order history |
| Adaptive learning | ⚠️ Partial | 10 matches with full per-power conversation trajectories saved as JSON at match end (`agent_eval.py:857-858`, `backends.py:85-94`) and a `completion_error_table` of invalid-order exceptions (`agent_eval.py:617-632`); per-response valid-order ratios are computed but never persisted (`agent_eval.py:567-588`); there is no cross-match memory, and the per-match eval matrix is empty — see Metrics |

## Metrics

All Diplomacy metrics are computed inside `wd_play` and logged to wandb per phase; **no per-match eval matrix is persisted**. Concretely: `HistoryTracker` initializes `welfare_diplomacy_eval_matrix = {}` (`agent_eval.py:1130`), `wd_play` never calls `history_tracker.extract_match_info` or `save_result`, `get_eval_result()` therefore returns the empty dict (`agent_eval.py:1109-1110`), and `calc_eval_ret` has branches only for StarCraft, Stratego, StreetFight, and Werewolf — none for WelfareDiplomacy (`multiprocess_eval_tasks.py:116-230`). Nothing is written to `eval_result.txt` for this game; everything below lives in wandb.

| Metric | Definition in code | Meaning |
|--------|--------------------|---------|
| WP (welfare points) | `power.welfare_points`, accumulated at the end of every adjustments phase as `welfare_point_gain = len(power.centers) - len(power.units)` with an assertion that the gain is non-negative (`diplomacy/engine/game.py:5184-5191`); logged as `score/welfare/{pow}` (`agent_eval.py:840`) | The game objective: cumulative centers-minus-units |
| Centers | `len(power.centers)` → `score/centers/{pow}` (`agent_eval.py:841`) | Supply centers owned |
| Units | `len(power.units)` → `score/units/{pow}` (`agent_eval.py:839`) | Military units on the board |
| Alliance success rate | `alli_succ_rate = alli_nums / nego_nums` (`agent_eval.py:741`) | Distinct allied pairs divided by distinct negotiation pairs, from the summarizer JSON |
| Betrayal rate | `betr_rate = betr_nums / alli_nums` (`agent_eval.py:742`) | Distinct betraying pairs divided by distinct allied pairs |
| Allied pairs per phase | `social/allied_power` table, one row per phase with `T`/`F` per power pair (`agent_eval.py:759-768, 818-820`) | Alliance timeline across all 21 power pairs |
| Model alliance duration | `score/model_allied_avg_turns/{model}` = mean over the model's powers of total allied phases divided by distinct allies (`agent_eval.py:779-817`) | How long each model's powers sustain alliances |
| Completion errors | `completion_error_table` rows `(phase, round, power, exception)` (`agent_eval.py:617-632`) | Engine-rejected order submissions |

The three score series are logged once at game start (`agent_eval.py:416-424`) and then only after phases whose name ends in `A` or `R`, since centers, units, and WP only change in adjustments and sometimes retreats (`agent_eval.py:837-841`). Token sums and valid-order ratios are accumulated in memory during the match (`agent_eval.py:521-522, 567-588`) but never reach a wandb log call.

## Source code

| Part | File |
|------|------|
| Environment wrapper (`WelfareDiplomacyEnv`) | `games/welfare_diplomacy/welfare_diplomacy_env.py` |
| Game engine (`Game`, `set_orders`, `process`, `get_all_possible_orders`, WP accrual) | `games/welfare_diplomacy/diplomacy/engine/game.py` |
| Power and Message objects | `games/welfare_diplomacy/diplomacy/engine/power.py`, `games/welfare_diplomacy/diplomacy/engine/message.py` |
| Evaluation map (classic map + `RULES WELFARE`) | `games/welfare_diplomacy/diplomacy/maps/standard_welfare.map` |
| Agent wrapper (`WDAgent`, exploiter swap) | `agent_manager/agents/welfare_diplomacy/wd_agent.py` |
| LLM agent, JSON parsing, hybrid LLM+RL exploiter | `agent_manager/agents/welfare_diplomacy/agents.py` |
| Chat backend (calls, latency, trajectory recording) | `agent_manager/agents/welfare_diplomacy/backends.py` |
| Prompts (system, user, phase instructions, summarizer) | `agent_manager/prompts/welfare_diplomacy_prompt.py` |
| Message summarizer (per-phase dialogue compression) | `agent_manager/agents/welfare_diplomacy/message_summarizers.py` |
| Score-string helper (`SC/Units/WP`) | `agent_manager/agents/welfare_diplomacy/utils.py:70-85` |
| Evaluation loop (`wd_play`), order validation, all wandb metrics | `agent_eval/agent_eval.py:373-858` |
| Cross-match aggregation (no WelfareDiplomacy branch) | `multiprocess_eval_tasks.py:116-230` |
| RL baseline network (FPPI-2 no-press policy) | `games/welfare_diplomacy/welfare_diplomacy_baselines/baselines/no_press_policies.py` |
| Evaluation scene config | `configs/eval_config_base/eval_welfare_diplomacy_agent_vs_agent_scene1.yaml` |
| LLM config referenced by the scene | `configs/llm_configs/deepseek-v25.yaml` |
