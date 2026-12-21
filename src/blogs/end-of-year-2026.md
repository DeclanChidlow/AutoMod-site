---
title: End of Year 2026
description: AutoMod's annual report for 2026 discussing changes made throughout the year, including all the improvements and new features, as well as financial details and the outlook heading into 2027.
og_description: If these bots are all so 'Auto' then how come I have to spend so much time on them?
pub_time: 2026-12-21T09:00Z
author: Declan Chidlow (Vale)
---

Oh dear. 2026 has been a year, hasn't it? I'd say it is one to remember, but I think we're all going to remember it whether we want to or not.

In [last year's review](/blog/end-of-year-2025) I wrote, 'I'd have liked to have done more work on the bot over the year'. I can _sort of_ say the same about this year. The year has been tough, and while I've lusted after the concept of working on the bots, I haven't had it in me to do it. I have had so many other priorities.

## Reviewing Changes

Early in the year I did a lot of work on the bot (and on Stoat in general). Discord's age verification debacle caused an influx to the platform, sending in a lot of users, and I spent an unhealthy amount of time managing the bots, the platform, and Stoat as a brand. Quite possibly too much, as I crashed from Stoat work fairly hard later in the year. It started off great, though.

February was a big month during which I launched not one, but _two_ bots. I [introduced AutoFeeds](/blog/introducing-autofeeds) and then [AutoDice](/blog/introducing-autodice) two days later. Then, towards the end of the month, I launched the [reaction roles](/docs/automod/commands/moderation/role#reaction-roles) for AutoMod. People have really liked them, with over 2,900 reaction roles now in use across Stoat.

During May I moved all the bots [from GitHub to the AT Protocol-based Git forge Tangled](/blog/hello-tangled-goodbye-github).

In July I completely gutted [Stoat.js](https://npmx.dev/package/stoat.js) and replaced it with an in-house solution. It added a lot of complexity to the bot's codebases, but it vastly improved performance and fixed _so many_ bugs and undesirable behaviours which were brilliant for stability. I also stripped a number of other dependencies from AutoMod, including [form-data](https://npmx.dev/package/form-data), [dayjs](https://npmx.dev/package/dayjs), [xlsx](https://npmx.dev/package/xlsx), and [axios](https://axios.rest). Again, lots of work, but so very worth it. At the time of writing, AutoMod has been up for 44 days. This would have been unthinkable before these changes.

I followed this cleanup with something that had been top of many people's requests for a long time: a [dashboard for AutoMod](/blog/a-web-dashboard-for-automod). I made a lot of improvements shortly after it went live, but it brought a lot of very welcome functionality, including proper anti-spam rules, vote kicking, vote timeouts, vote bans, and nicer logs for anyone hosting the bot. AutoFeeds also got quite a bit of cleaning up done, such that it was much nicer to work on and much more resilient.

In August I added support for using some of AutoMod's functionality in groups/DMs, overhauled how permissions are handled, added the prefix as a pronoun, allowed regex filtering, overhauled the initial setup experience, and made logging much better. AutoDice got huge improvements such that it now more or less functions as a full calculator.

AutoFeeds perhaps saw the biggest changes through August. I added functionality to filter what it posts, support for posting using a template, and the ability to handle podcast feeds. I also made public two nice new landing pages, [one for AutoFeeds](/autofeeds) and [the other for AutoDice](/autodice).

Between and around all these more notable changes, I tweaked all the documentation, improved command presentation, consistency, and detail, stopped performance from being something to be embarrassed about, published a few blog posts, and fixed many bugs.

Throughout the year I've had to hurl myself into the development mills to address various security vulnerabilities. Advancements in large language models have led to the discovery of critical vulnerabilities with worrying frequency, and for as long as I offer AutoMod in a hosted capacity, I feel responsible for ensuring everything and everyone is secure. It is draining to do so and often an interruption to my life, but this is where we find ourselves with AI.

For as much as I felt rather horridly unproductive and as though I'd abandoned my users somewhat (I know I _shouldn't_ feel this way as an open-source developer with no fixed obligation), 2026 has actually seen quite a bit of good work done. Especially in spite of such a rotten year for me personally.

## Financials

It is extraordinarily hard to justify working for free on systems as complex and as time-consuming as these Stoat bots without financial incentive. It can sometimes be justified, but with the downturn of the tech industry, it is tough to reconcile when I could be working on something with much more return.

Hosting cost me $134.67 AUD this year. Donations came to $90 AUD, almost all of which came from new donors during the influx. Much more support then last year, but still a financial loss (not even considering the cost of the 'vale.rocks' domain and the value of my time and labour). Thankfully I'm grandfathered into Hetzner's old hosting prices, but if I change my configuration at all, expenses will skyrocket.

## Looking Forward

Over the course of this year, Stoat itself has grown from sub-one million, to a million, to now over 1.7 million users. The platform has some proper _oomph_ in it. All the best to the platform's success.

Last year AutoMod was present in almost 6,000 servers containing some 65,000 channels and over 179,000 users. As of now, AutoMod is in over 9,500 servers, containing over 125,000 channels and over 280,000 users. That's huge. AutoMod also turned five years old this year. That's getting up there in age.

What the future of these bots will be, I don't know, but Stoat's looks fairly solid. We play it day by day.
