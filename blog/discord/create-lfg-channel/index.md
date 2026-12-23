---
title: "Create an LFG channel on Discord: step-by-step guide"
description: "Create an LFG channel on Discord in 6 steps: channel type, permissions, rules, message template, roles to ping and an optional bot to handle the cleanup."
canonical: "https://jynx.app/blog/discord/create-lfg-channel/"
locale: "en"
dateModified: "2026-12-22"
generator: "jynx-md-siblings (scripts/generate-md-siblings.js)"
---

Discord

4 min read

# Create an LFG channel on Discord: step-by-step guide

Published on November 22, 2026 · Updated on December 22, 2026 · By the [Jynx team](/about.html)

![](/assets/images/blog/fr-cards/creer-salon-lfg-1200.webp)

Key takeaways

To **create an LFG channel on Discord**, you need a dedicated channel, a few permissions set properly, short rules, a required message template and one role to ping per game. Here are the steps in order, with no jargon, along with the mistakes that kill a channel within a few weeks.

Table of contents

1. [Step 1: choose the right channel type](#type-de-salon)
2. [Step 2: set the permissions](#permissions)
3. [Step 3: write short rules](#regles)
4. [Step 4: require a message format](#format)
5. [Step 5: create roles to ping](#roles)
6. [Step 6 (optional): add a bot](#bot)
7. [When an LFG channel is no longer enough](#limites)
8. [Frequently asked questions](#frequently-asked-questions)

## Step 1: choose the right channel type

There are two options. The **text channel** is the simplest: all messages come in a single feed. It suits a small server dedicated to one game. The **forum channel** gives each request its own thread, with tags (for example the game or the mode) for filtering. It is only available once **Community** is enabled in the server settings.

A practical rule: start with a text channel, and switch to a forum the day two conversations get tangled in the same channel. In both cases, give the channel an unambiguous name (for example "looking-for-players" or "lfg") and, if your server covers several games, create one channel per game rather than a catch-all.

## Step 2: set the permissions

Open the channel settings (usually through the gear icon next to its name), then the permissions tab. The goal: everyone can post and reply, but no one can wreck the channel.

- **All members:** view the channel, send messages, read the history, add reactions.
- **To restrict:** pinging the whole server (@everyone and @here). A duo request has no reason to notify hundreds of people.
- **Moderators:** manage messages, to delete outdated posts, and pin messages, to keep the rules and the template easy to find.

If you create a read-only channel for the rules, keep it separate from the channel where people write. The exact option names vary with the app version: if in doubt, check Discord's official help.

## Step 3: write short rules

Rules that are too long don't get read. Five lines are enough:

1. One active post per person.
2. Use the message template (step 4).
3. Delete or edit your post as soon as the group is full.
4. No boosting, account buying or advertising.
5. Respect other players, or face a penalty.

Pin them in the channel. To add a delay between messages, turn on **slow mode** in the channel settings: a few minutes stop people from reposting the same request over and over.

## Step 4: require a message format

A post is only useful if it answers questions before they're asked. Pin a template and ask people to follow it:

```

```

The "When" line matters a lot: it lets people ignore yesterday's post without asking anything. Since the rank is declared by the player and not checked by Discord, state it as such in the template ("declared rank"), and advise playing one first game before committing. To pick a rank to announce more wisely, read our pages on [Valorant](/blog/ranked-guides/valorant-ranks/) ranks and [League of Legends](/blog/ranked-guides/lol-ranks/) ranks.

## Step 5: create roles to ping

Create one role per game (and per mode if the server is large), then let members assign it to themselves. On a Community server, Discord's onboarding questions can handle this; a role menu or a reaction message generally needs a bot. A post can then ping "the Valorant role" and notify only the people who opted in.

In each game role's settings, turn on "Allow anyone to @mention this role", and leave it off for moderation roles. This setting applies to the whole server, not to a single channel. Don't open up the channel permission for mentioning all roles instead: it also allows @everyone and @here. Well-targeted pings give people fewer reasons to mute the server.

## Step 6 (optional): add a bot

Manual LFG works as long as the volume stays reasonable. A bot becomes useful when:

- posts should disappear on their own once the group is full or the post is outdated;
- you want a join button instead of a DM;
- cleanup is wearing out your moderators.

Pick a bot whose requested permissions you understand, and grant it only the ones it needs. We go over the options in our guide to [Discord LFG bots](/blog/discord/discord-lfg-bots/).

## When an LFG channel is no longer enough

A well-configured channel fixes the mess, not the limits of the format. In an active channel, posts sink fast, the announced rank is usually not checked, and nothing guarantees that the player who replies shares your schedule. If you're looking for a regular partner rather than a one-off stand-in, or if your server is too small for the channel to stay alive, an LFG channel is no longer enough.

This is the case Jynx is designed for: filters by language and platform and, depending on the game, by rank, role and region (the rank is self-reported by the player), availability shown on profiles, swipe discovery, native voice and scheduled sessions, all in one free app on iOS, Android, Windows, Mac and web. The two complement each other: keep Discord for your community and its voice chat, and look for your teammates on [Jynx](/find-players/). To compare, read the [Jynx vs Discord LFG comparison](/compare/discord-lfg/) and our guide to [making gamer friends](/blog/community/make-gamer-friends/).

*Information checked in December 2026.*

## Frequently asked questions

### How do you create an LFG channel on Discord?

Create a text channel (or a forum channel, if Community is enabled) on your server, give it a clear name, set its permissions, pin a message template and create one role per game. The exact menu labels may change: look for them in your server's settings.

### Should you use a text channel or a forum for LFG?

A text channel is enough for a small server focused on one game. A forum becomes useful when several conversations get mixed up or when the server covers several games, because each request has its own thread. Discord only offers forum channels on servers that have enabled Community.

### Do you need a bot for an LFG channel?

No, it is not required. A bot is mainly useful for automatically deleting outdated posts or offering a join button, when manual cleanup becomes too heavy.

### Why does my LFG channel stay empty?

The usual causes are the lack of a format, posts that never get cleaned up and make the channel look dead, and poorly targeted pings. One role per game and regular cleanup often solve the problem.

Find your next teammates

[Download Jynx on the App Store](https://apps.apple.com/us/app/id6755744762?ct=find-players&utm_source=jynx.app&utm_medium=web&utm_campaign=find_players_cta&utm_content=find-players) [Get it on Google Play: download Jynx](https://play.google.com/store/apps/details?id=app.jynx&referrer=utm_source%3Djynx.app%26utm_medium%3Dweb%26utm_campaign%3Dfind_players_cta%26utm_content%3Dfind-players) [Download Jynx on the Microsoft Store](https://apps.microsoft.com/detail/9p1fxhd42q3b?mode=direct&cid=find-players)

[Or play instantly on the web](https://web.jynx.app?utm_source=jynx.app&utm_medium=web&utm_campaign=find_players_cta&utm_content=find-players-web)

Table of contents

## Related guides

[Discord Published on November 30, 2026 · Updated on December 22, 2026Apex Discord server: find an active English-speaking communityApex Legends Discord server in English: why Google misleads you, how to spot an active English-speaking server and write a trio post by platform and class. Jynx Team4 min read](/blog/discord/apex-legends-discord-server/)

[Discord Published on November 22, 2026 · Updated on December 22, 2026CS2 Discord servers in English: how to choose the right oneWhich English CS2 Discord server should you pick? Criteria (Premier, FACEIT, moderation, skin trading), good LFG posts and Discord's limits for finding a 5-stack. Jynx Team3 min read](/blog/discord/cs2-discord-servers/)

[Discord Published on November 22, 2026 · Updated on December 22, 2026Fortnite Discord server in English: how to choose the right oneWhich Fortnite Discord server in English? Types (official, community, scrims, creative), criteria to spot a good one, red flags and the limits for finding a duo. Jynx Team4 min read](/blog/discord/fortnite-discord-servers/)
