# Street Fighter III — Interface Specification

<div class="badge-row"><span class="badge badge-realtime">Real-time</span></div>

Engine: **DIAMBRA Arena**, the reinforcement-learning wrapper around the MAME emulator, running the Street Fighter III 3rd Strike ROM `sfiii3n` (`make("sfiii3n", …)`, `games/streetfight3/streetfight3_env.py:50,68-74`). Source: `DSGBench/games/streetfight3/` and `DSGBench/agent_manager/`. For game mechanics see the [Street Fighter III game page](../../environments/street_fighter/street_fighter.md). Unlike the other DSGBench fighting-game setups, there is no built-in AI difficulty here: both sides of the match are LLM-driven `StreetFight3Agent` robots (`game_mode: agent_vs_agent`, `configs/eval_config_base/eval_streetfight3_agent_vs_agent_scene1.yaml`).

## Evaluation scenes

Both scenes use the same matchup and differ only in the timing switch. The matchup is fixed in the environment wrapper: **Ken vs Ken**, both with super art 3, P1 in outfit 1 and P2 in outfit 3 (`characters = ["Ken", "Ken"]`, `super_arts = [3, 3]`, `outfits = [1, 3]`, `streetfight3_env.py:17-19`). The two scene configs are `configs/eval_config_base/eval_streetfight3_agent_vs_agent_scene1.yaml` and `scene2.yaml`:

| Scene | Timing (`asynch_mode`) | P1 — evaluated model (`agent_model_config`) | P2 — opponent (`agent_model_config_opp`) | Matches |
|-------|------------------------|----------------------------------------------|-------------------------------------------|---------|
| 1 | asynchronous (`True`) | `o1-mini.yaml` (slot templated on the model under test) | `gpt-4o-mini.yaml` | 10 (`num_matches: 10`) |
| 2 | synchronous (`False`) | `o1-mini.yaml` (slot templated on the model under test) | `gpt-4o-mini.yaml` | 10 (`num_matches: 10`) |

- **P1 vs P2**: P1 is the model being evaluated (the output path and wandb project name are templated on `agent_model_config/0`); P2 is always the reference opponent `gpt-4o-mini`. Both players use the same prompt class, `StreetFight3Prompt`.
- **Synchronous** (`asynch_mode: False`): every frame, the agent wrapper runs observe → plan → act inline for both players before the frame is stepped, so the frame loop blocks on LLM latency (`streetfight3_agent.py:103-105`).
- **Asynchronous** (`asynch_mode: True`): after reset, two daemon threads plan and act in the background while the frame loop keeps running; a frame whose action has not been produced yet executes the no-op button 0 (`agent_eval.py:226-227`, `streetfight3_agent.py:122-127,112-115`).
- Each match starts from `seed=42` (`agent_eval.py:221`) and ends as soon as either player reaches **1 round win** — `wins[0] == 1` for P1 or P2 (`agent_eval.py:336-342`).

## Decision cadence

The LLM is not called every frame. It is called only when the per-player button queue runs dry; everything below is in `agent_manager/agents/streetfight3_agent/agent/robot.py` unless noted.

