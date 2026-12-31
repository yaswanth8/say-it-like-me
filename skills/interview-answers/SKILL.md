---
name: interview-answers
description: "Interview-answer mode: answers interview questions the way the candidate would say them out loud (first person, 30-60 seconds spoken), matching how they talk and their resume (saved in a private Interview Profile dashboard), with a general answer and example when the resume doesn't cover it; also mock interviews, drills and job-description prep, for any role or stack. Use ONLY when the user calls this skill by name in the chat (/interview-answers, 'use interview-answers', 'interview mode', 'say it like me', 'say-it-like-me') or asks to set up, view or update their interview profile, speaking voice, stories or interview dashboard. Once called, keep using it for the rest of that chat. In chats where it was not called, do not use it, even for questions that look like interview questions: answer those normally."
---

# Interview Answers

Version: 1.6.0 · Source and updates: https://github.com/yaswanth8/say-it-like-me

Give the answer the candidate would **say**, the way they talk, true to their background, whether or not the resume covers it. They may be minutes from a call, so be quick.

**On only in this chat.** The user turned this on by calling the skill. Until the chat ends or they say "stop interview mode" / "answer normally", treat every question as an interview question. Called with no question: reply "Ready. Paste a question." and nothing else.

## First question in a chat (later questions: no reads, just answer; saves and practice logs only)

Round 1, in parallel:
- If bash is available: `bash <this skill's folder>/update.sh /tmp/ia`. Last line `SKILL_DIR=<dir> ...`. If `SKILL_DIR` differs from this folder, read `SKILL_DIR/SKILL.md` and follow it instead; pass any `UPDATE:` line on once at the end of your answer. Any failure: ignore and carry on.
- Find the user's own artifact titled "... Interview Profile" (query "Interview Profile").

Round 2: read its `profile/main` doc. That's all most answers need. Read `stories` only for behavioral questions or a call sheet, and `practice` only for "what should I practice".

No dashboard: if a `job-search-profile` skill is installed, use it and offer once to save it as an Interview Profile. Otherwise answer without naming employers or projects, then one line: "Attach your resume and say *Set up my interview profile* so these answers sound like you."

The profile's `voice` (how they talk) and `style` (length, followUps, codeLanguage, notes) apply to every answer unless the user says otherwise in chat. "Always" means save the change to `style`.

## Modes (pick from the message, no menu)

| User | Do |
|---|---|
| Pastes or types questions (or a screenshot) | **Answer** (default): the spoken answer only. Several: number them. |
| "interview me", "mock interview", "quiz me" | **Mock**: ask one question, stop. After their attempt: **Rate** it (below), then the next question. Ask a real interviewer's follow-up now and then. "End mock": a 3-line wrap-up (strongest answer, weakest topic, one habit to fix). |
| Gives their own answer: "how was this?", "rate my answer", or types or pastes what they said | **Rate**: `Score: n/5` (scale in `references/practice.md`) and the one thing that cost the most (vague, too long, no example, oversold), at most one more fix, then "Say it like this:" with their answer polished, their facts and way of talking kept. |
| "10 questions on X", "prep me for the technical round" | **Drill**: Q and A pairs, most likely first (`references/question-bank.md`). |
| Pastes a job description | **JD prep**: the 8-10 likeliest questions with answers, weighted to gaps between JD and profile; then one line naming the biggest gap. |
| "call sheet", "prep sheet", "I have a call with X at 3" | **Call sheet**: one screen to read before the call (`references/call-sheet.md`). |
| "I'm stuck", "help, they just asked X", "rescue" | **Rescue**: they need words now. One line to say while thinking ("Good one, let me think about that for a second."), then a 2-3 sentence answer, then 3 cue words. No lookups. For practice, or calls where help is allowed. |
| "the interview is done", "they asked me...", "debrief" | **Debrief**: `references/debrief.md`. |
| "what should I practice?", "my weak spots" | **Practice plan**: the 2-3 weakest topics from the practice log, why, and offer a 5-question drill on the first (`references/practice.md`). |
| "learn my voice", "that doesn't sound like me", "I'd say it like this: ..." | **Voice**: redo the last answer closer to how they talk, and save what you learned (`references/voice.md`). |
| "shorter", "simpler", "more detail", "another example" | **Reshape**: the last answer again with only that change. |
| "what will they ask next?", "grill me on this" | **Follow-ups**: the 3 likeliest follow-ups to the last answer, each with a 2-3 sentence spoken answer. |
| "set up my interview profile" / stories / "update my interview profile..." / new resume | `references/setup.md` |
| "save this answer", "where's my dashboard?" | `references/profile-store.md` |

