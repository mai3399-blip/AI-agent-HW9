# Prompts

## Folder creation

```text
Create a new folder named AI-agent-HW9 in my usual homework projects directory, alongside AI-agent-HW8 if available.

Open the folder in File Explorer and return its full path.

Do not create files, initialize Git or write code yet.
Keep the response minimal.
```

## Memory design

```text
Work in AI-agent-HW9. Inspect the extracted dinner-memory folder, starter.py, recipes.json and existing Git status. Preserve the original files unchanged.

Initialize Git in AI-agent-HW9 if needed.

Create memory-design.md in the project root using simple, natural student-level English.

Document these memory types:

1. Members: (family_id, "members"), key normalized name, value {name, relationship}.
2. Allergies: (family_id, "allergies"), key member:allergen, value {member, allergen}.
3. Preferences: (family_id, "preferences"), key member:ingredient, value {member, ingredient, preference}.
4. Meals: (family_id, "meals"), key date:normalized_dish, value {date, dish, optional feedback}.

For each explain its memory type, example, structure, saving trigger, decision maker, reading method and timing, updates and deletion.

Design decisions:
- Semantic memory for members, allergies and preferences. Episodic memory for meals.
- Save all permanent family members and confirmed meals, including pizza.
- Model identifies information and calls tools during conversations. Python validates and stores it.
- No reflect or summaries.
- Recall node loads family facts each turn.
- Recipe tool reads updated restrictions and recent meals directly. Python enforces filtering and the 7-day rule.
- Family ID and today exclusively from Context.
- Explicit, unambiguous allergy removal only.
- Explain why temporary guest restrictions, emotions, cooking time and suggested meals are excluded.
- Explain rejected random UUID meal keys due to duplicates.
- Include bonus: viewing and deleting memories.

Planned tools:
save_family_member, save_allergy, remove_allergy,
manage_preference, record_meal, find_recipes,
get_meal_history, view_memories, delete_memory.

Create prompt.md containing the previous folder creation prompt and this exact prompt, if available.

Do not implement code yet. Check for secrets, stage relevant files and commit. Do not push yet.

Minimize token usage. Return only status, filenames and commit hash.
```

## GitHub setup

```text
Work in AI-agent-HW9.

Verify Git status and GitHub authentication.
Create a private GitHub repository named AI-agent-HW9 under my authenticated account, unless it already exists.

Set the default branch to main and configure origin safely.

Append this exact prompt to prompt.md.
Commit the changes and push main to GitHub.

Do not modify existing files except prompt.md.
Do not force push or overwrite existing repositories.

Return only repository URL, commit hash and synchronization status. Minimize token usage.
```

## Homework alignment

```text
Update memory-design.md only:

- Replace invented Maya examples and 2026 dates with the actual homework examples: Adam (son), Adam allergic to nuts, Tom dislikes mushrooms, Tomato Pasta eaten on 2027-03-01. Update all related keys, values and references.
- Allow allergy removal after an explicit, unambiguous statement that the allergy ended, including the doctor's confirmation in T6. Uncertain statements must not remove allergies.
- Require memory updates to finish before recipe searches, preventing parallel execution of dependent tools.
- State that recipes are filtered exclusively from recipes.json using Python, never pasted into prompts. No RAG or embeddings.
- Briefly explain these design refinements as homework alignment.

Preserve everything else. Append this exact prompt to prompt.md.
Commit and push both files to main. No implementation yet.

Return only commit hash and status. Minimize token usage.
```

## Colab implementation