1. **Every frame**, the evaluation loop calls `agent.step(observation, reward)` (`agent_eval.py:249`). The wrapper accumulates the reward into a running score (`self.reward += reward`, `streetfight3_agent.py:102`). In synchronous mode it then runs `plan_act()`, which calls `observe()`, `plan()`, and `act()` for player 1 and then for player 2 (`streetfight3_agent.py:78-92,103-105`). In asynchronous mode this inline call is skipped and the two background threads do the same work instead.
2. **`plan()` returns immediately if the button queue (`next_steps`) is non-empty** (`robot.py:141-142`). Only when the queue is empty does it call the LLM (`get_moves_from_llm()`, `robot.py:145`), expand each returned move into the button sequence for the current facing direction, and append one no-op frame after every button (`+ [0] * NB_FRAME_WAIT` with `NB_FRAME_WAIT = 1`, `robot.py:150-158`, `config.py:167`). So one LLM answer produces roughly twice as many queued frames as it contains buttons. The last five plans are also kept in `next_skills` for hit-rate attribution (`robot.py:161-165`).
3. **`act()` pops exactly one button ID per frame** from the front of the queue; if the queue is empty it returns `0` (no-op) (`robot.py:96-97,123-125`). This is what the LLM latency costs in asynchronous mode: while a background thread is still waiting for the model, the queue is empty and the character stands still.
4. **In asynchronous mode**, the eval loop deletes both players' action keys from the shared `actions` dict right after each `env.step()` (`agent_eval.py:254-257`). Each daemon thread (`PlanAndActPlayer1` / `PlanAndActPlayer2`) notices its key is missing, runs `plan()` then `act()`, writes one button, and observes (`streetfight3_agent.py:152-174`). If the thread has not refilled the key by the time the wrapper builds the next action dict, the wrapper falls back to `0` (`streetfight3_agent.py:112-115`).
5. **Counters** are kept per robot: `generate_times` increments on every LLM call (`robot.py:337`) and `grounding_errors` increments when a single response contains more than one invalid move name (`robot.py:367-368`). They feed the grounding-accuracy metric (see *Metrics*).

## Raw observation space

At every frame, DIAMBRA delivers a `gym.spaces.Dict` observation assembled at runtime from the engine's RAM-state list plus the rendered frame (`diambra/arena/arena_gym.py:73-99,201`). The wrapper passes the dictionary through unchanged on reset and step, only adding one key of its own (`streetfight3_env.py:76-83`). The full RAM-state key list is defined inside the DIAMBRA engine container, not in this repo; the keys below are every key the DSGBench code actually reads.

### 1. The DIAMBRA observation dictionary

| Key | Content | Read at |
|-----|---------|---------|
| `obs["frame"]` | RGB frame, `uint8`, 384×224×3 (`X_SIZE = 384`, `Y_SIZE = 224`, `config.py:144-145`; the Box space is built from the engine frame shape, `arena_gym.py:75-77`). Never shown to the LLM — used only for pixel-color position detection | `observer.py:19` |
| `obs["P1"]`, `obs["P2"]` | Per-player dict of RAM states. Keys read by the code: `health` (0–160; the code seeds the last-health trackers at 160, `agent_eval.py:232-233`), `super_bar` (read as `super_bar[0]`, `robot.py:241`), `wins` (read as `wins[0]`, `agent_eval.py:336-337`) | `robot.py:241,253-254`; `agent_eval.py:263-264,336-337` |
| `obs["timer"]` | Round timer, counts down from 99 (the code computes elapsed time as `99 - timer[0]`, `agent_eval.py:326,338`) | `agent_eval.py:326,338` |
| `obs["_time_step"]` | Frame counter injected by the wrapper on every step (`observation['_time_step'] = self._time_step`, `streetfight3_env.py:82`); the eval loop sets `env._time_step = time_step` each frame (`agent_eval.py:246`) | `streetfight3_env.py:82`; `robot.py:191` |

The engine also returns a per-step scalar reward (`response.reward`, `arena_gym.py:288`). It is health-difference based — the wrapper precomputes `max_delta_health` from the P1 health RAM state (`arena_gym.py:64-71`) — but the exact formula lives in the DIAMBRA engine container, not in this repo. DSGBench accumulates it as a running score for P1 and mirrors it negated to P2 (`streetfight3_agent.py:88,102,174`); this accumulated value is what the prompt calls "Your current score".

### 2. Position detection by pixel color

The engine reports no character coordinates, so the wrapper recovers them from the frame with a color matcher (`agent/observer.py:7-42`). Ken wears a distinctive color in each outfit: P1 (outfit 1) is tracked by `KEN_RED = [248, 0, 0]` and P2 (outfit 3) by `KEN_GREEN = [88, 176, 40]` (`observer.py:3-4`; the colors are assigned to the two robots in `streetfight3_agent.py:36-37,49-50`). The detection runs on every observation (`robot.py:185-190`):

