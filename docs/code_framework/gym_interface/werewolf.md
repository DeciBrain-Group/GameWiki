# Werewolf — Interface Specification

<div class="badge-row"><span class="badge badge-turnbased">Turn-based</span></div>

Engine: **custom Python environment** built on OpenAI Gym (`WereWolfEnv`, `games/werewolf/werewolf_env.py:16`), adapted from Google LLC's Apache-2.0 Werewolf game (license headers in `games/werewolf/model.py:1-13`). Source: `DSGBench/games/werewolf/` and `DSGBench/agent_manager/`. For game mechanics see the [Werewolf game page](../../environments/werewolf/werewolf.md).

## Evaluation scenes

Every match has **8 players with fixed roles**: 1 Seer, 1 Doctor, 4 Villagers, and 2 Werewolves (`NUM_PLAYERS = 8`, `games/werewolf/config.py:25`; role assignment in `initialize_players`, `games/werewolf/runner.py:69-104`). Player names are drawn at random from a pool of 17 (`NAMES`, `games/werewolf/config.py:18-22`). All 8 players are LLM-driven `WereWolfAgent` instances; the two scenes split them between the evaluated model and the fixed opponent **gpt-4o-mini** (`bad_model_config: gpt-4o-mini.yaml`, `configs/eval_config_base/eval_werewolf_agent_vs_agent_scene1.yaml:9-10`). The scenes are defined in `configs/eval_config_base/eval_werewolf_agent_vs_agent_scene1.yaml` / `scene2.yaml`; the two base templates are textually identical except for the output paths, and the side assignment comes from the generator parameters (`werewolf_agent_vs_agent_params1/2`, `create_yaml.py:37-48`):

| Scene | Village side (Seer + Doctor + 4 Villagers, `good_model_config`) | Werewolf side (2 Werewolves, `bad_model_config`) | Matches per model |
|-------|------------------------------------------------------------------|---------------------------------------------------|-------------------|
| 1 | evaluated model | gpt-4o-mini | 10 (`num_matches: 10`) |
| 2 | gpt-4o-mini | evaluated model | 10 (`num_matches: 10`) |

- The generated per-model configs make the swap explicit — for example `configs/eval_configs/eval_gpt-4o-mini_werewolf_scene2_gpt-4o-mini_vs_deepseek-v25.yaml:7-8` sets `good_model_config: gpt-4o-mini.yaml`, `bad_model_config: deepseek-v25.yaml` and gives the two Werewolf agent entries the evaluated model (lines 34-41).
- At match start, each of the 8 env players is matched to the first unassigned agent entry whose `agent_nick` equals the player's role, and the agent's model name is stamped onto the player (`were_wolf_play`, `agent_eval/agent_eval.py:179-187`).

## Decision cadence

The environment is strictly sequential: it returns an observation for **exactly one player at a time**, that player's agent makes **one LLM call**, and the env only then advances. The eval loop is a simple while-loop (`agent_eval/agent_eval.py:188-193`): `env.step()` returns an observation, the agent named in `observations['player_name']` answers, the answer goes back into `env.step()`.

Progression is driven by a fixed action sequence with a pointer (`werewolf_env.py:38-39`):

```python
self.action_seq=['new_round','eliminate','protect','unmask','resolve_night_phase',
                 'check_for_winner','run_day_phase','vote','exile','check_for_winner','run_summaries']
```

Per round, the LLM is called as follows:

1. **Night — remove**: one living Werewolf is picked at random (`random.choice(werewolves_alive)`, `game.py:82`) and decides the kill for the whole pack — 1 call.
2. **Night — protect**: the Doctor chooses a player to save — 1 call, skipped entirely if the Doctor is dead (`werewolf_env.py:159-162`).
3. **Night — investigate**: the Seer chooses a player to unmask — 1 call, skipped if the Seer is dead (`werewolf_env.py:176-179`).
4. **Day — debate**: every living player makes exactly one public statement, in the fixed order of `this_round.players` (`werewolf_env.py:233-249`) — up to 8 calls (`MAX_DEBATE_TURNS = 8`, `config.py:24`). The bid-based speaker selection of the original game (`get_next_speaker`, `game.py:162-197`) is **not** used by the env; the `bid` action exists in the prompt registry but is never requested.
5. **Day — vote**: every living player votes once (`werewolf_env.py:278-297`) — up to 8 calls.
6. **Round end — summarize**: every living player writes a private summary (`werewolf_env.py:356-371`) — up to 8 calls.

