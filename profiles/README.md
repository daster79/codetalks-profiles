# Your profile page

Everyone ranked on a list gets a page at `/u/<your-login>/`. You edit it by signing in to GitHub and changing files in your own folder, `profiles/<your-login>/`. A pull request that only touches your own folder and passes the checks is merged automatically and goes live with the next daily build (once a day). Nothing is edited live.

## profile.md

```
---
headline: One line about you (up to 120 characters)
website: https://example.com
link: My project | https://github.com/you/project
link: Open to work: embedded and firmware | https://example.com/cv
role: 
lives: 
age: 
coding_since: 
background: 
spoken: 
working_on: 
stack: 
workload: 
hours: 
setup: 
customs: 
proudest: 
open_to: 
advice: 
---
```

You can have up to 12 `link:` lines. Links must start with `https://` or `http://`.

The questions are all optional. Leave any of them blank and it isn't shown. They appear on your page in three groups:

| Key | Shown as | Group | Ideas | Max characters |
| --- | --- | --- | --- | --- |
| `role` | What I do | About me | Firmware engineer, indie game dev, student... | 60 |
| `lives` | Where I live | About me | City and/or country | 60 |
| `age` | Age | About me | A number, or a decade like 40s | 12 |
| `coding_since` | Coding since | About me | The year you wrote your first program | 20 |
| `background` | Education and background | About me | Schools, trades, self-taught, other careers | 200 |
| `spoken` | Languages I speak | About me | Norwegian, English... | 80 |
| `working_on` | Working on now | How I work | One sentence about your current project | 200 |
| `stack` | Favourite languages and tools | How I work | Comma separated: Go, C, Rust, Postgres | 160 |
| `workload` | Typical week | How I work | Hours, commits, side projects | 120 |
| `hours` | When I code | How I work | Early mornings, nights, in sprints... | 80 |
| `setup` | My setup | How I work | Machine, OS, editor, keyboard, voice control... | 200 |
| `customs` | Habits and rituals | How I work | Coffee, music, walks, test first... | 200 |
| `proudest` | Proudest work | Beyond the code | The thing you would show first | 200 |
| `open_to` | Open to | Beyond the code | Hiring, collaboration, mentoring, talks | 120 |
| `advice` | Advice to new coders | Beyond the code | One line you wish you had heard earlier | 200 |

An unknown key is reported by the check, so a typo doesn't silently disappear.

## about.md: your bio

Your bio in Markdown, up to 8 KB and 5 links, shown as **About** on your profile page.

## The card on the lists

You don't write the card that pops out when someone hovers over your name. The build writes it from your profile, the same way for everyone:

* your headline,
* what you do, where you live, coding since and age, if answered,
* the opening of your bio, cut at a sentence (about 420 characters),
* your "Working on now" answer,
* up to 6 tags from your stack answer,
* your commits, commits a day and article count, plus any signals,
* your latest article and what you are open to.

That keeps every card fair, consistent and free of chatter. To change your card, change your bio or answers. Visitors can copy the whole card or your profile link.

## Articles

Add `articles/<slug>.md`, where the slug uses lowercase letters, digits and hyphens:

```
---
title: How I rewrote a bootloader in a weekend
date: 2026-12-08
summary: Optional, up to 300 characters. Otherwise the first paragraph is used.
link: https://example.com/full-post   (optional: makes this an excerpt that leads to your own site)
---
Write in Markdown: headings, lists, code blocks, tables, links and images.
Raw HTML is removed.
```

Up to 50 articles, 60 KB each.

## Rules

* Only edit your own folder. The check refuses pull requests that touch anyone else's.
* You must be ranked on at least one list.
* Write in normal case, without punctuation spam or link dumps: the build drops those.
* Plain, honest content about you and your work. Spam, impersonation or abuse gets the folder removed.
