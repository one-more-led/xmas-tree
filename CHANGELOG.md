# Christmas tree firmware: what changed in each version

Every change that someone using or building a tree would notice goes here, under its version, when it is
made. `./publish.sh` takes a version's section from this file as the notes of the public release, and refuses
to publish a version that has no section. This file is public: write it for someone using a tree, without
notes on who asked for what (those belong in commit messages and `TODO.md`).

What the tree does, line by line, is in `SPEC.md`. Ideas and open work are in `TODO.md`; measurements of the hardware are in `HARDWARE.md`.

## 1.3.6
2026-12-22

- Display: a greeting too long to fit (more than 10 characters) now scrolls straight through. Before, it stopped for a
  second near its end, which looked like a stutter. A shorter greeting still stops in the middle for a second.

## 1.3.5
2026-12-20

- SD card: one missed answer no longer loses the card. The tree tries for 12 seconds to get it back before it says
  "No SD card", and keeps the song list meanwhile. With Keep playing on, the music then goes on by itself.
- SD card: the tree no longer checks the card while a song plays. A card pulled out during a song shows once the
  music stops.
- Setup has a new button, "Restart the tree". It then says whether the tree found its SD card.
- Technical info shows the last SD card fault: when it happened, what went wrong and whether the card came back.

## 1.3.4
2026-12-19

- The player on the page says what it is doing: "Playing" with the artist and the time left, or "Playing next, in 3:20"
  under the name of the song that comes next. With no song playing or due it says "Ready to play" in place of
  "Nothing playing".
- While the page names the next song, Play starts that song. Before, it played the last one again.

## 1.3.3
2026-12-18

- For finding faults: a tree its maker has unlocked for testing keeps a log of what happens on its SD card, in the
  folder `/Logs`. Every other tree writes no log.
- While the next song is waiting to start, the page names it: "Next: Jingle Bells in 3:20". Before, it only said
  "Next song in 3:20". The next button plays that song.
- Warm White has a white (silver) star and base.
- Blink on the tree has its second colour back: the blinking lights change to the base's colour. To blink in one
  colour, give the base the tree's colour or turn it Off; then they go dark instead.

## 1.3.2
2026-12-13

