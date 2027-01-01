# What's New

Every release attaches a fresh AppImage. Newest first. Each version's full note is on its
[release page](../../releases).

## 1.0.120

- **Play on an album plays the album:** with "Click plays only that song" on, a click on a song still plays that song, and Play plays the whole album, playlist or favorites list.
- **Animated covers from your music folder:** choose your library folder under Settings > Downloads & Storage and turn on "Animated covers from this folder". They play from there at any size, with no copy on disk.
- **The cover in the bottom bar can open Now Playing:** a new switch under Settings > Appearance. Off, it opens the Mini Player as before.
- **The current lyric line under the title:** turn on "Show current lyric line" under Settings > Playback.
- **The Lyrics and Up Next column keeps your window's size:** the content makes room for it. The window grows only when the content would get too narrow.
- **Songs without lyrics show the player alone:** the lyrics come back with the next song that has them.
- **Add an album or an artist to a playlist** from its menu.
- **Every album artist in a genre:** the Artists list of a genre or a tag names all of an album's artists.
- **Covers stay current:** a stored cover is compared with your server after 7 days, so new artwork shows up by itself.
- **"Fit non-square artwork" everywhere:** Home, Favorites, playlists and pinned covers show the whole picture too.
- **Back returns to the album you opened**, not to the top of the list.
- **New window buttons:** flat, as tall as the title strip, and right in the corner.
- **Smart playlists from a newer version are kept** as they are, also when this version cannot read them.
- **Less work on Home:** animations run only while something moves, so an idle window leaves the processor alone.
- **NaviBeat in the volume mixer:** the sound settings of your desktop show its name and icon.
- **Offline Mode says what it means:** pages that need the server read "Not available offline".
- **Quitting is quick**, also with Connect and Send to on.

## 1.0.119

- **ReplayGain from everywhere:** a song started from a folder, from a mix of your play history or with Continue here now plays with its ReplayGain, as it does from its album.
- **Custom headers take effect at once:** change or remove a custom header for your server and NaviBeat uses the new set right away, with no restart.
- **A new address and its headers in one go:** change the server address and the headers together, and they are checked and saved together.
- **Radio when the server is away:** stations loaded before are still listed. If there are none, the page says they could not be loaded and offers Try again.

## 1.0.118

- **Now Playing remembers a closed panel:** close the lyrics or Up Next on the big Now Playing page and it opens without them next time.
- **Converted songs arrive whole:** when a server ends a converted song too early, NaviBeat asks for it again instead of keeping half of it. For downloads, songs prepared ahead and songs sent to a Rockbox player.
- **The visualizer's preset lock stays on** when you close the visualizer or restart NaviBeat, until you take it off.
- **Covers come back after an outage:** a cover that could not load while the server was away is loaded once it answers again.
- **Slow servers:** a playlist the server needs long to build opens, and a slow answer is no longer shown as a server that cannot be reached.
- **Sharper covers:** a cover is always fetched at the size it is shown, and heavy animated covers keep moving.

## 1.0.117

- **A playlist is remembered as that playlist:** start it from Home, Search, Play from Playlist, a tile in Downloads or the terminal client, and Continue on Home names the playlist and opens it. After a restart too.
- **Continue on a playlist or album page** plays from the song you left off on, also when another queue is loaded.
- **Shuffle and Continue:** a playlist you had on shuffle continues on shuffle after a restart. Turn shuffle off and that is remembered.
- **Downloads follow your server address:** when you leave home, waiting downloads go on through your public address, and back again. A server that is silent on both addresses no longer moves NaviBeat to the public one.
- **Cancel all and Remove are final:** nothing starts downloading again behind them, and starting NaviBeat without a network keeps your list of waiting downloads.
- **Very large playlists:** when a server's answer is too big to read, NaviBeat says so instead of reporting a lost connection.

## 1.0.116

- **Sign in with your identity provider:** when your Navidrome server offers its own logins (SSO), they stand above the user name and password, on the first sign-in and on Add New Server. The page opens inside NaviBeat. Your custom headers and client certificate go to your own server only.
- **Logs:** closing the window leaves a line in the log you prepare in Settings, Troubleshooting.

## 1.0.115

- **Album page:** in a narrow window the title, the buttons and the details move under the cover, so nothing is squeezed.
- **Release country:** a worldwide release says Worldwide and a European one says Europe, instead of XW and XE.
- **The window stays smooth:** the check for a Rockbox player runs in the background, and memory cleanup runs beside it.
- **Audio Path** says when the overlap between songs is off because the music plays on another device.

## 1.0.114

- **Gapless playback.** A new switch in Settings > Playback, off by default. Songs with the same sample rate follow each other without silence when they play in their original quality. It starts with the next launch, and the visualizer does not run while it is on.
- **Up Next** says how many songs are ahead and, when every length is known, how much time is left. Every row shows the song's length.
- **Radio and Start Instant Mix** keep playing like the artist or song they started from, and Up Next names it.
- **Play includes Appears On.** With this switch on, Play and Shuffle on an artist also take the songs the artist appears on.
- **Music pauses when the headphones it plays through go away.**
- **Jukebox:** Up Next shows the server's own list, including songs other people added.
- **Speakers:** every saved UPnP speaker has its own row in the output list, and a WiiM is found by its IP address alone.
- **Music Assistant:** a live station can be handed to one of its players.
- **Playlists:** select several and delete them at once. A playlist deleted on the server also leaves this computer, and its songs stay.
- **Albums** load as one full list with a scroll bar. The album page has a thin bar with the album's name when you scroll, and More by the artist at the end.
- **Offline search** finds downloaded artists and albums. The letter bar shows Cyrillic, Greek and other scripts.
- **Downloads:** with the whole library downloaded, removing a playlist's download keeps its songs. Delete all downloads also stops transfers that are still running.
- **Library Doctor** looks for artist images on TheAudioDB and Wikidata when Deezer has none, and a write finishes when you leave the review page.
- **Lyrics:** Refresh Downloaded Lyrics in Library Sync, and background vocals in more files.
- **Visualizer:** previous, next and the time are on the full window, overlapping lyric lines are shown together, and the song title fades after four seconds.
- **Terminal client:** the TUI button opens it again, and it can show the real cover on Now Playing.
- **Home:** remove an album or playlist from Continue listening with a right click. A new switch hides the Offline Mode button.
- **FLAC** starts without a short silence at the front, and a streamed M4A plays to its end.

## 1.0.113

- **MilkDrop presets with their own images.** A preset that draws texture images now brings them along on import, found beside the preset or in a textures folder up to three levels above it. A preset that still cannot play says why: its shaders did not compile, its equations use syntax the visualizer does not support, it needs a texture that was not found (named), or it is a MilkDrop 3 double preset.
- **Genres:** a genre page now lists every album and every artist in the genre, however large it is.

## 1.0.112

- **Shuffle All Playlists.** A button on the Playlists title row plays the songs of every playlist on the page in one shuffled queue, each song once.
- **Visualizer presets** import from files or from a whole folder, subfolders included, and can be dropped on the preset list or the visualizer window. An "Importing: N of M" bar with Cancel shows the progress, and files that could not be imported are listed afterwards, grouped by reason.
- **Artist photo:** a click opens it full size.
- **Mini player:** it can be resized wider by its edge.
- **Back to the Main Window opens Now Playing**, a new switch in Settings > Appearance, off by default.
- **Search:** after Ctrl+F, a third Escape takes you back to the section you came from.
- **Home:** playlist names under Your Playlists wrap to two lines, and the Sonic Mix tiles follow your recent listening.
- The mini player's Shuffle button tells a screen reader which mode it is in.

## 1.0.111

- **Disc covers.** A switch in Settings, next to Show disc number, shows each disc's own cover beside its header on albums with more than one disc, when the server has one. It is off by default, and an album whose server has no disc art keeps the album cover.

## 1.0.110

- **Remember shuffle.** A switch in Settings keeps shuffle on for the next list you play, and Repeat All deals a fresh order when the queue wraps.
- **Varied shuffle**, under Smooth shuffle: each next song is picked to differ from the last in genre, decade and tempo.
- **ListenBrainz** is a fourth source in Import Listening History.
- **Lyrics:** an Extra Large text size, the Second line uses the server's own translation or pronunciation when it has one, and lyrics can run over the visualizer.
- **Artwork size in grids:** Smaller, Normal or Larger.
- **Home:** a Smart Playlists row below Your Playlists, Your Playlists picks up a playlist made on another device, and every shelf has paging buttons.
- **Genres** show their album and song counts, with a Most Albums sort.
- **Songs sorted by Date Added** covers the whole library, and Get Info shows the Date Added.
- An admin account can edit other users' playlists.
- The Music Assistant sign-in is one grouped form.
- Every library page ends above the Now Playing bar, and the All Songs selection bar sits at the top.
- The first Play, Next or Previous after launch plays the restored queue straight away.
- A ListenBrainz import whose page is cut off mid-read ends with an error instead of waiting.
- A server that refuses the client certificate after the handshake is reported as a certificate refusal.

## 1.0.107

- **Home:** a custom Home row can be filled from a genre instead of a playlist, and a row can show only between two dates each year, for example a Christmas row from 1 December to 6 January. The window may cross New Year.
- **Library:** Popular on an artist page prefers the studio copy of a song over one from a live release. When Downloaded only is on and nothing is downloaded, Playlists says so and offers Show all playlists. An empty folder page says No playlists.

## 1.0.106

- **Visualizer:** a full-window music visualizer from the player or the View menu, with presets, favorites, your own imports, automatic preset changes with a blend time, and the song title over the picture. It runs on a bundled Chromium; on a machine without Chromium's libraries NaviBeat still starts and the visualizer says it is not available.
- **Playback:** keep albums together when shuffling, AutoMix plays (similar songs, same artist, same genre, random), a sleep timer fade, Output level under Preamp, and Music Assistant players in the speaker picker.
- **Library:** Show as List for Artists, album grids, Favorites and Downloads, a Genres list, Favorite on every queue row, slide to rate, the release barcode in Get Info, and the screen reader follows the playing song.
- **Terminal client:** marking rows, a row menu, a movable queue with undo, search with Enter, half-page keys, and it reopens where you left it.
- **Command line:** `--play-artist` takes a name as typed, and commands reach a running NaviBeat over a Unix socket where there is no session bus.

## 1.0.102

- **Artist pages:** Popular and Your most played now sit right under the artist header. Both are a sideways grid of four-song columns, with arrows when you hover over them. All ten songs show, so there is no Show more.
- **Settings:** rows, switches and section titles are in sentence case, with new wording where it changed, for example "Similar albums on album detail" and "Theme & accent".
- **Automatic downloads:** the caption reads "NaviBeat downloads new music from these on its own."

## 1.0.101

- **Free online sources.** When your server has no biography, the artist page shows the one from Wikipedia, with a link to read more. Missing albums lists official albums you do not have yet, and credits, artist radio from Deezer and chart matching use the same sources. MusicBrainz is asked with one name for the whole app. The switch is in Settings, Artist Display ("Use free online sources"), on by default. Offline Mode pauses them.
- **A busy source no longer hides a section for days.** When Wikipedia or another source answers "too many requests" or a server error, nothing is stored, and the next visit asks again.
- **Charts you own** is a new Home shelf: Deezer's chart, matched to songs in your library, with Play. Turn it on in Customize Home.
- **Setup wizard:** a Downloads page after Pick up where you are, with Download only over Wi-Fi and Automatic downloads.
- **Per server and user:** Quick Play extras, the Owner choice and Library Doctor's lists are kept for each server address and user.
- **Library Doctor, Find Cover Online** also asks for the cover of the album's release group when the release itself has none.
- **Top Songs** plays the artist's most played songs when the server answers with your own favourites.
- **Playing on another device:** taking control of a device that already plays a radio station shows the station and play/pause in the player bar.
- **Casting to a UPnP speaker:** after a quick skip, the speaker plays the song the app shows. An older send never lands after a newer one.
- **Recent searches:** the x is named Remove and its whole box removes the search. The search field's clear button reads Clear search.
- **Settings:** a click on the Settings row while Settings is open goes back to the Settings hub.
- **Drag and drop on Wayland with the NVIDIA driver:** no card follows the pointer there, so the window stays smooth after a drop. `NB_DND_GHOST=1` brings it back.
- **Rockbox, Fix metadata** reads the title tag, so a file named "99 Luftballons" keeps its title and is not read as track 99.
- **Downloaded covers** show again offline after a server changes how it names covers, and missing covers are topped up on each launch.

## 1.0.100

- **No duplicate playlist changes after a dropped connection.** Creating a playlist, adding or removing songs, creating a share link or a radio station is sent to the server once. When the connection drops before the answer arrives, you see the error instead of NaviBeat sending it again, so a playlist is never made twice and a removal never takes out the wrong song.

## 1.0.99

- **Playlists open at once.** A playlist you opened before shows its saved copy right away, and the server's answer replaces it when it differs. Large playlists on slow servers no longer mean a long wait.
- **Smart playlists are safer.** NaviBeat never reads one playlist twice at the same time, and an empty answer is checked once more before anything acts on it. A smart playlist kept offline no longer loses its downloads when the server answers empty for a moment.
- **The time over the progress bar** is drawn in full above the bar when you hover it.
- **Pick up where you are** is a page in the setup wizard, right after Playback. Handing music between your devices checks every 3 seconds only while another NaviBeat is in the Connect list, and every 30 seconds otherwise.
- **Lyrics for songs with several artists** are found more often: the lookup asks by the first artist's name, then by the name as shown.
- **Search** keeps its results while you type one more character, shows no Popular row for your own favourites, and hides Share when the server has sharing off.
- **Crossfade with the equalizer:** a change to the equalizer during a fade now reaches the song that is fading out too.
- **Drag and drop diagnostics:** every line of `NB_DND_DEBUG=1` carries its time, and `NB_DND_NOGHOST=1` turns off the card that follows the pointer, for testing.

