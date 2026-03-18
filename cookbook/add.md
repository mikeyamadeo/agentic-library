# Add a New Entry to the Library

## Context
Register a new skill, agent, prompt, or plugin in the library catalog.

## Input
The user provides: name, description, source, and optionally type and dependencies.

## Steps

### 1. Sync the Library Repo
Pull the latest changes before modifying:
```bash
cd <LIBRARY_SKILL_DIR>
git pull
```

### 2. Determine the Type
Figure out the type from the user's prompt or the source path:
- If the user says "plugin" → type is `plugin`
- If the source is a local directory containing `.claude-plugin/plugin.json` → type is `plugin`
- If the source is a GitHub `/tree/` URL → ask the user: "This is a directory URL — is this a plugin?" (a `/tree/` URL is a hint, not definitive — the directory might not be a plugin)
- If the source path contains `SKILL.md` or user says "skill" → type is `skill`
- If the source path contains `AGENT.md` or user says "agent" → type is `agent`
- If user says "prompt" → type is `prompt`
- If ambiguous, ask the user

### 3. Validate the Source
- **Local path**: Verify the file exists at the given path
- **GitHub URL**: Verify the URL is well-formed (matches browser or raw URL patterns)
- For skills/agents/prompts: confirm the source points to a specific file, not a directory
- For plugins: confirm the source points to a directory containing `.claude-plugin/plugin.json`
  - **Local path**: verify the directory exists and contains `.claude-plugin/plugin.json`
  - **GitHub URL**: verify it uses `/tree/` format (not `/blob/`)

### 4. Parse Dependencies
Detect dependencies by looking through the skill/agent/prompt files, format them as typed references:
- `skill:name`, `agent:name`, `prompt:name`, `plugin:name`
- Verify each dependency already exists in `library.yaml` if or warn the user
  - If they don't exist add them to `library.yaml` first. If those files have dependencies, add them recursively.
  - You can detect these sometimes by looking at the frontmatter, and then in the file content look for `/<prompt|agent|skill>:name` references. If you're not sure, ask the user the user if they have any dependencies.

### 5. Add the Entry to library.yaml
Read `library.yaml`, add the new entry under the correct section:

```yaml
# Under library.skills, library.agents, library.prompts, or library.plugins
- name: <name>
  description: <description>
  source: <source>
  requires: [<typed:refs>]  # omit if no dependencies
```

**YAML formatting rules:**
- 2-space indentation
- List items use `- ` prefix
- Properties are indented under the list item
- Keep entries alphabetically sorted by name within each section
- For skills reference the `.../<skill-name>/SKILL.md` file,
- For agents reference the `.../<agent name>.md` file,
- For prompts reference the `.../<prompt name>.md` file (installed to `.claude/commands/`),
- For plugins, reference the directory path (local path or GitHub `/tree/` URL)
- Add plugin entries under `library.plugins`
- Remember we'll be adding a absolute path or a github url (https or ssh)

### 5.5. Auto-Inspect (plugins only)

**For local sources:** inspect the plugin directory and report a summary:
- Read `.claude-plugin/plugin.json` for name and description
- Count subdirectories in `skills/`, `commands/`, `agents/` if they exist
- Note presence of: `pyproject.toml`, `package.json`, `.mcp.json`, `.env.example`

Report:
```
Plugin "<name>" registered. Detected:
- N skills, N commands, N agents
- Python runtime (pyproject.toml)
- MCP server (.mcp.json)
- Environment variables needed (.env.example)
```
Only list lines for components that are present (omit lines for 0 counts or absent files).

**For GitHub sources:** skip auto-inspect (nothing is cloned at add time). Instead report:
```
Plugin "<name>" registered from GitHub. Run `/library use <name>` to install — full inspection happens during install.
```

### 6. Commit and Push
```bash
cd <LIBRARY_SKILL_DIR>
git add library.yaml
git commit -m "library: added <type> <name>"
git push
```

### 7. Confirm
Tell the user the entry has been added and is now available for others to use via `/library use <name>`.
