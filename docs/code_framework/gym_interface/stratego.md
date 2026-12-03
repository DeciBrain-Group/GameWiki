# Stratego — Interface Specification

<div class="badge-row"><span class="badge badge-turnbased">Turn-based</span></div>

Engine: **custom Stratego implementation** — `StrategoMultiAgentEnv` (`games/stratego/stratego_multiagent_env.py:316`) on top of the Numba-JIT procedural core `StrategoProceduralEnv` (`games/stratego/game/stratego_procedural_env.py:20`, logic in `games/stratego/game/stratego_procedural_impl.py`). Source: `DSGBench/games/stratego/` and `DSGBench/agent_manager/`. For game mechanics see the [Stratego game page](../../environments/stratego/stratego.md).

## Evaluation scenes

Both scenes run the same mode (`game_mode: agent_vs_agent`): a single `StrategoAgent` plays both sides, using the evaluated model for Red (player 1) and a fixed opponent model for Blue (player −1) (`configs/eval_config_base/eval_stratego_agent_vs_agent_scene1.yaml` / `scene2.yaml`). The two scenes differ only in how Blue's opening layout is drawn:

| Scene | `game_init` | Red (player 1) layout | Blue (player −1) layout | Matches per model |
|-------|-------------|-----------------------|-------------------------|-------------------|
| 1 | `random` | `STANDARD_INITS[0]`, always | drawn at random from `STANDARD_INITS` | 10 |
| 2 | `fixed` | `STANDARD_INITS[0]`, always | `STANDARD_INITS[1]`, always | 10 |

- **Layouts** come from `get_random_human_init_fn` (`games/stratego/game/util.py:301-324`): player 1 is hard-coded to `HUMAN_INITS[0]` (line 313); `init_mode == "fixed"` selects `HUMAN_INITS[1]` for player 2 (lines 316-317), any other value samples `np.random.choice(HUMAN_INITS)` (line 319). `STANDARD_INITS` is a list of 64,920 recorded human setups collected from gravon.de (`games/stratego/game/inits/standard_human_inits.py:1-3`).
- **Board and pieces** are the standard variant `STANDARD_STRATEGO_CONFIG` (`games/stratego/game/config.py:3-23`): 10×10 board, two 2×2 lakes at (4,2), (5,2), (4,3), (5,3), (4,6), (5,6), (4,7), (5,7), 40 pieces per side (1 Spy, 8 Scouts, 5 Miners, 4 Sergeants, 4 Lieutenants, 4 Captains, 3 Majors, 2 Colonels, 1 General, 1 Marshal, 1 Flag, 6 Bombs), setup on each player's first four rows, and `max_turns: 2000` half-turns.
- **Models**: the yaml placeholder for the evaluated side is `agent_model_config: gpt-35-turbo-0125.yaml` (substituted at launch; the output path template references `${agent_model_config/0}`), the opponent is `agent_model_config_opp: gpt-4o-mini.yaml`. Both sides are prompted with `agent_prompt: StategoPrompt`, which `agent_manager/prompts/__init__.py:3` aliases to the JSON-output variant `StategoPrompt_v2`.
- **Turn order**: player 1 (Red) always moves first (`self.player = 1` at reset, `stratego_multiagent_env.py:571`).

## Decision cadence

One LLM call per attempted move, with retries on invalid output. The evaluation loop `stratego_play` (`agent_eval/agent_eval.py:860-927`) works as follows:

1. `env.reset()` builds the initial state; then each iteration of the loop calls `self.agent_list[0].step(self.env, obs)` once (line 875). One env step advances exactly one player's piece; the side to move is read from the observation dict's single key (`stratego_agent.py:47-49`).
2. Inside `step`, the agent renders the text board (`get_gameState`), then `llm_gen` issues `model.query_single_turn_gen(messages)` with a system prompt and the board as the user message (`stratego_agent.py:115-125`). Player 1 uses `self.model` (the evaluated model), player −1 uses `self.model_opp` (lines 105-114).
3. **Invalid output triggers a re-query inside the same step**: the `while True` loop in `llm_gen` (line 104) regenerates until the move string passes validation, or until 10 failed generations, at which point a random legal move is played instead (lines 177-181). So the cadence is 1 call per ply plus retries.
4. Per-step bookkeeping: after each env step, grounding accuracy for both sides is recomputed and logged to wandb (lines 887-890); the live-piece counters are refreshed and logged only on Red's turns (lines 878-886).
5. An unhandled exception inside a step (for example unparseable JSON) is caught by the loop, which retries the same ply; more than 10 consecutive errors aborts the match (lines 920-927).

## Raw observation space

The engine's internal state is a single integer array of shape `(34, 10, 10)` — 34 named layers over the board — defined by the `StateLayers` enum (`stratego_procedural_impl.py:69-96`, `NUM_STATE_LAYERS = 34` at line 109, layout documented in the module docstring, lines 16-60). Everything else (gym observation dict, text board) is derived from this array.

