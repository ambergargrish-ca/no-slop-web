# Forms and flows

The text input is the most used control on the web, and a search or booking flow is where people decide to stay or leave. Both are easy to get almost right.

## The text input

1. **Label outside, always visible.** A placeholder is a hint, not a label: it disappears the moment someone types, and then nobody knows what the field was. Use `<label for>` above the field; the placeholder can show an example (`name@example.com`).
2. **44px tall, 16px text.** A comfortable target, and no iOS zoom on focus (mobile-details 1).
3. **A real focus ring.** A 2px outline in the accent colour with a 2px offset (`outline: 2px solid var(--accent); outline-offset: 2px`). A slightly darker border or a faint shadow is easy to miss.
4. **A border you can see at rest.** The resting border needs 3:1 contrast against the field and its background (WCAG 1.4.11). Pale grey borders (around 1.5 to 2:1) make empty fields invisible.
5. **Errors after blur.** Check when the person leaves the field, link the message with `aria-describedby`, mark the field `aria-invalid="true"`, and clear the error as soon as the value is fixed (interaction-details 7).
6. **Right type, right autocomplete.** `type="email"` with `autocomplete="email"`, `type="tel"` with `autocomplete="tel"`, `autocomplete="one-time-code"` for codes (mobile-details 3, 5). Autofill does half the work.

## Search and booking flows on a phone

Five decisions sit behind a good mobile search (places, tables, appointments, products):

1. **One task per screen.** On a phone, tapping the search opens a full-screen sheet with nothing else on it. The page behind stays where it was.
2. **One question at a time.** Where, then when, then who. Each answered step folds to one line ("When · Fri, 7:30 pm") that can be tapped to change.
3. **The count lives on the button.** The primary button shows the live result count as filters change ("Show 9 places", "Show 3 restaurants"), so people see what is left before they commit and never hit a dead end.
4. **Keep the thumb low.** Primary actions and the map/list switch sit in the bottom third. One floating pill switches between map and list.
5. **Fill the empty state.** Before typing: recent searches (one tap repeats the whole search, dates and party included), "Near me", and a few nearby picks. Zero keystrokes for a returning visitor.

## Pricing tables

Three identical cards with a badge on each, twelve repeated ticks and three gradient buttons is the generated pricing page.

1. **One tier gets the highlight.** Lift it slightly (a step forward, a stronger border); the others stay quiet. It anchors the choice.
2. **One badge, or none.** "Most popular" on one card only. A badge on every card is a badge on none.
3. **List what changes, not what repeats.** The higher tiers start with "Everything in Starter, plus" and list only the differences, so the comparison reads in seconds.
4. **One primary button on the page.** The highlighted tier gets the filled button with a specific label ("Start with Team"); the others are outlined ("Choose Starter", "Talk to sales").
5. **Write the saving in money.** "Save $98 a year" beats "-17%". Show the crossed-out monthly price next to the annual one, and do the arithmetic for them.

## Command menus (⌘K) that feel instant

1. **Last results first.** Show what's already known (recent picks, this screen's sections, cached results) the instant it opens, then refresh in place. Never an empty list, never a spinner in the middle.
2. **A progress line, not a spinner.** A thin moving line under the search box while fresh results load; the list stays usable.
3. **The bottom bar names the action.** It says what Enter will do for the highlighted row ("Open Bookings ↵", "Copy to clipboard ↵") in the same place every time.
4. **A second palette for more actions.** ⌘K (or a menu key) on a row opens its other actions, each showing its shortcut, so people learn the keys.
5. **Blur what's behind, don't black it out.** A light tint with a background blur keeps the context visible; a dark veil makes people lose their place.

## AI chat that doesn't look generated

The default AI chat (purple header, robot avatar, "Hi there! How can I help you crush your goals today?", a wall of text) is instantly recognisable.