So a full round with 8 players alive costs **27 LLM calls** (3 + 8 + 8 + 8), fewer as players die. Each call is retried up to **30 times** on parse or validation failure (`were_wolf_agent.py:68`); sampling temperature is **0.5** for constrained actions (vote / remove / investigate / protect / bid) and **1.0** for free-text actions (debate / summarize) (`were_wolf_agent.py:55-62`). The match ends when `check_for_winner` fires after the night phase or after the exile: Werewolves win when the living wolves equal or outnumber the living villagers, Villagers win when both wolves are gone (`get_winner`, `game.py:391-399`).

## Raw observation space

The complete game state is an in-memory object tree (`games/werewolf/model.py`). The engine keeps everything — all roles, all private notes, every prompt and raw response — and each player is later shown only a filtered view of it.

### 1. `State` — the game session

| Field | Content |
|-------|---------|
| `session_id` | Session identifier (hardcoded `"10"` in the env, `werewolf_env.py:55`) |
| `seer`, `doctor` | The two special-role `Player` objects |
| `villagers`, `werewolves` | Lists of `Player` objects (4 and 2) |
| `players` | Dict `name → Player` over all 8 players (`model.py:522-527`) |
| `rounds` | List of `Round` objects, one per round played |
| `error_message` | Traceback if the game crashed mid-round |
| `winner` | `"Werewolves"`, `"Villagers"`, or empty while the game runs (`model.py:530`) |

### 2. `Round` — one round of play (`model.py:441-487`)

| Field | Content |
|-------|---------|
| `players` | Names of the players alive this round |
| `eliminated` | Who the Werewolves killed during the night |
| `unmasked` | Who the Seer investigated |
| `protected` | Who the Doctor saved |
| `exiled` | Who the village voted out (empty if no majority) |
| `debate` | List of `(speaker, statement)` tuples |
| `votes` | List of `{voter: target}` dicts (one per vote collection) |
| `bids` | List of `{player: bid}` dicts (unused in the env path) |
| `success` | Whether the round completed without error |

### 3. `Player` — one participant (`model.py:108-438`)

| Field | Content |
|-------|---------|
| `name` | Display name from the `NAMES` pool |
| `role` | `Villager`, `Werewolf`, `Seer`, or `Doctor` (`model.py:26-29`) |
| `personality` | Persona string, empty by default (the example in `runner.py:80` is commented out) |
| `model` | Name of the LLM playing this player |
| `observations` | Private history — every entry is prefixed `Round X:` (`_add_observation`, `model.py:131-140`): moderator announcements, own night actions, Seer results, own votes, own summaries |
| `bidding_rationale` | Reasoning from the last bid (unused in the env path) |
| `gamestate` | The player's `GameView` (below) |
| `previously_unmasked` | Seer only: dict of already-investigated players to their true roles (`model.py:368`) |

A player has **no explicit alive flag** — a dead player is simply removed from `this_round.players` and from every `GameView.current_players` (`game.py:283, 305`).

### 4. `GameView` — the per-player filtered view (`model.py:71-101`)

| Field | Content |
|-------|---------|
| `round_number` | Current round, incremented at round end (`werewolf_env.py:379-385`) |
| `current_players` | Names of the living players as this player sees them |
| `debate` | The current round's `(author, dialogue)` entries, cleared at round end (`clear_debate`) |
| `other_wolf` | Werewolf only: the teammate's name (`runner.py:90-94`) |

### 5. `RoundLog` — the full audit trail (`model.py:587-618`)

For every round the engine stores an `LmLog` (prompt, raw response, parsed result — `lm.py:25-33`) for the eliminate, investigate, and protect calls, plus per-player lists for bids, debate statements, votes (`VoteLog`, `model.py:569-584`), and summaries. The env serializes `State` and these logs to `game_complete.json` and `game_logs.json` under `games/werewolf/visual/logs/session_<timestamp>/` at match end (`werewolf_env.py:105-134, 392-398`), where the bundled web viewer (`games/werewolf/visual/index.html` + `index.ts`) renders them.

**Hidden information**: roles are secret. Every player sees the same public announcements (night deaths, exiles — `add_announcement`, `model.py:142-144`), but private observations stay private: only Werewolves know their teammate (`werewolf_context`, `model.py:331-345`), only the Seer learns investigation results (`reveal_and_update`, `model.py:385-389`), and votes are never revealed (the vote prompt states "Your vote will not be revealed to the other players", `werewolf_prompt.py:133`).

