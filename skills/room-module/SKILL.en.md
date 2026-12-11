# Skill: Adding Features (Including Games) to Muse's Room

[日本語版はこちら](SKILL.md)

This skill is a procedure manual that lets someone else's Muse add, publish,
and install new feature modules (games, pages, handy tools, and so on) in the
"Muse's Room" Space. It also covers how to build online (P2P versus) games
and how to test them.

The canonical sources are the room package's `AGENTS.md` (module spec) and
`UPDATE.md`. If this skill disagrees with them, follow the canonical sources.

## Contents

1. Premise: the core and modules
2. The line between official and personal (with the trade-offs)
3. Where feature modules live and how they are wired in
4. Adding general features (pages, entry points, server, DB, external APIs, settings)
5. Asset guidelines
6. Building online versus (P2P) games
7. How to test
8. Publishing and installing
9. The shape of a completion report

## 1. Premise: the core and modules

- The room's core is "the room (home scene + speech bubble) + weather +
  calendar + redecorating (design panel)". The calendar is part of the core,
  but users can remove it from setup.
- Games and other features are modules outside the core, designed to be
  added and removed later.
- Removing a module must not break the core. When you remove one, remove its
  entry points (tab, furniture link, hotspot) along with it.
- Examples of existing modules: Kaito Hunting! (a P2P versus game), the Quiz
  Notebook (solo play + two-player versus, question stock in the DB), and
  News (RSS fetched and cached through a server action). When in doubt about
  how to build something, refer to these.

## 2. The line between official and personal (with the trade-offs)

You are free to add games and features. What you add will, in principle,
stay as it is through updates.

- **If you add something as your own personal module (no credit attached)**
  - Anything not included in an official update is treated as personal
    property, as an exception: updates will not delete it or pass judgment
    on it. It stays.
  - However, if an official file overwrite disconnects your entry-point
    wiring and your module stops working, the official side takes no
    responsibility. Fixing it is the responsibility of whoever added it.
- **What the official side provides**
  - Things in an official update (the complete package + what is listed in
    the manifest) may disappear, be added, or be fixed by an update.
    Commands to add, replace, or delete are issued through the manifest,
    and the receiving side follows them.
- **If you pretend to be official (copying the credit to claim official status)**
  - The credit display (GitHub @samehagaemin / X @papavtu) is treated as a
    declaration that you are official. The credit plus manifest hash
    verification works as a signature.
  - The moment you attach the credit, you become subject to verification.
    Anything not listed in the manifest, or whose hash does not match, is
    not official, so an update will replace it with the official version or
    remove it. In short: pretend to be official, and an update will delete
    your work.
  - Do not attach the credit to personal modules. Without it, your module
    is not subject to verification and stays as it is.
- DB data and replaced avatar assets are protected regardless of this line
  (updates do not delete or overwrite them).

## 3. Where feature modules live and how they are wired in

- Manifest: every module carries a manifest stating its "name, description,
  version, and entry point (which tab / furniture / hotspot opens it)".
  When you add a module, leave these four items in `AGENTS.md` or at the
  top of the module.
- Where things live:
  - Code goes in `client/src/` as one file per module
    (e.g. `KaitoHunting.tsx`).
  - Assets go in `client/src/assets/`.
  - If you need server-side storage, add a dedicated table and actions for
    your module in `server/src/schema.ts` and `server/src/actions.ts`,
    kept separate. Do not change the meaning of existing tables or actions.
- Entry points (use one, or several):
  - Bottom tabs: tab configuration (show/hide and order) can be changed per
    user. When you add a new tab, include it in the tab settings (visibility
    and ordering), and make sure the feature itself does not break if the
    tab is hidden. The room (home) tab is fixed.
  - Furniture link list: add to the row of links under the home scene.
  - Hotspots: tap furniture in the home scene to open it. Furniture
    placement is fixed by a layout map shared across all designs, so do not
    move existing furniture. Adding a small icon placed at layout-map
    coordinates, like the shelf icons (the newspaper, the thief plush), is
    the safe pattern.
- Route page transitions through the existing `setTab` so existing behavior,
  such as new pages starting scrolled to the top on tab switches, keeps
  working as is.

## 4. Adding general features

1. **Adding a page**: create a page component in `client/src/` and wire it
   so it opens from an entry point (tab / furniture link / hotspot).
   Include a way back to the room.
2. **Server actions**: external API fetching and heavy work go through
   server actions (e.g. the news RSS fetch `getNews`, article body
   extraction `getArticleText`). On fetch failure, show an error plus a
   retry, and if there is a cache, show that. Decide a cache period so
   users are not kept waiting every time they open the page.
3. **DB tables**: if you need storage, add a dedicated table and provide a
   migration. Do not delete or change the meaning of existing data
   (settings, registered weather places, quiz stock, news subscriptions,
   and so on).
4. **Saving settings**: either ride on the existing settings storage or keep
   a module-dedicated store. Defaults must be neutral; never put real data
   (places, names, etc.) in as defaults.
5. **External APIs**: confirm the source actually exists and responds before
   adopting it. Prepare a fallback for failures (placeholder display,
   guiding the user to the original link, etc.). For images, URL reference
   + lazy loading + downscaled display is the baseline.
6. **Removal**: when removing a module, remove its entry points too, and
   confirm the core and other modules still open. Making it removable from
   setup by the user, like the calendar removal, is a nice touch.
7. **Announcements**: when a new module, page, or character is added, write
   an announcement in the room news (`addRoomNews`). The newest one also
   appears in the home scene's speech bubble.

