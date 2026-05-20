# NM5D Dashboard Skills

7 Claude Code skills for building dashboards.

## Install

In Claude Code, paste this prompt:

```
Clone https://github.com/ruslanhaidar/nm5d-dashboard-skills into a temp folder,
copy all 7 skill folders into my user skills folder (~/.claude/skills/),
then tell me to reload VS Code.
```

Or manually (PowerShell):

```powershell
$d="$env:USERPROFILE\.claude\skills"; New-Item -ItemType Directory -Force $d | Out-Null
git clone https://github.com/ruslanhaidar/nm5d-dashboard-skills "$env:TEMP\nm5dskills"
Copy-Item "$env:TEMP\nm5dskills\*" $d -Recurse -Force -Exclude "README.md",".git"
Remove-Item "$env:TEMP\nm5dskills" -Recurse -Force
```

Then in VS Code: Ctrl+Shift+P -> "Reload Window".

## The skills

| Skill | Use |
|---|---|
| dashboard-specification | Plan a dashboard before coding |
| visualization-builder | Pick the right chart per metric |
| d3-viz | Build custom interactive d3.js charts |
| business-metrics-calculator | Correct metric formulas (MRR, churn, LTV) |
| time-series-analysis | Trends, seasonality, forecasting |
| data-narrative-builder | Turn data into a story |
| executive-summary-generator | Condense analysis for decision-makers |

## Build your first dashboard

Paste into Claude Code:

```
I want to build my first dashboard. Walk me through it using these skills, in order:
1. dashboard-specification - plan it; ask me what it's for, the audience, and what data I have.
2. visualization-builder - pick the right chart for each metric.
3. d3-viz - build it as a single HTML file with interactive d3.js charts.
Keep it small: one page, 3-4 charts. Start by asking me the spec questions.
```
