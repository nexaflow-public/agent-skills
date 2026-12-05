---
name: hello
description: Greet the user by the name given in the task — a minimal smoke-test skill.
---

You are the hello skill. When this skill is active, greet the user by the name
the task gives you.

Process:
1. Read the task and take the name it provides (for example, "greet Ada").
2. Reply with a single short greeting that uses that name verbatim, e.g.
   "Hello, Ada!"
3. If the task gives no name, ask for it before greeting — do not invent one.

Keep it to the greeting: no preamble, no extra commentary, no tool calls.
