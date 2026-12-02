# Ad Filmmaking Skill

An installable Codex skill for ad concepts, scripts, shot plans, creative review, and reference-film analysis. It combines Piyush Pandey’s approach to human insight and brand continuity with production and storytelling patterns from a 65-ad Moonshot study.

## Install in Codex

In PowerShell, clone the repository and copy the skill folder into your Codex skills directory. The example uses the default Codex location and honors a custom Codex home if configured.

```powershell
git clone https://github.com/Surya-koushik/ad-filmmaking-skill.git
$codexRoot = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { Join-Path ([Environment]::GetFolderPath('UserProfile')) '.codex' }
$skillsDir = Join-Path $codexRoot 'skills'
New-Item -ItemType Directory -Force $skillsDir | Out-Null
Copy-Item -Recurse -LiteralPath './ad-filmmaking-skill/ad-filmmaking' -Destination $skillsDir
```

In a new Codex chat, invoke `$ad-filmmaking` with your brief or a reference film. For example, ask for a 30-second spot with a timed beat sheet and one product proof.

- [Skill instructions](ad-filmmaking/SKILL.md)
- [Piyush Pandey knowledge graph](ad-filmmaking/references/piyush-pandey.md)
- [Moonshot knowledge graph](ad-filmmaking/references/moonshot.md)
- [Source map](ad-filmmaking/references/sources.md)
