# TikTok downloads or TikTok-Api failing on your server? (EmptyResponseException, "Your IP address is blocked", "Unable to extract universal data", HTTP 403): what each error means and how to fix it

A guide for developers whose TikTok code ([`TikTok-Api`](https://github.com/davidteather/TikTok-Api) or [`yt-dlp`](https://github.com/yt-dlp/yt-dlp)) returns empty responses, captchas or 403s, usually after moving to a cloud server, a container or a CI job.

*Written by the maker of [Importly](https://www.importly.io/?utm_source=github&utm_medium=guide&utm_campaign=tiktok-blocked), a paid API that appears below as one of the options. Importly also sponsors TikTok-Api. The free fixes come first.*

## Short answer

Check these before you blame your server's IP:

1. **Upgrade.** TikTok-Api 7.3.8 and earlier get empty responses for most requests, on any network, because TikTok changed how requests are signed. [7.4.0](https://github.com/davidteather/TikTok-Api/releases/tag/v7.4.0) (December 30, 2026) fixes that.
2. **Check the link in a browser.** yt-dlp says `Your IP address is blocked from accessing this post` for a video that doesn't exist, too.
3. **Know which kind of request you need.** In our test from a cloud server, single public videos worked and listing a profile's videos through TikTok-Api came back empty.
4. **Then treat it as a block:** wait minutes rather than seconds, lower your request rate, or try another network.

If your app needs TikTok files, transcripts or metadata all day without someone looking after this, a hosted API is the other route. [**Importly**](https://www.importly.io/?utm_source=github&utm_medium=guide&utm_campaign=tiktok-blocked) takes a TikTok link and returns the **video file, a transcript or the metadata**, and lists a profile's videos. It's free to try, no card required. [See the option below](#5-a-hosted-api).

## What we saw from a cloud server

We ran the same commands on a GitHub-hosted runner, a cloud server, on December 30, 2026, with yt-dlp 2026.12.22 (nightly, with `curl-cffi`) and TikTok-Api 7.4.0 (headless Chromium, no `ms_token`). [The script](.github/workflows/check.yml) is in this repo and [the runs](https://github.com/yyildiz/tiktok-blocked-on-server-guide/actions/workflows/check.yml) are public.

| What we asked for | Result from the cloud server |
|---|---|
| yt-dlp: one public video, 5 times per run | Worked, 10 of 10 |
| yt-dlp: download that video | Worked, 2 of 2 |
| yt-dlp: list a profile's videos | Worked, 2 of 2 |
| yt-dlp: 40 different posts in a row, no pause | 37 worked. The other 3 are photo posts without a sound, so there was no media to get |
| yt-dlp: a video that doesn't exist | `Your IP address is blocked from accessing this post`, which is misleading |
| TikTok-Api: `video.info()` | Worked, 2 of 2 |
| TikTok-Api: `user.info()` | Worked, 2 of 2 |
| TikTok-Api: `user.videos()` | `EmptyResponseException`, 2 of 2 |

So **"TikTok blocks every cloud server" is not what we found.** One home connection did worse than the cloud server: there, both `user.info()` and `user.videos()` came back empty. This is two short runs on one day, against one account, at low volume. Other providers, countries and request rates will differ, and TikTok changes this often. Run the script from your own server to see where you stand.

## Which error are you seeing?

| Error text | Tool | Most likely cause | Go to |
|---|---|---|---|
| `EmptyResponseException` / `TikTok returned an empty response. They are detecting you're a bot` | TikTok-Api | Old version, or TikTok refused that kind of request | [Empty responses](#emptyresponseexception) |
| `Your IP address is blocked from accessing this post` | yt-dlp | Wrong or deleted link, a region block, or a real IP block | [IP address is blocked](#your-ip-address-is-blocked-from-accessing-this-post) |
| `Unable to extract universal data for rehydration` / `Unexpected response from webpage request` | yt-dlp | TikTok sent a page without the video in it | [Universal data](#unable-to-extract-universal-data-for-rehydration) |
| `HTTP Error 403: Forbidden`, only with cookies | yt-dlp | The cookies and the User-Agent come from different browsers | [403 with cookies](#http-error-403-forbidden-with-cookies) |
| `The extractor is attempting impersonation, but no impersonate target is available` | yt-dlp | `curl-cffi` isn't installed | [Impersonation](#no-impersonate-target-is-available) |
| `You do not have permission to view this post` | yt-dlp | A private post or account | [Private posts](#you-do-not-have-permission-to-view-this-post) |
| `No video formats found!` or `Unsupported URL` with `/photo/` | yt-dlp | A photo post | [Photo posts](#photo-posts) |
| `TimeoutError` / `Failed to load tiktok after 5 attempts` | TikTok-Api | The page loaded too slowly or not at all | [Timeouts](#timeouterror) |

## Fixes, error by error

### EmptyResponseException

```
TikTokApi.exceptions.EmptyResponseException: None -> TikTok returned an empty response. They are detecting you're a bot.
```

TikTok answered with nothing. Your code is probably fine. The project's [troubleshooting page](https://davidteather.github.io/TikTok-Api/troubleshooting.html) suggests, in this order:

1. **Upgrade.** Check with `pip show TikTokApi`. If it's 7.3.8 or earlier, that's the likely cause.
   ```bash
   pip install --upgrade TikTokApi
   python -m playwright install chromium
   ```
2. **Try the trending example.** If it works and your call doesn't, TikTok is refusing that kind of request rather than your whole setup. `user.videos()` is the one that failed in all our runs.
3. **Use Chromium**, not WebKit.
4. **Wait minutes, not seconds**, before trying again. The library doesn't retry these, and hammering can make it worse.
5. **Try another network or a proxy.** It isn't a sure fix: [one detailed test](https://github.com/davidteather/TikTok-Api/issues/1311) got 1 to 11 pages of a profile per IP before the responses went empty, on residential and mobile connections.
6. **Pass an `ms_token`** from your own browser's TikTok cookies: `create_sessions(ms_tokens=["..."])`.

The open work is tracked in [TikTok-Api#1324](https://github.com/davidteather/TikTok-Api/issues/1324).

If you only need the list of a profile's videos, yt-dlp got it from the same server:

```bash
yt-dlp --flat-playlist --playlist-items 1:30 --print url "https://www.tiktok.com/@tiktok"
```

### Your IP address is blocked from accessing this post

```
ERROR: [TikTok] 7000000000000000001: Your IP address is blocked from accessing this post
```

That ID is one we made up. yt-dlp shows this message for one of TikTok's status codes, and TikTok sends that code for a video that doesn't exist as well as for one your IP can't see ([yt-dlp#16605](https://github.com/yt-dlp/yt-dlp/issues/16605)).

1. Open the link in a private browser window. If it doesn't play there, the link is wrong, or the post was deleted.
2. If it plays for you and not on the server, try a well-known public video from the server. If that works, the post is probably limited to certain countries, and the server needs to be in one of them.
3. If nothing works from the server, it's a real block. Go to [the options for a block](#when-it-really-is-a-block).

### Unable to extract universal data for rehydration

TikTok returned a page without the video's data in it, often a check page. yt-dlp solves the common version of that check on its own.

1. Update to the nightly build, with `curl-cffi`, which lets yt-dlp's requests look like a browser's:
   ```bash
   pip install --upgrade --pre "yt-dlp[default,curl-cffi]"
   ```
2. Retry after a pause. In the [open report](https://github.com/yt-dlp/yt-dlp/issues/17393), it came and went for the same videos.

### HTTP Error 403: Forbidden, with cookies

If a video downloads without cookies and fails with them, the cookies were made by one browser and yt-dlp is announcing itself as another ([yt-dlp#18045](https://github.com/yt-dlp/yt-dlp/issues/18045)). Public videos don't need cookies, so leave them out. If you do need them, send that browser's exact User-Agent (type `navigator.userAgent` in its console):

```bash
yt-dlp --cookies cookies.txt --add-headers "User-Agent:<that browser's User-Agent>" "<TikTok URL>"
```

### No impersonate target is available

A warning, not a failure: our test video still worked without it. Installing `curl-cffi` as shown above removes the warning and one possible cause of blocks.

### You do not have permission to view this post

The post or the account is private. No server or IP change fixes that, and neither does a hosted API.

### Photo posts

A `/photo/` link is a slideshow with a sound, not a video. yt-dlp answers `Unsupported URL` for it. Change `/photo/` to `/video/` in the link and you get the sound. If the post has no sound, you get `No video formats found!`, because there is nothing to download except the images.

### TimeoutError

TikTok's page loaded too slowly for the browser that TikTok-Api runs. Run it again, and upgrade: 7.4.0 carries on when the page is slow but responding. A small server that is short of memory makes this more likely, since every session is a real browser page.

## When it really is a block

### 1. Ask for less

Cache what you've fetched, don't look up the same video twice, and put a pause between requests (`--sleep-requests 2` in yt-dlp). It's free.

### 2. Ask for a different thing

If you have the video links, fetch those one at a time instead of listing the profile. Single public videos were the most dependable request in our test.

### 3. Run it from another connection

A machine at home or in an office that your server calls costs nothing. It may do no better than the server, as it did for us, so test before you build on it.

### 4. Proxies you manage

TikTok-Api has [built-in support](https://davidteather.github.io/TikTok-Api/proxies.html), and yt-dlp takes `--proxy`. You pay by the gigabyte, some addresses are already blocked, and you still have to keep up with TikTok's own changes.

### 5. A hosted API

[**Importly**](https://www.importly.io/?utm_source=github&utm_medium=guide&utm_campaign=tiktok-blocked) takes the TikTok link and does the fetching, so your server never contacts TikTok.

```python
import os
import requests

res = requests.post(
    "https://api.importly.io/import",
    headers={"Authorization": f"Bearer {os.environ['IMPORTLY_API_KEY']}"},
    json={
        "url": "https://www.tiktok.com/@scout2015/video/6718335390845095173",
        "webhookUrl": "https://example.com/webhooks/importly",
    },
)
print(res.json()["data"]["jobId"])  # or poll GET /import/status?id=...
```

| You need | Endpoint | Price |
|---|---|---|
| The video or its audio | `POST /import` | $0.002 per MB, $0.01 minimum. The video above cost $0.01 |
| A transcript, with speech-to-text when there are no captions | `POST /transcribe` | $0.003 from captions, $0.01 per minute for speech-to-text |
| Title, author, counts, thumbnail | `POST /metadata` | $0.003 |
| A profile's videos | `POST /collection` | $0.003 per page |

A photo post returns its sound, if it has one. What it doesn't do: private posts, the images of a photo post, comments, search, hashtags or trending. For those, TikTok-Api covers more.

- Complete examples: [Python](https://www.importly.io/docs/recipes/tiktok-video-python?utm_source=github&utm_medium=guide&utm_campaign=tiktok-blocked) and [Node](https://www.importly.io/docs/recipes/tiktok-video-node?utm_source=github&utm_medium=guide&utm_campaign=tiktok-blocked)
- Already using TikTok-Api? [`tiktokapi-importly`](https://pypi.org/project/tiktokapi-importly/) has the same `video.info()`, `video.bytes()` and `user.videos()`, so you change the import
- [Get a key](https://www.importly.io/login?mode=signup&utm_source=github&utm_medium=guide&utm_campaign=tiktok-blocked): free to try, no card required

## Questions

**Does TikTok-Api work on AWS, Vercel or Docker?** It needs a real browser (Playwright), so a container or VM works and Vercel's functions are a poor fit. Whether TikTok answers depends on the request: see [what we saw](#what-we-saw-from-a-cloud-server).

**Will a different cloud region help?** Only for posts limited to certain countries.

**Is there an official TikTok API for this?** Not that we found. TikTok's [developer products](https://developers.tiktok.com/products/) include login, posting, embeds and the videos of a user who signs in to your app. There's also a [research API](https://developers.tiktok.com/products/research-api/) for public data, which qualified researchers in some countries can apply for. We found no product that offers the file of any public video to an ordinary app.

**Can I download any video I find?** Only what you have the right to use. Check TikTok's terms and the creator's rights for your case.

## Same problem with YouTube?

See [YouTube downloads and transcripts fail on your server?](https://github.com/yyildiz/youtube-blocked-on-server-guide)

## Corrections

Something changed or wrong? Open an issue. Last checked December 30, 2026.

Not affiliated with TikTok, TikTok-Api or yt-dlp. Released under CC0: copy, adapt and reuse freely.
