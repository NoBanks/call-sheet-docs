# Call Sheet

Call Sheet is a Forge app for film and TV crews, for Atlassian Jira and Confluence.

Paste a screenplay and it breaks the script down into scenes, cast and sets. You build shoot days, and it publishes each day's call sheet as a Confluence page. A Rovo agent, the 1st AD, reads a scene and proposes department items such as props, wardrobe or weapons, with the script words that support each one. A person accepts or dismisses every proposal. The agent prepares; people decide.

This repository holds the public documents for the app. The app's source code is private.

- [Privacy policy](PRIVACY.md)
- [MCP skill file](skill.md) for agents that use the Call Sheet MCP tools
- Connector icons in `static/`
- [License](LICENSE)

The installation link is in the Codegeist 2026 submission on Devpost.

## What your test site needs

- Jira and Confluence on the same site, and you are a site admin.
- At least one Confluence space. On a brand new Confluence, open Confluence once and it creates "My first space". Any space works.
- Rovo active on the site for the 1st AD and the Teamwork Graph connector. Atlassian includes Rovo with Standard, Premium and Enterprise plans. Everything else in the app works without Rovo, and the app says so when Rovo is off.

## Install (about 2 minutes)

1. Sign in to Atlassian as an admin of your test site, then open the installation link from the submission.
2. The page shows "call-sheet" by NoBanks Nearby, its privacy policy, support contact and permissions. Select **Get app**.
3. Under "Select a site to install this app on", choose your site.
4. Under "Select any additional Atlassian apps that you would like to connect this app to", tick **Confluence**. It is not ticked by default, and publishing call sheets needs it.
5. Select **Install**. Wait until both Jira and Confluence say "Installation successful".
6. In Jira, open the left sidebar, expand **Apps**, and select **Call Sheet**.

## Try it in five minutes

1. **Script tab:** select **Load sample script**, then **Break down script**. The sample is a short film, "The Last Ferry". Breakdown shows 5 scenes and 2 speaking roles, with sets, interior or exterior, day or night, page counts and cast. The breakdown uses plain rules, not AI, so the same script always gives the same result.
2. **Breakdown tab, with Rovo on:** pick scene 4 under "Scene for the 1st AD" and select **Ask the 1st AD**. Scene 4 has a flare gun. The agent reads the scene and proposes items, and the flare gun comes in as a Weapons item for the armorer.
3. **Proposals tab:** each item shows the script words that support it. Select **Accept** on one. For the weapon, type who checked it in **Armorer check** and select **Record**. Nothing reaches a call sheet until a person accepts it.
4. **Shoot day tab:** select **New shoot day**. Tick scenes 1 and 3. Pick a date, type a General crew call such as 7:00 AM, type a hospital name, address and phone, and type an address for the location. Select **Save and check this day**. The day shows its prep warnings, such as cast with no call time.
5. **Call sheet tab:** choose a Confluence space and select **Publish to Confluence**, then **Open the page**. The call sheet is a normal Confluence page. Anything you left empty says TO CONFIRM.
6. **See the out of date warning:** go back to **Shoot day**, select **New shoot day**, tick scene 5, pick the next date, and save. Open **Call sheet** again. It warns "The crew may be holding an old sheet" and names Day 1, because Day 1's sheet carries the next day's schedule. Pick Day 1 and select **Update Confluence page**. The sheet now says Revision 2.

The app never fills in a hospital, address, weather or labor rule by itself. A person types and confirms those.

## Optional: MCP tools (site or org admin)

1. Go to admin.atlassian.com. Open **Apps**, then **Sites**, then your site, then **Connected apps**.
2. Find **call-sheet** and select **View app details**.
3. Under **Expose tools to MCP-compatible apps**, select **Enable tools**, then **Enable**. It is off by default.
4. In your MCP client, add `https://mcp.atlassian.com/forge/096791c1-ffe3-4c0e-a368-b609e63c189b` as a remote MCP server, sign in, pick the site and approve the tools.

Tools: `get-breakdown`, `check-shoot-day`, `list-proposals` and `propose-element`. They never return script text, and no tool can accept a proposal or publish a sheet. A skill file for agents is at https://github.com/NoBanks/call-sheet-docs/blob/main/skill.md

## Optional: Teamwork Graph connector (org admin, needs Rovo)

1. Go to admin.atlassian.com and select **Connectors**, then **Add connector**.
2. Choose your site. Under **Other**, select **Call Sheet**, then **Next**.
3. Read the terms, enter any connector name, and select **Connect**. There are no credentials to enter.

The connector sends the production, each scene and each shoot day to the Teamwork Graph, so Rovo Search and Chat can find them. It never sends script text, addresses, hospitals, call times or notes. If your site shows "Rovo is disabled on this site", the connector cannot be added there.

## Known limits

- Scripts need standard scene headings that start with INT. or EXT.
- Page counts are estimates from the text. Check them against your pages.
- A browser print can hide rows. To print or share a sheet, use the Confluence page menu, then Export, then Export to PDF.
- Using the 1st AD draws on your site's own Rovo credits.

## Support

nobanksnearby@gmail.com. Privacy policy: https://github.com/NoBanks/call-sheet-docs/blob/main/PRIVACY.md
