# Pixel Hollow: backlog

Updated 2026-12-09 with v0.20.0. BC decides the order.

## Done

- v0.20.0 (2026-12-09), A world four times the size (asked for by BC, Releases A and B of the improvement plan, kit 1.29.0):
  - The grid grows from 120 x 140 to 240 x 240, the same layout as By Lantern's Glow. The overworld is 240 x 120, four times the old 120 x 60. Every old region keeps its content tile for tile. Old saves and `WV1:` codes move with it, and codes now land on the same tile in both games.
  - Four new daytime areas: Mushroom Glen with the Great Toadstool (needs the Lantern), Blossom Hills with the Blossom Lookout, the Windmill Fields over a causeway from Amber Beach, and Tidepool Cove with its lighthouse. A second boat sails from the East Dock to the Cove.
  - Five new signposts (16 in all), 10 benches that face a view, flower-basket posts at path crossings, falling petals in the Hills, a shady glen with glowcaps.
  - Four new sets of 6 finds: Toadstool Trinkets, Blossom Treasures, Windmill Finds and Tidepool Treasures. 172 finds in 32 sets.
  - Housekeeping: kit 1.29.0, full screen at the first press, version codes in step (8), `tools/build.sh` refuses a mismatch.

### Judgment calls in v0.20.0 (BC to confirm or change)

1. Mushroom Glen needs the Lantern, as By Lantern's Glow's Fen does. The glen is shady, and the Boots come too early to gate anything.
2. The new land reuses By Lantern's Glow's paths, gates and dock spots, so the reach and seal checks carry over. Every name, look, landmark and find is Pixel Hollow's own.
3. Snowy Peaks and Sunny Canyon have room to grow, but the new space is plain cliff and mesa until v0.21.0.
4. A By Lantern's Glow code holds finds this game does not have. They stay in the save, so the code still works back in By Lantern's Glow, but they are never counted here.
5. Key to the Hollow now needs all 32 sets, counted live. A player with all 28 old sets sees it as not earned until the new sets are in.
6. One pressed-blossom find shows only in spring. The others in the new sets show any time, in the rain or by day.
7. The field crops are ground you can walk through. Sunflowers, haystacks and scarecrows are solid.
8. The windmill sails stand still with Reduce motion on.
9. After a fast travel, a boat trip or leaving the cave, new ground paints at most two chunks a frame, nearest first. For a frame or two a far patch can show a plain colour before its art.
10. Found by the fresh review and fixed before release: a pin on a new find was lost after a restart, the bridge hint was missing for the Windmill Fields and Tidepool Cove, and three older suites checked reach without the Lantern.

- v0.19.2 (2026-11-18): start screen title (G5.21 Title, asked for by BC). The name sits in the dead center, above the buttons, in Jersey 10 (SIL Open Font License 1.1), on the start screen, the game page and the Game Shelf card. Kit 1.15.0.

- v0.19.1 (2026-11-18): Pixel Hollow's own gameplay tune in F major (asked for by BC, G5.21). It no longer shares By Lantern's Glow's tune.
- v0.19.0 (2026-11-18), Release 8 and the title track (kit 1.14.0): Back at the top left of every full-screen card through the kit `BC.header` (asked for by BC, G5.30). The fit check passes at 12 sizes upright and sideways (G6.18). The start screen plays "Airship Serenity" (asked for by BC, G5.21).

### Judgment calls in v0.19.0 (confirmed by BC 2026-11-19)

1. Your character keeps Done (not Back) at the top left: it confirms the look.
2. The Journal's "< Back" page button became "< Prev", so it is not mistaken for the panel's Back.
3. The title track is inlined in the page as base64, so the page and the APK stay one file. The page grew from about 0.45 MB to about 2.8 MB.
4. A browser that cannot decode Ogg Vorbis keeps the game's own tune on the start screen.
5. Photo mode's Done bar stays at the bottom: it is a bar over the picture, not a panel.