## 1.0.98

- **Year in Review** comes in three looks (Poster, One Number and Record Sleeve), with top five artists, songs and albums and a cover mosaic. Every page can be saved as a 9:16 or 1:1 PNG: Share writes it to your Pictures folder (or your home folder when there is none) and opens it.
- **Scrobble from NaviBeat:** a switch under Last.fm and under ListenBrainz sends your plays straight from NaviBeat. It is off by default, and NaviBeat tells you when your server already scrobbles to that service, so you can keep a song from being counted twice.
- **Less work in the background:** the Continue listening and listeners polls and the connection monitor pause while the window is hidden.
- **A stuck audio engine** is replaced and the song picks up at the same position, so the window keeps responding.
- **https streams on openSUSE and similar systems:** the full AppImage, the deb and the rpm find the system certificate bundle when it is not at Debian's path.
- **Verbose VLC logs** (`NAVIBEAT_VLC_ARGS=-v`) and the terminal client's log mask the login values in stream addresses.
- A new pairing reaches background tasks at once.

## 1.0.97

- **Search in the play queue:** a magnifier in Up Next filters the queue by title, artist and album.
- **Library search** ignores accents and matches every word in any order.
- **Skips are counted.** Song info shows them, and automatic mixes play often-skipped songs less.
- **Equalizer:** search AutoEQ headphones by name in the import sheet, and keep a preset per output.
- **Downloads:** Download only over Wi-Fi applies to every download, and on a metered connection the queue says it is waiting for unrestricted Wi-Fi. A new Automatic downloads group covers favorites, followed artists and playlists, and an artist tile offers Download New Albums Automatically.
- **Long tracks** resume where you stopped, from a bookmark on your server, so another device picks up the same spot.
- **Main and Home address:** a server can have both. NaviBeat uses the home address when it can reach it, pairing tries it when the main one gives no answer, and adding the same server twice offers to merge the two.
- **Add New Server** can sign in with an API key.
- A public server address typed without `http://` now uses https.
- **Year in Review** stays open through January.
- Deleting a smart playlist asks first.
- The first search waits a moment for the artist list, so artists show up in the results. Tag pages show every album of the tag in the downloaded-only view, and an artist page lists albums first.

## 1.0.96

- **Now Playing in Navidrome** shows NaviBeat once per device, also behind a proxy like octo-fiesta.
- **Settings, Sources:** choose your main listening source (Last.fm, ListenBrainz or your server) and the fallbacks. Listening Stats can read ListenBrainz live.
- **Setup:** the wizard's listening page is now "Your listening": pick your main source and any others, or skip it.
- **Home:** the Continue listening card no longer clips its buttons when the title takes two lines.
- **Artists:** the list picks up newly added artists each time you open it.

## 1.0.95

- **Headphone buttons:** two or three quick presses of your headphones' play button can skip to the next song or favorite it (Settings, Playback). The same works with a keyboard's play key.
- **Buffering** is easier to see: a moving band on the progress line, and a small "Buffering" label by the time while Now Playing waits for the stream.
- **Covers in the panel:** the cover NaviBeat publishes over MPRIS is a `file:///` address, so shells that refused the old form, like noctalia, show it.
- **Logs:** `NAVIBEAT_VLC_ARGS=-vv` now puts libVLC's own lines in the log, and a song that fails to open logs what the server answered.

## 1.0.94

- **Albums: Play Status filter.** All, Played or Not Played, next to Rating and Release Type in the sort and filter menu.
- **Popular** on an artist page asks by the artist's id on servers that support it (Navidrome 0.65).
- **Radio** reads a station only a little ahead of playback instead of filling a large buffer first.
- **iHeartRadio** stations show the song title instead of a line of attributes.
- **A damaged local file** that ends before it plays says "this file could not be opened", then the next song plays.
- **Rockbox:** a title that starts with a number, like "7 Rings", keeps it.
- **Library Doctor:** the music folder row names the computer a network folder lives on.
- New installs start with Fast lyrics animation.
- Filtered album lists keep their albums after a failed read, a server address saved with a different spelling is still recognised, and long library walks stop on a server that ignores paging.

## 1.0.93

- **What's New after an update:** from the next update on, the What's New window opens by itself the first time the new version starts. A switch in About, under What's New & Tips, turns it off.
- **Settings:** the row options (Animate artwork, Show download button on rows, Show favorite button on rows, Compact song rows, Show composers, Song menu, Show star ratings) are under Appearance, and Show Play Counts is under Artist Display. Search in Settings finds them there.
- Only answers from your own server move the "Server unreachable" banner, so Last.fm, ListenBrainz or MusicBrainz answering while the server is away no longer makes it flicker.

## 1.0.92

- **Audio Path:** click the format pill under the song to see each stage the audio goes through, from the file to the output. Right click switches the pill between Detailed and Simple.
- **Your play count without Last.fm:** the YOU count next to the listeners can come from Navidrome's own plays, with or without Last.fm.
- **Setup wizard:** a new step, "Load your listening history from", before the finale.
- **Made for You** shelves use the server's plays when this computer has none yet, and On This Day looks back ten years.
- Scrolling over a volume control shows a percentage bar, and Repeat is restored on launch.
- Genre and tag tiles show their cover; a composer with no albums of their own plays their Songs list; a navibeat:// link that names a saved server switches to it first.
- Pinned album tags travel in the settings backup, accented names sort under their letter in the A-Z rail, and each cover frees its native memory once drawn.

## 1.0.91

- **Pinned tags browse like Genres:** a pinned Navidrome album tag shows its values as Genre tiles, with a filter and a Most Albums / Alphabetical sort, and a value opens a page like a genre's, with albums, artists, songs and Shuffle.
- **YouTube Music history import:** Import Listening History reads a YouTube Music Takeout, the ZIP straight from disk, and "How to get the file" walks through the export.
- **Keep Streamed Songs** keeps a song when it starts playing, one song at a time.
- **Year in Review:** the cover year and the totals stay on one line and shrink to fit.
- An open pinned tag lights its own row in the sidebar, and a genre page's album filter shows the albums it matched.

## 1.0.90

- **Saved Queues:** save the play queue under a name from the Up Next menu and pick it up later at the same song and second, from Saved Queues in the sidebar.
- **Album sort on genre and record label pages**, with Release Date oldest first as a new order.
- **Always Show Libraries** (Settings > Server) lists two or more libraries in the sidebar as rows with a checkmark.
- **Downloads** shows Albums and Playlists as cover grids.
- **Scroll over a volume control** to change NaviBeat's own volume.
- **Fit non-square artwork** keeps the cover's own shape, corners and shadow included.
- **Show status on the badge** turns the Download, Transcode and Offline words on the quality badge on or off together.
- Output left silent while a song plays gets its volume back by itself, and the player clock follows libVLC's own events.

## 1.0.89

- **Server out of reach:** a song that can't start because the server doesn't answer is skipped to the next song in the queue that's downloaded on this computer, or playback pauses when there is none.
- **Favorites** shows your last saved starred list while the fresh one loads.
- **Search:** a search the next keystroke replaced no longer writes its older results over the newer ones.
- **NaviPen** joins More From Nenad Jokic in Settings.

## 1.0.88

- **Library Only** on artist pages: on a server that mixes streaming albums into your library through octo-fiesta, the Albums Sort menu has a Show choice, All Sources or Library Only. It appears only for an artist with both kinds.
- **Popular** plays your best copy of a song when your library has one (lossless or Hi-Res, or a higher bit rate).
- **Auto preamp** for the equalizer: on by default, it lowers the whole equalizer by its biggest boost so the curve never goes above 0 dB. The Preamp is added on top.

## 1.0.87

- **Lyrics** whose lines are all blank now show the "No lyrics" state instead of an empty panel.
- **Server Health** counts a track as having lyrics only when the lyrics have words, the same rule the lyrics panel uses.

## 1.0.86

- **Edit Quick Play:** add up to four tiles of your own after the four on Home: a genre, a radio station, a playlist or an artist. Right-click a Quick Play tile or the Quick Play heading, or use Settings > Appearance > Edit Quick Play. Each server and account keeps its own tiles.
- **Song menu:** choose the order of a song's right-click menu and hide the actions you never use, in Settings > Playback > Song menu. The Now Playing menus follow the same order.
- **Unrated** in the Albums Rating filter, right under Any Rating: only the albums you have not rated yet.
- **BPM** in the smart playlist rules, with "is at least" and "is at most". Songs with no BPM tag never match.

- **Lyrics** show when a song carries more than one lyrics tag and the first one is empty.
- A server address typed with **/rest** at the end remembers what it learns about the server, so it no longer repeats a refused request.

## 1.0.85

- **Import Listening History**, in Settings > Library & Data. Bring your plays, liked songs and playlists from Spotify or Last.fm into your Navidrome server, with each play at its original date. Open the ZIP or the JSON files from a Spotify data export, or read the history of your connected Last.fm account.
- The import uses its own player on your server and turns its scrobbling off before it sends anything, so the old plays are not posted to your Last.fm or ListenBrainz again.
- Plays it already sent are skipped, and on Navidrome 0.64 or newer so are plays your server already has, so running the same import twice does not count anything twice.

## 1.0.84

- **Album tags:** on a Navidrome server, the album page shows your custom album tags as chips. A chip opens every album with that value, and Settings > Sidebar > Pinned Tags puts a tag in the sidebar.
- **Record Labels** in the sidebar, with each label's album count.
- **Keyboard Shortcuts** can be changed: click a shortcut to record a new one. Your changes travel in the settings backup file.
- **Don't convert lossy files:** MP3 and AAC stream and download as they are, and lossless files still follow your quality setting.
- **Show composers** on album pages and in Now Playing.
- **Exclude from Shuffle** takes a yearly "Only between" window.
- **Compact song rows** for playlist pages, a switch in Appearance.

- **The mouse Back button** goes back a page on Linux.
- **Similar Artists** and **Hide entries not in your library** are there without a Last.fm or ListenBrainz account.
- **Search** starts empty when you come back to it.
- **Save in Up Next** is off while a radio station plays.
- The Output popup scrolls, so every option is reachable.

## 1.0.81

- **Mood and Context mixes** in Made for You while Last.fm is connected.
- **Discover Mix** now works without Last.fm. Replay and Time Machine ask your server, Last.fm, ListenBrainz and this computer in one order, and an empty mix says which sources it checked.
- **Songs:** clicking a song plays the whole library from that song, and Play waits for a sorted list to finish loading.
- **Rockbox:** a Sync ratings button next to Sync scrobbles, with a review window where you pick "Fill blanks only" or "Device wins".
- **Settings backup:** a file from another device only adds what it carries, and a restore offers Undo. Favorite radio stations stay on the device.

- **Leaving the server jukebox** hands the sound back to this computer right away.
- **Save in Up Next** keeps the playing song as the first track.
- **Downloads:** the "No longer on the server" mark shows only on the server the song came from.
- **Rockbox:** Fix metadata reads "2-03 Title" as track 3, and the Template and Server layouts write only what the server song says.
- **Play on:** taking back a radio station that isn't in your radio list here says so.
- Playback Speed lives in the More menu, and the position is right after a seek at any speed.

## 1.0.80

- **Playback Speed** from 0.5x to 2.0x, with Keep pitch. Open it from the More menu on the Now Playing page, the player bar or the mini player, or set it in Settings. Radio and speakers play at 1.0x.

- **Rockbox:** Fix metadata and Find Missing Artwork now match albums named only with symbols, like "+", "×" or "÷", to their own folder, and an album by the exact artist wins over a "feat." album of the same name.

## 1.0.79

- **Export Settings and Import Settings** in About: save every setting to a file and restore it later, or on another computer. A file from NaviBeat on an iPhone or a Mac restores the settings both have.
- **Downloaded songs follow your server.** New covers and changed titles reach your downloads, and a song that was removed from the server is marked "No longer on the server" and keeps playing.
- **Word-by-word lyrics** from lyrics files that carry a time stamp before each word.
- **A switch for the filter button** in Settings > Sidebar.
- **Connect shows the radio station** another device is playing.

- **Artist pages** no longer show sections named A, B, L, M, U when a tagger split the release type into single letters.
- **Rockbox:** a play with a Japanese, Chinese, Cyrillic or other non-Latin title is scrobbled to its own song, and Fix metadata and Find Missing Artwork no longer take a same-name album by another artist.
- **The All Music button** in the sidebar shows the filter icon.

## 1.0.78

- **Plays that waited offline go to your server as soon as it is back**, not when the next song starts: when the window comes back to the front, at launch, when Offline Mode is switched off, when you switch servers or addresses, and once a minute while any are waiting.
- **A song you resume is counted once**, not twice.
- **The artist song-count filter** no longer holds up the window when you change it.
- **Casting to a network speaker** writes what the speaker was sent and how it answered to the terminal log, which helps when a speaker stays silent.

## 1.0.77

- **Speaker volume keeps up with the slider.** The last value of a quick drag always reaches the speaker, also right after you switch to another speaker.
- **Listen Together: a wrong code changes nothing.** Your hosted session, your seat as a guest and the device you control all stay as they were.
- **Listen Together: Done while it searches closes the screen for good**, and a link opened while the Join screen is up fills in its code.
- **Skip for now in setup holds until you restart the app.**
- **Screen readers** read the setup page counter as "Page n of m" and the Listen Together code and playing state.