- New: "Keep playing" (Songs, Settings, and on the tree's own menu). On: when a song ends, another one starts. Off: the
  tree plays one song and stops.
- With Keep playing on, "Start a new song" says when: right away, or every 5, 10, 15 or 30 minutes or every hour,
  counted from the start of the last song. This takes the place of "After a song ends, play another", which counted
  from the end of the song and could not play songs back to back. A tree that was set to 5 minutes or more keeps
  playing; one set to Never plays one song and stops, as before.
- "Change the theme" when someone walks by works with Music Sync on too: the theme showing while no music plays changes,
  and Music Sync stays on.
- Tapping a colour or effect that is already selected no longer replaces your Custom theme with the theme showing.
- Blink on the tree uses only the colour chosen for the tree: the blinking lights go dark and come back, as before
  1.3.1. It keeps the slower speed.
- A tree left on for more than 24 days without playing a song starts one on motion again, and one left on that long
  without an SD card notices a card put in. Before, both needed a restart (the first also worked again after
  playing a song).

## 1.3.1
2026-12-13

- "Change the theme" waits for the "Stay on after motion" time to run out. The theme stays the same while people
  are around; the next visitor gets a new one.
- Blink is half as fast. On the tree the blinking lights change to the base's colour instead of going dark.
- An update over the internet stops the music before it starts, so it has more memory to work with.

## 1.3.0
2026-12-12

- A new page for phones and computers: themes, music and brightness on Home; songs, colours and effects,
  settings and setup one tap away.
- All songs shows the title and artist.
- The tree picture on the page shows what the tree's lights are doing.
- Stop is now Pause: Play goes on where the song was.
- Icy has moving stripes, like Candy Cane.
- The greeting on the display stops for a second before the second line follows.
- Fixed: the light check and the LED test page, broken since 1.2.24.
- Small security and reliability fixes.

## 1.2.24
2026-12-10

- For testing, without anyone at the tree: the tree can be told to act as if its motion sensor saw someone,
  a touch pad was pressed, the SD card was pulled out or put back, or time ran faster (a minute in a second,
  for the stay-on time and the song delay); its clock can be set, and it can be restarted. Its status now
  also tells what the motion sensor sees and what is on the display. All of it, and "Show the real lights",
  now works only on a tree its maker has unlocked for testing; on every other tree the switches do not show
  and none of it can be turned on.

## 1.2.23
2026-12-10

- The tree now asks for updates at the firmware's new address. Trees on older versions keep working: the
  old address forwards to the new one.

## 1.2.22
2026-12-10

- Motion sensor: "Stay on after motion" is now 5, 10 or 30 minutes or 1 hour. The 1 minute choice is gone; a
  tree that was set to 1 minute keeps it until another choice is picked.
- Motion sensor: the three buttons are now named "Wake", "Play a song" and "Change theme". They do the same
  as before.
- Time zones for Canada: Toronto is named with Eastern, British Columbia and Yukon with Arizona (no clock
  change), and new are Newfoundland (half-hour zone), Manitoba (Winnipeg) and Saskatchewan, Alberta. British
  Columbia, Alberta and Manitoba are listed without a clock change, as the 2026 time zone data has them.
- Clock: three more time zones: Beirut, with its own daylight saving dates; Saudi Arabia, Kuwait,
  Qatar, Bahrain; and UAE, Oman (Dubai).
- Config says things once: "Your songs" has the button "Add or remove", "Wi-Fi" has "Settings", and "Reset to
  defaults" has "Reset". The lines of text that repeated the headings are gone; what a reset erases and keeps
  is still asked before it happens.
- Config: the "Clock" card is now "Time zone" and holds only the list of zones.
- New, off as the tree comes: "Show the real lights" on the settings page (typed address `/settings`). With
  it on, the tree picture on the main page shows the colours the tree is sending to its LEDs, refreshed about
  five times a second, where it otherwise shows an imitation. It shows what is sent, so an LED that is broken
  still looks lit in the picture. Reset to defaults keeps the choice.
- Config: the user manual is now a small "User manual" pill, without its own card or text. On the home Wi-Fi
  it opens the manual as a PDF from the internet, shown by itself. "Release notes" under Technical info opens
  from the same place. The tree itself keeps only the steps for connecting it
  (page `/manual`), which is what the pill opens while the tree is on its own network, XmasTree.

## 1.2.21
2026-12-10

- A tree that remembers a Wi-Fi network it cannot reach (taken to another place, or the router is off) starts
  its own network, XmasTree, as before. A phone that joined XmasTree could be left without an address, so the
  page never opened. Fixed: the tree no longer searches for the remembered network all the time. It looks
  every 20 seconds in the first three minutes after start-up, then once a minute. While a device is
  connected to XmasTree it looks only every five minutes.

- A tree that was on the home Wi-Fi and loses it for five minutes (router replaced, Wi-Fi password changed)
  now starts XmasTree, so it can be given the new network. It keeps looking for the old one once a minute
  and drops XmasTree when it is back. Before, it stayed on no network until it was switched off and on.

- Config, Motion sensor: new option "Change theme on motion", off unless you turn it on. Each new motion puts
  on the next theme (Custom too, if you have one), at most every 30 seconds. It does nothing with Music Sync
  selected or while a song plays. It can only be on while "Play a song on motion" is off.

## 1.2.20
2026-12-10

- The greeting can be up to 40 characters, for example "Merry Christmas and Happy New Year" (it was 24). It
  scrolls across the tree's display, and across the page when it is too wide. Nothing to do on a tree that is
  updated: its greeting stays as it is. After "Go back" to an older version, that version shows the first 24
  characters.
- The page has an icon: a little Christmas tree next to the address in the browser, and on the home screen
  when the page is saved there.

## 1.2.19
2026-12-10

- Blink on the tree: each LED now blinks on its own timing, so about a third of the tree is dark at any moment
  and the tree never goes fully off. Before, the whole tree went on and off together. The star and the base
  still blink as a whole.
- Main page: today's date and the time show under the names, once the tree knows the time.
- The tree's own display says "No SD card" for 3 seconds after the time when there is no card.
- Updates: pressing Check, Update, Go back or installing a file while the tree is busy with its own update
  check now waits for it to finish. Before, the page showed "busy".
- Shuffle: the first song after the tree starts can be any song. Before, it was never the first one of the album.
- The LED strip is sent only as many LEDs as the layout has, not always 140.
- The tree picture is drawn on the main page only, not on the Wi-Fi, songs and light check pages.
- The picture shows Blink on the tree the way the tree does it.
- Settings: the two name lines are labelled "Greeting" and "Name" (they were "Heading" and "Family name").
- Config, Motion sensor: new option "Play a song on motion", off unless you turn it on. When someone moves and
  nothing is playing, the tree plays one song. It waits a minute after a song ends or is stopped before
  motion can start another, and does nothing in the first minute after power-up.
- Main page: a greeting too wide for the screen scrolls across it on one line, as on the tree's display. Before,
  it wrapped onto a second line.

## 1.2.18
2026-12-10

Less of the chip's own working memory in use. Nothing looks different except the last point.

- The song list with its titles and artists is kept in PSRAM, and so is the music analysis buffer.
- The page gets the song list only when it changes. Before, it came with every status answer, once a second
  to every open page.
- The status answers are put together in PSRAM.
- Music tab: with no SD card the player says "No SD card" where it said "Pick a song below or press play".
- A page left open while the tree gets a new version from somewhere else now loads itself again. Before, it
  kept running the old page against the new version (a page from before 1.2.18 has to be reloaded by hand once).

## 1.2.17
2026-12-10

- Updates: a newly installed version is kept only once the tree is back on the network it was updated over
  and its own page answers. If that has not happened 3 minutes after the restart, the tree goes back to the
  version it had by itself. Before, running for 30 seconds was enough.
- Config, Firmware update: "Go back to version x" restarts the tree into the version it ran before the last
  update. Shown only when that version is still whole in the tree and is 1.2.12 or newer.

## 1.2.16
2026-12-10

- SD card: the tree looks for a card every 3 seconds while it has none, so a card put in while the tree is on
  is taken into use without a restart.
- SD card: the tree notices within about 6 seconds when the card is pulled out or stops answering. The song
  stops and the song list is emptied; lights, themes, the page and updates carry on.
- Music tab: says "No SD card" when there is none.

## 1.2.15
2026-12-10

New look for the page. Every setting is still there.

- Lights: Star, Tree and Base are folded to one row each. The row shows the colour, the effect and the effect
  while music plays; tapping it opens the zone's settings.
- Lights: Music Sync is an on/off switch under the themes instead of a chip among them.
- Lights: Brightness and Theme have their own cards. Effect choices are drawn as pills.
- All tabs: softer cards with gold headings, and a green glow behind the top of the page.

## 1.2.14
2026-12-09

- Technical info: the Release notes link opens the full list of changes, all versions, newest first.
- Technical info: the extra memory row is labelled "PSRAM". SD card use below 1% shows "under 1%", not "0%".

## 1.2.13
2026-12-09

- Config tab: a new folded **Technical info** section replaces About. It shows software, Wi-Fi, hardware
  and memory details in one place, with a link to the release notes. The Wi-Fi card keeps its status line
  and button; its signal, access point and address rows moved into the new section.

## 1.2.12
2026-12-09

Security review. No change to how the tree is used.

- The tree now only answers requests addressed to itself (its address or `xmastree.local`), and takes
  commands from its own page only. Before, a web page on another site, open in a browser on the same Wi-Fi,
  could have controlled the tree.
- A stray control character in a greeting, a Wi-Fi name or an MP3's title could make the page stop loading.
  Such characters are now left out.
- Versions before 1.2.12 are no longer accepted over Wi-Fi. Going back that far is done over USB.
- An update is refused during the 30 seconds in which a just-installed version proves itself.
- At most 300 songs per album are listed.

## 1.2.11
2026-12-09

- The firmware is about 106,000 bytes smaller, which leaves more room for later versions. The web page and
  the manual are stored compressed (they also load faster), and the built-in library's error messages on USB
  are left out.
- Fixed: an update from the internet could be refused as "not a firmware for this tree" if the first piece of
  the download arrived very short.
- Volume: the ten levels are now evenly spaced in loudness. Before, level 5 was barely audible and almost
  all of the range sat in levels 7 to 10. Level 10 is as loud as it was; the lower levels are louder.
- Music Sync with no music playing now shows the theme that was selected before it, instead of a dark tree
  with a blinking star. When a song starts it follows the music; when the song ends the earlier theme is back.
  On the page Music Sync is now a switch next to the themes: tap it to turn it on or off, and pick any theme
  while it is on. Both are marked. The Star, Tree and Base cards show the theme's colours and effects, with
  "While music plays: Spectrum".
- While an update runs, the page asks the tree for its status once a second instead of twice.

## 1.2.10
2026-12-09

- Firmware is now signed. From this version on, a tree installs a new firmware over Wi-Fi (from the internet
  or with "Install from a file") only if it carries the maker's signature. A file from anyone else is
  refused and the tree keeps running what it has.
- Because of that, a tree on 1.2.10 or later no longer accepts versions before 1.2.10 over Wi-Fi. Going back
  to one of those, or to the original firmware, is done over USB.
- Flashing over USB works as before.

## 1.2.9
2026-12-09

- After the Wi-Fi name and password have moved into the chip, the two files on the SD card are now deleted,
  not left behind empty.

## 1.2.8
2026-12-09

- The Wi-Fi name and password are now kept in the tree's chip instead of in two text files on the SD card,
  where anyone who pulled the card could read the password. Nothing to do: at the first start with this
  version the tree copies them from the card into the chip, checks the copy, and half a minute later writes
  over and empties the two files on the card.
- The tree now remembers its network without an SD card in it.
- A card prepared with a network in `/Customer/SSID.txt` and `/Customer/PWD.txt` still works as a way to
  give a tree its Wi-Fi: the tree takes it over at start-up in the same way.
- Going back to a version before 1.2.8, or to the original firmware, means setting the Wi-Fi up again.

## 1.2.7
2026-12-09

- The display no longer shows the tree's Wi-Fi address after the greeting and the time. The address is still
  the last item of the touch menu ("WiFi address") and on the page under Config, About.
- New download for makers: `full-install.bin`, the whole flash in one file, for a chip that was never
  programmed. Tested on one tree.

## 1.2.6
2026-12-08

- **The More tab is now called Config.**
- **Clock (time zone) and Reset to defaults moved to the Config tab (was More).** The hidden Settings page keeps only what
  the maker sets per tree: Names and LED layout.

## 1.2.5
2026-12-08

- **Firmware update and About moved to the More tab.** It was on the hidden Settings page, which a phone's home-screen
  app cannot reach (no address bar). The "Version x is available" box on the main page opens it there. "Up to
  date" now names the version.
- About shows the tree's free working memory and the lowest it has been since the tree started (to find out
  whether many open pages or an update check bring it close to running out).