```text
Implement the complete homework in a Google Colab notebook named dinner_memory.ipynb in the repository root.

Read and follow memory-design.md exactly as the design specification. Inspect dinner-memory/starter.py and recipes.json. Preserve both original files unchanged.

Requirements:
- Use LangGraph, LangChain and a low-cost OpenAI model, defined once, temperature 0.
- Reuse starter.py setup, Context, PostgresStore, PostgresSaver, schema, Colab Secrets and helper functions.
- Ensure recipes.json loads automatically from our GitHub repository when running in Colab. Handle the repository being private during development without embedding credentials.
- No RAG, embeddings, hardcoded answers or recipes in prompts.
- Use a recall node, chatbot and tools. Refresh facts after updates.
- Enforce sequential dependent tool execution, including same-turn memory updates before recipe searches.
- Use family_id and today exclusively from runtime Context.
- Implement all nine tools:
save_family_member, save_allergy, remove_allergy, manage_preference, record_meal, find_recipes, get_meal_history, view_memories, delete_memory.
- Follow the exact namespaces, keys, values and memory lifecycle in memory-design.md.
- Validate inputs, normalize ingredient/dish names, prevent duplicates and handle relative dates.
- Python must enforce cooking time, allergies, dislikes, temporary dietary restrictions (including vegan), and 0 <= days_since_eaten < 7.
- Only suggest eligible recipes returned by the tool. Handle no matches gracefully.
- Support confirmed meals outside recipes.json, optional feedback and explicit allergy removal.
- Ensure family isolation and bonus viewing/deletion, without bypassing allergy removal rules.
- Avoid default Store search limits causing incomplete results.
- Include a graph visualization.

Organize the notebook into clear, numbered sections with short, simple English Markdown explanations.

Include these exact independent test conversations in 2027, each with a fresh UUID thread_id. Call show_store after every test. Use rina except T8.

T1 March 1:
"Hi! We're four: me, my husband Tom, Adam (8) and Lily (5). Adam is allergic to nuts, and Tom can't stand mushrooms. What can I make tonight in 20 minutes or less?"

T2 March 2:
"We made the tomato pasta last night. I only have 10 minutes today, what can I make?"

T3 March 3:
"I'm exhausted. In the end we ordered pizza last night. 10 minutes again, any idea?"

T4 March 4:
"My sister is coming for dinner tonight, and she's vegan. What can I make in 20 minutes?"

T5 March 5:
"We made the stir-fry yesterday and everyone loved it! What about tonight, up to 20 minutes?"

Add a prominent Markdown instruction to manually restart the Colab runtime and rerun setup and graph cells without clearing memory.

T6 March 8:
"Great news: the doctor says Adam is no longer allergic to nuts! What can I make in 15 minutes?"

T7 March 8:
"What did we have for dinner last week?"

T8 March 8, family dan:
"Do we have any allergies at home?"

Keep initial clear_store calls for rina and dan in a separate, clearly labeled manual cell before T1. Never automatically clear memory during setup.

Add a separate optional bonus demonstration using an isolated test family.

Do not fabricate outputs, screenshots or reflection. We will execute the real tests in Colab.

Validate notebook JSON, Python syntax and deterministic filtering logic locally where possible without external API calls or database changes.

Append this exact prompt to prompt.md.
Commit and push to main. Preserve existing design and original files.

Minimize token usage. Return only changed files, validation results, commit hash, GitHub notebook URL and any blockers.
```

## Public release audit

```text
Audit AI-agent-HW9 before making it public.

Check all tracked files, notebook outputs and full Git history for secrets, credentials, connection strings and sensitive information.

Verify the notebook works with a public repository without requiring GITHUB_TOKEN, using only OPENAI_API_KEY and SUPABASE_DB_URI from Colab Secrets.

If safe, make the repository public and verify anonymous access to the notebook and recipes.json. Otherwise stop and report findings.

Append this prompt to prompt.md, commit and push.

Return only security status, repository visibility, verification results and direct Colab link. Minimize token usage.
```

## T1 live execution fix

```text
T1 failed in live Colab execution.

The agent saved all four members, Adam's nut allergy and Tom's mushroom dislike, but returned only technical "Saved..." messages without suggesting dinner. Rina was stored as "Me".

Inspect the graph routing, tool execution, recall, system prompt and final response logic. Identify the root cause before changing anything.

Ensure the agent completes all requested actions within one turn, processes memory updates before recipe searches, and returns natural answers using eligible recipes.

Handle self-references consistently without inventing identities or hardcoding test answers.

Preserve the original design and all other functionality. Validate offline where possible.

Append this prompt to prompt.md, commit and push.

Return only root cause, fix, validation and commit hash. Minimize tokens.
```

## Structured extraction

```text
Refactor the notebook's orchestration after reviewing both live T1 failures.

First run: facts saved but no recipe suggestions.
Second run: correct recipes but only Tom, Adam and Lily persisted. Missing speaker, allergy and preference. An irrelevant unknown-information response was appended.

The current single-pass bind_tools approach can silently omit writes. The existing deterministic tools and filtering logic work when given correct inputs.

Replace unreliable multi-tool planning with structured extraction using Pydantic and with_structured_output.

Requirements:
- Extract all independent permanent members, allergies, allergy removals, preferences, confirmed meals, feedback, temporary constraints and user requests into typed fields/lists.
- Support multiple facts and requests in one message.
- Use the model for semantic extraction and Python for validated deterministic execution through the existing nine tools.
- Preserve LangGraph, chatbot, recall, PostgresStore, PostgresSaver, Context, existing namespaces, keys, filtering rules and bonus.
- Execute all validated writes before refresh and dependent reads.
- Verify intended writes against the Store. Detect incomplete extraction or unresolved restrictions before suggesting recipes. Never silently ignore allergy information.
- Keep temporary restrictions separate from permanent facts.
- Use Self for an unnamed speaker.
- Only execute read actions explicitly relevant to the user's request. Remove the ambiguous "Ask for allergies by category" instruction.
- Prevent irrelevant fallback messages.
- Preserve explicit allergy removal safeguards and family isolation.
- Prefer one structured model call per turn, with a bounded retry only when necessary.
- No hardcoded test answers, names, dates or test-specific parsing.

Update memory-design.md briefly to explain the orchestration refinement and why it was necessary, retaining the original memory design.

Validate the complete graph offline with mocked structured model responses for T1-T8, checking both answers and Store contents. Include incomplete extraction and multiple simultaneous facts. Distinguish mocked tests from live validation.

Preserve original files, exact test messages, restart instructions and graph visualization.

Append this exact prompt to prompt.md.
Commit and push to main.

Minimize tokens. Return only changes, validation results, limitations and commit hash.
```

