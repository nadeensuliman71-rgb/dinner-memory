# Prompt for Codex

Work in this folder. It contains `starter.py`, `recipes.json` and `memory-design.md`.

Build a Google Colab notebook named `dinner-memory.ipynb`: a LangGraph agent that helps a family decide what to make for dinner and remembers them between conversations. Follow `memory-design.md` exactly for the namespaces, keys, fields, and when each memory is saved and read. If something in the design doesn't work, stop and tell me instead of changing it.

**Setup**
- Use the connection code and the helpers `ask`, `show_store` and `clear_store` from `starter.py` as they are.
- Load `OPENAI_API_KEY` and `SUPABASE_DB_URI` from Colab Secrets. Never print them or write them in the notebook.
- Write `recipes.json` from a notebook cell, so the notebook runs in a fresh session.
- Use the model `openai:gpt-6-luna`, and keep its name in one constant.

**Tools**
- `save_constraint(person, ingredient, kind)` and `remove_constraint(person, ingredient)`
- `log_dinner(dish, eaten_on)`, `forget_dinner(eaten_on)` and `get_dinners(from_date, to_date)`
- `find_recipes(max_minutes, avoid_tonight)`: filters `recipes.json` with plain Python. It reads the family's constraints and the dinners of the last 7 days from the Store by itself, and excludes them. A dish eaten exactly 7 days ago is allowed.
- The family id and today's date come from `runtime.context`. They must never be tool parameters.
- `log_dinner` turns a partial name such as "the stir-fry" into the name in the recipe list, and rejects a future date.

**Graph**
- START -> recall -> chatbot -> tools -> recall. `recall` loads all the constraints into the system prompt before every model call.
- Allow one tool call at a time, so that new facts are saved before recipes are searched.
- Do not put the recipes in the prompt. No embeddings, no RAG, and nothing that runs after the conversation.

**Tests**
- Draw the graph.
- Add one cell for each of the tests T1-T8 in the homework, each with a new random `thread_id`, followed by `show_store`.
- Put `clear_store` in its own cell before T1, and mark the place where the runtime is restarted, after T5.

Keep the code short and readable. Do not commit or push anything.

---

*The full text of `memory-design.md` is part of this prompt.*
