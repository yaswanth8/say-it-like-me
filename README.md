# say-it-like-me

A Claude skill that answers interview questions the way **you** would say them: first person, 30-60 seconds out loud, and built from your own resume instead of textbook definitions. It works for any role and any stack: software, data, QA, DevOps, cloud, product, analysis.

Paste a question an interviewer asked (or might ask) and you get the answer to practise saying. It also runs mock interviews, drills a topic and preps you from a job description. Your details are saved once in a private **Interview Profile** dashboard, so every later chat already knows your background, and you can open it any time to check or edit them.

> **Q:** How do you handle a downstream service that's slow or down?
>
> The first thing I set is a timeout, because without one a slow dependency ties up our threads and takes us down with it. Then I put a circuit breaker around the call, with a small retry and backoff, but only when the call is idempotent. On our notifications service, when the SMS provider got slow we queued the message to retry later, so the customer's request still went through. And I alert on the breaker opening, so we hear about it before customers do.
>
> Follow-up they may ask: How do you make the retried call idempotent?

![The Interview Profile dashboard, with sample data](docs/dashboard.png)

*The Interview Profile dashboard (sample data). Yours is private to you until you share it.*

## Set up (about 5 minutes, once)

| Step | What to do | Where |
|---|---|---|
| 1. Get the skill | Download [`dist/interview-answers.zip`](dist/interview-answers.zip). Don't unzip it. | This page |
| 2. Install it | Open **Customize > Skills**, upload the zip as it is, and make sure it's turned on. | Claude (web, desktop or app) |
| 3. Turn on what it uses | In Claude's settings, make sure **code execution** (reads your resume, gets updates) and **artifacts** (your dashboard) are on. | Claude settings |
| 4. Create your profile | Start a new chat, attach your resume (PDF or Word, or paste it), and say the setup prompt below. Answer the six short questions Claude asks. | New Claude chat |
| 5. Check your dashboard | Open the link Claude gives you. Fix anything that's off right on the page, or tell Claude. | Your Interview Profile |
| 6. Add your stories (recommended) | Say the stories prompt below and tell Claude the real details of 4-6 situations from your work. | Same or new chat |
| 7. Practise | Start a chat with **/interview-answers** (or *use interview-answers*), then paste interview questions. | Any chat |

Works on any Claude plan that has skills, including Free.

## First prompts

Say these once, in this order. The bold part is what matters; the rest can be your own words.

| When | Say | What happens |
|---|---|---|
| Setup (attach your resume) | **Set up my interview profile.** | Claude reads your resume and asks, in one message, what it can't tell: target roles, years per main skill, skills to keep modest, screening answers (work authorization, notice period, relocation, salary if you want) and answer style (short / standard / detailed, follow-up line on or off, coding language). Then it creates your private dashboard and saves everything there. |
| Right after | **Set up my interview stories.** | Claude suggests 5-7 stories from your experience (a production problem, a disagreement, a tight deadline, a mistake, mentoring...), asks you for the real details, and saves them for "tell me about a time..." questions. |
| Check it worked | **What's my notice period and which roles am I targeting?** | Answers straight from your saved profile. |

The questions Claude asks during setup:

| # | Question | Example answer |
|---|---|---|
| 1 | Target roles and level | Senior Backend Engineer, Platform Engineer |
| 2 | Years per main skill (pre-filled from your resume; change any) | Python 7, AWS 4, React 2 |
| 3 | Anything to keep modest | Kubernetes: deploys only |
| 4 | Screening answers | US citizen; 2 weeks notice; remote or Austin; salary: skip |
| 5 | Answer style | Short, follow-ups on, Python for coding |
| 6 | How you talk | A few rough sentences about your current project, the way you'd tell a friend |

Say **"use the defaults"** to keep what Claude pre-filled.

## Turning it on

The skill only works in chats where you call it. Start a prep chat with **/interview-answers** (or type *use interview-answers*, *interview mode* or *say it like me*). From then on, every question in **that chat** is answered in your voice, with no need to repeat it. Say *stop interview mode* to get normal answers again.

Every other chat stays normal: ask "what's a closure?" in an ordinary chat and you get an ordinary explanation, not an interview answer. Setup and dashboard requests ("set up my interview profile", "update my interview profile...", "where's my interview dashboard?") work in any chat.

## Everyday prompts

In a chat where you've turned it on:

