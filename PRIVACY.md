# Privacy and connection details

## Connection and sharing

Character sharing, item sharing, extended progress sharing and WOM sharing start disabled. Sign In explicitly authorizes the ChatGPT connection; there is no separate master request checkbox. A connected client can refresh the model list and renew its token when needed. Questions are sent when you submit a message. Signing out or disabling Buddy cancels requests.

## OpenAI

Sign-in opens auth.openai.com in your system browser and requests identity and ChatGPT plan-use permissions. A temporary callback listener binds only to IPv4 127.0.0.1, validates random state, and closes after completion or a three-minute timeout. The plugin uses PKCE and validates the returned ID token's signature, issuer, audience, expiry and nonce. It retains your account/client registration and shows connection status in the menu. This initial version supports one saved account/workspace registration.

When you send a question, your text, relevant chat history or its summary, system instructions, and any permitted look-up results are sent directly to api.openai.com using your ChatGPT authorization. Long-chat summaries also consume plan usage. Requests never pass through a project-operated server. Your IP address is visible to each service you contact.

## Optional game information

Share character overview permits character name, account type, levels, quest progress and, when requested, Slayer and achievement-diary data. Share bank, inventory & gear permits equipment, inventory and the last observed bank contents with prices. Both settings start off. Each look-up is listed with the corresponding reply. Character and item access require being logged in to the game. No game-login credentials are read or transmitted by this plugin.

## Extended progress and Wise Old Man

**Share achievements & collections** permits on-demand skills/XP, quest states, combat achievements, collection totals/section flags and observed obtained items, prayer/Slayer unlocks, and selected currencies to go to OpenAI. Data is read on the client thread. Collection items are passively observed only while Buddy and extended sharing are enabled, kept in memory, and cleared on account transitions, opt-out or shutdown. Validated opened-page snapshots include obtained and missing items, quantities, page names and observation times. Counts must agree with the grid before accepting a page; house adventure-log views are excluded. Collection coverage is partial; unvisited items remain unknown. No game input or UI navigation is generated to collect it.

**Use Wise Old Man history** permits your current logged-in character name and IP address to go to api.wiseoldman.net, and results to OpenAI as context. Available data includes public skill/boss/activity statistics, XP gains, achievements/progress, records, public competition/group membership and name changes. No other player can be selected by a model tool. Calls are read-only GET requests: Buddy never creates tracking, refreshes a profile or uploads your local progress to WOM. WOM data may already be public and may be stale, missing or unranked. WOM's privacy policy applies.

WOM requests use no OpenAI authorization, cookies or API keys; redirects are disabled. Responses are bounded and cached in memory for up to two minutes (32 entries maximum). Uncached requests are spaced at least 3.1 seconds apart; rate-limit responses impose a one-minute cooldown. Turning WOM sharing off, signing out, account transitions or shutdown cancels in-flight calls and clears the cache. Queued calls and result delivery recheck account identity and opt-in. Neither game progress nor WOM responses are independently written to disk, but information already used in saved chats remains in chat history. Turning sharing off cannot retract data already sent or remove it from existing chat messages; start a fresh chat to exclude prior shared context.

## OSRS Wiki

Automatic Wiki lookups are disabled pending clarification of the Wiki’s generative AI policy. Existing conversations may still contain Wiki material and attribution. Continuing an older chat can send that history to OpenAI. GE prices use RuneLite’s price data.

## Local storage and sign-in

Data lives under .runelite/plugin-data/osrs-ai-buddy. Conversations are always saved automatically in formatted chats.json, with no history toggle. Readable copies in conversations/ contain one Markdown transcript per chat and an index; they include saved messages, shared context, lookup labels and summaries. Clear/Delete and rename update these generated copies. They are local and not automatically uploaded; editing them does not change restored chats. Use Clear or Delete in Buddy to remove conversation contents/history; do not edit the file while RuneLite is using it. The chatgpt subdirectory stores registration.json: the persistent random host ID and account registration metadata (client ID, subject and email when available). Data reads and writes go through RuneLite’s scoped Filepath API. Quick access buttons open only the online guide and public GitHub pages. Buddy does not open local files, folders or programs. The GitHub action opens the public repository in the browser; the Buy Me A Coffee footer opens the public GitHub Sponsors page only when clicked. No payment or financial details are collected by the plugin. Atomic replacement and a process lock prevent concurrent registration writers.

ChatGPT tokens stay in memory while Buddy is enabled. Sign in again after restarting RuneLite or re-enabling the plugin. Only non-secret registration metadata is saved for reuse. On successful startup, Buddy rewrites the registration file without legacy session fields.

Sign out cancels requests, attempts remote revocation and clears local credentials. If revocation cannot be confirmed, disconnect the app in ChatGPT settings.

OSRS AI Buddy uses its own storage and does not migrate credentials or account data from AI Chat. OpenAI's and the Wiki's privacy policies apply to their services.

Unsent drafts stay out of saved history. Empty automatically named legacy placeholders are pruned; chats containing messages are preserved. The app-generated Getting Started file is refreshed from the bundled guide when opened.
