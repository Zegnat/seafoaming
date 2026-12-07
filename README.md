# Seafoam Wiki

A fan wiki about the videos and characters of [Seafoam Kitten ASMR](https://www.youtube.com/@SeafoamKitten), online at <https://zegnat.github.io/seafoaming/>. [Zola](https://www.getzola.org/) builds the site from Markdown files.

## Requirements

- [mise](https://mise.jdx.dev/) installs Zola, [prek](https://prek.j178.dev/), [yt-dlp](https://github.com/yt-dlp/yt-dlp) and [Deno](https://deno.com/) from `mise.toml`. Run `mise install` once.
- The scripts in `scripts/` are TypeScript, and Deno runs them.
- On Alpine Linux, the Deno release of mise does not run, because it needs glibc. Install Deno with `apk add deno`, and put `disable_tools = ["deno"]` under `[settings]` in `mise.local.toml`.

## Content

| Folder                | Contents                               | Source               |
| --------------------- | -------------------------------------- | -------------------- |
| `content/videos/`     | One page for each video                | Generated            |
| `content/shorts/`     | One page for each short                | Generated            |
| `content/streams/`    | One page for each live stream recording | Generated            |
| `content/playlists/`  | One page for each playlist             | Generated            |
| `content/characters/` | One page for each character            | Written by hand      |
| `community/videos/`   | Notes, audio links and transcripts     | Written by hand      |
| `static/thumbs/`      | Video thumbnails as WebP               | Generated            |

Do not edit the generated pages, because the next update overwrites them. Put all knowledge about characters on the character pages. Put information about a single video, such as links to audio platforms, notes or a written transcript, in `community/videos/`. The file `community/README.md` explains the format.

To link a character to a video, add the video ID to the `videos` list in the front matter of the character page. The video page then shows the character, and the character page shows the video.

A character from another work, such as a game or a cartoon, names that work under `[taxonomies]` in the front matter: `origins = ["League of Legends"]`. The characters page then lists the character under "Characters from other works", and the wiki generates a page for each work. A character without `origins` is an original character of Seafoam.

## Update the YouTube data

1. Download the metadata, captions, playlists and the best available thumbnails into `.cache/`. The videos are not downloaded. The script also checks again the videos that YouTube no longer lists, and saves why they are gone in `.cache/status/`.

   ```sh
   mise exec -- deno task fetch
   ```

2. Generate the pages from the downloaded data in `.cache/`. This step also makes the WebP thumbnails in `static/thumbs/` and a small blurred placeholder for each video.

   ```sh
   mise exec -- deno task generate
   ```

Some videos were removed from YouTube before the first download. [The ASMR Index](https://www.theasmrindex.com/) still has their titles, descriptions and thumbnails. To use them, save the channel pages of the index and their images as WARC files, then import them:

```sh
mise exec -- deno task import-asmrindex <pages.warc.gz> <images.warc.gz>
```

Some playlists also hold private or deleted videos, and YouTube gives no title for them. The ASMR Index may still know them. Its pages are behind a bot check, so the lookup needs a real browser: start Firefox with `--remote-debugging-port=9223`, or save the pages from your own browser into a folder, then run one of these commands:

```sh
mise exec -- deno task lookup-asmrindex ws://127.0.0.1:9223/session
mise exec -- deno task lookup-asmrindex <folder with saved pages>
```

The import writes the data to `.cache/asmrindex/`. The fetch script then also tries to download the videos that the index knows, and the generator makes pages from the index data for the videos that YouTube no longer has. These pages show that their data comes from the index.

The fetch script only downloads videos that are not in `.cache/` yet. To download all videos again, for example for new view counts, run `deno task fetch --refresh`. The fetch script waits between requests, so a refresh of the full channel needs some hours. If YouTube reports a rate limit, wait one hour and run the fetch script again.

Some videos are age-restricted, and YouTube shows them only to a logged-in account. The fetch script gives other arguments to yt-dlp, so you can use the cookies of your browser:

```sh
mise exec -- deno task fetch --cookies-from-browser firefox
```

## Build the site

To preview the site while you edit it, run the command below. The preview keeps its files in `.cache/serve/`. Do not use `public/` for it, because `deno task build` writes the production files there, and the preview would then sometimes show those.

```sh
mise exec -- deno task serve
```

To build the site for publication, run the command below. Zola builds the site into `public/`, compiles the stylesheet from `sass/` and minifies the HTML. Then `scripts/build.ts` combines all stylesheets into one minified `style.css` and all scripts into one minified `site.js`, with the license notices of the vendored code. The preview loads the separate files, so they stay easy to debug.

```sh
mise exec -- deno task build
```

## Publish the site

On every push to `main`, the workflow in `.github/workflows/pages.yml` runs `deno task build` and publishes `public/` to GitHub Pages. You can also start it by hand on the Actions page of the repository.

The actions in the workflow are pinned to full commits. The prek hooks check that with zizmor and pinact. To update the actions to their newest releases that are at least two weeks old, and to run all checks of zizmor, run:

```sh
GITHUB_TOKEN=$(gh auth token) mise exec -- pinact run --update --min-age 14
GH_TOKEN=$(gh auth token) uvx zizmor --persona=auditor .github/workflows/
```

## Check the files

The prek hooks format and lint the Markdown and the TypeScript.

```sh
mise exec -- prek install
mise exec -- prek run --all-files
mise exec -- deno task test
```

## Licenses

The repository follows the [REUSE specification](https://reuse.software/). `REUSE.toml` gives the license of each file, and `LICENSES/` holds the license texts.

- The code is available under 0BSD.
- The original content is available under CC BY 4.0.
- The material from YouTube belongs to Seafoam Kitten ASMR. The licenses of this repository do not apply to it.
