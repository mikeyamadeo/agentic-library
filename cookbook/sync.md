# Sync All Installed Items

## Context
Refresh every locally installed skill, agent, prompt, and plugin by re-pulling from its source. A fast, lazy "make sure everything is up to date" command.

## Steps

### 1. Sync the Library Repo
Pull the latest catalog before reading:
```bash
cd <LIBRARY_SKILL_DIR>
git pull
```

### 2. Read the Catalog
- Read `library.yaml`
- Parse all entries from `library.skills`, `library.agents`, `library.prompts`, and `library.plugins`

### 3. Find All Installed Items
For each entry in the catalog:
- Determine the type (skill, agent, prompt, plugin) and corresponding directories from `default_dirs` (including `default_dirs.plugins` for plugins)
- Check if a directory or file matching the entry name exists in the **default** directory
- Check if a directory or file matching the entry name exists in the **global** directory
- Search recursively for name matches
- Collect every entry that is installed locally (either default or global)
- If nothing is installed, tell the user and exit

### 4. Re-pull Each Installed Item
For each installed entry, fetch the latest from its source:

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

Use the same directory-level copy as use.md:

**Local source:**
```bash
rsync -a --exclude '.venv' --exclude 'node_modules' --exclude '.env' --exclude '__pycache__' <source_directory>/ <target_directory>/<name>/
```

**GitHub source:**
```bash
tmp_dir=$(mktemp -d)
git clone --depth 1 --branch <branch> https://github.com/<org>/<repo>.git "$tmp_dir"
rsync -a --exclude '.venv' --exclude 'node_modules' --exclude '.env' --exclude '__pycache__' "$tmp_dir/<dir_path>/" <target_directory>/<name>/
rm -rf "$tmp_dir"
```

Then re-run post-install conventions (idempotent — ensures deps match refreshed source):
- `pyproject.toml` → `uv sync`
- `package.json` → `npm install`
- `.env.example` → only prompt if `.env` is missing (preserve existing)

### 5. Resolve Dependencies
For each installed entry that has a `requires` field (typed references: `skill:name`, `agent:name`, `prompt:name`, `plugin:name`):
- Check if each dependency is also installed
- If a dependency is not installed, pull it as well
- Process dependencies before the items that require them

### 6. Report Results
Display a summary table:

```
## Sync Complete

| Type | Name | Status |
|------|------|--------|
| skill | skill-name | refreshed |
| agent | agent-name | refreshed |
| plugin | plugin-name | refreshed (post-install: deps updated) |
| skill | other-skill | failed: <reason> |

Synced: X items
Failed: Y items
```

If any items failed (e.g., network error, missing source), list them with the reason so the user can fix individually.