| Say | What you get |
|---|---|
| *How do I answer: "What's the difference between a process and a thread?"* (or just paste the question) | The spoken answer in your voice |
| Several questions, or a screenshot of them | Each one numbered and answered |
| *Interview me for a senior backend role* | A mock interview: one question at a time, a score out of 5 and the biggest fix for each answer, then "Say it like this:" with the polished version; *end mock* gives a short wrap-up |
| *Rate my answer:* followed by what you said | A score out of 5, the one thing that cost the most, and your answer polished with your facts kept |
| *Make me a call sheet for my 3pm with Acme* | One screen to read before the call: your 60-second intro, stories to have ready, likely questions with cues, your weak spot and how to bridge it, screening answers, and three questions to ask them |
| *I'm stuck, they just asked: ...* | One line to say while you think, a short answer, and three cue words |
| *The interview is done. They asked me ...* | Your weakest answers reworded, a thank-you note to send today, and what to prepare for the next round |
| *What should I practice?* | Your 2-3 weakest topics from past scores and a 5-question drill on the first |
| *Give me 10 SQL questions with answers* | A drill: question and answer pairs, most likely first |
| Paste a job description | The 8-10 questions it most likely leads to, with answers, and your biggest gap to prepare |
| *Learn my voice* | Tell Claude something in your own words (typed or dictated); it saves how you talk and matches it in every answer |
| *That doesn't sound like me*, or *I'd say it like this: ...* | The answer again, closer to how you talk, and Claude remembers the difference |
| *Shorter* / *simpler* / *more detail* / *another example* | The last answer again with only that changed |
| *What will they ask next?* | The three likeliest follow-ups, each with a short answer |
| *Save this answer* | The last answer is saved to your dashboard's Saved answers |
| *Update my interview profile: notice period is 30 days* | That field changes on your dashboard |
| *Here's my new resume, update my interview profile* | Claude shows what changed and saves it after you confirm |
| *Where's my interview dashboard?* | The link |

Change the style any time: *"longer answers"*, *"no follow-ups"*, *"code in Go"*. Add "always" and it's saved to your profile.

Example chat:

> **You:** /interview-answers
>
> **You:** what's the difference between a process and a thread?
>
> **Claude:** *(the spoken answer in your voice)*
>
> **You:** how would you design a rate limiter?
>
> **Claude:** *(still in your voice; no need to call it again)*

## Sounding like you

Your resume tells Claude what you did, not how you talk. So the profile also keeps your **voice**: up to three short pieces in your own words, your habits ("short sentences, example first"), phrases you use and words you'd never say. Add it in a chat with *learn my voice*, or paste it into **How you talk** on your dashboard. Until then, answers use plain spoken English.

## Questions your resume doesn't cover

You still get a full answer, with an example. If you've never used sharding, the answer explains it and walks through a small case ("Say you have an app with fifty million users..."). The example is worded as an example, so you're never claiming work you didn't do.

## Fast by design

The first question in a chat takes a few seconds longer while Claude checks for an update and reads your profile (both happen together). Every question after that is answered straight away, with no lookups. The extra guides for coding, design, behavioral answers and setup are read only when that kind of question comes up.

## What it won't do

- Invent employers, projects or numbers. If a story needs a figure you haven't given, it leaves `[your number]` for you to fill in.
- Oversell a skill. Asked whether you've used something your resume doesn't show, it says so in one honest sentence, then gives a general answer with an example, because that's what survives the interviewer's follow-up.
- Share your details. The dashboard is a private artifact in your own Claude account; nothing personal goes into this repo.

## Getting updates

You don't have to do anything. The first time the skill runs in a chat it checks this repo's version (a few bytes). When there's a newer one, that chat uses it and tells you once:

> UPDATE: your installed interview-answers skill is 1.0.0 and the latest is 1.1.0; this chat uses 1.1.0. ...

To stop the download in every chat, download [`dist/interview-answers.zip`](dist/interview-answers.zip) again and upload it in Customize > Skills, replacing the old one. Your profile, stories and saved answers live in your dashboard, so an update never touches them. If the dashboard's design changes, Claude offers once to refresh it; your data stays.

If GitHub can't be reached, your installed copy is used. To allow updates, keep `github.com`, `raw.githubusercontent.com` and `codeload.github.com` allowed in Claude's code-execution network settings.

## Making a change (maintainer)

1. Edit files under `skills/interview-answers/` (add questions to `references/question-bank.md`, tune the voice rules in SKILL.md, and so on).
2. Bump `skills/interview-answers/VERSION` and the `Version:` line in its SKILL.md to the same value (1.1.0 → 1.1.1 for small fixes, 1.2.0 for new features). If you change `assets/dashboard.html`, also bump `assets/dashboard.version`.
3. Add a `## interview-answers <version>` entry at the top of `CHANGELOG.md`.
4. Run `python3 tools/build.py`. It checks the versions match and rebuilds `dist/interview-answers.zip`.
5. Commit and push to `main`. Friends get it in their next chat.

## Layout

```
skills/interview-answers/
  SKILL.md            everything needed to answer: modes, answer shapes, voice and honesty rules
  VERSION             compared with the installed copy by update.sh
  update.sh           once per chat: uses the newest version from this repo
  assets/
    dashboard.html    the Interview Profile page each person gets (data lives in its database)
    dashboard.version template number, for refresh offers
  references/
    setup.md          the setup questions, stories, profile updates
    profile-store.md  the dashboard's database and how Claude reads and writes it
    coding.md         coding answers in any language, plus SQL and frameworks
    debrief.md        after a real interview: better answers, thank-you note, next round
    voice.md          how your way of talking is learned, saved and used
    behavioral.md     stories, "tell me about yourself", HR and screening answers
    system-design.md  spoken design walk-through and frequent prompts
    question-bank.md  questions by role and stack for mocks and drills
dist/interview-answers.zip   what friends install
docs/dashboard.png           the screenshot above
evals/evals.json             test prompts for maintainers
tools/build.py               checks + zip build
```
