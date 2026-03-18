# Use a Skill from the Library

## Context
Pull a skill, agent, prompt, or plugin from the catalog into the local environment. If already installed locally, overwrite with the latest from the source (refresh).

## Input
The user provides a skill name or description.

## Steps

### 1. Sync the Library Repo
Pull the latest catalog before reading:
```bash
cd <LIBRARY_SKILL_DIR>
git pull
```

### 2. Find the Entry
- Read `library.yaml`
- Search across `library.skills`, `library.agents`, `library.prompts`, and `library.plugins`
- Match by name (exact) or description (fuzzy/keyword match)
- If multiple matches, show them and ask the user to pick one
- If no match, tell the user and suggest `/library search`

### 3. Resolve Dependencies
If the entry has a `requires` field:
- For each typed reference (`skill:name`, `agent:name`, `prompt:name`, `plugin:name`):
  - Look it up in `library.yaml`
  - If found, recursively run the `use` workflow for that dependency first
  - If not found, warn the user: "Dependency <ref> not found in library catalog"
- Process all dependencies before the requested item

### 4. Determine Target Directory
- Read `default_dirs` from `library.yaml`
- If user said "global" or "globally" → use the `global` path
- If user specified a custom path → use that path
- Otherwise → use the `default` path
- Select the correct section based on type (skills/agents/prompts/plugins)

### 5. Fetch from Source

**If source is a local path** (starts with `/` or `~`):
- Resolve `~` to the home directory
- Get the parent directory of the referenced file
- For skills: copy the entire parent directory to the target:
  ```bash
  cp -R <parent_directory>/ <target_directory>/<name>/
  ```
- For agents: copy just the agent file to the target:
  ```bash
  cp <agent_file> <target_directory>/<agent_name>.md
  ```
- For prompts: copy just the prompt file to the target:
  ```bash
  cp <prompt_file> <target_directory>/<prompt_name>.md
  ```
- If the agent or prompt is nested in a subdirectory under the `agents/` or `commands/` directories, copy the subdirectory to the target as well, creating the subdir if it doesn't exist. This is useful because it keeps the agents or commands grouped together.

**If source is a GitHub URL**:
- Parse the URL to extract: `org`, `repo`, `branch`, `file_path`
  - Browser URL pattern: `https://github.com/<org>/<repo>/blob/<branch>/<path>`
  - Raw URL pattern: `https://raw.githubusercontent.com/<org>/<repo>/<branch>/<path>`
- Determine the clone URL: `https://github.com/<org>/<repo>.git`
- Determine the parent directory path within the repo (everything before the filename)
- Clone into a temporary directory:
  ```bash
  tmp_dir=$(mktemp -d)
  git clone --depth 1 --branch <branch> https://github.com/<org>/<repo>.git "$tmp_dir"
  ```
- Copy the parent directory of the file to the target:
  ```bash
  cp -R "$tmp_dir/<parent_path>/" <target_directory>/<name>/
  ```
- Clean up:
  ```bash
  rm -rf "$tmp_dir"
  ```

**If clone fails (private repo)**, try SSH:
  ```bash
  git clone --depth 1 --branch <branch> git@github.com:<org>/<repo>.git "$tmp_dir"
  ```

**If type is `plugin`:**

**Local source:**
```bash
rsync -a --exclude '.venv' --exclude 'node_modules' --exclude '.env' --exclude '__pycache__' <source_directory>/ <target_directory>/<name>/
```

**GitHub source** (URL uses `/tree/` not `/blob/`):
- Parse the tree URL: `https://github.com/<org>/<repo>/tree/<branch>/<dir_path>`
- Clone into temp directory:
  ```bash
  tmp_dir=$(mktemp -d)
  git clone --depth 1 --branch <branch> https://github.com/<org>/<repo>.git "$tmp_dir"
  ```
- Copy the directory (not the parent):
  ```bash
  rsync -a --exclude '.venv' --exclude 'node_modules' --exclude '.env' --exclude '__pycache__' "$tmp_dir/<dir_path>/" <target_directory>/<name>/
  ```
- Clean up:
  ```bash
  rm -rf "$tmp_dir"
  ```

**If clone fails (private repo)**, try SSH:
  ```bash
  git clone --depth 1 --branch <branch> git@github.com:<org>/<repo>.git "$tmp_dir"
  ```

### 5.5. Post-Install (plugins only)

After copying the plugin directory, detect and run setup by convention. Run inside the installed plugin directory:

**a. Python dependencies** — if `pyproject.toml` exists:
```bash
cd <target_directory>/<name>
uv sync
```
If `uv` is not available, fall back to `pip install -e .`
Report: "Installed Python dependencies via uv sync"

**b. Node dependencies** — if `package.json` exists:
```bash
cd <target_directory>/<name>
npm install
```
Report: "Installed Node dependencies via npm install"

**c. Environment variables** — if `.env.example` exists:
- Read `.env.example` and list all variables with their comments
- If `.env` does NOT exist in the plugin directory, present all variables and ask the user which to configure:
  ```
  Plugin "<name>" needs environment variables (from .env.example):
  - HUBSPOT_SERVICE_KEY: HubSpot service key
    Value: [ask user]
  - HUBSPOT_OWNER_ID: Your HubSpot owner ID
    Value: [ask user, or press enter to skip]
  ```
- Write provided values to `.env` in the plugin directory. Omit variables the user skipped.
- If `.env` already exists: "Environment already configured — skipping"

**d. Report post-install results:**
```
Post-install complete for "<name>":
- Python dependencies: installed (uv sync)
- Node dependencies: not needed
- Environment variables: configured (.env created)
- MCP server: <name> (detected .mcp.json)
```

If any step fails, report the failure and continue with remaining steps. Do NOT roll back the copy.

### 6. Verify Installation
- Confirm the target directory exists
- For skills/agents/prompts: confirm the main file (SKILL.md, AGENT.md, or prompt file) exists in it
- For plugins: confirm `.claude-plugin/plugin.json` exists in the target
- Report success with the installed path

### 7. Confirm
Tell the user:
- What was installed and where
- Any dependencies that were also installed
- If this was a refresh (overwrite), mention that
- For plugins: include post-install summary and report component count (N skills, N commands, N agents found inside the plugin)
