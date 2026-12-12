# LRC Lyrics

Time-synced lyrics for songs that don't have timings on [LRCLIB](https://lrclib.net) yet.
The timings are made by forced alignment against the audio, then kept here until
they're ready to upload to LRCLIB.

## Layout

```
lyrics/
  isrc/<ISRC>.lrc
  spotify/<spotify track id>.lrc
```

Use `isrc/` whenever you know the song's ISRC, the standard code for a recording
(e.g. `FR9W12242378`, uppercase with no hyphens). It's the same on every release, and
Spotify's Web API returns it as `external_ids.isrc`.

`spotify/` is the fallback, named by the part after `spotify:track:`. A recording can
have several track IDs, and Spotify's desktop app and Web API don't always report the
same one, so a file here can be missed.

Files are [LRC](https://en.wikipedia.org/wiki/LRC_(file_format)): one
`[mm:ss.xx] text` line per lyric line. Metadata tags such as `[ti:...]`, `[ar:...]`
`[id:...]` and `[isrc:...]` are allowed and ignored by readers that don't need them.

## Use

The lyrics app checks this repo before LRCLIB, by fetching these in order:

    https://raw.githubusercontent.com/belambert/lrc-lyrics/main/lyrics/isrc/<ISRC>.lrc
    https://raw.githubusercontent.com/belambert/lrc-lyrics/main/lyrics/spotify/<spotify track id>.lrc

To add a song, commit its `.lrc` file under `lyrics/isrc/` or `lyrics/spotify/`. GitHub's raw file cache can
take a few minutes to serve a new or changed file.

Lyrics are copyrighted. They're shared here for personal use.
