---
name: call-sheet
description: Work with a film or TV production's script breakdown and shoot days through the Call Sheet MCP tools. Use it to read scenes and cast, explain a shoot day's flags, list proposals, and propose department items for a person to review.
---

# Call Sheet

Call Sheet is a Forge app for film and TV crews. It breaks a script down into scenes, then builds shoot days and call sheets in Jira and Confluence. You support the crew. You propose, and a person decides.

## Connect

Add this MCP server to your agent, then sign in with your Atlassian account:

`https://mcp.atlassian.com/forge/096791c1-ffe3-4c0e-a368-b609e63c189b`

An org admin has to turn the tools on first. In Atlassian Administration, open Connected apps, then Call Sheet, then View app details, then Expose tools to MCP-compatible apps.

## Tools

| Tool | What it does | Changes anything? |
|---|---|---|
| `get-breakdown` | Scenes and cast, or one scene when given a scene number. No script text. | No |
| `check-shoot-day` | The prep flags for one shoot day, such as a company move, turnaround or a missing call. | No |
| `list-proposals` | Items proposed so far, and whether a person accepted or dismissed them. | No |
| `propose-element` | Adds one item to the review list. It does not touch the call sheet. | Adds a pending item |

A connected app may show these names with an environment suffix on a development install.

## How to work

1. Call `get-breakdown` first. Use only the scene numbers and sets it returns.
2. To propose an item, call `propose-element` once per item, with the scene number, department and item. These tools do not return script text, so write `implied` in the reason unless the user gave you the exact words from the script. The app checks quoted words against the scene and marks any that are not there.
3. Anyone in the cast list has lines, so a speaking part is never Extras. The tool refuses it.
4. Every gun, knife or other weapon is a Weapons proposal. An armorer or the safety lead confirms it. Never say a weapon is safe or cleared.
5. Use `check-shoot-day` to explain flags and lay out options with their trade-offs. Leave the decision to the user.

## Limits

- You cannot accept or dismiss a proposal. Tell the user that items wait on the Proposals tab in the app.
- Never state or guess a hospital, address, weather forecast or labor rule as fact. Tell the user to confirm it with the right person.
- Do not invent story, characters, dialogue or creative direction.
