# Torn third-party software and conduct rulebook (consolidated)

Built from the 61 entries in `rulebook.json` (exported 2026-10-30). The entries are reorganised
around **what kind of behaviour** a rule covers, not which tool prompted the ruling. Named tools
appear only as examples.

How to read it:

- **Rule** text is what staff have said, reworded and combined.
- **Clarification** text is the editor's reading of how the rulings fit together, written to fill
  gaps the official wording leaves. It is interpretation, not a staff quote, and it is labelled
  that way.
- `[#nnn]` points to the source entry IDs, so every statement can be traced to its staff posts.

---

## Part 1 — The three tests every tool must pass

Nearly every software ruling comes down to three questions. A tool is legal only if it passes
**all three**. A pass on one never makes up for a fail on another. [#607]

| Test | Asks | Short form |
| --- | --- | --- |
| **1. Data** | Where does the tool get its information? | API, or the page you are actively viewing |
| **2. Requests** | What does the tool send to Torn's servers? | API calls, or requests you manually trigger |
| **3. Actions** | Who does the playing? | One manual input = one action |

The official wording these come from (2017, restated 2025): software is allowed "only if it uses
data from our API or a page you have loaded manually and are currently viewing", and may not make
additional non-API requests, scrape pages you aren't viewing, or automate actions. [#607]

### 1.1 Data: the API, or the page you are actively viewing

**Rule.** A tool may read data from:

- **The official API**, from any page, at any time, within rate limits. Making API calls while
  you are on some other page (a profile, for example) is fine. [#641, #598, #607]
- **The page you are actively viewing**, including everything that page has already loaded or
  receives while you view it. [#607, #668]

**Rule — what "actively viewing" means** (defined 2026-01-26, tightened 2026-06-29). A page is
actively viewed only while it is:

- in the foreground and visible (not a background tab, minimised window or hidden frame);
- the one page that has focus at browser/device level (`document.hasFocus()`); a tool may not
  force or fake focus on several pages at once;
- being interacted with by a player who is **physically present** at the device. [#607]

So none of these count as viewing:

- background tabs, minimised windows, or a page left open while you're away or offline [#607]
- Torn pages embedded in an iframe on another site [#643]
- extra market pages, item listings or websocket channels opened or subscribed to by the tool
  rather than by you [#652, #607]

**Rule — passive reading of the viewed page is fine.** Reading the DOM, the responses to requests
the page itself makes (XHR/fetch, including POST responses) and the websocket messages for that
page is all allowed. [#668, #607] Monitoring **one** websocket on the page you're viewing is legal.
Using the same method to watch dozens of item feeds you aren't viewing is illegal, and that's what
the 2026 mug-bot bans were for. [#607, #721]

**Rule — what counts as scraping** (defined 2026-01-26). Scraping is extracting data from a page
in order to send it to another system or page, draw attention to that page or another, or
generate alerts or notifications of any kind. It's allowed only on the one page you are actively
viewing, which covers a script noting your inventory as you click through your Items pages.
Changing how a page looks, without extra non-API requests and without mainly drawing attention to
it, isn't scraping. [#607]

**Rule — data that leaks through a bug is off limits,** even if the page delivers it to you
passively. Capturing finished auction prices that leak when you click the hammer is exploiting a
bug, not legitimate data collection. [#646]

> **Clarification.** The API is never the problem. Every data ruling in this book that went
> against a tool was about a non-API source. If you're unsure whether a page counts as "viewed",
> ask: *is a player looking at this exact page right now, and did they open it themselves?* If
> not, get the data from the API or do without it.

> **Clarification — background updates.** A script that keeps processing on a tab after it loses
> focus breaks the rule even if it does very little. The 2026-10-08 review of a popular tool found
> background updates that also triggered outbound requests, and required the developer to gate both
> on visibility. Developers should check `document.hasFocus()` / `visibilitychange` before they
> read the page or send anything. [#607]

### 1.2 Requests: no non-API requests you didn't trigger

**Rule.** Apart from API calls, a tool may not send any request to Torn that you didn't manually
trigger. "If the software you're using makes non-API requests that are not manually triggered by
you, it is not allowed and can be tracked." [#607]

This covers:

| Behaviour | Ruling |
| --- | --- |
| Auto-refreshing a page on a timer or trigger | Disallowed. A refresh fired by **one manual click** is fine. Refreshing by hand, even repeatedly to catch a target landing, is fine. [#604] |
| Moving between pages automatically (market pages, result pages) | Disallowed [#652] |
| Opening or loading pages you didn't ask for (pages loaded for you, iframes) | Disallowed [#636, #643] |
| Sending requests straight to game endpoints, e.g. buying by listing ID | Disallowed [#645] |
| Doing from one page what Torn only offers on another, e.g. switching your loadout from the attack page | Disallowed: the requests belong to a page you aren't viewing [#678] |
| Scraping logs or pages to export them (e.g. faction attack logs) | Disallowed. Building the same report from the API is fine. [#716] |
| Requests made by hardware or driver software (gaming-mouse macros) | Disallowed: the device is making requests you didn't trigger [#607] |

> **Clarification.** "Manually triggered" means a person made a deliberate input for **that**
> request. A request that comes from a timer, a condition ("when X appears"), a loop, or as a side
> effect of some other click is not manually triggered.

### 1.3 Actions: one manual input = one action

**Rule.** A tool may make an action **easier or faster to do by hand**, but it may never do the
action for you. Each deliberate input (click, tap, keypress) may produce **exactly one** in-game
action. [#710, #607]

**Allowed**

- Keyboard shortcuts and hotkeys that fire one button each, including through `.click()` [#710]
- One-click interfaces that put the button you need in front of you, such as one-click jail
  busting, quick-swap buttons for temporary items where Torn already offers the swap, or links
  straight to a pre-filled page [#658, #678, #653, #685]
- Removing or skipping **confirmation dialogs**, as long as you still make the action click
  yourself [#618]
- Visual help that tells you **when** to act: highlights, timers, alerts (see 1.5) [#610, #651]

**Disallowed**

- **Auto-clickers and macros** of any kind, even ones you start yourself; starting the automation
  by hand doesn't make what follows manual [#607]
- **Triggered or timed actions.** Acting automatically when a condition is met: busting as soon as
  someone is jailed, buying as soon as an underpriced listing appears, attacking as soon as a target
  lands [#658, #645, #607]
- **Unattended actions,** such as depositing to the vault or company bank, paying property
  upkeep, or keeping a company stocked [#636, #631, #654]
- **Repeated actions,** such as casino auto-spins, or several purchases within the same second [#690,
  #645]
- **Exploiting timing gaps with automation,** e.g. bots that bet in the window before bookie odds
  update [#629]
- **Shipping disabled illegal features.** An illegal feature in a released script is a violation
  even if it's off by default and the user has to turn it on (Jail Scores v2.0, 2025). [#658]

> **Clarification — "faster" and "automatic" are different things.** Staff accept that legal
> one-click tools let the quickest human win, and call that "natural competition". [#658] What
> crosses the line is taking the human out: the tool decides the timing, repeats the input, or acts
> on something you didn't do. When a feature "saves a click", ask whether it saves you
> *navigating* to the button (fine) or saves you *pressing* it (not fine).

> **Clarification — suppressing a prompt vs. completing an action.** Removing a confirmation box
> is allowed because you still press the button that does the action. A "quick" button that
> carries out the action that would have followed the prompt is not. [#618]

### 1.4 Interface and display changes

**Rule.** Purely client-side changes to the page you're viewing are allowed, provided the tool
also passes all three tests: moving or restyling elements (e.g. where the clock sits), hiding
things, highlighting items, adding extra information, adding settings screens, and building
links or URLs that open a page in a particular state. [#634, #610, #686, #653, #685, #607]

Changing your own browser settings or flags is allowed. [#691]

Some examples staff have approved: configurable defend settings per loadout in an extension [#686];
links that open the OC Pay Day page with a custom split [#653]; custom race start times set by
script or by URL [#685]; highlighting Easter eggs and city items on the page [#610].

> **Note — game-side countermeasures.** A tool can be legal and still put you at a disadvantage.
> During egg hunts, staff have said that using highlighters can automatically lower your spawn
> chance or show you decoy eggs. That's balancing, not a ban. [#610]

### 1.5 Alerts, trackers and notifications

**Rule.** Tools that **tell** you something are allowed when the information comes from the API
(or from the page you're viewing). Any action you take afterwards must be manual. [#607, #651,
#650, #673]

Examples staff have approved: alerts when a player leaves hospital or changes status;
casino-refill tracking; market sale alerts and the mug bots built on them; stock alerts on API
data (which run on the API's 15-minute delay). [#651, #650, #607, #673, #627]

> **Clarification.** An alert is legal or not depending on where its data comes from, not what
> it's about. A mug bot built on API data is legal. [#673] The same alert built on item-market
> websockets for pages you aren't viewing is the illegal mug bot from 2026. [#721] Feeding alerts
> with data that was collected or sold without the key owners' consent also makes them illegal
> (see 2.3). [#597]

### 1.6 CAPTCHAs

**Rule.** Solving, skipping or evading CAPTCHA protection with software is never allowed. Staff
said there is "no scenario" where it is. [#625]

---

## Part 2 — API keys and API data

### 2.1 What the API is for

**Rule.** The API exists so that everyone can get the same data legally, which removes any reason
to scrape. Staff have said they won't weaken it with delays or restricted data, because that would
push people back to scraping. [#621] Players are encouraged to build apps, extensions, bots and
off-site services on it, including ones on other platforms (e.g. Discord bots) and paid services
that are about Torn. [#598]

### 2.2 Rate limits

**Rule.** Keeping request rates sensible is the developer's job. Tools should limit their own
users. If server load suffers, staff will impose per-user hard limits. [#630] Every endpoint counts
toward the limit, including Events (since 2023-04-25), and tools have to account for that. [#628]

**Rule.** Buying other players' API keys to get around request limits is disallowed, and falls under
the enticement rules. [#663]

### 2.3 Looking after keys and the data they return

**Rule.** If you accept another player's key, you hold it in trust:

- **Security.** Keep keys and the data they return secure and confidential, to the standard in the
  API documentation. [#597]
- **Informed, specific consent.** Tell users clearly, **when they give you the key**, what it will
  be used for. If the key will power something that earns you money, such as a mug bot, that has
  to be explicit. [#597]
- **No change of purpose.** Data collected for one service can't be moved into a different or
  later service the users never agreed to. [#597]
- **No passing on or selling,** even of data that's public through the API. Selling aggregated
  public data is disallowed, and so is supplying data to someone else who builds the prohibited
  tool. "It wasn't technically me who ran it" isn't a defence. [#597, #661]

Staff can ban an application from the API instantly, and have removed a non-compliant service from
Torn altogether. [#597]

**Rule.** Phishing for, stealing, or tricking players into giving up API keys is disallowed. [#664]
A key that has been reset is dead and can't be used to collect anything, so resetting your key
fully revokes access. [#698]

> **Clarification.** "Public" describes who can *view* the data. It doesn't give anyone a right to
> collect it in bulk, move it elsewhere or sell it. Treat every key-derived dataset as on loan, for
> the purpose the owner agreed to.

### 2.4 Re-posting and sharing data

**Rule.** No one has exclusive rights to post data about banned (fedded) accounts. Anyone may
publish it. [#669]

---

## Part 3 — Disclosure, malice and privacy

**Rule — disclose everything.** Releasing software with malicious **or undisclosed** abilities is
forbidden (rule added 2019). A release post that doesn't disclose all features has to be taken down,
even if every feature is legal. [#609, #597]

**Rule — obfuscated code counts against disclosure.** Staff prefer that scripts aren't obfuscated,
so they can check nothing undisclosed is hidden, and reserve the right to remove obfuscated
scripts under the disclosure rule. Minified or compiled code isn't obfuscated. [#607]

**Rule — no malicious tools or impersonation.** Scripts built purely to harm, or to impersonate
other players, are disallowed. Carrying on after a staff warning has led to federal jail. [#609]

**Rule — don't collect other players' IP addresses or locations.** This covers tracking pixels in
mail, "flag counters" and IP trackers in profiles or signatures, and map widgets that place users
by IP. Plain view counters are fine. [#676, #693, #675]

**Rule — no autoplaying media** in profiles or signatures. Staff will remove it. [#694]

> **Clarification.** These rules protect the people who **look at** your content or **install**
> your tool. Taking anything from them they didn't knowingly agree to give (their IP, their
> location, data from their key, actions taken in their name) is the shared line across #597,
> #609, #675, #676 and #693.

---

## Part 4 — Who is responsible, and how it's enforced

**Rule — script moderators review tools, but don't guarantee them.** Torn has two script
moderators, IceBlueFire and Velthir, who review userscripts on request and give feedback on what
is and isn't allowed. Ask them before releasing anything you're unsure of. Staff keep no list of
approved scripts, because an approved script can later be edited into something else, and
third-party software stays outside their control: they can't take it down or block it. [#616]

**Rule — a review or approval isn't a licence.** Reviewers are people and can get it wrong. A staff
member's approval, whether given by mistake or on purpose, doesn't override the rules or their
commonly understood spirit, and it covers the script as it was reviewed, not later versions.
[#616] Asking staff and then ignoring what they said is a violation in itself. [#638]

**Rule — the user is responsible too.** Running an illegal script someone else wrote is still
illegal. [#607] Popularity doesn't mean compliance: well-known tools have been found with minor
violations and told to fix them, and staff won't review every update for you. [#616]

**Rule — not understanding your own code is no excuse.** Neither ignorance nor "vibe coding"
counts. If you can't check that a script is compliant, don't release or use it. [#616]

**Rule — the default for grey areas.** Tools that automate gameplay, simulate inputs, or collect
data from pages you aren't actively viewing "should be assumed not permitted unless explicitly
cleared". [#607]

**How enforcement works in practice** [#607, #616, #674, #721]

- Minor, harmless technical breaches (e.g. chat highlighters that run on unfocused pages) are
  normally dealt with by asking the developer for a fix, not by banning users. [#607, #616]
- Deliberate automation or scraping for gain gets long or permanent bans. People who knowingly
  benefited (by buying or using the output) can also be punished, usually less harshly than the
  people running it. [#607, #721]
- When staff announce that something is now being tracked, that's a notice, not a warning period.
  Whatever was illegal before the announcement was illegal all along. [#721]
- **Proceeds of rule-breaking** can be removed wherever they end up, as with chargebacks and
  middleman scams. Money that was earned legitimately isn't touched, even if a rule breaker sent
  it. Recipients are reviewed case by case. Receiving something small, once, without knowing
  where it came from usually isn't a violation. Benefiting for a long time without asking
  questions can count as abetting. [#674]
- Staff sometimes deal with heavy but legal tools (e.g. fast-attack assist scripts) through
  infrastructure such as rate limits rather than bans. That doesn't make an illegal tool legal.
  [#613, #630]

---

## Part 5 — Accounts, real-world value and conduct

These aren't software rules, but they were in the export and they set out related lines.

### 5.1 Accounts

**Rule.** One person, one account. You may not own, register **or have access to** any other
account, for any reason. [#695]

**Rule.** Partners, family and friends may deal with each other like any other players, giving
items and money included, as long as each is a separate person using only their own account. Logging
into each other's accounts is account sharing. [#696]

### 5.2 Exchanging value

| Exchange | Ruling |
| --- | --- |
| Torn cash/assets for a **Torn-related** digital good or service (graphics, bots, spreadsheets, tools) | Allowed [#683] |
| **Real money** for anything to do with Torn: graphics, tools, apps, bots, or someone playing for you | Disallowed, as Real Money Trading (RMT), Torn's first rule [#682, #681, #683, #703] |
| Torn cash/assets for **external** value: real money, real-world services, items in other games | Disallowed [#683, #599] |
| Buy-ins to off-site, player-run **casinos, bookies or raffles** on non-Torn content (slots, dice, cards, sports, chess challenges for a stake) | Disallowed (2026) [#599] |
| Giveaways, and raffles held on the forums or inside Torn (faction forums, newsletters, company raffles) | Allowed, under normal forum rules [#599] |
| Ad agency services | Disallowed since the April 2024 rule changes [#600] |

> **Clarification.** The test is **what's being bought, and what with**. Torn currency buying
> Torn-related things stays inside the game and is fine. As soon as either side of the trade is
> outside Torn (real money, or an external service, game or gamble), it's prohibited. Being
> "verifiable" or "provably fair" doesn't change that. [#599]

### 5.3 Ordinary gameplay

- Attacking and placing bounties are normal game mechanics, not harassment. [#702]
- Teaming up at poker isn't against the rules, and staff don't consider it enforceable. [#701]

### 5.4 Community events

**Rule.** AI-generated art can't be entered (disqualification from Community Events for the
foreseeable future). AI voices or bots can't read or sing entries (a one-year Community Events
ban). [#719, #623]

> **Note.** Each event's own rules come first: some later events allowed minimal use of AI filters,
> and at least one invited AI entries. Check the event post.
