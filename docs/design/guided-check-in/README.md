# Guided check-in (design in progress)

> **Status, 29 Nov 2026: design only. Nothing here is built in the app yet.**
> The team is still working on the design. Don't change app code for this flow until the team
> agrees the design. The app's current check-in (wheel, then activities) stays as it is.

The 18 Nov 2026 team meeting proposed changing the check-in from "pick one feeling, then do
activities" to a guided path. The person picks a feeling, or says they're not sure. They see what the
feeling can feel like, pick more specific words, sketch it and mark where they feel it in the body.
Then they do an activity and leave short feedback.

![All screens of the guided check-in mock-up](overview.png)

## What's in this folder

| File | What it is |
| --- | --- |
| [overview.png](overview.png) | All 10 mock-up screens on one page, with notes. |
| [screens/](screens/) | Each screen as a phone-size PNG (390 × 844 at 2x). |
| [mockup/](mockup/) | Each screen as a standalone HTML page. Open it in a browser. The wheel and body map are SVG, so you can copy their exact shapes. |
| [body-outline.svg](body-outline.svg) | The body map outline on its own (viewBox 300 × 500). |
| [content-placeholders.md](content-placeholders.md) | Draft hint lines, specific words and "not sure" lines for all 8 feelings. These are placeholders for the team to write. |
| [proposed-changes-2026-11-18.md](proposed-changes-2026-11-18.md) | What the meeting proposed, item by item, with times in the recording. |

## The flow

**Main flow**

1. **Pick a feeling.** This is the same wheel as the current app: soft petals, icons, "Not sure" in
   the middle and the "Choose My Emotion" button.
2. **I might feel / I might react.** The wheel shrinks to the top and two short lists show below it.
   Tapping another petal on the small wheel switches the feeling. The buttons are "Yes, this fits"
   and "Not quite, choose another".
3. **More specific words.** Tick one or more words, for example Scared and Nervous.
4. **Sketch the feeling.** "It seems like you feel scared and nervous. What does it look like?" This
   reuses the existing sketch pad. Skip is always there.
5. **Where in your body.** Tap dots anywhere on a plain body outline, from head to hands and feet.
   There are no colours or labels. Clear dots, Skip or Next.
6. **Activity.** The same activity screen as today. Its heading names the words picked ("For feeling
   scared and nervous").
7. **Feedback.** Write a few words or sketch, then Submit. Submit stays off until there is text or a
   sketch. "No thanks" is always there.

**"I'm not sure" path** (tap "Not sure" in the middle of the wheel)

- **A1 · Tick what fits.** Lines under "I might feel" and "I might react", with no feeling names.
- **A2 · Suggestion.** "From what you ticked, this sounds like Fear." The suggested feeling is
  highlighted on the small wheel. "Yes, this fits" goes to screen 3, then the main flow. "Show me
  another" shows the next best match. "I'm still not sure" goes to A3.
- **A3 · Still not sure.** "That's okay. You don't need a name for it." It goes straight to the sketch,
  then the body map, then a gentle activity that suits any feeling. Nobody is forced to name a
  feeling.

How A2 picks the suggestion is described in
[content-placeholders.md](content-placeholders.md#screen-a1-im-not-sure-lines).

## Decisions so far

- **One main feeling, plus several specific words.** The mock-up is drawn this way. The other option
  from the meeting, picking 2 main feelings, is still open (see below).
- **"Not sure" is the centre of the wheel.** Tapping it opens the "I'm not sure" path. The meeting
  first suggested two buttons above the wheel ("I know" / "I'm not sure"). That toggle was taken out of
  the mock-up to keep the wheel as it is in the current build. It can come back if the team prefers it.
- **The wheel stays exactly as in the current build** (`src/components/wheel/emotion-wheel.tsx`). The
  small wheel on screens 2 and A2 is the same wheel drawn smaller.
- **Body map is a full front-facing figure**, traced from the team's Emotions Body Map reference
  worksheet. It has arms slightly out, open (mitten-shaped) hands and feet turned out, drawn in the
  app's grey line (#9AA0A4) on white.
- **Same simple, uncolourful style as the app today**, with one idea per screen. Colours, spacing and
  fonts come from `src/theme`.
- **The hint lines, specific words and "not sure" lines are placeholders.** The team writes the real
  ones.

## Still open

1. Allow picking **more than one main feeling**? The meeting worried about too many options (the
   "hospital reception" comparison: guide people to the one thing that fits now).
2. **Body map** in the first version, or later?
3. **Who writes the content:** the hint lines, the specific words, the "not sure" lines, and plain
   meanings for Anticipation, Disgust and Trust. Also, where does guilt go?
4. Which **activities** go with which specific words?
5. A **"Not sure" button on the daily notification**? It was raised in the meeting, but nothing was
   agreed.

## The team's plan

The plan from the meeting: agree on the mock-up, then build it quickly, then test with 10–15 people
(for example a classroom) for 1–2 weeks. After that, change what the tests show and meet again.

## Notes for whoever builds it later

These notes are not instructions to build now. They are only for when the design is agreed.

- Reuse what exists. The wheel is `EmotionWheel` (`size`, `selected`, `onSelect`). The sketch pad is
  `SketchCanvas` and `SketchToolbar`, and the sketch store's `save()`. The "Need help now?" link is
  `HelpLink`. The activity screen is `src/app/session.tsx`, and feedback is `src/app/feedback.tsx`.
- New screens are new routes in `src/app/`. Register them in `src/app/_layout.tsx`.
- The current wheel starts a session straight away (`begin(emotionId)` in `src/app/(tabs)/home.tsx`).
  The guided flow would start the session after the body-map step. A quick check-in from a
  notification (`src/reminders/use-reminders.ts`) can keep starting a session straight away.
- Session summaries sync to Supabase with fixed columns (`src/backend/sync.ts`). Saving the picked
  words or body-map dots to an account needs new columns there first. On the device they can be
  stored with the session.
- Body-map taps can be stored as fractions of the outline's box (x / 300, y / 500), so they work at
  any screen size.
- Each tester release bumps `version` in `app.json` and `package.json` and adds a section to
  `CHANGELOG.md` (a test checks this).