## 1.2.4
2026-12-08

- No change for users. Published to test the update from an iPhone, the daily check's notice on the main
  page and the page reloading itself after an update.

## 1.2.3
2026-12-08

- **Daily check.** The tree asks the update server once a day by itself (first time two minutes after it
  starts, never while a song plays). When there is a newer version, the main page shows "Version x is
  available. Tap to update." and Settings shows the "Update to version x" button. Installing is still a
  button someone presses.
- The Firmware update card no longer repeats the version; it is in About, right below.
- After an update the page reloads itself, so it shows the new version's page without a manual reload, with
  "Done. The tree now runs version x."
- The tree tells the browser not to keep an old copy of its page (a precaution; a stale page after a reload
  was not observed).

## 1.2.2
2026-12-08

- The Firmware update card says less: "This tree runs version x", one button at a time
  ("Check for updates", or "Update to version x" once one is found), "Version x is available." / "Up to date.".
  The warnings (goes dark, do not unplug) are in the confirmation prompt.
- Wording: after the restart the page says "Verifying the update…" instead of "Checking that it keeps
  running (30 seconds)…".

## 1.2.1
2026-12-08

- No change for users. Published to test "Check for updates" and the update from the internet on the first
  tree, from 1.2.0.

## 1.2.0
2026-12-08