- v0.18.0 (Release 7, kit 1.13.0): Records with the 18 stamps and 7 stats, Change controls for keys and buttons, Run with Hold or Toggle, old-save checks, the error log in Copy bug report and sound through the kit mixer.
- v0.1 to v0.14.8 as Helena Hollow, the 2D game with a pixel view and an angled view: six regions, 148 finds in 28 sets, museum, cabin, garden, fishing, bugs, neighbors, festivals, cooking, the merchant, photo mode, the Christmas theme.
- v0.15.0 (2026-11-15): split out as Pixel Hollow, its own public repo and game page. The pixel view only. Its own Android package and save. View opens the Menu like the Menu button.
- v0.16.0 (2026-11-16): the standards catch-up, with no new content (Release 4, BC 2026-11-15, 11:44 PM: "move forward with the last games"). The By Lantern's Glow v0.16.0 pattern on kit 1.9.1. Its own app icon: an open pixel treasure chest on a grassy hill at night. Five save slots with Delete. One Menu button that opens a row at the top. The shared Settings menu: Music and Sound in five levels, Frame rate, Rumble, Text size, Reduce motion, Controls and Reset settings. Tester tools behind a code in test builds. Hints for the device in use. A pause when the controller drops. The second press before anything is lost. Test hooks only with `?test`. A privacy page. GitHub Releases. The source moved to the private `game-studio` repo. Version code 2.
- v0.17.0 (2026-11-17, Release 6): the shared start screen (G5.21), a pixel Lantern Hill with a chest under the lamp, and the talk box (G5.20) from By Lantern's Glow: parchment, ribbon names, writing-out text, pages, Press A for more or to close, voice blips with a Settings switch.

## Now

- Staged for the next release (BC, 2026-11-19, 10:32 PM): full screen by default in the browser (G5.11, standards 19b). Pull kit 1.17.0 `bc_kit.js`: `BC.settings(...).finish()` turns on full screen at the first tap, click or key press and remembers when the player turns it off. Also take G6.20 (smooth at up to 120 frames a second) at the same release.
1. Playtest sweep results (BC, 2026-11-19, 8:59 PM):
   - Good: plays on his phone with sound, Xbox controller in every menu, upright fits. The real device check is done.
   - All judgment calls from v0.19.0 confirmed.
2. Open items in `STANDARDS_OVERRIDES.md`: Patch.gg music (G8.1).

## Asked for by BC, not built yet

1. Suno music, optional (BC, 2026-11-16, waits on G8.7). Music is made in code on purpose. A pixel-style Suno set is one way to close the G8.1 open item, only if BC wants a fuller sound.

## Ideas to choose from (BC picks by number)

1. A short what's-new card the first time a player opens a new version.

## Improvement plan (proposed 2026-12-08, BC picks)

Written after a look at all three Hollow games. Pixel Hollow and By Lantern's Glow share almost the same game file (same 120 x 140 map, same finds, only the view and names differ). Content has not grown since Helena Hollow v0.14.8. Keeper of the Hollow grew from the same game and added a lot since. Items marked **Shared** get built in By Lantern's Glow first and ported here. Nothing here is approved yet.

### The feel to keep

- Bright, chunky top-down pixel art, warm palette, daytime cozy. By Lantern's Glow is the night and lantern one. Keeper is the 3D one.
- Lantern Hill start screen, the F major tune, seasons and festivals.
- The five pillars: no combat, no limits, no way to lose, finding things is the reward, upgrades open doors.

### Release A: housekeeping (small, do first)

1. Pull kit 1.17.0: full screen by default and G6.20 (already staged).
2. Fix the version code mismatch: `VERSION_CODE=6` in `game/index.html` but `versionCode 7` in `android/app/build.gradle`.
3. Bring `HANDOFF.md` up to date (it still says v0.19.1 and kit 1.9.1). Fix the kit version in `CLAUDE.md` (says 1.13.0, `common.lock` says 1.15.0).
4. The what's-new card (idea 1). **Shared.**

### Release B: a world four times the size (Shared)

Same plan as By Lantern's Glow, ported:

1. Home Meadows grows from 120 x 60 to 240 x 120 tiles. Snowy Peaks and Sunny Canyon grow to 120 x 76 each. The other regions move to new rows.
2. The seeded meadow loop stays untouched. New land goes after it with new seeds.
3. One save step (`wv` field, safe default) moves old positions by region offset. Ids and `WV1:` codes keep working.
4. Same walk speed, more signposts, tunnels and a second boat.
5. The top-down camera already clamps to the region. Check frame rate on the phone with the bigger map.

### Release C: fill the new land (own sets)

1. New areas with a daytime feel: Blossom Hills, the Windmill Fields, Tidepool Cove, the Mushroom Glen.
2. New find sets toward 300 finds (148 today).
3. Two new neighbors, one lit landmark per area, benches that face views.

### Release D: help finding things (Shared)

1. A one-line hint for every find in the Journal and a pinned hint on the Map.
2. The Map zooms and pans, with pins and area names.
3. Own feel: the pet's sniff reaches further and shows a small sparkle near an unfound find.

### Release E: days worth waiting for (own feel)

