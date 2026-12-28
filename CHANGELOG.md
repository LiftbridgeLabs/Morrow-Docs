# Release notes

Morrow for iPhone, iPad, and Apple TV is live on the App Store, and iPhone and iPad builds are also in TestFlight. The Android app is live on Google Play. Version-numbered notes for each public release are below, followed by a summary of everything the current builds do.

## 1.15.1 (iPhone and iPad)

Released December 27, 2026.

- On BookOrbit 3.13.0 and later, Statistics shows Authors, Series and Top author again, counted for the library you've picked
- Statistics shows which account each server section belongs to, for when you have two accounts on one server

## 1.15 (iPhone and iPad)

Released December 19, 2026.

### CarPlay

- New settings under Settings > CarPlay
- Start Playing: your current book starts when CarPlay connects
- Open To: choose the tab CarPlay opens on
- Library: sort by title, author or recently added, and hide finished books
- Shelves: pick and reorder the Home shelves shown in the car
- Switch Server is now the first row on CarPlay's Home and Library

### Everything else

- Sleep Timer offers End of chapter again on BookOrbit 3.6 and later
- Statistics add up when you listen on two devices the same day
- When your server can't be reached, Home has a Retry button and Morrow tries again by itself

## 1.7 (Apple TV)

Released December 7, 2026.

### Playing

- Move through a book from Now Playing. Put focus on the progress bar and press the clickpad for a marker, swipe to move it or hold Left or Right to run it, then press again to play from there. Back cancels. With Chapter chosen, the marker stays inside the chapter
- Sleep Timer offers End of chapter again for books on BookOrbit 3.6 and later
- End of chapter in a book's last chapter stops at the end of the book. The next book in Up Next no longer starts
- End of chapter stops at the end of the chapter in books made of one file per chapter. Before, it could play on into the next one
- Play/Pause on the remote starts a paused book again. Before, it could only pause
- Now Playing dims after two minutes without the remote, to protect OLED screens: the screen goes dark and a small card with the cover, title and time left moves slowly around it. Any press or touch of the remote brings it back. The Apple TV's own screen saver still starts when it's set to

### Home and connection

- When the server can't be reached, Home, Library and Podcasts have a Retry button, and Morrow tries again by itself when you come back to the app
- Continue Listening keeps its books when a refresh fails
- On BookOrbit, Home shelves and search use the same requests as BookOrbit's own website
- Listening on two devices on the same day adds up in Stats

## Android build 31

Released on Google Play November 19, 2026.

- Smart scopes and your reading streak work again on BookOrbit 3.7 and later, and a scope with more than 50 books lists every book
- Scope rows show how many books they hold
- With Rewind after pause on, a book interrupted by a navigation prompt or a notification picks up a few seconds back

## 1.6 (Apple TV)

Released November 18, 2026.

### Podcasts

- Listen to the podcasts on your Audiobookshelf server. A Podcasts tab has three views: Listening (episodes in progress, new episodes and your shows), Latest (the newest episodes of every show) and Shows (every show)
- Sort Shows by title or newest episode, in either direction, or narrow them to one genre. Each Apple TV remembers its own choice
- A show's page has its full description and its episodes in two columns, Up Next and Played. A show that spans several seasons or years gets a button for each, opening on the one you are partway through
- An episode's details have Go to Show, which opens that show's page
- Home has a Continue Listening: Podcasts row for the episodes you have started
- With several servers, the Podcasts tab offers a one-press switch to a server that has podcasts

### Playing

- The page of a book or episode that is already playing has Now Playing, which goes straight to the player, and a Play/Pause button
- Settings > Playback > Speed offers 1.15x, matching the speeds on Now Playing

### Settings and Home

- Settings works like the Apple TV's own, with your server and its connection shown on the left. Libraries can be turned on and off there, and the Library tab switches between the ones that are on without stopping what is playing
- Collections and series you pin to Home on your iPhone or iPad show on the TV's Home too
- The Top Shelf keeps up with what you listen to on your other devices, even while Morrow is closed

## Android build 30

Released on Google Play November 12, 2026.

### Home and your library

- Pin any series, collection or Audiobookshelf playlist to Home as its own shelf. Settings, Home Shelves lists your pins, and you can drag the shelves into any order
- Author and narrator pages list books by series, show the volumes you're missing, and have a sort menu
- A book's page shows its narrator. Tap the name to see everything they've read
- Discover keeps the same picks all day, and on Audiobookshelf it draws from your whole library
- New to Morrow without a server? The welcome screen's I Don't Have a Server Yet explains how to set one up

### Playing and downloads

- A refreshed Playing screen, laid out like the iPhone's
- Downloads & Storage is laid out like the iPhone's, and shows how far you've listened to each downloaded book
- Multi-part BookOrbit books play their parts in the server's order
- A streamed book that loses its connection shows an error instead of loading forever

### Android Auto

- Covers in every list and on Now Playing
- Browsing another server in the car no longer switches to it. Switch to that server when you want it

### Settings and support

