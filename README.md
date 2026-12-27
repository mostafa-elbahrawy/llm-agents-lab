# llm-agents-lab

Building LLM agents from scratch, in order, one working build at a time. No framework until the plain version works, and no claim of "it works" until a test says so.

## The plan

- [ ] **1. Call the model from my own code** — a request, a response, and valid JSON out of a schema I define.
- [ ] **2. Give it one tool** — the model asks for a function call, my code runs it, the result goes back.
- [ ] **3. Close the loop** — the agent runs tool calls in a loop with a hard step limit, and stops cleanly.
- [ ] **4. Retrieval with citations** — answers grounded in my own documents, every claim pointing at the chunk it came from.
- [ ] **5. Evaluate it** — a twenty-case golden set, plus token and step budgets, so a change can be judged instead of felt.

Deliberately not in scope yet: fine-tuning, and any multi-agent framework.

## Why in this order

Each build is the smallest thing that can fail on its own. Build 3 is where most agent demos stall, so it gets its own step and its own tests.

## Layout

```
builds/     one directory per build, each runnable on its own
notes/      what broke, what I changed, what I would do differently
```
