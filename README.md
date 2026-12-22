# Longplay for Hugo

A free Hugo theme for podcasts. The latest episode is a record in its sleeve, and the bands on the
record are the episode's chapters, each as wide as the chapter is long. The site makes the podcast
feed itself, and each episode's page has its full transcript as text.

The background is wine red, with pink and gold sections. Headings are set in Caprasimo and text in
Hanken Grotesk.

This is the Hugo version of the [Astro theme of the same name](https://pixelraider.com/themes/longplay/).
It has the same pages, stylesheets and script, and builds with Hugo alone: no Node, no npm.

The demo is **Ask the Ferryman**, a fictional interview show about jobs on the water. Replace it
with your own.

Made by [PixelRaider](https://pixelraider.com/themes/longplay/).

![The home page of Ask the Ferryman, with the latest episode as a record in its sleeve](images/screenshot.png)

## Features

- A podcast feed at `/podcast.xml` with the tags Apple Podcasts asks for, plus the open `podcast:`
  tags for transcripts, chapters and people
- A player with a seek bar, back 15 and forward 30 seconds, and links that start at a time, such as
  `/episodes/repainting-buoys/#t=0:55`
- Transcripts from WebVTT files, with speaker names. Click a line to hear it from there, and click it
  again to pause. A play button stays beside the transcript while you read
- Chapters listed as tracks. Four or more are split into Side A and Side B
- A home page with the latest episode, the six before it, part of the transcript, where to follow
  the show, and the hosts
- An episode page with the player, show notes, guests, the full transcript, and the previous and
  next episodes
- An episode list, 20 to a page, and a page for the hosts. Lists show the season once a show has two
- Title, description, canonical address, Open Graph and Twitter tags on every page, and linked
  structured data: WebSite, PodcastSeries, PodcastEpisode with its AudioObject, Person, WebPage and
  BreadcrumbList
- A sitemap, `robots.txt`, `llms.txt` and a 404 page
- Fonts served from your own site. Pages load nothing from other sites, apart from audio you host
  elsewhere
- One script, for the player, under 5 KB. Pages without a player have no script. The browser's own
  audio player shows until the script runs, and without JavaScript
- Photos resized to WebP and published without the place they were taken
- Works from 320 px wide, by keyboard, and with reduced motion, which keeps the record still

## Requirements

Hugo 0.147.6 or newer, extended edition. The extended edition is needed for WebP pictures before
Hugo 0.153. The theme is tested on Hugo 0.147.6 and 0.152.2.

## Install

The theme's repository is <https://github.com/inhmedia/hugo-theme-longplay>.

**As a theme folder:** make a site, then get the theme and the demo's files:

```sh
hugo new site my-show
cd my-show
git clone --depth 1 https://github.com/inhmedia/hugo-theme-longplay themes/longplay
cp -R themes/longplay/exampleSite/. .
hugo server
```

The site is then at `http://localhost:1313`. The `cp` line replaces `hugo.toml` and
`archetypes/default.md`, and adds the demo's episodes, pages, artwork, audio and transcripts, for you
to change. If your site is in Git itself, use `git submodule add` in place of `git clone --depth 1`,
so your host gets the theme too.

**As a Hugo module**, which needs Go: run `hugo mod init example.org/my-show` in your site's folder
and copy the contents of `exampleSite/` from the repository. In `hugo.toml`, delete the `theme` line
and add this at the end:

```toml
[[module.imports]]
  path = "github.com/inhmedia/hugo-theme-longplay"
```

**Only the demo:** clone the theme into a folder called `longplay`, the name the demo looks for.

```sh
git clone --depth 1 https://github.com/inhmedia/hugo-theme-longplay longplay
cd longplay
hugo server --source exampleSite --themesDir ../..
```

To start your own show:

1. Fill in `hugo.toml`.
2. Put your show artwork in `assets/`.
3. Delete the demo episodes in `content/episodes/`, along with `assets/covers/`, `static/audio/` and
   `static/transcripts/`.
4. Add your first episode.
5. Edit or delete the pages in `content/`.
6. Run `hugo` and read the warnings. Each one names the file and what to change.

## Settings

Everything about the show is in your site's `hugo.toml`. Start from `exampleSite/hugo.toml`, which
explains each setting. Hugo doesn't take these from a theme, so they have to be in your own file:

| Setting | Why it's needed |
| --- | --- |
| `enableRobotsTXT = true` | Writes `robots.txt` with the address of your sitemap |
| `disableKinds = ["taxonomy", "term"]` | The theme has no pages for tags and categories |
| `buildFuture = true` | Publishes an episode with a date still to come, as the Astro version does. See [Episodes](#episodes) |
| `[outputs]` | Writes the feed and `llms.txt`. The build warns without them |
| `[pagination]` | Episodes on each page of `/episodes/`, and pages at `/episodes/2/` and so on |
| `[[cascade]]` | Keeps your original photos off the site. See [Photos](#photos) |
| `[markup.goldmark.extensions]` with `linkifyProtocol = "http"` | A link written as `www.example.com` in show notes goes to `http://`, as in the Astro version |
| `[build]` with `noJSConfigInAssets = true` | Keeps Hugo from writing a settings file for code editors into `assets/` |

These are at the top of the file:

| Setting | What it's for |
| --- | --- |
| `baseURL` | The site's address, such as `https://example.com/`. The feed, canonical addresses and the sitemap use it |
| `title` | The show's name on the site and in podcast apps |

The rest go under `[params]`:

| Setting | What it's for |
| --- | --- |
| `tagline` | The line under the name on the home page |
| `homeTitle` | Optional. The home page's title tag. The show's name is used without it |
| `description` | The feed, and the meta description for pages that have none of their own |
| `locale` | The show's language, such as `en-US`. See [Languages](#languages) |
| `dayFirst` | `true` writes "17 December" in place of "December 17". It is for English. Remove it for other languages, which then get their usual order |
| `podcast` | What podcast apps need. See below |
| `hosts` | Name, a one-line `bio`, and optionally `more` for the About page and a `url` |
| `follow` | Links to your show in each app. Without them, the section isn't shown |
| `nav`, `footer` | Header and footer links |
| `transcripts` | The text beside the transcript on the home page |
| `playerNote` | Optional. A line under every player. The demo uses it to say that its audio has no speech |
| `defaultImage` | The picture for shared links and its alt text: a file in `static/`, 1200 by 630, or a picture in `assets/`, which is cut to that size, or to that shape if it's smaller. A photo goes in `assets/` |
| `credit` | The "Theme: Longplay by PixelRaider" link in the footer |

The `[params.podcast]` settings:

| Setting | What it's for |
| --- | --- |
| `artwork` | A file in `assets/`: a square JPG or PNG, 1400 to 3000 pixels, with no transparency. The build warns when it is missing or the wrong size |
| `category` | `name` is one of [Apple's categories](https://podcasters.apple.com/support/1691-apple-podcasts-categories), with an optional `sub` |
| `explicit` | Whether the show has explicit content. An episode can set its own |
| `type` | `episodic` for newest first, or `serial` for a show that is played from the first episode |
| `owner` | The `name` of the owner, and an optional `email`. The email is printed in the feed and nowhere else. Some directories send a code to it to check that the show is yours |
| `guid` | The show's `podcast:guid`, if it already has one |
| `moved` | `true` after you move a show here. See [Moving a show from another host](#moving-a-show-from-another-host) |

Hugo's own menus work too: `[[menus.main]]` entries follow `nav` in the header, and
`[[menus.footer]]` entries follow `footer`. They have one level: an entry with a `parent` is left
out, with a warning.

A mistake that would put something wrong in the feed stops the build, and the message says where it
is. Any other mistake is a warning, and that part of the page is left out.

If the show is already published, a new `baseURL` changes the `guid` of every episode, and podcast
apps show them all again as new. Before the change, copy each episode's `<guid>` from `/podcast.xml`
into its `guid` field.

### Languages

`locale` sets the language of the pages and the feed. For another language than English, set Hugo's
language too, at the top of `hugo.toml`. The names of months come from there:

```toml
defaultContentLanguage = "de"
```

The theme's own words, such as "Earlier episodes", are in English. To change them, copy the files
they're in from `layouts/` to the same place in your site and edit the copies.

## Episodes

One file per episode in `content/episodes/`. The file name becomes the address:
`repainting-buoys.md` is at `/episodes/repainting-buoys/`. Use words in the name. A name that is
only a number would clash with the pages of the list, so the build stops with a message.

Renaming the file of a published episode, or moving it into a folder, changes its address and its
`guid`, so podcast apps show it again as a new episode. Before you rename it, copy its `<guid>` from `/podcast.xml` into its `guid`
field.

`hugo new content episodes/hauling-out.md` makes an episode with the fields to fill in. It has
`draft: true`, which keeps it off the site. Remove that line when the episode is ready.

```yaml
---
title: Repainting buoys                 # required
description: Every buoy in the bay…     # required; a sentence or two
date: 2026-12-17                        # required
duration: "58:20"                       # required; or "1:12:04"
audio: /audio/48.mp3                    # required; a file in static/, or a full address
audioBytes: 28000000                    # required when audio is a full address
audioType: audio/mpeg                   # optional; only when the file's ending doesn't say
guid: abc-123                           # optional; see "Moving a show from another host"
number: 48                              # optional
season: 2                               # optional; shown in lists once there are two seasons
type: full                              # optional; full, trailer or bonus
explicit: false                         # optional; the show's setting is used without it
guests:                                 # optional
  - name: Ansel Pryce
    role: buoy technician               # optional
    url: https://ansel.example/         # optional
cover: /covers/48.png                   # optional; square, in assets/ or beside the episode
coverAlt: A striped buoy in the swell   # optional
chapters:                               # optional
  - { at: "0:00", title: Introduction }
  - { at: "4:10", title: The two-year schedule }
transcript: /transcripts/48.vtt         # optional; a WebVTT file in static/
heading: A different H1                 # optional; when the H1 should differ from the title
noindex: false                          # optional; see below
weight: 1                               # optional; orders episodes of the same date
draft: false                            # optional; true keeps it off the site
---

Show notes, in Markdown.
```

- Put quotes around times. The build stops at `duration: 58`, which could be minutes or seconds.
- An episode without its title, description, date, duration or audio gets a page with a warning,
  and isn't in the lists or the feed.
- Apple wants episode numbers of 1 or more, so `number: 0` shows on the site and is left out of the
  feed.
- The show artwork is used for an episode without a cover. A cover of 1400 pixels or more also goes
  in the feed. Podcast apps show your show artwork for episodes with a smaller one.
- To link to a moment from the show notes, write `[the red paint](#t=0:55)`.
- **noindex** keeps the page out of search engines, the sitemap and `llms.txt`. The episode stays on
  the site and in the feed.
- Dates are shown in UTC. If you add a time to `date`, add the offset from UTC too, as in
  `2026-12-17T08:00:00-05:00`. Without it, the time can depend on the computer that builds the site.
- Dates say the year when it isn't the year of the build.
- With `buildFuture = true`, an episode with a date still to come is published with the next build.
  Use `draft: true` to hold it back. Without the setting, Hugo leaves it out until a build on or
  after its date.
- An episode can be a folder with an `index.md`, and its cover beside it: `cover: cover.jpg`.
  Episodes can also be in folders of their own, such as `content/episodes/season-2/`. A folder with
  an `_index.md` lists its own episodes.
- Text in `content/episodes/_index.md` is printed above the list, on its first page. Its `title`,
  `heading` and `description` replace the theme's.

The build stops with a message naming the file when an episode has an audio or transcript file that
isn't there, a duration that isn't a time, a chapter that starts after the end, or the same `guid`
as another episode. Two episodes with the same audio file are a warning, because a rerun can share
it.

### Transcripts

A transcript is a WebVTT file (`.vtt`), which many transcription tools export. Put it in
`static/transcripts/` and name it in `transcript`. The feed links to the same file, for apps that
show transcripts. An `.srt` file stops the build. If your tool exports nothing else, `ffmpeg`
converts it:

```sh
ffmpeg -i 48.srt 48.vtt
```

Speaker names are read from:

- voice tags, such as `<v Odile Marsh>`
- labels in brackets, such as `[Speaker 1]:`
- a name and a colon at the start of a line, such as `Odile Marsh:`. These count when two lines have
  the name of a host, a guest or `Speaker 1`, or when the first line has one of them, so a show with
  one voice needs the name only once. With other names, the first line needs a name, and at least two
  names have to come back. Anyone else is named if their name comes back or follows a `>>`

A file with no names, such as YouTube's automatic captions, is shown as paragraphs without them. In a
file with names, a `>>` that has no name after it is shown as "Another speaker". What someone says in
a row becomes one paragraph, and each chapter starts a new one. The full rules are at the top of
`layouts/_partials/transcript/cues.html`. A two-hour transcript adds about a quarter of a second to
the build. YouTube's automatic captions time every word and repeat each line, so two hours of them
add about 0.8 s.

## Pages

Each Markdown file in `content/` is a page: `contact.md` is at `/contact/`. Link to it from `nav` or
`footer` in the settings.

```yaml
---
title: Hosts                            # the title tag, and the heading
heading: About the show                 # optional; a different heading on the page
description: Who makes the show…        # optional; the first paragraph without it
about: true                             # optional; tells search engines it's the about page
hosts: true                             # optional; adds where to follow the show and the hosts
noindex: true                           # optional; keeps it out of search engines and the sitemap
draft: true                             # optional; keeps it off the site
---
```

- `hugo new content guests.md` makes a page with a title. That comes from the demo's
  `archetypes/default.md`. Hugo's own version of that file adds `draft = true`. If your site has that
  one, take the line out of each new page. The build warns when a link in `nav` or `footer` goes to a
  page that isn't there, and when `content/_index.md` or `content/episodes/_index.md` is a draft.
- A page can't be called `episodes.md`, `404.md` or `index.md`, which are the theme's own addresses.
  The build stops and names it.
- Link to another page by its file: `[contact](contact.md)`. The build warns if it isn't there.
- A folder with an `_index.md` in it is a page too, and lists the pages in the folder.
- Text in `content/_index.md` is printed on the home page, before where to follow the show. Its
  `description` replaces the one in the settings on that page.
- Hugo leaves HTML tags out of Markdown. To use them, set `unsafe = true` under
  `[markup.goldmark.renderer]` in `hugo.toml`.

## Photos

Put a photo beside its page or in `assets/`. For a page with photos, a folder is easiest:
`content/party/index.md` with `room.jpg` next to it.

```md
![The back room](room.jpg)

{{< figure src="room.jpg" alt="The back room" caption="The back room in 1961" >}}

![The kitchen](/kitchen.jpg)
```

The last one is `assets/kitchen.jpg`. Photos are resized to WebP and never enlarged. A link to a
photo opens a larger copy.

In `figure`, `link` makes the picture a link, `title` goes above the caption, `attr` is a credit
after it, `attrlink` makes the credit a link, and `class` is for your own styles.

Hugo can't resize HEIC or AVIF photos, and can't read a damaged one. The build warns, names the
photo and the page, and leaves the picture out. Save it as a JPG or PNG.

### Where a photo was taken

Phones write the place and the camera into every photo. The theme publishes resized copies, which
don't have them. The photo itself, beside a page or in `assets/`, stays off the site. The theme goes
by the file's own ending, so a new name in the front matter changes nothing.

For photos beside a page, keeping them off the site takes the `[[cascade]]` block from
`exampleSite/hugo.toml`. A page with `build` in its front matter needs `publishResources: false`
there too, because its settings replace the block, and so does an `_index.md` with a `cascade` of
its own. The build stops if a photo would be published without them. Hugo has written files to
`public/` by then, or to the folder set with `publishDir` or `--destination`, so delete that folder
before you build again.

Hugo publishes everything in `static/` as it is, and in the other folders your settings give it for
static files: `staticDir`, `staticDir0` to `staticDir10`, the same settings for a language, and a
mount with a `target` in `static`. Hugo also publishes the static files of each theme and module the
site uses, including one given with `--theme` or `HUGO_THEME` and one that a theme or module
imports. For each, that is its `static/` folder, or, if it has mounts, only the folders it mounts
with a `target` in `static`. Those mounts come from the settings that import the module, such as
`[[module.imports.mounts]]` in yours, or else from the module's own settings. The theme reads all of
these settings files, the site's and each module's, in TOML, YAML or JSON (`hugo.toml`,
`config.yaml` and the like), with the files in `config/_default/` and in the folder for the
environment, such as `config/production/`. For the site it also reads `HUGO_STATICDIR`. It checks a
module in `_vendor/`, where `hugo mod vendor` puts one, and one that `module.replacements` puts in a
folder of the site. It follows links to folders inside all of these. A folder of your own outside
the site's folder, such as `../photos` in `staticDir` or a mount, stops the build whatever is in it,
because the theme can't read it: move it into the site's folder. The build stops for a picture in
any of these folders that has the place it was taken or the camera's make, model or serial number in
it, and says where in `assets/` to move it. It also stops for metadata it can't read: PNG raw
profiles, and XMP that is compressed, as libvips writes it in a PNG. A copyright, the creator's name
and the software may stay. A smaller copy made with macOS's `sips` keeps the place, and so does a
TIFF made with it. A camera's raw file, such as `.NEF`, `.CR3`, `.ARW`, `.DNG` or `.HIF`, always
stops the build. Hugo can't make copies of raw files or HEIC, so save the photo as a JPEG in
`assets/` instead. Each stop names the file and says which of these it found.

Every folder inside the folders of static files is checked, hidden ones too. A picture is known by
its first bytes as well as by its name, so the build also stops for exiftool's `_original` copies, a
camera's `.THM` thumbnails and a photo without an ending, and for an XMP sidecar (`.xmp`) with the
place or the camera in it: delete the sidecar, or save it again without that data. Sound, video,
text, fonts, PDFs and archives aren't read: the check goes by their ending. Any other file is read
whole to see what it is.

An SVG drawing is published as it is, so the same rule holds for its metadata and for each photo
kept inside it, up to 16. The build stops for such an SVG in those folders, for one a page shows or
links to, beside the page or in `assets/`, and for one beside a page whose files Hugo publishes. A
compressed SVG (`.svgz`, or an `.svg` whose bytes are compressed) stops the build in all of these
places, because the theme can't read what is in it. Save it as a plain `.svg` file instead.

The check looks only at the parts of a file that can hold metadata: in a JPEG, what comes before the
image data, for each picture in the file, such as a phone's gain map; in a PNG, every chunk but the
image data; in a TIFF, the fields its header points to. Other data after the end of a JPEG's image
isn't read.

The build also stops when the theme's templates for Markdown pictures or links aren't the ones in
use: when `useEmbedded = "always"` in `hugo.toml` puts Hugo's own in their place, or when the site
has its own `render-image` or `render-link` file in a `_markup` folder in `layouts/`, for every
page, for one folder such as `layouts/episodes/_markup/`, or for the feed (`render-link.podcast.xml`).
Those publish the photos as they are. To change one, start from the theme's.

Hugo publishes a photo when a template asks for its address. So when a copy of the theme's
`picture.html` or `page-link.html` in your `layouts/_partials/` prints the address of an original
photo, beside a page or in `assets/`, the build stops and names the partial. It stops too when a
page's content has that address, such as when a shortcode of your own prints it: have the shortcode
print a copy made with `.Resize` or `.Process`. The checks run from the theme's `baseof.html`, and
also from the feed, `llms.txt`, `robots.txt` and the sitemap, so a `baseof.html` of your own doesn't
turn them off.

Hugo doesn't empty `public/` before a build, so a photo an earlier build put there goes out with the
next one. The build stops for a picture there with the place or the camera in it, unless it is a
copy of a file in a folder of static files, which is checked where it is. Delete `public/`, or the
folder set with `publishDir`, before you build again.

Documents, sound and video beside a page or in `assets/` are published as they are when a page uses
them or links to them, and so are SVG drawings there without the place or the camera in them.

The build doesn't check:

- The `.json` files Google Takeout puts beside each photo, which can have the place in them. Leave
  them out of the site.
- A PDF made from photos, an archive such as a `.zip`, and sound or video from a phone, which can
  all have the place in them.
- A template of your own, such as a `page.html` in `layouts/`, that publishes an original photo, and
  a shortcode of your own that publishes one without printing its address, such as with `.Publish`.
  The next build stops for the photo once it is in `public/`. A host that builds from a fresh copy
  of the site each time has no `public/` from before, so there the build never stops for it.
- The static files of a theme or module outside the site's folder, such as one in a folder there
  that `themesDir` or `module.replacements` points to, or one Hugo downloads into its module cache.
  A template can't list the files in such a folder. The same goes for a folder outside the site's
  folder that a theme or module mounts, and for the themes and modules in a folder given with
  `--themesDir`, which the theme can't see. Hugo publishes all of these as they are. When a folder
  that such a theme or module mounts in its own settings holds a picture with the place or the
  camera in it, the first build can pass with the picture in `public/`. The second build stops, and
  the stop names that theme or module as one place the picture can be from. To have a downloaded
  module checked, run `hugo mod vendor`, which copies it into `_vendor/`.
- The folder given with `--destination`, which the theme can't see: after a stop, delete it
  yourself before you build again.
- A photo you add while `hugo server` or `hugo --watch` runs. Hugo copies it to the site at once,
  and the build stops when Hugo next builds the pages, such as after you save a page.
- A page whose file is outside the site's folder, such as one from a module, if it has both
  `list: never` and `render: never`. Give it `publishResources: false` under `build` yourself.

## Where to keep the audio

**In the site.** Put files in `static/audio/` and use the path, such as `/audio/48.mp3`. The build
measures the size for you. This suits short episodes and small shows. Cloudflare Pages refuses any
file over 25 MiB, which is about 54 minutes at 64 kbps, 36 minutes at 96 kbps or 27 minutes at
128 kbps. The files are also in your Git repository, and it gets larger with each episode.

**Somewhere else.** Upload the file to object storage such as Cloudflare R2 or Amazon S3, or to a
podcast host, and use its full address:

```yaml
audio: https://audio.example.com/48.mp3
audioBytes: 55968441
```

`audioBytes` is the size of the file in bytes. Podcast apps need it, so the build stops without it.
Finder's Get Info window and the Properties window in Windows both show it, and so does this command:

```sh
curl -sIL https://audio.example.com/48.mp3 | grep -i content-length
```

"Download MP3" opens a file from another server in a new tab, because browsers save files straight
away only from the same site. To have it saved, set the header `Content-Disposition: attachment` on
the file. It still plays on the page.

Apple requires a server that answers byte-range requests, so that people can skip ahead. To check
yours, run this. The answer should be `206`:

```sh
curl -sL -o /dev/null -w '%{http_code}\n' -H 'Range: bytes=0-1' https://audio.example.com/48.mp3
```

## Submitting the show

Build and deploy the site, then give `https://your-site.example/podcast.xml` to Apple Podcasts
Connect, Spotify for Creators and any other directory. Each one gives you a page for your show. Add
those addresses to `follow` in `hugo.toml`.

## Moving a show from another host

Podcast apps know an episode by its `guid`. If it changes, people get the episode a second time.

1. Open your old feed and make one file here for each `<item>`:

   | In the old feed | Here |
   | --- | --- |
   | `<guid>` | `guid`, copied exactly |
   | `<title>` | `title` |
   | `<description>` or `<content:encoded>` | The show notes, below the second `---`. Write a sentence or two of it in `description` |
   | `<enclosure url="…">` | `audio`, or the path of the file if you move the audio too |
   | `<enclosure length="…">` | `audioBytes`, unless the file is in `static/` |
   | `<itunes:duration>` | `duration`, as a clock time |
   | `<pubDate>` | `date`, with its offset, such as `2026-12-17T08:00:00-05:00` |
   | `<itunes:season>` | `season` |
   | `<itunes:episode>` | `number` |
   | `<itunes:episodeType>` | `type` |
   | `<itunes:explicit>` | `explicit`, when it differs from the show's |
   | `<itunes:image>` | `cover`, for an episode with its own picture |

2. If the old feed has a `<podcast:guid>`, copy it to `guid` under `[params.podcast]`.
3. Set `moved = true` under `[params.podcast]`. It adds the `itunes:new-feed-url` tag, which tells
   Apple Podcasts that this address is the new one.
4. Deploy, then compare `/podcast.xml` with the old feed. It should have the same episodes with the
   same ids.
5. Ask the old host to redirect its feed to your new address with a 301. Most have a setting for it.
6. Keep the redirect and `moved` for at least four weeks, which is what
   [Apple asks for](https://podcasters.apple.com/support/837-change-the-rss-feed-url). If your audio
   is still on the old host, keep that account until you have moved the files.

## Colors and fonts

Every color, font, size and space is in `assets/css/tokens.css`. To change it, copy the file to the
same place in your own site and edit the copy. Colors are OKLCH:

```css
--color-wine: oklch(27% 0.085 14);
--color-gold: oklch(79% 0.145 74);
```

- The page is wine with pink text. The episode list and show notes are ink on pink, and the follow
  band is ink on gold. If you change one color of a pair, keep the pair at a contrast of 4.5:1 or
  more.
- The favicon and the picture for shared links have the demo's colors. Put your own `favicon.svg`
  and `og-default.png` in your site's `static/`, or a picture for shared links in `assets/`.
- For other fonts, put the `.woff2` files in your site's `static/fonts/`, copy
  `assets/css/fonts.css` to your site and change it, then change `--font-display` and `--font-body`.
  Copy `layouts/_partials/head.html` too and change the two lines that preload the fonts. If the
  show's name wraps or looks small on the home page after that, change `--text-mast`.
- The fonts have the Latin letters only. For languages such as Polish, Czech or Turkish, add their
  files the same way.

## Publishing

Set `baseURL` first. The build is a folder of plain files, so `public/` works on any host.

Build command `hugo`, output directory `public`. Cloudflare Pages, Netlify and Vercel each read a
`HUGO_VERSION` variable: set it to `0.152.2`, the newest version the theme is tested with. All three
serve `public/404.html` for missing pages.

**In a subfolder:** for an address like `https://example.com/podcast/`, set that as `baseURL`. Menus,
the feed, the player, the sitemap and the links in your Markdown follow it. Links written as HTML
tags don't, so include the folder in those. If the show is already published, moving it into a
subfolder changes the `guid` of every episode, and podcast apps show them all again as new. Before
the move, copy each episode's `<guid>` from `/podcast.xml` into its `guid` field.

## If you know the Astro version

The two look the same, and for the same show they write the same feed: the same address, episode
ids and audio addresses. A show can move from one to the other without podcast apps showing its
episodes again. These are different:

| | Astro | Hugo |
| --- | --- | --- |
| Settings | `src/site.config.ts` | `hugo.toml` |
| Address and name | `url` and `title` with the rest | `baseURL` and `title` at the top of the file |
| Episodes on a page | `episodesPerPage` | `pagerSize` under `[pagination]` |
| Episodes | `src/content/episodes/`, no folders | `content/episodes/`, folders allowed |
| An episode's date | `pubDate` | `date` (`pubDate` works too) |
| Covers | `../../assets/covers/48.png` | `/covers/48.png` in `assets/`, or a file beside the episode |
| Audio and transcripts | `public/` | `static/` |
| Pages | `src/content/pages/` | `content/` |
| Show artwork | `src/assets/` | `assets/` |
| Colors | `src/styles/tokens.css` | `assets/css/tokens.css` |
| Fonts | Downloaded when you build | In the theme |
| `robots.txt` | A file you edit | Made from `baseURL` |
| Sitemap | `/sitemap-index.xml` | `/sitemap.xml` |
| An episode without a required field | Stops the build | A page with a warning, in no list or feed |
| Drafts | Shown by `npm run dev` | Shown by `hugo server --buildDrafts` |

Show notes with more Markdown than the demo uses come out a little differently. Footnotes have other
markup, task lists don't have Astro's classes, a photo from `assets/` comes in several sizes
(`srcset`) where the Astro version gives one, and a picture from another server gets
`loading="lazy" decoding="async"`. HTML tags need `unsafe = true` (see Pages). A link written as
`www.example.com` goes to `http://` in both, with `linkifyProtocol` in `exampleSite/hugo.toml`.

A Mac can save an accent apart from its letter, as "e" and U+0301 for "é". Hugo on a Mac joins the
two in an episode's name and the Astro version doesn't, so that episode gets another address and
guid in each, and podcast apps would show it again after a move. The build warns for such a name.
Git on a Mac keeps names joined, so a show built from Git is the same in both.

## Removing the credit

Set `credit = false` under `[params]` in `hugo.toml`.

## License

MIT © 2026 PixelRaider (Ian Howells). See [LICENSE](./LICENSE). The fonts are under the SIL Open
Font License: see the OFL files in `static/fonts/`. Ask the Ferryman and everyone in it are
fictional.
