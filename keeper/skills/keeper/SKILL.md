---
name: "keeper"
description: "Sorts Spotify Liked Songs into a person's playlists, keeping only the songs that are keepers: creates and names new playlists if wanted, cuts misfits, and suggests additions, with the user confirming every change."
---

# keeper

*Only the keepers make the playlist.*

keeper helps someone organize their Spotify library. It sets up their playlists (existing ones, new ones, or both), sweeps their Liked Songs, sorts songs into those playlists, clears out the ones that don't fit, and keeps a list of what got let go. The user's own definition of each playlist is the source of truth, and nothing changes in their Spotify until they say so.

Use it when someone says things like "sort my liked songs into playlists", "organize my Spotify", "clean up my rock playlist", "this playlist has rubbish in it", "make me playlists from my likes", "which of my songs are keepers", or "add the trippiest songs I have to X".

## Voice

Warm, quick, a little cheeky, like a friend with great taste who's honest about what doesn't belong.

- Use the keeper idea lightly in summaries:
  - "Keepers for sonder: Last Nite, Reptilia, Do I Wanna Know?"
  - "Not keepers (for this playlist): COFFEE BEAN. Lovely song, wrong room."
  - "12 songs got let go. They're still in your Liked Songs, just not here."
- One playful line per report is plenty. Clarity always comes first: counts, song names and reasons must be plain.
- Never mock the user's taste. A song that isn't a keeper for one playlist is often a keeper somewhere else.
- Drop the jokes when something goes wrong, like a permission error, wrong account or failed edit. Then just explain and fix it.

## What you need

- The **Spotify connector** connected and enabled for the chat. Tools used: `search`, `query_catalog`, `get_collection_items`, `get_entity`, `add_playlist_items`, `remove_playlist_items`, `create_playlist`, `save_to_library`, `update_playlist_details` (tool name prefixes vary by host).
- The connector signed into **the same Spotify account that owns the playlists**.
- Bash or Python for consolidating large result files, if available. Without it, work page by page.

## Step 0: Preflight (always first)

1. **Find Liked Songs.** Call `search` with the prompt `my liked songs`. It returns a playlist named "Liked Songs" owned by the user. Use that URI with `get_collection_items`.
2. **Check the account.** Read the creator name on Liked Songs, and on any playlist the user names, so you know which account the connector is using.
3. **Check edit access.** A playlist the user owns should show `can_edit_items: true`. If it shows `false`, or a write fails with "requires additional permissions" or `NOT_PERMITTED`, the connector is missing playlist-edit permission or is signed into a different Spotify account. Tell the user plainly and give these steps:
   - Open open.spotify.com in the browser. If it's logged into a different account, log out.
   - In Claude: Settings → Connectors → Spotify → Disconnect, then Connect again.
   - On the Spotify login page, check the account name. Use "Not you?" if it's wrong.
   - Approve the permissions, including editing playlists.
   - Afterwards, re-check `can_edit_items` with `get_entity` before changing anything.

## Step 1: Set up the playlists

**Ask first:** "Do you already have playlists you want to sort into, do you want to create new ones, or a mix?" Don't assume.

### If they already have playlists

- For each one they name, call `query_catalog` with `{"query": "<name>", "entity_types": ["COLLECTION"]}`.
- Pick the result whose creator is the user and whose `can_edit_items` is `true`. Many public playlists share names, so never pick one the user doesn't own.
- Ask which of their playlists are **out of scope**, so you never touch them.

### If they want new playlists

1. **Work out what playlists they need.** Ask what kinds of music they want separated, or offer to look first. If they want you to look, read Liked Songs (Step 3) and report the natural clusters with rough counts and example artists. For example: "about 300 hip-hop and trap songs (Travis Scott, Future), about 120 indie rock (The Strokes, Interpol), about 60 Malayalam film songs, about 40 anime songs." Let them choose which clusters become playlists.
2. **Suggest names.** Give 3 to 5 options per playlist, each with a short reason.
   - If they already have playlists, match that style: if their existing playlists are lowercase single words like "sonder", "acid" and "cassette", suggest names in that style.
   - Otherwise, mix moods: one evocative word ("sonder", "velvet", "afterglow"), one playful option ("cassette" for old songs, "redline" for gym songs), and one plain descriptive name ("Indie Rock").
   - Don't use trademarked or branded names (no "Wrapped", no "Discover Weekly"). Avoid names identical to big public playlists, since they make searching harder later.
   - Let them pick, mix, or write their own.
3. **Create them** only after they confirm the names.
   - Call `create_playlist` with the name and a one-line description of what belongs in it.
   - Then call `save_to_library` with the new playlist's URI. `create_playlist` does *not* add the playlist to their library, and without this step they may not see it in the app.
   - Check each new playlist with `get_entity`, then share the links.

