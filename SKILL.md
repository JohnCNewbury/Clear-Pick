---
name: clear-pick
description: Use before any change someone would see on a screen, even an obvious fix. Clear Pick™ shows the decision-maker today's screen beside one to three real options; you build only what they pick.
---

# Clear Pick™

**See the difference. Make the choice.**

Clear Pick™ is John C. Newbury's method for deciding a change to a screen: the decision-maker sees the screen as it is beside the screens it could become, and picks. Nobody has to imagine a change from a description. Copyright © 2026 John C. Newbury. Licensed under the Apache License 2.0; Clear Pick™ is a trademark of John C. Newbury.

## When

Before any change someone would see in a web or mobile app: a layout, words on a screen, a colour, a new screen or window. An obvious fix too. Nothing visible is merged before the decision-maker picks.

A change no one sees needs none. Neither does a new picture of a screen in a style already picked.

## The page

- One question per decision. **Today** first, then **A**, **B**, **C**: one to three options. Mark one Recommended, with one line under the options: "Why A: …".
- Every picture is the real screen, made from the code with its real styles, fonts and components, at the size people see it. Never a sketch or a mock-up. Today is the screen as it is live now.
- Every picture shows the same data, so the only difference is the change.
- Under the question, say in plain words what changes. Keep it short: the pictures do the explaining.

## Make it

1. Copy `template/index.html` from this repository. Fill in every part in capitals; its top comment says how. Restyle it to the project if you like; keep Today first and the lettered options.
2. Take the pictures from the running code: a throwaway browser test that loads the screen with real-looking data and saves a screenshot, or a browser tool. For Today, take it from the code before your change. Delete the throwaway test afterwards.
3. Show the page to the decision-maker. Keep the page and pictures with the project's design work.
4. Send the link or the page, which option you recommend and why, and one question: pick one.

### Saving the pick

The template's **Save pick** button uses claude.ai artifact storage: when the page is published as a claude.ai artifact, it calls `window.claude.use('db')` and writes to the collection `rulings`, one doc per question id, with `decision`, `question`, `note`, `at` and `by`. For Save pick to work, the artifact must declare `{"db": {"rules": [{"path": "", "read": "view", "write": "interact"}]}, "user": {}}`.

Anywhere else (a local file, another host, a screenshot), saving is not available and the page says so: **the decision-maker tells you their pick in chat.** That is always a valid pick.

## After the pick

- Read it: from the `rulings` collection, or from chat. A note changes the pick: do what it says.
- Build exactly what was picked. A pick is the baseline to refine until the decision-maker says it is done.
- If building shows the pick cannot work as pictured, bring a new Clear Pick. Do not change it quietly.
- A pick is not permission to push, release or ship. Ask for each.

Done when: the saved pick is built, and the live screen matches the picture that was picked.
