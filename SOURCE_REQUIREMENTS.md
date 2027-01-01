# How to make a SwitchFlix server file

A **server file** is a small text file that tells SwitchFlix about one server: its name, its address and, for some websites, how to read their pages. You copy it to the SD card, start the app, and the server is there.

You do not need to know programming. If you can edit a text file and copy it to an SD card, you can do Part 1. Part 2 (websites) takes more patience, but every step is shown. Part 3 is the full reference for looking things up.

**Part 1: The easy way (most people need only this)**
1. [What you need](#1-what-you-need)
2. [Which kind of server do I have?](#2-which-kind-of-server-do-i-have)
3. [Ready files to copy](#3-ready-files-to-copy)
4. [Put it on the console and test it](#4-put-it-on-the-console-and-test-it)
5. [When it does not work](#5-when-it-does-not-work)

**Part 2: A website with movies**
6. [Can this website work at all?](#6-can-this-website-work-at-all)
7. [How the app reads a website](#7-how-the-app-reads-a-website)
8. [Step by step, with a sample website](#8-step-by-step-with-a-sample-website)
9. [Two other kinds of website](#9-two-other-kinds-of-website)

**Part 3: Reference**
10. [The server file: every field](#10-the-server-file-every-field)
11. [What each kind of server must offer](#11-what-each-kind-of-server-must-offer)
12. [Videos: what plays](#12-videos-what-plays)
13. [Site profile: how it is read](#13-site-profile-how-it-is-read)
14. [Site profile: every key](#14-site-profile-every-key)
15. [Portal profile (`flix://`)](#15-portal-profile-flix)
16. [Limits and waiting times](#16-limits-and-waiting-times)
17. [Checklist](#17-checklist)

---

# Part 1: The easy way

## 1. What you need

- A computer with a plain text editor. On Windows, Notepad is fine. Do not use Word.
- The SD card of the console, or another way to copy files to it.
- The address of the server and, if it asks for them, a user name and a password.
- The right to use the server: your own, one at home, or one you were given access to.

Some words used here:

| Word | Meaning |
|---|---|
| **Server** | The computer that holds the movies. |
| **Address** | Where it is, for example `192.168.1.20` or `files.example.com`. Also called URL or link. |
| **Port** | A number after the address, for example `:8096`. If somebody gave you one, it belongs in the file. |
| **JSON** | The way the file is written: names and values in quotes, with commas between the lines. Copy an example and change only the text inside the quotes. |
| **Profile** | Extra lines for a website that tell the app where on a page the title, the picture and the video are. |

## 2. Which kind of server do I have?

Open the address in the browser of your computer and go down this list. Take the first line that fits.

| What you see or know | Kind | What to do |
|---|---|---|
| A sign-in page or library of **Emby** | Emby | [Template A](#template-a-emby) |
| A plain list of folders and files, often titled "Index of /" | File server | [Template B](#template-b-file-server) |
| You were told it is **WebDAV** (a NAS, a cloud drive) | WebDAV | [Template C](#template-c-webdav) |
| A **Stremio addon** (`manifest.json` or `stremio://` link) | Stremio | [Template D](#template-d-stremio-addon) |
| A website with posters of movies and series | Website | [Part 2](#part-2-a-website-with-movies) |
| The files are on the SD card or a USB drive | none | No server file needed: open **Local Storage** in the app |
| A streaming service with its own app and protected videos | none | Cannot work, see [chapter 6](#6-can-this-website-work-at-all) |

Not sure whether it is Emby? Add `/emby/System/Info/Public` to the address in the browser, for example `http://192.168.1.20:8096/emby/System/Info/Public`. If you see text with a `ServerName`, it is Emby (or a server that answers like it).

## 3. Ready files to copy

Copy the text of one template into an empty file. Change only what stands between the quotes after `name`, `url`, `user` and `passwd`. Save it as `my-server.json`.

> **On Windows, Notepad likes to add `.txt`.** In the "Save as" window choose "All files" as the type, and type the name with `.json` at the end. The file must not be called `my-server.json.txt`.

### Template A: Emby
<!-- example:emby -->
```json
{
  "format": "switchflix-server",
  "name": "Home Emby",
  "url": "emby://192.168.1.20:8096/",
  "user": "anna",
  "passwd": "my password"
}
```
- In the browser the address begins with `http://`: write `emby://`. It begins with `https://`: write `embys://`, with an s.
- Keep the port, here `8096`. If the browser shows no port, leave it out.
- Write only the address and the port, without what follows (`/web/index.html`, `/emby`).
- An account without a password: leave the quotes empty, `"passwd": ""`. With an empty `user` too, the app takes the first public account that has no password.

### Template B: File server
<!-- example:files -->
```json
{
  "format": "switchflix-server",
  "name": "Files",
  "url": "http://files.example.com/movies/",
  "user": "",
  "passwd": ""
}
```
- Copy the address from the browser as it is, `http://` or `https://`, and end it with `/`.
- Fill in `user` and `passwd` only when the browser shows a small window that asks for them.
- Name movie folders with title and year, for example `Blue River (2019)`. Then the app finds posters and facts by itself.

### Template C: WebDAV
<!-- example:webdav -->
```json
{
  "format": "switchflix-server",
  "name": "NAS",
  "url": "webdav://192.168.1.30:5005/video/",
  "user": "anna",
  "passwd": "my password"
}
```
- `http://` becomes `webdav://`, `https://` becomes `webdavs://`, with an s.

### Template D: Stremio Addon
<!-- example:stremio -->
```json
{
  "format": "switchflix-stremio",
  "name": "My Stremio Addon",
  "url": "https://example.com/manifest.json"
}
```
- Paste the full `https://.../manifest.json` or `stremio://...` URL as-is. Configured addon URLs (including Debrid keys or filter segments before `/manifest.json`) are preserved verbatim.
- Supports **Catalog**, **Metadata**, **HTTP/HLS/Debrid Stream**, **P2P BitTorrent (`infoHash`)**, and **Subtitle** addons. Stream-only addons automatically use Cinemeta for browsing, and subtitle-only addons (such as OpenSubtitles v3) feed subtitles into the player without adding a sidebar tab.
- P2P BitTorrent streams (prefixed `[P2P · N seeds]` in the stream picker) stream natively in RAM via SwitchFlix's built-in sequential BitTorrent engine (56 MiB Switch / 128 MiB PC cache, zero SD card writes, 14 parallel public trackers, byte-range seeking); direct HTTP/Debrid streams are still ranked higher when configured.
- You can also add Stremio addons directly inside the app via the full-screen **Settings -> Sources -> Add a source -> Stremio Addon (manifest.json)** screen.

### The rules of the format
- Every name and every text stands in straight quotes: `"like this"`, not `“like this”`.
- A comma after every line except the last one before a `}`.
- A quote inside a text is written `\"`, a backslash `\\`.
- Do not change the names on the left (`format`, `name`, `url` ...) and never change `switchflix-server`.

To check the format on Windows, open the folder of the file, right-click an empty place, choose "Open in Terminal", and enter this with your file name. If it prints your values, the format is right. If it prints an error in red, a quote or a comma is missing.
```powershell
Get-Content .\my-server.json -Raw | ConvertFrom-Json
```

**The password is in this file as plain text.** Remove it before you give the file to somebody else.

## 4. Put it on the console and test it

1. Copy the file to the SD card, into the folder `/switch/SwitchFlix/servers/`. Make the folder if it is not there.
2. Start the app. If it is running already: **Settings, Sources, Load servers from SD card**.
3. The server is now in the sidebar on the left.
4. Open **Settings, Test Lab** and test the server. It checks three things: does it answer, does it list something, does a video play.

The app reads each file once and then renames it to `my-server.json.done`. That is normal, and the server stays. To change something, either edit the server in the app (**Settings, Sources**, select it, **Edit**), or copy a new file with the **same name and the same address**: it replaces the site profile of the server. The login of a server that is already there is changed only in the app.

What Test Lab says:

| Message | Meaning |
|---|---|
| Online ... video plays | Everything works. |
| Online, without "video plays" | It answers and lists files, but no video was found in the first folders. Open it and look. |
| Answers, but lists nothing | Reached, but no titles. File server: wrong folder in the address. Website: the profile does not fit. |
| Server OK, none of 4 test titles has a video link | The titles are read. Four of them, from all over the first page, were opened and the server gave no video for any. Others may still play. |
| Server OK, test video: ... | The titles are read and lead to a video, but the video did not come. The reason follows. "Its video host does not answer" means the place where the video lies, not the server itself. |
| Offline: address not found | A typing mistake in the address, or no internet. |
| Offline: no connection | The server is off, or the port is wrong. |
| Offline: no answer in time | Too slow, off, or behind a firewall. |
| Offline: login failed / access refused | Wrong user name or password, or it does not want this app. |
| Offline: secure connection failed | Try the kind without the s (`http`, `emby`, `webdav`, `hub`). |
| Offline: unexpected answer | It answers, but not what the app expects. Often the wrong kind of server. |

## 5. When it does not work

| What happens | What to do |
|---|---|
| "... is not a server file" | The line `"format": "switchflix-server"` is missing or changed, or `url` is empty. |
| "... could not be read" | The format is wrong: a quote, comma or bracket. Check it as shown in chapter 3. |
| "... not added: same address as ..." | You have this server already, under another name. Nothing was changed. |
| Nothing happens, the file is still called `.json` | It is in the wrong folder, or its real name ends in `.json.txt`. |
| "No new server files" | It was read before. Remove `.done` from the end of its name to have it read again. |
| Works in the browser at home, not on the console | The console must be in the same network. Use the number of the server (`192.168...`), not its name. |
| Emby asks for user and password | Fill in `user` and `passwd`. |
| A file server shows nothing, but the browser does | See "File server" in [chapter 11](#11-what-each-kind-of-server-must-offer): the page must hold plain links. |

More detail is in the log on the SD card: `/switch/SwitchFlix/switchflix.log`. The log of the run before is `switchflix.prev.log`. Look for the name of your file or server.

---

# Part 2: A website with movies

## 6. Can this website work at all?

The app is not a browser. It asks for a page, reads the text that comes back, and gives the video address to its player. It runs no scripts of the page, passes no checks and opens no embedded players of other sites.

Do these five checks on the computer first. **If one fails, no server file can make the site work.**

1. **No human check.** The site opens without "Checking your browser", a captcha or a similar page.
2. **The titles are in the page.** Open the list of movies, press **Ctrl+U** (view source), then **Ctrl+F**, and search for a title you see on the page. It must be there. If not, look at [chapter 9](#9-two-other-kinds-of-website): the site may load its list as JSON.
3. **No sign-in on the website is needed.** Try it in a private window of the browser. A web login cannot be used; `user` and `passwd` are not sent to websites.
4. **There is a real video address.** On the page of a movie press **F12**, choose **Network**, type `m3u8` or `mp4` into the filter, and start the video. An address with `.m3u8` or `.mp4` must appear. It must also stand in the page itself (search for it with Ctrl+U), or come from a simple address you can repeat.
5. **The address lasts.** Open the video address in a new private window, and again an hour later. If it no longer works, it is made for one visit only, unless the page gives a fresh one each time it is loaded.

Also: only add sites that you may use. The app does not get around protection of any kind, and a file for a protected site will simply not play.

What to tell the owner of a site that fails: SwitchFlix needs a plain list (HTML or JSON) and a direct address of each video, without a human check for the app.

## 7. How the app reads a website

This is all it does, in this order:

```
1. LIST      asks for  /movies?page=1           finds the cards: title, picture, link, year
2. TITLE     asks for  the link of a card       finds the summary, genres and, for a series, the episodes
3. VIDEO     looks for the video address        in the page, or builds it, or asks a JSON address
4. PLAY      gives that address to the player
5. SEARCH    asks for  /search?q=your+words     finds cards again
```

The **profile** in the server file answers one question for each step: *which address do I ask for, and what text stands just before the thing I need?*

That text is called a **marker**. A marker is copied from the page, letter by letter. Example: the page contains

```html
<span class="year">2019</span>
```

The marker for the year is `class="year"`. The app finds it and reads the year that follows. In the file every quote inside a marker is written `\"`, so it becomes `"class=\"year\""`.

## 8. Step by step, with a sample website

We make a file for an imaginary website, `cinema.example.com`. Do the same with yours, with Ctrl+U on each page.

### Step 1: the list of movies
The address of the list is `http://cinema.example.com/movies`, and page 2 is `http://cinema.example.com/movies?page=2`. In its source, each movie looks like this:
<!-- page:/movies -->
```html
<div class="film">
  <a href="/title/blue-river"><img data-src="/img/blue-river.jpg" alt="Blue River"></a>
  <span class="year">2019</span><span class="badge">HD</span>
</div>
<div class="film">
  <a href="/title/night-train"><img data-src="/img/night-train.jpg" alt="Night Train"></a>
  <span class="year">2021</span><span class="badge">4K</span>
</div>
<a class="next" href="/movies?page=2">Next</a>
```

| Question | Answer in the source | Goes to |
|---|---|---|
| What starts every movie? | `class="film"` | `cards.item` |
| What is always in its link? | `/title/` | `cards.link_parts` |
| Where is the name? | in `alt="Blue River"` | `cards.title_from`: `alt` |
| Where is the picture? | in `data-src="..."` | `cards.poster_attrs`: `data-src` |
| Where is the year? | after `class="year"` | `cards.year_after` |
| Where is HD or 4K? | after `class="badge"` | `cards.quality_after` |
| How do I know there is a page 2? | `page=2` is on the page | `lists.next_marker`: `page={next}` |

### Step 2: the list of series
It is at `/shows`, and looks the same, but its links contain `/show/`:
<!-- page:/shows -->
```html
<div class="film">
  <a href="/show/harbor-lights"><img data-src="/img/harbor-lights.jpg" alt="Harbor Lights"></a>
  <span class="year">2020</span>
</div>
```
`/show/` is the second part for `cards.link_parts`, and it is the **series marker**: the text in a link that says "this is a series". Without `cards.series_marker` a series shows no episodes.

### Step 3: the page of a movie
<!-- page:/title/blue-river -->
```html
<meta property="og:image" content="http://cinema.example.com/img/blue-river-large.jpg">
<h1>Blue River</h1>
<p class="plot">Two brothers follow a river to the sea.</p>
<div class="tags">Drama, Adventure</div>
<video data-file="/media/blue-river.mp4"></video>
```

| Question | Answer in the source | Goes to |
|---|---|---|
| Where is the name? | in `<h1>` | `detail.title_from`: `h1` |
| Where is the summary? | after `class="plot"` | `detail.overview_marker` |
| Where are the genres? | after `class="tags"` | `detail.genres_marker` |
| Where is the large picture? | in `og:image` | `detail.poster_from`: `og:image` |
| Where is the video? | after `data-file="` | `stream.page_markers` |

The marker for the video ends with the opening quote: the address is what follows, up to the next `"`.

### Step 4: the page of a series and of an episode
<!-- page:/show/harbor-lights -->
```html
<h1>Harbor Lights</h1>
<p class="plot">A small town, a lighthouse and a secret.</p>
<li class="ep" data-season="1"><a href="/watch/harbor-lights-s1e1"><b class="ep-name">Pilot</b></a></li>
<li class="ep" data-season="1"><a href="/watch/harbor-lights-s1e2"><b class="ep-name">The Storm</b></a></li>
<li class="ep" data-season="2"><a href="/watch/harbor-lights-s2e1"><b class="ep-name">Return</b></a></li>
```
Each episode starts with `class="ep"`, its link contains `/watch/`, the season follows `data-season="`, the name follows `class="ep-name"`. The page of the episode holds its video, with the same marker as a movie:
<!-- page:/watch/harbor-lights-s1e1 -->
```html
<h1>Pilot</h1>
<video data-file="/media/harbor-lights-s1e1.m3u8"></video>
```

### Step 5: the search
Search for something on the site and look at the address: `http://cinema.example.com/search?q=river`. The result is a page with the same cards. So the address is `/search?q={term}` and the mode is `html`.

### Step 6: the finished file
<!-- example:cinema -->
```json
{
  "format": "switchflix-server",
  "name": "Sample Cinema",
  "url": "hub://cinema.example.com/",
  "profile": {
    "lists": {
      "mode": null,
      "movies": "/movies",
      "series": "/shows",
      "page_param": "page",
      "next_marker": "page={next}",
      "headers": [],
      "genre_param": null,
      "genres": [],
      "sort_param": null,
      "sort": null
    },
    "cards": {
      "item": "class=\"film",
      "link_parts": ["/title/", "/show/"],
      "title_from": ["alt"],
      "poster_attrs": ["data-src", "src"],
      "thumb_replace": [],
      "year_after": "class=\"year\"",
      "quality_after": "class=\"badge\"",
      "series_marker": "/show/"
    },
    "detail": {
      "title_from": ["h1", "og:title"],
      "overview_marker": "class=\"plot\"",
      "genres_marker": "class=\"tags\"",
      "poster_from": ["og:image"]
    },
    "series": {
      "episode_item": "class=\"ep",
      "episode_link": "/watch/",
      "season_attr": "data-season=\"",
      "title_marker": "class=\"ep-name\""
    },
    "stream": {
      "movie_pattern": null,
      "episode_pattern": null,
      "page_markers": ["data-file=\""]
    },
    "search": {
      "path": "/search?q={term}",
      "mode": "html",
      "headers": []
    }
  }
}
```

- `hub://` is for a site with `http://`, `hubs://` for a site with `https://`.
- **`null` means "this site does not have that".** Keep these lines. A profile starts from built-in values made for another kind of site, and `null` switches one off. If you leave the line out, the built-in value stays and gets in the way ([chapter 13](#13-site-profile-how-it-is-read)).
- No search on the site: `"search": { "path": null }`. No series: write `"series": null` in `lists`.

Take this file as the start for your own site and change it value by value. Then test it as in chapter 4.

### When a part is missing
| In the app | Look at |
|---|---|
| "Answers, but lists nothing" | `cards.item`, `cards.link_parts` and `cards.title_from`: all three must fit, or the card is left out. Is `lists.mode` `null`? |
| "unexpected response from server" | The list is HTML, but `lists.mode` is not `null`; the same for `search.mode`. |
| Only the first page | `lists.next_marker` |
| No pictures | `cards.poster_attrs`. The real address is often in `data-src`. |
| A series without episodes | `cards.series_marker` first, then `series.episode_item` and `series.episode_link` |
| "stream not found on the page" | `stream.page_markers`. The marker must end with the opening quote. |
| "a web page, no video" | The address found is the page of another player, or a built-in pattern is still on: set `movie_pattern` and `episode_pattern` to `null`. |
| "access refused" for videos only | The site wants to see a certain browser: fill in `user_agent`. If it still refuses, it wants a web visit, and that cannot be done. |

## 9. Two other kinds of website

If the titles are not in the source (check 2 in chapter 6), the page loads them later. Press **F12**, **Network**, **Fetch/XHR**, load the list again, and click the requests one by one. Under **Response**, look for the titles. Open the address of that request in a private window: if it shows the same text, it can be used.

### 9.1 JSON that carries HTML
The answer looks like `{ "html": "<div class=\"card\">...", "has_more": true }`. Set `"mode": "json"`, name the two keys, and describe the cards as in chapter 8. This example also shows genres, sorting and videos at a fixed address, built from the last part of the link of a title or episode:
<!-- example:json -->
```json
{
  "format": "switchflix-server",
  "name": "Sample Portal",
  "url": "hubs://portal.example.com/",
  "profile": {
    "lists": {
      "mode": "json",
      "movies": "/movies",
      "series": "/series",
      "page_param": "page",
      "html_key": "html",
      "more_key": "has_more",
      "headers": ["X-Requested-With: XMLHttpRequest", "Accept: application/json"],
      "genre_param": "genre",
      "genres": ["Action", "Comedy", "Drama"],
      "sort_param": "order",
      "sort": { "desc": "newest", "release": "year", "rating": "top", "az": "name" }
    },
    "cards": {
      "item": "class=\"card",
      "link_parts": ["/watch/movie/", "/watch/series/"],
      "title_from": ["alt", "text"],
      "poster_attrs": ["src"],
      "thumb_replace": [],
      "year_after": "data-year=\"",
      "quality_after": null,
      "series_marker": "/series/"
    },
    "detail": {
      "title_from": ["h1"],
      "overview_marker": "class=\"summary\"",
      "genres_marker": null,
      "poster_from": ["og:image"]
    },
    "series": {
      "episode_item": "class=\"episode",
      "episode_link": "/watch/episode/",
      "season_attr": "data-season=\"",
      "title_marker": "class=\"name\""
    },
    "stream": {
      "movie_pattern": "/video/{slug}.mp4",
      "episode_pattern": "/video/{key}.mp4"
    },
    "search": { "path": null }
  }
}
```

### 9.2 JSON in the shape of a movie database
The answer has a list called `results`, whose entries have an `id`, a `title` or `name`, and often `poster_path` and `release_date`. This is the shape of a well-known public movie database, and many catalogs use it. No markers are needed, only addresses:
<!-- example:catalog -->
```json
{
  "format": "switchflix-server",
  "name": "Sample Catalog",
  "url": "hubs://catalog.example.com/",
  "profile": {
    "lists": {
      "mode": "tmdb",
      "movies": "/api/movies",
      "series": "/api/series",
      "headers": [],
      "sort_param": "sort_by",
      "sort": { "desc": "popularity.desc", "release": "release_date.desc", "rating": "vote_average.desc", "az": "title.asc" },
      "genre_param": "with_genres",
      "genres": [ { "id": "28", "name": "Action" }, { "id": "18", "name": "Drama" } ]
    },
    "detail": {
      "mode": "tmdb",
      "movie_path": "/api/movie/{id}",
      "series_path": "/api/series/{id}",
      "season_path": "/api/series/{id}/season/{season}"
    },
    "stream": {
      "mode": "json",
      "movie_url": "/api/video/movie/{id}",
      "episode_url": "/api/video/series/{id}/{season}/{episode}",
      "streams_key": "streams",
      "url_key": "url"
    },
    "search": {
      "mode": "tmdb",
      "path": "/api/search?query={term}",
      "headers": []
    }
  }
}
```
The answer of the video address looks like this. The first entry with an address is played, `subtitles` is optional:
```json
{
  "streams": [
    { "url": "https://media.example.com/1234.m3u8",
      "subtitles": [ { "url": "https://media.example.com/1234-en.vtt", "label": "English" } ] }
  ]
}
```

---

# Part 3: Reference

## 10. The server file: every field

UTF-8 text, name ending in `.json` (small letters), in `/switch/SwitchFlix/servers/`. One server per file. The files are read in the order of their names, at every start and with "Load servers from SD card", and renamed to `.json.done`.

| Field | Needed | Meaning |
|---|---|---|
| `format` | yes | Always `switchflix-server`. |
| `url` | yes | The address. Its beginning chooses the kind of server. |
| `name` | no | The name in the app; without it, the address is shown. The word " Flix" at the end is not shown in the sidebar. |
| `user`, `passwd` | no | Login for Emby, file servers and WebDAV. Not used for `hub`, `hubs` and `flix`. |
| `user_agent` | no | The name the app gives itself to this server, for servers that accept only certain programs. |
| `profile_id` | no | Optional lowercase identifier (`^[a-z0-9][a-z0-9_-]{0,63}$`). Keeps the profile isolated in `/switch/SwitchFlix/profiles/by-id/<profile_id>.json`, allowing two servers to share the same catalog host without overwriting each other. |
| `profile` | for `hub`, `hubs` | How to read the site, chapters 13 and 14. |

Address forms:

| Kind | Form | Without a port |
|---|---|---|
| Emby | `emby://host:8096/`, secure `embys://host/` | 80, secure 443 |
| File server | `http://host/folder/`, `https://host/folder/` | 80, 443 |
| WebDAV | `webdav://host:5005/folder/`, secure `webdavs://host/folder/` | 80, 443 |
| Website | `hub://host/`, secure `hubs://host/`. What follows the host is ignored. | 80, 443 |
| Portal | `flix://host/`, never secure | 80 |
| FTP | `ftp://user:password@host/folder` | Login in the address, special letters percent-encoded. Not every build can open it; WebDAV or a file server is the better choice. |

Except for FTP, never put a login into the address.

**A server that is there already**:
- With `profile_id`: the identifier is unique across the app. Reimporting the same `profile_id` with the same address and user updates that server and its isolated profile. Reusing a `profile_id` with a different address or user is rejected. An identified server coexists with an unidentified server on the same host.
- Without `profile_id` (same address and same user): if the file has the same `name`, its profile and settings update; if it has another `name`, it is rejected and the existing profile is never overwritten.
- The password of a server that is already there is never changed by a file, and its User-Agent only when the file has one. An address counts as the same when only capital letters, the usual port or the last `/` differ.
- Files are validated before writing and staged atomically with rollback on failure. Only successfully persisted files are renamed to `.json.done`; rejected or failed files remain as `.json` for inspection or retry.

**Where profiles are kept**:
- Without `profile_id`: in `/switch/SwitchFlix/profiles/hub-<host>.json`. Two unidentified websites on the same host share one profile.
- With `profile_id`: in `/switch/SwitchFlix/profiles/by-id/<profile_id>.json`. Legacy host files are never merged into an isolated profile.

## 11. What each kind of server must offer

### Emby
A normal Emby server, or one that answers in the same way under `/emby`: sign in with name and password, libraries, search, details, episodes, pictures and video. Nothing has to be set up on it.

### File server
A web page with links to folders and files, as many web servers make by themselves.
- A link must be written exactly like `<a href="Movies/">`: small letters, one space, straight double quotes, `href` as the first thing in the tag.
- A link that ends with `/` is a folder, any other is a file.
- Left out: links that begin with `?`, `#` or `.`, links to the folder above, and full links with `://`.
- Pages that build their list with a script show nothing.

### WebDAV
Folder lists by `PROPFIND` (answer 207) and files with ranges. Login: user name and password (Basic).

### Kinds of files
| Kind | Endings |
|---|---|
| Video | `.mp4 .mkv .avi .flv .mov .wmv .webm .rm .rmvb .mpg .mpeg .m4v .ts .m2ts .mts .vob .3gp .ogv .divx` |
| Music | `.mp3 .flac .wav .ogg .m4a .aac .wma .ape .opus` |
| Pictures | `.jpg .jpeg .png .bmp .gif .webp` |
| Books | `.pdf .epub .mobi .azw3` |
| Playlists | `.m3u .m3u8` |
| Subtitles | `.srt .ass .ssa .sub .smi .vtt`; with the same name as the video they are found by themselves |

### Website
What chapter 6 asks for, and a profile.

## 12. Videos: what plays

- **An address of a file or of an HLS playlist** (`.m3u8`), by `http` or `https`. A page with a player in it is no video.
- **Codecs:** H.264 video with AAC, AC3 or MP3 sound is the safe choice. Others may play, but large ones can stutter on the console.
- **Jumping** needs a server that answers range requests (status 206). Without it, a video plays but cannot jump.
- **Playlists** must lead to real media pieces, not to pieces disguised as pictures.
- **Protected videos** (DRM) do not play.
- **Certificates** that are self-made or out of date are accepted.
- **Subtitles** may come from the playlist, from the video, from the JSON answer (chapter 14, `stream`), or from the folder of a file.
- **Pictures:** JPEG, PNG or WebP. About 350 x 520 is enough for a poster. A title without a picture shows a plain card.

## 13. Site profile: how it is read

A profile is only text and addresses. It holds no program.

**It is laid over built-in values.** The built-in profile describes a site that sends its list as JSON with HTML inside. For your profile this rule applies:
- a value you give replaces the built-in one (a whole list is replaced, not added to);
- a value you leave out **keeps the built-in one**;
- `null` removes it.

The built-in values:

| Group | Built-in |
|---|---|
| `lists` | `mode` `json`, `movies` `/movies`, `series` `/tv-series`, `page_param` `page`, `html_key` `html`, `more_key` `has_more`, `headers` for JSON requests, `genre_param` `category`, `genres` about 30 names, `sort_param` `sort`, `sort` for `rating`, `az` |
| `cards` | `item` `class="movies-grid-item`, `link_parts` `/watch/movie/` and `/watch/series/`, `title_from` `alt`, `aria-label`, `title`, `text`, `poster_attrs` `src`, `thumb_replace` `/w500/` to `/w342/`, `year_after` `data-year="`, `quality_after` `badge-quality`, `series_marker` `/series/` |
| `detail` | `title_from` `h1`, `title`, `og:title`, an `overview_marker`, a `genres_marker`, `poster_from` with four rules |
| `series` | `episode_item` `class="player-sidebar-card`, `episode_link` `/watch/episode/`, `season_attr` `data-season-number="`, `title_marker` `player-sidebar-card-title` |
| `stream` | `movie_pattern` `/stream/movie/{slug}`, `episode_pattern` `/stream/episode/{key}`, `page_markers` `data-stream-url="` |
| `search` | `path` `/search/suggestions?q={term}`, `mode` `json`, `items_key` `results`, `title_key` `title`, `url_key` `watch_url`, `poster_key` `poster`, `year_key` `year`, `type_key` `card_type`, `available_key` `is_available`, `headers` for JSON requests |

The app writes them in full to `/switch/SwitchFlix/profiles/hub.example.json` at every start. That file is only for reading: files with `example` in the name are not used.

**How text is found**
- A marker is plain text, exactly as in the source (Ctrl+U), with small and capital letters. There are no wildcards.
- "Text after a marker" is what stands between the next `>` and the next `<` behind it.
- "Value after a marker" is what follows directly, up to the next `"`. Such a marker ends with `="`. Values in single quotes are not found this way.
- `&amp;`, `&quot;` and similar are turned into normal letters.
- Links may be full (`http://...`) or short (`/title/x`). Links to other sites are not taken for titles and episodes.
- Only the first one is used where a page has several.

**Placeholders**, only where the tables name them: `{next}` next page, `{term}` words of the search, `{id}` and `{slug}` last part of the link of a title, `{key}` last part of the link of an episode, `{season}`, `{episode}`.

## 14. Site profile: every key

### `lists`
| Key | Meaning |
|---|---|
| `mode` | `null`: a normal page. `"json"`: JSON with HTML inside. `"tmdb"`: JSON in the shape of a movie database. |
| `movies`, `series` | Address of each list on the site, may contain `?`. Set `series` to `null` to hide TV Series rows and filters for a movie-only source. |
| `items_key` | `tmdb`: optional JSON array key for list items when the response does not use `results` (for example `"films"`). |
| `page_param` | Name of the page number, `page` if missing. The first page is 1. In `tmdb` mode always `page`. |
| `next_marker` | Normal page: text that is there when another page follows, with `{next}` for its number. Without it, another page is expected as long as there are cards. |
| `html_key`, `more_key` | `json`: the key with the HTML, and the key that says that more follows (anything except `false` and `null` means yes). |
| `headers` | Extra request lines, for example `["Accept: application/json"]`. |
| `sort_param`, `sort` | Name of the sorting in the address, and the word of the site for each order of the app: `desc` recently added, `release` latest release, `rating` top rated, `az` A to Z. An order without a word is asked for without sorting, so rows on the page of the server can look alike. |
| `series_sort` | `tmdb`: other words for series. |
| `genre_param`, `genres` | Name of the genre in the address, and the list of genres. In `tmdb` mode as `{ "id": "28", "name": "Action" }`; the id is sent. |
| `movie_genres`, `series_genres` | `tmdb`: address of a genre list, `{ "genres": [ { "id": 28, "name": "Action" } ] }`. |
| `image_base`, `backdrop_base`, `profile_base`, `still_base` | `tmdb`: what is put before short picture addresses of posters, wide pictures, people and episodes. |

The address that is asked for: site + list + `page_param=1` + genre + sorting, for example `/movies?page=1&genre=Drama&order=top`.

### `cards` (lists and `html` search)
| Key | Meaning |
|---|---|
| `item` | Marker that starts each card. The letter behind it must be a space, a quote, `>` or `/`, so `class="film` does not match `class="film-list"`. |
| `link_parts` | A link that contains one of these belongs to the title. A card without one is left out. |
| `title_from` | Tried in order: `alt` (of a picture), `aria-label` or `title` (of a link), `text` (of a link without a picture). A card without a name is left out. |
| `poster_attrs` | Where the address of the first picture is, tried in order: `data-src`, `src` ... |
| `poster_key` | `tmdb`: optional JSON string field checked before `poster_path`, `poster`, and `image` (for example `"still"`). |
| `poster_template` | `tmdb`: optional fallback URL template with `{id}` used when no poster field is present. Optional `poster_id_type` (`imdb`, `tmdb`, or `opaque`). |
| `thumb_replace` | Changes picture addresses, for example to a smaller size: `[ { "from": "/large/", "to": "/small/" } ]`. The first that fits is used. Applied in HTML lists, `tmdb` lists, and search. |
| `year_after` | Marker; the first year within the next 200 letters. |
| `quality_after` | Marker; the text after it. |
| `series_marker` | Text in the link of a series. **Needed for episodes.** |

### `detail`
Normal page:

| Key | Meaning |
|---|---|
| `title_from` | Tried in order: `h1`, `og:title`, `title`. |
| `overview_marker` | Marker; the text after it is the summary. |
| `genres_marker` | Marker; the text after it, split at commas, at most four. |
| `poster_from` | Tried in order: `og:image`, `video_poster` (picture of the first `<video>`), `img_in:` with a marker (first picture behind it). |

`og:title` and `og:image` are found only when written `property="og:image" content="`, in this order.

With `"mode": "card"`: builds the movie detail page directly from the selected card (and the in-memory card cache) without making an extra detail API request. Useful when a catalog's browse/search results already provide the title, year, poster, and ID for a direct stream.

With `"mode": "tmdb"`: `movie_path` and `series_path` with `{id}`, `season_path` with `{id}` and `{season}`, and `headers`. Read from the answer, all optional except the name: `title` or `name`, `overview`, `tagline`, `release_date` or `first_air_date`, `year`, `vote_average` or `rating`, `runtime` (minutes), `episode_run_time`, `poster_path` or `poster`, `backdrop_path` or `backdrop`, `genres`, `credits` (`cast`, `crew`) or `cast`, `images.backdrops`, `seasons` with `season_number`. Each season (at most 8) is asked for on its own; its `episodes` have `episode_number` or `number`, `name` or `title`, `overview`, and `still_path`, `still` or `image`.

### `series` (episodes on a normal page)
| Key | Meaning |
|---|---|
| `episode_item` | Marker that starts each episode. |
| `episode_link` | Text in the link of an episode. |
| `season_attr` | Marker with `="` at its end; the number after it is the season. Without it, everything is season 1. |
| `title_marker` | Marker; the text after it is the name. Without it, the `alt` text of the picture or the last part of the link. |

### `stream`: the video address
The first of these that is set up is used:

1. **`"mode": "direct"`**: expands `movie_url` (with `{id}`) or `episode_url` (with `{id}`, `{season}`, `{episode}`) directly into a playable HLS or MP4 URL without a JSON resolver call. Templates may be absolute `http://` or `https://` URLs or start with a single `/` (relative to the catalog origin). Optional `id_type` validates `{id}` as `"imdb"` (`^tt[0-9]+$`), `"tmdb"` (positive digits), or `"opaque"` (default, single path component percent-encoded once). Rejects missing templates, invalid IDs, unknown placeholders, credentials, and placeholders in the scheme or host. Never falls back to `movie_url` for a missing episode template.
2. **`"mode": "json"`** or **`"mode": "stremio"`**: `movie_url` with `{id}` and `episode_url` with `{id}`, `{season}`, `{episode}` are asked for. In `"stremio"` mode they default to `/stream/movie/{id}.json` and `/stream/series/{id}:{season}:{episode}.json`. In the answer, `streams_key` (`streams`) names the list, or is `""` when the answer itself is the list (or a single object), and `url_key` (`url`) the address. Non-HTTP items (such as `infoHash` torrents or `magnet:` links) are skipped automatically. Optional `prefer_hls` (`true`/`false`) and `url_contains` prefer matching HTTP stream URLs. If the chosen stream carries Stremio `behaviorHints.proxyHeaders.request` (`Referer`, `Origin`, `User-Agent`), those validated headers are forwarded through the relay scoped to the stream host. Subtitles: `subtitles_key` (`subtitles`), in it `subtitle_url_key` (`url`), `subtitle_label_key` (`label`), `subtitle_lang_key` (`lang`). `headers` as above. For episodes this works only together with `detail` in `tmdb` mode, because only that knows the number of an episode.
3. **`"mode": "json_select"`**: two-step JSON resolver (`GET` candidate list -> `POST` select -> optional poll -> play). Fetches `movie_url`/`episode_url`, reads candidate array at `streams_key` (default `items`), picks the first item where `prefer_key` is truthy (or the first item), substitutes `{id}`, `{season}`, `{episode}`, and `{item.<field>}` into `select_url` and `select_body` (JSON object or string), posts to `select_url` with `select_headers`, optionally polls `poll_url` (with `{resp.<field>}`) up to `poll_attempts` (max 10) while `state_key` != `ready_value`, and reads the playable URL from `url_key` (default `url`).
4. **`"mode": "chain"`**: multi-step HTML resolver (`watch page -> token -> AJAX -> embed page -> stream URL`). Fetches the title or episode page, extracts a token with `token_marker`, optionally calls `ajax_url` (`ajax_method` `POST`/`GET`, `ajax_body` / optional `ajax_episode_body` with `{token}`, `{slug}`, `{key}`, `ajax_headers`), picks the first embed link from `embed_url_key` (default `link`, preferring entries matching `embed_prefer` on `embed_name_key` or URL), fetches the embed page, and extracts the first playable URL matching `embed_markers` or `embed_url_suffix` (default `.m3u8`). Setting `embed_referer_from` to `"embed"` forwards the embed origin as `Referer`/`Origin` through the relay scoped to the stream host.
5. **`movie_pattern`** with `{slug}` and **`episode_pattern`** with `{key}`: the address is built from the last part of the link. The site may forward it to the real address.
6. **`page_markers`**: the page of the title or episode is read, and the value after the first marker that is found is the address.

Optional playback relay headers (used by all modes):
- **`playback_headers`**: JSON object of headers sent only on media requests through the on-device relay. Only `Referer`, `Origin`, and `User-Agent` are allowed; control characters, `Cookie`, `Host`, and `Authorization` are rejected.
- **`header_hosts`**: list of hostnames allowed to receive `playback_headers` (checked on every hop, including redirects). If omitted, custom headers are sent only to the initial stream host.

To use 6, set `movie_pattern` and `episode_pattern` to `null`.

### `search`
| Key | Meaning |
|---|---|
| `path` | Address with `{term}`. `null`: no search. |
| `mode` | `"html"`: a page with cards. `"json"`: a list of results. `"tmdb"`: like the lists. |
| `headers` | Extra request lines. |
| `items_key` | `json`: the key of the list, `""` when the answer itself is the list. |
| `title_key`, `url_key`, `poster_key`, `year_key` | `json`: the keys in each result. The link must lead to the same site. |
| `type_key`, `series_value` | `json`: the key that tells the kind, and its value for a series. Set both, or set `type_key` to `null`: then `cards.series_marker` decides. |
| `available_key` | `json`: results with `false` here are left out. |

## 15. Portal profile (`flix://`)

Some portals share one ready-made script: lists come from a form request, titles are at `/watch/<name>.html`, and series end in `-tv.html`. For these, the address alone is enough:
<!-- example:portal -->
```json
{
  "format": "switchflix-server",
  "name": "Sample Portal 2",
  "url": "flix://portal2.example.com/"
}
```
If a site of this kind has changed a little, add a `profile` with `"type": "flix"` and only the changed values. For any other site use `hub://`.

These are the names and their built-in values (also in `/switch/SwitchFlix/profiles/flix.example.json`):

| Group | Key and built-in value |
|---|---|
| `paths` | `movies_page` `/movies.html`, `series_page` `/tv-series.html`, `movies_list` `/filter_movies/{page}`, `series_list` `/filter_tvseries/{page}`, `watch` `/watch/{slug}`, `search` `/search?q={term}` |
| `list` | `form` `action=fetch_data&minimum_rating={rating}&maximum_rating=10&sort={sort}&page={page}`, `form_genre` `&category={value}`, `form_country` `&country={value}`, `form_language` `&language={value}`, `headers` `X-Requested-With: XMLHttpRequest`, `html_key` `movie_list`, `pager_key` `pagination_link`, `next_page` `data-ci-pagination-page="{next}"`, `sort` with `desc`, `release`, `rating`, `az`, `view` |
| `cards` | `item` `class="product mb-4`, `title` `product-title`, `quality` `class="m-quality">`, `quality_end` `</div>`, `slug_start` `/watch/`, `slug_end` `.html`, `series_suffix` `-tv.html` |
| `watch` | `player_calls` `OvooVideojs.mount(` and `OvooShaka.mount(`, `player_end` `);</script>`, `source` `source`, `subtitles` `subtitles`, `subtitle_src` `src`, `subtitle_label` `label`, `subtitle_language` `language`, `episode_param` `key` |
| `detail` | `title` `og:title`, `description` `og:description`, `image` `og:image`, `genre_link` `/genre/`, `season` `font-secondary">Season ` (with the space at the end) |
| `filters` | `genre`, `country`, `language`: the markers of the filter choices on `movies_page` and `series_page` |

How it works: the app posts `form` to `movies_list` or `series_list` and gets JSON. The cards are in the text at `html_key`; there is another page when the text at `pager_key` contains `next_page`. On the page of a title it looks for one of `player_calls` and reads the video address from the JSON that follows, up to `player_end`. An episode is the same page with `?key=...` at the end.

**A profile as a file of its own.** A profile may also lie in `/switch/SwitchFlix/profiles/` as a `.json` file with `"type": "hub"` or `"flix"`. With `"hosts": ["portal2.example.com"]` it counts for these sites only, without `hosts` for all of its type. Files with `hosts` are applied last.

## 16. Limits and waiting times

- The console allows **three secure connections at once** for the whole app. Sites with `https` are therefore a little slower, and many pictures take longer.
- A server that cannot be reached is given up after about 4 seconds. Lists and pages may take 8 to 10 seconds, a video address by JSON 15 seconds. After two failures in a row the app leaves the server alone for a short time.
- Pages and pictures are kept on the SD card. After changing a profile, press the minus button on a page to load it again, or clear the cache in the settings.
- An `http://` address that sends the app on to `https://` works, but write the `https` form when you know it: it saves a step each time.
- **The same title on several servers** is recognised by its name, its kind (movie or series) and its year, which may differ by one. Then the watch progress counts on all of them, and holding X on its page changes the server. A movie without a year is never matched by itself, so give the year whenever the site shows it. Episodes are matched by season and episode number.
- Ratings, cast, missing posters and summaries are added by the app from public sources when title and year are clear. The site does not have to offer them.

## 17. Checklist

For every file:
- [ ] The name ends in `.json`, not `.json.txt`, and the format check of chapter 3 shows no error.
- [ ] `format` is `switchflix-server`, and `url` begins with the right word from chapter 10.
- [ ] The login is in `user` and `passwd`, not in the address.
- [ ] Test Lab says "Online ... video plays".

For a website, also:
- [ ] The five checks of chapter 6 are passed.
- [ ] Every marker was copied from the source and is found there with Ctrl+F.
- [ ] Every value that the site does not have is `null` (chapter 13), first of all `lists.mode`, `movie_pattern`, `episode_pattern` and `search.path`.
- [ ] Tried in the app: page 2 of a list, a movie, an episode of season 2, the search.

If you ask somebody to make the file for you, send this guide and: the address of the site, the source (Ctrl+U) of a list page, of a movie, of a series and of an episode, and the address of one video. Never send your password.