1. Day kinds on a cycle, the daytime twin of By Lantern's Glow's night kinds: rainbow morning, windy day (kites and blowing leaves), butterfly day, fog morning. A short note at sunrise.
2. Day Wonders: a find set that shows only on its own kind of day.
3. A traveling peddler who moves each day and gives one lead, pinned on the Map.
4. Seasons show more on the map: blossom in spring, tall grass in summer, falling leaves in autumn, snow in winter.

### Release F: a gentle thread to follow (Shared idea, own story)

1. A light story with a goal in the talk box, one piece per region, each from a keeper character for a favor or a riddle. Its own story, not the lantern shards.
2. Each piece gives a boon you can feel: faster boots, a bigger garden, the pet sniffs further, finds glint nearby.
3. A short opening story on a new game, skippable.

### Release G: more to do on the way (Shared)

1. Swimming with no breath meter.
2. Message bottles, treasure maps with riddles and secret chests.
3. Neighbors walk a daily route.
4. A song per area, kept in the pixel style.

### Release H: own feel extras

1. A bigger garden and more crops, with seasonal crops.
2. More critters to photo in the Wildlife Album, by season.
3. Rumble on the Xbox controller in the Android app (G5.11).

## Unfinished standards items (2026-11-16)

From the Open items in `STANDARDS_OVERRIDES.md`, plus what has not been tried on a real device. Each line comes off when it is done. BC picks when.

- G8.1: music and sounds are made in code, not tracks from Patch.gg.
- G5.11: Rumble on an Xbox controller in the Android app. The browser uses the browser's gamepad rumble. The Android app vibrates the phone only.
- Real device check: a phone, the Retroid, an Xbox controller and sound. Nothing has been tried on a real device since the split.

## Later

1. Nothing yet.

## Not planned (they break the pillars)

1. Swords, shields, enemies and bosses.
2. Hearts, damage, healing items and a hard mode.
3. Timed challenges that hold back a reward.
4. Leaderboards and opponents.
5. Copying characters, names, art, music or maps from any other game.
6. Google Play (BC, 2026-11-15, 10:07 PM: there is no Google Play store).

## Decisions from BC

- 2026-11-15: the pixel game becomes Pixel Hollow and the angled game becomes By Lantern's Glow, each in one public repo under the shared standards. Both start fresh with new Android packages. Old Helena Hollow installs stay as they are.
- 2026-11-15: both start at v0.15.0, after Helena Hollow v0.14.8.
- 2026-11-15: three test levels: a quick check every build, a release check every release, the full gate every 5th release and before production.
- 2026-11-15 (later): the every 5th release full gate is withdrawn. The full gate runs only before an Android production release or when BC asks (G7.9).
- 2026-11-15, 10:07 PM: no Google Play store and no end-to-end testing in this project. Every Proposed override row agreed, row 1 included.
- 2026-11-15, 11:44 PM: "move forward with the last games". Pixel Hollow gets its catch-up now. Unfinished items go in each game's backlog.

## Judgment calls made in v0.16.0 (BC to confirm or change)

1. The game file is By Lantern's Glow's v0.16.0 file with this game's names, save keys, tag line and pixel view. The two files were about 20 lines apart at v0.15.0.
2. The icon is new pixel art: an open treasure chest on a grassy hill under a night sky. No other game uses it.
3. On a phone held upright the Menu row uses tighter buttons. The wider pixel font made the row reach two thirds of the screen.
4. The loading screen reads "Waking the Hollow".
5. The version code goes from 1 to 2. v0.16.0 installs over v0.15.0 and keeps the saves.

## Judgment calls in v0.17.0 (confirmed by BC 2026-11-19)

1. The start screen and talk box for the two plain HTML games live in each game file, copied from By Lantern's Glow, not in the shared kit. Only these two HTML games have them.
2. The pixel start screen draws the night scene at a third of the screen size, so it reads as chunky pixels.

## Judgment calls in v0.18.0 (confirmed by BC 2026-11-19)

1. Records shows the game's own 18 stamps as its achievements, the same as Keeper of the Hollow. Ten Sets and Curator take longer than two hours. They were in the game before G4.10.
2. Change controls replaces the old controller rows in Settings, so keys and buttons live on one page. Old button choices carried over.
3. Menu, View and B cannot be picked, so the Menu and Back always work. Walking stays on the stick and D-pad.
4. Run has a keyboard key now (Shift), so Hold or Toggle works on keys too.
5. Sound is made in code, so there are no files for `loudness.py`. The sound runs through the kit mixer.
6. Backup codes stay the game's own `WV1:` codes (they already meet G5.19).

## Open items from v0.18.0

1. Release 8: Back at the top of every panel and both orientations (G5.30, G6.18). The web kit needs the header first.

