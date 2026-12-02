# Getting started with Morrow

Morrow plays audiobooks from a BookOrbit, Audiobookshelf, or Grimmory server you have access to, and on iPhone and iPad, from audiobook files on your device. It does not host or supply audiobook content.

## Before you begin

You will need:

- Morrow itself, from the [App Store](https://apps.apple.com/us/app/morrow-audiobook-player/id6789944325) for iPhone, iPad, and Apple TV, or [Google Play](https://play.google.com/store/apps/details?id=com.liftbridgelabs.morrow) for Android
- An iPhone or iPad running iOS 18 / iPadOS 18 or later, or an Android device running Android 8.0 or later

Then one of:

- A server: a working BookOrbit, Audiobookshelf, or Grimmory server (a compatible legacy Booklore server also works as the Grimmory type), the address you use from your device, and an account for it. Audiobookshelf also accepts an API key, BookOrbit a shared-account magic link, and Grimmory uses a username and password. No server yet? See [Don't have a server yet?](no-server.md)
- Audiobook files on your iPhone or iPad: Morrow can import or link them under On This Device, no server needed. See [Play your own M4B and MP3 audiobooks](on-this-device.md)

## The app at a glance

Morrow has five tabs:

- **Home**: choose which server you're using, see what you're currently listening to, a Continue Listening shelf of that server's in-progress books, an Up Next queue you control (add books, reorder, and the next one starts automatically when the current book finishes), and configurable shelves like Recently Added and Discover.
- **Library**: browse the selected server's books, authors, and narrators, with search, sorting, and an A–Z index for jumping around a large library.
- **Playing**: cover art and playback controls for the current book, followed by its full details: synopsis, ratings, chapters, file information, listening position, and read/finished status.
- **Collections**: the selected server's series and collections, plus Audiobookshelf playlists or BookOrbit scopes when the server has them.
- **Settings**: servers, playback and download policy, appearance, and, in the Apple app, optional iCloud backup.

There is no login screen: Morrow connects to your servers in the background and re-authenticates automatically.

## Add a server

1. Open Morrow and go to the **Settings** tab.
2. Choose **Add Server**.
3. Select **BookOrbit**, **Audiobookshelf**, or **Grimmory**.
4. Enter the server address exactly as you use it in a browser.
5. Enter your account credentials. Audiobookshelf also accepts an API key, and
   BookOrbit accepts a shared-account magic link. Grimmory uses a username and
   password.
6. Save. Select it on the **Home** tab and Morrow connects and loads your books.

The free version connects to one server; Morrow Unlock lets you add more and switch between them from the Home tab. Either way, each server is independent. Morrow doesn't merge or sync anything between them, so switching servers shows that server's own library, listening progress, and status exactly as it is on that server.

## Server addresses

Use the complete address, including `https://` when your server uses HTTPS. A reverse-proxy address is usually preferable for access outside your home network.

Examples:

```text
https://books.example.com
http://192.168.1.20:13378
```

Do not post private server addresses, access tokens, passwords, or screenshots containing credentials in public GitHub issues.

## Next steps

- [BookOrbit on iPhone, iPad, CarPlay and Apple TV](bookorbit-setup.md)
- [Audiobookshelf on iPhone, iPad, CarPlay and Apple TV](audiobookshelf-setup.md)
- [Grimmory on iPhone, iPad, CarPlay and Apple TV](grimmory-setup.md)
- [Frequently asked questions](faq.md)
- [Troubleshooting](troubleshooting.md)
