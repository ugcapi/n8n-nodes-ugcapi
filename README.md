# Social media posting node for n8n by UGC API

**Post and schedule videos, slideshows and images to TikTok, Instagram, Facebook, YouTube, LinkedIn, Bluesky and Telegram from one n8n node.** Send a file once and [UGC API](https://ugcapi.dev) posts it to every connected account you choose, fitted to each platform, now or at a scheduled time. This community node calls the UGC API REST API (`https://ugcapi.dev/v1`) and returns its JSON responses.

## Installation

Install `n8n-nodes-ugcapi` from **Settings → Community nodes** in your n8n instance, or install the npm package in a self-hosted n8n installation. See the [n8n community nodes guide](https://docs.n8n.io/integrations/community-nodes/installation/).

## Authentication

1. Sign in at [ugcapi.dev/dashboard](https://ugcapi.dev/dashboard/). New accounts include 10 free posts; plans start at $19 a month with unlimited posts.
2. Create an API key under **API keys**. It starts with `ugc_live_` and is shown once.
3. In n8n, create a **UGC API** credential and paste the key. n8n checks it against `GET /v1/usage`.

Keys belong to your UGC API workspace and can post to its connected accounts and use its plan. Revoke a key in the dashboard at any time.

## Resources and operations

| Resource | Operation           | Request                             |
| -------- | ------------------- | ----------------------------------- |
| Account  | Create Connect Link | `POST /v1/accounts/connect`         |
| Account  | Disconnect          | `DELETE /v1/accounts/:id`           |
| Account  | Get Creator Info    | `GET /v1/accounts/:id/creator_info` |
| Account  | Get Many            | `GET /v1/accounts`                  |
| Campaign | Cancel              | `DELETE /v1/campaigns/:id`          |
| Campaign | Create              | `POST /v1/campaigns`                |
| Campaign | Get                 | `GET /v1/campaigns/:id`             |
| Campaign | Get Many            | `GET /v1/campaigns`                 |
| Media    | Upload              | `POST /v1/media`                    |
| Post     | Cancel              | `DELETE /v1/posts/:id`              |
| Post     | Create              | `POST /v1/posts`                    |
| Post     | Get                 | `GET /v1/posts/:id`                 |
| Post     | Get Many            | `GET /v1/posts`                     |
| Post     | Retry               | `POST /v1/posts/:id/retry`          |
| Report   | Get Stats           | `GET /v1/stats`                     |
| Report   | Get Usage           | `GET /v1/usage`                     |

- **Post → Create** takes the accounts (picked from a list of your connected accounts), a format (video, slideshow or image), media URLs and a caption. Additional fields set a scheduled time, your own external ID and the options of each platform (see below). A video becomes a TikTok video, an Instagram Reel, a Facebook Reel and a YouTube Short; a slideshow becomes a TikTok photo post, an Instagram carousel, a Facebook photo post and a Short with music. LinkedIn, Bluesky and Telegram accounts get the same media as a native post.
- **Campaign → Create** spreads a JSON array of posts over accounts on a cadence (posts per day, every N days, local times and timezone). Turn on **Preview Only** to get the planned schedule and the credits it needs without creating anything.
- **Media → Upload** takes a file from an input binary field (MP4 or MOV video, JPEG, PNG or WebP image, up to 300 MB) and returns a URL to use in Post → Create.
- **Account → Create Connect Link** returns a link a creator opens to connect their TikTok, Instagram, Facebook Page, YouTube, LinkedIn, Bluesky or Telegram account. Store your own **External ID** on it to find the account later.
- **Account → Get Creator Info** returns the TikTok nickname and the privacy levels the creator allows. TikTok asks apps to show these before posting.

## Options per platform

| Platform  | Additional fields in Post → Create                                                                                     |
| --------- | ---------------------------------------------------------------------------------------------------------------------- |
| TikTok    | Privacy, title, comments, duets, stitches, draft, auto music, slideshow as video, AI, brand and branded-content labels |
| Instagram | Trial Reel, collaborators, cover, alt text, grid, Story and Story slides, slideshow as Reel, AI label                  |
| Facebook  | Story and Story slides, slideshow as Reel, AI label                                                                    |
| YouTube   | Title, privacy, tags, notify subscribers, made for kids, AI label                                                      |
| LinkedIn  | Visibility, video title, alt text                                                                                      |
| Bluesky   | Alt text, languages                                                                                                    |
| Telegram  | Send without a notification                                                                                            |
| Slideshow | Music and seconds per slide when a slideshow is posted as a video                                                      |

Every field is optional. In a campaign, set the same options per post in the JSON. See [formats and options](https://ugcapi.dev/docs/formats-and-options/).

## Workflow behavior

- Each input item produces its results as output items linked to that input. **Get Many** operations return one item per account, post or campaign.
- **Get Many** offers **Return All** or a **Limit** (default 50). The node follows the API's pages itself; there are no cursor fields to manage.
- Plans include unlimited posts. Without a plan, each published result uses one of your free posts, and failed or cancelled results are refunded. When none are left, the API returns HTTP 402.
- Errors show the API's error code and message (for example `HTTP 402 insufficient_credits`) and never include the API key or request headers. Failed requests stop the workflow unless **Continue On Fail** is on.
- Requests go only to `https://ugcapi.dev`, encode identifiers, and do not follow redirects.

Platform rules still apply: each network enforces its own limits, and Instagram requires a Business or Creator account.

## Example

`examples/schedule-post.json` checks your credits, then schedules a video to the accounts you pick for tomorrow. Import it with **Import from File** and pick your accounts.

## Ideas for workflows

- Post every new video from Google Drive, Airtable or an AI video tool to all your accounts.
- Turn a folder of slides into TikTok photo posts, Instagram carousels and YouTube Shorts.
- Plan a week of UGC with **Preview Only**, send it to Slack for approval, then create the campaign.

More in the [n8n and Make guide](https://ugcapi.dev/guides/ugc-api-for-n8n-and-make/).

## Compatibility

Built with `@n8n/node-cli` 0.51.4 for n8n 1.x (`n8nNodesApiVersion` 1). Tested with Node.js 22 and 24.

## Version history

- **1.1.0:** Facebook Pages, YouTube, LinkedIn, Bluesky and Telegram in connect links, filters and options; Instagram trial Reels, collaborators, covers and alt text; slideshows as videos.
- **1.0.0:** First release.

## Development and support

Run `npm ci --ignore-scripts`, `npm test` and `npm run review` to build, run the runtime tests, and check formatting, the official n8n linter (zero warnings) and the n8n community package scanner on source and compiled code.

- Source: [ugcapi/n8n-nodes-ugcapi](https://github.com/ugcapi/n8n-nodes-ugcapi) · [Issues](https://github.com/ugcapi/n8n-nodes-ugcapi/issues)
- More ways to connect: [MCP server](https://github.com/ugcapi/mcp-server) · [Claude plugin](https://github.com/ugcapi/plugin) · [Agent skill](https://github.com/ugcapi/agent-skill)
- API docs: [ugcapi.dev/docs](https://ugcapi.dev/docs/quickstart/) · [Privacy](https://ugcapi.dev/privacy/) · Support: hello@ugcapi.dev

MIT license.