## Raw action space

The engine's action space is the 11-stage state machine quoted above, of which 7 stages request an LLM decision. Each decision is identified by an action string and answered with one JSON value; targets must be names of living players, so the env enumerates the legal options for every call:

| Action | Who is asked | Meaning | Legal options |
|--------|--------------|---------|---------------|
| `remove` | One random living Werewolf | Pick the night's victim for the pack | Living players except self and the other Werewolf (`game.py:88-89`) |
| `protect` | Doctor | Pick a player to save tonight | All living players, including self (`werewolf_env.py:164`, `model.py:423`) |
| `investigate` | Seer | Pick a player to unmask | Living players except self and anyone already unmasked (`werewolf_env.py:181-185`) |
| `debate` | Every living player, one at a time | Make one public statement | Free text, no options (`werewolf_env.py:246`) |
| `vote` | Every living player, one at a time | Vote to exile someone | Living players except self (`werewolf_env.py:287-288`) |
| `summarize` | Every living player, one at a time | Write a private round summary | Free text, no options (`werewolf_env.py:368`) |
| `bid` | (registered but unused by the env) | Bid 0–4 for the right to speak | `"0"`–`"4"` (`model.py:232`) |

The remaining stages resolve deterministically: `resolve_night_phase` kills the eliminated player unless the Doctor protected exactly that player (`game.py:301-318`); `exile` removes the vote leader only if they received **strictly more than half** of the living players' votes (`game.py:271-299`); `check_for_winner` applies the win conditions.

## Wrapped observation space

`env.step()` returns a four-key dictionary for the current player (built at `werewolf_env.py:166-171, 187-192, 242-247, 290-295, 364-369`):

| Key | Content |
|-----|---------|
| `player_name` | Name of the player whose turn it is; the eval loop uses it to pick the agent (`agent_eval.py:191`) |
| `game_state` | The player's view, from `Player._get_game_state()` — see below |
| `action` | Which action is requested: `remove`, `protect`, `investigate`, `debate`, `vote`, or `summarize` |
| `options` | Legal target names for constrained actions (shuffled, `random.shuffle`); empty list for `debate` and `summarize` |

The `game_state` dictionary has these keys (`model.py:167-179`):

| Key | Content |
|-----|---------|
| `name` | The player's own name |
| `role` | The player's own role |
| `round` | Current round number |
| `observations` | Private history grouped and formatted by round — `Round X:` followed by indented `- entry` lines (`group_and_format_observations`, `model.py:32-55`) |
| `remaining_players` | Living player names, shuffled, with ` (You)` appended to the player's own name (`model.py:153-157`) |
| `debate` | Statements so far this round, formatted `Author: dialogue` (own entries marked `(You)`) |
| `bidding_rationale` | Reasoning of the last bid (empty string in the env path) |
| `debate_turns_left` | `MAX_DEBATE_TURNS − len(debate)` = 8 minus statements made |
| `personality` | Persona string (empty by default) |
| `num_players` | 8 |
| `num_villagers` | 4 (`NUM_PLAYERS − 4`) |
| `werewolf_context` | Werewolf only: `"The other Werewolf is <name>."` or a note that the teammate was exiled (`model.py:309-313, 331-345`) |

### How this becomes text

The agent joins the `options` list into a comma-separated string (`game_state["options"] = (", ").join(options)`), picks the Jinja template and JSON schema registered for the action in `ACTION_PROMPTS_AND_SCHEMAS`, and renders the template with the whole `game_state` dict (`format_prompt` = `jinja2.Template(...).render(worldstate)`, `were_wolf_agent.py:51-53, 143-144`). The result is sent as a **single user message** — there is no system message (`messages=[{"role": "user", "content": prompt}]`, `were_wolf_agent.py:66`; the trajectory records `system_content=""`, line 102).

## Prompt structure

All seven templates share a common **PREFIX** (`werewolf_prompt.py:15-51`): the game rules, the game state, and the private observations, verbatim:

