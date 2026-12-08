# Your profile page

Everyone ranked on a list gets a page at `/u/<your-login>/`. You edit it by signing in to GitHub and changing files in your own folder, `profiles/<your-login>/`. A pull request that only touches your own folder and passes the checks is merged automatically and goes live with the next daily build (once a day). Nothing is edited live.

## profile.md

```
---
headline: One line about you (up to 120 characters)
quote: Optional. Your own pull quote, up to 200 characters
website: https://example.com
link: My project | https://github.com/you/project
role: 
lives: 
age: 
coding_since: 
spoken: 
stack: 
open_to: 
first_computer: 
shaped_by: 
mentor: 
studied: 
other_skills: 
travels: 
setback: 
multipliers: 
typical_day: 
design_own: 
collaboration: 
walked_away: 
build_for: 
working_on: 
sharpens: 
message: 
concerns: 
next_year: 
ai: 
superintelligence: 
self: 
---
```

You can have up to 12 `link:` lines. Links must start with `https://` or `http://`. Every question is optional: leave it blank and it isn't shown.

### Quick facts

Short answers, also shown on the card when someone hovers over your name.

| Key | Shown as | Ideas | Max characters |
| --- | --- | --- | --- |
| `role` | What I do | Firmware engineer, indie game dev, student... | 60 |
| `lives` | Where I live | City and/or country | 60 |
| `age` | Age | A number, or a decade like 40s | 12 |
| `coding_since` | Coding since | The year you wrote your first program | 20 |
| `spoken` | Languages I speak | Norwegian, English... | 80 |
| `stack` | Favourite languages and tools | Comma separated: Go, C, Rust, Postgres | 160 |
| `open_to` | Open to | Hiring, collaboration, mentoring, talks | 120 |

### The interview

Answer in your own words, up to 600 characters each. Answer five or more and you're featured on the Interviews page.


**Origins**

| Key | Question | Ideas |
| --- | --- | --- |
| `first_computer` | What was your first computer, and how old were you when you wrote your first code? | The machine, the year, the first thing you made |
| `shaped_by` | Which machines and communities shaped you? | BBS, demo scene, forums, open source, a club... |
| `mentor` | Who changed your path, and what did they see before you did? | A mentor, teacher, parent or friend |

**Path**

| Key | Question | Ideas |
| --- | --- | --- |
| `studied` | What did you study, and when did you turn toward code? | Schools, trades, self-taught, other careers |
| `other_skills` | What skills outside code do you have, and how do they feed your work? | Trades, science, music, languages... |
| `travels` | Where in the world has your work or travel taken you? | Places, and what they taught you |

**Turning points**

| Key | Question | Ideas |
| --- | --- | --- |
| `setback` | What setback or life change made you rethink how you work, and how did you adapt? | Only if you want to share it |
| `multipliers` | Which tools or methods multiplied your speed? | AI, voice control, automation, a habit... |

**How I build**

| Key | Question | Ideas |
| --- | --- | --- |
| `typical_day` | What does a typical day look like, and what fuels it? | Hours, rituals, coffee, music... |
| `design_own` | Which stacks do you use, and when do you design your own? | Off the shelf versus built from scratch |
| `collaboration` | How do you collaborate and work with others? | Teams, open source, reviews, mentoring |

**Values**

| Key | Question | Ideas |
| --- | --- | --- |
| `walked_away` | What project have you walked away from, and why? | A line you would not cross |
| `build_for` | Who do you build for, and what problem do you most want solved for ordinary people? | The people your work is for |

**Now and next**

| Key | Question | Ideas |
| --- | --- | --- |
| `working_on` | What are you building right now? | One or two sentences about your current project |
| `sharpens` | Who or what sharpens your thinking? | People, books, places, problems |
| `message` | You are on the top list. What is your message to anyone who wants your spot? | Say it straight |

**Looking ahead**

| Key | Question | Ideas |
| --- | --- | --- |
| `concerns` | What concerns you most in tech today? | Security, privacy, power, energy... |
| `next_year` | Where will software development be one year from now? | AI, quantum computing, tools, jobs... |
| `ai` | How do you see AI shaping your work? | What it does for you, what it should never do |
| `superintelligence` | What do you think about superintelligence? | Hope, fear, timeline, what we should do |
| `self` | What drives you, or worries you, about yourself as a builder? | Be honest |

### Your highlight

The card and the top of your page show one strong statement from you. If you set `quote:`, that's it. Otherwise the build picks the most powerful sentence from your answers and bio, favouring what you build, who you build for, what you walked away from and your message to challengers.

An unknown key is reported by the check, so a typo doesn't silently disappear.

## about.md: your bio

Your bio in Markdown, up to 8 KB and 5 links, shown as **About** on your profile page.

## The card on the lists

You don't write the card that pops out when someone hovers over your name. The build writes it from your profile, the same way for everyone:

* your headline,
* what you do, where you live, coding since and age, if answered,
* your highlight: your `quote:` or the strongest sentence from your answers,
* what you are building right now,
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
