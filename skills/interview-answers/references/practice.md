# Practice log and weak spots

Each Rate writes one doc so the user can see progress and Claude can pick what to drill next. Only when the Interview Profile exists; otherwise rate in chat and skip logging.

## The doc: `practice/<id>`

`{question, topic, score, fix, mode, date}`. Id: `p-` plus YYYYMMDD plus a short slug. `topic` is one or two words from the question bank's headings or the profile's skills ("Spring", "System design", "Behavioral: conflict"). `score` 1-5. `fix` is the single biggest thing that cost points, under 12 words. `mode` is "mock", "rate" or "real" (a real interview, `debrief.md`). Write it after the reply, one `set` call, no confirmation line.

## Scoring (be honest; a 5 is rare)

| Score | Means |
|---|---|
| 5 | Answers it in the first sentence, one real example, right length, nothing to cut. |
| 4 | Solid; one fix (a bit long, example thin, weak close). |
| 3 | Gets there, but vague, generic or a menu of options. |
| 2 | Misses part of the question, overclaims, or rambles past twice the length. |
| 1 | Wrong, or doesn't answer the question. |

## "What should I practice?"

List the `practice` collection. Topics that went badly in a real interview (`mode: "real"`, 1-2) come first, then weakest by average score, counting only the last 5 per topic, and only topics tried at least twice (or once with a 1-2). Reply with the 2-3 weakest, each one line: topic, average, the most repeated `fix`. Then offer a 5-question drill on the first, from `question-bank.md`, in Mock style so the new scores are logged. Under 3 entries: say so and start a mixed 5-question mock instead.