- Your servers, passwords and settings come back with your Google backup. Passwords are only backed up end-to-end encrypted, which needs a screen lock on the phone
- Test Connection shows how many books and authors the server has
- Links open the guides on morrowplayer.com, and a Community row opens r/MorrowPlayer
- Opening a shared audiobook file asks before adding it to On This Device
- The warning about plain http addresses only shows for addresses outside your home network or Tailscale

### Fixes

- Home works after opening Morrow from the widget
- Fixes for rare crashes

## 1.14 (iPhone and iPad)

Released November 11, 2026.

### Podcasts

- Listen to the podcasts on your Audiobookshelf server. A Podcasts tab has three views: Listening (episodes in progress and your shows), Latest (the newest episodes) and Shows (every show, with search)
- Play, download and mark episodes Played. Podcast episodes don't count toward the free download limit, and a played episode's download is removed once you play something else
- Star a show to keep it up front, and see how many unplayed episodes each show has
- CarPlay has a Podcasts tab
- With several servers, the Podcasts tab stays on every server and switches you to the one that has podcasts in one tap. Settings > Podcasts changes when the tab shows

### Home

- The top card shows whatever is playing, a book or a podcast episode
- A Continue Listening: Podcasts row lists the episodes you have started
- When a book ends, the next one in Up Next starts after a short countdown that you can stop

### Servers

- BookOrbit 3.7.0 and later: the streak lines in Statistics are back, alongside the smart scopes from 1.13.1. See [Server compatibility](docs/server-compatibility.md), also under Settings > Support
- Audiobookshelf: a track you exclude on the server is skipped along with its chapters, and a book with tracks that have no file plays the rest and says so
- Up Next follows a book your server re-imported under a new copy
- In Downloads, tapping a book from another server asks before switching to it

## 1.5 (Apple TV)

Released November 9, 2026.

### Signing in

- Sign in to a Grimmory, Audiobookshelf or BookOrbit server that uses single sign-on. Add it under Settings > Servers > Add a Server and finish signing in on your iPhone or iPad. A server you already have can switch to single sign-on from its own page there. Each Apple TV signs in once, on its own
- Setting up a new Apple TV lists the servers it found from your iPhone or iPad, so you can restore them all or set up just one by hand
- Settings > Servers shows which account each server is signed in as, and how, so two entries for the same server tell each other apart

### Home and your library

- Continue the Series offers the next book in each series
- Finished books show a green check in the Library, the same as on iPhone
- Library search has a Clear button

### Works with BookOrbit 3.7

- Statistics shows your reading streak and longest streak on BookOrbit 3.7 servers

## 1.13.1 (iPhone and iPad)

Released November 9, 2026.

- Smart scopes load on BookOrbit 3.7.0 and later. See [Server compatibility](docs/server-compatibility.md)
- A smart scope with more than 50 books shows every book

## 1.4 (Apple TV)

Released November 3, 2026.

- Continue Listening is a row of cards, each tinted by its own cover, with how far you are through the whole book and the time left
- Library status names come from your server: Not Started, In Progress and Finished on Audiobookshelf, BookOrbit's own set on BookOrbit
- A server that uses a plain http address can be added, with a clear warning about sending your password unencrypted
- A book deleted on your server leaves the Apple TV too, while a server that is simply offline changes nothing
- A Community row in Settings opens r/MorrowPlayer

## 1.13 (iPhone and iPad)

Released October 30, 2026.

### Signing in

- Sign in to Grimmory, Audiobookshelf and BookOrbit with your server's single sign-on, such as Pocket ID, Authentik or Keycloak, and Google on Audiobookshelf. See the [Grimmory](docs/grimmory-setup.md#sign-in-with-sso), [Audiobookshelf](docs/audiobookshelf-setup.md#sign-in-with-sso) and [BookOrbit](docs/bookorbit-setup.md#sign-in-with-sso) setup guides
- Settings > Servers shows which account each server is signed in as, and how

### Home and your library

- Continue Listening no longer repeats the book shown at the top of Home
- Book statuses use each server's own words: Not Started, In Progress and Finished on Audiobookshelf

### Book page and Playing

- A book's page shows your Listening History, and a bar with Play and the chapters stays at the top as you scroll
- Playing has a Book Details button beside the title for the book's full page, and a series button for the rest of the series
- A book written by more than one author has a button for each author on Audiobookshelf

### CarPlay

- Library can show covers, small or large: Settings > Connected Devices > CarPlay

### Grimmory

- Books start playing sooner, and Details shows a book's description
- Grimmory and Booklore downloads are now stored per book. A few made before 1.13 may need downloading again; Morrow lists them in Settings > Downloads & Storage

## Android build 28

Released on Google Play October 27, 2026. This is the first Google Play release since build 21, so it also brings everything in build 22 below, which was only in testing.

### Works with BookOrbit 3.2

- Morrow signs in to BookOrbit 3.2 and later as its own app, and stays signed in through long listening sessions
- Your listening shows in each book's Reading Log in BookOrbit. Send Past Listening, in the server's Listening History, sends what you listened to in Morrow before, one time, without changing any position or status
- Saves made while a server could not be reached go out as soon as Morrow connects again, including saves for a server you are not using right now

