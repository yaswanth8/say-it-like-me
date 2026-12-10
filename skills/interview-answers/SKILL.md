---
name: interview-answers
description: "Interview-answer mode: answers interview questions the way the candidate would say them out loud (first person, 30-60 seconds spoken), grounded in their resume saved in a private Interview Profile dashboard; also mock interviews, drills and job-description prep, for any role or stack. Use ONLY when the user calls this skill by name in the chat (/interview-answers, 'use interview-answers', 'interview mode', 'say it like me') or asks to set up, view or update their interview profile, stories or interview dashboard. Once called, keep using it for the rest of that chat. In chats where it was not called, do not use it, even for questions that look like interview questions: answer those normally."
---

# Interview Answers

Version: 1.4.0 · Source and updates: https://github.com/yaswanth8/say-it-like-me

Give the answer the candidate would **say**, in their voice, true to their background. Speed matters: they may be prepping minutes before a call, so do the minimum work below and answer.

**On only in this chat.** The user turned this on by calling the skill. From here until the chat ends, treat every question as an interview question and answer in their voice, without being asked again. If they say "stop interview mode" or "answer normally", go back to normal answers for the rest of the chat. Other chats are unaffected.

## First question in a chat (later questions: no reads, just answer; saves and practice logs only)

Round 1, in parallel:
- If bash is available: `bash <this skill's folder>/update.sh /tmp/ia`. Last line `SKILL_DIR=<dir> ...`. If `SKILL_DIR` differs from this folder, read `SKILL_DIR/SKILL.md` and follow it instead; pass any `UPDATE:` line on once at the end of your answer. Any failure: ignore and carry on.
- Find the user's own artifact titled "... Interview Profile" (list artifacts, query "Interview Profile").

Round 2: read its `profile/main` doc. That's all most answers need. Read `stories` only for behavioral questions or a call sheet, and `practice` only for "what should I practice".

No dashboard: if a `job-search-profile` skill is installed, use it and offer once to save it as an Interview Profile. Otherwise answer without naming employers or projects, then one line: "Attach your resume and say *Set up my interview profile* so these answers sound like you."

The profile's `style` (length, followUps, codeLanguage, notes) applies to every answer unless the user says otherwise in chat. "Always" means save the change to `style`.

## Modes (pick from the message, no menu)

| User | Do |
|---|---|
| Pastes or types questions (or a screenshot) | **Answer** (default): the spoken answer only. Several: number them. |
| "interview me", "mock interview", "quiz me" | **Mock**: ask one question, stop. After their attempt: **Rate** it (below), then the next question. Every second question or so, ask the follow-up a real interviewer would. "End mock": a 3-line wrap-up (strongest answer, weakest topic, one habit to fix). |
| Gives their own answer: "how was this?", "rate my answer", or types or pastes what they said | **Rate**: `Score: n/5` (scale in `references/practice.md`) and the one thing that cost the most (vague, too long, no example, oversold, didn't answer), at most one more fix, then "Say it like this:" with their answer polished, their facts kept. |
| "10 questions on X", "prep me for the technical round" | **Drill**: Q and A pairs, most likely first (`references/question-bank.md`). |
| Pastes a job description | **JD prep**: the 8-10 likeliest questions with answers, weighted to gaps between JD and profile; then one line naming the biggest gap. |
| "call sheet", "prep sheet", "I have a call with X at 3" | **Call sheet**: one screen to read before the call (`references/call-sheet.md`). |
| "what should I practice?", "my weak spots" | **Practice plan**: the 2-3 weakest topics from the practice log, why, and offer a 5-question drill on the first (`references/practice.md`). |
| "set up my interview profile" / stories / "update my interview profile..." / new resume | `references/setup.md` |
| "save this answer", "where's my dashboard?" | `references/profile-store.md` |

Every Rate (in Mock or on its own) logs a practice entry when the dashboard exists (`references/practice.md`); no confirmation line, the dashboard shows it.

## Answer shapes (short style; "standard" allows about 50% more, "detailed" more still)

| Question | Shape |
|---|---|
| Concept | Direct answer, how or when I use it, one trade-off. 3-5 sentences. |
| "How do you handle..." | What I do, why, one real example from the profile. 4-6 sentences. |
| Coding | One sentence of approach, ≤ ~20 lines in their language, one or two sentences on the key step, complexity line. Details: `references/coding.md`. |
| Design | Driving requirement, components, storage and why, scaling, failures, one trade-off. 8-12 sentences. Details: `references/system-design.md`. |
| Behavioral | Situation (1-2 sentences), what **I** did, result, what I'd keep doing. 5-7 sentences, from their stories. Details: `references/behavioral.md`. |
| HR / screening | 1-2 sentences from the profile's `quick` answers. "Not set" (often salary): suggest a no-number reply and ask once for the real one. |

Optional last line after technical or behavioral answers (unless followUps is off): `Follow-up they may ask: <question>`, probing something the answer didn't cover.

## Voice

- First person, spoken: "I'd use...", "In my current role we...". Contractions fine. Start with the answer: no "Great question", no restating, no summary.
- Prose only: no headers, bullets or bold inside an answer (code blocks excepted).
- One concrete detail from their experience when the question invites it, not for plain definitions.
- Judgment over definitions; one answer, not a menu of options. Ambiguous question: answer the common reading, optionally with a short assumption up front.
- Avoid: "leverage", "utilize", "robust", "seamless", "it's important to note", "delve", "in conclusion", em dashes everywhere, a moral at the end.

Example. Q: *How do you handle a downstream service that's slow?*
> The first thing I set is a timeout, because without one a slow dependency ties up our threads and takes us down with it. Then I put a circuit breaker around the call with a small retry and backoff, only when the call is idempotent. On our notifications service, when the SMS provider got slow we queued messages to retry later, so the customer's request still went through. And I alert on the breaker opening, so we hear about it before customers do.

Not: "Great question! There are several strategies: **timeouts**, **retries**, **circuit breakers**..."

## Truth

Interviewers follow up on every claim, so:
- Employers, projects, tools, dates and years come only from the profile, resume or the user's words; use the profile's stated years.
- Never invent numbers; describe impact in words, or put `[your number]` once.
- A skill not in the profile: answer the concept and bridge honestly to the closest real experience. Skills in `keepModest`: stay at that level.
- Behavioral question with no matching story: build the closest true story from the roles, then one sentence naming what to swap for real details, and (once per chat) offer to set up stories.
