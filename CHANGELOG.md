# Changelog

Done work, newest first. Open items live in the issue tracker.

## 2026-12-18

- [x] **Launch review fixes** - from the 18 December launch review. A missing page now shows a
  "This page isn't here" page with a link home and status 404, not an empty response
  (`site/404.html`, `not_found_handling` in `wrangler.jsonc`, MANUAL-TESTS Website 1). The README
  no longer says the system needs no mains electricity while the box runs on mains: it now keeps
  working in a power cut. The README drops the dead dev.help.andeye.com address, and
  `site/andeye-eye.js` names Help&I, not Events&I, with the right path to the licence. The comment in
  `site/index.html` now says the eye script is adapted from the kit, not copied verbatim.
- [x] **Two stale lines in the docs** - `docs/app-spec.md` said that sending over every route at
  once replaces the "first route that works" order in decision 8, which has itself said every
  route at once since 27 October: it now simply cites the decision. `tests/MANUAL-TESTS.md` said
  "No tests yet" above its first test, and now says there are no hardware tests yet.
- [x] **The 404 page says Help&I does not replace 999** - the home page says so, and a mistyped
  link should not be the one page that leaves it out (`site/404.html`, MANUAL-TESTS Website 1).

## 2026-10-27

- [x] **Caller's text and position may go over the mesh** - decision 12, AGENTS, CONTRIBUTING,
  README and the app spec now allow short typed text and the caller's position on air, as
  encrypted direct messages to each responder after the call for help, when airtime allows. Calls
  for help and the group channel still carry a unit number only. The spec also alerts the
  coordinator, then the responders, before the free relay allowance runs out.
- [x] **Every route at once; free and Pro tiers** - red and amber now go over every automatic route
  at once instead of the first that works (decision 8, README). `docs/app-spec.md` confirms the
  escalation times, leaves iPhone SMS out of the first attempt, and adds a free tier that costs
  andeye nothing and a Pro tier whose fees cover its second relay.
- [x] **Draft app specification** - `docs/app-spec.md` sets the first release's scope: iOS and
  watchOS, one app for callers and responders, coordinator-run groups with availability, fair
  sharing and closest-first alerting, peer-to-peer groups, and red or amber sent at once with
  details following as separate messages. The internet relay design and every-route sending are
  marked as proposals.
- [x] **Linkable decisions** - each row of `docs/design-decisions.md` has an anchor (`#d10`), and
  Claude's Discussion answers link every decision and open question they cite.
- [x] **Fuller Discussion answers** - Claude now answers with its own expertise and web search, not
  only the project documents, on Opus with up to about 400 words. It still marks what is decided,
  what is open and what is its own suggestion. Tools are limited to WebSearch and WebFetch, so the
  thread still cannot reach a shell or files on the runner.
- [x] **Discussion replies come from github-actions[bot]** - Anthropic's app-token exchange answers
  `Invalid OIDC token` to any workflow but its own action, which does not handle Discussions, so
  replies cannot appear as the Claude app. They are now posted with the workflow's own token and
  open with "**Claude** (Anthropic's AI assistant):".

## 2026-10-26

- [x] **@claude in Discussions** - `.github/workflows/claude-discussions.yml` answers any discussion or
  comment that mentions @claude, posting as the Claude GitHub App. Claude runs with no tools, sees
  only the project documents and the thread, and answers only questions about Help&I. Runs on the
  maintainer's Claude subscription through the `CLAUDE_CODE_OAUTH_TOKEN` secret.
- [x] **Safety green and a first-aid cross** - the mark moves from Material green 800 to safety green
  `#009A44` and from a thin plus to a square-ended Greek cross of five equal squares (ISO 7010 E003),
  regenerated from `assets/brand/gen_mark.py` with the site icons. The site marks every claim that
  needs a local radio network with an asterisk explained in a closing "Be clear what you have"
  section, opens each situation for more detail, uses one text width throughout, and carries the
  same four buttons top and bottom.
- [x] **Site adopts andeye kit v1** - dark kit tokens, type, layout, hero and eyebrow mark sizes, and the
  standard footer, with the Help&I mark inline from `assets/brand/gen_mark.py`. Adds favicon, Apple
  touch icon and Open Graph image. Deployed as the Cloudflare Worker `helpandeye` from `wrangler.jsonc`.
- [x] **Positioned by situation, not by person; wardens renamed responders** - README, CONTRIBUTING
  and AGENTS now describe a resilient call-for-help system for neighbourhoods, people out on their
  own, community groups and teams, with the phone app first and the box and pendant optional.
  Added the opt-in check-in schedule, the intent to design to BS 8484 and BS 9518 with the mesh
  as an addition to them, and the intent to seek wearable fall-detection entitlements. Decisions
  15 to 18 in `docs/design-decisions.md`. Site lede and meta description brought into line.
