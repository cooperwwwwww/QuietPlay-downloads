# QuietPlay 2.2.38

QuietPlay 2.2.38 adds noise suppression to your mic, brings Google into Find a song, and redesigns the whole app.

- **Noise suppression:** **Music through mic** now cleans your voice before your friends hear it. Choose **Off**, **Normal** (the default) or **Strong**. It turns down fans, hum, hiss and typing. Your music is never filtered. It runs on your PC, and nothing is recorded or uploaded. It was tested with computer voices, so if you sound thin or cut off, try **Normal** or **Off**, and please report it.
- **Find a song, with Google:** **Search Google for these words** looks up the line you sang or typed, in your browser. Google's hum search only exists in its phone app, so for humming QuietPlay shows the steps, and you type the name it gives you into **Song name from Google** to find the song in QuietPlay. It also says when your microphone is opening, hears soft voices better, and handles typed words in scripts such as Hindi and Thai.
- **A redesigned app:** a clearer sidebar with more room for playlists, Home with **Resume** and **Shuffle my music** at the top, playlists as covers (or a list), Play buttons that stay in reach while you scroll, and a tidier player bar, Now playing panel, queue, lyrics view and settings. Custom themes keep text readable on the colors you choose.
- **Quicker Home:** it opened faster than 2.2.37 in our tests, with about a third fewer items to draw.
- **Fixed:** dropping a playlist onto another one could add the wrong song; the **X** in Up next did nothing on queued songs; **Ctrl+J** opened Home instead of the song that's playing; pausing and playing from the top of a list restarted it; a playlist description couldn't be removed; keyboard focus was lost after closing menus; and changing your microphone while another was opening kept the old one.

**Already on 2.2.16 to 2.2.37:** the **Update now** notice above the player does it in one click, or open **Settings → Updates → Check for updates** (about **8.3 MB** from 2.2.34 to 2.2.37, **25.4 MB** from 2.2.24 to 2.2.33, **40.6 MB** from 2.2.16 to 2.2.23). **On 2.2.7 to 2.2.15:** the same steps (about **40.6 MB**). **On 2.2.2, 2.2.3 or 2.2.4:** the same steps, with **Download changed files** (about **40.6 MB**). Your music, library, playlists and settings stay in place.

**On 2.2.1:** run `QuietPlayUpdater.exe` from this release for a direct changed-file upgrade. **On 2.2.0:** install `QuietPlay-2.2.38-Windows-Setup.exe` once over the existing app to enable file updates. Full setup is available for new PCs and repairs.

Catalog data comes from Deezer's public catalog and Apple's iTunes Search; more search results come from Audius and Bandcamp; artist bios come from Wikipedia (CC BY-SA) and link to their article. Lyrics come from LRCLIB. QuietPlay is not affiliated with Google or AHA Music. Windows 10/11, 64-bit. Official release manifests are signed and every changed file's SHA-256 is checked. QuietPlay is still not Windows Authenticode-signed, so Windows may show a SmartScreen warning; see the [Windows security guide](https://github.com/cooperwwwwww/QuietPlay-downloads/blob/main/FAQ.md#windows-protected-your-pc). Verify downloads with `SHA256SUMS.txt`. Only download music you have permission to save. The OBS appearance editor remains unreleased.

---

# QuietPlay 2.2.37

QuietPlay 2.2.37 helps you find any song by humming, keeps your place in the list, and has a cleaner look.

- **Hum any song:** open **Find a song** (the waveform button in the search bar) and choose **Hum**. Google doesn't offer its hum search to other apps, so QuietPlay shows a code with Google's instructions for the Google app on your phone, or opens AHA Music, a separate free website with ads, in your browser. Both happen outside QuietPlay and those services receive your recording; come back and search for the name they give you. **Hum a song you own (beta)** still works inside QuietPlay and stays on your PC.
- **Sing or say the words:** one or two misheard words no longer hide the right song as often, and the best match comes first. Clear speech still works much better than singing.
- **Fixed: losing your place.** After a song from the queue, a deleted song or a damaged file, the list carries on from where you were instead of starting over.
- **Fixed:** a damaged song stopping the music with crossfade on; **Next** staying on a song that is on Repeat one; music staying paused after a microphone error; the microphone staying open if the Find a song window was closed or restarted at the wrong moment; lyrics marked as missing for hours after a short network drop.
- **Cleaner and quicker:** a redesigned Find a song window, faster page changes, Settings keeps its place when you switch category, no gap in the Now playing panel, its button also closes it, and all your playlists are reachable on short windows.
- **Lighter:** less background work while paused or idle, and mood playlists build faster in big libraries.

**Already on 2.2.16 to 2.2.36:** the **Update now** notice above the player does it in one click, or open **Settings → Updates → Check for updates** (about **8.3 MB** from 2.2.34 to 2.2.36, **25.3 MB** from 2.2.24 to 2.2.33, **40.5 MB** from 2.2.16 to 2.2.23). **On 2.2.7 to 2.2.15:** the same steps (about **40.5 MB**). **On 2.2.2, 2.2.3 or 2.2.4:** the same steps, with **Download changed files** (about **40.5 MB**). Your music, library, playlists and settings stay in place.

**On 2.2.1:** run `QuietPlayUpdater.exe` from this release for a direct changed-file upgrade. **On 2.2.0:** install `QuietPlay-2.2.37-Windows-Setup.exe` once over the existing app to enable file updates. Full setup is available for new PCs and repairs.

Catalog data comes from Deezer's public catalog and Apple's iTunes Search; more search results come from Audius and Bandcamp; artist bios come from Wikipedia (CC BY-SA) and link to their article. Lyrics come from LRCLIB. QuietPlay is not affiliated with Google or AHA Music. Windows 10/11, 64-bit. Official release manifests are signed and every changed file's SHA-256 is checked. QuietPlay is still not Windows Authenticode-signed, so Windows may show a SmartScreen warning; see the [Windows security guide](https://github.com/cooperwwwwww/QuietPlay-downloads/blob/main/FAQ.md#windows-protected-your-pc). Verify downloads with `SHA256SUMS.txt`. Only download music you have permission to save. The OBS appearance editor remains unreleased.
---

# QuietPlay 2.2.36

QuietPlay 2.2.36 makes lyrics match the song and tidies the look.

- **Fixed: Earlier and Later worked backwards.** Pressing **Earlier** in the lyrics view made the lyrics later. The buttons now do what they say, and the label shows the direction ("0.5 s earlier", "In sync"). Timing you already set keeps working as before.
- **The right version's timing:** lyrics timed for another recording (the album cut when you have the video, a remaster, a live take) used to be accepted when up to 18 seconds off. QuietPlay now compares the versions of the right length and uses the timing most of them agree on. If only a different-length version exists it is still shown, with a note that it may drift.
- **No more lyrics from another song:** weak last-resort matches are refused.
- **Retry works:** wrong lyrics used to be saved next to the song, where Retry and Clear cache could not replace them. Now only verified timing is saved, and **Retry** looks online again and replaces lyrics QuietPlay saved itself. A lyrics file you wrote yourself is never replaced. For a song that already has wrong lyrics, play it and press **Settings → Lyrics → Retry current song** once.
- **A cleaner look:** the current lyric line stands out and lines are easier to tell apart; the volume slider is no longer squeezed (below 1700 px wide, Bass/Mid/Treble live in the Equalizer button); Home's filter row, cover alignment, page titles and divider lines are calmer.

**Already on 2.2.16 to 2.2.35:** the **Update now** notice above the player does it in one click, or open **Settings → Updates → Check for updates** (about **8.3 MB** from 2.2.34 or 2.2.35, **25.3 MB** from 2.2.24 to 2.2.33, **40.5 MB** from 2.2.16 to 2.2.23). **On 2.2.7 to 2.2.15:** the same steps (about **40.5 MB**). **On 2.2.2, 2.2.3 or 2.2.4:** the same steps, with **Download changed files** (about **40.5 MB**). Your music, library, playlists and settings stay in place.

**On 2.2.1:** run `QuietPlayUpdater.exe` from this release for a direct changed-file upgrade. **On 2.2.0:** install `QuietPlay-2.2.36-Windows-Setup.exe` once over the existing app to enable file updates. Full setup is available for new PCs and repairs.

Catalog data comes from Deezer's public catalog and Apple's iTunes Search; more search results come from Audius and Bandcamp; artist bios come from Wikipedia (CC BY-SA) and link to their article. Lyrics come from LRCLIB. Windows 10/11, 64-bit. Official release manifests are signed and every changed file's SHA-256 is checked. QuietPlay is still not Windows Authenticode-signed, so Windows may show a SmartScreen warning; see the [Windows security guide](https://github.com/cooperwwwwww/QuietPlay-downloads/blob/main/FAQ.md#windows-protected-your-pc). Verify downloads with `SHA256SUMS.txt`. Only download music you have permission to save. The OBS appearance editor remains unreleased.

---

# QuietPlay 2.2.35

QuietPlay 2.2.35 can find a song from a line you say or sing, uses less CPU, and looks tidier.

