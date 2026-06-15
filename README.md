# Agent Selma – Mission OpenClaw

**▶ [Play it now](https://gkvoelkl.github.io/agentselma-game/)**

<img src="screen.png" alt="Agent Selma title screen" width="320">

A touch-friendly homage to the C64 classic *Elevator Action*, set inside the
OpenClaw architecture: drones land on the roof (channels), the gateway and the
PI framework occupy the floors below, and the chat model waits on the ground
floor.

**Mission:** Find the context documents hidden behind the red doors, query the
chat model (GF), and deliver the answer back up to the roof – while dodging
(or debugging!) the bugs. The game runs across **8 levels** of rising
difficulty.

## Related projects
- [OpenClaw](https://github.com/openclaw/openclaw) – the architecture this game
  is set inside.
- [python-selma](https://github.com/gkvoelkl/python-selma) – Selma in Python.
- [python-selmakit](https://github.com/gkvoelkl/python-selmakit) – toolkit
  companion to python-selma.

## Controls
| Action | Touch | Keyboard |
|---|---|---|
| Walk left / right | ◀ ▶ | ← → |
| Ride elevator, open doors, use terminal | ▲ ▼ | ↑ ↓ |
| Fire a patch to debug a bug | FIX | Space or X |
| Pause | ⏸ | P or Esc |
| Toggle sound | 🔊 | M |

The left elevator serves roof–3F, the right one 3F–GF: change at 3F.

## Difficulty curve
- **Token budget** (context window) shrinks each level – run out and it's
  *context overflow*.
- **Bugs** grow in number and speed; fixed bugs return as *regressions*.
- **Channel routing** (level 3+): the chat model tells you which drone
  (WhatsApp, Telegram, Web, Terminal) requested the answer – deliver to the
  wrong one and it costs a life.
- **Prompt-injection hunters** (level 5+): magenta agents that actively chase
  you and take two patches to neutralise.
- Lives carry between levels, with a bonus life every two levels.

## Play
Single self-contained HTML file, no build step. Open `index.html` or play it
via GitHub Pages.