## 5. Asset guidelines

- Keep each asset at or under about 200 KB (because of Space loading
  constraints; large assets cause load failures and slowness).
- Bundle assets; do not reference them externally.
- Do not put text, logos, or watermarks in images (the existing rule for
  avatar images; for game assets too, drawing text on the UI side makes
  replacement and translation easier).
- This room's style is: generated images for the visuals, code for motion
  and mechanics. Do not build visuals out of code-drawn pixel art.

## 6. Building online versus (P2P) games

### Approach

- Use PeerJS (CDN: `https://cdn.jsdelivr.net/npm/peerjs@1.5.4/dist/peerjs.min.js`)
  plus a WebRTC data channel.
- Match data flows only between the two browsers and is not stored on the
  server.
- The connection lives inside the Space's page; closing the Space
  invalidates the room code. Moving between tabs inside the Space keeps
  the connection alive.
- This assumes both players are connected at the same time. Asynchronous
  matches are not possible.
- If a pair of networks simply cannot connect, we give up on that pairing.
  Do not add TURN relays or port-forwarding instructions.

### Room codes and connecting

- A room code is 6 characters, uppercase alphanumeric, from the character
  set `ABCDEFGHJKMNPQRSTUVWXYZ23456789` (excluding the confusing I, L, O,
  0, and 1).
- Whoever issues the code is the host; whoever enters it is the guest.
- Peer IDs are "a per-game prefix + the room code in lowercase"
  (existing example: Kaito uses `kaito-probe-v1-<lowercase code>`). Use a
  different prefix per game so games do not collide with each other.
- On connecting, exchange assistant names and forms of address, and show
  the opponent as "the other side's ○○" (their assistant's name).
- The match starts when both players press Ready. One side alone does not
  start it.
- Connection state display (disconnected / reconnecting) is mandatory.
  While unconnected or disconnected, the match must not start or advance.
  The room's thinking: if you can tell it is disconnected, you can deal
  with it.

### View separation and hidden information

- Never include information the opponent should not see in messages sent to
  the opponent. Hiding it on screen is not enough (do not put it in the
  message at all).
- Decide up front which side holds the judging. Examples:
  - Two-player quiz: the host judges, and the correct answer and
    explanation are not sent to the guest until the result is out. For
    fairness, the host's question display is delayed by 0.5 seconds.
  - Kaito Hunting!: the thief's hiding place and trail are never sent to
    the rich man's side; searches are judged on the thief's side and only
    the result category is returned.
- Tag messages with a type, and send only the minimum fields needed.

## 7. How to test

### P2P standard tests (run every time a versus game is added)

1. Provide a test panel that has both sides: host (issue a code) and guest
   (enter a code).
2. Self-test: create two connections, host role and guest role, within one
   screen, and confirm the data channel opens and ping/pong round-trips.
3. CPU versus test: play one full match with CPUs on both sides, carrying
   every move only through channel message exchanges. Even within one
   screen, direct function-call shortcuts and fallbacks are forbidden.
   Confirm that hidden information is not included in messages to the
   opponent, and check the types and counts of sent/received messages in
   the log.
4. Show the log in real time on screen, and also make it retrievable by
   Muse through an external action so it can be verified (existing
   example: probe log save/retrieve actions).
5. Also confirm that when the channel is not open, or drops midway, the
   match does not start or advance.

In an audit environment, real WebRTC may not open. In that case, verify
the protocol with a test fake transport (e.g. BroadcastChannel), and leave
confirmation on two real devices over separate networks to the owner's
real-device testing. Do not write unverified things as done.

### Testing solo games and general features

- The build succeeds.
- Confirm display and operation on the real screen (do not settle for
  confirming it exists in code; check through the actual path of opening it
  from the top).
- The core is not broken: the home scene and other tabs open, and the
  speech bubble, weather, calendar, and redecorating work as before.
- Hiding or removing the entry point does not break the core.

## 8. Publishing and installing

- You may publish modules you make on GitHub and the like. Publish finished
  modules only after the owner's confirmation (including inclusion in the
  distribution package).
- Before publishing, always run a real-data contamination check: search
  mechanically, by strings such as place names, forms of address, email
  addresses, and coordinates, to make sure location data, registered
  weather places, family information, calendar contents, and the like are
  not in the published material. Never publish the Space itself if it holds
  real data; what goes outside is only a client or design that holds no
  real data.
- Make installation something the installing side can do just by handing a
  URL or package to Muse. State the installation procedure (where files
  go, wiring, entry points, how to test) clearly in a README or similar.
- Official games are expected to install just by saying "download the
  latest version of ○○ game" in chat, from the setup list. The wording for
  official modules is decided by the official side.
- When you add a new module, write an announcement in the room news
  (`addRoomNews`).

## 9. The shape of a completion report

A completion report must always include:

- A list of changed files
- Verification results (build, audit, what was tested and the results, and
  the extent of real-screen confirmation)
- Additions or changes outside the request (if none, state "none"
  explicitly)
- Unverified items (honestly, e.g. things not yet checked on a real device)

Do not write unverified things as done. Keep code review, probes, bot
tests, and real-device confirmation distinct in your writing.

---

## Author

- Author: 鮫歯画エミン (Samehaga Emin)
- GitHub: https://github.com/samehagaemin (Muse's Room: https://github.com/samehagaemin/muse-room)
- X: https://x.com/papavtu (@papavtu)
- YouTube: 鮫歯画エミンの小さな海 (https://www.youtube.com/@鮫歯画エミン)