- **Find a song by voice:** press the waveform button in the search bar, then say or sing a line from the song. Windows turns your words into text on your PC and QuietPlay searches for the song; you can also type or correct the words. It works best when the line is said clearly, close to the microphone, in a quiet room. Songs you own play at once; others open in online search.
- **Hum it (beta):** no free service recognises humming, so QuietPlay matches your hum against the songs in **your library**. Tick **Hum (beta)** once so it can learn their melodies in the background (about a second per song; it waits while you play a game). It works best on songs with a clear lead melody and will miss on busy tracks.
- **Private:** your voice is recorded only while it listens, stays in memory on your PC and is never saved or uploaded. Only the recognised words are sent to the song search (Apple's iTunes Search).
- **Less CPU:** the window rests while it is minimized or hidden; the visualizer is only analysed and drawn while it is on screen; small animations no longer make the window redraw constantly.
- **Tidier look:** Add music and Gaming mode share one row so more playlists fit, the sidebar fits short windows and the collapsed view, the Music through mic page matches the rest of the app, icons have one weight and the page you are on gets a filled icon, and keyboard focus is easier to see.

**Already on 2.2.16 to 2.2.34:** the **Update now** notice above the player does it in one click, or open **Settings → Updates → Check for updates** (about **8.3 MB** from 2.2.34, **25.3 MB** from 2.2.24 to 2.2.33, **40.5 MB** from 2.2.16 to 2.2.23). **On 2.2.7 to 2.2.15:** the same steps (about **40.5 MB**). **On 2.2.2, 2.2.3 or 2.2.4:** the same steps, with **Download changed files** (about **40.5 MB**). Your music, library, playlists and settings stay in place.

**On 2.2.1:** run `QuietPlayUpdater.exe` from this release for a direct changed-file upgrade. **On 2.2.0:** install `QuietPlay-2.2.35-Windows-Setup.exe` once over the existing app to enable file updates. Full setup is available for new PCs and repairs.

Catalog data comes from Deezer's public catalog and Apple's iTunes Search; more search results come from Audius and Bandcamp; artist bios come from Wikipedia (CC BY-SA) and link to their article. Windows 10/11, 64-bit. Official release manifests are signed and every changed file's SHA-256 is checked. QuietPlay is still not Windows Authenticode-signed, so Windows may show a SmartScreen warning; see the [Windows security guide](https://github.com/cooperwwwwww/QuietPlay-downloads/blob/main/FAQ.md#windows-protected-your-pc). Verify downloads with `SHA256SUMS.txt`. Only download music you have permission to save. The OBS appearance editor remains unreleased. Speech recognition uses the recogniser built into Windows and needs a Windows speech language to be installed.

---

# QuietPlay 2.2.34

QuietPlay 2.2.34 fixes the wrong song playing, adds Music through mic and a real Gaming mode, and makes your music sound better.

- **Fixed: it said one song was playing but played another.** When a song couldn't be opened (a damaged or half-downloaded file, or a slow PC starting the decoder), QuietPlay showed the new title while the previous song kept playing. Now the old song stops, the song is skipped and a message says why. The player also no longer freezes after a damaged song, shuffle no longer gets stuck on one, Up next always shows the song that really plays next, and the queue's **Play now** always plays the song you clicked.
- **Music through mic:** a new tab in the sidebar. Your music goes into a virtual microphone, mixed with your real mic, so people in Discord, games and calls hear your voice and your music together, while you keep hearing it yourself. Separate music and mic volume, mute, live meters and a 3-step guide. It uses the free VB-CABLE driver (one-click install from the tab). Your mic is only used while you have it turned on.
- **Gaming mode:** the button at the bottom of the sidebar. On **Auto** it switches on by itself while a full-screen game runs. QuietPlay then uses as little CPU as it can: no visualizer, animations or blur, fewer updates, background refreshes paused. The music sounds exactly the same.
- **Better sound:** songs at 44.1 kHz (most CD rips and purchases) and hi-res files are converted with a high-quality resampler, so treble is no longer dulled or distorted. A larger audio buffer stops crackles when the app is busy (clicking the search bar could cause them). Downloads on **auto** quality now keep the best quality (high-quality MP3, or the original Opus/M4A stream untouched) instead of about 128 kbps.
- **Lighter:** the seek bar and clock update 4 times a second instead of every screen frame, and clicking the search bar no longer rebuilds every mood.

**Already on 2.2.16 to 2.2.33:** the **Update now** notice above the player does it in one click, or open **Settings → Updates → Check for updates** (about **25.3 MB** from 2.2.24 to 2.2.33, a bit more than usual because the downloader was updated; **40.5 MB** from 2.2.16 to 2.2.23). **On 2.2.7 to 2.2.15:** the same steps (about **40.5 MB**). **On 2.2.2, 2.2.3 or 2.2.4:** the same steps, with **Download changed files** (about **40.5 MB**). Your music, library, playlists and settings stay in place.

**On 2.2.1:** run `QuietPlayUpdater.exe` from this release for a direct changed-file upgrade. **On 2.2.0:** install `QuietPlay-2.2.34-Windows-Setup.exe` once over the existing app to enable file updates. Full setup is available for new PCs and repairs.

Catalog data comes from Deezer's public catalog and Apple's iTunes Search; more search results come from Audius and Bandcamp; artist bios come from Wikipedia (CC BY-SA) and link to their article. Windows 10/11, 64-bit. Official release manifests are signed and every changed file's SHA-256 is checked. QuietPlay is still not Windows Authenticode-signed, so Windows may show a SmartScreen warning; see the [Windows security guide](https://github.com/cooperwwwwww/QuietPlay-downloads/blob/main/FAQ.md#windows-protected-your-pc). Verify downloads with `SHA256SUMS.txt`. Only download music you have permission to save. The OBS appearance editor remains unreleased. VB-CABLE is a free driver by VB-Audio; QuietPlay only offers to install the copy included in its download.

---

# QuietPlay 2.2.33

QuietPlay 2.2.33 brings **QuietPlay Wrapped**: your year in music, every December.

- **Your year as stories:** open **Wrapped** in the sidebar, the banner on Home or the button on **Your listening**. Full-screen slides show your minutes, top genres, artists and songs, a song for every season, your biggest month and day, and the song you couldn't stop replaying. Click the sides or use the arrow keys to move; hold or press **Space** to pause.
- **Play along:** guess your minutes, your #1 artist and your most played song before each reveal.
- **Listening age and personality:** find out how old your taste sounds (from the release years of what you play) and what kind of listener you are.
- **Keep it:** save your top songs as a playlist, or shuffle them, from the summary card.
- **Private:** Wrapped is made on your PC from what you played since January 1. Only the release years of your top songs are looked up online, when your files don't have them. It shows up only in December.

**Already on 2.2.16 to 2.2.32:** the **Update now** notice above the player does it in one click, or open **Settings → Updates → Check for updates** (about **8.2 MB** from 2.2.28 to 2.2.32, **25.2 MB** from 2.2.24 to 2.2.27, **40.4 MB** from 2.2.16 to 2.2.23). **On 2.2.7 to 2.2.15:** the same steps (about **40.4 MB**). **On 2.2.2, 2.2.3 or 2.2.4:** the same steps, with **Download changed files** (about **40.4 MB**). Your music, library, playlists and settings stay in place.

**On 2.2.1:** run `QuietPlayUpdater.exe` from this release for a direct changed-file upgrade of about **40.5 MB**. **On 2.2.0:** install `QuietPlay-2.2.33-Windows-Setup.exe` once over the existing app to enable file updates. Full setup is available for new PCs and repairs.

Catalog data comes from Deezer's public catalog and Apple's iTunes Search; more search results come from Audius and Bandcamp; artist bios come from Wikipedia (CC BY-SA) and link to their article. Windows 10/11, 64-bit. Official release manifests are signed and every changed file's SHA-256 is checked. QuietPlay is still not Windows Authenticode-signed, so Windows may show a SmartScreen warning; see the [Windows security guide](https://github.com/cooperwwwwww/QuietPlay-downloads/blob/main/FAQ.md#windows-protected-your-pc). Verify downloads with `SHA256SUMS.txt`. Only download music you have permission to save. The OBS appearance editor remains unreleased.

---

# QuietPlay 2.2.32

QuietPlay 2.2.32 adds playlist folders, as requested in [issue #3](https://github.com/cooperwwwwww/QuietPlay-downloads/issues/3).

- **Playlist folders:** in **Playlists**, press **New folder**, then drag playlists onto it, or right-click any playlist and choose **Move to folder**. Folders show in Playlists and in the sidebar, open and close with a click, and remember how you left them.
- **Play a whole folder:** **Play** and **Shuffle** on a folder play every playlist in it; its menu also has **Add to queue**, **Rename** and **Delete folder**.
- **Safe to tidy:** deleting a folder keeps its playlists. To take a playlist out of a folder, drag it onto **Playlists** in the sidebar or choose **Remove from** in **Move to folder**.

**Already on 2.2.16 to 2.2.31:** the **Update now** notice above the player does it in one click, or open **Settings → Updates → Check for updates**. About **8.2 MB** from 2.2.28 to 2.2.31, **25.2 MB** from 2.2.24 to 2.2.27, **40.4 MB** from 2.2.16 to 2.2.23. **On 2.2.7 to 2.2.15:** the same steps (about **40.4 MB**). **On 2.2.2, 2.2.3 or 2.2.4:** the same steps, with **Download changed files** (about **40.4 MB**). Your music, library, playlists and settings stay in place.

**On 2.2.1:** run `QuietPlayUpdater.exe` from this release for a direct changed-file upgrade of about **40.5 MB**. **On 2.2.0:** install `QuietPlay-2.2.32-Windows-Setup.exe` once over the existing app to enable file updates. Full setup is available for new PCs and repairs.

Catalog data comes from Deezer's public catalog and Apple's iTunes Search; more search results come from Audius and Bandcamp; artist bios come from Wikipedia (CC BY-SA) and link to their article. Windows 10/11, 64-bit. Official release manifests are signed and every changed file's SHA-256 is checked. QuietPlay is still not Windows Authenticode-signed, so Windows may show a SmartScreen warning; see the [Windows security guide](https://github.com/cooperwwwwww/QuietPlay-downloads/blob/main/FAQ.md#windows-protected-your-pc). Verify downloads with `SHA256SUMS.txt`. Only download music you have permission to save. The OBS appearance editor remains unreleased.

---

# QuietPlay 2.2.31

QuietPlay 2.2.31 puts Home and Discover on one page with far more music to explore, adds a Downloaded songs tab, and makes Smart shuffle the shuffle.

- **One Home, about ten times more to explore:** Discover's listening stats, every mix and your library's genres are now on Home, along with playlists with each of your top artists, playlists for your genres, for 20 moods and activities and for every decade, the most popular playlists, and a radio of new songs for each of your top artists. Rows further down load as you scroll. Filter with **All**, **Made for you**, **Playlists** and **New music**.
- **Downloaded songs:** a new tab in the sidebar (or **Alt+D**) with every song you've downloaded, with **Play**, **Shuffle**, a genre filter and sorting.
- **Smart shuffle is the shuffle:** it's on by default, and the shuffle button and **S** simply turn it on and off. If you turn it off, it stays off.
- **Fixed:** on narrow windows the player bar squeezed the song name to a few letters; your listening stats now always sit in one even row.

**Already on 2.2.16 to 2.2.30:** the **Update now** notice above the player does it in one click, or open **Settings → Updates → Check for updates** (about **8.2 MB** from 2.2.28 to 2.2.30, **25.2 MB** from 2.2.24 to 2.2.27, **40.4 MB** from 2.2.16 to 2.2.23). **On 2.2.7 to 2.2.15:** the same steps (about **40.4 MB**). **On 2.2.2, 2.2.3 or 2.2.4:** the same steps, with **Download changed files** (about **40.4 MB**). Your music, library, playlists and settings stay in place.

**On 2.2.1:** run `QuietPlayUpdater.exe` from this release for a direct changed-file upgrade of about **40.5 MB**. **On 2.2.0:** install `QuietPlay-2.2.31-Windows-Setup.exe` once over the existing app to enable file updates. Full setup is available for new PCs and repairs.

Catalog data comes from Deezer's public catalog and Apple's iTunes Search; more search results come from Audius and Bandcamp; artist bios come from Wikipedia (CC BY-SA) and link to their article. Windows 10/11, 64-bit. Official release manifests are signed and every changed file's SHA-256 is checked. QuietPlay is still not Windows Authenticode-signed, so Windows may show a SmartScreen warning; see the [Windows security guide](https://github.com/cooperwwwwww/QuietPlay-downloads/blob/main/FAQ.md#windows-protected-your-pc). Verify downloads with `SHA256SUMS.txt`. Only download music you have permission to save. The OBS appearance editor remains unreleased.

---

# QuietPlay 2.2.30

QuietPlay 2.2.30 fixes the Up next card, makes it more useful, and adds keyboard shortcuts for shuffle, repeat and mute.

- **Fixed:** long song names no longer push the Up next card past the edge of the Now playing panel (which also showed a sideways scrollbar). They end in "…" instead.
- **A better Up next:** right-click a song for its menu, point at it and press **×** to take it out of Up next, see each song's length, and open the full queue with **Queue**. With Smart shuffle on, songs it added are marked ✦ and a line shows what it's playing less of right now, with **Reset**.
- **New keys:** **S** turns on Shuffle, then Smart shuffle, then off; **R** goes through Repeat all, Repeat this song and off; **M** mutes and unmutes. They're listed under **F1** and don't fire while you're typing.
- **Very long names** of albums, playlists and the playing song stop at two lines; point at them to see the whole name.

**Already on 2.2.16 to 2.2.29:** the **Update now** notice above the player does it in one click, or open **Settings → Updates → Check for updates** (about **8.2 MB** from 2.2.28 or 2.2.29, **25.2 MB** from 2.2.24 to 2.2.27, **40.4 MB** from 2.2.16 to 2.2.23). **On 2.2.7 to 2.2.15:** the same steps (about **40.4 MB**). **On 2.2.2, 2.2.3 or 2.2.4:** the same steps, with **Download changed files** (about **40.4 MB**). Your music, library, playlists and settings stay in place.

**On 2.2.1:** run `QuietPlayUpdater.exe` from this release for a direct changed-file upgrade of about **40.5 MB**. **On 2.2.0:** install `QuietPlay-2.2.30-Windows-Setup.exe` once over the existing app to enable file updates. Full setup is available for new PCs and repairs.

Catalog data comes from Deezer's public catalog and Apple's iTunes Search; more search results come from Audius and Bandcamp; artist bios come from Wikipedia (CC BY-SA) and link to their article. Windows 10/11, 64-bit. Official release manifests are signed and every changed file's SHA-256 is checked. QuietPlay is still not Windows Authenticode-signed, so Windows may show a SmartScreen warning; see the [Windows security guide](https://github.com/cooperwwwwww/QuietPlay-downloads/blob/main/FAQ.md#windows-protected-your-pc). Verify downloads with `SHA256SUMS.txt`. Only download music you have permission to save. The OBS appearance editor remains unreleased.

---

# QuietPlay 2.2.29

QuietPlay 2.2.29 adds Smart shuffle and stops playing the same songs over and over.

- **Smart shuffle:** press the shuffle button again (Off → Shuffle → Smart shuffle, marked ✦). It learns as you listen: a song you skip doesn't come back this session, each skip makes that song's genre and artist less likely for about an hour (each song you finish makes them more likely again), what's coming up reorders the moment you skip, and after every few songs it mixes in a song from your library that fits.
- **Far fewer repeats:** shuffle and autoplay no longer pick songs you heard in the last few hours, played already this session, or skipped this session, as long as there's something else to play. The same artist doesn't play twice in a row.
- **Better autoplay:** when a list ends, autoplay chooses from many more similar songs, freshly each time. Before, it gave the same picks all day.
- Albums and playlists you play in order, and **Repeat one**, play exactly as before.

**Already on 2.2.16 to 2.2.28:** the **Update now** notice above the player does it in one click, or open **Settings → Updates → Check for updates** (about **8.2 MB** from 2.2.28, **25.2 MB** from 2.2.24 to 2.2.27, **40.4 MB** from 2.2.16 to 2.2.23). **On 2.2.7 to 2.2.15:** the same steps (about **40.4 MB**). **On 2.2.2, 2.2.3 or 2.2.4:** the same steps, with **Download changed files** (about **40.4 MB**). Your music, library, playlists and settings stay in place.

**On 2.2.1:** run `QuietPlayUpdater.exe` from this release for a direct changed-file upgrade of about **40.5 MB**. **On 2.2.0:** install `QuietPlay-2.2.29-Windows-Setup.exe` once over the existing app to enable file updates. Full setup is available for new PCs and repairs.

Catalog data comes from Deezer's public catalog and Apple's iTunes Search; more search results come from Audius and Bandcamp; artist bios come from Wikipedia (CC BY-SA) and link to their article. Windows 10/11, 64-bit. Official release manifests are signed and every changed file's SHA-256 is checked. QuietPlay is still not Windows Authenticode-signed, so Windows may show a SmartScreen warning; see the [Windows security guide](https://github.com/cooperwwwwww/QuietPlay-downloads/blob/main/FAQ.md#windows-protected-your-pc). Verify downloads with `SHA256SUMS.txt`. Only download music you have permission to save. The OBS appearance editor remains unreleased.

---

# QuietPlay 2.2.28

QuietPlay 2.2.28 downloads the original song, not the clean version with the curse words muted or bleeped.

- **Originals, not clean edits:** downloads used to pick the official music video's audio, which is often the censored cut, because YouTube Music's song search had stopped returning results. QuietPlay now finds the album track again and, when a song has both, takes the explicit original over the clean edition.
- **No clean uploads by mistake:** uploads labelled clean, censored, radio edit, edited or bleeped are never picked, unless that word is part of the song's real title.
- **Search and Audius too:** online search shows the original when a song is listed twice, and the Audius fallback skips clean versions.
- **Prefer clean versions?** Turn on **Skip explicit songs** in **Settings → Search & Downloads → Advanced download options**.

Songs you downloaded before stay as they are; download one again to get the original.

**Already on 2.2.16 to 2.2.27:** the **Update now** notice above the player does it in one click, or open **Settings → Updates → Check for updates** (about **25.0 MB** from 2.2.27, **25.2 MB** from 2.2.24 to 2.2.26, **40.4 MB** from 2.2.16 to 2.2.23). **On 2.2.7 to 2.2.15:** the same steps (about **40.4 MB**). **On 2.2.2, 2.2.3 or 2.2.4:** the same steps, with **Download changed files** (about **40.4 MB**). Your music, library, playlists and settings stay in place.

**On 2.2.1:** run `QuietPlayUpdater.exe` from this release for a direct changed-file upgrade of about **40.4 MB**. **On 2.2.0:** install `QuietPlay-2.2.28-Windows-Setup.exe` once over the existing app to enable file updates. Full setup is available for new PCs and repairs.

Catalog data comes from Deezer's public catalog and Apple's iTunes Search; more search results come from Audius and Bandcamp; artist bios come from Wikipedia (CC BY-SA) and link to their article. Windows 10/11, 64-bit. Official release manifests are signed and every changed file's SHA-256 is checked. QuietPlay is still not Windows Authenticode-signed, so Windows may show a SmartScreen warning; see the [Windows security guide](https://github.com/cooperwwwwww/QuietPlay-downloads/blob/main/FAQ.md#windows-protected-your-pc). Verify downloads with `SHA256SUMS.txt`. Only download music you have permission to save. The OBS appearance editor remains unreleased.

---

# QuietPlay 2.2.27

QuietPlay 2.2.27 brings a Home page like Spotify's, with far more recommendations, an About the artist card in Now playing, genres to browse, and more places to find music.

- **A new Home:** a greeting, filter chips (**All**, **Music for you**, **New music**, **Your songs**), quick access to Liked Songs, your playlists and mixes, and about 20 rows of cards. Rows include **Made for you**, **Recommended for today** (about 100 songs you don't have yet), **Jump back in**, **Your top artists**, **More from artists you love**, **Because you listen to…**, **More like…**, **Release Radar**, **Albums you might like**, **New & notable**, **Top songs right now**, **Popular playlists**, **Top albums**, **Popular artists** and **Your favorite albums**. Point at a card and press play.
- **About the artist** in Now playing: the artist's photo, fans, **Follow** and their bio (with **Read more** and the Wikipedia link), plus **Credits** for the song.
- **Browse all** in Search: colorful genre tiles, each opening a page of the genre's artists and playlists.
- **More places to find music:** online search also shows songs from **Audius** (artists upload their own music) and **Bandcamp**. When YouTube Music, YouTube, SoundCloud, Piped and Bandcamp don't have a song, the download tries **Audius**, using only a close match (same title and artist, no remix or cover), tagged with its cover and saved in your chosen format.
- **Rows always line up:** every row of cards has same-size cards and scrolls a page at a time, and grids never end with a short row.
- **Fixed:** recommendations no longer stop short when Deezer's catalog asks QuietPlay to slow down.

**Already on 2.2.16 to 2.2.26:** the **Update now** notice above the player does it in one click, or open **Settings → Updates → Check for updates** (about **8.2 MB** from 2.2.24 to 2.2.26, **23.4 MB** from 2.2.16 to 2.2.23). **On 2.2.7 to 2.2.15:** the same steps (about **23.4 MB**). **On 2.2.2, 2.2.3 or 2.2.4:** the same steps, with **Download changed files** (about **40.4 MB**). Your music, library, playlists and settings stay in place.

**On 2.2.1:** run `QuietPlayUpdater.exe` from this release for a direct changed-file upgrade of about **40.4 MB**. **On 2.2.0:** install `QuietPlay-2.2.27-Windows-Setup.exe` once over the existing app to enable file updates. Full setup is available for new PCs and repairs.

Catalog data comes from Deezer's public catalog and Apple's iTunes Search; more search results come from Audius and Bandcamp; artist bios come from Wikipedia (CC BY-SA) and link to their article. Windows 10/11, 64-bit. Official release manifests are signed and every changed file's SHA-256 is checked. QuietPlay is still not Windows Authenticode-signed, so Windows may show a SmartScreen warning; see the [Windows security guide](https://github.com/cooperwwwwww/QuietPlay-downloads/blob/main/FAQ.md#windows-protected-your-pc). Verify downloads with `SHA256SUMS.txt`. Only download music you have permission to save. The OBS appearance editor remains unreleased.

---

# QuietPlay 2.2.26

QuietPlay 2.2.26 brings online music, Spotify-style: artists, albums, playlists and charts, a Release Radar, live notifications, and proper offline and online modes.

- **Search artists, albums and playlists:** search results have Artists, Albums and Playlists tabs next to the songs.
- **Artist pages:** Follow, fans, popular songs, the discography (albums, singles, compilations), Fans also like, playlists featuring the artist, and a bio from Wikipedia. Your library's artist pages show these below your own songs.
- **Album, playlist and chart pages:** every song with a 30-second preview and Download. Songs you have say **In library**, and **Save & download** never downloads them again. **Charts and new music** has the Top 50, New & notable, top albums, top artists and popular playlists.
- **Release Radar** on Home: new releases from the last month by artists you follow or play most.
- **Notifications as they happen:** a bell in the top bar shows new releases from your artists, finished downloads and available updates, with an unread count.
- **Offline and online modes:** QuietPlay notices when you lose or get back your connection. Offline, your library, mixes, moods and pages you've opened still work; recommendations, online search and downloads come back on their own. **Work offline** (in the bell menu and Settings → Playback) stops all internet use.
- **Recommended songs under your playlists,** based on what's in them, and **Your year in music** on Your listening, a recap of your minutes, top artist and top songs.
- **More downloads succeed:** downloads try YouTube, YouTube Music, SoundCloud, Piped and Bandcamp until one has the song, and online search also checks Apple's iTunes catalog, so more songs turn up.
- **Up next you can edit:** drag the songs coming next into any order, or **Mix up** to shuffle them.
- **Delete from this PC:** in any song's menu. The file goes to the Recycle Bin and the song leaves your library.
- **Fixed:** the mini player's volume slider now works; in volume view, a clock button takes you back to the song time.
- **Sharing your screen on Discord?** With Stream audio on, Discord hears the music twice; QuietPlay now tells you once if Discord is running.

**Already on 2.2.16 to 2.2.25:** the **Update now** notice above the player does it in one click, or open **Settings → Updates → Check for updates** (about **8.1 MB** from 2.2.24 and 2.2.25, **23.3 MB** from 2.2.16 to 2.2.23). **On 2.2.7 to 2.2.15:** the same steps (about **23.3 MB**). **On 2.2.2, 2.2.3 or 2.2.4:** the same steps, with **Download changed files** (about **40.4 MB**). Your music, library, playlists and settings stay in place.

**On 2.2.1:** run `QuietPlayUpdater.exe` from this release for a direct changed-file upgrade of about **40.4 MB**. **On 2.2.0:** install `QuietPlay-2.2.26-Windows-Setup.exe` once over the existing app to enable file updates. Full setup is available for new PCs and repairs.

Catalog data comes from Deezer's public catalog and Apple's iTunes Search; artist bios come from Wikipedia (CC BY-SA) and link to their article. Windows 10/11, 64-bit. Official release manifests are signed and every changed file's SHA-256 is checked. QuietPlay is still not Windows Authenticode-signed, so Windows may show a SmartScreen warning; see the [Windows security guide](https://github.com/cooperwwwwww/QuietPlay-downloads/blob/main/FAQ.md#windows-protected-your-pc). Verify downloads with `SHA256SUMS.txt`. Only download music you have permission to save. The OBS appearance editor remains unreleased.

---

# QuietPlay 2.2.25

QuietPlay 2.2.25 looks and feels smoother, and its recommendations stop suggesting songs you already have.

- **Recommendations skip songs you already have:** New songs, songs from your artists and every Made for you playlist now leave out songs in your library, even when the names differ a little (remasters, featured artists, "The").
- **Smooth transitions:** pages slide in gently, Settings sections ease in, the Now playing panel slides in from the side, and a new song's cover and title fade in. Covers fade in as they load, buttons press in slightly, and like, shuffle and repeat give a small pop. Everything turns off when Windows is set to reduce animations, or with reduced motion in QuietPlay's settings.
- **Up next shows five songs:** Now playing lists the next five songs instead of one; click one to play it.
- **Small conveniences:** point at any name cut off with "…" to see it in full, and click the page you're on in the sidebar to jump back to the top.

**Already on 2.2.16 to 2.2.24:** the **Update now** notice above the player does it in one click, or open **Settings → Updates → Check for updates** (about **8.1 MB** from 2.2.24, **23.3 MB** from 2.2.16 to 2.2.23). **On 2.2.7 to 2.2.15:** the same steps (about **23.3 MB**). **On 2.2.2, 2.2.3 or 2.2.4:** the same steps, with **Download changed files** (about **40.4 MB**). Your music, library, playlists and settings stay in place.

**On 2.2.1:** run `QuietPlayUpdater.exe` from this release for a direct changed-file upgrade of about **40.4 MB**. **On 2.2.0:** install `QuietPlay-2.2.25-Windows-Setup.exe` once over the existing app to enable file updates. Full setup is available for new PCs and repairs.

Windows 10/11, 64-bit. Official release manifests are signed and every changed file's SHA-256 is checked. QuietPlay is still not Windows Authenticode-signed, so Windows may show a SmartScreen warning; see the [Windows security guide](https://github.com/cooperwwwwww/QuietPlay-downloads/blob/main/FAQ.md#windows-protected-your-pc). Verify downloads with `SHA256SUMS.txt`. Only download music you have permission to save. The OBS appearance editor remains unreleased.

---

# QuietPlay 2.2.24

QuietPlay 2.2.24 is smoother and quicker, with true one-click updates.

- **One-click updates, ready at launch:** QuietPlay checks for updates while it opens, so the notice is there as soon as the window is. Press **Update now** and it downloads, installs and restarts on its own, with no extra steps or confirmation box. The same button is in **Settings → Updates**.
- **No more audio breaking up while recommendations refresh:** rebuilding Made for you now takes about a second instead of tying up the computer, so playback stays smooth when you refresh starter picks, songs or playlists.
- **New headphones and speakers are noticed right away:** QuietPlay asks whether to play there within about a second of connecting them.
- **Previews keep working:** song previews in recommendations no longer stop playing after the recommendations have been open for a while.
- **One place to bring things in:** **Settings → Playback → Import your music**. Restoring a QuietPlay backup or a library export is now under **Other ways** there. Dropping a file anywhere while importing goes to the import, and no "Drop to add to your library" box stays on screen.
- **The new black-and-white logo** on QuietPlay's shortcuts, the taskbar and the official updater.

**Already on 2.2.16 to 2.2.23:** the **Update now** notice above the player does it in one click, or open **Settings → Updates → Check for updates** (about **23.3 MB** this time, because the official updater gets the new logo too). **On 2.2.7 to 2.2.15:** the same steps (about **23.3 MB**). **On 2.2.2, 2.2.3 or 2.2.4:** the same steps, with **Download changed files** (about **40.4 MB**). Your music, library, playlists and settings stay in place.

**On 2.2.1:** run `QuietPlayUpdater.exe` from this release for a direct changed-file upgrade of about **40.4 MB**. **On 2.2.0:** install `QuietPlay-2.2.24-Windows-Setup.exe` once over the existing app to enable file updates. Full setup is available for new PCs and repairs.

Windows 10/11, 64-bit. Official release manifests are signed and every changed file's SHA-256 is checked. QuietPlay is still not Windows Authenticode-signed, so Windows may show a SmartScreen warning; see the [Windows security guide](https://github.com/cooperwwwwww/QuietPlay-downloads/blob/main/FAQ.md#windows-protected-your-pc). Verify downloads with `SHA256SUMS.txt`. Only download music you have permission to save. The OBS appearance editor remains unreleased.

---

# QuietPlay 2.2.23

QuietPlay 2.2.23 imports your music the way Spotify does.

- **Import your music:** in **Settings → Playback → Import your music**, press **Get started**. TuneMyMusic opens in your browser: choose the app your music is in now (Spotify, Apple Music, YouTube Music, Amazon Music, Tidal, Deezer, SoundCloud and more), sign in there, pick your liked songs and playlists, and choose **Export to file**. Drop the file into QuietPlay and its recommendations learn your taste. Nothing is downloaded, no playlists are created, and QuietPlay never asks for your passwords. Playlist links, data exports and typed artists are still under **Other ways**. [Step-by-step guide](https://github.com/cooperwwwwww/QuietPlay-downloads/blob/main/USER_GUIDE.md#bring-your-taste-from-other-apps)
- **More new songs on Home:** Made for you → New songs now shows up to 90 songs (was 36).
- Includes everything from 2.2.22: about twice as many recommendations, Made for you filling the row in three rows at every window size, no duplicate downloads, and the queue opening over the page in small windows.

TuneMyMusic is a separate service, not affiliated with QuietPlay, with its own terms and privacy policy.

**Already on 2.2.16 to 2.2.22:** the **Update now** notice above the player does it in one click, or open **Settings → Updates → Check for updates** (about **8.1 MB**). **On 2.2.7 to 2.2.15:** the same steps (about **23.3 MB**). **On 2.2.2, 2.2.3 or 2.2.4:** the same steps, with **Download changed files** (about **40.3 MB**). Your music, library, playlists and settings stay in place.

**On 2.2.1:** run `QuietPlayUpdater.exe` from this release for a direct changed-file upgrade of about **40.3 MB**. **On 2.2.0:** install `QuietPlay-2.2.23-Windows-Setup.exe` once over the existing app to enable file updates. Full setup is available for new PCs and repairs.

Windows 10/11, 64-bit. Official release manifests are signed and every changed file's SHA-256 is checked. QuietPlay is still not Windows Authenticode-signed, so Windows may show a SmartScreen warning; see the [Windows security guide](https://github.com/cooperwwwwww/QuietPlay-downloads/blob/main/FAQ.md#windows-protected-your-pc). Verify downloads with `SHA256SUMS.txt`. Only download music you have permission to save. The OBS appearance editor remains unreleased.

---

# QuietPlay 2.2.22

QuietPlay 2.2.22 recommends a lot more, and can learn your taste from the apps you already use.

- **Bring your taste from other apps:** in **Settings → Playback → Listening and recommendations**, choose Spotify, Apple Music, YouTube Music, Deezer, Tidal, Amazon Music, SoundCloud or Last.fm. Then paste a public playlist link (Spotify, Apple Music, Deezer) or choose the app's data export. QuietPlay learns which artists and songs you like there and recommends more like them. Nothing is downloaded and no playlists are created, and you can remove a source at any time. QuietPlay never asks for your passwords. [Step-by-step guide](https://github.com/cooperwwwwww/QuietPlay-downloads/blob/main/USER_GUIDE.md#bring-your-taste-from-other-apps)
- **About twice as many recommendations:** recommendations start from up to 24 of your artists (was 12) and explore up to 56 related artists (was 28). Made for you can have up to eight "Because you play" playlists, plus a new **Fresh faces** playlist of artists you've never played.
- **Made for you fills the whole row** in three rows at every window size, from small windows to full screen on large monitors.
- **No duplicate downloads:** songs already in your library say **In your library** in online search (click to play), **Download all** skips them, and a song you already have is never downloaded again.
- **Small windows:** the Now playing / Queue panel opens over the page instead of squeezing it.

**Already on 2.2.16 to 2.2.21:** the **Update now** notice above the player does it in one click, or open **Settings → Updates → Check for updates** (about **8.1 MB**). **On 2.2.7 to 2.2.15:** the same steps (about **23.3 MB**). **On 2.2.2, 2.2.3 or 2.2.4:** the same steps, with **Download changed files** (about **40.3 MB**). Your music, library, playlists and settings stay in place.

**On 2.2.1:** run `QuietPlayUpdater.exe` from this release for a direct changed-file upgrade of about **40.3 MB**. **On 2.2.0:** install `QuietPlay-2.2.22-Windows-Setup.exe` once over the existing app to enable file updates. Full setup is available for new PCs and repairs.

Windows 10/11, 64-bit. Official release manifests are signed and every changed file's SHA-256 is checked. QuietPlay is still not Windows Authenticode-signed, so Windows may show a SmartScreen warning; see the [Windows security guide](https://github.com/cooperwwwwww/QuietPlay-downloads/blob/main/FAQ.md#windows-protected-your-pc). Verify downloads with `SHA256SUMS.txt`. Only download music you have permission to save. The OBS appearance editor remains unreleased.

---

# QuietPlay 2.2.21

QuietPlay 2.2.21 shows more of Made for you at a glance.

- **Mixes in a grid:** the Mixes tab in Made for you lays your mixes out in two or three rows instead of one long row, so you can see most of them without scrolling. The other mixes are still one arrow away.
- Includes everything from 2.2.20: one-click updates, faster search and recommendations, queue removal, the sleep timer button, Settings in the sidebar, audio that follows Windows and the in-app VB-CABLE install.

**Already on 2.2.16 to 2.2.20:** open **Settings → Updates → Check for updates**, then **Update now** (about **8.0 MB**); on 2.2.20 the notice above the player does it in one click. **On 2.2.7 to 2.2.15:** the same steps (about **23.2 MB**). **On 2.2.2, 2.2.3 or 2.2.4:** the same steps, with **Download changed files** (about **40.3 MB**). Your music, library, playlists and settings stay in place.

**On 2.2.1:** run `QuietPlayUpdater.exe` from this release for a direct changed-file upgrade of about **40.3 MB**. **On 2.2.0:** install `QuietPlay-2.2.21-Windows-Setup.exe` once over the existing app to enable file updates. Full setup is available for new PCs and repairs.

Windows 10/11, 64-bit. Official release manifests are signed and every changed file's SHA-256 is checked. QuietPlay is still not Windows Authenticode-signed, so Windows may show a SmartScreen warning; see the [Windows security guide](https://github.com/cooperwwwwww/QuietPlay-downloads/blob/main/FAQ.md#windows-protected-your-pc). Verify downloads with `SHA256SUMS.txt`. Only download music you have permission to save. The OBS appearance editor remains unreleased.

---

# QuietPlay 2.2.20

QuietPlay 2.2.20 makes updating one click, makes the app noticeably faster, and makes Settings easier to find.

- **One-click updates:** QuietPlay checks for updates by itself and shows a small notice when one is ready. Press **Update now** and it downloads, verifies, installs and restarts. **Later** hides the notice until the next version.
- **Faster:** online search results arrive in about a third of a second (they used to take several seconds), search starts sooner after you stop typing, and Made for you, mood cards and mood pages open instantly.
- **Remove songs from the queue:** songs coming up from what's playing have a remove button. It only takes them out of this play-through; nothing is deleted or disliked.
- **Sleep timer button** in the player bar. It lights up while a timer is running.
- **Settings is easier to find:** a **Settings** entry in the sidebar, a close (X) button, **Audio** first, and Navidrome as a Settings tab instead of a sidebar item.
- **Visualizer:** moved to **Settings → Appearance**, the style preview fills its whole box, and **Spectrum** is the new default.
- **Made for you** is a tidy row on Home with **Mixes**, **New songs** and **Playlists** tabs, with nothing to collapse.
- **Audio follows Windows:** playback goes to the device Windows is using. When you connect headphones or speakers that Windows doesn't switch to, QuietPlay asks whether to play there. This update moves anyone with a fixed output device back to following Windows once; you can still pick a device in Settings → Audio.
- **VB-CABLE for OBS installs from the app:** **Install VB-CABLE** in Settings → Streaming runs VB-Audio's own installer after one Windows approval.
- **Quiz for new listeners** now uses the app's own chips and settings rows, and asks how many new artists to mix in and whether to skip explicit songs.
- **Fixed:** saving a mood or starter playlist could fail with "This recommendation changed" after Home refreshed. Dropdown lists and scrollbars now follow dark themes.

**Already on 2.2.16 to 2.2.19:** open **Settings → Updates → Check for updates**, then **Update now** (about **8.0 MB**). **On 2.2.7 to 2.2.15:** the same steps (about **23.2 MB**). **On 2.2.2, 2.2.3 or 2.2.4:** the same steps, with **Download changed files** (about **40.3 MB**). Your music, library, playlists and settings stay in place.

**On 2.2.1:** run `QuietPlayUpdater.exe` from this release for a direct changed-file upgrade of about **40.3 MB**. **On 2.2.0:** install `QuietPlay-2.2.20-Windows-Setup.exe` once over the existing app to enable file updates. Full setup is available for new PCs and repairs.

Windows 10/11, 64-bit. Official release manifests are signed and every changed file's SHA-256 is checked. QuietPlay is still not Windows Authenticode-signed, so Windows may show a SmartScreen warning; see the [Windows security guide](https://github.com/cooperwwwwww/QuietPlay-downloads/blob/main/FAQ.md#windows-protected-your-pc). Verify downloads with `SHA256SUMS.txt`. Only download music you have permission to save. The OBS appearance editor remains unreleased.

---

# QuietPlay 2.2.19

QuietPlay 2.2.19 gives new listeners music to start with, and tidies up Settings.

- **Taste quiz for new listeners:** three quick, skippable questions (the genres you like, a few artists, and the moods you listen in). It opens once for libraries with fewer than 25 songs, and anyone can take or retake it from the **Search** page. Your answers stay on your PC.
- **Starter picks on Home:** songs and playlists to start with, built from the playlists Deezer's genre editors publish and the most popular songs of the artists you picked and artists like them. There's a starter mix, one playlist per genre and one per mood, and each has **Save & download**. Songs you already have are left out, and the artists you pick also shape the mood pages.
- **Settings fits narrow windows:** buttons like Crossfade's "3 s" no longer split over two lines when the window or the Now playing panel makes Settings narrow. A wide control moves under its description instead.
- **Decades spelled out:** playlists say **2000s**, **2010s** and **2020s** instead of 00s, 10s and 20s, and the Throwback mood now mixes the 80s, 90s and 2000s.

**Already on 2.2.16, 2.2.17 or 2.2.18:** open **Settings → Updates → Check for updates → Download update → Update and restart** (about **8.0 MB**). **On 2.2.7 to 2.2.15:** the same steps (about **23.2 MB**). **On 2.2.2, 2.2.3 or 2.2.4:** the same steps, with **Download changed files** (about **40.2 MB**). Your music, library, playlists and settings stay in place.

**On 2.2.1:** run `QuietPlayUpdater.exe` from this release for a direct changed-file upgrade of about **40.3 MB**. **On 2.2.0:** install `QuietPlay-2.2.19-Windows-Setup.exe` once over the existing app to enable file updates. Full setup is available for new PCs and repairs.

Windows 10/11, 64-bit. Official release manifests are signed and every changed file's SHA-256 is checked. QuietPlay is still not Windows Authenticode-signed, so Windows may show a SmartScreen warning; see the [Windows security guide](https://github.com/cooperwwwwww/QuietPlay-downloads/blob/main/FAQ.md#windows-protected-your-pc). Verify downloads with `SHA256SUMS.txt`. Only download music you have permission to save. The OBS appearance editor remains unreleased.

---

# QuietPlay 2.2.18

QuietPlay 2.2.18 makes the new search look and feel like the rest of the app, and gives every mood more to explore.

- **Search that fits QuietPlay:** mood cards now look like your mixes on Home, with artwork from your own songs, and the search panel uses the app's colours, chips and rows. It follows every theme, including Light.
- **More on each mood page:** your songs first (with Show all), then **5 to 10 playlists from Deezer's editors** that fit your taste, each with **Save & download** and a preview window, then **new songs** for the mood. Playlists that share nothing with your library are left out.
- **Fixed:** the Downloads panel ran off the edge when a playlist had a long name.
- **Fixed:** the search panel could reopen over a page after opening a mood or artist.
- Includes everything from 2.2.17: mood mixes, the Search page, up to 100 online results, Save & download for recommended playlists, faster volume, smooth pause and the damaged songs check.

**Already on 2.2.16 or 2.2.17:** open **Settings → Updates → Check for updates → Download update → Update and restart** (about **8.0 MB**). **On 2.2.7 to 2.2.15:** the same steps (about **23.2 MB**). **On 2.2.2, 2.2.3 or 2.2.4:** the same steps, with **Download changed files** (about **40.2 MB**). Your music, library, playlists and settings stay in place.

**On 2.2.1:** run `QuietPlayUpdater.exe` from this release for a direct changed-file upgrade of about **40.3 MB**. **On 2.2.0:** install `QuietPlay-2.2.18-Windows-Setup.exe` once over the existing app to enable file updates. Full setup is available for new PCs and repairs.

Windows 10/11, 64-bit. Official release manifests are signed and every changed file's SHA-256 is checked. QuietPlay is still not Windows Authenticode-signed, so Windows may show a SmartScreen warning; see the [Windows security guide](https://github.com/cooperwwwwww/QuietPlay-downloads/blob/main/FAQ.md#windows-protected-your-pc). Verify downloads with `SHA256SUMS.txt`. Only download music you have permission to save. The OBS appearance editor remains unreleased.

---

# QuietPlay 2.2.17

QuietPlay 2.2.17 makes it much easier to find music, adds mood mixes, and makes playback feel quicker and smoother.

- **New search:** click the search box for moods, recent searches and quick picks, plus a tip for pasting **Spotify playlist, album or song links** to see and download every song. While you type, QuietPlay offers shortcuts to a mood, artist, playlist or genre.
- **Search page:** a new **Search** item in the sidebar. Tell QuietPlay how you feel ("kinda down", "need energy for the gym"), pick one of 11 moods, browse by genre, or try **Surprise me**, **Never played**, **Forgotten favorites**, **Most played** and **Recently added**.
- **Mood mixes:** your songs for each mood (Chill, Happy, Sad, Energetic, Focus, Party, Workout, Romantic, Sleep, Throwback, Road trip), picked with the mood playlists Deezer's editors publish plus your own genres, likes and listening, with new songs for that mood to preview or download. Mood data is saved, so mixes keep working offline.
- **More online results:** online search can show up to **100** songs (was 15).
- **Save & download recommended playlists:** every recommended playlist has a button that adds it to your playlists and downloads all its songs into it.
- **Faster volume:** volume and EQ changes are heard within about 60 ms (120 ms on Bluetooth), down from 180 ms (400 ms), without bringing back crackling.
- **Smooth pause and play:** a short fade instead of a hard cut, so speakers and headphones don't pop; skipping and seeking are click-free too.
- **Damaged songs:** Settings → Library → Check for damaged songs finds files that won't play and lets you show or remove them.

**Already on 2.2.16:** open **Settings → Updates → Check for updates → Download update → Update and restart** (about **8.0 MB**). **On 2.2.7 to 2.2.15:** the same steps (about **23.2 MB**). **On 2.2.2, 2.2.3 or 2.2.4:** the same steps, with **Download changed files** (about **40.2 MB**). Your music, library, playlists and settings stay in place.

**On 2.2.1:** run `QuietPlayUpdater.exe` from this release for a direct changed-file upgrade of about **40.3 MB**. **On 2.2.0:** install `QuietPlay-2.2.17-Windows-Setup.exe` once over the existing app to enable file updates. Full setup is available for new PCs and repairs.

Windows 10/11, 64-bit. Official release manifests are signed and every changed file's SHA-256 is checked. QuietPlay is still not Windows Authenticode-signed, so Windows may show a SmartScreen warning; see the [Windows security guide](https://github.com/cooperwwwwww/QuietPlay-downloads/blob/main/FAQ.md#windows-protected-your-pc). Verify downloads with `SHA256SUMS.txt`. Only download music you have permission to save. The OBS appearance editor remains unreleased.

---

# QuietPlay 2.2.16

QuietPlay 2.2.16 is a bug-fix update.

- **Update progress bars work:** the update screen's bar used to jump straight to full (the updater reported 0–100 where the bar expected 0–1), and the updater window's bar stayed empty while installing. Now Settings → Updates shows a moving bar while checking, real download progress and a verifying step, and the updater window moves while checking, downloading and installing each file. You will see this from your next update onwards.
- **Band names stay whole:** "The Mamas & the Papas", "Echo & the Bunnymen" and similar bands are no longer split into two artists (which also confused genre and cover lookups). Collaborations such as "Drake & The Weeknd" are still split.
- **File names:** songs without tags named like "01 Artist - Title" no longer keep the track number in the artist name. Artists such as 50 Cent and 21 Savage are left alone.
- **Damaged files:** a damaged or non-audio file now says it can't be played, instead of showing a technical error.
- Includes everything from 2.2.15: Next works offline, no background retry loop while offline, and smooth audio (including Bluetooth).

**Already on 2.2.7 to 2.2.15:** open **Settings → Updates → Check for updates → Download update → Update and restart** (about **23.2 MB**, including the improved updater window). **On 2.2.2, 2.2.3 or 2.2.4:** the same steps, with **Download changed files** (about **40.2 MB**). Your music, library, playlists and settings stay in place.

**On 2.2.1:** run `QuietPlayUpdater.exe` from this release for a direct changed-file upgrade of about **40.2 MB**. **On 2.2.0:** install `QuietPlay-2.2.16-Windows-Setup.exe` once over the existing app to enable file updates. Full setup is available for new PCs and repairs.

Windows 10/11, 64-bit. Official release manifests are signed and every changed file's SHA-256 is checked. QuietPlay is still not Windows Authenticode-signed, so Windows may show a SmartScreen warning; see the [Windows security guide](https://github.com/cooperwwwwww/QuietPlay-downloads/blob/main/FAQ.md#windows-protected-your-pc). Verify downloads with `SHA256SUMS.txt`. Only download music you have permission to save. The OBS appearance editor remains unreleased.

---

# QuietPlay 2.2.15

QuietPlay 2.2.15 fixes Next saying "End of the list", most often while offline.

- **Fixed:** since 2.2.12, songs were not counted as playable right after QuietPlay started, until the library was next saved. Online that happens on its own within moments, but offline it does not, so **Next**, **shuffle**, **Add to queue** and mixes could stop with "End of the list." They now work straight away, online or offline.
- Includes everything from 2.2.14: no background retry loop while offline, and a larger audio buffer so playback no longer crackles (with an extra-safe buffer for Bluetooth).

**Already on 2.2.14:** open **Settings → Updates → Check for updates → Download update → Update and restart** (about **7.8 MB**). **On 2.2.7 to 2.2.13:** the same steps (about **8.0 MB**). **On 2.2.4:** the same steps (about **25.0 MB**). **On 2.2.2 or 2.2.3:** the same steps, with **Download changed files** (about **40.2 MB**). Your music, library, playlists and settings stay in place.

**On 2.2.1:** run `QuietPlayUpdater.exe` from this release for a direct changed-file upgrade of about **40.2 MB**. **On 2.2.0:** install `QuietPlay-2.2.15-Windows-Setup.exe` once over the existing app to enable file updates. Full setup is available for new PCs and repairs.

Windows 10/11, 64-bit. Official release manifests are signed and every changed file's SHA-256 is checked. QuietPlay is still not Windows Authenticode-signed, so Windows may show a SmartScreen warning; see the [Windows security guide](https://github.com/cooperwwwwww/QuietPlay-downloads/blob/main/FAQ.md#windows-protected-your-pc). Verify downloads with `SHA256SUMS.txt`. Only download music you have permission to save. The OBS appearance editor remains unreleased.

---

# QuietPlay 2.2.14

QuietPlay 2.2.14 works properly offline and plays without crackling.

- **Works offline:** online recommendations used to retry every few seconds while your PC was offline, keeping QuietPlay busy and filling its logs. They now wait before trying again (2 minutes, growing to 30), show that you are offline, keep what you already had, and come back as soon as you reconnect.
- **No more crackling:** QuietPlay now gives your speakers or headphones a larger audio buffer, so a busy moment in the app no longer interrupts the sound. Measured on a real PC under load: 51 audio dropouts in 10 seconds before, none after.
- **Bluetooth:** Bluetooth headphones and speakers get an extra-safe buffer. If Windows plays through a headset's hands-free (phone call) connection, which always sounds muffled and crackly, QuietPlay tells you which output to choose instead.
- Includes everything from 2.2.13 and earlier, including the optional Navidrome add-on.

**Already on 2.2.7, 2.2.8, 2.2.9, 2.2.11, 2.2.12 or 2.2.13:** open **Settings → Updates → Check for updates → Download update → Update and restart** (about **8.0 MB**). **On 2.2.4:** the same steps (about **25.0 MB**). **On 2.2.2 or 2.2.3:** the same steps, with **Download changed files** (about **40.2 MB**). Your music, library, playlists and settings stay in place.

**On 2.2.1:** run `QuietPlayUpdater.exe` from this release for a direct changed-file upgrade of about **40.2 MB**. **On 2.2.0:** install `QuietPlay-2.2.14-Windows-Setup.exe` once over the existing app to enable file updates. Full setup is available for new PCs and repairs.

Windows 10/11, 64-bit. Official release manifests are signed and every changed file's SHA-256 is checked. QuietPlay is still not Windows Authenticode-signed, so Windows may show a SmartScreen warning; see the [Windows security guide](https://github.com/cooperwwwwww/QuietPlay-downloads/blob/main/FAQ.md#windows-protected-your-pc). Verify downloads with `SHA256SUMS.txt`. Only download music you have permission to save. The OBS appearance editor remains unreleased.

---

# QuietPlay 2.2.13

QuietPlay 2.2.13 gives the Navidrome add-on its own Settings tab and makes it reconnect on its own.

- **Settings → Navidrome:** once the add-on is installed it gets a tab of its own with everything in one place: connection, library, streaming quality, what is shared with your server, and storage.
- **Automatic reconnect:** if your server goes offline, its songs leave your library and QuietPlay checks every minute, bringing them back automatically when the server returns.
- **New settings:** streaming quality (original down to 96 kbps), check for new songs automatically, connect when QuietPlay starts, use server songs in mixes and radio, and separate switches for sending plays, now playing and likes to your server.
- **Tools:** test the connection, clear the listening history kept on this PC, and clear the cover art cache.
- **Fixed:** with a lower streaming quality, songs now fall back to original quality on servers that cannot convert them (servers without FFmpeg), instead of not playing.
- Tested against a real Navidrome 0.64.2 server: sign-in, browsing, MP3 and FLAC playback, cover art, likes, play counts, and the server going offline and coming back.

**Already on 2.2.7, 2.2.8, 2.2.9, 2.2.11 or 2.2.12:** open **Settings → Updates → Check for updates → Download update → Update and restart** (about **7.9 MB**). **On 2.2.4:** the same steps (about **25.0 MB**). **On 2.2.2 or 2.2.3:** the same steps, with **Download changed files** (about **40.2 MB**). Your music, library, playlists and settings stay in place, including your Navidrome sign-in.

**On 2.2.1:** run `QuietPlayUpdater.exe` from this release for a direct changed-file upgrade of about **40.2 MB**. **On 2.2.0:** install `QuietPlay-2.2.13-Windows-Setup.exe` once over the existing app to enable file updates. Full setup is available for new PCs and repairs.

Windows 10/11, 64-bit. Official release manifests are signed and every changed file's SHA-256 is checked. QuietPlay is still not Windows Authenticode-signed, so Windows may show a SmartScreen warning; see the [Windows security guide](https://github.com/cooperwwwwww/QuietPlay-downloads/blob/main/FAQ.md#windows-protected-your-pc). Verify downloads with `SHA256SUMS.txt`. Only download music you have permission to save. The OBS appearance editor remains unreleased.

---

# QuietPlay 2.2.12

QuietPlay 2.2.12 adds an optional **Navidrome add-on**, so you can play music from your own music server alongside the songs on your PC.

- **Optional, off by default:** tick **Navidrome music server support** during setup, or install it any time in **Settings → Advanced → Add-ons**. Works with Navidrome and other Subsonic-compatible servers.
- **Mixed or separate:** choose whether server songs join your library (Home, artists, albums, liked songs and search) or stay on their own **Navidrome** page with albums, artists, playlists and search.
- **Seamless when offline:** if the server goes offline or you sign out, its songs quietly leave your library and come back when it returns. What you listened to is kept, so recommendations keep learning from it.
- Plays and likes are sent back to your server. Your password is never saved; QuietPlay keeps a sign-in token protected by Windows.
- Includes everything from 2.2.11 and earlier: more cover art, Retry for failed downloads, playback that follows your sound device, and downloads that try other sources.

**Already on 2.2.7, 2.2.8, 2.2.9 or 2.2.11:** open **Settings → Updates → Check for updates → Download update → Update and restart** (about **7.9 MB**). **On 2.2.4:** the same steps (about **25.0 MB**). **On 2.2.2 or 2.2.3:** the same steps, with **Download changed files** (about **40.2 MB**). Your music, library, playlists and settings stay in place. Updating does not turn the add-on on.

**On 2.2.1:** run `QuietPlayUpdater.exe` from this release for a direct changed-file upgrade of about **40.2 MB**. **On 2.2.0:** install `QuietPlay-2.2.12-Windows-Setup.exe` once over the existing app to enable file updates. Full setup is available for new PCs and repairs.

Windows 10/11, 64-bit. Official release manifests are signed and every changed file's SHA-256 is checked. QuietPlay is still not Windows Authenticode-signed, so Windows may show a SmartScreen warning; see the [Windows security guide](https://github.com/cooperwwwwww/QuietPlay-downloads/blob/main/FAQ.md#windows-protected-your-pc). Verify downloads with `SHA256SUMS.txt`. Only download music you have permission to save. The OBS appearance editor remains unreleased.

---

# QuietPlay 2.2.11

QuietPlay 2.2.11 finds more cover art and tidies up song titles.

- **More cover art:** when MusicBrainz is unavailable or finds nothing, QuietPlay looks for the same song and album on **Apple Music**, then **Deezer**. Songs whose catalogue title lists featured artists, and downloads saved without album details, are matched too.
- **Cleaner titles:** fixed songs showing a download tag such as "[qp-1a2b…]" in their title when they were added while still downloading. Your music files are not changed.
- Includes everything from 2.2.9 and earlier: Retry for failed downloads, a collapsible **Made for you**, playback that follows your sound device, and downloads that try other sources.

**Already on 2.2.7, 2.2.8 or 2.2.9:** open **Settings → Updates → Check for updates → Download update → Update and restart** (about **7.9 MB**). **On 2.2.4:** the same steps (about **24.9 MB**). **On 2.2.2 or 2.2.3:** the same steps, with **Download changed files** (about **40.1 MB**). Your music, library, playlists and settings stay in place.

**On 2.2.1:** run `QuietPlayUpdater.exe` from this release for a direct changed-file upgrade of about **40.2 MB**. **On 2.2.0:** install `QuietPlay-2.2.11-Windows-Setup.exe` once over the existing app to enable file updates. Full setup is available for new PCs and repairs.

Windows 10/11, 64-bit. Official release manifests are signed and every changed file's SHA-256 is checked. QuietPlay is still not Windows Authenticode-signed, so Windows may show a SmartScreen warning; see the [Windows security guide](https://github.com/cooperwwwwww/QuietPlay-downloads/blob/main/FAQ.md#windows-protected-your-pc). Verify downloads with `SHA256SUMS.txt`. Only download music you have permission to save. The OBS appearance editor remains unreleased.

---

# QuietPlay 2.2.9

QuietPlay 2.2.9 makes a few everyday things easier.

- **Retry failed downloads:** a song that failed now has a **Retry** button in the Downloads panel. It reuses the same playlist and skips songs already saved.
- **Collapse Made for you:** the arrow in the box header shrinks it to one line, so your songs come first on smaller screens. QuietPlay remembers your choice.
- **Clearer output setting:** Settings → Audio now shows **Follow Windows (System default)** and explains what your choice does.
- Includes everything from 2.2.8, 2.2.7 and 2.2.4: playback that follows your sound device, downloads that try other sources, and the **Made for you** Home.

**Already on 2.2.7 or 2.2.8:** open **Settings → Updates → Check for updates → Download update → Update and restart** (about **7.9 MB**). **On 2.2.4:** the same steps (about **24.9 MB**). **On 2.2.2 or 2.2.3:** the same steps, with **Download changed files** (about **40.1 MB**). Your music, library, playlists and settings stay in place.

**On 2.2.1:** run `QuietPlayUpdater.exe` from this release for a direct changed-file upgrade of about **40.2 MB**. **On 2.2.0:** install `QuietPlay-2.2.9-Windows-Setup.exe` once over the existing app to enable file updates. Full setup is available for new PCs and repairs.

Windows 10/11, 64-bit. Official release manifests are signed and every changed file's SHA-256 is checked. QuietPlay is still not Windows Authenticode-signed, so Windows may show a SmartScreen warning; see the [Windows security guide](https://github.com/cooperwwwwww/QuietPlay-downloads/blob/main/FAQ.md#windows-protected-your-pc). Verify downloads with `SHA256SUMS.txt`. Only download music you have permission to save. The OBS appearance editor remains unreleased.

---

# QuietPlay 2.2.8

QuietPlay 2.2.8 plays where your PC plays.

- **Follows your sound device:** with **Output** set to **System default** (Settings → Audio), playback follows the device Windows is using. Connect headphones, a speaker or Bluetooth device and the music moves there automatically, keeping your song and position; disconnect it and it moves back.
- **No manual refresh:** the output device list in Settings updates by itself when devices are connected or removed.
- **Missing device, no silence:** if the device you chose is not connected, QuietPlay plays through your PC's current device and switches back when yours returns.
- Includes everything from 2.2.7 and 2.2.4: downloads that try other sources when one fails, the **Made for you** Home and the redesigned Downloads, Update center and updater.

**Already on 2.2.7:** open **Settings → Updates → Check for updates → Download update → Update and restart** (about **7.8 MB**). **On 2.2.4:** the same steps (about **24.8 MB**). **On 2.2.2 or 2.2.3:** the same steps, with **Download changed files** (about **40.1 MB**). Your music, library, playlists and settings stay in place.

**On 2.2.1:** run `QuietPlayUpdater.exe` from this release for a direct changed-file upgrade of about **40.2 MB**. **On 2.2.0:** install `QuietPlay-2.2.8-Windows-Setup.exe` once over the existing app to enable file updates. Full setup is available for new PCs and repairs.

Windows 10/11, 64-bit. Official release manifests are signed and every changed file's SHA-256 is checked. QuietPlay is still not Windows Authenticode-signed, so Windows may show a SmartScreen warning; see the [Windows security guide](https://github.com/cooperwwwwww/QuietPlay-downloads/blob/main/FAQ.md#windows-protected-your-pc). Verify downloads with `SHA256SUMS.txt`. Only download music you have permission to save. The OBS appearance editor remains unreleased.

---

# QuietPlay 2.2.7

QuietPlay 2.2.7 makes downloads keep trying when a source fails.

- If a song cannot be downloaded from your chosen source, QuietPlay now tries **YouTube Music**, **YouTube**, **SoundCloud** and **Bandcamp**, then a broader search, before reporting it as failed. Songs that already downloaded are not fetched again, and the Downloads panel shows which source is being tried.
- **Fixed:** the YouTube Music source could not start in earlier versions.
- **Works when Spotify is down:** if Spotify cannot provide song details (for example "Could not get client token"), searches and Spotify song links use Apple's public music catalogue instead, preferring the original recording over covers and remixes. Album and playlist links still need Spotify.
- Includes everything from 2.2.4: the **Made for you** Home, reliable recommended playlist downloads and the redesigned Downloads, Update center and updater.

**Already on 2.2.4:** open **Settings → Updates → Check for updates → Download update → Update and restart** (about **24.8 MB**). **On 2.2.2 or 2.2.3:** the same steps, with **Download changed files** (about **40.1 MB**). Your music, library, playlists and settings stay in place.

**On 2.2.1:** run `QuietPlayUpdater.exe` from this release for a direct changed-file upgrade of about **40.2 MB**. **On 2.2.0:** install `QuietPlay-2.2.7-Windows-Setup.exe` once over the existing app to enable file updates. Full setup is available for new PCs and repairs.

Windows 10/11, 64-bit. Official release manifests are signed and every changed file's SHA-256 is checked. QuietPlay is still not Windows Authenticode-signed, so Windows may show a SmartScreen warning; see the [Windows security guide](https://github.com/cooperwwwwww/QuietPlay-downloads/blob/main/FAQ.md#windows-protected-your-pc). Verify downloads with `SHA256SUMS.txt`. Only download music you have permission to save. The OBS appearance editor remains unreleased.

---

# QuietPlay 2.2.4

QuietPlay 2.2.4 gives **Home** one clear **Made for you** box and makes recommended playlist downloads reliable.

- **Made for you** brings together your local mixes, new songs and full 50–60-song recommended playlists. Your songs sit right below, with **Play** and **Shuffle** where they were. In your rotation is removed.
- Recommendations stay loaded when you switch tabs instead of reloading each time, and rows remember where you scrolled. Click a recommended song to preview it.
- **Fixed:** recommended playlist downloads failing with "Could not get client token". Playlists use the song details QuietPlay already has, keep their order, and continue if one song cannot be found.
- Redesigned **Downloads** panel, **Update center** and official updater window.

**Already on 2.2.2 or 2.2.3:** open **Settings → Updates → Check for updates → Download changed files → Update and restart**. This release downloads about **40.1 MB** of changed files. Your music, library, playlists and settings stay in place.

**On 2.2.1:** run `QuietPlayUpdater.exe` from this release for a direct changed-file upgrade of about **40.2 MB**. **On 2.2.0:** install `QuietPlay-2.2.4-Windows-Setup.exe` once over the existing app to enable file updates. Full setup is available for new PCs and repairs.

Windows 10/11, 64-bit. Official release manifests are signed and every changed file's SHA-256 is checked. QuietPlay is still not Windows Authenticode-signed, so Windows may show a SmartScreen warning; see the [Windows security guide](https://github.com/cooperwwwwww/QuietPlay-downloads/blob/main/FAQ.md#windows-protected-your-pc). Verify downloads with `SHA256SUMS.txt`. The OBS appearance editor remains unreleased.

---

# QuietPlay 2.2.3

QuietPlay 2.2.3 adds compact, always-visible recommendations to **Home**, between **Made for you** and your library.

- Your local rotation, Made for you mixes and library remain available to play without another download.
- **Songs recommended for you** combines new discoveries and more from your favorite artists, using the same listening-based recommendations as Discover.
- **Playlists picked for you** has complete 50–60-song mixes. Open one to see every song, preview, download a song, or **Download & save** the full playlist.
- Left/right arrows scroll your rotation, local mixes, recommended songs and recommended playlists, with smooth movement, hover animations, keyboard controls and reduced-motion support.
- Recommendations stay open with no dropdown. Small cards keep your library within reach. **See all recommendations** opens Discover; **Refresh recommendations** updates the shared selection.

**Already on 2.2.2:** open **Settings → Updates → Check for updates → Download changed files → Update and restart**. This release downloads about **7.9 MB**, replacing five changed files and removing one obsolete app asset. Your music and settings stay in place.

**On 2.2.1:** run `QuietPlayUpdater.exe` from this release for a direct changed-file upgrade of about **23.1 MB**. **On 2.2.0:** install `QuietPlay-2.2.3-Windows-Setup.exe` once over the existing app to enable future file updates. Full setup is available for new PCs and repairs.

Windows 10/11, 64-bit. Official release manifests are signed and hashes are checked. Windows Authenticode signing is still pending. The OBS appearance editor remains unreleased.

---

# QuietPlay 2.2.2

QuietPlay 2.2.2 adds the **official changed-file updater**.

- Open **Settings → Updates → Check for updates → Download changed files → Update and restart**.
- Updates download the files changed for your installed version, instead of the whole Windows installer.
- The updater verifies an Ed25519-signed official release manifest, package size and SHA-256 hashes, then checks the installed app before reopening it.
- Downloads show progress and can be cancelled. Duplicate update jobs are blocked. Failed or interrupted updates restore the previous files.
- Your music, library, playlists, likes, history and settings stay in place.

**Upgrade from 2.2.1:** download `QuietPlayUpdater.exe` below and run it. It finds your installation and downloads about **23 MB** of changed files. Choose **Update and restart** when verification finishes. You can also use the full setup.

**Upgrade from 2.2.0:** install `QuietPlay-2.2.2-Windows-Setup.exe` once over the existing app. After that, future published file updates use the new update screen. The old 2.2.0 update checker cannot install this new updater itself.

The full installer is also available for new PCs and repairs. Windows 10/11, 64-bit. QuietPlay is still not Windows Authenticode-signed; its release-key signatures do not replace Windows publisher signing or bypass Windows security.

Only updates published with matching packages and the trusted QuietPlay release signature can be applied. The updater does not create future releases by itself. The OBS appearance editor remains unreleased.

[User guide](https://github.com/cooperwwwwww/QuietPlay-downloads/blob/main/USER_GUIDE.md#updates-and-help) · [Report a problem](https://github.com/cooperwwwwww/QuietPlay-downloads/issues)

---

# QuietPlay 2.2.1

QuietPlay 2.2.1 adds complete playlists and more music discovery.

- Search a Spotify playlist or album link to see every returned song, with **Download all**.
- Discover builds personalized playlists of **50–60 unique songs** from your listening habits when enough matches are available.
- Browse more recommended songs, explore related artists, preview tracks, and **Download & save** an entire recommended playlist as one job.
- App and installer labels now show **2.2.1**.

**Windows 10/11, 64-bit.** Download `QuietPlay-2.2.1-Windows-Setup.exe` below and run it over the existing installation. Normal upgrades keep your music, playlists, likes, history and settings. WebView2 installation needs internet only if the runtime is missing. The optional VB-CABLE driver archive is included for OBS audio routing.

Recommendations depend on listening history and catalog availability. Downloads use catalog metadata and matching audio providers; only save recordings you have permission to download. This release does not include the unreleased OBS appearance editor or in-app Update now flow.

The installer is unsigned. Compare its SHA-256 against `SHA256SUMS.txt`. Follow the repository's Windows security notice if Windows displays a warning.

[User guide](https://github.com/cooperwwwwww/QuietPlay-downloads/blob/main/USER_GUIDE.md) · [Report a problem](https://github.com/cooperwwwwww/QuietPlay-downloads/issues)

---

# QuietPlay 2.2.0

Genres you can trust, recommendations from the real world, and a steadier
lyrics preview. Install over 2.1: your library, playlists, likes, history and
settings carry over.

## New

- **Genres by artist.** Each artist now gets one genre for all of their songs,
  decided from what listeners tag them with on MusicBrainz, their albums on
  Deezer and Apple Music. QuietPlay confirms it found the right artist through
  one of your own songs, so a different artist with the same name can't change
  your genres. For example, Jack Johnson is Folk, not Rock.
- **Genres are saved into your song files.** Each song's genre is written into
  the file's own tags, so other players show the same genre. Only the genre is
  changed, and never while the song is playing. Turn it off in Settings →
  Library → *Save genres into song files*.
- **One genre system.** The old song-by-song genre check, which often guessed
  Rock or Pop from store categories, is gone. Every artist is checked again with
  the new method the first time 2.2.0 opens (about 20 minutes in the background).
  Artists the stores only call Rock, Pop or Alternative take the genre their
  similar artists in your library share.
- **Review genres.** Settings → Library → *Genres by artist* → **Review genres**
  lists every artist with their genre and how sure QuietPlay is. *Check these*
  shows the ones worth a look. Pick a genre to change all of an artist's songs
  at once; your choice is kept for songs you add later.
- **Artists you might like.** Discover suggests songs by artists you don't have
  yet, based on the artists you actually play most and what their listeners
  also play (from Deezer). Each card says which of your artists it came from.

## Fixed and improved

- The lyrics preview in the Now Playing panel always shows the line being sung,
  and never shows the previous song's lyrics after a song changes.
- The same fix stops other parts of the window from briefly showing the
  previous song's details after skipping.
- Quick play (Ctrl+K) puts the cursor in its search box again.
- Closing a dialog returns the keyboard focus to where you were.
- Searching settings highlights the exact settings that match.
- A screen that fails to draw shows a message instead of an empty window, and
  the rest of QuietPlay keeps working.

## Good to know

- Windows 10 or 11, 64-bit. QuietPlay is not code-signed yet, so Windows
  SmartScreen may show "Windows protected your PC"; see the README's security
  notice. Settings → Updates tells you when a new version is here.
- Genre and recommendation lookups send artist names and song titles to
  MusicBrainz, Deezer and Apple. Turn off *Check song genres automatically* or
  *Suggest new songs* in Settings to stop them.
- Online search and downloads use the bundled spotDL companion. It does not
  download protected Spotify audio. Only save music you have permission to download.

Created and product-directed by Cooper W. Engineering and design developed in
collaboration with OpenAI Codex; the 2.0 redesign developed in collaboration
with Claude by Anthropic. Independent of Spotify and Apple, and not endorsed by
OpenAI or Anthropic.
