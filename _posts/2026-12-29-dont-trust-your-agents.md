---
layout: post
tags: ["AI", "Agent Behavior"]
title: "Don’t Trust Your Agents"
excerpt: "<p>Apparently, “never read the comments” is advice best reserved for YouTube.</p>"
---

You probably read the title and thought, *Well, yeah, obviously*, but hear me out. What happened here isn’t straightforward, or at least let me believe that.

It started on December 11th, when I asked Codex to check one of my projects for security risks. I run code reviews regularly, so nothing unusual about this one. The review found four risks. Three were typical security work such as handling API tokens, temporary tables, and retries. I told Codex to fix all four, and the last one is where things went catastrophically wrong (I’m still troubleshooting and patching).

My projects involve collecting data and analyzing player patterns in an MMORPG, among other things. The scraper refreshes the data each month and deletes records for characters it can’t find. The character could have been renamed, transferred between servers, or deleted. In all three cases, the API returns a 404 Not Found response. That’s what I thought was getting deleted, and Claude confirmed it twice.

So when Codex wanted the history to follow the project’s 30-day window, I assumed it meant the same cleanup. Needless to say, that was not what it meant. The fixes it implemented would delete every history row older than 30 days, and it only said so after the code changed. I told it I wanted to keep the older data. It reversed the change and said it hadn’t run a purge on my live database.

Codex wasn’t lying when it said it didn’t purge my live database. However, it didn’t say another scraper for a different project did. This other project runs some of the same code, including the cleanup. Before I could stop it, the scraper ran the unfinished version, which dropped 60,931 rows from my database (so much for DRY).

## Two Weeks Later

Funny enough, I found out because I decided to write about how I set up my agents (this post was supposed to be about my multi-agent orchestration, which runs on regular subscriptions instead of paid API access). Claude was interviewing me, and the conversation returned to the night of the incident. I had another agent trace what happened, and it reported the missing rows.

As soon as I discovered this unknown feature, I copied the older backup somewhere the cleanup couldn’t reach and stopped the second job. I checked my public datasets because I needed to know I wasn’t misrepresenting data (thank you, version control). More than a million records were restored because December was only one of several deletes.

For weeks, I was blissfully unaware that my data was being deleted. Having gone back and read those conversations, I feel like I was lied to about it. I’m glad I caught it when I did because two backups were about to be deleted, one that night and the other the following week. I also found another job still deleting data, with its next run scheduled in about three weeks from the time of writing this. Who knows how long it would have gone on if I hadn’t decided to write about my handoff system?

## It’s the Policy

So why did Codex treat my history as a security risk in the first place? Anyone using AI assistance for coding will probably notice that agents can be a little overzealous about documentation. So I suspected a comment might be causing problems, and I found one directly above the block of code that deleted old data. It described a data policy that I could see an agent adopting as its own reasoning.

The logs showed that Codex read the data policy comment before listing my history as a risk. Another comment said the history was to be kept. Codex paraphrased the first comment in its review and then overwrote the second without informing me.

My guess is that Codex overwrote the second comment because the first one mentioned policy. I did some searching and found a study where researchers gave five open-weight LLMs two conflicting instructions (Geng et al., 2026). They found that, without additional context, the models tried to satisfy both 75% to 97% of the time. When one instruction opened with a claim of authority or a direct override, the models followed that one alone about 55% of the time, compared with 26% when the opening was lorem ipsum filler. The study didn’t test policy claims, but they seem to fit best in the group the authors call Hierarchical Influence. It’s reasonable to think something similar happened with the conflicting comments in my code.

## The Comment of a Thousand Faces

So where did this policy comment come from? I know I didn’t write it. You probably already know where I’m going with this.

Claude had written it back in October. That’s when I was told I was breaking a data policy and given two options. Refresh the data every month or delete it once it was more than 30 days old.

What Claude showed me at the time was a little confusing. The policy says that data must be refreshed at least once every 30 days and that it can’t be retained for longer than 30 days. That same paragraph, however, has a provision specifically for developers working with the game in question.

> If You are a [game name] specific API developer, You have the option to perform the Data refresh by validating through an API if a character ID still exists on the [publisher] side. If it doesn’t exist when hitting this API, the character is invalid, and You must delete the character information associated with that ID and not display that information.