### Home and your library

- Want to Read and On Hold shelves for BookOrbit, set in Settings, Home Shelves
- Add a book to a collection from its Details, or create a new collection with a name, icon, and description. On Audiobookshelf these are playlists, and on Grimmory and Booklore, shelves
- Long-press any cover on Home or in the Library to play it, add it to a collection, change its status, or download it
- A book you start moves to the front of Continue Listening after its first save, and Continue Listening keeps your books even when the library you picked holds none of them

### Your place is safer

- If the server has your position more than 10 minutes behind where you are, Morrow asks before going back

### Offline

- With no connection, Morrow shows your downloads instead of a Connection Failed message, and reconnects when you are back online
- A downloaded book's page opens and plays offline
- Switching servers while a download runs asks first whether to stop it

### Android Auto

- Home and your servers are there in the car even when Morrow was not already running
- Audiobooks on this device are listed under Offline

### Settings and the player

- Settings is split into pages, as on iPhone, and ends with Support: guides, Email Support, Report a Problem, and Export Diagnostics
- Keep screen awake keeps the Playing screen on while a book plays, and each playback setting has an info button that explains it
- A server's page shows the version it runs, opens the server in your browser, and marks the address in use
- Light and Dark follow your phone's setting unless you chose one
- On the Playing screen, the downloaded mark opens a menu, and casting sits next to speed and sleep
- Two Audiobookshelf accounts on the same server, each with its own API key, can both be added
- TalkBack names every player control, and each book on Home or in the Library is one stop

## 1.12 (iPhone and iPad)

Released October 19, 2026.

### Adding a server

- Type just your server's address and Morrow works out whether it's Audiobookshelf, BookOrbit, or Grimmory, then opens its sign-in with the address filled in. The supported servers are also shown as tiles to pick from
- Plain http:// works with any address, including a server you reach by name over a VPN such as Tailscale. Morrow still warns that the password travels unencrypted, and when a server answers http:// by sending you to https://, Morrow saves the https:// address
- Password AutoFill (iOS Passwords, 1Password) can link your server logins to Morrow

### Home and your library

- Continue Listening is a row of cards in each cover's colors, with a play button on every card
- A book deleted on your server leaves Library, search, Home, Siri, and CarPlay. A server that's down, or a library folder it can't reach, never removes anything: those books are marked "Unavailable on server"
- A deleted book you've downloaded stays in Library, marked "Not on the server", and keeps playing. Removing its download asks first, since it's the only copy

### Listening

- Audiobookshelf's Listening Sessions page and stats include what you play in Morrow. Settings can send your earlier listening once
- Grimmory picks up a position you reached on another device
- Multi-part books move from one part to the next without a pause
- Playback recovers by itself if iOS resets its audio system

### Downloads

- Long multi-part downloads keep going while Morrow is in the background or closed by iOS
- Turning on Auto-cache saves the book that's playing straight away, and Grimmory books split into many files are cached too

### Settings

- A Supporter badge for everyone who has left a tip or owns Morrow Unlock
- Settings, Support, Community opens r/MorrowPlayer, and About has Rate Morrow. Morrow asks for a rating once, after your first finished book

## 1.11.1 (iPhone and iPad)

Released October 17, 2026.

- Books made of several files on BookOrbit play their parts in the order your server lists them
- Skip forward and back carry across from one part of a book to the next

## 1.11 (iPhone and iPad)

Released October 10, 2026.

### Your library and your listening

- Filter chips under Books, Authors, and Narrators: All, Reading, Want to Read, Downloaded, and the rest of your server's statuses, each with a count. Tap one to filter, tap it again for All. Sort is right beside the count
- Statistics adds a shelf of the books you've finished, with See All, and shows your longest streak, this week against last, your favorite day, and active days this year
- Listening goals: set a daily, weekly, or books-per-month goal in Statistics. A daily goal shows as a trophy ring on Home that fills as you listen
- Year in Review: your year in listening on one card, square or story size, to keep or share. Hours and days count everything Morrow has tracked; top authors and narrators count from this version on. Your server's name is never on the card
- Pin any collection, playlist, or series to Home as its own shelf
- Author pages list series in reading order with a sort menu, and a book's narrator opens their other books
- A book you're part way through offers Resume with the time left
- Home shows when it last updated, or when it last updated before your server became unreachable

### Widget and shortcuts

- The Now Playing widget plays or pauses when you tap the book, without opening Morrow. Choose Opens Morrow instead in Edit Widget
- Small is the full cover with a progress ring around the play button; Large lists more of your books with their progress; iPad adds Extra Large
- Touch and hold the Morrow icon for Resume, Continue Listening, Search, and Downloads

### Playing