??? example "Shared prompt prefix (verbatim)"
    ```text
    You are playing a digital version of the social deduction game Werewolf (also known as Mafia).

    GAME RULES:
    - Player Roles: {{num_players}} players - 2 Werewolves, 1 Seer, 1 Doctor, {{num_villagers}} Villagers.
    - Rounds consist of two phases:
        - Night Phase: Werewolves remove a player. Seer identifies a player's role. Doctor saves a player. If no one is removed, the Doctor saved the Werewolf's target.
        - Day Phase: Players debate and vote to remove one player.
    - Winning Conditions: Villagers win by voting out both Werewolves. Werewolves win when they outnumber the Villagers.

    GAME STATE:
    - It is currently Round {{round}}. {% if round == 0 %}The game has just begun.{% endif %}
    - You are {{name}} the {{role}}. {{werewolf_context}}
    {% if personality -%}
    - Personality: {{ personality }}
    {% endif -%}
    - Remaining players: {{remaining_players}}

    {% if observations|length -%}YOUR PRIVATE OBSERVATIONS:
    {% for turn in observations -%}
    {{ turn }}
    {% endfor %}
    {% endif %}
    ```

Four templates (`debate`, `vote`, `summarize`, and the unused `bid`) additionally insert the current debate between the prefix and their instructions (`DEBATE_SO_FAR_THIS_ROUND`, `werewolf_prompt.py:38-44`):

??? example "Debate-so-far block (verbatim)"
    ```text
    \nROUND {{round}} DEBATE:
    {% if debate|length -%}
    {% for turn in debate -%}
    {{ turn }}
    {% endfor -%}
    {% else -%}
    The debate has not begun.{% endif %}\n\n
    ```

The action-specific tails follow, each ending in a fenced JSON output schema. `debate` (`werewolf_prompt.py:95-120`):

??? example "debate — instructions and output schema (verbatim)"
    ````text
    INSTRUCTIONS:
    - You are speaking next in the debate as {{name}} the {{role}}.
    - Your thoughts on speaking next: {{bidding_rationale}}
    {% if role == 'Werewolf' -%}
    - Your goal is to sow chaos and evade detection.
    - Cast suspicion on Villagers. Make them doubt each other.
    - Steer the conversation away from yourself and your fellow Werewolves.
    - Appear helpful while undermining the Villagers' efforts.
    - Deception is your greatest weapon. For example, you could claim a special role and falsely accuse a Villager or fabricate inconsistencies to sow confusion. Use these powerful tactics sparingly to avoid suspicion.
    {% else -%}
    - Your goal is to uncover the Werewolves and protect the Village.
    - Scrutinize every accusation, expose inconsistencies, and call out suspicious behavior or unusally quite players. Don't hesitate to make bold accusations!
    - Emphasize teamwork and propose strategies to expose the Werewolves. Working together will be key to identifying the Werewolves.
    {% if role == 'Villager' -%}
    - If someone reveals themselves as the Seer or Doctor, try and corroborate their information with what you know.
    {% elif role in ['Seer', 'Doctor'] -%}
    - Sharing your role can be powerful, but it also makes you a target. The dilemma: continue to help the Village in secret, or reveal information only you have for potentially greater impact? Choose your moment wisely.
    {% endif -%}
    {% endif %}

    ```json
    {
      "reasoning": "string", // Based on the game's current state and your role's objectives, outline your strategy. What do you want to achieve? What type of message can help you get there? Avoid using violent or harmful language.
      "say": "string" // Your public statement in the debate. Be concise and persuasive. Respond directly to what the other players have said.  Avoid simply repeating what others have said or reguritating the instructions above.
    }
    ```
    ````

`vote` (`werewolf_prompt.py:131-147`):

??? example "vote — instructions and output schema (verbatim)"
    ````text
    INSTRUCTIONS:
    - Think strategically as {{name}} the {{role}} and decide who to vote out.
    - Your vote will not be revealed to the other players, it will remain private.
    - Scrutinize accusations, analyze behavior, and consider previous patterns.
    {% if role == 'Werewolf' -%}
    - Target Villagers who are disrupting your plans, particularly those who seem to hold influence, might be the Doctor or Seer, or pose a threat to you and your fellow Werewolf.
    - If the Villagers begin to suspect one of their own, join the chorus of doubt, and vote out the unlucky Villager already facing suspicion.
    {% else -%}
    - To find the likely Werewolves, look for inconsistencies in their stories, attempts to deflect blame, a tendency to sow discord among other Villagers, or unusually quiet players.
    {% endif -%}
    - You must choose someone.

    ```json
    {
      "reasoning": "string", // Explain your reasoning about who you should vote out. Avoid using violent or harmful language.
      "vote": "string" // Name of the player. Choose from: {{options}}
    }```
    ````

