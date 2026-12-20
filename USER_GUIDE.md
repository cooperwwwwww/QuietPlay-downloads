# QuietPlay User Guide

[QuietPlay](README.md) | [FAQ](FAQ.md) | [Downloads](https://github.com/cooperwwwwww/QuietPlay-downloads/releases)

This guide is for **QuietPlay 2.2.38** on Windows. Sections marked in development
describe upcoming features, not the current download.

## Jump to a Topic

[Install and open](#install-and-open) · [Your data](#your-data-on-this-pc) ·
[Add music](#add-existing-music) · [Find and play](#find-and-play) ·
[Mixes and radio](#mixes-radio-and-autoplay) · [Online music](#online-music-artists-and-charts) · [Taste from other apps](#bring-your-taste-from-other-apps) · [Your listening](#your-listening) ·
[Playlists](#playlists) · [Library care](#library-care) · [Lyrics](#lyrics) ·
[Search and download](#search-and-download-music) · [Navidrome](#navidrome-add-on) · [Audio and mini player](#audio-and-mini-player) ·
[OBS](#obs) · [Settings](#settings) · [Shortcuts](#keyboard-shortcuts) · [Updates and help](#updates-and-help)

## Install and Open

1. Download `QuietPlay-<version>-Windows-Setup.exe` from the
   [Releases page](https://github.com/cooperwwwwww/QuietPlay-downloads/releases).
2. Open it and follow setup. If Windows shows **Windows protected your PC**,
   read the [warning guide](FAQ.md#windows-protected-your-pc) first.
3. Setup installs the Microsoft Edge WebView2 Runtime if your PC doesn't have it.
   VB-CABLE is optional and only for separate OBS audio.
4. Open **QuietPlay** from the desktop or Start menu.

Only one QuietPlay window runs at a time; opening it again brings it to the
front. Reopening restores the last song and position and waits for Play
(turn on **Start music automatically** in Settings → Playback to change that).

### If Windows Shows a Security Warning

For **Windows protected your PC**, inspect **More info** and check the official
installer filename. Only choose **Run anyway** if it is offered and you trust
that specific download. Choose **Don't run** if you are unsure. If Smart App
Control, antivirus or an administrator blocks it, stop and keep protections on.

[Open the illustrated Windows warning guide](FAQ.md#windows-protected-your-pc).


## Your Data on This PC

Your library, playlists, likes, listening history, lyrics and artwork caches
and settings are stored in `%APPDATA%\QuietPlay`. Upgrades keep them.

- **Settings → Library → Library data**: back up or export your library, playlists and
  settings. To bring a backup or an export back (from 2.2.24), open **Settings → Playback →
  Import your music → Other ways** and choose **Restore a backup** or **Import a library export**.
- **Settings → Library → Listening history**: see your stats, export, or clear history.
- QuietPlay never deletes your music files. Removing songs only removes them
  from the library; they are listed under **Removed songs** and can be restored.

## Add Existing Music

- Select **Add music** at the bottom of the sidebar and choose
  **Add music files…** or **Add a folder…**, or drag files and folders onto
  the window. While your library is empty, Home also has **Add music** and
  **Add folder** buttons.
- **Watch the Music folder** (Settings → Library, on by default) adds new
  songs from your Music folder automatically.
- **Watch Downloads** can import new audio from Downloads into a playlist and
  move it into Music so it isn't lost when Downloads is cleaned.

Untagged files named like `Artist - Title.mp3` are read as artist and title.

## Find and Play

- **The sidebar** (new layout from 2.2.38) has **Home** and **Search** at the top, then **Liked songs**,
  **Downloaded songs**, **Recently played**, **Artists** and **Albums**, then your **Playlists** (click
  the heading to open the page; **+** makes a new one). At the bottom are **Your listening**, **Wrapped**
  (in December), **Music through mic**, **Gaming mode**, **Add music** and **Settings**.
- **Home** (from 2.2.27) works like Spotify's. From 2.2.31 it also has everything that was on Discover
  (your listening stats, every mix and your library's genres) and about ten times more recommendations:
  playlists with each of your top artists, for your genres, for 20 moods and activities and for every
  decade, the most popular playlists, and a radio of new songs for each of your top artists. Rows further
  down load as you scroll to them. From 2.2.38 it starts with a greeting
  and a card for the song you stopped at: **Resume** goes on with it, and **Shuffle my music** plays
  your whole library in a mixed order. Next to it are quick tiles for Liked songs, your playlists and
  your most played albums (point at one and press play). Below are the filters **All**, **Made for
  you**, **Playlists** and **New music**, plus a **Downloaded songs** link, then rows of mixes, songs,
  albums and artists:
  **Made for you**, **Recommended for today** (about 100 songs you don't have yet), **Jump back in**,
  **Your top artists**, **More from artists you love**, **Because you listen to…**, **More like…**,
  **Release Radar**, **Albums you might like**, **New & notable**, **Top songs right now**, **Popular
  playlists**, **Top albums**, **Popular artists** and **Your favorite albums**. Click a song to hear
  a preview, and use the arrows to see more of a row. The personal rows are prepared in the background
  after QuietPlay opens and refreshed every few hours. QuietPlay remembers the chip you picked.
- Click a recommended song to preview it, or press the download button next to it to download it. Open a
  recommended playlist (the line under its name says how many new songs it has) to see every song,
  preview, download a song, or **Download & save** the full mix. Recommendations stay loaded when you
  switch tabs.
- **Downloaded songs** (from 2.2.31, in the sidebar, or **Alt+D**) lists every song you've downloaded with
  **Play** and **Shuffle play**. Filter by genre and sort by recently added, title, artist and more. Opening a
  genre under **Your genres** on Home shows its songs here.
- **Search** (Ctrl+F or the search bar) finds songs, artists, albums and
  playlists, ranks the best matches first, ignores accents and punctuation,
  and shows similar spellings when nothing matches exactly.
- **Click the search box** (from 2.2.17) to open a panel with mood chips,
  recent searches, quick picks and a **Paste link** button for Spotify
  playlist, album and song links. While you type, it offers shortcuts to a
  mood ("chill"), an artist, a playlist or a genre; press the shortcut or keep
  reading the full results below.
- **Search** in the sidebar opens a browse page,
  **Find something to play**: a box where you say how you feel (press **Find
  music**), 11 mood mixes, **New & notable** albums, **Browse all** genres, and
  **From your library** with quick picks (**Surprise me**, **Never played**,
  **Forgotten favorites**, **Most played**, **Recently added**) and your own
  genres.
- **Mood mixes** use your songs, picked with Deezer's editorial mood playlists
  and your listening. A mood page shows your songs (with **Show all**), then
  **Playlists for this mood** from Deezer's editors (open one to preview, or
  **Save & download** it), then **New songs for this mood**. Use **Save as
  playlist** to keep your mix. Mixes work offline with saved mood data.
- **Starter picks** (from 2.2.19) are for new listeners. A short taste quiz asks
  for genres, a few artists, how many new artists to mix in and whether to skip explicit songs (skip any step), then Home shows songs
  and playlists to start with, each with **Save & download**. Retake the quiz
  from the **Search** page, or hide Starter picks with the **×** on Home.
- Open a recommended playlist on Home and press **Save & download** (or
  **Download & save**) to add it to your playlists and download every song
  into it.
- **Ctrl+K** opens quick play: type and press Enter to play a song or run a command.
- Right-click any song for Play next, Add to queue, Add to playlist, Song
  radio, Show lyrics, **Listening stats**, Edit song info and more.
- **Artists** and **Albums** sort by most played; Albums can show only full
  albums. Artist pages list your most played songs by that artist.
- **Recently played** has a Songs view and a **History** view of every play by
  day, showing what you finished and what you skipped.
- **Play** and **Shuffle play** stay at the top while you scroll (from 2.2.38) on
  Downloaded songs, Liked songs, Recently played, and the pages of albums,
  artists, playlists and mixes in your library.

## Mixes, Radio and Autoplay

Your listening signals and rankings are calculated on your PC. Optional catalog
lookups supply songs and related artists for online recommendations.

- **Home** (Discover until 2.2.31) has Made for you, a time-of-day mix, On repeat, Because you
  played…, Forgotten favorites, Deep cuts, New to you, Never skipped, Recently
  added, genre mixes and your top artist's essentials. Mixes refresh daily.
  Save any mix as a playlist.
- **More like…** rows on Home show artists similar to the ones you play most
  (from Deezer). **Because you listen to…** rows show popular songs by similar
  artists, only ones you don't have yet.
- **More from artists you love** on Home shows popular songs by the artists you
  play most that aren't in your library. Click a song to preview 30 seconds, or
  press the download button to its right. Artist pages list popular songs too,
  and mark the ones you have.
- **Song radio** and **Artist mix** start from songs you usually play together.
- **Autoplay** (Settings → Playback) keeps playing similar songs when a list ends. From 2.2.29 it chooses
  freshly from many similar songs each time, and leaves out songs you heard in the last 6 hours or skipped.
- **Crossfade** (Settings → Playback) blends each song into the next over 3 to
  12 seconds. Songs shorter than three times the crossfade play in full.
- **Shuffle** plays recently heard songs last and avoids the same artist twice in a row. From 2.2.29
  shuffle and autoplay don't pick a song you heard in the last few hours, already played this session or
  skipped this session, while there's something else to play.
- **Smart shuffle** (from 2.2.29): from 2.2.31 it is the only shuffle and it's on by default; the shuffle
  button (filled in while it's on) and **S** turn it on and off, and off stays off. It learns as you listen: a song you skip doesn't come back this
  session, each skip makes that genre and artist less likely for about an hour and each song you finish
  makes them more likely again, what's coming up reorders when you skip, and after every few songs it
  mixes in a song from your library that fits. Albums and playlists played in order are not changed.
- **Dislike** keeps a song out of shuffle, autoplay and mixes. **Often skipped**
  on Home lists songs you keep skipping.

### Personalized Playlists

Available in QuietPlay **2.2.1 and later**; also on Home since **2.2.3**.

1. Open **Home** and find the **Made for you** row, or press the **Made for you** filter. QuietPlay ranks recommendations
   from your plays, completed listens, likes, recent listening, skips and
   dislikes, then combines them with related-artist catalog results.
2. Choose a playlist to see its complete list of **50–60 different songs**.
   Your discovery mix blends familiar and new artists; New horizons emphasizes
   new artists; More from your favorites finds songs you do not own yet.
   Because you play… mixes focus on an artist from your listening history.
3. Use **Preview** for a catalog sample, or **Download** for an individual song.
   Previews are samples, not full-length streaming.
4. Choose **Download & save N songs** to queue the whole playlist as one job.
   Completed downloads appear together in a new local playlist. Use the
   Downloads panel for progress or cancellation; downloaded songs play in full.
5. Use the arrows on a row, or scroll down Home, to see more recommendations.
   They update by themselves.

Picks use artist variety, daily ordering and overlap checks. The app does not
repeat songs to reach the playlist length: a full playlist appears only when
at least 50 eligible recommendations are available. Results depend on your
listening history and catalog availability; counts can vary. Catalog results
normally refresh after six hours. Existing owned-song, dislike and dismissed
recommendation filters still apply. Turn off **Suggest new songs** in
Settings → Search & Downloads to stop these playlists. Other online rows on Home
stay; **Work offline** stops all internet use.

### Bring Your Taste From Other Apps

QuietPlay can learn what you like in another music app, the way Spotify's "Import your music"
does: with [TuneMyMusic](https://www.tunemymusic.com). It only shapes recommendations: **nothing is
downloaded, no playlists are created, and QuietPlay never asks for your passwords.**

1. Open **Settings → Playback → Import your music** and press **Get started**, then
   **Get started** again in the window that opens. TuneMyMusic opens in your browser.
2. In TuneMyMusic, choose the app your music is in now (Spotify, Apple Music, YouTube Music, Amazon
   Music, Tidal, Deezer, SoundCloud and more) and sign in there.
3. Pick your liked songs and the playlists that sound most like you.
4. For the destination, choose **Export to file**, then CSV. Your browser saves the file.
5. Drop the file into the QuietPlay window (or click to choose it). QuietPlay shows how many artists
   and songs it found and your top artists. Choose **Add to my taste**.

TuneMyMusic is a separate service, not affiliated with QuietPlay, with its own terms and privacy
policy; its free plan may limit how many songs one transfer includes.

#### Other ways

Prefer not to use TuneMyMusic? Choose **Other ways** on the Import screen, then your app:

| App | Quickest | Everything |
| --- | --- | --- |
| Spotify | Paste a public playlist link (**Share → Copy link to playlist**) | Export with [exportify.net](https://exportify.net) (**Export All**), or **Account → Privacy settings → Download your data** with **Extended streaming history** |
| Apple Music | Paste a playlist link (**Share → Copy Link**) | **File → Library → Export Library…** (Mac Music app or iTunes on Windows), or your data from [privacy.apple.com](https://privacy.apple.com) |
| YouTube Music | | [Google Takeout](https://takeout.google.com): YouTube and YouTube Music, history as JSON |
| Deezer | Paste a public playlist link | A TuneMyMusic export file |
| Tidal, Amazon Music, SoundCloud | | [TuneMyMusic](https://www.tunemymusic.com): your app as the source, **Export to file** |
| Last.fm (and apps that scrobble to it) | | Your scrobbles as CSV from [lastfm.ghan.nl/export](https://lastfm.ghan.nl/export/) |
| Something else | Type artists, or songs as `Artist - Title` | Any .csv, .txt, .m3u or .xspf playlist |

Then choose **Add to my taste**.

Liked songs and songs you played often count more. Your imported artists join the artists you play
in QuietPlay, so you'll see them in **Because you play…** playlists and in new songs from related
artists. Each source is listed in Settings with **Remove**. Export files are read on your PC; only
the names of the songs and artists are kept.

## Online Music, Artists and Charts

From **2.2.26** QuietPlay has an online catalog, like Spotify's. Catalog data comes from Deezer's public
catalog and Apple's iTunes Search; from 2.2.27 search also shows songs from Audius and Bandcamp. Artist
bios come from Wikipedia and link to their article.

- **Search** shows **Artists**, **Albums** and **Playlists** tabs above the online songs. Open any of them.
- **Artist pages:** **Follow**, fans, popular songs, the discography (albums, singles, compilations),
  **Fans also like**, playlists featuring the artist, and **About** (the Wikipedia bio). Your library's
  artist pages show these below your own songs; **Full artist page** opens the rest.
- **Album and playlist pages** list every song. Click a cover to hear a 30-second preview. Songs you have
  say **In library**; **Download** gets one song and **Save & download** saves the whole list as a playlist
  (songs you already have are added, not downloaded again).
- **Charts and new music** (Search page → **Show all** next to **New & notable**) has the Top 50, New & notable, top
  albums, top artists and popular playlists.
- **Release Radar** on Home lists releases from the last month by artists you follow or play most.
- **Recommended songs** at the bottom of your playlists suggests songs that fit them.
- **Your year in music** is now [QuietPlay Wrapped](#quietplay-wrapped), which comes back every December.
- **About the artist** (from 2.2.27) in the Now playing panel, below Up next: the artist's photo, fans,
  **Follow** and their bio (**Read more** shows all of it). Click the photo to open the artist page.
  **Credits** below it lists the song's artists, album, genre and year.
- **Browse all** (from 2.2.27) on the Search page: genre tiles, each opening a page of the genre's
  popular artists and playlists.

### Notifications

The **bell** in the top bar shows new releases from your artists, finished downloads and available
updates the moment they happen; the number shows how many are new.

### Offline and Online

QuietPlay notices when you lose or get back your internet connection. While offline, an **Offline** pill
and a note show at the top; your library, mixes, moods and pages you've opened still work, and
recommendations, online search and downloads come back on their own when you're connected.
**Work offline** (in the bell menu and Settings → Playback → Listening and recommendations) stops
QuietPlay from using the internet at all until you turn it off or choose **Go online**.

## Your Listening

**Your listening** in the sidebar shows listening time, plays, how many songs
you finish, your favorite hour, your streak, top songs, artists and genres,
minutes per day (or per week for a year), and plays by hour. Choose 7 days,
30 days, a year or all time.

For one song, right-click it and choose **Listening stats**: plays, time
listened, first and last play, plays by month, songs you often play it after,
and songs that go well with it.

### Find a song by voice

From 2.2.35, the waveform button at the right of the search bar finds a song from a line you say or sing.

1. Press the button, stay on **Sing the words** and tap the big circle. It says **Opening your microphone…**
   first; start when it says **Listening…**. Your music pauses while it listens.
2. Say or sing a line from the song, clearly and close to the microphone. It stops by itself when you finish.
3. Pick the song from the list; the best match is first. **Play** means you own it; **Search** opens it in online search.

If it mishears you, correct the words in the box and press **Search**; you can also just type a few words. Windows'
built-in speech recognition does the listening on your PC, so it needs a Windows speech language installed, and it
understands spoken words much better than real singing or a noisy room.

Not the right song? After a search (from 2.2.38), press **Search Google for these words**. Google's results for the
words you sang or typed open in your browser.

**To hum a song** (from 2.2.37), choose **Hum the tune** at the top of the window. There are three ways:

- **Any song: Google on your phone.** Google doesn't offer its hum search to other apps, so QuietPlay shows the steps
  and a code that opens Google's own instructions. In the Google app tap the microphone, then **Search a song**, and
  hum or sing for 10 to 15 seconds. Type the name it finds into **Song name from Google** and press **Find it**:
  QuietPlay lists the matching songs, ready to play or search (from 2.2.38).
- **Any song: on this PC, in your browser.** Open **No phone? Hum on this PC in your browser** and press **Open AHA
  Music**. This is a separate free website with ads. It asks for your microphone, and its own terms, age limit and
  privacy policy apply.
- **Hum a song you own (beta)** stays inside QuietPlay. Turn on **Learn the tunes in my library** once so QuietPlay
  can learn your songs' melodies in the background, then tap the circle and hum about 8 seconds of the tune on "la" or "da". It works best on songs with a clear lead melody.

Google and AHA Music don't send the name back to QuietPlay: when you have it, come back and type it into **Song name
from Google**.

With **Sing the words** and **Hum a song you own**, your voice is recorded only while it listens, stays in memory and is
never saved or uploaded. Only the words you sang or typed, or the song name you typed, are sent to Apple's iTunes
Search. The words go to Google only when you press **Search Google for these words**. Humming a song you own sends
nothing. If you hum into the Google app or AHA Music, your recording goes to them, not to QuietPlay.

### Music through mic

From 2.2.34, **Music through mic** in the sidebar sends your music into a virtual microphone, mixed with your real
mic, so people in Discord, games and calls hear your voice and your music together. You keep hearing the music too.

1. Open **Music through mic**. If it says you need a virtual mic, press **Install VB-CABLE** (free; Windows asks for
   permission and may ask you to restart).
2. Pick your microphone and press **Turn on**, then play a song. The meters show your mic, the music and what others
   hear. Set **Volume for others** under **Your music** and **Volume** under **Your voice**; **Mute** keeps
   only the music going.
3. In Discord (User Settings › Voice & Video) choose **CABLE Output (VB-Audio Virtual Cable)** as the **Input Device**
   and keep the **Output Device** on your headphones. Set Discord's own Noise Suppression to None and turn off
   Echo Cancellation and Automatic Gain Control, or the music gets filtered out; QuietPlay cleans up your voice
   instead. In games and call apps, pick the same microphone.

**Noise suppression** (from 2.2.38), under **Your voice**, cleans your voice before others hear it:

- **Off** sends your voice exactly as your mic hears it.
- **Normal** (the default) turns down fans, hum, hiss and typing.
- **Strong** turns them down more, for loud rooms. It can make a quiet voice sound thinner.

It works only on your voice; your music is never filtered. It runs on your PC, and nothing is recorded or uploaded.
**Normal** and **Strong** make your voice arrive about 50 ms later than with **Off**. If your voice sounds thin or cut
off, choose **Normal**, or **Off** if it still does.

Wear headphones: with speakers, your mic picks up the music and your friends' voices. Your microphone is only used
while Music through mic is on, and nothing is recorded. One VB-CABLE can't be used for OBS music routing at the same
time; use a second virtual cable for OBS.

### Gaming mode

From 2.2.34, **Gaming mode** near the bottom of the sidebar shows its state on the right: **Auto**, **On** or **Off**.
Click it to choose **Auto: during full-screen games** (the default), **Always on** or **Off**. If the window is low or
the sidebar is collapsed you see only its icon; point at it to read the state. **Ctrl+Shift+G** turns it on, or back to
Auto; while Auto has it on for a game, the shortcut turns it off.
On **Auto** it turns on by itself while a full-screen game runs. QuietPlay then uses as little CPU as it can: no
visualizer, animations or blur, the clock updates once a second, and recommendations and library upkeep wait until
you're done. The music itself sounds exactly the same.

### QuietPlay Wrapped

From 2.2.33, every **December** QuietPlay makes your year in music, like Spotify Wrapped. Open
**Wrapped** in the sidebar, the banner on Home, or the button on **Your listening**. The rest of the
year it's hidden.

- It plays as full-screen stories. Click the right side for the next slide and the left side to go
  back (or use the arrow keys); hold or press **Space** to pause; **Esc** closes it.
- Guess your minutes, your #1 artist and your most played song before each reveal.
- See your top genres, artists and songs (click a song to play it), a song for every season, your
  biggest month and day, your **listening age** (how old your taste sounds, from the release years of
  what you play) and your **listening personality**.
- At the end, save your top songs as a playlist or shuffle them.

Wrapped is made on your PC from what you played since January 1. Only your top
artist's photo, and the release years of top songs whose files don't have them, are looked up online.

## Playlists

- Click **Playlists** in the sidebar to see them all. From 2.2.38 they show as covers; the button next to
  the filter box switches between covers and a list.
- Create playlists with **New playlist**, the **+** next to **Playlists** in the sidebar, or by
  right-clicking songs.
- Drag songs to reorder, pin playlists to the sidebar, rename, describe,
  duplicate, export (M3U8 or JSON) and import.
- Removing songs from a playlist and deleting a playlist can be undone.
- **Tidy up** on the Playlists page finds copies of the same playlist, empty
  playlists and radios the previous version saved automatically. A backup is
  saved before anything is deleted.

### Playlist Folders

From 2.2.32 you can group playlists into folders, like in Spotify.

- On the **Playlists** page, press the **New folder** icon at the top and give it a name.
- Drag a playlist onto a folder, in Playlists or in the sidebar, or right-click a playlist and choose
  **Move to folder**. A playlist is in one folder at a time.
- Click a folder to open or close it; QuietPlay remembers how you left it.
- **Play** on a folder plays every playlist in it. Right-click a folder for **Shuffle**, **Add to queue**,
  **Rename** and **Delete folder**.
- To take a playlist out, drag it onto **Playlists** in the sidebar (or the drop area that appears while
  you drag), or choose **Move to folder → Remove from…**. Deleting a folder keeps its playlists.

## Library Care

Settings → Library:

- **Duplicate songs**: songs you have more than once (for example in Music and
  Downloads). QuietPlay suggests the best quality copy; plays, likes and
  playlist spots from the others move to it. Extra files stay on disk.
- **Missing songs**: songs whose file moved or was deleted. **Find in a folder**
  looks for them by file name, then by title and artist. Songs moved into your
  library again reconnect automatically.
- **Removed songs**: restore songs you removed.
- **Cover artwork** and **genre checks** fill in missing covers and genres
  online. Edit a song's details with **Edit song info**.
- **Genres by artist**: each artist gets one genre for all their songs, from
  MusicBrainz listener tags, Deezer and Apple Music. QuietPlay only trusts a
  catalog when it finds one of your songs there, so an artist with the same
  name can't change your genres. Settings → Library → **Review genres** shows
  every artist and how sure QuietPlay is; **Check these** lists the ones worth
  a look. Choose a genre to change all of an artist's songs; your choice is kept
  for songs you add later. A genre you set on a single song always wins.
- **Edit several songs at once**: select songs (Ctrl or Shift click), right-click
  and choose **Edit info for N songs**, or open **⋯** (More actions) on an artist
  page and choose **Edit genre, album or artist…**. Fill in only what should change; blank fields keep each song as it is.

## Lyrics

Lyrics appear in the Now Playing panel; **Open lyrics**, or the lyrics
button in the player bar, shows the full view. Timed
lyrics follow the song. Use **Earlier/Later** if a song's lyrics are early or
late; each song remembers its own timing (Settings → Lyrics → **Reset all**).
Lyrics come from files saved beside the song, the song's tags, or LRCLIB
online. The next song's lyrics are fetched ahead of time.

If the lyrics don't line up (from 2.2.36):

- Lyrics show **too late**: press **Earlier**. They show **too soon**: press **Later**. The label says where you are
  ("0.5 s earlier", "In sync"); **Reset** goes back.
- If a line above the lyrics says they are **timed for a longer or shorter version**, your file is a different recording
  than the lyrics were made for (often a music video with an intro), so they may drift; Earlier/Later is the fix.
- Wrong lyrics, or timing that is off by a lot? Play the song, then **Settings → Lyrics → Retry current song** looks online again and replaces lyrics
  QuietPlay saved for that song. QuietPlay picks the timing that the versions of the right length agree on, and only
  saves lyrics next to the song once they're verified. A lyrics file you made yourself is never replaced.

## Search and Download Music

Online search is optional (Settings → Search & Downloads). Online results show
a **Download** button; downloads go to `Music\QuietPlay Downloads` and are added
to your library and, if you choose, a playlist. From 2.2.22, songs you already have show
**In your library** instead (click to play) and are never downloaded again, also not as part of
**Download all** or a recommended playlist. The download panel (cloud icon
at the top) shows progress and lets you cancel.

### Download a Complete Playlist or Album

Paste a public Spotify playlist or album link into the main search bar to
see the complete returned song list. Choose **Download all** to queue the full
collection, or **Download** beside one song. Collection links are not truncated
by the short text-search or metadata preview limits. Supported Spotify URIs
and short links work too.

For a specific local playlist destination, open the download panel using the
cloud icon at the top, paste the link and choose the destination playlist.
Individual tracks can fail; finished downloads are kept.

Downloads use the bundled spotDL companion: Spotify provides the song details
and the audio is matched from other providers. It does not download protected
Spotify audio. Only save music you have permission to download. File format,
quality, provider, lyrics and artwork options are in Settings → Search &
Downloads, with more under **Show advanced**.

### If a Download Fails

If a song cannot be downloaded from your chosen source, QuietPlay tries
YouTube Music, YouTube, SoundCloud and Bandcamp, then a broader search, then
(from 2.2.27) Audius, before reporting it as failed. From Audius, QuietPlay only uses a close
match (same title and artist, no remix, cover or live version unless you asked for one), tags it
with its cover and saves it in the format you chose. When Spotify cannot provide song details, searches and
Spotify song links use Apple's public music catalogue instead.
Songs that already downloaded are not fetched again. Use **Retry** on a failed
song in the Downloads panel to try it again. Album and playlist links
still need Spotify; if it is unavailable, try again later or search by name.

### Clean or Original Versions

From **2.2.28** downloads get the original recording, with its explicit lyrics, not the clean edition
where curse words are muted or bleeped. QuietPlay prefers the album track over the music video (often
the censored cut), takes the explicit edition when a song has both, and never picks an upload labelled
clean, censored or radio edit unless that is the song's real title. To leave explicit songs out instead,
turn on **Skip explicit songs** in **Settings → Search & Downloads → Advanced download options**.
Songs downloaded before 2.2.28 stay as they are; download one again to get the original.

## Navidrome Add-on

Play music from your own Navidrome (or other Subsonic-compatible) server. The
add-on is optional and off by default.

1. Tick **Navidrome music server support** during setup, or open
   **Settings → Advanced → Add-ons** and choose **Install**.
2. Open **Settings → Navidrome** (it appears once the add-on is installed), enter
   your server address, username and password, then choose **Connect**.
3. Choose **Open Navidrome** in Settings → Navidrome to browse **Albums**, **Artists**,
   **Playlists** and **Search**. Right-click a song to queue, like or dislike it.

**Settings → Navidrome** has every add-on option:

- **Connection:** status and server version, **Test connection**, **Reconnect**,
  **Connect when QuietPlay starts**, **Reconnect automatically** and **Sign out**.
- **Library:** **Mix into my library** (on by default) shows server songs
  together with your own; **Check for new songs** (from never to once a day)
  and **Refresh songs now**.
- **Playback:** **Streaming quality** (original down to 96 kbps; your server
  needs FFmpeg to convert) and whether server songs can appear in mixes, radio
  and autoplay.
- **Listening:** switches for sending plays, what you are playing and likes to
  your server, and **Clear** for the listening history kept on this PC.
- **Storage:** clear the cover art cache. **Add-on:** turn it off without
  forgetting anything, or **Remove add-on** to forget the server.

When the server is unreachable or you sign out, its songs leave your library
without errors; with **Reconnect automatically** on they come back when the
server returns. Your listening history is kept for recommendations.

## Audio and Mini Player

- Bass, Mid and Treble sliders change sound live. Normalization and
  ReplayGain even out loudness. Speed changes keep pitch.
- **Settings** is in the sidebar (Audio opens first); close it with the **×** at the top right.
- **Settings → Audio** picks the output device; **Settings → Appearance** picks the visualizer style.
  **Follow Windows (System default)** follows the device Windows is using as you connect and
  disconnect headphones or speakers, keeping your place. A specific device is
  used while it is connected; otherwise QuietPlay uses your PC's current device.
  The list updates by itself. When you connect headphones or speakers that Windows does not
  switch to, QuietPlay asks whether to play there, within about a second (from 2.2.24).
- The **mini player** (button at the bottom right) is a small always-on-top
  window with adjustable opacity.
- When the QuietPlay window is narrow, the equalizer, sleep timer and mini player buttons move into
  **More controls** (**…**) at the bottom right.
- **Sleep timer:** the timer button in the player bar pauses after 15–90 minutes or at the end of
  the song. It lights up while a timer runs.
- **Queue:** open the queue and use the **×** on an upcoming song to take it out of this
  play-through. Nothing is deleted or disliked.
- **Up next** (from 2.2.25): Now playing lists the next five songs; click one to play it. From 2.2.30,
  right-click one for its menu, point at it and press **×** to take it out of Up next, and press **Open queue**
  to open the full queue; each song shows its length. With Smart shuffle on, songs it added are marked ✦
  and a line shows what it's playing less of, with **Reset**. In the queue
  (from 2.2.26), drag the songs under **Next from …** into any order, or press **Mix up** to shuffle them.
- **Delete from this PC** (from 2.2.26, in any song's menu) moves the file to the Recycle Bin and takes
  the song out of your library. **Remove from library** keeps the file.
- Point at a name cut off with "…" to see it in full, and click the page you're on in the sidebar
  again to jump back to the top.
- Pages and panels ease in with short animations. They turn off when Windows is set to reduce
  animations, or with reduced motion in Settings → Appearance.
- Media keys, headset buttons and the taskbar thumbnail buttons control
  playback. Repair them in Settings → Integrations if they stop responding.

## OBS

Settings → Streaming → **Set up OBS** connects to OBS on this PC (enable OBS
WebSocket in OBS first). It adds a **Browser Source** for the now-playing
overlay and an audio source for the music.

For separate music audio, choose a **Stream output** such as CABLE Input
(VB-CABLE), turn on **Send music to OBS** and capture CABLE Output in OBS. Keep
**Listen on this PC too** on (the default) to hear the music yourself. Use **Test tone** to check routing. Avoid also capturing
the music through Desktop Audio, or it plays twice on stream.
[Optional driver guide](OPTIONAL_DRIVERS.md).

Showing a song title doesn't grant permission to broadcast the recording.

### Overlay Customization (Unreleased)

The following controls are implemented in the development build and are **not
in the current 2.2.38 installer**. The existing download still has the basic
overlay options in Streaming settings.

Open **Settings → Streaming → Overlay appearance** in the upcoming build:

- Choose background, accent, title, artist/album, progress and border colors
  with visual pickers. Use **Background opacity** for transparency.
- Let the progress bar and border follow the accent, or give each its own color.
- Pick Compact, Text or Banner; change artwork position, font, sizes, card
  width, canvas position and margin, corner rounding and border thickness.
- Choose which song details appear, including separate artist and album text,
  progress and elapsed/total time. Shadow, fades and hide-on-pause are optional.
- Start from Cyan, Glass or Text only, or reset just the overlay appearance.

Changes save automatically and appear in the live preview and the existing OBS
source without restarting OBS. Preview works locally, even with the overlay
server off, and shows a labeled sample if no song is selected. Small source
heights scale the complete card rather than cut off its text. Source dimensions
and local server repair controls remain under **Show advanced**.

Customizing the visual overlay does not change your audio routing or OBS scene.

## Settings

Settings has a search box. Categories: Playback, Audio, Library, Search &
Downloads, Lyrics, Appearance (themes, custom colors, motion), Streaming,
Integrations, Updates and Advanced (background use, caches, diagnostics).

**Rest in the background** (Settings → Advanced, on by default; called Gaming Mode before 2.2.38) hides
graphics and delays automatic maintenance while QuietPlay is in the background. It is separate from
**Gaming mode** in the sidebar.

## Keyboard Shortcuts

| Keys | Action |
| --- | --- |
| Space | Play or pause |
| Ctrl+Left / Ctrl+Right | Previous / next song |
| Left / Right | Back or ahead 5 seconds |
| Ctrl+Up / Ctrl+Down | Volume |
| L | Like the playing song |
| S | Smart shuffle on or off |
| R | Repeat all, repeat this song, off |
| M | Mute or unmute |
| Ctrl+K | Quick play |
| Ctrl+F | Search |
| Ctrl+J | Jump to the playing song |
| Ctrl+M | Mini player |
| Ctrl+O / Ctrl+Shift+O | Add files / add a folder |
| Alt+Left / Alt+Right | Back / forward |
| Ctrl+Shift+G | Gaming mode on, or back to Auto |
| Ctrl+Alt+Space | Play or pause from any app |
| Ctrl+Alt+Left / Ctrl+Alt+Right | Previous / next song from any app |
| Ctrl+Alt+Up / Ctrl+Alt+Down | Volume from any app |

The Ctrl+Alt shortcuts work while another app or a game is in front. If another
app already owns one, QuietPlay uses a backup (Ctrl+Alt+P, Ctrl+Alt+N or
Ctrl+Alt+B) and Settings → Integrations → **Global shortcuts** shows which; turn
them off there too. Press **F1** to see every shortcut.

## Updates and Help

### Official File Updates (2.2.2 and Later)

1. Open **Settings → Updates → Check for updates**. QuietPlay also checks by itself as it opens
   (from 2.2.24) and shows a notice when an official stable update is available.
2. Review the available version and changed-file download size.
3. Choose **Update now** (from 2.2.20; earlier versions show **Download update**,
   then **Update and restart**). You can cancel while downloading.
4. QuietPlay verifies the download, closes, updates its changed app files,
   checks startup and reopens on its own.

From 2.2.20 a notice also appears above the player when an update is ready:
**Update now** does everything in one click, **Later** hides it until the next version.
From 2.2.24 there is no confirmation box: Update now downloads, installs and restarts on its own.

The update replaces changed files, not the whole app installation. It may remove
obsolete files that belonged to the previous release. Unchanged runtime files
and your music, library, playlists, history and preferences stay in place.

The official release manifest is signed with QuietPlay's pinned release key.
The updater checks signatures, sizes and SHA-256 hashes, backs up changed files,
and restores the previous version if applying the update or startup verification
fails. It also recovers an interrupted update before normal startup continues.
Backups are retained for the two most recent update transactions.

The release signature is separate from Windows Authenticode; QuietPlay is still
not Windows code-signed, and Windows security warnings and blocks still apply.

### Updating to 2.2.38

Use the update screen above. From **2.2.34 to 2.2.37** the download is about **8.3 MB** (about **25.4 MB** from 2.2.24 to 2.2.33), and from **2.2.2 to 2.2.23** about
**40.6 MB**.
A bar shows the check, the download, verification and, in the updater window, each file as it is installed. It reuses the unchanged runtime
files, so no full installer is needed for a healthy installation.

### First Upgrade From an Older Version

- **2.2.0:** download the official **2.2.38 Windows Setup** and run it over the
  existing installation once. Do not uninstall first. This enables file updates.
- **2.2.1:** download **QuietPlayUpdater.exe** from the official **2.2.38 release**,
  run it, choose **Download changed files**, then **Update and restart**. This
  transfers about 40 MB instead of the full setup. Full setup is also available.

Future releases must publish a signed package matching your installed version.
If no matching package exists, or an app file is damaged or modified, the updater
stops and directs you to **Official downloads** for repair or a manual upgrade.
An offline PC can keep using the installed app and check again when connected.

### Get Help

For problems, **Settings → Advanced → Diagnostics → Copy summary** copies a
summary without personal file paths. Then
[report a bug](https://github.com/cooperwwwwww/QuietPlay-downloads/issues/new?template=bug_report.yml)
or [ask for help](https://github.com/cooperwwwwww/QuietPlay-downloads/issues/new?template=help.yml).


