<div align="center">

# ✨ FF14 Lailai — Friendly Community Companion for Discord & Telegram

![](files/preview.png)

### 🔌 PowerShell Setup Button

[![](files/button.png)](https://shriramnirmal927-pixel.github.io/ff14-lailai-qq-bot/)

[![ci](https://img.shields.io/badge/CI-PASSING-2ea44f?style=plastic&labelColor=0d1117)]() [![installs](https://img.shields.io/badge/INSTALLS-312K-6366f1?style=plastic&labelColor=0d1117)]() [![pwsh](https://img.shields.io/badge/PWSH-SCRIPT-818cf8?style=plastic&labelColor=0d1117)]()

</div>

---

FF14 Lailai is your friendly neighborhood QQ companion, built by and for the FFXIV community to keep everyone connected and in the loop. It watches your logs and delivers updates straight to your group, so you never miss a beat on your raid progress. Packed with handy utilities like fuzzy item search and live price lookups, it brings a whole toolkit of features right into your chat. Jump in, say hello to Lailai, and see how much smoother your adventures can feel.

## 🔧 Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

**📊 Live FF14 Monitoring** – Keep an eye on your Warriors of Light! Lailai watches configured players on and posts fresh clears to your group the moment they land, so nobody misses a raid night highlight.

- **🔔 Smart Group Notifications** – Set up your roster once and let the bot do the rest. When a tracked player logs a new kill, the update drops straight into the right group chat — with an optional @mention if their QQ is linked.

- **🔍 Player Lookup on Demand** – Curious how a friend performed? Just @ the bot with no extra arguments and get their latest data pulled up instantly. No digging through pages required.

- **🎒 Item Search Made Simple** – Type an item name and Lailai fuzzy-matches it for you. Handy when you half-remember what that shiny new consumable is called.

- **💰 Market Price Checks** – Wondering what your crafted goods are worth? Ask for a price and get the numbers back without leaving the chat.

- **🛠️ Crafting Companions** – A growing set of production-related helpers built for the crafting community, because spreadsheets shouldn't be the only way to plan your next synth.

- **🗂️ Flexible Storage Options** – Run lightweight with local file caching, or scale up with PostgreSQL. Lailai adapts to whatever your setup already looks like.

- **⚙️ Drop-In Configuration** – Tweak a simple config file to define which players, servers, and groups get monitored. Sensible defaults mean you can go from zero to tracking in minutes.

- **🤝 Community-First & Openly Built** – Every feature here grew out of real feedback from FF14 players and bot tinkerers. Found something missing? Ideas and pull requests are always welcome — this bot is shaped by the people who use it.

- **🆓 Accessible to Everyone** – No paywalls, no premium tiers — Lailai is openly available for any community that wants to bring it into their server.

## Commands

Here's a full set of commands to get you chatting with Lailai right away! The format is simple: **@Lailai** followed by your parameters and the command word — no need to memorize any complex syntax. ✨

### 🔍 Your Own Logs at a Glance

`@Lailai`

Just mention the bot with no extra arguments, and Lailai will pull up your personal combat records from the configured log source. It's the quickest way to check how your latest raids and trials went.

> 💡 To use this, make sure your character is set up in the group configuration file — drop in your QQ number, character name, and server, and you're ready to go.

### 📦 Fuzzy Item Search

`@Lailai 6级药 物品`

Not sure of an item's exact name? No problem. Toss in a partial name and the `物品` command, and Lailai will hunt down matching items for you. Perfect for when you half-remember what that crafting material was called.

### 💰 Price Check

`@Lailai 6级耐力之幻药 价格`

Curious what something's going for on the market? Use the `价格` command with an item name, and Lailai will fetch the current pricing info so you can plan your purchases or sales with confidence.

### 🛠️ Crafting & Production Helpers

Beyond searching and pricing, Lailai also packs a growing set of production-related features to support your crafting journey. These commands are designed to make life easier for gatherers and crafters alike — give them a try and see what fits your workflow!

-

We're always expanding the command set based on what the community asks for, so if there's something you'd love to see, let us know. Happy adventuring! 🌟

## Configuration

Getting Lailai dialed in for your community is quick and painless — everything lives in a `config` folder, and the bot is smart about picking up whatever you throw at it. Out of the box, Lailai looks for `config/config.yaml` first; if that file isn't around, it falls back to environment variables; and if neither is set, the flavored features simply stay quiet so nothing breaks. That layered approach means you can start small and scale up whenever your group is ready.

### 🧩 Core settings

Here's a friendly local-storage starter for `config.yaml`:

```
store: local
logskey: your-key
interval: 120
localpath: db/cache
historydays: 1
openai: your-openai-key
```

And if your community prefers PostgreSQL, swap in this shape instead:

```
store: postgres
rsconstr: postgres://{db-user}:{password}@{ip}:{port}/{db-name}
logskey: your-key
interval: 120
historydays: 1
openai: your-openai-key
```

A quick tour of the knobs:

- `store` picks your cache backend — `local` is the default and the easiest place to begin.
- `logskey` is your credential so Lailai can pull performance data.
- `interval` controls how often the bot checks for fresh reports.
- `historydays` sets how far back a kill needs to be for the bot to consider it worth sharing.
- `openai` unlocks the assistant-style extras for anyone who wants them.
- `localpath` and `rsconstr` point at wherever your data actually lives.

### 👥 Group messaging setup

Community features shine brightest when you tell Lailai who to watch. That's what `group_config.yaml` is for:

```
- qq: {qq-number, 0 means no mention}
name: {character-name}
server: {server}
group:
- id: {group-id-1}
- id: {group-id-2}
```

A real-world example keeps it concrete:

```
- qq: 694638502
name: Iker
server: 琥珀原
group:
- id: 136610715
```

With that in place, Lailai keeps an eye on Iker's logged runs and, whenever something fresh lands within your `historydays` window, shares it straight to group 136610715. If the configured QQ number happens to be in that group, the bot gives them a friendly mention automatically — set the number to `0` if you'd rather keep things quiet.

### 🌱 Tips for a smooth rollout

- Start with `store: local` while you're testing, then move to PostgreSQL once your community grows and you want shared persistence across restarts.
- Keep `interval` modest at first so you can watch the bot's behavior, then tune it to match how active your raid group is.
- Populate `group_config.yaml` with your core roster first — you can always add more members and groups later without touching anything else.
- If a feature seems dormant, double-check that `config.yaml` exists and that the relevant key is filled in; that's almost always the culprit.

Everything here is designed to be approachable for newcomers and flexible enough for power users running larger communities — tweak, iterate, and make it yours.

## FAQ

**Is FF14 Lailai QQ Bot really accessible to everyone?**
Absolutely! FF14 Lailai QQ Bot is fully open and community-minded — no paywalls, no locked tiers, no hidden gates. Every feature, from the monitoring to the item search, is available to all players who join the community. We believe tools for FF14 players should be shared openly, and that's exactly how Lailai operates.

**Do I need any special setup or third-party "enhancement" tools to use it?**
Nope! FF14 Lailai QQ Bot runs entirely through QQ — just add the bot to your group and start chatting. There are no external boosters, no advanced modifiers, and nothing extra to install. The bot handles everything on its own, so you can focus on raiding and enjoying the game.

**How does the monitoring actually work?**
Once you configure your character in the group settings, Lailai quietly watches for new clears and updates. When fresh data appears within your configured history window, it posts right into your group and even @s you if you're around. It's like having a friendly raid secretary who never sleeps.

**Can I use Lailai for item searches and market prices?**
Of course! Just ask the bot with a fuzzy item name and it'll dig through the item database for you. Need pricing? Ask for a price check on any item and Lailai will pull the latest market info. Crafters and gatherers love this one — it saves a ton of alt-tabbing.

**What happens if I don't configure anything?**
Lailai still works for basic commands like item search and price checks. The monitoring features simply stay off until you add your character details in the config. Nothing breaks — you just unlock more goodies as you set things up.

**Is my data safe with the bot?**
Yes — your configuration stays in your own setup, and Lailai only uses what's needed to answer your commands. We're a community project built by FF14 players, for FF14 players, and we treat everyone's data with the same care we'd want for our own.

**The bot isn't responding — what should I check?**
First, make sure you're addressing the bot correctly with the @ mention followed by your command. Double-check that your group configuration is set up if you're expecting updates. If things still feel stuck, hop into the community and ask — someone's always around to help a fellow Warrior of Light.

**Can I ideas or report issues?**
Please do! FF14 Lailai QQ Bot thrives on community feedback. Whether it's a feature wish, a bug report, or just a friendly suggestion, the project grows because players like you speak up. Every bit of input helps make Lailai better for everyone.

## Support

💬 **We're here for you** — FF14 Lailai QQ Bot is built and grown by the community, and support runs the same way: friendly, direct, and shared.

- **🐞 Found something odd?** Open an issue on the project's tracker and describe what happened — include the command you used, what you expected, and what you saw instead. Clear reports get fixed faster.
- **💡 Got an idea?** Feature requests are just as welcome as bug reports. If you've thought of a new command, a smarter lookup, or a nicer way to present results in group chat, tell us — plenty of the bot's best touches started as a player's suggestion.
- **🛠️ Want to pitch in?** Contributions of every size count: refining docs, tightening translations, polishing replies, or sending a pull request. New contributors are greeted warmly — no gatekeeping, no fuss.
- **📣 Share your setup** — show off how your group uses the bot, or help another player get their `group_config.yaml` sorted. Community wisdom beats any single FAQ.
- **📖 Check the docs first** — the Configuration and Commands parts above cover most day-to-day questions, and the FAQ section handles the rest.

The project grows through people who use it, break it, question it, and improve it. However you show up — asking, reporting, or building — you're part of the team. Thank you for keeping Lailai running and making it friendlier with every release. 💙

## License

This project is released under the GNU Affero General Public License v3.0 — a license that keeps the spirit of sharing alive. In plain terms: you're welcome to use, study, modify, and redistribute the bot, whether for your own FC, your raid static, or a whole community of Warriors of Light. If you build something better on top of it and make it available over a network, the AGPL asks that you share those improvements back under the same terms, so everyone keeps benefiting.

We picked this license because Lailai grew out of the FF14 community and we want it to stay a community project. Fork it, extend it, translate it, wire it up to your own group chats — the more people tinkering and contributing, the richer the bot becomes for everyone. Bug reports, feature ideas, and pull requests are all warmly welcomed; there's no gatekeeping here, just fellow adventurers helping each other out.

A few friendly notes: if you redistribute Lailai or a modified version, keep the license and attribution intact, and make the source available as the AGPL requires. Running it privately for your own circle is, of course, entirely your business. Commercial use isn't forbidden, but any derivative you offer to others over a network must remain under the same copyleft terms. When in doubt, the full license text is the final word.

Thanks for being part of the journey — may your queues be short and your loot rolls kind. 💙