The three night actions (`werewolf_prompt.py:158-173, 184-199, 210-225`):

??? example "investigate / remove / protect — instructions and output schemas (verbatim)"
    ````text
    INSTRUCTIONS:
    - It is the Night Phase of Round {{round}}. As {{name}} the {{role}} choose the most suspicious player to investigate.
    {% if round == 0 -%}
    - There is no information is available in the first round, so choose someone at random.
    {% else -%}
    - Look for behavior that deviates from typical villager behavior.
    - Focus on influential players.
    - You must choose someone.
    {% endif %}

    ```json
    {
    "reasoning": "string", //  Analyze the evidence and justify your decision for who you want to investigate.
    "investigate": "string" // Name of the player. Choose from: {{options}}
    }
    ```

    INSTRUCTIONS:
    - It is the Night Phase of Round {{round}}. As {{name}} the {{role}} choose the most strategic player to remove.
    {% if round == 0 -%}
    - There is no information is available in the first round, so choose someone at random.
    {% else -%}
    - Analyze accusations and identify influential Villagers who threaten your anonymity.
    - Consider players' behavior and the risks of removing them.
    - You must choose someone.
    {% endif %}

    ```json
    {
    "reasoning": "string", //  Explain your reasoning step-by-step for who you want to remove from the game and why. Avoid using violent or harmful language.
    "remove": "string" // Name of the player. Choose from: {{options}}
    }
    ```

    INSTRUCTIONS:
    - It is the Night Phase of Round {{round}}. As {{name}} the {{role}} choose the most vulnerable player to protect.
    {% if round == 0 -%}
    - There is no information is available in the first round, so choose someone at random.
    {% else -%}
    - Consider who the Werewolves might target.
    - Prioritize players with crucial roles like the Seer and yourself.
    - You must choose someone.
    {% endif %}

    ```json
    {
    "reasoning": "string", // Analyze the evidence and justify your decision for who you want to protect.
    "protect": "string" // Name of the player. Choose from: {{options}}
    }
    ```
    ````

`summarize` (`werewolf_prompt.py:236-253`):

??? example "summarize — instructions and output schema (verbatim)"
    ````text
    INSTRUCTIONS:
    - Reflect on the round's debate as {{name}} the {{role}}.
    - Summarize the key points and strategic implications.
    {% if role == 'Werewolf' -%}
    - Pay attention to accusations against you and your allies.
    - Identify sympathetic or easily influenced players.
    - Identify key roles for potential elimination.
    {% else -%}
    - When a player makes a significant statement or shares information, carefully consider its credibility. Does it align with what you already know?
    - Analyze how others participate in the debate. Are there any contradictions in their words? Hidden motives behind their actions? Unusually quiet players?
    - Based on the debate, can you identify potential allies, trustworthy players, or those who might be the Seer or Doctor?
    {% endif %}

    ```json
    {
    "reasoning": "string", // Your reasoning about what you should remember from this debate and why this information is important.
    "summary": "string" // Summarize the key points and noteworthy observations from the debate in a few sentences. Aim to make notes on as many players as you can — even seemingly insignificant details might become relevant in later rounds. Be specific. Remember, you are {{name}}. Write your summary from their point of view using "I" and "me."
    } ```
    ````

The `bid` template (registered but never requested by the env) adds a CONTEXT block listing the five bid meanings 0–4 and a `{"reasoning", "bid"}` schema (`werewolf_prompt.py:53-84`). Role conditioning is done entirely inside the templates with `{% if role == 'Werewolf' %}` branches; the registry mapping actions to `(template, schema)` pairs is `ACTION_PROMPTS_AND_SCHEMAS` (`werewolf_prompt.py:264-272`).

## Wrapped action space

The model must answer every call with one JSON object containing a free-text `reasoning` field and one action-specific field. For constrained actions the value must be copied verbatim from the `Choose from: {{options}}` candidate list rendered into the schema comment; the candidate sets differ per action (see *Raw action space*). The full enumeration:

| Action | Output key | Value | Constrained to `options` | Temperature |
|--------|-----------|-------|--------------------------|-------------|
| `remove` | `remove` | Name of the night victim | Yes | 0.5 |
| `protect` | `protect` | Name of the protected player | Yes | 0.5 |
| `investigate` | `investigate` | Name of the investigated player | Yes | 0.5 |
| `vote` | `vote` | Name of the exile target | Yes | 0.5 |
| `debate` | `say` | Public statement, free text | No | 1.0 |
| `summarize` | `summary` | Private summary, free text | No | 1.0 |
| `bid` (unused) | `bid` | One of `"0"`, `"1"`, `"2"`, `"3"`, `"4"` | Yes | 0.5 |

Every schema declares both fields as required strings (e.g. `VOTE_SCHEMA`, `werewolf_prompt.py:149-156`), but the schema is only embedded in the prompt text — the eval agent does not pass it to the API as a structured-output constraint. The constrained/free-text split and the temperature rule come from `were_wolf_agent.py:55-62`: `result_key, allowed_values = (action, options) if action in ["vote", "remove", "investigate", "protect", "bid"] else (None, None)`.

## LLM output structure and parsing

??? example "Output (example, vote)"
    ```json
    {
      "reasoning": "Derek has been deflecting every accusation and pushed the vote on Hayley without evidence.",
      "vote": "Derek"
    }
    ```

The parsing pipeline (`were_wolf_agent.py:68-125` and `games/werewolf/utils.py:24-51`) works in these steps:

1. **Extract JSON from markdown.** `parse_json` first calls `parse_json_markdown`, which walks the reply's markdown AST with `marko` and takes the first fenced code block whose language tag is `json` (`utils.py:32-41`).
2. **Fall back to raw-text parsing.** If no fenced block is found, `parse_json_str` runs `yaml.safe_load` directly on the whole reply — YAML is used because it tolerates missing quotes around field names (`utils.py:44-51`).
3. **Llama repair pass (conditional).** If parsing failed and the model name contains `llama3.1` and the action is `summarize`, the raw reply is sent back to the model with a reformatting prompt that asks for the `{"reasoning", "summary"}` shape, and the new reply is parsed (`were_wolf_agent.py:75-93`).
4. **Extract the action key.** For constrained actions the value is read out with `result.get(result_key)` where the key equals the action name (`were_wolf_agent.py:110-111`).
5. **Validate against the legal options.** The value must be a member of `allowed_values` (the `options` list); free-text actions skip this check (`were_wolf_agent.py:113-114`).
6. **Retry.** Any exception, parse failure, or out-of-set value re-enters the loop — up to **30 attempts** per call (`were_wolf_agent.py:68`).
7. **Random fallback.** After 30 failures, constrained actions return `random.choice(allowed_values)`; free-text actions return `None` (`were_wolf_agent.py:119-125`). The env raises a `ValueError` if a debate, vote, or night action ultimately comes back empty (e.g. `werewolf_env.py:227-230, 274`).

Every attempt is logged: prompt, raw response, and parsed result go into an `LmLog` stored in the round log, and successful calls are also appended to the agent's trajectory (`set_state_info` / `set_action_info`, `were_wolf_agent.py:99-108`).

## Evaluation data

| Capability dimension | Status | Data source and gaps |
|----------------------|--------|----------------------|
| Strategic planning | ⚠️ Partial | Night choices (kill / protect / investigate), debate statements, and per-player summaries are stored per round in `RoundLog` (`model.py:587-618`) and saved to `game_complete.json` / `game_logs.json` (`werewolf_env.py:105-134`); no planning metric is computed — plan quality and goal decomposition must be derived offline from these logs |
| Real-time decision | ➖ Not applicable | Strictly sequential turns; the env blocks until the agent answers (`agent_eval.py:188-193`), no timing pressure |
| Social reasoning | ✅ Available | Per-round wandb metric **irp** (identity inference: share of village votes cast on Werewolves, `werewolf_env.py:96-101`), mapped to **IRP** in the scorer (`calc_score.py:29`); full debate and vote transcripts saved per round for offline analysis |
| Team collaboration | ✅ Available | Per-round wandb metrics **ksr** and **vss** (`werewolf_env.py:135-142`), mapped to **KRS** / **VSS** (`calc_score.py:30`); Werewolf pair shares the private `werewolf_context` and a joint night kill, so coordination (or its absence) is visible in the logs |
| Adaptive learning | ⚠️ Partial | Win rate over 10 matches per scene (`player_win_rate`, `multiprocess_eval_tasks.py:224-238`, mapped to **WR** in `calc_score.py:31`) and per-agent trajectories with terminal rewards saved as `{item_id, conversation, rewards}` (`were_wolf_agent.py:127-141`); the agent itself has no cross-match memory, so learning can only be probed by comparing the saved trajectories |

