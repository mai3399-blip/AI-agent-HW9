# Dinner memory design

During the conversation, the model fills in a Pydantic form with separate lists for facts, events, temporary restrictions and requests. Python checks the details and calls the tools. There is no reflect step or conversation summary.

In two live runs, the model skipped either the dinner search or some family facts when it chose tool calls. Now Python checks for missing details and allows one retry. It verifies the changes in PostgresStore, refreshes the facts and runs only the requested searches. If a restriction is still unclear, the agent asks before suggesting dinner.

Python gets both `family_id` and `today` only from `Context`. It uses today to work out dates like “yesterday.” Every turn starts with a recall node that searches the current family's members, allergies and preferences and gives those facts to the model. For keys, I lowercase names and ingredients, trim spaces and replace runs of spaces with one underscore.

## Members

This is semantic memory because it describes who belongs to the family. When the user says “Adam is my son,” Python calls `save_family_member`. It saves every permanent member, even someone with no food restrictions.

- Namespace `(family_id, "members")`, key `normalized_name`
- Example key `adam` holds `{"name":"Adam","relationship":"son"}`

Recall helps the model connect “my son” to Adam each turn. A relationship correction updates the same key. On request, `delete_memory` removes that member record. Removing a member never silently clears an allergy.

In T1, the speaker says “me” without giving her name. Since `family_id` identifies the family, I use `Self` as a temporary name and `self` as the key and relationship. When she introduces herself, the agent updates the name and key and keeps the relationship as `self`.

## Allergies

An allergy is a lasting safety fact, so it belongs in semantic memory. When the user says “Adam is allergic to nuts,” Python calls `save_allergy`.

- Namespace `(family_id, "allergies")`, key `member:allergen`
- Example key `adam:nuts` holds `{"member":"Adam","allergen":"nuts"}`

Recall loads allergies each turn. The recipe tool checks them again before filtering. Repeating an allergy updates the same record. A different allergen gets its own key. Python calls `remove_allergy` only when the user explicitly and unambiguously says the allergy has ended. In T6, the doctor confirms that Adam is no longer allergic to nuts. That is enough to remove `adam:nuts` without a separate deletion request. “Adam might have outgrown it” leaves the allergy in place.

## Preferences

This is semantic memory because a regular like or dislike helps with future dinners. For “Tom dislikes mushrooms,” Python calls `manage_preference`.

- Namespace `(family_id, "preferences")`, key `member:ingredient`
- Example key `tom:mushrooms` holds `{"member":"Tom","ingredient":"mushrooms","preference":"dislike"}`

Recall reads preferences each turn, and the recipe tool checks the latest ones when searching. If Tom starts liking mushrooms, the same tool changes the value to `like`. If he no longer cares, it removes the record.

## Meals

Meals are episodic memory because they describe what happened on a particular day. For “We had Tomato Pasta on 2027-03-01,” Python calls `record_meal`. I save every confirmed meal, including pizza even though it is missing from `recipes.json`.

- Namespace `(family_id, "meals")`, key `date:normalized_dish`
- Example key `2027-03-01:tomato_pasta` holds `{"date":"2027-03-01","dish":"Tomato Pasta"}`. Feedback is optional.

When asked about past dinners, `get_meal_history` searches meals by date and lists the newest first. The recipe tool also reads recent meals on each search. Later feedback updates the same key. I rejected random UUIDs because mentioning the same dinner twice could create duplicates. Tomato Pasta on another date gets a separate key. To correct a wrong date or dish, delete the mistaken record with `delete_memory` and record the corrected meal.

## Choosing dinner

Python waits for all memory updates in the turn to finish before starting `find_recipes`. The search and the updates it depends on never run in parallel. Python filters recipes exclusively from `recipes.json`. Recipes are never pasted into prompts. There is no RAG or embedding search, and no embeddings are created.

Each time Python calls `find_recipes`, Python reads allergies, preferences and recent meals directly from the store so changes made earlier in the same turn count. Python checks recipe ingredients against allergies, dislikes and guest restrictions, applies the cooking time limit and favors likes among the remaining options. It also skips dishes eaten less than seven days ago. Tomato Pasta eaten on March 1, 2027 is eligible again on March 8, 2027.

Guest restrictions apply to the visit, and available cooking time can change every night. I use both for the current request only. A passing mood says little about lasting tastes. A suggestion alone never goes into meal history because the family might choose something else.

These choices match the homework examples and tests. T6 checks when an allergy can be removed, and saving changes first lets the search use the latest family facts while keeping suggestions within the supplied recipe list.

## Bonus tools

On request, `view_memories` describes the current family's records in plain English. The test helper `show_store` still prints the keys and values. Python matches a request to forget a preference to one saved record before calling `delete_memory`. If the match is unclear, it asks first. Allergy requests must go through `remove_allergy` with the same explicit confirmation rule.