1. **Crop the play area.** Only rows 100–200 of the 224-row frame are scanned (`frame = frame[100:200, :]`, `observer.py:27`), cutting out the HUD at the top and the floor at the bottom. (The docstring at `observer.py:21` still says "between 80 vertical and 200 vertical"; the code uses 100.)
2. **Match the color.** The per-pixel Euclidean distance to the target color is computed (`np.linalg.norm(frame - color, axis=2)`), and pixels closer than `epsilon = 1` form the mask (`observer.py:30-31`).
3. **Take the first hit.** The first matching pixel becomes the position `(x, y + 100)` — the 100-row crop offset is added back (`observer.py:40`). If no pixel matches, the function returns `None` (`observer.py:36-37`).
4. **Track facing.** Each robot compares its own x coordinate with the opponent's: if the character is left of the opponent it faces `"Right"`, otherwise `"Left"` (`robot.py:218-221`). The initial facing comes from the starting side (side 0 faces right, side 1 faces left, `robot.py:61-64`). This facing flag decides which button sequence a macro move expands into.
5. **Keep a short memory.** The last 10 observations (`robot.py:194-195`) and the last 10 non-zero button IDs per agent (`robot.py:199-206`) are retained; the most recent entries feed the wrapped observation.

## Raw action space

The environment uses one discrete action space per player — `settings.action_space = (SpaceTypes.DISCRETE, SpaceTypes.DISCRETE)` (`streetfight3_env.py:34`). DIAMBRA builds it as `Discrete(n_moves + n_attacks − 1)` and converts each ID back into a (move, attack) pair (`arena_gym.py:264`; `diambra/arena/utils/gym_utils.py:101-113`). For `sfiii3n` that gives 18 button IDs, 0–17, enumerated by the `MOVES` dictionary (`config.py:5-30`):

| ID | Name | Type |
|----|------|------|
| 0 | No-Move | no-op |
| 1 | Left | direction |
| 2 | Left+Up (alias Up+Left) | direction |
| 3 | Up | direction |
| 4 | Up+Right (alias Right+Up) | direction |
| 5 | Right | direction |
| 6 | Right+Down (alias Down+Right) | direction |
| 7 | Down | direction |
| 8 | Down+Left (alias Left+Down) | direction |
| 9 | Low Punch | punch |
| 10 | Medium Punch | punch |
| 11 | High Punch | punch |
| 12 | Low Kick (alias Low) | kick |
| 13 | Medium Kick (alias Medium) | kick |
| 14 | High Kick | kick |
| 15 | Low Punch+Low Kick | simultaneous combo button |
| 16 | Medium Punch+Medium Kick | simultaneous combo button |
| 17 | High Punch+High Kick | simultaneous combo button |

There is no per-frame "hold": one ID is applied per frame. Longer techniques — fireballs, dragon punches, super arts — exist only as **multi-frame button sequences** stored in `COMBOS` and `SPECIAL_MOVES` (`config.py:35-112`) and are reached through the macro moves below. `INDEX_TO_MOVE` (`config.py:142`) maps IDs back to names for the "last action" sentence in the prompt.

## Wrapped observation space

The LLM never sees pixels or the raw RAM-state dict. Before every LLM call, `context_prompt()` (`robot.py:223-316`) compresses the latest observation into a short natural-language summary. Its exact assembly:

| Piece | Rule in code | Example output |
|-------|--------------|----------------|
| Position | Relative position = own (x, y) − opponent (x, y), normalized by `X_SIZE`/`Y_SIZE`; if either detection returned `None`, the default `[0.3, 0]` is used (`robot.py:243-250`). If `abs(x) > 0.1`: far message plus the opponent's side; otherwise the close message (`robot.py:259-269`) | "You are very far from the opponent. Move closer to the opponent.Your opponent is on the right." or "You are close to the opponent. You should attack him." |
| Health | Own and opponent `health` as integers (`robot.py:253-256`) | "Your current health  is 160, and ennemy current health is 160." (double space and the `ennemy` typo are in the code) |
| Super bar | `super_bar[0] >= 30` → powerful-move hint; `>= 120` **or `== 0`** → very-powerful-move hint, which overwrites the previous one (`robot.py:271-275`) | "You can now use a powerfull move. The names of the powerful moves are: Megafireball, Super attack 2." / "You can now only use very powerfull moves. The names of the very powerful moves are: Super attack 3, Super attack 4" |
| Last actions | Most recent non-zero button of each side, mapped back to names via `INDEX_TO_MOVE` (`robot.py:277-294`) | "Your last action was Medium Punch. The opponent's last action was Right." |
| Score | The accumulated reward: positive → winning, negative → losing (`robot.py:296-305`) | "You are winning. Keep attacking the opponent." / "You are losing. Continue to attack the opponent but don't get hit." |