## 1.0.76

- **Radio over NaviBeat Connect.** Pick a station while you control another NaviBeat and it plays there. Pick a device while a station plays and the station moves to it.

- **Shuffle and Repeat follow the queue to another device.** What you set just before sending is what the other device plays with.
- **Shuffle on a playlist while controlling another device** plays it shuffled there, and turning Shuffle off brings back the playlist order.
- **Artist pages keep to the libraries you selected**, including the albums under Appears On.
- **Appears On lists cover albums** for artists with a big discography of their own.

## 1.0.75

- **Listen Together.** Host a session and friends join with a code or a pasted link, on any account. Guests add songs, the host keeps the controls.
- **Smart Shuffle.** The Shuffle button has a third state: after every three songs it slots in a similar one from your library, marked Suggested in Up Next.
- **Mix for now.** A Home tile with the mix for the current part of the day. The queue follows the clock.
- **Fresh Finds and a Wishlist.** Songs from ListenBrainz and Last.fm you don't have yet, on Home. The Wishlist drops a song once your library has it.
- **Pin to Home.** Pin albums, artists and playlists as your own rows on Home.
- **Snooze for 30 days.** Keep a song or an artist out of shuffles and mixes for a month. Picking it yourself still plays it.
- **Choose your player buttons** and their order.
- **Credits in Get Info.** Every OpenSubsonic contributor, grouped by role. Get Info also lists every album artist.
- **Composer** on album track rows and Now Playing, and **disc titles** on the album page.
- **Animated album covers** play on the album page.
- **Playlist folders** open one level at a time.
- **Blend tiles** on the NaviBeat Mixes shelf.
- **Play and Shuffle** on the Because You Listened shelf.
- **Filter chips** over Favorite Songs, with Save as Smart Playlist.
- **Albums and Years** filter by rating and release type.
- **Year in Review** reads the server's own scrobble history on Navidrome 0.64 and newer.
- **Songs Kept Ready**, and Pause/Resume on a queued download.
- **Streaming source badges**, with a switch to hide them.
- **Proxy header presets** beside Add header.
- **A new setup wizard**, in the window and in the terminal client, with Run Setup Again.
- Settings: Appearance & Language and Playback & Audio open to their own page.

- **iPod and Rockbox sync** keeps the files already on the player when your server gives songs new IDs, for example after a Navidrome update. Before, a later sync could offer to delete them. When part of the library can't be loaded, the terminal now says which item failed.
- **The full-window cover** loads at 1500 px instead of 400.
- **Offline**, a downloaded song is listed under every genre it carries.
- **Queued scrobbles** go out as soon as the server is back.
- **The x86_64 slim AppImage starts on glibc 2.34** (RHEL 9, Rocky 9, Alma 9), with VLC from your system.

## 1.0.74

- **The x86_64 packages start again.** In 1.0.73 the x86_64 .deb, .rpm and Arch package installed `/opt/navibeat/usr/lib/app/NaviBeat.cfg` readable only by root, so NaviBeat would not start for a normal user. 1.0.74 installs it readable by everyone. The ARM packages were not affected.
- **Every Linux build now checks its own file permissions** before it ships.

## 1.0.73

- **Favorite radio stations.** Right-click a station in Radios and choose Add to Favorites. Starred stations go to the top of Radios and come first in Home's Radio Stations. Anyone can star a station, and the stars are kept on this computer.
- **Sleep timer on Now Playing.** A moon button sits next to the "..." menu on the song Now Playing and opens the sleep timer, End of Track included. It fills in the accent while a timer runs.
- **Classical headings on mixed albums.** On an album where a work covers two or more tracks, a work that has only one track keeps its heading too. An album made only of single movements still has no headings.

## 1.0.72

- **Classical works keep their full heading.** When a track's WORK tag names the whole work (Brahms' "Hungarian Dances" over a movement called "No. 5"), the album keeps the work's full name as the heading over its movements.
- **About card on a light cover.** On an album or artist page tinted with its cover, the About card is now see-through on a light cover too, so the tint shows behind it instead of a white slab.

## 1.0.71

- **Artists song-count filter.** The Songs menu beside the sort on Artists now has All, 6+ and 10+, so artists with only a song or two can be hidden. The choice is remembered.
- **All Songs remembers where you were.** Play on an artist's All Songs asks whether to continue from the last song or start over, and Home offers the same Continue slide.
- **A click on a row stays a click.** Rows you can drag (albums, artists, playlists, songs, the sidebar) start a drag only after the mouse moves 6 dp with the button held, so a small wobble while clicking no longer turns into a drag. Thanks to the reporter of issue 42.
- **Library Doctor on a multi-library Navidrome.** When one disk holds several Navidrome libraries and you chose the disk as the music folder, Library Doctor now finds the files: it tries the stored path, then the server's real path, then each library folder under the one you chose.

## 1.0.70

- **Copy Share Link on every album tile.** Right-click an album anywhere in the app and copy its share link, without opening the album first.
- **Casting speaks the speaker's own format names.** A renderer that lists a format only under another name, such as FLAC as audio/x-flac, is now told that name for the file it gets. AAC files reach speakers that list audio/x-aac, and APE and WavPack files are announced as what they are instead of as MP3.

## 1.0.69

- **Released on This Day on Home.** A new row of albums from your library that came out on today's date in earlier years, with the year and how long ago under each cover. It reads the full release date from your tags and stays hidden while nothing matches. Turn it off in Customize Home.
- **Show source in shelf titles.** A switch in Settings, Music Data. On, the album and artist pages say "Similar Albums · Last.fm"; off, they say just "Similar Albums".
- **Similar Artists names its source.** The shelf on artist and album pages now says whether Last.fm or ListenBrainz filled it. A shelf from your own server needs no label.

## 1.0.68

- **Play on an album picks up where you were.** When the album has no saved place of its own, it now offers to continue from the last song you played in it (songs played from this version on). An album you finished starts again from track 1 without asking.
- **Lyrics open on the current line.** The lyrics panel now opens right where the song is, without scrolling up from the first verse.
- **No more false "Server unreachable".** Covers that are cancelled while you scroll fast no longer count as the server being away, so the library stays online.

## 1.0.67

- **Casting to a speaker that is already playing.** When a UPnP speaker is already playing your queue's song from your server, for example one another app started, casting to it now takes over where the speaker is instead of sending the song again, so it keeps playing without starting over. A paused speaker resumes from its own position.

## 1.0.66

- **Favorite Artists on Home.** A row of your starred artists sits right before Favorited, and it hides while it is empty.
- **Home refreshes your favourites on every visit**, so a heart set on another device shows up when you come back to Home.
- **Hearts in Offline Mode are kept.** A heart you set while the server is away is sent when it is back, and it already shows in your favourites lists.
- **Readable song lists on Filled pages.** On a cover that is bright at the top and dark at the bottom, the list behind the tracks gets a stronger veil so artist names and durations stay readable.
- **The last rows clear the player bar** on Home, Listening Stats, Downloads, the downloaded collections and record label pages.
- **Correct Song shows the current values.** Each field has its name on the left and the song's current value as the hint.

## 1.0.65

- **Library statistics by decade and genre.** Albums per decade, songs in your top genres, and the share of the library you have played.
- **Song Path to Here.** From any song, build a path that ends on it and starts from the song that is playing. Set the number of stops in Settings.
- **Artist counts are shortcuts.** The song count opens All Songs, the album count jumps to the albums.
- **Similar artists you don't own.** The server's similar artists include names missing from your library, shown dimmed.
- **Songs > Play plays the whole library.** It starts with the loaded rows and adds the rest page by page.
- **Smoother crossfade.** The outgoing song always fades out before its file ends.
- **Exact seeking in Ogg files.** Seeking in an Ogg Vorbis file played as is lands where you click.
- **Home network behind split DNS.** One server address that resolves to a private address at home counts as home.
- **Downloads keep small lossy files as they are.** A lossy file at or below the download quality is saved without converting.

## 1.0.64

- **Quality lists in order.** Every stream and download quality picker lists Opus, then AAC, then MP3, each from highest to lowest.
- **Continue keeps the shuffle.** Continue on a playlist you left shuffled picks up on the same song and keeps shuffling.

## 1.0.63