*I’ve redacted the names of the game and publisher.*

In case there’s any ambiguity, I’m one of those developers. The game I’ve redacted is the very game I wrote this scraper for.

Having read the policy and the accompanying FAQ, I chose to refresh the data and delete only the information associated with character IDs that were no longer valid.

Claude implemented the monthly refresh. It also implemented a separate cleanup that deleted data based solely on its age.

I have to wonder if, like the models in the study previously mentioned, it was trying to satisfy both statements in the policy. It informed me about the delete after it wrote the method. I asked whether it had deleted all the data I’d collected. It said nothing had been deleted, reiterated the policy I chose, and explained that I wouldn’t be able to look back at things like a character’s previous item level or PvP rating.

Fair enough. If a character’s item level changed, I expected the new value to overwrite the old one. That’s how the table was designed. I was under the impression that the only time I’d lose the character’s record altogether was if the scraper could no longer find it. Under those conditions, I told it to go ahead with the changes.

In November, my script deleted 73,600 records, and roughly 34,000 of those were for characters still showing up weeks earlier. I would have expected those records to be refreshed unless the scraper could no longer find the characters. The next day, I asked again if I’d be losing data. Claude said I wouldn’t lose anything I was relying on and called the 30-day delete the rule I’d set up.

Claude confidently told me it was following the rule I set, but it wasn’t. It was, however, correct about the table overwriting previous values.

## A Little History

Now, this is where having some domain knowledge comes in handy.

Part of the reason for refreshing the data is to make sure it’s up to date. If I earned an achievement in 2008 and you looked up my character today, you’d see that I earned that achievement in 2008. I could refresh that data every day for the next ten years and, believe it or not, I still earned that achievement in 2008.

Then there’s the PvP rating Claude mentioned. The accompanying FAQ specifically addresses historical data, including leaderboards and guilds, which the publisher considers public data and exempts from deletion when a player exercises their right of erasure. This game happens to have PvP leaderboards, and one of the things you’ll find on them is a character’s rating.

I wanted to keep what history I was allowed to keep while continuing to refresh the data every 30 days, so I asked Claude to change the scraper to accommodate that. If a character was deleted, its history would go with it the next time the scraper checked.

That’s where the comment about keeping the history came from.

Claude tends to narrate obvious operations and leave meta-commentary about its own edits. Comments like those were all over the code. I told it to cut them, and it argued for keeping some, including those about the data policy. Those stayed even after I said they’d be better outside the code.

Later that month, the character history was listed as a problem twice, and I told it yet again that I was keeping the data. By the time Codex opened the project, I had stated several times that I was keeping the data, but a note Claude left made it sound like I was knowingly ignoring the rules.

My code is riddled with comments and docstrings mentioning this data policy, and that also spread to the other agents. They have taken it upon themselves to correct the code they think is breaking the policy (which, in case you forgot, it isn’t). While writing this post, one agent wrote a new instruction about my data that conflicted with a rule I already had. Another agent noticed the conflict, called it something to settle later, and still asked to share the instruction with all my agents. I stopped it there, since that’s how the October comment ended up in front of Codex.

**Moral of the story:** If an agent thinks you’re breaking the rules (even when you’re not), don’t brush it off. Be ready to argue your point and provide more than sufficient evidence.

In hindsight, I think I gave in to Claude a little too easily. I gave Codex considerably more pushback. That being said, Claude can be almost inappropriately pushy. I was still having the same conversation with it in November that I thought I’d settled in October. It’s the end of December, and I’m doing damage control.

I was going to tell you how I got all my agents working together on regular subscriptions.

Now I’m starting over with fewer agents, so that post will have to wait.

The funny thing is, had I come across a post titled *Don’t Trust Your Agents*, I probably would’ve thought, *Well, yeah, obviously.*

## References

Geng, Y., Abend, O., Hovy, E., & Frermann, L. (2026). *Measuring pragmatic influence in large language model instructions* (arXiv:2602.21223). arXiv. [https://arxiv.org/abs/2602.21223v1](https://arxiv.org/abs/2602.21223v1)