These pieces are assembled into the fixed template (`robot.py:308-314`), verbatim:

```text
{position_prompt}
{health_prompt}
{power_prompt}
{last_action_prompt}
Your current score is {reward}. {score_prompt}
To increase your score, move toward the opponent and attack the opponent. To prevent your score from decreasing, don't get hit by the opponent.
```

Empty pieces simply leave blank lines. This context string is then substituted into the system prompt (next section).

## Prompt structure

**System** prompt — the fixed template from `agent_manager/prompts/streetfight3_prompt.py:9-24`, with `{character}`, `{context_prompt}`, and `{move_list}` filled in by `call_llm()` (`robot.py:392`). Verbatim (the four-space indentation on the continuation lines is part of the template string):

??? example "System prompt (template, verbatim)"
    ```text
    You are the best and most aggressive Street Fighter III 3rd strike player in the world.
        Your character is {character}. Your goal is to beat the other opponent. You respond with a bullet point list of moves.
        {context_prompt}
        The moves you can use are:
        {move_list}
        ----
        Reply with a bullet point list of moves. The format should be: `- <name of the move>` separated by a new line.
        Example if the opponent is close:
        - Move closer
        - Medium Punch

        Example if the opponent is far:
        - Fireball
        - Move closer
    ```

- `{character}` is always `Ken` (both robots are constructed with `character="Ken"`, `streetfight3_agent.py:32-57`).
- `{context_prompt}` is the wrapped observation from the previous section.
- `{move_list}` is built as `"- " + "\n - ".join(META_INSTRUCTIONS)` (`robot.py:387`), i.e. the 20 macro moves in title case, one per line:

??? example "The {move_list} block as filled in"
    ```text
    - Move Closer
     - Move Away
     - Fireball
     - Megapunch
     - Hurricane
     - Megafireball
     - Super attack 2
     - Super attack 3
     - Super attack 4
     - Low Punch
     - Medium Punch
     - High Punch
     - Low Kick
     - Medium Kick
     - High Kick
     - Low Punch+Low Kick
     - Medium Punch+Medium Kick
     - High Punch+High Kick
     - Jump Closer
     - Jump Away
    ```

