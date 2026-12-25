# AI Agents Homework 9 — What's for Dinner?

[GitHub repository](https://github.com/mai3399-blip/AI-agent-HW9) · [Open in Google Colab](https://colab.research.google.com/github/mai3399-blip/AI-agent-HW9/blob/main/dinner_memory.ipynb)

This dinner helper remembers family preferences, allergies and past meals. It suggests recipes that fit tonight’s time limit and guest restrictions, skipping dishes the family ate less than seven days ago.

## Run in Colab

1. Add `OPENAI_API_KEY` and `SUPABASE_DB_URI` (Supabase Session pooler connection string) to Colab Secrets and enable notebook access.
2. Run sections 1–6. For a fresh test run only, use section 7 to clear the test families’ records. Run T1–T5.
3. Restart the session, rerun sections 1–6 without clearing memory, then run T6–T8 and the optional bonus.

## Repository contents

- [Executed notebook](dinner_memory.ipynb) with the graph, test conversations and Store outputs
- [Memory design](memory-design.md) and [prompt history](prompt.md)
- Original [starter code](dinner-memory/starter.py) and [recipes](dinner-memory/recipes.json)
- [Supabase screenshot after T8](supabase_store_after_T8.png)

## Final results

**8/8 tests passed** in Colab, including memory persistence after restart and separation between families. The Store held four members, one preference and three meals after T8.

**Bonus passed.** An isolated test family viewed a saved preference, asked the agent to forget it and confirmed it was gone.

## Reflection

### 1. Which test failed first, and was it a problem of saving, reading or using the memory?

T1 was the first test that failed because the agent saved the family information but did not use it to suggest meals. After a few attempts, I changed the process so the model collects the information in a clear structure (Structured Output), and the code saves it, reads the updated memory and then searches for suitable recipes.

### 2. What did the agent save that it shouldn't have?

In T4, the agent saved Rina's sister as a permanent family member, even though she was only visiting for dinner. I added a check in the code to prevent saving temporary guests and to use their dietary restrictions only for the current recipe search.

### 3. How is your design different from the one in class, and why?

In class, we saved facts and a summary of the last conversation using reflect, while I divided the memory into four categories – family members, allergies, preferences and meals. Instead of summarizing each conversation, I saved only meals the family actually ate, together with their dates, so the code could exclude meals eaten less than seven days ago without excluding meals that were only suggested.