- **Check for updates.** Settings, "Firmware update" has a "Check for updates" button. The tree asks the
  update server for the newest version; if it is higher than its own, an "Update to version x" button appears.
  The tree needs home Wi-Fi with internet for this.
- **Update from the internet.** "Update to version x" has the tree download the new version itself, check it
  (size, file type, SHA-256) and install it. No file to find or pick.
- **Install from a file** is still there, folded away, for a tree that cannot reach the internet.
- **Progress you can trust.** The percentage shown during an update now comes from the tree (what it has
  actually written), with a spinner. Before, it jumped to 100% at once.
- **"Done" means done.** The page says "Done" only after the new version has run for 30 seconds and the tree
  has kept it. Before, it could report the old version although the update had worked.
- For builders: `./publish.sh` publishes a version to the public firmware repository;
  the build no longer puts the computer's home folder path into the firmware.

## 1.1.0
2026-12-08

- **Firmware update over Wi-Fi.** Settings, "Firmware update": pick a `firmware.bin` and the tree installs it
  and restarts. Settings, songs and Wi-Fi are kept.
- **Roll-back.** A new version has to run for 30 seconds before the tree keeps it. If it crashes or restarts
  before that, the tree goes back to the version it had.
- **"Updating to version x"** on the page and on the tree's display while an update runs. A file that is not
  this firmware is refused before anything is sent.