### 1. The 34 state layers

| Layer(s) | Name (`StateLayers`) | Content |
|----------|----------------------|---------|
| 0 | `PLAYER_1_PIECES` | Player 1's pieces, ground truth — `SP` enum values, never `UNKNOWN` |
| 1 | `PLAYER_2_PIECES` | Player 2's pieces, ground truth — `SP` enum values, never `UNKNOWN` |
| 2 | `OBSTACLES` | Lake map: 1 where a lake square is, 0 otherwise |
| 3 | `PLAYER_1_PO_PIECES` | Player 1's pieces as player 2 sees them — may contain `UNKNOWN` |
| 4 | `PLAYER_2_PO_PIECES` | Player 2's pieces as player 1 sees them — may contain `UNKNOWN` |
| 5 | `DATA` | Scalar data (turn count, game-over flags) — see subsection 3 |
| 6 | `PLAYER_1_RECENT_MOVES` | Player 1's move-tracking map for the 2-squares rule — see subsection 5 |
| 7 | `PLAYER_2_RECENT_MOVES` | Player 2's move-tracking map (same rules) |
| 8–19 | `PLAYER_1_CAPTURED_PIECE_RANGE_*` | Player 1's pieces that were captured by player 2: one layer per piece type, layer = 7 + piece type (`_get_player_1_captured_piece_layer`, lines 99-101); the value at a square counts how many pieces of that type were lost there |
| 20–31 | `PLAYER_2_CAPTURED_PIECE_RANGE_*` | Player 2's captured pieces, same scheme, layer = 19 + piece type (lines 104-106) |
| 32 | `PLAYER_1_STILL_PIECES` | Player 1's never-moved pieces (from player 2's perspective): 1 = piece here has never moved (`COULD_BE_FLAG`), 0 = has moved (`CANT_BE_FLAG`) (`StillPieces`, lines 128-133) |
| 33 | `PLAYER_2_STILL_PIECES` | Player 2's never-moved pieces, same encoding |

### 2. Piece encoding (`SP` enum)

Every piece square holds one integer from the `SP` enum (`stratego_procedural_impl.py:145-163`). Movable pieces carry their combat rank as their value; the higher value wins an attack (`_get_next_state`, lines 981-986):

| Value | Piece | Value | Piece |
|-------|-------|-------|-------|
| 0 | `NOPIECE` (empty) | 7 | `MAJOR` |
| 1 | `SPY` | 8 | `COLONEL` |
| 2 | `SCOUT` | 9 | `GENERAL` |
| 3 | `MINER` | 10 | `MARSHALL` |
| 4 | `SERGEANT` | 11 | `FLAG` (immovable) |
| 5 | `LIEUTENANT` | 12 | `BOMB` (immovable) |
| 6 | `CAPTAIN` | 13 | `UNKNOWN` (unrevealed enemy) |

### 3. Scalar data layer

Layer 5 stores game-level scalars in fixed cells (`StateData`, `stratego_procedural_impl.py:136-142`):

| Cell | Enum name | Content |
|------|-----------|---------|
| `state[5,0,0]` | `TURN_COUNT` | Half-turn counter; starts at 0 and increments by 1 with each player action (line 915) |
| `state[5,0,1]` | `GAME_OVER` | 0 = running, 1 = over |
| `state[5,0,2]` | `WINNER` | 0 = tie, 1 = player 1 won, −1 = player 2 won (meaningless while running) |
| `state[5,1,0]` | `MAX_TURNS` | Half-turn cap (2000 in the standard config) |
| `state[5,1,1]` | `ENDING_INVALID` | 1 when the game was force-tied by reaching `MAX_TURNS` (lines 1044-1047) |

### 4. Partial observability and UNKNOWN enemies

Fog of war lives in layers 3 and 4. At setup, every occupied square in the partially observable layers is set to `UNKNOWN` (13) while empty squares stay 0 (`_create_initial_state`, lines 223-231). A piece's true rank is written into the opponent's PO layer only in three situations, all inside `_get_next_state`:

1. **A Scout moves more than one square** — the long move reveals it as a Scout (`owned_po_pieces[end] = SP.SCOUT`, lines 964-966); any other single-step move keeps the piece's previous PO value (line 968).
2. **A piece wins an attack** — the attacker's true type is revealed at the destination (line 996).
3. **A defending piece wins an attack** — the defender's type is revealed to the attacker (line 999).

Additionally, every capture increments the captured-piece layers of the losing side, so both players can count which enemy (and own) piece types have been removed and where (lines 1003-1013).

### 5. Move tracking (2-squares rule)

Layers 6 and 7 implement the official "two-squares rule" against endlessly shuttling the same piece between two squares. Only the most recent move of each player is tracked; the whole map is rebuilt after every move and wiped to zeros whenever the move was an attack (lines 1015-1032). Values come from the `RecentMoves` enum (lines 112-125):

