<p align="center">
  <img src="images/echo-icon.png" width="128" height="128" alt="Echo app icon">
</p>

<h1 align="center">Echo</h1>

<p align="center">
  <b>Everything you listen to. One beautiful player.</b><br>
  Your music, podcasts and audiobooks together in one window, each with a library of its own.
</p>

<p align="center">
  <b>New:</b> Sound Glow on HomePod, in the colours of the cover — for music, podcasts and audiobooks.
</p>

<p align="center">
  <a href="https://github.com/DisfiguredFanny/Updates/releases/latest/download/Echo_Universal_latest.zip"><b>Download for Mac</b></a>
  &nbsp;·&nbsp;
  <a href="https://echo.glad.run">Website</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/DisfiguredFanny/Updates/releases">Release Notes</a>
</p>

<p align="center">
  Free · macOS Sonoma 14.2 or later · Apple silicon and Intel
</p>

<p align="center">
  <img src="images/music-listen-now.jpg" alt="Listen Now in the Echo Music Library: the song playing, what you played before it, your playlists and Songs for You">
</p>

## Three Libraries. Each Made for What It Holds.

**Echo Music Library.** Every album laid out beautifully, playlists that keep themselves fresh, and suggestions that come from your own collection.

**Echo Podcast Library.** Find new shows, follow the ones you love, read along with every episode and skip the ads.

**Echo Audiobook Library.** Your books with covers the shape of books, series in order, chapters at hand and your place always kept.

**Music App Library.** Play the music you keep in the Music app, with your playlists and favourites.

<p align="center">
  <img src="images/podcasts-listen-now.jpg" alt="Listen Now in the Echo Podcast Library in Dark: the episode you're on, episodes in progress and new from your shows">
</p>

## Music

- **Listen Now** picks up where you left off, with Songs for You, On Repeat, Continue Listening and Albums for You, all from your own library.
- **Wade Recommendations** listens to your songs and finds the ones that sound like what you love, even ones you forgot you had.
- **Stations.** Start a station from any song, and the music keeps going with songs like it.
- **Play with Wade.** An album in order, with a well-matched song from another artist slipped in every few tracks.
- **Albums, Artists and Compilations** with a letter bar to jump anywhere, and smart playlists that fill themselves by your rules.
- **Gapless playback and Crossfade**, Sound Check, a 10-band equalizer and Crossfeed for headphones.
- **Lyrics** that follow along with the song.
- **Lossless and Hi-Res Lossless** in FLAC and Apple Lossless, along with AAC, MP3, Opus, Ogg Vorbis, WavPack, Monkey's Audio and more.
- **First Aid** finds missing covers, misspelled artists and other tag problems across your library, and fixes them in the files.

<p align="center">
  <img src="images/music-playlist.jpg" alt="The Loved playlist, the window in the colours of the playing song's cover, with the song it's playing from beside the list">
</p>

## Podcasts

- **Discovery.** Browse trending episodes and the top shows by topic, and subscribe with one click.
- **New episodes** arrive by themselves, and can wait for Wi-Fi instead of using your phone's hotspot.
- **Transcripts** made right on your Mac. Follow the words as they're said, search what was said in every episode, and click a line to play from there.
- **Skip Ads.** Ads and self-promotion are found in the transcript and skipped for you.
- **Chapters and Summaries** for episodes that don't have them, on macOS Tahoe 26 with Apple Intelligence.
- **Smart Speed** shortens long pauses, and **Voice Isolation** lifts voices out of background music and noise.
- **Smart Resume** goes back to the start of the sentence, a little further the longer you've been away.

<p align="center">
  <img src="images/podcasts-show.jpg" alt="A podcast's page: the show beside its episodes, grouped by month, with the latest episode's summary">
</p>

## Audiobooks

- **Covers the shape of books**, every series in reading order, and every author with their books together.
- **Chapters** at hand, with the time left in the chapter and in the book.
- **Read Along.** Books are written out on your Mac, so you can follow the text, find a passage and click a line to hear it.
- **Narrations.** A book read by two narrators keeps each as its own, shown side by side.
- **Sleep Timer** that stops at the end of a sentence, never mid-word.
- **Bookmarks**, and speed, Smart Speed and Voice Isolation set apart from your podcasts.

<p align="center">
  <img src="images/audiobooks-listen-now.jpg" alt="Listen Now in the Echo Audiobook Library in Dark: the book you're reading, books in progress and your series">
</p>

<p align="center">
  <img src="images/audiobooks-library.jpg" alt="The audiobook library: every book with its cover, author and place in its series">
</p>

## Made for Mac

- **AirPlay 2 and Sound Glow.** On HomePod, Sound Glow lights up in the colours of the cover, for your music, podcasts and audiobooks alike.
- **Focus Mode** frosts everything else on your screen and lets the music take over.
- **Mini Player**, a full-screen **Visualizer**, and cover colours that fill the window.
- **Light and Dark** appearances, a sidebar or tabs, and a toolbar you arrange yourself.
- **Spotlight** finds your albums, shows, episodes and audiobooks, and even words spoken in transcripts.
- **Shortcuts** actions to play an album, a playlist or a show, rate a song, set the sleep timer and more.
- **Media keys**, Now Playing and VoiceOver work the way you expect.

Echo is built in Swift with AppKit, with SwiftUI where it helps, so even a library of 50,000 songs scrolls smoothly and opens in a moment.

## Opening Echo the First Time

macOS may say it can't verify Echo, or that Echo is damaged and should be moved to the Trash. Echo isn't damaged: it just isn't notarized by Apple. Move Echo to Applications, then run this once in Terminal:

```
xattr -dr com.apple.quarantine /Applications/Echo.app
```

If the disk image itself is called damaged and won't open, run this first, then open it again:

```
xattr -d com.apple.quarantine ~/Downloads/Echo-*.dmg
```

Echo checks for updates by itself, and installs them when you say so.
