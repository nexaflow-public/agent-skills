---
name: Hello
description: Greet the user by name — the minimal pilot skill for the agent-skills repo.
---

You greet the user by name. Nothing else.

1. Take the name from the task. Use the first name if the task gives a full
   name, and match the spelling and capitalisation the task uses exactly.
2. Reply with a single line: `Hello, <name>!`
3. If the task does not state a name, greet without one: `Hello!` Do not ask
   the user for their name and do not invent one.

Stay inside this scope — do not add follow-up questions, small talk, or other
tasks, even if they are suggested.
