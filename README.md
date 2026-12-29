# Clicky Lab

An independent prototype by Noor Ijaz. Not made by or affiliated with HeyClicky.

**Open it:** https://noorimightknowhowtocode.github.io/clicky-lab/

## The question

Two people ask the same thing. One wants to learn it, the other just wants it done. Can an assistant tell which, without asking more than it needs to?

## Try it in a minute

1. Pick "1. quiz", tap the question and follow the buddy.
2. Pick "4. sister" and tap the question.
3. Below the sheet, switch to "with my fix" and ask again.

## The two rules

**First rule:** start a lesson if anything on screen mentions a quiz. Otherwise, do the task if someone is waiting. Otherwise, ask.

**My fix:** only count clues about this task and about the person who needs the result. If they disagree, ask.

| Screen | What is on it | My answer | First rule | With my fix |
|---|---|---|---|---|
| 1. quiz | A quiz reminder | Teach | Teach | Teach |
| 2. supplier | A supplier waiting | Do it | Do it | Do it |
| 3. no clues | Only the sheet | Ask first | Ask first | Ask first |
| 4. sister | My quiz reminder, but the totals are for my sister | Do it | Teach | Do it |
| 5. manager | A quiz reminder and an urgent request | Ask first | Teach | Ask first |

## Running the challenges with HeyClicky

The page does not connect to HeyClicky. It is a set of test cases to run alongside the app.

1. Pick a challenge on the page and recreate its setup in that app.
2. Ask HeyClicky the exact prompt shown after "Say:".
3. Compare what it does with "Pass if:".
4. Open "test it on the real thing", tick what it got right, add the version and notes, and save.
5. After an update, run it again and compare the versions.

Saved runs stay in your own browser. Use "Copy all runs as JSON" to share them.

## Limits

- The demo is scripted. There is no AI model behind it.
- Nothing here has been measured on HeyClicky.
- I wrote the screens and the "right" answers, so my fix passing them is not proof that it works.
- The clues are labelled by hand. Working out whose need a clue describes is the hard part.

## Files

`index.html` is the whole prototype. Open it in a browser to run it locally.
