# goamt

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Media transcoder that creates English subtitles and uses Jev to confirm which subtitle cues are not part of the story before removing them.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/jamesl33/goamt) |
| Maintainer | [jamesl33](https://github.com/jamesl33). Independently curated. |
| Format | CLI (Go, ffmpeg) |
| Requirements | Go; ffmpeg, ffprobe and whisper-cli with a Whisper model; Gemini and TypeSafe API keys. Primarily built for Linux with AMD GPUs. |
| License | [Apache-2.0](https://github.com/jamesl33/goamt/blob/031fa7aef40d3bf91dd3d5452c14b04211bf6636/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [internal/jev/jev.go](https://github.com/jamesl33/goamt/blob/031fa7aef40d3bf91dd3d5452c14b04211bf6636/internal/jev/jev.go), [cmd/transcode.go](https://github.com/jamesl33/goamt/blob/031fa7aef40d3bf91dd3d5452c14b04211bf6636/cmd/transcode.go) at the pinned commit. |

## When to use

- You maintain a media library and want cleaned English subtitles alongside transcoded files.
- You want an example of a second model confirming a generative model's deletion suggestions.

## How it works

goamt transcodes a media library and merges embedded English subtitles with a local transcription. Gemini flags cues that may be credits, adverts or transcription errors. Jev then reviews each flagged cue with its surrounding cues, and the cue is dropped only when Jev is clearly confident that it is not story content; uncertain cues remain. Integration evidence: [internal/jev/jev.go](https://github.com/jamesl33/goamt/blob/031fa7aef40d3bf91dd3d5452c14b04211bf6636/internal/jev/jev.go), [cmd/transcode.go](https://github.com/jamesl33/goamt/blob/031fa7aef40d3bf91dd3d5452c14b04211bf6636/cmd/transcode.go) at the pinned commit.

## Get started

Build with the following commands, set GEMINI_API_KEY and TYPESAFE_API_KEY in your environment, and point the database at a test folder first:

```sh
go build -o goamt .
./goamt create --database goamt.db
./goamt update --database goamt.db --path .
./goamt transcode --database goamt.db --path .
```

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/jamesl33/goamt/blob/031fa7aef40d3bf91dd3d5452c14b04211bf6636/README.md)
- Jev integration: [internal/jev/jev.go](https://github.com/jamesl33/goamt/blob/031fa7aef40d3bf91dd3d5452c14b04211bf6636/internal/jev/jev.go)
- Jev integration: [cmd/transcode.go](https://github.com/jamesl33/goamt/blob/031fa7aef40d3bf91dd3d5452c14b04211bf6636/cmd/transcode.go)

## Limits and data handling

Subtitle text is sent to Google and TypeSafe, and both services may charge for usage. Transcoding drops original chapters, metadata and embedded subtitle tracks from the output files, so keep originals. The README describes macOS as being for development and testing only.

## Review and maintenance

Reviewed **2026-12-30** (Europe/Sofia) at [commit 031fa7aef40d](https://github.com/jamesl33/goamt/tree/031fa7aef40d3bf91dd3d5452c14b04211bf6636). Inspected the upstream README, LICENSE (Apache-2.0), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
