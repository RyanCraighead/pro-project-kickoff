# As of 12/14/2026 Open AI has changed their usage policy and Pro is no longer available (it is ultra now) as such this repo is being archived.

# Pro Project Kickoff

Codex skill for asking ChatGPT Pro or Extended Pro for project-start guidance, saving the responses as local reference files, and using that guidance as advisory context while implementing the project.

## What It Includes

- `SKILL.md`: the skill instructions and prompt templates.
- `agents/openai.yaml`: the display metadata and default prompt.

## Install Locally

From PowerShell:

```powershell
$skillsRoot = if ($env:CODEX_HOME) {
  Join-Path $env:CODEX_HOME "skills"
} else {
  Join-Path $HOME ".codex\skills"
}

git clone https://github.com/RyanCraighead/pro-project-kickoff.git (Join-Path $skillsRoot "pro-project-kickoff")
```

Restart Codex after installing so the skill is discovered.


## Security Notes

The skill is designed to avoid sending secrets, browser/session data, private profile data, or unnecessary local environment details to ChatGPT. Review any future changes for that same standard before publishing.