- **Your settings stay set.** Open Now Playing when you press play, Hide NaviBeat Mixes in Playlists and the synced swipe-cover setting keep their value after you restart NaviBeat (issue #40).
- **Song Path goes further.** A Song Path can now have up to 20 stops.
- **" - EP" is dimmed.** A title that ends in " - EP" shows that part dimmed, like " - Single".
- **A menu for radio in the mini player.** While a station plays, the mini player has a ... menu with Pin Window On Top and Open Station Website.
- **Crossfade inside an album.** With Gapless playback off, crossfade also runs between songs of the same album.

## 1.0.62

- **Composers reads your whole library.** The Composers list now reads every artist on the server page by page, 500 at a time, instead of stopping at the first 5000. On a large library, composers past that point now appear.

## 1.0.61

- **Radio stations given as playlists open.** An internet radio station saved as a .pls or .m3u address plays its stream.
- **Smooth shuffle.** An optional setting in Settings. Shuffle picks each next song by genre, year, tempo and loudness, and avoids the same artist twice in a row when it can. It is active after Library Sync finishes its first sync.
- **Show Artist lists every credited artist.** In the player menus, a song with several credited artists shows them in a submenu.
- **Two voices, one steady view.** When two voices sing at once, synced lyrics keep the earlier line in view.
- **Back to the start plays from the start.** Seeking back to 0:00 in a resumed stream plays the song from its beginning.
- **The Now Playing bar grows with the text size.** The title and credit lines keep their margin at larger sizes.

## 1.0.60

**An artist follows your library selection**

- **An artist follows your library selection.** With a library selection set, an artist's albums, All Songs and Play on an artist show only the libraries you selected, so a record kept in two libraries appears once.
- **Instant Mix and Artist Radio keep octo-fiesta songs.** Under a library selection, songs that come from octo-fiesta stay in the mix instead of being filtered out with the rest of the outside catalogue.
- **Library Doctor works with a client certificate.** If your server asks for a client certificate, Library Doctor now presents it, the same as the rest of the app.

## 1.0.59

**Add New Server, and a switch that checks its own target**

- **Add New Server.** Settings has an Add New Server button beside Add Account on This Server, and the server switcher at the bottom of the sidebar, which appears once you have two saved servers, has the same entry. It asks for a server URL, a username and a password. The server you are connected to is saved first, so the way back is one row in your saved servers list.
- **Switching checks the server you are switching to.** Choosing a saved server now tests that server's own address before anything changes, so a switch either lands on the server you picked or leaves your current session as it was.

## 1.0.58

**Name lookups take turns, mix taps replace each other, progress where you tap**

- **Name lookups take turns.** When a mix, an artist's Play or Shuffle, or Year in Review turns song and artist names into library entries, the lookups now run one at a time in a queue of their own. Covers, playback and everything else you click in the meantime are no longer stuck behind a hundred searches.
- **A new mix tap replaces the one under way.** Tap Discover Mix, then another mix, and only the second one plays. The first stops looking up songs the moment you tap.
- **Progress where you tapped.** A mix tile shows a thin progress bar along its bottom edge while it works. An artist's Play and Shuffle buttons fill from left to right as their songs are found.
- **Year in Review opens at once.** The page appears the moment you click it, with a progress bar, and the summary fills in when the lookups are done. An empty year says so, and a failed load has a Retry button.

## 1.0.57

**Screen-reader field names, Mix with Playlist, a Playlists filter**

- **Text fields for screen readers.** Every text field now gives a screen reader its label as the name and reads as editable. Measured through AT-SPI on Linux: a field that reported an empty name and no editable state now reports its label and the editable state, and the typed text stays readable. The password box keeps the name Password.
- **Mix with Playlist.** The menu of a playlist has Mix with Playlist. Pick a second playlist and the two play one song at a time, alternating. While a mix is running, Up Next shows a Mixed with row and a Stop mix button that takes the second playlist's upcoming songs out and leaves everything else in place. In the terminal client, X in Up Next stops the mix.
- **Filter on Playlists.** The Playlists page has a Filter field, like Radios, Artists and Songs. It narrows the list as you type, keeps a playlist inside its folder, and says No matches when nothing is left.

## 1.0.56

**A-Z rail, Song Path, saved stations without the server, lyrics pauses**

- **A-Z rail.** Artists, Composers, Albums and Songs get a letter rail. Click a letter to jump straight to it. It shows when the list is sorted by name.
- **Songs keeps loading.** The Songs list now carries on past its first 200 rows as you scroll.
- **Song Path.** Where your server advertises sonicSimilarity (AudioMuse), the song menu has Song Path to…, right after Play from Playlist. Pick where the path should end, then play it or save it as a playlist.
- **Saved radio stations without the server.** A saved station plays from its own stream, so it works while your server is away. The offline Home lists your saved stations.
- **Show Artist as a submenu.** A song with several credited artists opens a list of them, and you pick which artist to show.
- **Lyrics pauses.** A pause bar fills before the first lyric line, and in word-by-word karaoke the pause after a sung line is timed from where the words really end.
- **Quality badge on album tiles.** A new switch, Show quality in album grids, puts a Hi-Res, Lossless or High badge on the album grid tiles. It is off by default.

## 1.0.55

**Play from Playlist, Add to Playlist in more places, genre tree sort**

- **Play from Playlist.** Right-click a song and pick Play from Playlist, right after Add to Playlist. NaviBeat lists the playlists that hold the song and plays the one you choose from that song onward. It is in the song tables, the Up Next panel and the queue rows of the mini player.
- **Add to Playlist** is on the Favorites rows and on the mini player queue rows.
- **Genre tree follows the sort.** With the tree on, the sort you pick, Alphabetical or Most songs, orders every level of the tree.

## 1.0.54

**Text fields set up for screen readers, client certificates, Offline Library**

- **Text fields are set up for screen readers.** Every text input now carries a spoken name, the sign-in screen included. The disclosure rows on the sign-in screen are one named button that says collapsed or expanded.
- **Client certificates.** A certificate is imported the moment you pick it, so a wrong or missing password keeps the password field on screen and says so. A bundle with no key in it is refused. In Settings, a refused import says so.
- **Offline Library** is now Music files, Library info and Limits.
- **Offline Home.** Recently Added, Favorites and Recently Played sit above Downloaded Albums while you are offline.
- **Song rows keep room for the title.** Trailing items give way in a fixed order.
- **Library Doctor duplicates.** Keep one copy of a track. The others go to the Trash.
- **Lyrics that say only Instrumental** count as no lyrics.

## 1.0.53

**Library Doctor shows the covers before it writes them**

- **Library Doctor shows the covers before it writes them.** In the Covers review, each row puts the file's own front cover, or No cover / Unreadable, beside the picture it will embed. The first row of a run that embeds the same picture shows it large, with its pixel size, file size and how many files get it. The pictures are read from disk.
- **Keep library caption.** It now says what is saved: the list of your artists, albums and songs, and not the music. To play without a connection, use Offline Library.

## 1.0.52

**Screen readers, arrow keys, and rating and heart on Play on**

- **Screen readers.** Every Linux build now carries the AT-SPI bridge (java-atk-wrapper and the AT-SPI libraries it needs), set up for the Orca screen reader. It loads only when assistive technology is on in your desktop session, or when you start NaviBeat with `NAVIBEAT_A11Y=1`. `NAVIBEAT_A11Y=0` keeps it off.
- **Controls with names.** The cover button in the player bar is read as "Open Mini Player", the "..." buttons as "More Actions" or "More options". The position and volume lines are read as "Playback position" and "Volume" with their current value. Rows in Up Next offer Play Now.
- **Arrow keys.** Up and Down step the volume, Left and Right seek 10 seconds, wherever the focused control does not use the arrow itself. Once you move around with Tab, the sidebar keeps the arrows for itself. All four are in the command palette and on the Keyboard Shortcuts page.
- **Play on carries rating and heart.** When you hand playback to another device over Connect, the song's rating and heart go with it, both ways. A NaviBeat that is being controlled confirms each command it applied.
- **Sonic similarity first.** On a server that offers AudioMuse sonic similarity, Instant Mix, Because You Listened, Sonic Mixes and Discover ask for sonically similar songs first, and use the standard similar songs when that returns nothing.
- **Offline playlists resume on the right song.** After NaviBeat opens again, a downloaded playlist starts at the song you were on, or the next downloaded song after it. Playing from the offline playlist page is remembered as that playlist for Continue.

## 1.0.51

**A queue fill stays with the account it started under**

AutoMix, the next album, Random Album Radio, Instant Mix, artist radio and the queue restored at launch each fetch their songs first. If you sign out or switch accounts while that fetch is out, its songs are dropped instead of landing in the new queue. Clearing Up Next also ends an AutoMix, next album or launch restore fetch that is still out.

## 1.0.50

**Every play of a song counts as a listen**

A song on Repeat One scrobbles each time round, and so does a song started again with Previous or rewound into its first five seconds. Pausing and resuming inside one play still counts once.

## 1.0.49

**One computer, one Now Playing row on Navidrome**

NaviBeat sends the same client id with every scrobble and playback report, so the server lists this computer once. The Continue card shows one row per device.

**Quitting tells the server playback stopped**

Quit from the tray, Ctrl+Q, MPRIS Quit or a logout reports the stop. Closing the window while music plays on in the tray keeps playing.

**Downloaded albums show their cover in the MPRIS panel offline**

Albums downloaded with an earlier version get the missing cover size filled in once, on Wi-Fi or a wired network.

## 1.0.48

**Downloads keep their quality details**

A downloaded song keeps its bit rate, bit depth, sample rate, format and every credited artist. Songs downloaded with an earlier version get them filled in once from the server.

**Downloads are named after their real audio format**

Also on servers that report a suffix such as Remote.

**Lyrics with several singers**

The lead voice (v1) always sings on the left, whoever starts, and group lines sit in the middle.

**Paging ends on a page that brings nothing new**

Keep library on this device, Songs and the library's playing time finish on servers that answer every page with the same albums.

**Every playback start prints a `[PLAY_ORIGIN]` line**

It names what started it: the app, MPRIS, Connect, Continue here, Send to or the control bus.

## 1.0.47

**Connect: every device that is playing, on one Continue card**

When music plays on more than one other NaviBeat, the Continue card lists each device on its own row, each with Continue here and Control. Three rows show at once, and "+N more" opens the rest in place.

**Classic Subsonic servers**

On a Subsonic 6.1.6 server, Songs lists the whole library, Keep library on this device syncs it, a partial word finds songs in search, and the saved play queue comes back so Continue appears.

**AutoMix and Repeat**

With Repeat on, AutoMix steps aside, so the queue you repeat stays the queue you picked. AutoMix has its own switch in Settings, under Playback, and it is remembered when you quit and open the app again.

**Covers**

Covers load when several views ask for the same one at once: one request per cover and size, and an empty answer from the server is asked for once more.

**Library selection**

Albums, artists, genres, composers, songs, favourites and Home reload once when you pick another library, and an answer for the old one is dropped.

## 1.0.46

**Control another NaviBeat on your network**

The output picker has a "Play on" list with every NaviBeat that is open or playing on this network. Pick one and this window becomes its remote. The Continue card gets a Control button, and a thin "Playing on" strip shows which device you are driving.

**Keep library on this device**

A switch in Settings keeps a copy of your library on this computer, so a large library browses from disk. Offline, the whole library stays browsable and only the songs on this computer play.

**Add Account on This Server**

A second user on the same server, each with their own queue.

**Share Settings**

Settings > About > Share Settings makes a link and a QR code with your setup. Paste a navibeat://settings link to take someone else's.

**Lyrics**

TTML lyrics with several singers place each singer's lines on their own side. Reading (kana) and Furigana for Japanese lyrics, with the dictionary (13 MB) downloaded the first time it is needed. Auto lyrics style fills word by word when the lyric is word-timed and lights the whole line when it is not.

**Quality badge and play count**

Detailed shows the format and numbers, Simple shows Lossless or Hi-Res only. "Show my play count" turns your own play count beside the listener count on or off.

**Playlists and radio**

A filter field on the playlist page. The Owner choice holds on every list of your playlists. Downloaded playlists keep repeated songs. Radio Stations show as a list or a grid, station artwork fills the cover, and the tray shows the station that is playing.

**Smaller things**

A song resumed partway plays from that point even when the server sends the whole file. Long durations no longer wrap, and the record label carries a building symbol.

## 1.0.45

**Quality on album and playlist rows**

Hi-Res, Lossless and High tracks get a small tier mark beside the duration on album and playlist pages. "Show quality in song lists" in Settings turns it off.

**Similar Artists on the album page**

Seeded from the album's artist.

**Long artist credits on Now Playing**

A track with several artists shows every name instead of cutting the second one short.

**Hearts that could not be sent are sent again**

A heart kept while the server was out of reach is sent again on its own a few times over the next minutes.

**Library Doctor and streaming catalogues**

Songs that a proxy such as octo-fiesta merges into an album from a streaming service are left out, so Check Files reports only the files in your library.

## 1.0.44

**ReplayGain from your server's tags**

Track and album gain come from the values your server reports and are applied on the equalizer preamp, live, including across a crossfade. Radio and Direct Playback stay at unity.

**Genres follow the library picker**

With one or more libraries selected, the genre list and genre songs come from those libraries only. The picker itself now works in Offline Mode, and new downloads remember which library they came from.

**On the artist page**

Popular shows five songs, with Show more for ten, and a row plays the shown songs from the one you picked. On Your Playlists lists your playlists that hold this artist's songs.

**More**

- A Similar Tracks on Now Playing switch in Last.fm settings.
- Streaming catalogue items (octo-fiesta) carry a service pill and get Save to Library first in their menu.
- A downloaded playlist has the sort menu of its online page.
- When a song's own cover is a still, Now Playing also tries its album's cover for an animation.
- A track the player cannot open is tried once as MP3 320 before it is skipped.
- A radio station on plain http opens one connection, similar shelves share one Last.fm request, Similar Albums ranks ties the same way every visit, and casting to upmpdcli follows the speaker onto the next track.

## 1.0.43

**Synced lyrics ripple into place**

When the next line becomes active, the lines below it follow one after another instead of moving as one block. Fast lyric scrolling shortens the ripple, and Instant or reduced motion turns it off.

**Composers in your downloads**

Browsing only what is on this computer, Composers lists the people credited as composers on your downloaded songs, not every downloaded artist. Downloads made before this update get their credits filled in once, the next time the server is reachable. Until then the list says why it is empty. The Composers row in the sidebar no longer goes missing on servers whose artist list has no composers in it.

## 1.0.42

**Your own plays beside the listener count**

Signed in to Last.fm, Now Playing, the bar and the mini player show how often you have played the song, as "▶ 12 YOU" beside the Last.fm listener count. The terminal client shows it on its listeners line.

**Square covers in the system player**

The desktop media panel (MPRIS) gets the song's cover cut to the same centred square the app shows, unless Fit non-square artwork is on. Station pictures keep their shape.

**Setup and playlists**

The setup wizard's first page names every platform NaviBeat is on. Add to Playlist and Manage Playlists show a spinner while they save, keep the list still until it is done, and say there are no playlists only after the server has answered.

## 1.0.41

**Because You Listened asks the right source**

On a server that runs AudioMuse the shelf comes from your server, otherwise from Last.fm, and its badge names which one answered. Thirty songs.

**My Playlist Rows by owner**

A Home row can fill from your playlists or another user's, optionally public ones only, and show them In order or Shuffle. The row editor says that a row needs a name before Save turns on.

**Setup and pairing**

The setup wizard's last cards open what they describe: Direct Playback and Lyrics go straight to their Settings section. When the server's certificate is not trusted, the pairing screen says so and how to fix it. What's New shows the five newest features.

**Fixed**

A heart tapped while favourites were still loading stays set. The last control on every Settings screen, Save changes on Server addresses included, stays above the playing bar. A server without jukebox mode is asked about it once per session.

## 1.0.40

**Play the Artist's Next Album**

A new switch in Settings, Playback, off by default. When the last song of an album played in order starts, the same artist's next album by release date is queued right after it. On the artist's last album nothing is added, and AutoMix carries on if it is on.

**Radio on a network speaker**

A radio station now plays on a UPnP / DLNA speaker picked in Output, the same way a song does.

**Pinned Playlists and My Playlist Rows**

Pin playlists so they come first, with their own row on Home, and add your own Home rows built from playlist name rules.

**Offline**

When the server is not answering, Search looks in your downloads instead, and searches the server again once it is back. Quick Play on the offline Home plays from your downloads.

**Library Doctor**

A multi-disc album numbered straight through (1 to 24 across two discs) is no longer listed as partial.

## 1.0.39

**Radio Stations on Home**

Your server's internet radio stations get their own row on Home, right after Your Playlists and before Made for You. Click a tile to start the station, or click the row's title to open Radios. You can move the row or turn it off in Customise Home, like any other section.

**Keyboard focus**

At launch, after you leave Search and after a dialog closes, the keyboard focus goes back to the sidebar instead of being lost. Search still puts the cursor in its field, and a text field you are typing in keeps its focus.

## 1.0.38

**Airsonic Advanced**

A server that only speaks an older Subsonic REST version, such as Airsonic Advanced (1.15.0), now pairs. When the server answers that it needs an older version, NaviBeat asks once more in that version and remembers it for that server, so playback, covers and downloads use it too. The message for a server that is too old now says to update the server, not NaviBeat.

**Shuffle**

A shuffle never starts on the song that is already playing, and does not put it back in the new queue: Shuffle Mix on Home, Shuffle on the Songs list and genre shuffle. Shuffle on the Songs list now leaves out what you excluded from shuffle in Settings, as the other shuffles already did.

## 1.0.37

**Large offline libraries**

Offline search, offline Home and downloaded collections stay quick with tens of thousands of downloaded songs. The search runs off the window's thread, so typing never waits for it, and a newer keystroke replaces the older search. Offline Home works out every playlist in one pass over your downloads instead of one pass per playlist.

## 1.0.36

**Servers behind a client certificate (mTLS)**

A server that asks for a client certificate now plays, not only browses. NaviBeat hands the stream to its player through a small relay on your own computer (127.0.0.1) that presents your certificate, so playback, seeking and crossfade work behind mTLS and behind proxies that need custom headers. Downloads, covers and casting present the certificate too, and only to your server.

**Also in this release**

- Refresh Lyrics, in the song menus and at the end of the lyrics panel, asks your server again past the saved copy
- Listening Stats open with your saved numbers at once and add Most played on your server, and work without Last.fm too
- No crossfade between songs of one album played in album order
- Now Playing on This Server, a Home section you can turn on in Home Layout
- Album names dim their version part, like song titles
- After a launch with the server out of reach, the queue comes back from your downloads

## 1.0.35

**Tray icon on Wayland desktops**

On desktops whose tray speaks StatusNotifierItem (KDE Plasma, Waybar, Noctalia, XFCE and others), NaviBeat now registers its own tray icon with its name, logo and menu. A click on the icon or Open NaviBeat brings the window back. Desktops without one keep the classic tray icon.

**Also in this release**

- Recently Added, Recently Played and Recently Released ask your server again each time you open them, so an album you just added shows up without a restart
- Smart playlists: a rule on a playlist that can't be read names that playlist, with Retry, instead of showing an empty result
- A downloaded song whose clock runs past its end moves on to the next song

## 1.0.34

**Popular songs on album pages**

A flame in front of the track number marks up to three popular songs on each album. Choose where popularity comes from in Settings, Artist Display, Popular songs: your server (the default), Last.fm, ListenBrainz, or off. When a source has no answer, the album simply shows no flames.

**Also in this release**

- Song titles: the version part at the end of a title, such as (Remastered 2009) or - Radio Edit, is drawn lighter and a little smaller. Settings, Appearance, Dim version text in song titles turns it off
- Now Playing: a song on a compilation can show the cover of its own single or album, from Last.fm. Settings, Now Playing, Song cover for compilation tracks, off by default
- Home Layout says why Because You Listened is hidden when it has nothing to show
- Mini player: Volume opens a slider above the button
- The log says why a crossfade did not start, and why a local copy for it was not made

## 1.0.33

**Library Doctor**

- Upgrade to Word-by-Word, on the Lyrics card: asks your server for word-timed lyrics for songs that only have line lyrics. NaviBeat writes nothing; a server lyrics plugin does the fetching
- Library Doctor Options: Show stethoscope on album covers, off by default. The note on album pages keeps its own switch
- Partial albums no longer get a stethoscope on their cover

**Also in this release**

- Continue here starts the song at the position it was taken over from, and reports it to the server in the same order as the other NaviBeat apps
- Word-by-word lyrics: the line becoming active grows smoothly instead of jumping, and a tap on it seeks, like any other line
- Album menu: Play Next and Add to Queue show only for an album with songs
- Settings, Scrobbling: the Last.fm row looks and works like the ListenBrainz row

## 1.0.32

**New: Library Doctor.**

A new sidebar workspace that finds the tag problems that make Navidrome show one record as several albums, and fixes them in your files. Free on Linux.

- Checks for split albums, compilations that are not marked, track numbers, covers, damaged tag text, duplicate imports and partial albums, from your server alone
- Choose the folder that holds your music (for example the mounted NAS share) and NaviBeat confirms each finding against the real files before it offers a fix
- Every fix goes through a review sheet, is journaled before a file is touched, and can be undone from Write History
- Look up an album on musicbrainz.org, find missing covers online, and fill in missing lyrics as .lrc files
- A count in the sidebar, a note on affected album pages and a badge on the album grid

**Also in this release:**

- Now Playing: the blurred background fades to the next song's cover instead of cutting
- Settings, Lyrics: Blur distant lines, on by default
- Text size: Bigger Text, Smaller Text and Actual Size with Ctrl +, Ctrl - and Ctrl 0, in the View menu and the command palette
- Manage Playlists: one song's playlists in one dialog, checked where it already is, to add it or take it out
- Album Versions, and Shuffle Mix can choose its first song
- Downloads, Artists groups by album artist; removing an artist keeps songs a downloaded playlist still lists
- A playlist you have open refreshes its download state when songs are added to it
- Home: Your Playlists shows a playlist in a folder by its own name
- Names that start with a symbol or an emoji sort before numbers and letters
- ListenBrainz: songs you starred on your server are loved on ListenBrainz too, at Sync now and once a day
- Chinese and Japanese karaoke lines sweep character by character
- A radio song that only exists on a compilation gets its cover
- COSMIC and other Wayland desktops: the dock shows the NaviBeat icon, and the window opens centred at fractional scaling
- An artist without a Last.fm biography no longer shows a raw link
- A click next to the "..." in the player bar no longer opens the artist page
- A right-click menu stays put while downloads or ratings update
- Buttons drawn in your accent colour keep their icon readable with very dark or very light accents

## 1.0.31

- On a Filled album or artist page, the album and artist menus sit on the header, and the album menu has Show on MusicBrainz.
- The playhead no longer jumps ahead after a seek or a stream recovery. Scrobbles, MPRIS and the scrubbers read the same corrected position.
- A ListenBrainz love sends the song's own MusicBrainz recording when the server has it, instead of a search by name.
- If your starred songs cannot be read, the favourites sync stops for that pass instead of starring a guessed copy.

## 1.0.30

- Servers behind your own certificate authority: NaviBeat trusts the certificates your system trusts. Add your CA to the system store once and it connects.
- Ctrl and Shift click select several songs in any song list, with Play Next, Add to Queue, Add to Playlist, Rate and Send to RockBox for the whole selection.
- Rate a selection at once, from the Select bar or the right-click menu.
- Fade on pause and play, in Settings, off by default.
- Home tiles in Large or Compact, and the Lyrics and queue panel as a floating card or a docked column.
- Radio Now Playing looks like song Now Playing: the same backdrop and cover, the announced song's lyrics, Previous and Next Station.
- Genre pages carry the genre into the albums and artists you open from them.
- Downloaded playlists follow the server, and a library-wide download lists its playlists offline.
- AutoMix tries more sources and keeps playing at the end of the queue.
- A stream that never starts is retried once, then skipped.
- Starring a song loves it on Last.fm and ListenBrainz when you have connected them, plus a daily sync of your favourites.
- The setup wizard has every page of the Mac's, Return presses Continue.
- Share on a New Releases tile copies the release and its MusicBrainz link.
- When the desktop places the window partly off the screen (seen on COSMIC), NaviBeat now moves it back on.
- The album and Recently Added filter box no longer empties while the list stays filtered.
- DLNA and UPnP speakers (WiiM and others): several causes of a song restarting or repeating are fixed.
- Add to Playlist no longer offers playlists the server will not let you change.
- Artist Play queues every album once and retries one that fails to load.
- Plays made while the server was away are kept and sent later.
- A song title with a comma inside brackets no longer splits an album into sections.
- MPRIS shows the station picture during radio.

## 1.0.29

- Closing NaviBeat keeps the music playing. The close button, Ctrl+W and the window manager's close leave the music and the controls running. Click the tray icon or open NaviBeat again to get it back. Quit ends it.
- Show tray icon in Settings, Appearance, and under it Start minimized to tray, which opens NaviBeat straight in the tray.
- Stop while casting to a speaker pauses the speaker at once, and a pause you press is no longer undone a moment later.
- After a Stop, Random Album Radio stays stopped instead of starting a new album.
- In the mini player, the lyric lines around the one being sung are a little larger, as on the Mac.
- A search started from your desktop shows NaviBeat even when it was closed to the tray.

## 1.0.28

- Songs as a table. A List / Table switch on Songs. The table has Title, Artist, Album and Duration; click a header to sort, double click to play from that row, right click for the song menu.
- Show on MusicBrainz. Albums, artists and songs that carry a MusicBrainz ID open their MusicBrainz page from the menu, whether or not ListenBrainz is connected.
- Letter headings in Artists. A, B, C headings over the artists when they are sorted by name.
- Add to Playlist works offline. Songs added without a connection wait and go to the server when it answers, and a new playlist can be made offline too. The three playlists you added to last sit at the top of the list. If the server refuses, the dialog stays open and says which playlist and why.
- Now Playing opens where you left it. Lyrics or Up Next, as you had it last, also after a relaunch.
- After you play something, Recently Played, Most Played and the top of Home show it when you come back to Home, and Favorited shows an album you just hearted.
- Home holds each section's place while it first loads, so nothing jumps.
- Lyrics without timestamps get the pronunciation line too.
- Text on album and artist pages tinted by the cover picks light or dark from the part of the cover you see.
- The Add to Playlist dialog lists only playlists you can edit.

## 1.0.27

- Recently Played on Home. A new shelf right after Most Played, with the albums you played last, the same list as the Recently Played page. Its title opens that page, and you can hide or move it under Customise Home.
- Equalizer from Now Playing. The Now Playing menu opens the equalizer in a sheet over the player, so you no longer leave for Settings.
- Radio finds the song's cover on more stations. A station that sends "Artist - Title" as one line is now read as artist and title, so the song's cover and the artist line show up.
- The Add to Playlist dialog always shows its Add button.
- A playlist inside a folder is titled by its own name on its page, and a NaviBeat Mix playlist shows its Mix cover.
- In the terminal client, a long hyphenated word in the lyrics wraps after a hyphen instead of being cut.
- The jump buttons show their seconds, 15 included, and a jump forward stops just short of the end.
- More From Nenad Jokic opens as a sheet with a page per app.

## 1.0.26

- Favourites work offline. A heart you give with no server, or in Offline Mode, is kept and sent when the server answers again. Ctrl+L also works with the mini player in front, and `navibeat --toggle-favorite` hearts the playing song from a script.
- Radio shows the song's cover. When a station names the song it plays, you see that song's cover from your library, or from Last.fm when it is connected. The station logo stays when neither knows it. The setting is Track artwork on radio.
- Sleep timer: End of Track. Pause when the song that is playing ends.
- Rockbox sync: choose the folders on your player. Artist / Album, the same folders as on your server, or your own template such as `%artist%/%year% - %album%/%track% %title%`. A synced player moves its files rather than copying them again.
- Samplers sync into one folder under their album artist.
- A player synced from the same server under another address (LAN, a tunnel, Tailscale) is recognised as yours.
- Arrows on the Home shelves for a mouse with no horizontal scroll.
- Composer and lyricist pages list the songs they are credited on, and an artist page no longer picks up an album through a similar name in somebody else's credits.
- The playing song's row shows moving bars, without costing the processor.
- Playlist rows drag to your Rockbox player and to a playlist in the sidebar.
- The sidebar button always does what it says, also after a narrow window hid the sidebar.
- After a failed sign-in, Copy details puts what happened on the clipboard, with no password or key in it.
- Home leads with the album you were last listening to.
- The offline player shows the cover at full size.
- Radio stations show their logo on the Now Playing card and in the mini player.

## 1.0.25

- Going back to the start of a song plays it from the start. On Opus streams, a jump back used to land several seconds ahead; every seek now lands where you asked.
- The output device you pick in Settings is the one you hear. It was ignored before and the sound went to the default output.
- Synced lyrics follow the song while it plays on the jukebox or a speaker.
- An album credited to many artists shows whole names: they wrap on the album page and fit on one line on the tile.

## 1.0.24

- Play Next and Add to Queue on every song list. Right-click a song in search results, on an artist's Popular and most played, in All Songs, Appears On, a genre or a smart playlist, and both are there, as on an album.
- Recently Released has Albums and Singles. Singles lists the newest one- and two-track releases as songs, and an Unplayed-only switch filters either half and is remembered.
- With Larger artwork in grids on, album and artist tiles load a sharper cover.

## 1.0.23

- Dragging the window no longer freezes KDE Plasma on X11. Moving NaviBeat by its title bar, or dragging it out of maximized, left the whole desktop unresponsive; the pointer is now handed back to the window manager cleanly.
- Crossfades keep the sound going at the swap. The incoming track starts a moment early, muted, so there's no short gap when it takes over.
- Get Info lists every genre a song has, and genre rules in smart playlists and exclusions match any of them.
- An artist whose only release is a single or an EP gets that heading instead of "Albums".
- Pair the same account under a new server address and NaviBeat offers to bring over which playlists you mirror offline and which downloads belong to them.

## 1.0.22

- Find other recordings. On a classical album, the magnifying glass beside a work lists every recording of that work in your library.
- Synced lyrics keep their line breaks when a line becomes the active one, in Now Playing, the sidebar and the mini player.
- Songs sorted by Date Added list every song, also the ones without an album tag.
- Reverse Order in the track sort menu, for playlists, Songs and Favourites.
- Behind a proxy that needs custom headers, the panel's cover art and RockBox transfers carry them too.
- Play Next confirms with "will play next".

## 1.0.21

- Ready for Navidrome's sign-in change. Navidrome is turning token sign-in off by default. When a server refuses it, NaviBeat switches to the password form on its own, remembers that for the server, and keeps playing. A refused stream or download is reported as a failure and never saved as a track.
- Sign in with an API key, offered in the window and in the terminal client when your server lists API key support.
- Smart playlists show as tiles above the playlist grid, listed by name.
- A release tagged both album and single, or live, is filed under that one type on the artist page.
- Stop is the first item in the playing bar's ... menu.
- The Filled artist page runs edge to edge from the top of the window.
- The NaviBeat Mix shelf on Home tries again by itself when loading fails.

## 1.0.20

- The mini player's way back to the main window shows on any cover, white ones included.
- A large Interface size fits your screen, so Settings stays in reach.
- Grids follow the Mac's sizes, and their captions grow with Larger artwork.
- The panel's cover art tries again when a download fails.

## 1.0.19

- A new equalizer: a response graph you can drag, a filter type per band (peaking, low shelf, high shelf), and AutoEQ files that keep their shelves and arrive ordered by frequency.
- A track stuck at its very end moves on by itself, and a stream that freezes mid-song restarts from where it stopped.
- Downloaded playlists keep the server's order, and a mirrored playlist is listed offline.
- An Owner menu on the Playlists screen: All, Mine, or one person's playlists.
- A rating the server refuses goes back to what it was.

## 1.0.18

- A tighter Home: each shelf sits 16 points above the next instead of 32, New Releases included.

## 1.0.17

- Choose where downloads live in Settings, Downloads. The files already there move with it, and a folder on a drive that is not plugged in keeps everything: its tracks show as unavailable until the drive is back.
- Ratings given while the server is away are kept and sent when it answers again, also after a restart.
- Find on your server on a similar artist that was not in your library when the shelf loaded.
- The similar-artists shelf opens Last.fm and ListenBrainz for the tile you clicked.

## 1.0.16

- A desktop scaled to 125, 150 or 175 percent gets exactly that size, whether it comes from the desktop, `NAVIBEAT_UI_SCALE` or Interface size in Settings.
- Look & Feel in Settings, Appearance: Classic, or Artwork colour with a Colour intensity slider. It combines freely with Squared or Filled artwork, and Filled pages carry the cover edge to edge with the name on it.
- Larger artwork in grids, and a switch to turn off the grouping by release type on artist pages.
- Select on album, playlist and All Songs pages, then Play, Queue, add to a playlist or Download the picks. A picked song dragged onto a RockBox player sends the whole selection.
- Stop in the Controls list, with Ctrl+. as the shortcut.
- The last queue comes back at launch, paused, and a track the server cannot play is skipped with one notice.
- UPnP speakers get the next track in advance. The equalizer imports AutoEQ files, copies a preset as text and takes typed values.
- Animated cover art in Now Playing, a solid page under Frosted Glass, and a radio stream that reopens once after it drops.

## 1.0.15

- Sign in through a reverse proxy that uses HTTP basic auth by putting the credentials in the address, `https://user:password@your-server`. They are sent as the header the scheme defines, on every request to that server, and the custom headers on the sign-in screen keep working as they always have.
- A library that is fully downloaded still reads as downloaded after a Navidrome 0.64.0 upgrade. That release rewrites every song id, and how it rewrites one depends on how wide the old id was; both kinds are predicted now, so nothing has to be re-downloaded.
- New Releases draws one row per album, whether it is credited to two artists in your library or to one artist your library spells two ways.
- A row tapped in Search honours the setting that plays one song, which already worked in every other list.
- `navibeat --help` says which interface a command starts: on its own it opens the window, and `--tui` beside it opens the terminal client on the screen you asked for. A query is one argument, and a stray word outside the quotes is refused with an exit code instead of dropped in silence.
- The lyrics view stops resampling the clock while playback is paused.

## 1.0.14

- Drive NaviBeat from a script or a voice assistant: `navibeat --play-artist "Miles Davis"`, `--play-playlist`, and `--search` with `artist:`, `album:`, `genre:` and `year:` fields. A command reaches the copy already running, prints one JSON line, and answers with an exit code; with nothing running it starts NaviBeat and runs the command once it signs in. `navibeat --agent-skill` prints a skill file an assistant on your machine can read.
- Show all results in the GNOME overview opens NaviBeat's own Search on what you typed.
- Radio comes back by itself when the network does, so a stream that dropped in a lift or a car park starts again.
- Songs is the whole library in a stable order, paged as you scroll.
- Save your own equalizer curves under their own names, as many as you like, with the centre frequencies and Q saved beside the gains.
- An option to open Now Playing when you press play, off by default.
- New Releases says whether it is still checking your artists or found nothing in its window, instead of drawing nothing.
- An oversized answer from a server is reported as an error instead of being read into memory whole.

## 1.0.13

- Shuffle keeps every recording: two songs are copies only when artist, title and length agree, the length within five seconds, and songs with no artist or title tag are never folded into one.
- Downloads survive the Navidrome 0.64 rescan: a downloaded song answers to its old and its new id, and one whose id changed beyond that is matched by title, album, artist, track number and length when its album or playlist is opened, and keeps its file.
- Crossfade without a gap: the next song starts muted and in step, and the handover waits until it plays.
- Sharper Now Playing cover: the original image on an unmetered connection, 1200 pixels on a metered one. The original stays in memory and is never written to the cover cache on disk.
- Artist pages: the top songs are headed Popular, and Your most played lists the artist's songs you play most, five and ten with Show more.
- Casting to UPnP speakers: the queue moves on only when the speaker stops near the end of the song, Repeat One holds, and the output line says Connected to until the speaker plays.
- The full-window Now Playing closes when you go to another page, and Random Picks on Home has a refresh button.

## 1.0.12

- New Releases on Home: recent and upcoming albums, EPs and singles from the artists in your library, dated by MusicBrainz (90 days back, 180 ahead, newest first), covers from the Cover Art Archive, a tile opens the artist. A few artists are refreshed per launch, one request a second, and the shelf is hidden while empty.
- Add to Playlist takes a selection: a click picks, Add sends the songs to every picked playlist, the list is grouped by playlist folders when that switch is on, and the duplicate question asks per playlist with Skip while more wait.
- Show Bio on Artist Pages, a switch beside Show Top Songs: off, the About box is gone and the portrait grows.
- A shuffled order carries one copy of a song (artist and title); shuffle off shows every copy again.
- Custom headers for a proxy in front of the server go only to the address they were saved for: none to the home address, and downloads and covers carry them too.

## 1.0.11

- `navibeat --current-track` prints the playing track as one JSON line (title, artist, album, the artist, album and track ids, the length in seconds) and exits 3 when nothing plays; the same ids ride in the MPRIS metadata under `navibeat:` keys, so `playerctl metadata` shows them. For your own scripts and webhooks; NaviBeat stores no URL and no key.
- The output device chosen in Settings stays chosen: unplugged, sound goes to the default device; plugged back in, the choice applies again.

## 1.0.10

- The page for a connected Rockbox player draws again. Since 1.0.8 the list you pick artists, albums and playlists from could take the whole page down with a layout error the moment it opened; the list has a fixed height now and its scrollbar stays inside it. Reported on Discord from Arch, KDE on Wayland.
- Downloads wait for a busy server. A server that transcodes a few songs at a time answers the rest with "too many requests"; downloads now wait that out, a little longer each time, up to a minute, and use the wait the server asks for when it names one.
- Navidrome 0.64.0 renames every song and playlist. Downloads, downloaded playlists and mirrored playlists are recognised under the new names, so nothing is fetched twice and nothing mirrored is removed.
- Playlists can be grouped into folders on the desktop, the way the phone and the Mac already do it.
- A new setting in Playback: tapping a song plays it alone, or plays it and queues the rest of the list behind it.
- The output level is remembered between launches. Adding songs to a queue that has finished moves onto the first added song, and Next works again after a queue runs out. The lit output capsule closes the cover's panel. The Discover Mix tile says where its songs come from.

## 1.0.9

- Crossfade: one song fades out while the next fades in, over the length you pick in Settings, with no gap. Streamed songs fade too, from a complete copy the app keeps while a track plays. The fade ends the moment you press Stop, Pause or Skip, and stays out of the way while the sound goes to a Chromecast or the server's own jukebox.
- The seek bar grows while you drag it: hold the progress bar and it thickens under the pointer, with a small capsule showing the time you are about to land on.
- Stop at the end, in Settings under playback: finish this song and stop rather than rolling into the next one.
- Date Added in the songs list sorts your whole library. A playlist can be pinned to the top of the list.

## 1.0.8

- Turning the equalizer on with every band at zero now sounds exactly like turning it off. It used to take 12 dB off the top no matter where the sliders sat, so switching it on made everything quieter and the sliders had nothing to do with it. The cause was a preamp of zero handed to the audio filter, which reads like "leave it alone" and is not: the filter sits a fixed amount below unity and the preamp is what climbs back out of it. Flat is flat again, and a boosted band really does boost. Reported by SilverHammerMax.

## 1.0.7

- Seek somewhere in NaviBeat and your desktop's own media widget follows straight away. It used to sit on the old position until it happened to ask again, and some panels never ask.
- While a track is buffering, that widget reads as paused instead of counting forward through audio that is not playing yet, and picks the time back up when the sound returns.
- A cover wanted at a size that has not been fetched now comes from a bigger one already in memory rather than a smaller one, so you see a scaled down cover instead of a blurry thumbnail while the real size arrives.
- Add to Playlist has a filter box once you have enough playlists, and a scrollbar. The command palette and the Rockbox sync picker got the same scrollbar.
- If your server cannot be reached, or the machine has no network at all, Home shows your downloads instead of waiting on a request that is not going to answer.
- Sorting an artist's albums Oldest First puts a record tagged with only a year below the records of that year that carry a full date, the same rule both directions.
- A stream whose first bytes are an AAC frame is read as AAC rather than MP3 in the format badge.
- Add by address also tries the port and path a Sonos speaker serves its description on, alongside the ports it already tried.
- Starting a radio station or emptying the queue tells your server the last track stopped, so its Now Playing does not keep a finished song on screen.

## 1.0.6

- Now Playing has a Stop in its menu. It clears the queue and the current track, which is the thing pause does not do. Your desktop's own media keys and Stop button now do the same; before this they cleared what was coming up and kept playing.
- A cover the server could not answer used to stay blank for the rest of the session. Retries now space themselves out instead of stopping, so artwork appears when the connection does.
- Albums show their edition, Deluxe Edition or 2011 Remaster, beside the year and the genres. If your server already appends it to the album name, the title is tidied so you see it once.
- Tracks played from the Downloads screen bring their format badge, their explicit marking and their ReplayGain values into Get Info. A library sync no longer loses disc and track order on downloaded albums, and unstarring a track on the server now reaches the copy on your disk.
- When NaviBeat cannot reach your server it waits longer between attempts instead of asking every five seconds. The first two tries are as quick as they were.
- The player no longer reports a position of zero when it holds nothing.

## 1.0.5

- Output and volume now sit in the bottom left corner of the Now Playing cover, in their own capsule, mirroring the panel toggle on the other side. Both buttons take a hover circle.
- The output picker's first row, This computer, works. Choosing it while a jukebox session was running used to do nothing at all, which left no way back off the server.
- The artist and album under the cover open again. Either one closes the cover and takes you to that page.
- Lyrics say where they came from, and a source's "sorry, no lyrics" filler is refused rather than displayed. The rule reads the shape of the body, never the words, so a real song whose lyric is one line repeated still shows.
- The favourite heart obeys Offline Mode. A tap that cannot reach the server says so instead of drawing a filled heart that never saved.
- An equalizer band takes a typed number. Click the readout, type -3.4, press Enter. The step is 0.1 dB, a comma works as a decimal separator, and out of range clamps rather than refusing.
- Artwork handed to the system media controls is published at a size the screens can use, from the full cover rather than a cached thumbnail.

## 1.0.4

- The artwork moves when the song does. Drag the cover sideways to change track and it turns as it goes; the same motion runs on its own when a song ends. Two switches in Settings, Appearance, each with a small drawing of what it does. Both on, and both stand aside when your desktop asks for reduced motion.
- The terminal client slides its sleeve when the song changes.
- A lossless rate is written as `1.5K` instead of `1529 kbps`, and the mini player's badges wrap to a second line rather than running off the card.

## 1.0.2

- The mini player's `...` menu opens again. It had done nothing since August, so that window could not reach Add to Playlist, Show Album, Show Artist, Favorite, Rate, Last.fm, ListenBrainz, AutoMix or the sleep timer.

## 1.0.1

- Settings opens again. A build step wrote one class in a way the Java runtime refuses to load, so clicking Settings closed the app. It reached every build from 0.10.0 to 1.0.0.
- The AppImage starts on Arch and anywhere else that loads D-Bus early. It carried its own copy of two system libraries, and two copies in one process was the crash.
- Terminal client: karaoke lyrics fill in as they are sung rather than a fifth of a second late, the timeline is longer, and the controls have air between them and it.
- Play through the server, when Navidrome has jukebox mode switched on: the output picker offers it beside your speakers, with the server's own volume.
- NaviSyncRock: the failed and skipped counts open a list of which songs and why, with Copy log and Save log file, and a finished run offers to send the failed ones again. A dropped connection is retried once by itself.
- Show play counts, a switch in Settings, on every song row.
- A favourite is orange again on the light theme.
- Pairing says whether the password starts or ends with a space, and why this particular address might not be reachable.
- Every switch in Settings has a name for a screen reader.

## 1.0.0

NaviBeat for Linux leaves beta. Same app, same free download, and from here the version number says what the release ritual has been doing for a while: every build is put on an x86_64 bench and an arm64 Raspberry Pi, launched and driven there, and its decoder proven in a container that has no VLC of its own.

- Playlists can be sorted by Name, Recently Created or Recently Changed, and the choice is remembered. Pinned playlists stay on top under all three.
- Keyboard: Ctrl+L loves the playing song, Ctrl+Alt+1 to 5 rate it, Ctrl+Alt+0 clears the rating. Settings has a Keyboard Shortcuts page listing every chord, and the command palette carries Love and Rate.
- Rename and Delete are offered only on playlists you own, on the grid as well as inside the playlist.
- The Similar Tracks shelf on an album page leaves out the album you are looking at.
- Terminal client: a Settings tab on the comma key with twenty-four colour themes, your terminal's own colours among them, plus the Now Playing rework from the last release.

## 0.10.2 (beta)

- Terminal client: a Settings tab on the comma key with a Theme row and twenty-four colour sets, NaviBeat's own, your terminal's colours, and the twenty-two Omarchy themes; the choice is worn at once and remembered. The tab also carries the Now Playing switches and the server you are signed in to.
- Terminal client, Now Playing: Tab and the arrows reach Up Next with a visible cursor, the timeline has air on both sides, the controls row reads SHUFFLE, REPEAT, AUTOMIX and a wide volume bar in bold, the rating stars are spaced out.
- Light theme: accent-coloured text and glyphs use the darker ink shade everywhere, the playing song's title, the stars, the hearts and the quality badge included.
- Album pages: the Similar Tracks shelf leaves out the album you are looking at. Playlists: Rename and Delete only on playlists you own.

## 0.10.1 (beta)

- Light theme: text and icons in the accent colour use a darker shade on light grounds, so the playing song's title, headings, stars and links keep at least 3:1 contrast with any accent.
- The "Continue on this device" card keeps its progress bar moving between reports from the other device.

## 0.10.0 (beta)

- The artwork shrinks a little while paused and springs back on play. Lyrics get a text size and an active line colour in Settings, a soft shadow on the line being sung, a pause line between verses that fills in until the next verse, and line changes that glide. The blurred backdrop is painted once per song, so it stays still while the lyrics scroll.
- Terminal client: Now Playing on the big screen is rebuilt with the sleeve on top and everything under it, and three new keys: `m` for AutoMix, `z` for the sleep timer, `*` then a digit to rate.
- Settings: "Hide NaviBeat Mixes in Playlists", "Show Upcoming Concerts on Artist Pages", custom HTTP headers editable after pairing (checked against the server before they are saved), and Customise Home moves exactly the row you moved, Favorited included.
- "Continue here" pauses the device you left and starts where that device really is. "Pick up where you left off" offers an album only when the queue was that album. After a resume the clock and the scrubber agree with what you hear.
- Back on the keyboard: Alt+Left or Ctrl+[ pops the page like the toolbar chevron, the mouse's back button does the same, and the command palette lists Back.
- MPRIS `SetPosition` moves the song, so `playerctl position 90` and desktop widgets that seek to an absolute time work (GitHub #16).
- Rockbox sync keeps several songs in flight and starts the next one the moment one lands.

## 0.9.99 (beta)

- A downloaded song remembers the quality it was fetched at; the player badge shows that quality and Get Info gains two lines under Bitrate, the quality asked for and the bitrate measured from the file.
- A saved speaker that does not answer is listed greyed with "Not found. It may be off, or something else has its address." Right-click it to rename or forget it.
- The first-run wizard's Scrobbling step carries ListenBrainz beside Last.fm.
- OFFLINE replaces the download word on the quality badge while the server is away, and the Last.fm listener count reads "L.FM".
- A transcoded stream whose decoder guesses a wildly wrong length uses the library's own duration.
- The NaviFin card in "More from Nenad Jokic" opens the App Store.

## 0.9.98 (beta)

- Some albums have a track you never want to hear. Right-click any song and pick "Skip this song when the album plays". It stays in the album, greyed with a mark, and it never enters the queue when you press Play. Play it directly and it still plays.
- Cast to a UPnP speaker once and it is written down, so it comes back next time even if it answers no search. Right-click a saved speaker to rename it or forget it, and the name you give it is the name you see.
- Album and track credits use one separator everywhere.
- A play or pause press can no longer leave the player claiming it is playing with an empty queue. It rebuilds the queue instead.
- Installing an older build over a newer one no longer drops the record of which downloaded files belong to which track.

## 0.9.97 (beta)

- Playlist covers now get the same Shuffle and Play buttons on hover that album covers have, and the downloaded mark moves clear of them.
- Rockbox sync shows one progress bar for the whole run, a checklist of the steps, and the songs being copied listed by name.
- On KDE you can drag the window freely onto a second monitor.
- The "can't reach your server" banner is far less trigger-happy: a single dropped request no longer turns the app red.
- Terminal player: Now Playing splits evenly with Up Next and lyrics.

## 0.9.96 (beta)

- Downloads is a tree in the terminal client: artist, album, song, and every branch says what is
  happening under it. Press `t` on Songs and your whole library folds into the same shape, with how
  many songs and how long sit on each branch, and how much of it is already on this computer.
- Troubleshooting, new under Settings, About. Switches for playback, downloads, artwork, scrobbling,
  casting and a plugged-in Rockbox player, everything off until you turn one on, and a Prepare log
  button that writes a file into your Downloads folder. Your server address, your username and
  anything that looks like a credential are stripped from every line before it is written.
- A cover shown whole sits on a blurred copy of the sleeve instead of a flat bar.
- The Rockbox panel names the tracks it is copying rather than counting them, and each one carries
  its own progress.
- Lyrics animation speed: Smooth, Fast or Instant.
- Record labels are a place you can browse.
- Search finds what you type when an artist and a title go in together.
- Home shelves can hide entries that are not in your library.
- A TUI button beside minimise and maximise hands the window over to the terminal client.

## 0.9.94 (beta)

- Now Playing is rebuilt. It opens over the whole window and splits it down the middle: the player
  on the left, your lyrics or your queue on the right, and a capsule in the corner to swap them.
  Closing it puts you back exactly where you were, on the same page and at the same scroll position.
- The artwork grows into its own half on a wide display instead of stopping at a fixed size, and it
  sits centred there rather than pinned to the edge.
- Lyrics and Up Next open as a floating card over the content on every other screen, with their own
  close button, instead of a column pinned to the side.
- The playing bar floats. Album covers slide underneath it instead of stopping at a line across the
  window, and the last row of every list stays reachable.
- Track position, off by default: a line like "Track 3 of 11" under the album on Now Playing.
  When what is playing is not one whole album it counts your queue and says so instead.
- Explicit songs are marked with an E after the title, on song rows, album headers and Now Playing,
  taken from your server's own tag.
- Search has a "Found in lyrics" section for the songs you have downloaded, and each result shows
  the line that matched.
- Lyrics grow with the panel. A wider window gets bigger words rather than more empty space.
- Long artist biographies open properly in every language, including Japanese, Chinese and Korean.
- The check that decides between your home address and your public one no longer waits behind the
  app's own traffic, and Settings, Server addresses has a Check again button beside it.

## 0.9.93 (beta)

- Play at the end of a playlist starts it again from the first track, and so does Play after
  skipping past the last song.
- The library keeps your place. Open an album, come back, and the list is where you left it, in
  every tab that has one.
- A tunnel no longer counts as being at home. On someone else's Wi-Fi with a VPN up, the app was
  treating the home address answering as proof you were on your own network and streaming at the
  home quality tier; it now checks whether this machine shares the server's subnet.
- With no network at all, browsing goes straight to your downloads instead of waiting for a request
  to time out first.
- New in Settings: Show disc number. Off shows only a disc's own subtitle, and a disc without one
  draws no header at all.
- The artwork swipe tells a skip from a dismiss by the whole gesture rather than its first
  millimetre.
- The Playlists toolbar plus offers both a plain and a smart playlist, and the Smart Playlists
  section stays out of the way until you have one.

## 0.9.92 (beta)

**Get Info on any track.** Right click a song and the panel opens with everything your server
said about that file: the credited artists, the original release date, the format, the sample
rate, the bit depth and the channels, the size and the path, MusicBrainz and ISRC, the
ReplayGain values, and the Comment tag. Every value is selectable, so an id or a path can be
copied straight out of it.

**The NaviBeat Mixes covers are redrawn.** Each mix carries its own symbol as a watermark under
the NaviBeat seal, and the gradients run the way the artwork was designed to. A mix whose name
starts with an emoji drops it on the tile and keeps it in the caption underneath, so the
artwork stays clean and the playlist keeps its name.

**Your Last.fm and Your ListenBrainz fill in on a cold launch.** Top artists arrive with their
pictures and open the artist page on a click. Top tracks find their album art and play.

**In the terminal client, Up Next is walkable from the big Now Playing screen.** The arrows or
`j` and `k` move a cursor through it, enter plays what is under the cursor, `x` takes a song
out, and the list scrolls so the fifth song is reachable. The transport strip gained a volume
bar and marks for shuffle and repeat beside the clock.

## 0.9.91 (beta)

**Drag anything onto your Rockbox player.** An album, an artist, a whole playlist or a
selection of songs, from any list in the library, straight onto the player in the sidebar. A
card follows the cursor with the cover and the name of what you are carrying, and the player
row lights up when it is ready to take it.

**The send panel is a window of its own.** It floats above the app, so a transfer started from
a drag or a menu is visible wherever you are: the track in flight with its own progress, the
whole job, what is queued behind it, and separate Skip Current and Cancel All.

**Send to RockBox from the playlist page**, and every row on the Downloads screen can be
dragged to the player too.

**Shuffle part-way through a playlist now shuffles what is left.** What you have already heard
stays in Earlier in Queue, in the order you heard it.

**Play on an artist starts their newest release** and queues the whole catalogue behind it,
newest to oldest. Top Songs, Shuffle and Radio are the other three buttons and each still does
its own job.

## 0.9.90 (beta)

- **Changing the send format now replaces the files on your player.** An MP3 library sent as MP3
  keeps the same filenames, so switching it to Original (or to any other format) used to hit the
  "skip files that are already there" rule and leave the old encodes in place. A format change
  replaces, whatever the duplicate setting says.
- **A track that fails to transfer is no longer recorded as delivered.** The player's own record is
  written from what actually landed, so anything that failed is picked up by the next sync instead
  of being remembered as done.
- **Click the time on the right of the scrubber** to switch it between time remaining and the total
  length of the track. Elapsed stays on the left, the choice is remembered, and it works on Now
  Playing, in the player bar, in the mini player and in the terminal client.
- The **Libraries** picker in Settings opens over the whole window.

## 0.9.89 (beta)

- **NaviSyncRock can send the original file.** A new **Original (no transcode)** option in
  Settings > NaviSyncRock copies the file your server already has, untouched: same format, same
  bitrate, nothing re-encoded. The name on the device follows the real file, so a FLAC arrives as
  `.flac`. Rockbox plays FLAC, ALAC and WAV, and those files are several times larger than an MP3,
  so keep an eye on the space. DSD is the one exception: no Rockbox player decodes it, so those
  tracks are sent as FLAC.
- **The send settings are in Settings now**, as one Send Format card: format, bitrate, album art
  size and what to do about a file that is already there. The connected player's manufacturer,
  model, screen and serial show there too.
- **Lyrics your own server does not have.** A new switch in Settings > Lyrics, off until you turn it
  on, asks lrclib.net for songs your server has no lyrics for. Your server is always asked first and
  its lyrics plugin gets a moment to answer; only when neither has anything does NaviBeat ask, and
  it sends just the song title, artist, album and length.
- **The quality badge has a switch.** Settings > Now Playing turns the codec and bitrate chip off on
  Now Playing, in the player bar, in the mini player and in the terminal client.
- **Speakers has its own section** under Settings > Devices, opening the UPnP and DLNA picker.

## 0.9.88 (beta)

- **Crossfade now runs on streamed songs**, not only on downloaded ones. NaviBeat quietly fetches the
  playing song's file in the background, and once it has landed the end of that song can overlap the
  start of the next. If it has not landed by the time the fade would start, the song ends the normal
  way. Nothing is ever fetched a second time from your server for the fade: a server transcoding on
  the fly ignores a request for the end of a file and sends the beginning instead, so a tail pulled
  from the server would fade out the opening of the song you are leaving. Off by default, in Settings
  under Playback and Audio, one to twelve seconds.
- **The same album no longer appears more than once.** With more than one music folder selected, an
  album, artist or song living in two of them was drawn once per folder, so Recently Added could show
  the same record three times. Fixed on album lists, artist lists and genre browsing, and your
  server's own ordering is kept.

## 0.9.87 (beta)

- **Install it with `pacman`.** A signed pacman repository now sits beside apt and dnf, for Arch
  Linux and Arch Linux ARM. It uses the `libvlc` already in Arch's own repositories, which is how a
  package on Arch is expected to behave; the Debian and Fedora packages keep their own copy.
- **The terminal client opens with a proper welcome.** Run `--tui` on a machine that has never seen
  NaviBeat and you get the mark drawn in terminal cells, the server address, username and password on
  one card, custom HTTP headers and a client certificate a keystroke away, and a live meter while it
  reaches your server. A six page setup wizard follows, so the terminal asks everything the window
  asks on a first run.
- **Karaoke lyrics in the terminal**, filling each line in as it is sung, word by word where your
  server has the timings. `K` cycles the style, and it shares the setting with the window.
- **Album pages stop truncating.** A movement title is no longer cut where every movement looks the
  same, work headers wrap, and a disc header keeps its number when the disc also has a name.
- **Now Playing, Cover first or Text first.** A setting that hands the artwork's height to the title
  and the performers, for libraries where every sleeve is the same picture.
- **Favourites as a way to browse**, across songs, albums and artists, and it survives a restart.
- **The Downloads filter lists playlists a mirror completed**, not only the ones downloaded as
  playlists.
- **Home refresh reaches every shelf**, so a playlist deleted on the server disappears when you ask.
- **A stream that dies mid track holds the song on every path it can fail on**, including a
  connection dropped by a tunnel or a proxy, and the log now says why a track was judged finished.
- **Coming home switches the next track to your lossless copy immediately** rather than a few tracks
  later, and an AAC download from Navidrome is saved under a name that opens.
- Clicking the launcher icon of an already running NaviBeat raises the window.

## 0.9.86 (beta)

- **Settings is seven groups instead of one long scroll**: Server & Library, Playback & Audio,
  Appearance & Language, Scrobbling & Stats, Devices, Downloads & Storage, About.
- **Settings has a search box** that knows the words people actually type: "bit perfect" finds
  Direct Playback, "gapless" finds the switch, "eq" finds the equalizer. Each result names the
  section it lives under.
- **Made for You is one shelf with a badge for every source feeding it**, Last.fm, ListenBrainz and
  AudioMuse on a server that runs the plugin. The ListenBrainz weekly mixes moved into that shelf.
- **A transcoded song whose download fails now streams** instead of trying the same download again.
- **Continue here plays the song on the card**, even when the queue saved on your server belongs to
  a different session.
- **Every label on the accent colour is derived from the colour you picked**, so no accent makes a
  button unreadable.
- **Your library selection reaches the whole-genre shuffle, smart playlists** and the shelves that
  resolve a song by name.
- **Speakers can be added by typing an address** when the search does not find them, including the
  description path Denon and Marantz receivers use.

## 0.9.85 (beta)

- **Covers appear the moment they arrive.** Every grid, shelf and sleeve puts artwork on screen as
  soon as it is ready, with the pointer anywhere you like.
- **A song that stops short is finished properly**: a stream that ends earlier than the track really
  is gets picked back up and played out.

## 0.9.84 (beta)

- **Play it on the speakers and televisions you already own.** The Play on menu lists the UPnP and
  DLNA renderers on your network, and NaviBeat serves the audio from this machine, so anything in
  your library reaches the device whether or not it has heard of your music server.
- `navibeat --cast-scan` prints what this machine can see, from the terminal.

## 0.9.83 (beta)

- **Downloaded albums read in disc and track order** on the Downloads screen, the same order the
  album has on its own page.
- **Your downloaded playlists are on the Downloads screen**, grouped under Playlists with the songs
  of them that are on this machine.
- **A stutter between you and your server no longer ends the song**: a connection that drops for a
  moment is treated as the interruption it is and the music carries on.
- **AutoMix gets the last word** at the end of the queue and keeps the music going.
- **Frosted glass can always be switched back off**: a window closed by force with the setting on
  opens plainly the next time, so Settings is never behind the glass.

## 0.9.82 (beta)

- **A service that cannot be reached says so**, in a sentence about the network rather than about
  your account, with a way to try again.
- **The address you see in Settings is the address the page behind it lists**: the Saved Servers row
  and the Saved Servers page read from one place.
- **Three window buttons**: minimise, maximise and close, with full screen on F11.
- **Casting says something when a device does not answer**, and the music comes back to this machine
  at the second it left.

## 0.9.81 (beta)

- **Searching a list searches your whole library**, so the match comes back from everything on your
  server rather than from the rows already loaded on screen.
- **Sorting stays where you put it**, and it is still the order you chose the next time you open
  NaviBeat.
- **A new server address is checked before it is saved**, so the address you end up with is one
  that answers.
- **The cache limit is enforced.** The copies kept automatically while you stream are the ones that
  make room, and the downloads you asked for stay where they are.
- **The equalizer's band controls reach playback and stay set**: presets, the ten bands and the
  parametric band frequencies.
- **Every credited artist is its own link**, wherever a song is listed.
- **A song opened through a genre carries its full controls**: the heart, the whole right click
  menu, and Shuffle on the page you found it on.

## 0.9.80 (beta)

- **Browsing your downloads narrows the whole library.** With the downloaded only filter on, every
  grid and every list shows what is on this machine, and scrolling further keeps you inside it.
- **An album cover opens full size**, uncropped, the whole square as your server holds it.
- **Every credited artist is its own link**, on the album page, on the tile in the grid and on the
  shelf at home.
- **Saving the queue makes a new playlist**: Save from Up Next opens the new playlist form and
  creates it when you say Create.
- **Time Machine takes a date range**, a start date and an end date, filled in with the last
  thirty days.
- **Search starts from an empty field** when you reach for it again.

## 0.9.79 (beta)

- **Every screen laid against its Mac twin.** A list, a grid, a row and a menu are the same size
  and carry the same words on either machine, down to the sentence under a section.
- **The same menu wherever you right click**, on a song, an album, an artist, a playlist and a row
  in the sidebar, with rating as a submenu and a two step Remove Download on a song already here.
- **Composers finds every composer your server credits**, however your files are tagged.
- **Album, artist and playlist pages carry what the Mac carries**: similar tracks and similar
  albums, your server's own biography and counts, and star ratings in a column of their own.
- **Settings gained the screens it was missing**: What's New & Tips, the open source notices with
  each licence in full, Library statistics read from your server, a corrections list you can add
  to, jump buttons, and Shuffle Exclusions on a screen of its own.
- **Every heading in Downloads opens the collection it names**, and the download queue has a
  screen of its own.

## 0.9.78 (beta)

- **Browsing tells you the truth about what it is showing.** A playlist, an album and an artist
  page open with everything they really hold, and the numbers beside them are the server's own.
- **Albums play in their own order**, disc by disc and track by track, including music you
  downloaded before track numbers were kept.
- **Every cover keeps its own tile** as a grid scrolls.

## 0.9.77 (beta)

- **A command palette on Ctrl+K**: one field that reaches every screen and every playback action
  without leaving the keyboard.
- **A setup wizard**, six pages after your first pairing, so the app arrives configured.
- **Smart playlists on the desktop**: build a playlist out of rules and it keeps itself current.
- **Year in Review**, five slides with a card you can share.
- **A ten band equalizer**, presets and a preamp, applied live.
- **Servers behind Cloudflare Access or Authelia connect**: client certificates and custom HTTP
  headers are enterable at pairing.

## 0.9.76 (beta)

- **A playlist downloads from its own page.** The button reads how much of it is already here:
  Download 7/12 while it fills, Downloaded when it is complete, and a second press gives the
  space back.
- **Playlist rows carry the full trailing cluster**: stars, heart, download mark and running time.
- **A starred song already on this device looks like it.**

## 0.9.75 (beta)

- **Similar Albums sits at the foot of an album**, so the record you are looking at suggests the
  next one.
- **Every track menu offers the same verbs wherever you open it**, grouped so the one you want is
  where your eye already went.
- **Favorites got the row the rest of the app uses**: cover art, stars, heart, download mark and
  running time, with a right click that offers everything.
- **Genres can be ordered by size or by name.**

## 0.9.74 (beta)

- **Your whole library can stay downloaded.** Switch on Offline Library in Settings and NaviBeat
  keeps every album on this machine by itself, so the music is there whether the server is or not.
- **A playlist you have downloaded opens with no connection**, with its songs in the order you
  saved them, and a downloaded playlist carries a mark on its cover so you can see at a glance
  what is already on disk.
- **Lyrics also come from a lyrics plugin on your server.** If your server has one, its words
  reach the Now Playing page and the terminal client along with everything else.
- **The Last.fm listener count travels with the song**, on the playing bar, on the Now Playing
  page and in the mini player.
- **The artist and the album under the playing title open their pages.** Click either name and
  you are there, with the music playing.
- **Every shelf on Home lifts under the pointer** and offers Play and Shuffle where your hand
  already is.
- **Cover art keeps trying until it arrives.** A picture that does not come through on the first
  request is fetched again.
- **The library sorts the way the Mac does**, with numbers read as numbers rather than as text.

## 0.9.73 (beta)

- **Handing playback over is instant, wherever you are in the track.** Press Continue here on your
  phone, tablet or another desktop and this machine steps aside within a single poll. Taking a song
  over three minutes in now works exactly like taking it over three seconds in.
- **The sidebar reaches the bottom of the window**, and the playing bar sits centred over the column
  it belongs to rather than spanning the frame.
- **A server that stops answering says which request stopped.** The log names the failing call and
  the reason, so a connection problem can be traced from one run.

## 0.9.72 (beta)

- **Choose your audio output and device.** Settings > Playback names the sound system NaviBeat plays
  through and the device inside it. Both lists are read from your own VLC, so you see exactly the
  modules it has, with its own descriptions. ALSA straight to a DAC's hardware entry addresses the
  card rather than the sound server.
- **Saved servers.** Save the server you are on, save the others as you pair with them, and each is a
  two-click switch carrying the address, the account, the password, any proxy headers and a client
  certificate. With two or more saved, the sidebar names the active one with the others one click
  away. The switch pings the target before it changes anything, so a server that is asleep costs an
  error message and not the pairing you had.
- **DSD plays.** A `.dsf` or `.dff` used to run the progress bar over silence: libVLC 3 carries no DSD
  codec mapping, so the file opens, the stream arrives as an unknown codec and nothing is rendered.
  NaviBeat now asks the server for FLAC instead of the untouched file, losslessly. A deliberate lossy
  tier on a metered link still wins.
- **A ListenBrainz instance of your own.** Put its address beside the token and NaviBeat talks to that
  one instead of the public service. Similar-artist lookups against the public Labs host stop, so
  nothing about your listening goes to a service you left.
- **A genre tree built from your own tags.** Off by default, separator configurable. `Rock - Metal -
  Alternative` becomes a browsable tree and tags without the separator are left alone.
- **Answer your desktop's search box**, optional and off by default. Your artists and albums appear in
  the GNOME overview. Nothing is copied into a system index: the shell asks NaviBeat while it runs.
- **Mixes as buttons** when the NaviBeat Mixes plugin asks for that style, with the server's own icon
  and colour per mix.
- **Downloads waiting their turn are visible** under "Up next" instead of appearing to have been
  dropped.

## 0.9.71 through 0.9.60 (beta)

Casting to UPnP speakers, the Rockbox sync sweep and its zero-byte repair, the terminal client's Now
Playing screen and its lyrics that no longer get cut, the artist and album enrichment sources, the
first three GitHub issues from Fedora and Niri, playlist mirroring, smart playlist screens, and the
Windows parity round. Each one's full note is on its own
[release page](../../releases).

## 0.9.59 (beta)

- **Now Playing, full screen, in the terminal.** The cover takes as much of the frame as it can hold,
  with the track, the artist, the album, the year and the format beside it, then what is coming next
  and the time-synced words. First thing on Home.
- **`H` and `L` move the divider** between the library and the side column, two cells at a time.
- **Cover art on more terminals.** Terminals that do not announce a colour depth now get the full
  palette, so covers arrive as pictures across a much wider range of SSH clients and emulators.
- Resizing the window repaints the whole frame, so the screen is as clean after a drag as before it.

## 0.9.58 (beta)

- **Guess the Year deals from your whole library**: your favourites and your Home shelves as well as
  your songs, and it has a round ready the moment you open it.

## 0.9.57 (beta)

- **A log with the time on it** above the transport: what you queued, favourited or downloaded, kept
  on screen instead of a toast you missed. It appears only while something is recent, and **Activity**
  on Home has the whole session.

## 0.9.56 (beta)

**The terminal client stops being a list.**

- Every section in its own frame, in NaviBeat's amber, with the focused one drawn in the app's own
  red to orange gradient.
- The library, Up Next and time-synced lyrics on screen at once. `Tab` moves between them; `enter`
  in the queue jumps to a track, `enter` in the lyrics seeks to that line; `w` turns the side panes
  on or off per screen.
- **Cover art in the terminal**, one cell carrying two pixels in full colour, on album and artist
  pages and beside the transport.
- **Listening**, a heatmap of your own play log, seven days by twenty four hours, with your top
  artists, albums and songs.
- **Guess the Year**, a track from your library with its name hidden and four years to pick from.
- A line along the bottom that always shows the keys that work where you are.

## 0.9.55 (beta)

- Cover art in search results, and square tiles instead of stretched ones.
- Connect Last.fm opens your browser on desktops where it did not before, and the authorize address
  is on screen with a Copy button while linking.
- The same filter field on Albums, Artists, Songs, Playlists and Downloads.

## 0.9.54 (beta)

**NaviBeat runs without a desktop.**

- **A full terminal client**: `./NaviBeat-linux-x86_64.AppImage --tui`. On a machine with no
  display it starts that way by itself, so a Raspberry Pi or a headless server plays your library
  over SSH.
- Ten screens on the number row, album, artist, playlist and genre screens behind them, server
  search, list filter, queueing, favourites, downloads and pairing on first run.
- Keys a terminal listener already knows, with `?` for the whole map, and the arrows working
  alongside them.
- NaviBeat's colour on the progress bar where the terminal has it, stepping down to 256 colours,
  16 colours and finally ASCII. `--colors=` and `NO_COLOR` are honoured, and everything else takes
  your own palette.
- `playerctl` and the media keys see the terminal client exactly as they see the window.
- **One player per account**: starting NaviBeat while it is already running brings the open window
  to the front instead of starting a second copy.

## 0.9.32 (beta)

The first public beta of NaviBeat for Linux, on both x86_64 and ARM64.

- Ships for **x86_64** (Intel/AMD) and **ARM64 (aarch64)**: Raspberry Pi 64-bit, Asahi Linux on Apple Silicon, ARM servers
- Native desktop client for Navidrome, OpenSubsonic, Airsonic-Advanced, Gonic and Subsonic
- Full library: Home shelves, Artists, Albums, Songs, Genres, Playlists, Radio, Directories, Search
- Now Playing with time-synced lyrics, a Mini Player, AutoMix, a 10-band equalizer, ReplayGain and crossfade
- Downloads and offline playback, with Prefer Downloaded Music and an Offline Mode
- NaviSyncRock: sync your library to a Rockbox iPod or player, free on Linux
- Listening Stats, Server Health, and Last.fm and ListenBrainz linking
- Homelab-friendly: custom HTTP headers, mTLS client certificates, Tailscale, multi-library
- Frosted Glass window, dark, light and system themes, and MPRIS media-key integration
- Ships as a single self-contained AppImage with its own Java runtime