- Settings, Playback: previous and next buttons (Lock Screen, CarPlay, a car's wheel, headphones) can jump chapters instead of skipping, and the Lock Screen seek bar can be locked against accidental scrubbing
- Shake the phone to restart a running sleep timer, even with the screen locked; the last 10 seconds fade out as a warning
- The scrubber pauses at each chapter start with a tap you can feel, and shows the chapter's name
- After a Siri announcement or a call, the book picks up a few seconds back
- Progress line styles (Morrow Unlock): Rolling Hills, Ripple, Jagged Peaks, or Heartbeat while a book plays
- Keep next in series offline (Morrow Unlock): start a book in a series and the next one downloads. Free users see both Keep next settings locked

### Offline and first run

- With no connection, Home and Library show your downloads, ready to play, instead of an error
- Without a server yet, a welcome guide walks through the options, and Test Connection shows how many books and authors a server has
- Every empty screen says what goes there

### Accessibility and security

- VoiceOver, Voice Control, Larger Text, Reduce Motion, and Differentiate Without Color work across the player and your library
- A warning before saving a server address that would send your password over the internet without encryption (plain http:// that isn't on your home network)
- Your sign-in never follows a redirect to a different server, and the Apple Watch keeps your server's headers in its Keychain

## 1.3 (Apple TV)

Released October 10, 2026.

- Library has the same filter chips as the iPhone: Reading, Unread, Read, and the rest of your server's statuses, with counts
- Home shows when it last updated
- Progress line styles: Rolling Hills, Ripple, Jagged Peaks, or Heartbeat while a book plays
- Changes made on your iPhone, such as hiding a library, reach the Apple TV while it's open, no restart needed
- Continue Listening and Up Next follow the library you picked
- A server on your home network can be added by its IP address

## 1.10.1 (iPhone and iPad)

Released October 4, 2026.

### Your listening counts in BookOrbit

- On BookOrbit 3.2.0 and newer, every listening session goes to BookOrbit when you stop, so its stats, streaks, and time listened include what you play in Morrow. A session still counts if you close the app while a book is playing
- Send Past Listening (Settings, then your BookOrbit server, then Listening History) adds the listening Morrow kept on your device from before this update, up to the last 20 sessions per book. It is added as time listened and never changes a book's status. If you played the same book under another account or server on this device, Morrow asks before sending those sessions, because older sessions don't record which account they came from

### Staying in sync

- Morrow signs in to BookOrbit 3.2.0 and newer the way BookOrbit's own apps do, so it stays signed in and keeps saving your place
- Progress saved while your server couldn't be reached is sent as soon as Morrow can reach it again, including for a server you aren't currently using

## 1.10 (iPhone and iPad)

Released October 3, 2026.

### German

- Morrow is now in German as well as English: the app, its widgets, CarPlay, and the Apple Watch app. It follows your iPhone's language, or set Morrow alone to German in Settings, Apps, Morrow, Language
- Book titles, names, and chapters are shown as your server sends them

### Audiobooks on this device

- Play audiobook files you already have, with no server. Add On This Device in Settings, Servers, then import or link files or a whole folder from Files, iCloud Drive, or a storage app such as Google Drive, Dropbox, or Box. You can also share a file to Morrow from the Files app
- Import copies the files into Morrow. Link leaves them where they are and takes no extra room, but a linked audiobook stops playing if the original is moved, renamed, or deleted
- Files that share an album tag become one audiobook, played in order, with chapters and cover art from the files themselves. Supports MP3, M4B, M4A, AAC, FLAC, WAV, AIFF, and CAF
- Edit a book's title, authors, narrator, and series, or use Look Up Details to fill them in from Audible, Apple Books, Open Library, or Hardcover, in the order you choose
- These audiobooks play in CarPlay too. They stay on this device, are never synced, and are free to use whether or not you have Morrow Unlock. Copied books are left out of your iCloud backup unless you turn on Include in iCloud Backup

### Collections and Home

- Add to Collection, on a book's page, adds it to a BookOrbit collection, an Audiobookshelf playlist, or a Grimmory shelf, or creates a new one with a name, icon, and description
- The Collections tab shows each collection's icon and real book counts, and you can delete collections you made
- Long-press any cover to play it, add it to a collection, mark it, or download it
- New Want to Read and On Hold shelves on Home for BookOrbit servers. Turn them on or off in Home Shelves
- Continue Listening keeps your server's order, and a book you start moves to the front after a short listen

### Your place is safer

- If your server ever offers a position more than 10 minutes behind yours, Morrow asks before going back. Stay Here keeps your place and corrects the server
- Multi-part BookOrbit books pick up in the same part and spot on every device

### Settings

- A server's settings show the version it is running, and note when a newer one is out. Open in Browser opens the server's own web page, and a dot marks the address Morrow is using
- A Support section on the Settings screen holds Guides, Email Support, Report a Problem, and Export Diagnostics
- Keep screen awake while playing, in Playback, keeps the screen on while the player is showing
- Appearance follows your iPhone's Light or Dark setting unless you choose otherwise, and settings explain themselves behind an info button instead of a paragraph

### Elsewhere

- BookOrbit audiobooks show their audiobook cover, not the ebook's, when a book has both
- CarPlay: Wrap shelves onto more lines (Settings, Connected Devices, CarPlay) shows more covers at once on Home. Continue Listening follows the library you picked and catches up when an offline save is sent
- VoiceOver names every player control, the scrubber can be adjusted by swiping up or down, and each book reads its status and progress
- Switching servers while a download is running asks first, and the same book on two servers downloads as two separate copies

## 1.2 (Apple TV)

Released October 3, 2026.

- Morrow on Apple TV is now in German as well as English. It follows the language set for the whole TV, in Settings, General, Language
- Editing a server on the TV keeps its Home address and the libraries you hid, and a server you already have is caught instead of added again
- Listening done while your server couldn't be reached no longer overwrites newer progress from another device, and switching servers in the middle of a book saves your place to the server the book came from

## 1.9 (iPhone and iPad)

Released September 2026.

- A new App Store listing, with no changes to the app since 1.8.

## 1.1 (Apple TV)

Released September 2026.

### Works with BookOrbit 3.0

- BookOrbit 3.0 changed how the server answers for Home's shelves. On Apple TV 1.0, a BookOrbit server that has updated shows an empty Continue Listening, Recently Added, and Discover. 1.1 reads the new answer, and servers on an earlier BookOrbit keep working as before

### Finding your books

- Search the Library by title, author, or series. Words match from their start, so "King" finds Stephen King and not Mockingjay
- Books in a series show their number on the cover, and a book's page says which series and number it is
- Pick which library a server shows, in Settings, Servers. Servers are listed in alphabetical order
- Home names the server it is showing

### Switching servers

- Each server remembers the book you were listening to, and brings it back when you switch to it
- Now Playing fills in straight after a server switch, and comes back quickly on a very large server

### Elsewhere

- The Top Shelf fills in after an update without opening Morrow twice
- Covers that fail to load while the server is busy try again instead of staying gray
- Share Passwords with iPhone and iPad, in Settings, Servers, puts the TV's saved server passwords where a phone or iPad that lost them can restore them from iCloud

## 1.8 (iPhone and iPad)

Released September 26, 2026.

### Apple Watch

- Morrow now has an Apple Watch app. Send a book to the Watch from its page or by long-pressing its cover, and the Watch downloads it to play with Bluetooth headphones, with your phone left behind
- Your place is saved to your server, so the phone picks up where the Watch stopped. Listening done without a connection is sent once the Watch is back online
- While a book plays on your iPhone, the Watch shows it with play, pause, and skip controls, using the phone's own skip lengths
- Settings, Connected Devices, Apple Watch shows each book on the Watch with its size

### Works with BookOrbit 3.0

- BookOrbit 3.0 changed how the server answers for Home's shelves. On Morrow 1.7, a BookOrbit server that has updated shows an empty Continue Listening, Recently Added, and Discover. 1.8 reads the new answer on the iPhone, iPad, and CarPlay, and servers on an earlier BookOrbit keep working as before

### Library

- Sorting the Library works again on BookOrbit, and the Library remembers the sort you chose
- Status filters show how many books each one holds, and a status you set on a book's page shows up in the filter straight away
- Search matches words from their start, so "King" finds Stephen King and not Mockingjay

### Your place is safer

- Listening done offline no longer overwrites newer progress from another device when your phone reconnects
- Switching servers in the middle of a book always saves your place to the server the book came from
- Marking an Audiobookshelf book Finished, or hiding it from Continue Listening, can no longer reset its position
- If the next book in Up Next cannot be loaded when a book ends, it stays in Up Next
- Each server remembers the book you were listening to, and brings it back when you switch to that server

### Passwords and settings

- Server passwords now move with your device to a new iPhone or iPad, and a server with no saved password asks for it before signing in
- Restore from iCloud fills in a missing password for a server you already have
- Settings is regrouped into Servers, Playback, On This Device, Connected Devices, Library, and App. Downloads, the storage limit, and the playback cache share one page
- Email Diagnostics sends a log straight to support. Book titles and server addresses are removed first
- Resume on Home starts playing right after launch, and covers that fail to load while the server is busy try again instead of staying gray

## 1.0 (Apple TV)

Released September 17, 2026. The first Apple TV release, on the same App Store listing as the iPhone and iPad app. It is free, with everything included.

- Home, Library, Now Playing, and Settings, built for the Siri Remote
- Connects to the same BookOrbit, Audiobookshelf, and Grimmory servers as the iPhone and iPad app. With "Sync Servers and Up Next" turned on, servers you already set up there appear on the TV without typing them in again
- Your place in a book lives on your server, so the TV picks up where your phone left off. Up Next, Continue Listening choices, playback speed, and listening history sync between your Apple devices too
- Put Morrow in the top row of the Home Screen and the Top Shelf shows Continue Listening, with progress on each book

## 1.7 (iPhone and iPad)

Released September 15, 2026.

### Works with BookOrbit 2.10

- BookOrbit 2.10 changed how servers handle listening progress, streaming, and bookmarks. On Morrow 1.6, a BookOrbit server that has updated stops saving your place, shows an empty Continue Listening, and cannot stream books you have not downloaded. 1.7 uses the new BookOrbit connection, and servers still on an earlier BookOrbit keep working as before
- Continue Listening now shows the same books as BookOrbit's own web app. Marking a book Read or Abandoned there takes it off Continue Listening in Morrow too
- Bookmarks can now be renamed on BookOrbit servers

### Your place is safer

- Briefly opening a book you started earlier no longer moves its saved position back or pushes it to the front of Continue Listening
- Picking a book back up after a long break no longer loses the few seconds Morrow replays so you can catch the thread
- Streaming a long book no longer stops for a moment every fifteen minutes
- A download that is still running when the app updates now finishes and is kept

### Adding a server

- Test Connection checks your details before anything is saved
- Adding a server you already have is caught instead of creating a second copy
- Cloudflare Access headers pasted with their labels are cleaned up, and they now come back with the server when you restore from iCloud
- Clearer messages when an address cannot be found, a password, API key, or magic link is rejected, or a request is blocked before it reaches your server

### Elsewhere

- Choose any accent color, not just the preset ones
- Export Diagnostics, in About, creates a log you can send to support. Book titles and server addresses are removed first
- Bookmarks added on another device appear when you come back to the app
- Your default playback speed is part of the iCloud backup, and tapping a download in Settings takes you straight to Playing
- In CarPlay, the Offline tab updates as downloads finish, and a Home row opens the whole shelf
- Built for iOS 27. Home Screen widgets keep full-color cover art in the tinted and clear styles

## Android build 22

In Google Play testing from September 29, 2026.

### Deutsch

- Morrow for Android is now in German as well as English. It follows the phone's language, or set Morrow alone to German in Android Settings, Apps, Morrow, Language
- Book titles, names, and chapters are shown as your server sends them

### Works with BookOrbit 3.0

- BookOrbit 3.0 changed how the server answers for Home's shelves. On Android build 21, a BookOrbit server that has updated shows an empty Continue Listening, Recently Added, and Discover. Build 22 reads the new answer, and servers on an earlier BookOrbit keep working as before
- When one shelf cannot be loaded, Home keeps what it was showing instead of going blank

### Audiobooks on this device

- Play audiobook files you already have, with no server. Add On This Device in Settings, then import or link files or a whole folder from your phone, an SD card, or a storage app such as Google Drive, Dropbox, or Box
- Import copies the files into Morrow. Link leaves them where they are and takes no extra room, but a linked audiobook stops playing if the original is moved, renamed, or deleted
- Send an audio file to Morrow from another app with Share or Open with
- Files that share an album tag become one audiobook, played in order. Chapters, cover art, author, narrator, and series come from the files themselves
- Supports MP3, M4B, M4A, AAC, FLAC, WAV, Ogg, and Opus
- These audiobooks stay on your device. They are never synced, and they are free to use whether or not you have Morrow Unlock

### Your place is safer

- Listening done offline no longer overwrites newer progress from another device when your phone reconnects
- Switching servers in the middle of a book always saves your place to the server the book came from
- Marking an Audiobookshelf book Finished, or hiding it from Continue Listening, can no longer reset its position
- If the next book in Up Next cannot be loaded when a book ends, it stays in Up Next
- Briefly opening a book you started earlier no longer moves its saved position back or pushes it to the front of Continue Listening
- Each server remembers the book you were listening to, and brings it back when you switch to that server

### Downloads

- A download that is interrupted carries on from where it stopped instead of starting over

### Elsewhere

- Choose any accent color, not just the preset ones
- Export Diagnostics and Email Diagnostics, in About, create a log you can send to support. Book titles, server addresses, and account names are removed first
- Library filters show how many books each one holds, and books with no status count as Unread
- The Library remembers the sort you chose
- Bookmarks added on another device appear when you come back to the app
- A server with no saved password asks for it instead of failing to connect
- The server screen notes when an address uses http rather than https

## Android build 21

In Google Play testing from September 15, 2026.

### Works with BookOrbit 2.10

- BookOrbit 2.10 changed how servers handle listening progress, streaming, and bookmarks. On Android build 20, a BookOrbit server that has updated stops saving your place, shows an empty Continue Listening, and cannot stream books you have not downloaded. Build 21 uses the new BookOrbit connection, and servers still on an earlier BookOrbit keep working as before
- Continue Listening now shows the same books as BookOrbit's own web app. Marking a book Read or Abandoned there takes it off Continue Listening in Morrow too, on any BookOrbit version
- Bookmarks can now be renamed on BookOrbit servers
- A save that fails is now written to the playback log with the reason, so a server problem can no longer go unnoticed

## 1.6 (iPhone and iPad)

Released September 11, 2026. The first public release since 1.5.

### Playback no longer gets stuck

- Playback that stopped part way through a book with the timer frozen now starts again on its own, usually within about fifteen seconds. Previously it stayed stuck until you force quit the app. If it genuinely cannot recover, Morrow now says so instead of sitting silent
- Your place is protected through that recovery. A book picking itself back up can no longer write the start of the file over the position you were actually at, which on a long book meant losing hours

### Listening offline

- Downloaded books now play with no server connection at all, keeping their cover art, chapter list, and bookmarks. Previously some of that was only available while the server was reachable
- Bookmarks you add, rename, or delete offline are sent to the server once you reconnect, and no longer arrive duplicated

### Getting back to where you were

- Reinstalling from an iCloud backup returns you to the server you were actually using, rather than the first one in your list
- The protection that carries your position across a server-side re-import is now part of the iCloud backup, so it survives a reinstall or a new device
- A book joins Continue Listening after thirty seconds of listening instead of a full minute

### Large libraries

- Home shelves fill in as your library loads instead of waiting for the whole thing
- Search no longer flashes "No Results" while you are still typing
- The Library tab loads more books as you scroll, and the Series tab no longer comes up nearly empty

### Elsewhere

- Ask Siri to resume your audiobook, or put a resume control in Control Center or on the Action Button
- Up Next is a Home shelf you can reorder or hide, and a book only leaves the queue once it has really started playing
- CarPlay gains a bookmark button and a working playback speed control. The Offline tab lists every download and switches servers when you tap one, and the chapter list opens on the chapter you are actually in
- Cover art no longer shows the wrong book, and loads faster on a cold start
- When a server or a file is unavailable, Morrow explains what happened in plain language instead of showing raw error text
- Everything Morrow syncs between your devices is encrypted end to end

## Current builds

- BookOrbit, Audiobookshelf, and Grimmory servers on iPhone, iPad, and Android, with automatic re-authentication (Audiobookshelf supports API-key sign-in; BookOrbit supports magic-link sign-in for password-less "Shared account" servers; Grimmory uses username and password, and compatible legacy Booklore servers connect as the Grimmory type). The free version connects one server; Morrow Unlock connects several and switches between them
- A BookOrbit server set to single sign-on only (new in BookOrbit 2.9) now says so up front, on Apple and Android, instead of failing the password sign-in with a misleading "no access" error or asking you to re-enter a password that can never work. Signing in with SSO from Morrow is not supported yet; ask your server admin about a password account in the meantime
- Android counts a book as started after thirty seconds of listening instead of a full minute, matching iPhone and iPad, so a short first sitting shows up on Continue Listening everywhere
- Android's server editor has a Test Connection button that tries the address, credentials and any custom headers without saving anything, and shows the result right there
- Android cleans up pasted header values, so a stray label or surrounding whitespace no longer breaks Cloudflare Access; pasting both Cloudflare credentials as one block fills both fields, and a value that does not look like the ID or secret it expects gets a warning
- Android refuses to add a server that is already configured and names the existing entry, so downloads, listening history and Continue Listening choices do not silently start over under a second copy
- When Cloudflare Access blocks a sign-in before it reaches the server, Android says so and points at the Advanced headers instead of blaming the account. A plain 403 no longer claims the server refused the account when that is not actually known
- Library browsing with search, sorting, series, and collections; book details page with synopsis, community ratings, metadata, chapters, track information, and your current listening position
- Home tab: your in-progress books on the currently selected server, with swipe-to-remove, plus a manual "Up Next" queue you can add books to and reorder. Finishing a book automatically starts the next one queued; Morrow Unlock adds an optional setting to automatically keep the next queued book downloaded before you get to it
- A Home Screen widget on Apple and Android shows the book you're currently listening to (cover, title, author, and progress) with working play/pause and skip buttons. On Apple, tapping the book plays or pauses it without opening Morrow (or opens Now Playing, chosen in Edit Widget); it comes in small, medium, and large sizes, plus extra large on iPad, alongside a monthly listening-stats widget and a Control Center / Action Button control that resumes your last book
- Read/finished status shown and editable per book, matching what each server actually supports: all 8 of BookOrbit's statuses (Unread, Want to Read, Reading, On Hold, Re-reading, Read, Skimmed, Abandoned), or Audiobookshelf's 3 (Not Started, In Progress, Finished). Each status has its own color, shown right in the picker
- Your place is kept even when a book is re-imported on the server (for example, when automation upgrades it to a better-quality file): Morrow recognizes the same book and carries your position forward, asking first if it isn't certain
- Full playback suite: background and lock-screen playback, chapters, continuously adjustable playback speed from 0.50x to 2.50x in 0.05x steps, sleep timer (including end-of-chapter), and skip controls you can set to whatever amount you prefer. Playback speed has a default plus per-book overrides, and the scrubber can switch between the whole book and the current chapter when chapter metadata is available. The on-screen scrubber spans the whole book by default, with an option to show time remaining and/or your progress as a percentage
- Offline downloads that keep going in the background (on Apple, a single-file download can even survive app termination), cancel one in progress with a swipe, plus an automatic playback cache with user-set size limit and cellular protection (nothing downloads over cellular unless enabled). A book that finishes downloading while already playing switches to its local copy, so it keeps playing in airplane mode. Progress made while listening offline is queued and pushed to your server the instant you're back online, so switching devices afterward picks up from where you actually left off
- iCloud backup of the server list via iCloud Keychain, restorable on other devices
- Sync between your Apple devices, including Apple TV: your Up Next list, the books you have swiped off Continue Listening, your recently played list, per-book playback speed, Home shelf arrangement, and listening history all follow you, so a change made on one device shows up on the others while they are open. Uses your own private iCloud database, everything end-to-end encrypted so only your devices can read it, and is covered by the same "Sync Servers and Up Next" setting as the server backup. Your place in a book is separate: that lives on your own server, so it reaches Android and your server's web player too
- Your place in a book is restored instantly from the device instead of waiting on a server request, so a downloaded book opens straight to where you were even on a bad connection. Positions that go missing on one device now repair themselves from the other rather than staying lost
- Continue Listening, Up Next, playback speed, and your position in the book you are listening to all keep up while an app sits open, instead of only refreshing when you reopen it. Stop on one device and pick up on another and it follows within about half a minute
- Removing a book from Continue Listening now clears that record once you listen to the book again, rather than leaving it stored indefinitely
- CarPlay shows one set of skip buttons instead of two, and they follow the skip amounts you chose rather than a fixed 15 and 30 seconds
- CarPlay no longer briefly shows another server's books when you start the car
- Driving away from home no longer leaves Morrow waiting. If you have a home address set for a server and it drops out of range mid-session, Morrow now gives up on it after a few seconds and switches to that server's regular address, instead of waiting minutes. Previously this could make taps in CarPlay appear to do nothing for several minutes and then all take effect at once, pausing and switching books
- The Chapter and Book scrubber toggle keeps working on books loaded over a weak connection
- Ebook-only libraries and entries hidden (audiobook-focused)
- Light/dark appearance with matching app icon
- CarPlay: Home (with cover-art shelves matching whatever you've configured on your phone's Home tab), Collections, a full A-Z Library browse, Offline, and Now Playing with chapter/speed/skip controls. Switch servers from the car if you connect more than one
- Custom request headers per server, with a one-tap Cloudflare Access preset, for servers behind edge protection
- Password re-authentication prompt when a server rejects saved credentials (dismissable)
- Statistics describe your listening across your Apple devices (combined through your iCloud backup), with each server's own numbers shown separately
- Per-book listening-session history records when each session began, its start and end positions, and how long you actually listened. On Apple devices, listening history is included in the iCloud backup so it survives a reinstall or a new device
- Android keeps a crash-safe listening-position checkpoint on the device every five seconds and reconciles it with the server when reopening a book, preventing a force close or battery optimization from resetting your place
- Genre Spotlight can be limited to a custom allow-list of eligible genres, while retaining an All Genres default
- Android orders progress saves so a delayed older request cannot overwrite a newer listening position, and caches each server's library list for faster Android Auto startup on weak connections
- When a server does not provide chapters, Morrow can recover common chapter marks embedded in M4B/M4A audio files
- Six accent themes (Bronze, Ink, Forest, Plum, Rust, and Slate) provide coordinated light and dark appearances; all are available during beta testing
- Android clearly distinguishes automatic playback caching from Keep Offline downloads and can promote the same transfer without downloading the book twice
- Android uses consistent cover sizing across Home, Library, and Collections, with a larger phone grid and an alphabet index that no longer obscures the last book
- Playing presents Chapters, Tracks, and History directly beneath the current book details; genres now appear before the synopsis, and an extra empty band above the bottom tabs has been removed
- Android's light and dark launcher icons now preserve the complete M and its surrounding border instead of appearing zoomed or clipped by adaptive launcher masks
- Switching from one book directly to another no longer risks saving the wrong position if playback is interrupted mid-switch, protecting real listening progress
- Continue Listening keeps showing your in-progress books through a spotty connection instead of going blank on a failed refresh, on both the phone and CarPlay
- Chapter numbers on the lock screen and in CarPlay now stay in sync the instant you jump to a new chapter, including when that chapter is in a different audio file
- Removing a book from Continue Listening on one Apple device now carries over to your other Apple devices instead of staying local to the one you removed it on
- Android now supports removing books from Continue Listening too; Audiobookshelf stores the choice on the server so it is shared with Apple and the Audiobookshelf web app, while BookOrbit keeps it on the Android device because that server has no matching field
- Android protects listening progress throughout a book switch and will not fall back to an old local position when a live server progress request merely failed
- Android Home, Library, and Android Auto retain their last confirmed content through temporary refresh failures, and changing the active server immediately refreshes the connected Android Auto browse tree
- Android Auto's top-level browse works again. Since the September 4 Android build, opening Morrow on a head unit could fail to list Home, Library, and Offline at all; the Chapters shortcut was reading the player from the wrong thread and taking the whole list down with it
- Android links the documentation from the places people get stuck: the Home and Settings connection-failed states, Add Server (a setup guide for the selected server type, and troubleshooting after a failed save), and About, which now has separate Setup Guides and Troubleshooting rows
- Android's Recent Series and Newest Authors shelves now use full-library date-added history instead of echoing Recently Added; Library also adds Date Added ordering, reversible sort direction, downloaded-only filtering, and provider-native read-status filters
- Android records persistent playback-load and download-failure diagnostics so a device-only failure can be investigated after the fact

## Earlier

- Initial public documentation repository created.
- BookOrbit and Audiobookshelf support documented.
- Public bug, feature, and support request forms added.