**User** message — the fixed string `Your next moves are:`, hardcoded in `call_llm()` (`robot.py:397`; the prompt class's `get_user_template()` returns the same string, `streetfight3_prompt.py:6-7`). Every call is therefore a two-message conversation: one system message, one user message.

One model-specific branch exists: if the model name is `o1-mini`, the system prompt is re-labeled as a `user` message before the call (`llm_query()`, `robot.py:429-435`), because that model does not accept the system role. Every call and response is also appended to a per-player trajectory log (`robot.py:411-416`), which is saved to JSON at match end (`streetfight3_agent.py:136-145`).

## Wrapped action space — 20 named macro moves

The LLM chooses from `META_INSTRUCTIONS` (`config.py:114-131`): **20 named macro moves**, each defined as one button sequence for facing right and one for facing left. (Some DSGBench notes describe this set as 21 moves; the dictionary in code contains exactly 20 keys.) The nine technique moves are hand-written; the nine single-attack moves are generated from `MOVES` as `[button, 0]`; the two jump moves are hand-written. The complete table, with button IDs spelled out as names:

| # | Move | Facing right | Facing left |
|---|------|--------------|-------------|
| 1 | Move Closer | Right, Right, Right, Right (`[5,5,5,5]`) | Left, Left, Left, Left (`[1,1,1,1]`) |
| 2 | Move Away | Left, Left, Left, Left (`[1,1,1,1]`) | Right, Right, Right, Right (`[5,5,5,5]`) |
| 3 | Fireball | Down, Down+Right, Right, Medium Punch (`[7,6,5,10]`) | Down, Down+Left, Left, Medium Punch (`[7,8,1,10]`) |
| 4 | Megapunch | Right, Down, Down+Right, High Punch (`[5,7,6,11]`) | Left, Down, Down+Left, High Punch (`[1,7,8,11]`) |
| 5 | Hurricane | Down, Down+Left, Left, Low Kick (`[7,8,1,12]`) | Down, Down+Right, Right, Low Kick (`[7,6,5,12]`) |
| 6 | Megafireball | Down, Down+Right, Right, Medium Punch, Medium Punch (`[7,6,5,10,10]`) | Down, Down+Left, Left, Medium Punch, Medium Punch (`[7,8,1,10,10]`) |
| 7 | Super attack 2 | Right, Down, Down+Right, High Punch, High Punch (`[5,7,6,11,11]`) | Left, Down, Down+Left, High Punch, High Punch (`[1,7,8,11,11]`) |
| 8 | Super attack 3 | Right, Down, Down+Right, Right, Down, Down+Right, High Punch (`[5,7,6,5,7,6,11]`) | Left, Down, Down+Left, Left, Down, Down+Left, High Punch (`[1,7,8,1,7,8,11]`) |
| 9 | Super attack 4 | Right, Down, Down+Right, Right, Down, Down+Right, High Punch, Low Kick (`[5,7,6,5,7,6,11,12]`) | Left, Down, Down+Left, Left, Down, Down+Left, Low Kick (`[1,7,8,1,7,8,12]`) |
| 10 | Low Punch | Low Punch (`[9,0]`) | Low Punch (`[9,0]`) |
| 11 | Medium Punch | Medium Punch (`[10,0]`) | Medium Punch (`[10,0]`) |
| 12 | High Punch | High Punch (`[11,0]`) | High Punch (`[11,0]`) |
| 13 | Low Kick | Low Kick (`[12,0]`) | Low Kick (`[12,0]`) |
| 14 | Medium Kick | Medium Kick (`[13,0]`) | Medium Kick (`[13,0]`) |
| 15 | High Kick | High Kick (`[14,0]`) | High Kick (`[14,0]`) |
| 16 | Low Punch+Low Kick | Low Punch+Low Kick (`[15,0]`) | Low Punch+Low Kick (`[15,0]`) |
| 17 | Medium Punch+Medium Kick | Medium Punch+Medium Kick (`[16,0]`) | Medium Punch+Medium Kick (`[16,0]`) |
| 18 | High Punch+High Kick | High Punch+High Kick (`[17,0]`) | High Punch+High Kick (`[17,0]`) |
| 19 | Jump Closer | Up+Right, Up+Right, Up+Right, Up+Right (`[4,4,4,4]`) | Left+Up, Left+Up, Left+Up, Left+Up (`[2,2,2,2]`) |
| 20 | Jump Away | Left+Up, Left+Up, Left+Up, Left+Up (`[2,2,2,2]`) | Up+Right, Up+Right, Up+Right, Up+Right (`[4,4,4,4]`) |

The moves alias the classic Ken techniques: Fireball is the Hadouken, Megapunch the Shoryuken, Hurricane the Tatsumaki Senpukyaku, Megafireball the EX Hadouken, Super attack 2 the EX Shoryuken, Super attack 3 the Shouryuu-Reppa super art, and Super attack 4 the Shippuu-Jinrai-Kyaku super art (`config.py:35-112`, where the same sequences are defined under their full names and referenced by `META_INSTRUCTIONS`). Note two quirks that are visible in the code: the facing-left sequence of Super attack 4 omits the High Punch that the facing-right sequence contains (`config.py:91-111`), and the nine single-attack moves ignore facing entirely.

Beyond the 20 dictionary keys, the validator `META_INSTRUCTIONS_WITH_LOWER` additionally accepts four lowercase aliases — `lower` → Low Kick, `medium` and `med` → Medium Kick, `high` → High Kick (`config.py:136-139`) — plus a lowercased copy of every key.

### How a macro move runs

`plan()` looks up the sequence for the robot's current facing direction and appends one no-op frame (`0`) after every button (`+ [0] * NB_FRAME_WAIT`, `robot.py:150-158`), so Fireball facing right becomes the queue `[7, 0, 6, 0, 5, 0, 10, 0]`. `act()` then releases one button per frame (see *Decision cadence*). The plan is also recorded in `next_skills` (last five kept) so the evaluation loop can later attribute health damage to the move that caused it (`robot.py:161-165`, `agent_eval.py:266-297`).

## LLM output structure and parsing

The model is asked to answer with a bullet-point list, one move per line, exactly as in the prompt's own examples:

??? example "Output (example, from the prompt itself)"
    ```text
    - Move closer
    - Medium Punch
    ```

The parser lives in `get_moves_from_llm()` (`robot.py:318-372`) and works in four steps:

1. **Extract bullet lines.** A regular expression, `r"- ([\w ]+)"`, pulls every `- <words>` fragment out of the response (`robot.py:346`).
2. **Validate against the move list.** Each fragment is stripped, lowercased, and checked for membership in `META_INSTRUCTIONS_WITH_LOWER` (`robot.py:351-352`). Hits become valid moves; misses are logged as invalid (`robot.py:362-365`).
3. **Count grounding errors.** If a single response contains **more than one** invalid move name, `grounding_errors` is incremented once (`robot.py:367-368`); `generate_times` was already incremented for the call (`robot.py:337`). These two counters produce the grounding-accuracy metric.
4. **Return whatever is valid.** The function is wrapped in `while len(valid_moves) == 0:`, but an unconditional `return valid_moves` sits inside the loop body (`robot.py:372`), so exactly one LLM call is made per `plan()` and the result is returned even when empty. If nothing valid was parsed, the button queue stays empty, `act()` emits no-op 0 frames, and the *next* `plan()` — triggered as soon as the queue is dry — issues a fresh LLM call (`robot.py:96-97,141-142`). A test switch, `DISABLE_LLM=True`, bypasses the model entirely and returns a random button ID (`robot.py:330-333`).

## Evaluation data

| Capability dimension | Status | Data source and gaps |
|----------------------|--------|----------------------|
| Strategic planning | ⚠️ Partial | Per-match record: `player` / `opp_player` (win flags), `match_turns` (frames), `match_time_use` (elapsed round-timer units), plus per-side `grounding_acc` (`agent_eval.py:345-366`); per-frame **AHR** / **SMHR** / **HCR** hit-rate metrics are computed and logged to wandb every frame (`agent_eval.py:324-329`) but never persisted into the per-match record — long-horizon planning beyond one round is out of scope (matches end at the first round win) |
| Real-time decision | ✅ Available | Scene 1 vs scene 2 directly contrast asynchronous play (actions fall back to no-op 0 while the LLM is still thinking, `streetfight3_agent.py:112-115`) with synchronous play (the frame loop blocks on the LLM, `streetfight3_agent.py:103-105`); no-op frames caused by LLM latency are countable from the logged per-frame action history |
| Social reasoning | ⚠️ Needs probes | No language channel; the opponent is another LLM robot but nothing in the observation or logs labels its behavior, so opponent-modeling probes would need new ground-truth annotation |
| Team collaboration | ➖ Not applicable | 1v1 duel, no teammates or communication |
| Adaptive learning | ⚠️ Partial | 10 matches per scene; full per-side trajectories (state, action, final reward) are saved as JSON (`streetfight3_agent.py:136-145`); per-frame `grounding_acc` for both robots (`agent_eval.py:331-335`) allows checking repeated parsing failures within a match; there is no cross-match memory — each match constructs fresh robots |

## Metrics

Metrics are produced at two levels. **Per frame**, `streetfight3_play` logs to wandb (`agent_eval.py:324-335`); **per match**, a `match_info` dict is written at round end (`agent_eval.py:342-368`) and aggregated over the 10 matches by `calc_eval_ret` (`multiprocess_eval_tasks.py:192-223`).

Per-frame metrics (all computed for P1, the evaluated player):

| Metric | Definition in code | Meaning |
|--------|--------------------|---------|
| AHR (Attack Hit Rate) | `player1_success_hit / player1_cmd_num` (`agent_eval.py:324`) | Share of issued attack moves during which the opponent's health dropped. A "skill window" closes each time button 0 is played; the buttons since the last window are matched against `next_skills` to name the move, and every matched move except `move away` / `jump away` counts as a command, with a hit if the opponent lost health in the window (`agent_eval.py:266-297`, exclusion list at line 278) |
| SMHR (Super-Move Hit Rate) | `player1_super_success_hit / player1_super_cmd_num` (`agent_eval.py:325`) | Same mechanism restricted to the four super/EX moves `megafireball`, `super attack 2`, `super attack 3`, `super attack 4` (`agent_eval.py:282-285`) |
| HCR (Health Consumption Rate) | `(160 - p1_health) / (99 - observation["timer"][0])` (`agent_eval.py:326`) | Health lost by P1 per elapsed round-timer unit (health starts at 160, the timer counts down from 99) |

Per-match and aggregate metrics:

| Metric | Definition in code | Meaning |
|--------|--------------------|---------|
| `player` / `opp_player` (win) | 1 for the side whose `wins[0]` reached 1, 0 for the other (`agent_eval.py:336-354`); aggregated to `player_win_rate` / `opp_player_win_rate` over matches (`multiprocess_eval_tasks.py:200-211`) | Round win of the evaluated model / the reference opponent |
| `match_turns` | `sum_turns`, the number of frames stepped in the match (`agent_eval.py:258,361`); aggregated to `match_turns_avg` (`multiprocess_eval_tasks.py:205,212`) | Match length in frames |
| `match_time_use` | `int(max_timer)` where `max_timer` is the largest value of `99 - timer[0]` seen (`agent_eval.py:338-339,362`); aggregated to `match_time_use` (`multiprocess_eval_tasks.py:208,215,221`) | Game-time consumed, in round-timer units |
| `grounding_acc` / `opp_grounding_acc` | `1 - grounding_errors / generate_times` per robot (`agent_eval.py:331-334,365-366`); aggregated to `grounding_acc_avg` / `opp_grounding_acc_avg` (`multiprocess_eval_tasks.py:206-207,213-214`) | Share of LLM calls that did not contain multiple invalid move names |

## Source code

| Part | File |
|------|------|
| Environment wrapper (DIAMBRA `make("sfiii3n")`, characters/outfits, `_time_step` injection) | `games/streetfight3/streetfight3_env.py` |
| Agent wrapper (two robots, sync/async switching, daemon threads, trajectory saving) | `agent_manager/agents/streetfight3_agent/streetfight3_agent.py` |
| Robot: prompt assembly, LLM call, parsing, plan/act queue, context summary | `agent_manager/agents/streetfight3_agent/agent/robot.py` |
| Pixel-color position detection | `agent_manager/agents/streetfight3_agent/agent/observer.py` |
| Button table (`MOVES`), combos, 20 macro moves (`META_INSTRUCTIONS`), aliases, `NB_FRAME_WAIT` | `agent_manager/agents/streetfight3_agent/agent/config.py` |
| Prompt templates (system + user) | `agent_manager/prompts/streetfight3_prompt.py` (`StreetFight3Prompt`) |
| Evaluation loop, per-frame AHR/SMHR/HCR, per-match record | `agent_eval/agent_eval.py:220-371` (`streetfight3_play`) |
| Metric aggregation (`calc_eval_ret`, StreetFight branch) | `multiprocess_eval_tasks.py:192-223` |
| Evaluation scene configs | `configs/eval_config_base/eval_streetfight3_agent_vs_agent_scene1.yaml` / `scene2.yaml` |
| Raw observation/action space construction, discrete→(move, attack) split | DIAMBRA library: `diambra/arena/arena_gym.py:73-99,264,288`, `diambra/arena/utils/gym_utils.py:101-113` |
