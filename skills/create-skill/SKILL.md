---
name: create-skill
description: >
  Create a new Copilot skill (SKILL.md) from a workflow the user just performed
  or described. Captures the procedure, reference data, tool quirks, and
  conventions so the agent can replay it without re-learning.
---
# Create a Copilot Skill
Use this when the user asks to save a workflow, procedure, or learned pattern as
a reusable skill.
## Skill File Structure
A skill is a single `SKILL.md` file inside a named folder:
```
<location>/skills/<skill-name>/SKILL.md
```
### Installation Locations
| Location | Scope | Path |
|----------|-------|------|
| **Local (user)** | All workspaces | `~/.copilot/skills/<name>/SKILL.md` |
| **Repo** | Anyone cloning the repo | `<repo>/skills/<name>/SKILL.md` |
| **Both** | Install in repo AND copy to local | Do both |
### YAML Frontmatter (Required)
```yaml
---
name: kebab-case-name
description: >
  1-3 sentence description of WHEN to use this skill.
  Start with a verb. Mention trigger phrases the user might say.
  This text appears in the skills list and is used for matching.
---
```
**Rules:**
- `name` must match the folder name
- `description` must clearly state the trigger conditions (when to invoke)
- Use `>` for multi-line descriptions (YAML folded scalar)
- No other frontmatter fields needed
### Body Structure
```markdown
# [Title — action-oriented]
[1-2 line summary of what and when.]
## Prerequisites
[Tools, access, files needed]
## Reference Data
[IDs, URLs, constants, lookup tables — anything the agent needs
 to avoid searching for it every time]
## Procedure
### Step 1: [Verb phrase]
[Instructions with code examples, tool call patterns, etc.]
### Step 2: ...
## Important Notes
[API quirks, gotchas, things that failed and the fix]
```
## Procedure
### Step 1: Identify What to Capture
Ask yourself (or the user):
- What workflow was just performed?
- What reference data was discovered (IDs, URLs, field names)?
- What tool quirks or API gotchas were encountered?
- What's the step-by-step procedure to replay this?
### Step 2: Choose a Name
- Use `kebab-case`, 2-3 words max
- Name should be recognizable: `jira-reconcile`, `pull-all`, `nuget-version-query`
- Avoid generic names like `helper` or `utility`
### Step 3: Write the Description
The description is the most important part — it determines whether the skill gets
invoked. Include:
- **What** the skill does (verb phrase)
- **When** to use it (trigger conditions)
- **Key nouns** the user might mention
Good: `Reconcile JIRA epic stories and subtasks against milestone documentation
files. Use when milestone files have been added/changed and JIRA needs to be
synced.`
Bad: `Helps with JIRA stuff.`
### Step 4: Write the Body
Follow these conventions from existing skills:
1. **Reference Data tables** — put IDs, URLs, account mappings in tables so the
   agent doesn't have to search for them each time
2. **Procedure steps** — numbered, with tool call examples where helpful
3. **Important Notes** — capture API quirks, transition ID gotchas, parameter
   name mismatches, workflow constraints
4. **Keep it actionable** — every section should help the agent DO something,
   not just understand something
### Step 5: Install
**Repo install:**
```powershell
# Creates: <repo>/skills/<name>/SKILL.md
New-Item -ItemType Directory -Path "<repo>/skills/<name>" -Force
# Then create the file with create_file tool
```
**Local install:**
```powershell
New-Item -ItemType Directory -Path "$HOME/.copilot/skills/<name>" -Force
Copy-Item "<source>/SKILL.md" "$HOME/.copilot/skills/<name>/SKILL.md" -Force
```
**Both:** Do repo first, then copy to local.
### Step 6: Verify
After creating, confirm the skill appears in the skills list by checking that
the frontmatter `name` and `description` are well-formed. The skill becomes
available immediately — no restart needed.
## Quality Checklist
- [ ] Folder name matches `name` in frontmatter
- [ ] Description starts with a verb and states when to invoke
- [ ] Reference data is in tables (not buried in prose)
- [ ] Procedure steps are numbered and actionable
- [ ] API/tool quirks section captures lessons learned
- [ ] No secrets or credentials in the file
