# keeper

*Only the keepers make the playlist.*

keeper is a Claude skill that organizes your Spotify library. It goes through your Liked Songs, sorts them into your playlists, clears out songs that don't belong, and keeps a list of what it let go. You describe what each playlist is in your own words, and nothing changes in your Spotify until you say yes.

## What it does

- **Sorts your Liked Songs** into the playlists you already have, new ones, or a mix.
- **Creates and names new playlists.** It can look at your library, spot natural groups (say, 60 Malayalam film songs or 40 anime songs) and suggest names that match the style of your existing playlists.
- **Cleans up playlists** by cutting songs that don't fit and moving them to a playlist where they do.
- **Has a quality bar.** It picks the songs people actually know and rate instead of dumping an artist's whole catalogue. For vibe playlists ("trippy", "late night"), it checks how listeners describe borderline songs before adding them.
- **Learns as you go.** Tell it "keep that one, chill late-night songs count too" and it updates the playlist's definition and re-checks earlier calls.
- **Asks first.** You see every add, cut and move before it happens, with its best guess on borderline songs.
- **Edits safely.** It skips duplicates, adds before removing when moving songs, and checks the playlist count after every batch.
- **Suggests new music** for each playlist if you want, adding only the songs you approve.

## Requirements

- Claude with the **Spotify connector** connected and turned on for the chat.
- The connector signed into **the Spotify account that owns your playlists**.

## Install

**Claude app:** download this repo as a zip, then go to **Plugins → Add → Upload plugin** and choose the zip.

**Claude Code:** copy `skills/keeper` into your `~/.claude/skills/` folder.

## Try it

- "Sort my liked songs into my playlists"
- "Clean up my sonder playlist. It should only be indie rock and alt rock"
- "Make me new playlists from my liked songs and suggest names"
- "Find the trippiest songs I have and put them in acid"

## Good to know

- **Some songs may be hidden.** Spotify hides some songs from the connector for licensing reasons, sometimes a third of a library. keeper tells you how many, but it can't see or move them, so check those in the Spotify app.
- **Edits refused?** If keeper can't edit playlists you own, the connector is probably signed into a different Spotify account or missing permissions. keeper walks you through reconnecting.
- **Your library is safe.** keeper never unlikes songs or touches playlists you've marked out of scope. It only adds and removes songs in the playlists you're sorting.

## Privacy

keeper is a set of instructions for Claude. It has no server of its own and stores nothing. It reads and edits your Spotify through Claude's Spotify connector, and may use web search to check how songs are described.

## License

MIT © 2026 Rihaan Shameer