1. **Start with the task, not the bot.** A plain question as the headline ("What are we working on?") and three or four real starting prompts as chips. No "AI Assistant · Online" bar, no emoji greeting, the brand's own palette.
2. **Show each step, then fold it.** Steps appear as they happen in plain words, then collapse into one line with the time ("Thought for 4s", "Worked through 3 steps in 4s"). See motion-details, Steps show the work.
3. **Cite every claim.** Numbers and facts carry a small numbered marker or chip that names where they came from (their own sales, their calendar, a document). If the data doesn't say it, the assistant says so.
4. **Lay out before it streams.** Reserve the space for the answer and any card or chart, so the page never jumps as text arrives.
5. **Make the plan a thing, not a paragraph.** When the answer is a plan, schedule, comparison or trend, render it as a card, list or small chart with its own actions (add to calendar, schedule it), and keep the prose to a sentence or two.
6. **Optimistic and pre-emptive.** The person's message appears instantly; edits to a plan show at once and roll back if they fail; the assistant offers the obvious next step as a button.

## Choosing the control: does it act now, or on Save?

Ask that one question first, then pick:

- **Switch:** acts the moment it flips. Never put a Save button behind a switch. Give it `role="switch"`.
- **Checkbox:** means nothing until the person presses Save. Settings forms are checkboxes.
- Never mix the two in one form: nobody can tell which settings are already live.
- **Radio buttons:** one choice out of up to five, all visible. No click to reveal them.
- **Select (drop-down):** more than five options, where radios would push the rest of the form off screen.
- **Segmented control:** two to four exclusive options that change a view (Day, Week, Month). Side by side, one tap each, the choice always in view.
- **Parent checkbox:** three states. All children on: checked. None: empty. Some: a dash (`indeterminate`). Clicking the dash turns every child on. Most apps skip the dash and show the parent empty, which lies.
- **The label is part of the control.** Tap the words and the box toggles. The whole row is the target, at least 44px tall. A 16px box on its own gets missed by every thumb.
- One exception: a to-do or checklist tick may save at once. It marks a task done; it is not a setting.

## Code entry (sign-in codes)

The difference between a code screen that feels AI-made and one that feels finished:

1. **One input, drawn as boxes.** A transparent input over six cells keeps paste, autofill and screen readers working. Show the active cell with an accent ring and a blinking caret.
2. **Autofill.** `autocomplete="one-time-code"`, `inputmode="numeric"`, and a last line in the text: `@yourdomain #123456` (see `mobile-details.md`).
3. **Send on the last digit.** No Verify tap after autofill. Keep the button for people who prefer it.
4. **A visible state for each step.** Checking: the digits fade gently. Wrong: the digits stay for a moment in red, the row shakes once, then clears and refocuses for another try. Right: a tick replaces the boxes before moving on.
5. **Clean surface.** No gradient card, no extra borders, no decorative background. The code is the only thing on the screen that matters.
6. Anything asked for besides the code (a name, say) goes on the step before, or it gets skipped when the code fills and sends itself.
7. Respect `prefers-reduced-motion`: no shake, no pop.

## Checks

- Every field has a visible label, a 3:1 border, a 2px focus ring and the right type and autocomplete.
- Errors appear on blur, are announced, and clear when fixed.
- On a phone, search opens as a full-screen, step-by-step sheet with a live count on the button and recent searches before typing.
- Pricing: one highlighted tier, at most one badge, differences only, one filled button, savings in money.
- Command menu: results on open, progress line, action bar with its key, blurred backdrop.
- AI chat: task-first welcome, steps folded with time, every claim cited, no layout jumps, plans rendered as cards.
- Switches act at once and have no Save button; settings that wait for Save are checkboxes; the two never share a form.
- Up to five options are radios, more are a select, two to four view options are a segmented control; parent checkboxes have the dash state.
- Every checkbox, radio and switch row is a 44px target and its label toggles it.
- Code screens: one input, autofill, send on the last digit, checking, wrong and right states.

## Credit

Control choice and code entry: prompted by two short design videos ("five controls, one question" and "Day 2 of removing AI slop: the OTP screen"), creators not named on screen. Prompted by "The perfect text input", "Airbnb-style search, recreated", "Typography is a system" "De-AI your UI: pricing" videos, Charles Liu's "Removing AI slop, day 5" (AI chat), and designmotionhq's Raycast teardown (command menus) by designmotionhq. The guidance here is written for this skill.
