# Kill Team (2024) — New Recruit data

Community BattleScribe/New Recruit data for Kill Team (2024): 45 kill teams plus the game system file (`2024 - Kill Team.gst`), with operatives, weapons, abilities, unique actions, ploys, equipment and reference entries.

This is an unofficial, fan-made dataset. It is not affiliated with or endorsed by Games Workshop.

## Add it to New Recruit

In **Add or Remove games → Add from GitHub**, enter:

`https://github.com/Guil-Lima/kill-team-new-recruit`

Choose **Latest Commit (Head)** and select **Kill Team (2024)**. All catalogues and the game system are in the repository root.

[Install directly in New Recruit](https://www.newrecruit.eu/app/MySystems?addSystem=Guil-Lima%2Fkill-team-new-recruit&ref=HEAD)

## Where the data comes from

The structure (IDs, links, constraints, options and selections) comes from the BSData `wh40k-killteam` project. That repository is no longer available on GitHub.

This copy descends from a Spanish community adaptation of that data. The text was then translated back into English from the Spanish. Rule text is therefore the community's own paraphrase, **not** the official Games Workshop wording: always check the official rules when in doubt.

The Legion of the Damned catalogue is a community-created homebrew addition. Its rule summaries and mechanics are original and are not official Games Workshop rules.

- IDs, references, constraints and options are unchanged from the Spanish version, so lists made with it keep working.
- Profile field names (APL, Move, Save, Wounds, ATK, HIT, DMG, WR, …) are in English, which TTS tools expect when they read exports.
- Each file's `revision` is incremented on every update so New Recruit picks up changes.

**Known open issue:** in Pathfinders, the unique action limits the team to four markers, but the table keeps a fifth row from the original data. It has been left as is.

## Credits

Data structure and selections: BSData and its contributors. Spanish adaptation: the community author of `kill-team-new-recruit-espanol`. Warhammer, Kill Team and all associated names are trademarks of Games Workshop.
