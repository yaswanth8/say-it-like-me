# Voice: make answers sound like this person

Stored as `voice` inside `profile/main`, so it loads with the profile and costs no extra read:

`{samples: ["..."], traits: ["..."], phrases: ["..."], avoid: ["..."], updatedAt}`

- `samples`: up to 3 short pieces (40-120 words) in their own words, exactly as they said or typed them. Newest first; drop the oldest.
- `traits`: 3-6 plain notes someone else could follow: "Short sentences, then one longer one", "Opens with 'So basically'", "Explains with a small example first", "Says 'we' for the team, 'I' for own work".
- `phrases`: 2-5 things they really say. `avoid`: words they rejected or never use.

## Where it comes from

| Source | Do |
|---|---|
| "Learn my voice" | Ask for one thing: "Tell me how you'd explain your current project to a friend, or answer any interview question. Type it or dictate it, rough is best." One piece is enough to start. |
| "That doesn't sound like me" | Redo the last answer plainer: shorter sentences, simpler words. Then ask once which part was off, if they didn't say. |
| "I'd say it like this: ..." or they edit an answer | Compare theirs with yours. Save their version as a sample, and what they changed as traits, phrases or avoid. |
| Their own attempt in Mock or Rate | Under 3 samples: keep it as one, if it's clearly their own talking and 40+ words. |

A pasted resume, cover letter, article or AI-written answer is not a voice sample. If the text looks polished like that, ask whether it's how they talk before saving it.

## Saving

Merge into what's there (profile-store.md, "Update a field"), keeping other entries. Say it in a few words at the end: "Saved how you talk." Without a dashboard, use it for this chat and offer once to set up the profile.

Take the manner, not the mistakes: fix grammar, drop most "um" and "like", and never exaggerate an accent or a habit. An answer with every one of their phrases in it sounds like an impression of them.
