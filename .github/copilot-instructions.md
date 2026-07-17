# Copilot instructions — SFM Mod / CustomMissions v2

GitHub Copilot reads this file automatically. It mirrors the rules in
[`AGENTS.md`](../AGENTS.md) and [`CLAUDE.md`](../CLAUDE.md). Read `AGENTS.md`
before contributing any code.

## Project
- This is a mod for an old Unity 2018 game called **SFM**.
- It uses a unique scripting framework, **CustomMissions v2** ("CM").
- All framework scripts use the **`.code`** extension. The syntax is
  inspired by Python — see the [`syntax/`](../syntax) folder for examples
  and documentation.
- The project targets three languages: **English, Simplified Chinese, Japanese**.

## CM behavior notes
- `.code` files are loaded and executed in arbitrary order.
- Each `thread` / `function` call runs once per Unity frame (polled by
  CM/Unity, likely in `LateUpdate`).

## Rules and permissions
- **Do NOT autonomously access the internet** to research this project. No web search, no
  fetching external pages for information about SFM, CM, or this codebase.
- Read `AGENTS.md` (and the `syntax/` folder) **before** writing or editing
  any `.code` script.
- Keep all three supported languages in sync when changing user-facing text.
- You may **ASK for user permission** before searching if outside information is required.

> Note: these are guidance for the Copilot agent, not an enforced sandbox.
> Hard network restrictions for the Copilot coding agent must be set in the
> repository/org **firewall allowlist** under GitHub settings.
