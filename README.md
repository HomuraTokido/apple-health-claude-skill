# apple-health-claude-skill

A Claude Code skill that analyzes Apple Health export data as a **health detective + personal doctor** workflow.

## What it does

- Scans your `export.xml` for all available health indicators
- Traces data back to source devices (Apple Watch model, third-party apps) before drawing conclusions
- Investigates anomalies: circadian drift, RHR trends, VO2Max changes, sleep quality
- Cross-validates findings with you — you are the ground truth
- Builds a complete health portrait across all measurable dimensions
- Switches to doctor mode after the investigation is complete, giving grounded, actionable suggestions

## Requirements

- **Claude Code** (or equivalent AI tool with file system access + script execution)
- Python 3 with `pandas` and `numpy`
- Your Apple Health export: iPhone → Health → profile icon → Export All Health Data

This skill does **not** work in regular chat mode (web Claude, ChatGPT, etc.). It needs to read local files and run scripts.

## Try it with a coding agent

Open [SKILL.md](./SKILL.md) and give it to a coding agent with local file access and Python. Here is a setup check you can run before sharing an export.

<details>
<summary><strong>Copy this setup and verification prompt</strong></summary>

```text
Prepare https://github.com/HomuraTokido/apple-health-claude-skill for this workspace.
Read SKILL.md. Reuse an existing checkout or clone it into the current directory.
Make the skill available to this project using the current client’s project skill directory if it supports one. Preserve any existing skill with the same name and ask before replacing it. Otherwise give me the exact path to the file I can attach.
Check Python 3 and install pandas and numpy in a project virtual environment if needed.
Test with a small, synthetic HealthData XML fixture containing two Record elements with different sourceName values. Parse it locally and report the count and the two source names.
Tell me how to invoke the skill in this client and whether discovery was verified. Do not open, request or upload any real health data.
```

</details>

## Use your own export

1. Unzip the Apple Health export locally and locate `export.xml`.
2. Open the workspace where the skill is available. If your client does not discover skills, point it directly to `SKILL.md`.
3. Ask a focused question, for example, “Using the Apple Health skill, count the records by source device for the last 30 days in this export. Show me the dates covered.”

## What gets analyzed

- Resting heart rate (RHR) and long-term trends
- HRV (heart rate variability)
- VO2Max
- Sleep timing and circadian rhythm
- Sleep staging (deep sleep, REM) — Watch 10 / Series 9+ recommended
- Step count and actual workout records
- Respiratory rate, blood oxygen, wrist temperature
- Walking gait metrics
- Headphone audio exposure
- And more, depending on what your devices have recorded

## Key design principles

- **Device attribution first**: different devices have different algorithms; cross-device comparisons are flagged
- **No assumptions about lifestyle**: asks before assuming weekday/weekend patterns, shift work, etc.
- **Detective before doctor**: facts first, recommendations only after the full picture is clear
- **Honest about limits**: Apple Watch cannot measure stress, diet, or emotions — the skill says so explicitly

## License

MIT
