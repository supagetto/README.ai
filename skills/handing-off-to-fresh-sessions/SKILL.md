---
name: handing-off-to-fresh-sessions
description: 'Write a handoff, then load it into this same terminal after /clear. Use when the user says "hand off here", "clear and continue", or wants to continue the work in a fresh session without switching terminals.'
user-invocable: false
---
The user wants a clean context window in this same terminal without typing anything. You can't run `/clear` yourself, so write the handoff and queue it. When your turn ends, the handoff-sender hook types `/clear` into this terminal, then types a message that tells the new session to read the handoff.

1. Load the creating-handoffs skill and write the handoff. Note its absolute path, because the hook reads the marker from outside this session.

2. Queue the handoff:

   ```sh
   mkdir -p ~/.workbench/.handoffs-to-send
   echo "<handoff path>" > ~/.workbench/.handoffs-to-send/"$CLAUDE_PID"
   ```

   `CLAUDE_PID` is this terminal's Claude Code process, so the hook types only into this terminal. If `CLAUDE_PID` is empty, skip the marker.

3. Give the user the handoff path and end your turn. Make no more tool calls after writing the marker, because the hook acts only when the turn ends. Tell the user the session clears by itself in a few seconds. If it does not, they can type `/clear` and ask the new session to read the path.

Done when the marker holds the handoff path, or the user has the path to load by hand.
