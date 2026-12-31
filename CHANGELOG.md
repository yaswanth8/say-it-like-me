# Changelog

Newest first. Each entry is `## <skill> <version>`; `tools/build.py` checks that the entry exists.

## interview-answers 1.6.0

For the hard moments, and for right after.
- **Rescue**: *I'm stuck, they just asked X* gives one line to say while you think, a two or three sentence answer, and three cue words. For practice, and for calls where help is allowed.
- **Debrief**: *the interview is done, they asked me ...* rewrites your 1-3 weakest answers the way you'd say them, drafts a thank-you note, and names what to prepare for the next round. Real-interview answers go to your practice log and lead *what should I practice?*.
- Shorter instructions. No dashboard change.

## interview-answers 1.5.0

Sounds like you, and answers everything.
- **Fixed: answers didn't sound like you.** The profile only held resume facts, so every answer used one generic, polished tone. It now has a `voice` (your own words, habits, phrases, words to avoid) that every answer matches. Until you add one, answers use plainer spoken English than before.
- **Fixed: questions outside your resume got thin answers.** They now get a full general answer with one concrete example, worded as an example so it never claims work you didn't do. This covers topics, tools and "tell me about a time..." questions with no matching story.
- **Learn my voice**: say *learn my voice*, *that doesn't sound like me* or *I'd say it like this: ...* and Claude remembers it. Your own attempts in mocks count too.
- **Reshape**: *shorter*, *simpler*, *more detail*, *another example*.
- **Follow-ups**: *what will they ask next?* gives the three likeliest follow-ups with short answers.
- Dashboard template 3 (adds How you talk). Claude offers once to refresh an existing dashboard; your data stays.

## interview-answers 1.4.0

Practice that gets better over time.
- **Rate my answer**: say or paste your own answer and get a score out of 5, the one thing that cost the most, and "Say it like this:" with your answer polished. Mock interviews now score every answer the same way, and *end mock* gives a three-line wrap-up.
- **Practice log and weak spots**: every rated answer is saved to a new Practice section on the dashboard (average per topic, weakest first). *What should I practice?* names your 2-3 weakest topics and starts a drill on the first.
- **Call sheet**: *make me a call sheet for my 3pm with Acme* gives one screen to read before the call: 60-second intro, stories to have ready, likely questions with short cues, your weak spot and the honest bridge, screening answers, and three questions to ask them.
- Dashboard template 2 (adds Practice). Claude offers once to refresh an existing dashboard; your data stays.

## interview-answers 1.3.0

- On only where you call it: the skill switches on when you call it by name in a chat (/interview-answers, "use interview-answers", "interview mode", "say it like me") and stays on for the rest of that chat. Other chats answer normally, even for interview-style questions. "Stop interview mode" turns it off. Setup and dashboard requests still work in any chat.

## interview-answers 1.2.0

Faster and lighter.
- The first question in a chat needs two quick rounds before the answer (update check and dashboard lookup together, then the profile) instead of four; later questions need none.
- Stories are read only for behavioral questions.
- Voice rules and the example now live in SKILL.md, which is about 40% shorter; `references/voice.md` is gone.
- The update check gives up after a few seconds when GitHub is slow, so it never holds up an answer.

## interview-answers 1.1.0

For everyone, not just one stack.
- **Interview Profile dashboard**: "Set up my interview profile" reads your resume, asks five basic questions in one message (target roles, years per skill, skills to keep modest, screening answers, answer style) and saves them to a private dashboard with its own database. Every chat reads it; you can check or edit it any time.
- Stories and saved answers live on the dashboard too ("Set up my interview stories", "save this answer"); "update my interview profile: ..." changes a field.
- Role- and language-neutral: coding answers in your language, examples across roles, a question bank covering Java, Python, JavaScript, .NET, front end, cloud/DevOps, QA, data, ML and product.
- README: setup table and first prompts.

## interview-answers 1.0.0

First release.
- Answers interview questions in the candidate's own voice: first person, 30-60 seconds spoken, no bullets or filler.
- Grounded in the `job-search-profile` skill (or an attached resume): employers, projects and years come only from there; no invented numbers.
- Modes: Answer (default), Mock interview, Drill, JD prep, and Stories setup for behavioral questions.
- References for coding (Java 17+, SQL, React, Angular), system design, behavioral and HR answers, plus a question bank.
- `update.sh` checks this repo's VERSION once per chat and uses the newer copy when there is one.
