# Kuno Banner

**ENGLISH** | [ESPAÑOL](README.es.md)

Maintained by Criptonautas. Not affiliated with or endorsed by Discourse (Civilized Discourse Construction Kit, Inc.).

A dismissable homepage banner that changes every day, showing either a forum topic (from a
chosen tag or category) or an external [Kuno](https://codeberg.org/nebras/kuno) Monero fundraiser
the community supports. Built for the
[Horizon](https://meta.discourse.org/t/horizon-theme/360486) theme.

## What it does

- **One item a day, alternating.** Even days a topic (`kuno_tag` or `kuno_categories`,
  oldest first, each once), odd days a `supported_kunos` URL; each group steps through
  its own list. With only one kind, that kind shows every day. Everyone sees the same
  item on the same UTC day.
- **Image left, text right.** The featured image on the left (the `system` avatar
  when there is none); on the right, the title line styled like Horizon's topic card
  titles and up to two lines of description. Padding, a neutral background
  one step off the topic cards', their border and hover.
- **Title line:** `[KUNO]` and the title of the topic or of the Kuno page. A Kuno
  without a preview (signed-out visitors) shows `kuno_banner.supporting` instead, with
  its URL as description. Both texts are editable in the component's translations.
- **Topics:** discourse-ai's gist as description when the viewer can see gists, the
  excerpt otherwise, emoji drawn as in topic lists. No topic image: the category's
  background, then its logo, then the site's opengraph image. Built from the topic
  list, so everyone sees it. A topic that carries a Monero campaign (set by
  discourse-kuno-nautas) also shows the XMR raised and, with a goal, the goal,
  percentage and a progress bar.
- **Supported Kunos:** image, title and description taken from Discourse's onebox of the
  Kuno page, for signed-in members. Opens in a new tab.
  Only `https://` URLs are kept.
- **The whole card is clickable**, like Horizon's topic cards; only the close button
  sits above the link.
- **Dismissable.** The close button hides the banner in that browser until the next
  day's item. Works for signed-out visitors too.
- **Homepage only**, above the topic list and as wide as Horizon's topic cards. With a
  custom homepage (`/custom`, e.g. Custom Home Nautas) it shows there, right after the
  hero, and on the first `top_menu` list. Closing it in one place closes it in the
  other. Nothing renders when the pool is empty.

## Settings

| Setting | Default | |
|---|---|---|
| `kuno_tag` | `kuno` | Tag whose topics join the rotation. Empty to show only supported Kunos. |
| `kuno_categories` | empty | Categories whose topics join the rotation. Their About topic is left out. |
| `supported_kunos` | empty | External Kuno fundraiser URLs. |

The banner text lives in the component's translations (`kuno_banner.supporting`).

## Limits

- **Kuno previews need a session.** Discourse's `/onebox` endpoint requires login, so
  signed-out visitors see a supported Kuno's URL only.
- **No live data for external Kunos.** Kuno publishes no API or feed: a supported
  Kuno's fundraising progress never shows. Only community topics with a campaign
  draw a bar.
- **Private topics stay private.** Topics are read from the tag and category lists as the viewer,
  so visitors who can't see a topic don't get it in their rotation, and their day's
  pick can differ.

## Install

**Admin → Appearance → Themes & components → Install**, from this repository's URL, then
add it to Horizon.

## Development

`pnpm install && pnpm lint`. CI also runs the QUnit tests in `test/` and the core
features spec. Contributor notes are in [AGENTS.md](AGENTS.md).

## License

MIT. See [LICENSE](LICENSE).

Text of this README under [CC BY-NC-SA 4.0](CC-BY-NC-SA-4.0.txt).
