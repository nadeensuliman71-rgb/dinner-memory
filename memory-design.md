# Memory design: What's for Dinner?

The agent keeps two kinds of long-term memory: **food constraints** (what is true about the family until it changes) and **dinners** (what happened on a date). Everything else stays in the conversation.

## 1. Food constraints (semantic memory: facts)

| Question | Answer |
|---|---|
| What is it? | An allergy or a dislike of one family member. Example: "Adam is allergic to nuts." |
| Structure | Namespace: `(family_id, "constraints")`<br>Key: `person-ingredient`, for example `adam-nuts`<br>Value: `{"person": "Adam", "ingredient": "nuts", "kind": "allergy", "said_on": "2027-03-01"}`<br>`kind` is `allergy` or `dislike` |
| When is it saved? | When the user says that a family member has an allergy or a dislike. The model decides, by calling the tool `save_constraint`. A guest's diet is not saved. |
| When is it read? | In two places. The `recall` node reads all constraints before every model call, so the agent can talk about them. The tool `find_recipes` reads them again by itself, so the filter does not depend on the model. |
| What happens when it changes? | Saving the same person and ingredient again replaces the old value. When the user says explicitly that a constraint is no longer true, the model calls `remove_constraint` and the item is deleted. A dislike never replaces an allergy: the code refuses. |

## 2. Dinners (episodic memory: events)

| Question | Answer |
|---|---|
| What is it? | One dinner that the family really ate. Example: "We made the tomato pasta last night." |
| Structure | Namespace: `(family_id, "dinners")`<br>Key: the date of the dinner, for example `2027-03-01`<br>Value: `{"dish": "Tomato Pasta", "in_recipes": true}` |
| When is it saved? | Only when the user says that they ate it. The model decides, by calling the tool `log_dinner`. A suggestion is never saved. Food that is not in the recipe list, such as pizza, is saved with `in_recipes: false`, because it is part of the history. |
| When is it read? | Only when it is needed, by a tool. `find_recipes` reads the last 7 days (today and the 6 days before) to exclude repeats. `get_dinners` answers questions such as "What did we have last week?" |
| What happens when it changes? | There is one dinner per date, so a correction ("actually it was pizza") replaces the old value. Dinners on other dates stay next to each other. A dinner logged by mistake can be deleted with `forget_dinner`. |

## 3. Who does what

| Decision | Who | Why |
|---|---|---|
| Which family | The code, from the context | The model must not be able to open Dan's memories or Rina's |
| What the user meant ("last night", "she's vegan") | The model | It requires understanding language |
| Excluding allergies, dislikes and recent dinners | The code, inside `find_recipes` | It must happen every time, even if the model forgets |
| Excluding what a guest doesn't eat | The model passes it to `find_recipes` in `avoid_tonight` | It is true for one evening, so it is not in the Store |

Nothing runs after the conversation ends. Constraints and dinners are both stated explicitly, so they can be saved immediately. There is no need for a summary like `reflect` in class.

## 4. What is not saved

1. **What the agent suggested.** Rina decides. If the omelette were saved as a dinner on March 2, it would be wrongly blocked on March 3.
2. **A guest's diet** ("my sister is vegan"). It is one evening, not a rule for the family.
3. **Passing states and limits** ("I'm exhausted", "I only have 10 minutes"). They are not true tomorrow.
4. **The family list and the children's ages.** Nothing in the agent uses them, and they are personal details of children. The names that matter are already in the constraints.
5. **"Everyone loved it."** One comment is not a stable preference, and no rule uses it yet. If the family makes a dish many times, that can be counted from the dinners.

## 5. An alternative I rejected

**Free-text facts with random keys, as in class:** `{"text": "Adam is allergic to nuts"}`.

- Saying it twice would create two items. When the allergy ends, the model might delete one and leave the other.
- The code cannot filter recipes by a free sentence, so the model would have to remember to exclude nuts on every call. One mistake is dangerous.
- A dinner logged twice would appear as two dinners.

With keys that have a meaning, a second save replaces the first, and the code can use the fields.

## 6. Limits I know about

- The filter knows only the ingredients that are tagged in `recipes.json`. For an allergy to something else, such as sesame, the tool saves it and tells the agent to warn the user that recipes can't be checked for it.
- One clear message is enough to delete an allergy. In a real product I would ask for a confirmation first.
- A dinner is one dish per date.