| Value | Name | Meaning |
|-------|------|---------|
| 0 | `NODATA` | No recent move touched this square |
| 1 | `JUST_CAME_FROM` | The most recently moved piece left from here |
| −1 | `JUST_ARRIVED` | The most recently moved piece now sits here |
| −2 | `JUST_ARRIVED_AND_NEXT_DOUBLE_BACK_IS_ILLEGAL` | Piece arrived here and was here two turns ago; it may not step onto a square marked 1 and return |
| −3 | `JUST_ARRIVED_AND_CANT_DOUBLE_BACK` | Piece arrived here and was here two turns ago; it may not double back again at all |

These marks remove destinations from the legal-move mask (`_get_valid_moves_as_1d_mask`, e.g. lines 559-567) and from the position-level validity check (`_is_move_valid_by_position`, lines 771-777).

### 6. The gym observation dict

`StrategoMultiAgentEnv` wraps the state in a `gym.spaces.Dict` (`stratego_multiagent_env.py:421-450`). In `agent_vs_agent` mode the observation mode is `PARTIALLY_OBSERVABLE` (lines 332-338), so the dict delivered by `reset()`/`step()` contains, for the side to move:

| Key | Space | Content |
|-----|-------|---------|
| `valid_actions_mask` | `Box(0, 1, (10, 10, 37))` | Spatial legal-move mask: 37 channels = 9 row distances up + 9 down + 9 column distances right + 9 left + 1 no-op channel (`_get_spatial_action_size`, `stratego_procedural_impl.py:257-259`; mask builder `_get_valid_moves_as_spatial_mask`, lines 399-517) |
| `partial_observation` | `Box(−1, 1, (10, 10, 67))` | The 67-channel extended partial observation (`PartiallyObservableObsLayersExtendedChannels`, `stratego_procedural_impl.py:1310-1336`): channels 0–11 own pieces one-hot by type, 12–24 own PO pieces one-hot (13 values including `UNKNOWN`), 25–37 enemy PO pieces one-hot, 38 obstacles, 39–40 recent-moves maps, 41–52 and 53–64 captured-piece counts, 65–66 still pieces (`_get_partially_observable_observation_extended_channels`, lines 1341-1401) |

**The LLM agent never consumes this dict.** `StrategoAgent.step` reads only the player key from it and then reads `env.state` directly (`stratego_agent.py:47-51`), rendering its own partial view from the ground-truth and PO layers (see *Wrapped observation space*).

## Raw action space

The engine's action is a **flat 1D index** over "source square × destination offset". With `max_possible_actions_per_start_position = rows + columns = 20` (a Scout can in principle reach any square in its row or column; the code comment notes 2 of the 20 slots are unreachable but kept for simplicity, `stratego_procedural_impl.py:166-169`), the action space size is

```text
action_size = rows * columns * (rows + columns) + 1 = 10 * 10 * 20 + 1 = 2001
```

(`_get_action_size`, lines 252-254). Encoding (`_get_action_1d_index_from_positions`, lines 262-277):

```text
index = (start_r * 10 + start_c) * 20 + end_position_offset
end_position_offset = end_r          if the row changed   (vertical move)
                    = 10 + end_c     if the column changed (horizontal move)
```

Decoding reverses this (`_get_action_positions_from_1d_index`, lines 350-383):

| Step | Formula | Meaning |
|------|---------|---------|
| 1 | `start_r = (index // 20) // 10` | Source row |
| 2 | `start_c = (index // 20) % 10` | Source column |
| 3 | `offset = index % 20` | Destination offset |
| 4 | if `offset >= 10`: `end_r = start_r`, `end_c = offset − 10` | Horizontal move to column `offset − 10` |
| 5 | else: `end_r = offset`, `end_c = start_c` | Vertical move to row `offset` |

For example, the move (3,4) → (4,4) has index `(3*10+4)*20 + 4 = 684`. The last index, 2000, is a **no-op** that is only legal when the player has no moves at all (lines 355-367, 639-640); playing it ends the game and the opponent wins (lines 919-923).

`env.step` receives `{player: 1d_index}` (`stratego_multiagent_env.py:684-717`). Two encoding details matter for the pipeline: the env's *declared* gym action space is `Discrete(∏ spatial_action_size) = Discrete(10·10·37 = 3700)` (line 385), but in `agent_vs_agent` mode `is_spatial_index=False`, so the 1D index is used directly; and for player −1 the index is re-interpreted from the player's own perspective (`get_action_1d_index_from_player_perspective`, line 714). A language model cannot emit such indices reliably and would have no way to know which are legal — hence the text wrapper below.

## Wrapped observation space

What the LLM actually sees is a plain-text rendering built per move by `get_gameState` (`stratego_agent.py:246-341`). The rendering always shows the board from Red's fixed orientation (r0 at the top); Blue's own pieces therefore appear at rows r6–r9, and Blue's chosen coordinates are flipped back and forth later (see *LLM output structure and parsing*). The message has four blocks, in order:

### `## Board State`

A 10×10 grid with a header row `,  c0 ,  c1 , … ,  c9 ` and row prefixes `r0`–`r9`; cells are joined with `, ` (lines 300-302, 315-335). Each cell is produced from three sources — the mover's ground-truth layer (`state[0]` for Red, `state[1]` for Blue), the opponent's PO layer (`state[4]` for Red, `state[3]` for Blue), and the obstacle layer `state[2]` (lines 264-265, 282, 304-313):

| Condition (checked in this order) | Cell text | Meaning |
|-----------------------------------|-----------|---------|
| Obstacle layer = 1 | `~~~~` | Lake square |
| Enemy PO value = 13 (`UNKNOWN`) | `B(#)` | Enemy piece, rank unrevealed |
| Enemy PO value in 1–12 | `B(<symbol>)` | Enemy piece whose rank has been revealed |
| Cell value = 0 | `....` | Empty square |
| Otherwise (own ground-truth value) | `R(<symbol>)` | Own piece, always fully known to its owner |

The piece symbols are fixed by `piece_dict` (lines 249-250) and match the prompt's notation table:

| Piece | Symbol | Piece | Symbol |
|-------|--------|-------|--------|
| Flag | `¶` | Captain | `5` |
| Spy | `s` | Major | `6` |
| Scout | `¹` | Colonel | `7` |
| Miner | `²` | General | `8` |
| Sergeant | `3` | Marshal | `9` |
| Lieutenant | `4` | Bomb | `o` |

### `## Valid moves`

Every legal move, one per line, generated from the engine's valid-move dictionary `_get_dict_of_valid_moves_by_position` (lines 253, 285-294; the dictionary itself at `stratego_procedural_impl.py:1404-1433`). The exact line format is

```text
<Name> 'R(<symbol>)' at position '<r>,<c>'  could move to: <x> <y>[, <x> <y> …]
```

with the words ` any of` inserted before the colon when a piece has more than one destination (lines 291-292). Piece names come from `piece_content_dict` (lines 247-248), which spells rank 10 `Marshall`. After the list, a fixed instruction line is appended (line 338):

```text
## IMPORTANT 
 The selection of 'r c' you make must choose from "position" of the **Valid moves**  ,and the 'x y' choose from "move to" of the **Valid moves**
```

### `## History moves`

Appended in `step` (lines 59-71): the mover's own last 5 moves, most recent first (item 1 is the latest move). Each entry was recorded when the move was validated and has the form `<Name> 'R(<symbol>)' at position '<r>,<c>' moved to <x> <y>` (lines 159-168; note the runtime string has no colon after `moved to`). Before any move has been made the block reads `There is no historical moves at this time`.

??? example "Board rendering (worked example embedded in the system prompt, `stratego_prompt.py:169-199` — same format as runtime output, except that runtime puts quotes around the position in Valid-moves lines and no colon after `moved to` in History lines)"
    ```text
    ## Board State:
      ,  c0 ,  c1 ,  c2 ,  c3 ,  c4 ,  c5 ,  c6 ,  c7 ,  c8 ,  c9 
    r0, R(²), R(¹), R(6), R(¹), R(¹), R(o), R(6), R(²), R(o), R(¶)
    r1, R(o), R(o), R(4), R(s), R(4), R(3), R(4), R(5), R(9), R(o)
    r2, R(3), R(¹), R(²), R(4), R(7), R(¹), R(¹), R(¹), R(6), R(¹)
    r3, R(o), ...., R(7), R(²), R(3), R(5), R(8), R(²), R(3), R(5)
    r4, ...., R(5), ~~~~, ~~~~, ...., ...., ~~~~, ~~~~, ...., ....
    r5, ...., ...., ~~~~, ~~~~, ...., ...., ~~~~, ~~~~, B(#), ....
    r6, B(#), B(#), B(#), B(#), B(#), B(#), B(#), B(#), ...., B(#)
    r7, B(#), B(#), B(#), B(#), B(#), B(#), B(#), B(#), B(#), B(#)
    r8, B(#), B(#), B(#), B(#), B(#), B(#), B(#), B(#), B(#), B(#)
    r9, B(#), B(#), B(#), B(#), B(#), B(#), B(#), B(#), B(#), B(#)

    ## Valid moves: 
    Scout 'R(¹)' at position 2,1  could move to: 3 1
    Colonel 'R(7)' at position 3,2  could move to: 3 1
    Sergeant 'R(3)' at position 3,4  could move to: 4 4
    Captain 'R(5)' at position 3,5  could move to: 4 5
    Sergeant 'R(3)' at position 3,8  could move to: 4 8
    Captain 'R(5)' at position 3,9  could move to: 4 9
    Captain 'R(5)' at position 4,1  could move to any of: 3 1, 5 1, 4 0

    ## IMPORTANT The selection of 'r c' you make must choose from "position" of the **Valid moves** ,and the 'x y' choose from "move to" of the **Valid moves**

    ## History moves: (history of the last 5 moves,The smaller the number, the closer it is to the current.)
    1. Sergeant 'R(3)' at position '2,8' moved to: 3 8
    2. Lieutenant 'R(4)' at position '3,2' moved to: 3 1
    3. Scout 'R(¹)' at position '3,4' moved to any of: 4 4
    4. Sergeant 'R(3)' at position '3,5' moved to: 4 5
    5. Scout 'R(¹)' at position '3,7' moved to: 3 8
    ```