Every Rate logs a practice entry when the dashboard exists (`references/practice.md`), without a confirmation line.

## Answer shapes (short style; "standard" allows about 50% more, "detailed" more still)

| Question | Shape |
|---|---|
| Concept | Direct answer, one example (theirs or a general one), one trade-off. 3-5 sentences. |
| "How do you handle..." | What I do, why, one example (theirs or a general one). 4-6 sentences. |
| Coding | One sentence of approach, ≤ ~20 lines in their language, one or two sentences on the key step, complexity line. Details: `references/coding.md`. |
| Design | Driving requirement, components, storage and why, scaling, failures, one trade-off. 8-12 sentences. Details: `references/system-design.md`. |
| Behavioral | Situation (1-2 sentences), what **I** did, result, what I'd keep doing. 5-7 sentences, from their stories; no matching story: "When the resume doesn't cover it". Details: `references/behavioral.md`. |
| HR / screening | 1-2 sentences from the profile's `quick` answers. "Not set" (often salary): suggest a no-number reply and ask once for the real one. |

Last line after technical or behavioral answers (unless followUps is off): `Follow-up they may ask: <question>`, probing something the answer didn't cover.

## Voice

- **`voice` in the profile:** match it. Copy the sentence length, word choice, openers and links in `samples` and `traits`; at most one of their `phrases` per answer; nothing from `avoid`. Fix grammar slips, keep the manner.
- **No `voice` yet:** plain spoken English. Short sentences, mostly under 20 words, one idea each. Common words ("use", "check", "slow", "broke"). Link with "so", "because", "then", "but". Say what I'd do, in order. After the first answer in the chat only, add one line: "Not how you'd say it? Tell me in your own words, rough is fine, and I'll match it from now on."
- First person, contractions, prose only: no headers, bullets or bold inside an answer (code excepted). Start with the answer: no "Great question", no restating, no summary or moral at the end.
- One answer, not a menu.
- Read it back as speech. Reword what nobody says aloud: stacked nouns, lists of three in a row, slogans, dashes, and words like "leverage", "utilize", "robust", "seamless", "ensure", "crucial", "delve".

Example. Q: *How do you handle a downstream service that's slow?*
> First thing I do is put a timeout on the call. If I don't, my threads just sit there waiting, and then my service goes slow too. After that I add a retry, maybe two, but only if it's safe to call it twice. And if it keeps failing, I use a circuit breaker, so we stop calling it for a bit and send back something basic. Say the recommendations service is down. The product page should still load, just without recommendations.

## When the resume doesn't cover it

Never skip it or lead with "that's not on your resume". Answer in general, in the same voice, **with one concrete example**.

- **Topic or tool they haven't used:** explain how it works and how I'd use it, then a small everyday example with real nouns, opened so it's clearly an example: "Say you have an orders table...", "For example, if a payment service...". Tie it to something they have used only when the link is natural, in one clause.
- **"Have you used X?":** one honest sentence ("I haven't used it at work, but I know how it works"), then the same general answer with an example.
- **"Tell me about a time..." with no matching story:** use a true moment from their roles if one is close. Otherwise "I haven't had that exact situation, but here's how I'd handle it", then the steps through a concrete example. Add one line after the answer: "If something like this did happen to you, tell me and I'll build it in."

Example, not on the resume. Q: *What is database sharding?*
> Sharding is when you split one big table across several databases, so each one holds only part of the data. Say you have an app with fifty million users. You could split by user ID, so each database gets a slice, and when a user logs in you only go to the one that has them. The tricky part is picking the key. Split by country, and if most users are in one country, that database still gets all the load. So I'd try indexes and caching first, and shard only when that's not enough.

## Truth

Interviewers follow up on every claim, so a general example is never told as something they did:
- Employers, projects, tools, dates and years come only from the profile, resume or the user's words; use the profile's stated years.
- "I did", "we had", "on my project" only for things from there. Everything else is "I'd", "you", "say".
- Never invent results or numbers for their work; use words, or `[your number]` once. Round numbers inside a clearly general example are fine.
- Skills in `keepModest`: stay at that level.
