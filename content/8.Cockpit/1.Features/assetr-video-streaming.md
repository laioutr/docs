---
title: Assetr video streaming
description: With a video license, Assetr delivers a project's videos as adaptive streams. See the minutes of video delivered and stored against the license, download the monthly statement, and check how the videos are delivered.
seo:
  title: Video Streaming | Assetr | Cockpit
sitemap:
  loc: /cockpit/features/assetr-video-streaming
  lastmod: 2026-12-22
  changefreq: monthly
  priority: 0.8
docsSync:
  verified: 2026-12-22
  commit: eb0a3c824b2d
  sources:
    - apps/cockpit/src/plugins/videocdn/README.md
    - apps/cockpit/src/plugins/videocdn/manifest.json
    - apps/cockpit/messages/en.json
  entries:
    - assetr@2026-11-30#projects-with-a-video-licence-get-a-video-streaming-group-un
---

## Video Streaming

A product video on the home page, a how-to clip on every product page, a campaign film in a landing page: video traffic grows faster than anything else on a storefront. With a **video license**, Assetr delivers the project's videos as adaptive streams, and **Video Streaming** shows how many minutes of video the project delivers and stores against what the license includes.

Open it from the project sidebar under **Assetr → Video Streaming**. It has three pages: **Overview**, **Usage history** and **Settings**. Content Managers and above see them. A project without a video license does not have this group.

### How videos are delivered

Videos you upload to the Laioutr CDN library are encoded and delivered as **HLS** with adaptive bitrate: each viewer gets the quality their connection carries, up to the library's maximum resolution. In the library, a video that plays from the project's video library shows its **HLS URL** and **Thumbnail URL** among the file's facts, each with a copy button, so you can use the stream in a channel that brings its own player.

The license sets how many minutes of video the project may store and how many delivered minutes a month it includes. When the stored minutes reach the limit, a new video upload is refused; the upload that crosses the limit is still taken. Delivered minutes are counted and shown, but delivery never stops.

When a video license is added to a project, its video library is set up by itself. When the license ends, video uploads are switched off.

### Overview

The **Overview** shows this month against the license:

- **Delivered minutes this month**, of the minutes included, with the percentage, and from the third counted day a **Forecast for the month end**.
- **Plan**: the delivered minutes included per month and the stored minutes the license allows.
- **Traffic this month** in GB and the **Average bitrate**.
- **Stored minutes** of the limit, with the number of videos and their size.
- **Uploads this month**.
- A chart of **Delivered minutes per month**, with a line at the minutes included.

Delivered minutes are counted once a day from the delivery network's request log: every piece of video sent to a viewer counts its own length. The page says up to which day it has counted. A day whose log expired before it was counted is named as not counted.

The project's dashboard shows the same figures on its license card: the minutes stored of the limit and the minutes delivered this month of those included. A project with an individually agreed video tier also sees the extra blocks of minutes used so far.

### Usage history

**Usage history** shows the delivered minutes of the last twelve months, the stored minutes at each month's end, and the delivered minutes per day of the current month. **Statement** lists each month with its delivered, included and stored minutes and its number of videos; **Download CSV** downloads it.

### Settings

**Settings** shows how the videos are delivered. Nothing here is changed by hand.

| Setting | What it says |
| --- | --- |
| **Format** | HLS with adaptive bitrate. Each channel plays the stream with its own player. |
| **Maximum resolution** | The highest resolution the library encodes. Videos are delivered up to it. |
| **Encoding** | **Standard** is H.264, which every device plays. **Premium** adds a more efficient codec, so the same quality needs smaller files. |
| **Delivery network** | Managed by Laioutr: operated and monitored by Laioutr. |

The **Video library** card shows the project's library, its host and whether **Video uploads** are on.

### Related pages

- [Assetr](/cockpit/features/assetr)
- [Video CDN](/hosting/cdn/video-cdn)
- [Assetr product page](/offering/products/assetr)