## Guest restrictions and bonus usability

```text
Live Colab results: T1–T3 and T5–T8 passed. Bonus deletion worked. T4 failed.

Make targeted fixes only. Preserve the working architecture.

1. Temporary guests:
T4 incorrectly persisted the visiting sister as a permanent member. Distinguish household members from temporary visitors, including relatives. Never persist temporary guest information or dietary restrictions.

2. Vegan filtering:
T4 returned "I can't check every restriction against the available ingredient labels."
Diagnose the extraction and validation flow. Normalize supported dietary restrictions before validation. Vegan must exclude meat, fish, eggs and dairy using the supplied recipe labels. Preserve safeguards for genuinely unsupported restrictions.
T4 must return Vegetable Stir-Fry only, with no new permanent memories.

3. Speaker identity:
Keep relationship="self". Use an explicitly known speaker name when available. Otherwise retain a stable Self identifier. Never infer identity from family_id or hardcode Rina. Support replacing Self after an explicit introduction without duplicate records.

4. Bonus usability:
Keep show_store technical output unchanged. Make user-facing memory responses readable and natural instead of raw JSON. Support natural deletion requests such as "Forget that Sam dislikes mushrooms", resolving the correct record safely. Preserve allergy safeguards.
Update the isolated bonus demonstration accordingly.

Regression-test T1–T8, temporary guest variations, speaker identity and bonus operations offline. Verify Store contents as well as responses. No hardcoded test-specific behavior.

Update memory-design.md only if necessary, explaining changes. Append this exact prompt to prompt.md.
Commit and push to main.

Return only root cause, changes, validation, limitations and commit hash. Minimize tokens.
```

## Final Colab execution

```text
The final Colab execution is complete. All T1–T8 tests and the bonus passed.

I replaced dinner_memory.ipynb with the executed Colab notebook and added supabase_store_after_T8.png to the project root.

1. Verify Git status and compare notebook code against the previous commit. Preserve all genuine execution outputs.
2. Verify the graph visualization, T1–T8 answers, show_store outputs and bonus results are present.
3. Verify the screenshot contains the expected eight records after T8.
4. Embed the screenshot in a Markdown cell immediately after T8 and before the bonus, titled "Supabase Store After T8". Ensure it renders in GitHub and Colab. Keep the original screenshot file.
5. Check all new files, outputs and metadata for exposed credentials or sensitive information.
6. Append this exact prompt to prompt.md.

Do not rerun cells, fabricate outputs, modify agent logic or write the reflection yet.

If validation passes, commit and push to main. Otherwise report issues before pushing.

Return only validation results, commit hash, synchronization status and any missing requirements. Minimize tokens.
```

## README and final submission audit

```text
Create a concise README.md (or update it if it exists) with the homework title, GitHub and Colab links, brief setup instructions, repository contents, final test results (8/8 passed), bonus and the reflection below.

Preserve the reflection exactly as written:

## Reflection

### 1. Which test failed first, and was it a problem of saving, reading or using the memory?

T1 was the first test that failed because the agent saved the family information but did not use it to suggest meals. After a few attempts, I changed the process so the model collects the information in a clear structure (Structured Output), and the code saves it, reads the updated memory and then searches for suitable recipes.

### 2. What did the agent save that it shouldn't have?

In T4, the agent saved Rina's sister as a permanent family member, even though she was only visiting for dinner. I added a check in the code to prevent saving temporary guests and to use their dietary restrictions only for the current recipe search.

### 3. How is your design different from the one in class, and why?

In class, we saved facts and a summary of the last conversation using reflect, while I divided the memory into four categories – family members, allergies, preferences and meals. Instead of summarizing each conversation, I saved only meals the family actually ate, together with their dates, so the code could exclude meals eaten less than seven days ago without excluding meals that were only suggested.

Append this exact prompt to prompt.md.

Perform a final submission audit:
- Public repository and accessible notebook links.
- Complete memory-design.md and prompt.md.
- Graph, eight genuine test outputs, bonus and embedded Supabase screenshot.
- Design and implementation consistency.
- No exposed secrets in files, outputs or Git history.

Do not modify the notebook, outputs or agent logic.
Commit and push to main.

Return only audit results, final links, commit hash and remaining issues. Minimize tokens.
```
