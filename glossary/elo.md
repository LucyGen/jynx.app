---
title: "Elo Definition: What Elo Means in Gaming and Chess"
description: "Elo is a rating system created by Arpad Elo for chess: winners gain points and losers lose points based on the rating gap. How Elo is used in video games."
canonical: "https://jynx.app/glossary/elo.html"
locale: "en"
dateModified: "2026-12-22"
generator: "jynx-md-siblings (scripts/generate-md-siblings.js)"
---

# What does Elo mean in gaming?

Elo is a rating system, created by Arpad Elo for chess, that adds or removes points after every match based on the result and the opponent's rating.

Elo is the surname of its inventor, Arpad Elo, and not an acronym, so it is written Elo and not ELO. It has no link with the band Electric Light Orchestra (ELO).

[Matchmaking](/glossary.html#category-matchmaking)

Updated December 22, 2026

## Definition

Elo is a rating system originally designed by Arpad Elo for chess in the 1960s. It assigns each player a numeric rating that updates after every match: winners gain points and losers lose points, with the magnitude depending on rating difference. Elo is the conceptual ancestor of modern game ranking systems, although most games now use their own MMR: Elo-inspired systems such as Glicko-2, or Bayesian ones such as TrueSkill.

## Formula

### Expected score

Expected score = 1 ÷ (1 + 10^((opponent's rating − your rating) ÷ 400))

Two players with the same rating each have an expected score of 0.5. With 200 points more than your opponent, your expected score is about 0.76.

### Rating change

New rating = old rating + K × (score − expected score)

With K = 20 and an expected score of 0.5, a win (score 1) gives 20 × 0.5 = +10 points, and a loss (score 0) gives −10.

## Example

"My Elo is around 1800" — the player is reporting their numeric rating in an Elo or Elo-derived ranking system.

## The K-factor in chess (FIDE)

| K-factor | Who it applies to | Source |
| --- | --- | --- |
| K = 40 | A player new to the rating list, until they have completed events with at least 30 games. | [FIDE Handbook: Rating Regulations effective from 1 March 2024](https://handbook.fide.com/chapter/B022024) |
| K = 40 | Any player until the end of the year of their 18th birthday, as long as their rating remains under 2300. | [FIDE Handbook: Rating Regulations effective from 1 March 2024](https://handbook.fide.com/chapter/B022024) |
| K = 20 | A player whose rating remains under 2400. | [FIDE Handbook: Rating Regulations effective from 1 March 2024](https://handbook.fide.com/chapter/B022024) |
| K = 10 | A player whose published rating has reached 2400, even if it later drops below 2400. | [FIDE Handbook: Rating Regulations effective from 1 March 2024](https://handbook.fide.com/chapter/B022024) |

A higher K moves a rating faster: a new player's rating changes twice as much per game as an established one. Video games set this weight in their own way and often do not publish it.

Last verified: December 22, 2026

## Elo in video games: Marvel Rivals, R6, League of Legends

In most games, "Elo" is slang. When a player says "my Elo" in Marvel Rivals, Rainbow Six Siege or League of Legends, they mean their rank or their rating points, whatever system the game really runs.

The official names are different. Rainbow Six Siege calls its number Rank Points (RP), League of Legends shows League Points (LP) on top of a hidden [MMR](/glossary/mmr.html), and Valorant shows Rank Rating (RR).

"Low Elo" and "high Elo" mean low-ranked and high-ranked lobbies. [Elo hell](/glossary/elo-hell.html) is the belief that some ranks are harder to leave than they should be.

## Elo and MMR: what is the difference?

Elo is one method: the formula above. [MMR](/glossary/mmr.html) is the general name for whatever rating a game uses to make matches. Some games use systems that build on Elo, such as [Glicko-2](/glossary/glicko-2.html), and others use a different approach, such as [TrueSkill](/glossary/trueskill.html).

So every Elo rating is a kind of matchmaking rating, but most games' MMR is not a pure Elo rating.

## Find teammates

- [Find a Fortnite duo on Jynx](/games/fortnite/duo-finder.html)
- [Find an Apex Legends duo on Jynx](/games/apex-legends/duo-finder.html)
- [Find a Valorant duo on Jynx](/games/valorant/duo-finder.html)
- [Find a Rocket League duo on Jynx](/games/rocket-league/duo-finder.html)
- [Find a Marvel Rivals duo on Jynx](/games/marvel-rivals/duo-finder.html)

## Related guides

- [How competitive matchmaking works](/blog/ranked-guides/competitive-matchmaking/)
- [How skill-based matchmaking (SBMM) works](/blog/ranked-guides/sbmm/)

## Frequently asked questions

### What does Elo mean?

Elo is the name of a rating system, not an abbreviation. It comes from Arpad Elo, the Hungarian-American physics professor who designed it for chess. It is written "Elo", not "ELO".

### How does Elo work?

Each player has a number. After a match, the winner takes points from the loser. Beating a higher-rated opponent earns more points than beating a lower-rated one, and losing to a weaker player costs more.

### What does Elo mean in gaming?

In gaming, players often say "Elo" for any skill rating, even when the game uses its own MMR system. "Low Elo" and "high Elo" mean low-skill and high-skill lobbies.

### Is Elo the same as MMR?

Not exactly. Elo is one specific rating method. MMR is the general term for the rating a game uses to make matches. Many MMR systems were inspired by Elo: Glicko-2 builds on it, while TrueSkill uses a different, Bayesian method.

## Related terms

- [MMR](/glossary/mmr.html)
- [Glicko-2](/glossary/glicko-2.html)
- [TrueSkill](/glossary/trueskill.html)
- [matchmaking](/glossary/matchmaking.html)
- [rank](/glossary/rank.html)

## Sources

- [FIDE Handbook: Rating Regulations effective from 1 March 2024](https://handbook.fide.com/chapter/B022024)

[← Back to glossary](/glossary.html)

[Download Jynx on the App Store](https://apps.apple.com/us/app/id6755744762?ct=glossary&utm_source=jynx.app&utm_medium=web&utm_campaign=glossary_cta&utm_content=glossary) [Get it on Google Play - Download Jynx App](https://play.google.com/store/apps/details?id=app.jynx&referrer=utm_source%3Djynx.app%26utm_medium%3Dweb%26utm_campaign%3Dglossary_cta%26utm_content%3Dglossary) [Download Jynx on the Microsoft Store](https://apps.microsoft.com/detail/9p1fxhd42q3b?mode=direct&cid=glossary)

[Or play instantly on the web](https://web.jynx.app?utm_source=jynx.app&utm_medium=web&utm_campaign=glossary_cta&utm_content=glossary-web)
