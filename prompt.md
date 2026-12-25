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
