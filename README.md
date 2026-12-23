# qobuz-dl-go

A Go port of [qobuz-dl](https://github.com/Sei969/qobuz-dl), the Qobuz downloader by Sei969, which builds on [vitiko98/qobuz-dl](https://github.com/vitiko98/qobuz-dl). It ports version 2.7.4 file by file, so later upstream releases can be ported as diffs. [UPSTREAM.md](UPSTREAM.md) tracks what is ported and where the Go code differs on purpose.

The current release is [v0.1.6](https://github.com/tikhonp/qobuz-dl-go/releases/tag/v0.1.6). See [project status](docs/status.md). The first user is [Music Shelf](https://github.com/tikhonp/shelf).

What it does:

- Gets the app ID and secrets from the Qobuz web player, and signs in with a user auth token.
- Searches the catalog and reads albums, tracks, playlists, artists and labels.
- Downloads albums, tracks and playlists in FLAC or MP3 with quality fallback, writes the same folder names, file names and tags as qobuz-dl, and saves covers, booklets, tracklists and playlist m3u8 files.

## Library

```sh
go get github.com/tikhonp/qobuz-dl-go
```

```go
import (
	qobuzdl "github.com/tikhonp/qobuz-dl-go"
	"github.com/tikhonp/qobuz-dl-go/downloadsdb"
)

opts := qobuzdl.DefaultOptions() // QobuzDL's defaults; the zero Options is not
opts.Directory = "/music"
opts.Quality = 27
opts.HTTPClient = &http.Client{} // no Timeout: the library times each call itself
opts.Settings.UserAuthToken = token
opts.Logger = slog.Default()

db, err := downloadsdb.Open(ctx, "qobuz_dl.db") // optional; Python's table
if err != nil { ... }
defer db.Close()
opts.DownloadsDB = db

d, err := qobuzdl.New(opts)
if err != nil { ... }
if err := d.GetTokens(ctx); err != nil { ... } // app ID and secrets from the web player
if err := d.InitializeClient(ctx, "", "", d.AppID(), d.Secrets()); err != nil { ... }

res, err := d.HandleURL(ctx, "https://play.qobuz.com/album/0634904080853", nil)
for _, t := range res.Tracks() {
	if t.Outcome == qobuzdl.OutcomeFailed {
		fmt.Println("failed:", t.Title, t.Err)
		continue
	}
	fmt.Println(t.Path, t.BitDepth, t.SamplingRate)
}
```

`HandleURL` takes album, track, playlist, artist and label URLs; `HandleID` takes a kind and an ID; `DownloadFromID` downloads one album or track. Pass a `Progress` instead of nil to follow releases, tracks and bytes. `Client` has typed reads and searches of the catalog. The package prints nothing and never exits.

### Keeping existing tracks in v0.1.6

Set `opts.PreserveExistingFiles = true` before calling `qobuzdl.New(opts)`. The downloader returns `OutcomeSkipped` and the existing path for any regular file at the requested track path, even if the file is empty or has an unrecognized header. If Qobuz delivers a different format, the downloader also checks the path with the delivered extension before tagging.

`DownloadRequest.IgnoreDB` bypasses the history lookup. File protection works with or without a downloads database. New tracks still pass audio validation after transfer and after tagging. The output filesystem must support hard links so the downloader can add a finished track without replacing a file created during the download.

The option applies to track files only. The CLI and the default Go settings keep the v0.1.5 repair behavior.

### Changes in v0.1.5

This release requires Go 1.27.5 or later.

On mixed-resolution albums, the downloader checks the highest-resolution streamable track to name the folder and decide whether the album meets the requested quality. It still chooses a format for each track.

When resuming, the downloader checks the file header and duration before skipping a track. It removes empty or invalid audio files and tries to download them again. To recheck files for a release already in the downloads database, pass `DownloadRequest.IgnoreDB` or run `dl --no-db`.

Use `Options.AlbumTagFormat`, `DateTagFormat` and `GenreTagFormat` to format tags with track filename fields. Missing fields expand to empty text. An empty result keeps the original tag. The CLI accepts the same templates.

```sh
qobuz-dl dl --album-tag-format '{album_title_base}{version_tag}' --date-tag-format '{year}' --genre-tag-format '{primary_genre}' URL
```

FLAC files also get `ALBUMVERSION` when the album has a version. As in Python, MP3 has no mapping for that tag.

`search` marks albums and tracks already in the downloads database with `[DOWNLOADED]`, regardless of quality. Use `--db PATH` to read another database or `--no-db` to skip the lookup.

### Download failures

Read `TrackResult.Err` for each failed track. When every format attempt fails, `errors.Is(err, qobuzdl.ErrAllTiers)` returns true. The error wraps each format's causes in fallback order. A track can have more than one kind of failure, so run each check.

- `errors.Is(err, qobuzdl.ErrPreviewOnly)` reports a preview at an attempted format.
- `errors.Is(err, qobuzdl.ErrUserUncredentialed)` reports that Qobuz returned the `UserUncredentialed` restriction at an attempted format.
- Declare `var apiErr *qobuzdl.APIError` and call `errors.As(err, &apiErr)` to find the first API error. Read its `Endpoint`, `Status` and redacted `Body`.
- `errors.Is(err, qobuzdl.ErrTransfer)` reports a failed direct or segmented transfer. The error wraps the transfer's original cause.

On a live account with a confirmed expired subscription, `user/get` returned HTTP 200 with `subscription: null`. `track/getFileUrl` returned HTTP 200 with `sample: true` and `restrictions[].code: "UserUncredentialed"` for all 12 tracks on Tom Petty's *Full Moon Fever* at MP3. The first track returned the same restriction at all four formats. None of the 352 previously recorded `track/getFileUrl` responses had that restriction.

Shelf can report missing streaming access when it sees `ErrUserUncredentialed`. The reason for that status remains unknown. To verify expiry specifically, look for an explicit expiry field or code in a sanitized response or Qobuz API documentation. A preview, exhausted fallback, or HTTP 401 alone leaves the subscription status unknown.

For tests, `qobuzdltest` is a fake Qobuz with recorded answers, a CDN and switches that make it fail the ways Qobuz does:

```go
srv := qobuzdltest.New(t)
opts := qobuzdl.DefaultOptions()
srv.Configure(&opts)
```

[docs/design.md](docs/design.md) describes the API and the reasons behind it.

## CLI

```sh
go install github.com/tikhonp/qobuz-dl-go/cmd/qobuz-dl@latest
export QOBUZ_TOKEN=...   # the user auth token from the web player

qobuz-dl dl -q 27 https://play.qobuz.com/album/0634904080853
qobuz-dl dl -d ~/Music --no-db -ff "{artist}/{album} ({year})" URL...
qobuz-dl search albums miles davis kind of blue
qobuz-dl search -l 5 playlists jazz
```

`dl` takes qobuz-dl's `dl` flags for the ported settings, such as `-q`, `-d`, `-ff`, `-tf`, `--no-fallback`, `--albums-only`, `--no-m3u`, `-s`, `-e` and the `--no-<name>-tag` switches, with one dash or two; `qobuz-dl dl -h` lists them. Defaults are those of qobuz-dl's `QobuzDL` class, not of its `config.ini`. The downloads database is qobuz-dl's own, `~/.config/qobuz-dl/qobuz_dl.db`, so both skip what either downloaded; `--db` picks another file and `--no-db` none. Flags for features not ported, such as `--blacklist` or `--booklet-only`, are refused.

The token is read only from `QOBUZ_TOKEN` and never printed. Progress goes to stdout, one line per release, track and log line; `-v` adds debug logs on stderr. The exit status is 0 when every release is done or skipped, 1 otherwise, and 2 for a usage error.

Licence: GPL-3.0, like qobuz-dl.