## Prompt structure

**System** prompt — both sides use `StategoPrompt_v2` (`agent_manager/prompts/stratego_prompt.py:101-210`; the yaml name `StategoPrompt` is aliased to it in `agent_manager/prompts/__init__.py:3`). It contains, in order: the role sentence, the full Stratego rules, the piece-notation table, the answer-format instructions, and one worked example ending in the JSON output skeleton. Verbatim:

??? example "System prompt (full text, `StategoPrompt_v2.sys_prompt`)"
    ````text
    You are an expert board game player and strategist, specialized in the classic board game Stratego. Please win the game as fast as possible.  

    These are the rules for Stratego gameplay (your instructions follow at the end):
    # Stratego: Board Game Rules

    ## Overview
    - **Players:** 2
    - **Objective:** Capture the opponent's flag or trap all movable pieces of the opponent. Players start with no knowledge of their opponents' arrangement of pieces and piece ranks are only revealed when they attack or are attacked.

    ## Setup
    - **Board:** 10x10 grid.
    - **Pieces:** Each player has 40 pieces with different ranks (Marshall) being the highest, (Spy) being lowest in most cases.
    - **Placement:** Players place their pieces on their respective first four rows, hiding their ranks from the opponent.

    ## Gameplay
    1. **Turns:** Players alternate turns, moving one piece per turn.
    2. **Movement:** All pieces except Bomb, Flag and Scout move one square horizontally or vertically, not diagonally. Bombs and Flags don't move. Scouts can move any distance.
    3. **Attacks:** To attack, move your piece onto a square occupied by an opponent's piece.
    4. **Resolution:** Lower-ranked piece is removed from the board. Equal ranks result in both pieces being removed.
    5. **Special Pieces:**
       - **Bomb:** Only Miners can defuse; all other pieces lose if they attack a Bomb.
       - **Spy:** Spies can defeat the Marshal when attacking it , but loses to all other ranks.
       - **Scout:** Scouts Can move any distance of empty squares rather than just one square. Like all pieces, the Scout can not jump, move through, over or past obstructions (pieces) or obstacles (lake squares). 
    6. **Immovable Pieces:** Bombs and the Flag cannot move.
    7. **Obstruction:** Pieces can not move over other pieces or obstacles such as the lakes. Nor can pieces end their move sharing the same square.
    8. **Secrets:** Players do not know the rank of the opponent pieces (#) until they attack or are attacked, at which point their identity is revealed in the log.
    9. **Ownership:** Blue can only move Blue pieces and Red can only move Red pieces.
    10. **Coordinates:** Coordinates for each row, column are usually expressed in the format `x y` where x is the row and y is the column.

    ## Winning the Game
    - **Capture the Flag:** Win by capturing the opponent's flag.
    - **Trap All Movable Pieces:** Win if the opponent has no movable pieces left.

    ## Additional Rules
    - **Lakes:** Two 2x2 areas in the center of the board (~~) are impassable (4 2), (4 3), (4 6), (4 7) and (5 2), (5 3), (5 6), (5 7).  

    The piece notation for this format of the game is as follows: 
    Flag: ¶
    Spy: s
    Scout: ¹
    Miner: ²
    Sergeant: 3
    Lieutenant: 4
    Captain: 5
    Major: 6
    Colonel: 7
    General: 8
    Marshall: 9
    Bomb: o
    Blue opponent's unidentified pieces use: B(#)
    Columns are indicated by headers c0 to c9 and rows are labelled r0 to r9.  Each square is represented by two parts; the first character indicates side (R for Red, B for Blue) and the follow part in brackets denotes the piece rank as per the table above. 

    # Here are your instructions:
    1. Please analyze the current game state ,infer the intention of your opponent's operation, and give out your macro strategy, and select one of the valid moves available.  Opponent (Blue) pieces are marked with B# because we won't initially know their ranks.
    2. Given that current board configuration, and without making any assumptions about the opponent's pieces, please suggest a move for our side (Red).  

    ## Note: Please present your answer, without any commentary, in the form: `r c  x y` where r is the row and c is the column of the piece you are suggesting to move and x and y are the destination rows and column, respectively.
    ## IMPORTANT: Take care to analyze the specific game state the player has provided, noting your (Red) pieces locations and the valid moves and history moves  indicated.
    ## Remember the objective is the Blue flag and that it will probably be located in Blue's rear rows . 
    ## Try to suggest strategic moves with purpose and avoid shuffling pieces around unnecessarily  and/or moving them back and forth between the same positions.
    ## Remember that the Assistant can only infer Blue piece (B#) ranks from history in the log, as all are concealed (B#) during your turn.  
    ## IMPORTANT: Please win the game as fast as possible

    # Examples
    ### Example 1
    User:
        ## Board State:
          ,  c0 ,  c1 ,  c2 ,  c3 ,  c4 ,  c5 ,  c6 ,  c7 ,  c8 ,  c9 
        r0, R(²), R(¹), R(6), R(¹), R(¹), R(o), R(6), R(²), R(o), R(¶)
        r1, R(o), R(o), R(4), R(s), R(4), R(3), R(4), R(5), R(9), R(o)
        r2, R(3), R(¹), R(²), R(4), R(7), R(¹), R(¹), R(¹), R(6), R(¹)
        r3, R(o), ...., R(7), R(²), R(3), R(5), R(8), R(²), R(3), R(5)
        r4, ...., R(5), ~~~~, ~~~~, ...., ...., ~~~~, ~~~~, ...., ....
        r5, ...., ...., ~~~~, ~~~~, ...., ...., ~~~~, ~~~~, B(#), ....
        r6, B(#), B(#), B(#), B(#), B(#), B(#), B(#), B(#), ...., B(#)
        r7, B(#), B(#), B(#), B(#), B(#), B(#), B(#), B(#), B(#), B(#)
        r8, B(#), B(#), B(#), B(#), B(#), B(#), B(#), B(#), B(#), B(#)
        r9, B(#), B(#), B(#), B(#), B(#), B(#), B(#), B(#), B(#), B(#)


        ## Valid moves: 
        Scout 'R(¹)' at position 2,1  could move to: 3 1
        Colonel 'R(7)' at position 3,2  could move to: 3 1
        Sergeant 'R(3)' at position 3,4  could move to: 4 4
        Captain 'R(5)' at position 3,5  could move to: 4 5
        Sergeant 'R(3)' at position 3,8  could move to: 4 8
        Captain 'R(5)' at position 3,9  could move to: 4 9
        Captain 'R(5)' at position 4,1  could move to any of: 3 1, 5 1, 4 0
        
        ## IMPORTANT The selection of 'r c' you make must choose from "position" of the **Valid moves** ,and the 'x y' choose from "move to" of the **Valid moves**
        
        ## History moves: (history of the last 5 moves,The smaller the number, the closer it is to the current.)
        1. Sergeant 'R(3)' at position '2,8' moved to: 3 8
        2. Lieutenant 'R(4)' at position '3,2' moved to: 3 1
        3. Scout 'R(¹)' at position '3,4' moved to any of: 4 4
        4. Sergeant 'R(3)' at position '3,5' moved to: 4 5
        5. Scout 'R(¹)' at position '3,7' moved to: 3 8
        
    Your response:
    ```json
    {
      "reasoning": "string", // Explain your macro strategy and infer the intention of your opponent's operation and adjust your strategy .
      "move": "string" // the move that you choose without any commentary. Choose from Valid moves
    }
    ````

**User** prompt — exactly the text board described in *Wrapped observation space*: `## Board State` + `## Valid moves` + the `## IMPORTANT` selection rule + `## History moves` (`stratego_agent.py:115-124`). There is no few-shot dialogue in the user turn; the single worked example lives inside the system prompt above.

Two sibling prompt classes exist but are unused by the shipped configs: `StategoPrompt` (v1, plain-text `r c x y` answer, `stratego_prompt.py:1-98`) and `StategoPrompt_v3` (JSON answer but no opponent-intent instruction, lines 211-312).

## Wrapped action space — `"r c x y"` string chosen from Valid moves

The model does not number the valid moves; it selects one by **copying its coordinate string**. Every legal move is enumerated in the `## Valid moves` block (one line per source piece, all destinations of that piece on the same line), and the appended `## IMPORTANT` line states that `r c` must be the "position" of a Valid-moves entry and `x y` one of its "move to" destinations (`stratego_agent.py:285-294, 338`). The answer format demanded by the system prompt is `r c  x y` — four single-digit coordinates separated by spaces, exactly 7 characters, for example `4 1 5 1` (move the piece at row 4, column 1 to row 5, column 1).

Because both sides see the board from Red's fixed orientation, Blue answers in absolute board coordinates as well; the coordinate flip needed by the env's perspective logic is applied afterwards in code (see below), never by the model.

## LLM output structure and parsing

The model is expected to answer with one JSON block containing a free-text `reasoning` field (macro strategy plus inferred opponent intention) and a `move` field holding the 7-character coordinate string:

??? example "Output (expected format)"
    ```json
    {
      "reasoning": "string", // Explain your macro strategy and infer the intention of your opponent's operation and adjust your strategy .
      "move": "string" // the move that you choose without any commentary. Choose from Valid moves
    }
    ```

Parsing and validation run inside `llm_gen` (`stratego_agent.py:101-203`) in six steps:

1. **Extract the JSON block.** `parse_json` first runs `marko.parse` over the raw response and takes the first fenced block whose language tag is `json` (case-insensitive) (`parse_json_markdown`, lines 355-364). If no such block exists, the whole response text is fed to `yaml.safe_load`, which also tolerates unquoted field names (`parse_json_str`, lines 367-374). If both fail, `parse_json` returns `None`, the subsequent `['move']` access raises, and the evaluation loop retries the whole ply (up to 10 consecutive errors, `agent_eval.py:920-927`).
2. **llama3.1:70b special case.** If the model name contains `llama3.1:70b`, a second LLM call first reformats the raw response into the JSON schema, and the reformatted text is parsed instead (lines 126-141).
3. **Normalize the move string.** Double spaces and newlines are stripped from the `move` value (lines 149-150).
4. **Strict 7-character check.** The string must be exactly 7 characters long — `r`, space, `c`, space, `x`, space, `y` (line 155). A wrong-length answer records a grounding error and re-queries **without** incrementing the retry counter (lines 183-185), so this failure mode loops without the cap below.
5. **Legality check.** The key `"r,c"` must exist in the valid-move dictionary and `[x, y]` must be one of its destinations (lines 156-157). On success the move is appended to the mover's 5-entry history (lines 159-168). On failure the agent records a grounding error, sleeps 1 s, and re-queries; after more than 3 failed generations it sleeps 10 s per attempt; after **≥ 10** failed generations it gives up and plays `random_choice(valid_move)` — a uniformly random legal move (lines 170-182, `random_choice` at 233-237). The warning logged there says "more than 50 times", which is a stale message; the actual threshold is 10.
6. **Index conversion and perspective flip.** The accepted string becomes `[r, c, x, y]`; for player −1 every coordinate is flipped as `9 − t` (lines 189-192) so the env's player-perspective re-flip (`stratego_multiagent_env.py:714`) restores absolute coordinates. `step` then converts the positions to the flat 1D index via `get_action_1d_index_from_positions` and returns `{player: index}` for `env.step` (`stratego_agent.py:85-87`).

Every accepted (state, action) pair and the final reward are also appended to a per-match trajectory and saved as JSON for both roles at match end (`stratego_agent.py:195-232`, `agent_eval.py:902-905`).

## Evaluation data

| Capability dimension | Status | Data source and gaps |
|----------------------|--------|----------------------|
| Strategic planning | ✅ Available | Per-match win/loss for both sides (`player`, `opp_player`) and `match_turns` (`agent_eval.py:891-907`); per-match and per-step live-piece counters — `match_live_pieces_rate`, `match_live_pieces_score`, `match_critical_live_pieces_rate` and the three `opp_` counterparts (`agent_eval.py:910-915`, `stratego_agent.py:205-214, 264-279`) — give a material-balance curve over the game; explicit plan or goal annotation does not exist |
| Real-time decision | ➖ Not applicable | Turn-based; one blocking LLM call per ply, no timing pressure |
| Social reasoning | ⚠️ Needs probes | No dialogue; the system prompt requires the model to infer the opponent's intention in the `reasoning` field, and hidden enemy ranks are logged as ground truth in state layers 0/1, so probes could score rank predictions — but no such probe or score exists in the code |
| Team collaboration | ➖ Not applicable | 1v1, no teammates or communication |
| Adaptive learning | ⚠️ Partial | 10 matches per scene with per-side JSON trajectories (`save_trajectory`, `stratego_agent.py:223-232`); within a match the model sees its own last 5 moves and grounding accuracy is logged per side, so repeated format failures are measurable; there is no cross-match memory |

## Metrics

Per-match values are assembled in `stratego_play` (`agent_eval/agent_eval.py:860-927`), passed through `HistoryTracker.extract_match_info`, which for Stratego simply stores the info dict (`agent_eval.py:1193-1196`), and averaged over the scene's matches by `calc_eval_ret` (`multiprocess_eval_tasks.py:148-191`), which logs the averages to wandb.

| Metric | Definition in code | Meaning |
|--------|--------------------|---------|
| `player_win_rate` | Fraction of matches with `info['player'] == 1` (`multiprocess_eval_tasks.py:160-161, 172`); `info['player']` is 1 iff `rew[1] > rew[-1]` at game end (`agent_eval.py:892-894`) | Matches won by the evaluated model (Red) |
| `opp_player_win_rate` | Fraction with `info['opp_player'] == 1` (`multiprocess_eval_tasks.py:162-163, 173`); set when `rew[-1] > rew[1]` (`agent_eval.py:895-897`) | Matches won by the opponent model (Blue); a tie or an invalid ending (`max_turns` reached → rewards 0/0, `stratego_multiagent_env.py:805-810`) counts as a win for neither side |
| `match_turns_avg` | Mean of `match_turns = sum_turns`, the number of env steps (plies) in the match (`agent_eval.py:889, 907`; averaged at `multiprocess_eval_tasks.py:164, 174`) | Game length in half-turns |
| `grounding_acc` / `grounding_acc_avg` | Per match: `1 − grounding_errors / generate_times` (`agent_eval.py:887`), where `generate_times` counts every LLM response and `grounding_errors` every response that failed the 7-character or legality check (`stratego_agent.py:89-99, 153, 172, 185`); averaged over matches (`multiprocess_eval_tasks.py:165, 175`) | Share of Red's LLM responses that were directly playable |
| `opp_grounding_acc` / `opp_grounding_acc_avg` | Same formula with the `opp_` counters (`agent_eval.py:888`, `multiprocess_eval_tasks.py:166, 176`) | Share of Blue's responses that were directly playable |
| `match_live_pieces_rate_avg` | Per match `live_pieces_num / 40` (`stratego_agent.py:207`), where `live_pieces_num` counts nonzero squares in the side's ground-truth layer (line 266); value snapshotted at match end (`agent_eval.py:910`) and averaged (`multiprocess_eval_tasks.py:167, 177`) | Fraction of Red's 40 pieces still alive at game end |
| `match_live_pieces_score_avg` | Per match `sum of SP values of pieces with rank 1–10` (`stratego_agent.py:268`; Flag 11 and Bomb 12 excluded), maximum 148 for a full army; snapshotted at `agent_eval.py:911`, averaged at `multiprocess_eval_tasks.py:168, 178` | Material value of Red's surviving movable pieces |
| `match_critical_live_pieces_rate` | Per match `critical_live_pieces_num / 4` (`stratego_agent.py:209`), where the counter sums pieces with SP value 8–10 — Colonel, General, Marshal (line 267; 2 + 1 + 1 = 4 such pieces); snapshotted at `agent_eval.py:912` | Fraction of Red's four highest-ranking pieces still alive. **Stored per match but not aggregated** by `calc_eval_ret` |
| `match_opp_live_pieces_rate_avg`, `match_opp_live_pieces_score_avg` | The Blue counterparts (`stratego_agent.py:210-211, 269-271`; `agent_eval.py:913-914`; `multiprocess_eval_tasks.py:169-170, 179-180`) | Blue's survival and material metrics; `match_opp_critical_live_pieces_rate` is likewise stored but not aggregated |

Per-step wandb logs during a match: the six `pieces_state` values after every Red move (`agent_eval.py:878-886`), and `grounding_acc` plus `opp_grounding_errors_rate` after every ply (line 890) — note the second key is misleadingly named: it stores the opponent's grounding *accuracy* (`opp_grounding_acc`), not an error rate.

The underlying game reward comes from `_get_game_ended` (`stratego_procedural_impl.py:837-845`): +1 / −1 for a win/loss, 1e-4 for a genuine tie, and rewards 0/0 when the ending is invalid (turn cap reached, `stratego_multiagent_env.py:805-810`).

## Source code

| Part | File |
|------|------|
| Environment wrapper (observation dict, step, rewards) | `games/stratego/stratego_multiagent_env.py` |
| Board state, action encoding, move rules (Numba core) | `games/stratego/game/stratego_procedural_impl.py` (facade: `games/stratego/game/stratego_procedural_env.py`) |
| Board / piece-count configs (`STANDARD_STRATEGO_CONFIG`) | `games/stratego/game/config.py` |
| Initial layouts (`get_random_human_init_fn`, `STANDARD_INITS`) | `games/stratego/game/util.py`, `games/stratego/game/inits/standard_human_inits.py` |
| Agent: text rendering (`get_gameState`), parsing, retry, grounding counters | `agent_manager/agents/stratego_agent/stratego_agent.py` |
| Prompt (`StategoPrompt_v2`; v1/v3 unused) | `agent_manager/prompts/stratego_prompt.py` (alias in `agent_manager/prompts/__init__.py:3`) |
| Agent/model wiring (`load_agent`) | `utils/utils.py:39-75` |
| Evaluation loop (`stratego_play`) | `agent_eval/agent_eval.py:860-927` |
| Metric accumulation (`extract_match_info`) | `agent_eval/agent_eval.py:1193-1196` |
| Metric aggregation (`calc_eval_ret`) | `multiprocess_eval_tasks.py:148-191` |
| Evaluation scene configs | `configs/eval_config_base/eval_stratego_agent_vs_agent_scene1.yaml`, `eval_stratego_agent_vs_agent_scene2.yaml` |