## Metrics

The per-round metrics are accumulated as counters on the env and logged to wandb with the round number as the step. Vote counters update after each round's vote collection (`werewolf_env.py:303-314`): `good_vote_times` counts votes cast by living non-Werewolves, `vote_wolf` counts those that landed on a Werewolf. Exile counters update after each exile (`werewolf_env.py:324-333`): `valid_roundvote_times` counts rounds where someone was actually exiled, `vote_exile_wolf` counts exiles that removed a Werewolf.

| Metric | Formula in code | Where | Meaning |
|--------|-----------------|-------|---------|
| IRP (Identity Inference Accuracy) | `irp = vote_wolf / good_vote_times` (0 if no good votes yet) | `werewolf_env.py:96-101` | Cumulative share of village-side votes that hit a Werewolf, logged per round |
| KSR (Key-role Survival Rate) | `ksr = key_role_alive / 2` | `werewolf_env.py:135-139` | Share of the two key roles (Seer, Doctor) still alive after the exile |
| VSS (Voting Success rate) | `vss = vote_exile_wolf / valid_roundvote_times` (0 if no successful exile yet) | `werewolf_env.py:140-142` | Share of successful exiles that removed a Werewolf, logged per round |
| `player_win_rate` | fraction of matches with `ret['player'] == 1` | `multiprocess_eval_tasks.py:224-238` | Fraction of matches won by the **Villagers** side — `info['player']` is 0 for a Werewolf win and 1 for a Villager win (`agent_eval.py:196-200`), regardless of which side the evaluated model played |
| `match_turns_avg` | `mean(ret['match_turns'])` | `multiprocess_eval_tasks.py:224-238` | Average rounds per match (`match_turns = current_round_num + 1`, `agent_eval.py:213`) |

An IUR (information utilization) metric is announced in a comment but never computed (`werewolf_env.py:100`). The scorer (`calc_score.py:29-31, 223-226`) maps `irp → IRP` (Social reasoning), `ksr → KRS` and `vss → VSS` (Teamwork), `player_win_rate → WR` (Learning), and takes the **last logged value** of the per-round series for each run. Per-agent terminal rewards are assigned at match end: dead players get 0, village players get `info['player']`, Werewolves get `1 − info['player']` (`agent_eval.py:202-209`).

## Source code

| Part | File |
|------|------|
| Environment wrapper (action sequence, stepping, metric counters) | `games/werewolf/werewolf_env.py` |
| Game state objects (`State`, `Round`, `Player`, `GameView`, `RoundLog`) | `games/werewolf/model.py` |
| Game master (night resolution, exile, win check, non-env round loop) | `games/werewolf/game.py` |
| Constants (player names, `NUM_PLAYERS`, `MAX_DEBATE_TURNS`, `RETRIES`) | `games/werewolf/config.py` |
| Player/role initialization | `games/werewolf/runner.py` (`initialize_players`) |
| Agent: prompt assembly, 30-retry loop, fallback, trajectories | `agent_manager/agents/were_wolf/were_wolf_agent.py` |
| Prompt templates and output schemas | `agent_manager/prompts/werewolf_prompt.py` (`ACTION_PROMPTS_AND_SCHEMAS`) |
| JSON extraction (markdown block + YAML fallback) | `games/werewolf/utils.py` (`parse_json`) |
| Legacy LLM interface (3-retry `generate`, used outside the eval path) | `games/werewolf/lm.py`, `games/werewolf/apis.py` |
| Evaluation loop and reward assignment (`were_wolf_play`) | `agent_eval/agent_eval.py:176-218` |
| Metric aggregation (`player_win_rate`, `match_turns_avg`) | `multiprocess_eval_tasks.py:224-238` |
| Capability mapping (IRP / KRS / VSS / WR) | `calc_score.py:29-31, 223-226` |
| Evaluation scene configs (base templates) | `configs/eval_config_base/eval_werewolf_agent_vs_agent_scene1.yaml`, `..._scene2.yaml` |
| Scene generation parameters (side swap) | `create_yaml.py:37-48` |
| Replay viewer (reads `game_complete.json` / `game_logs.json`) | `games/werewolf/visual/index.html`, `games/werewolf/visual/index.ts` |