- **One USB flash needed to get here.** The flash layout changed to two program slots (2,031,616 bytes
  each). A tree on the original firmware or on 1.0.x is flashed once over USB with three files
  (`FLASHING.md`); after that, updates go over Wi-Fi.
- About shows when the firmware was built.
- For builders: `flash.sh` writes all three files, requires all three to verify, and tries a write without a
  reset when the chip stops answering; `FLASHING.md` describes the BOOT-button recovery.

## 1.0.1
2026-12-08

- **Setup network protected.** The tree's own "XmasTree" network now needs a code (WPA2). The code is made
  once per tree, kept across power cuts, and shown on the tree's display while the tree is not on home Wi-Fi.
  Before, the network was open and the home Wi-Fi password crossed it unprotected.
- **Guided light check** (Settings, "Check the lights"): steps through the last LED of the base, the tree and
  the star so the LED layout can be set by looking at the tree.
- Star default is 10 LEDs. Counts differ from tree to tree; the light check sets them.
- **User manual as a page** on the tree (More, "User manual") with a way back; the PDF trapped iPhones.
- **Reset to defaults** keeps the LED layout, the names and the time zone.
- The main page appears complete instead of one part first.
- "While music plays" effect rows are folded into one line each.
- If the tree joins a network but cannot save the details to the card, it says so instead of "Joined".
- Smaller firmware: the manual PDF and the AAC, FLAC, Opus and Vorbis decoders were taken out (the tree plays
  MP3 only). 2,415,008 bytes became 1,783,904.

## 1.0.0
2026-12-07

- First version of the rebuilt firmware, replacing the one the tree came with. Same features: themes for
  base, tree and star, music from the SD card, touch pads, display, motion wake, a web page served by the
  tree. New: the page itself, Music Sync, the song file manager, Wi-Fi setup from the page.