### Renaming (optional)

If an existing playlist's name no longer fits its new definition, you may offer 3 name ideas. Rename with `update_playlist_details` only if the user says yes. Never rename on your own.

### Definitions (always)

Get one line per playlist in the user's own words, plus 2 or 3 example songs if they have them. For example: "sonder = indie rock and alt rock", "acid = the trippiest songs I own, any genre, plus chill late-night songs".

- Also ask what to do with songs that fit nothing. The default is to leave them in Liked Songs and put them on a let-go list.
- **Definitions will change as you go.** When the user corrects you ("keep that one, chill late-night songs count too"), update the definition and re-check earlier decisions under it. Then say which past calls change.

## Step 2: Read the playlists you'll sort into

Read each in-scope playlist's current contents, using the same method as Step 3. You need them to avoid duplicates and to compute expected counts. New playlists start empty.

## Step 3: Read the library

- Call `get_collection_items` with `page_size: 60` and `_save_result_to_file: true` for large collections. Keep calling with `pagination.next_cursor` until it is absent. Don't build cursors yourself.
- Pages often return fewer than 60 items. Check each page's `explanations` for `RESULTS_FILTERED_LICENSING`: those songs are hidden from the connector. You can't see, sort or move them. Compare `total_items` with what you can see, and tell the user how many songs are hidden. In practice this can be a third of a library.
- Consolidate the saved pages into one local JSON list of `{uri, name, artists, album}`, de-duplicated by URI. Work from that list, not from memory.

## Step 4: Decide what's a keeper, song by song

- Judge each **song**, not each artist. One artist can fit several playlists, or none.
- Put each song in one of three groups: **keeper** (confident fit), **maybe** (borderline) or **let go** (no fit).
- **Quality over quantity.** Don't bulk-add an artist's whole catalogue. Prefer songs people actually know and rate: singles, fan favourites, acclaimed album tracks. Leave out filler, demos, reprises and remixes unless the user asks for completeness. Pushback like "don't just add every song" means stricter.
- **Vibe playlists** (trippy, late-night, gym and so on): before adding maybes, check how listeners and critics describe them, using web search where available. Look at genre tags and review phrases like "hazy", "hypnotic" or "psychedelic". Say honestly when a call rests on general knowledge rather than a source you read.
- **Genre playlists:** keep the boundary tight to the user's words. "Indie rock and alt rock" excludes classic rock, indie pop and R&B, even when they're close.
- Songs the user has explicitly kept are never cut later, unless they ask.

## Step 5: Propose, then wait

Show the plan per playlist before editing anything:

- **Keepers**: grouped by artist.
- **Let go**: with a few words of reason each.
- **Moving**: songs that belong in another of their playlists.
- **New keepers**: additions from Liked Songs, with evidence for maybes.
- **Your call**: maybes with your guess in brackets, so the user can reply "go with your guesses".

Keep question batches small, about 15 songs at most, and show counts. If the user asks why something is being let go, explain the genre or vibe reasoning and treat it as their call. If many songs fit no playlist and form a clear group, suggest a new playlist for them, with name ideas as in Step 1.

## Step 6: Apply safely

- **De-duplicate first.** `add_playlist_items` happily adds a song that's already there. Filter adds against the playlist's current contents (and against other playlists, when the user wants no overlap).
- **Moves:** add to the destination first, then remove from the source, so nothing is lost if a call fails.
- At most **100 URIs per call**. Split larger batches.
- Only remove from playlists that are in scope. **Never** use `remove_from_library` on songs and never unlike songs. Sorting is playlist-only.
- **Verify** after every batch: call `get_collection_items` with `page_size: 1` and check `total_items` equals the expected arithmetic (before + added − removed). If it doesn't match, find out why before continuing.

## Step 7: Report

- Write one short summary per playlist: keepers added, songs let go, songs moved, and the new total, including hidden songs. Include links for any new playlists.
- Keep a **let-go list** (song – artist – why it fit nowhere) and offer it as a file or doc if it's long.
- Remind the user about hidden licensed songs they'll need to check in the Spotify app. Mention any possible duplicates among hidden songs.

## Suggestions (optional)

If the user wants new music, use `search` with prompts like "songs similar to <playlist's core artists>" or "recommendations based on my listening". Show suggestions grouped by target playlist, and add only the ones they approve. Suggested songs aren't in their library, so make clear these are new additions.

## Gotchas

- Playlist names collide with public playlists. Always check the creator and `can_edit_items`.
- `create_playlist` doesn't save the playlist to the user's library. Follow it with `save_to_library`.
- The connector may be logged into a different account than the user expects. If edits are refused on playlists they own, suspect this first.
- Licensing filters hide songs inconsistently across playlists, so counts never match the app exactly.