# Proposed changes from the 18 Nov meeting

18 Nov 2026. Copied from the review draft. Where later design work changed something, see
[README.md](README.md) ("Decisions so far"). For example, 1.1 is now the "Not sure" centre of the wheel
rather than two buttons.

Draft for review. Nothing has been built yet. Each item says what was said (with the time in the recording), then a suggested way to build it. The recording is mostly Nepali, so this is based on a machine translation to English; items marked **Uncertain** are ones where the audio or translation was not clear enough to be sure. Please correct anything I got wrong.

## The big picture

The meeting moved the check-in flow from "pick one feeling, go to activities" to a guided path: pick a feeling (or say you're not sure), see what that feeling can feel and look like, narrow it to more specific words, sketch it and notice it in the body, then do an activity. The team agreed to make a one-page mock-up of the new flow first, review it together, then build it and test with real people (55:12, 68:54, 77:01).

## 1. Feelings wheel

### 1.1 "I'm sure" or "Not sure" at the start

**What was said (26:30 to 29:40):** People find it hard to name their feeling. Offer two easy choices at the start: "I know what I'm feeling" and "I'm not sure". Both paths end up at the same place, but "not sure" gives more help to work it out, to remove friction at the beginning. **Suggested build:** Two quiet buttons above the wheel. "I know" works as today. "Not sure" opens the wheel with the "I might feel / I might react" hints (1.2) shown straight away, so the person can recognise themselves before picking.

### 1.2 "I might feel" and "I might react" for each feeling

**What was said (27:05 to 29:40, 33:40 to 34:15, 35:18):** For each of the 8 feelings, show two short lists: what you might feel (for example tense, heavy) and how you might react (for example pull away, snap at people). This helps people with low emotional literacy confirm the feeling. **Suggested build:** Add two short lists to each feeling in `src/content`. Written in plain words, 3 to 5 lines each. Needs the team's wording for all 8 feelings.

### 1.3 Wheel shrinks after a tap, hints shown below

**What was said (33:40 to 34:15, 59:02 to 59:44, 60:46):** The current single-page design is hard to read on a phone. After tapping a feeling, the wheel gets smaller and moves to the top, and the two columns ("I might feel" and "I might react") appear below. Tapping the small wheel makes it big again so you can choose a different feeling. Tapping outside goes back. **Suggested build:** One screen with an animated wheel (big to small at the top), hint columns underneath, and a Continue button. Simple and uncolourful, matching the current style.

### 1.4 More specific feeling words (secondary feelings)

**What was said (31:41 to 32:05, 48:49 to 49:30, 56:15):** After the main feeling, let people tick more specific words, for example scared, nervous, anxious, disappointed. Then the next screen says "It seems like you feel scared and nervous". **Suggested build:** A short list of 4 to 6 tickable words per main feeling, then a summary line on a fresh page. Needs the team's word list.

### 1.5 Plain-language meaning for confusing feelings

**What was said (04:12 to 04:37, 21:26 to 22:08, 25:30 to 25:40, 34:54):** Testers were confused by Anticipation, Disgust and Trust. Disgust made more sense described as "disapproving, judgemental, critical". Guilt came up as an important feeling that is hard to place on the wheel. **Suggested build:** One plain line under each feeling name. **Uncertain:** where guilt should sit (a specific word under Sadness or Fear?) was not decided.

### 1.6 Keep the 8 main feelings

**What was said (56:27 to 56:38):** The team counted and confirmed 8 main feelings. **Suggested build:** No change. **Uncertain:** whether the separate "Confused" option stays, now that "Not sure" (1.1) does a similar job.

## 2. More than one feeling at a time

**What was said (37:11 to 38:14, 47:24 to 50:46, 52:00 to 54:28):** People often feel two or three things at once (sad and scared, anxious and disappointed). Ideas were to let people pick 2 or 3, show them together ("you chose anxious and disappointed"), and give activities that fit mixed feelings, possibly a set of 10 to 20 universal activities. Today there are 6 activities for Sadness and Fear. **The concern raised (38:23 to 43:15):** Too many options can overwhelm people, who try everything and don't come back. The hospital comparison: reception sends you to the one department you need. So the app should guide people to the one thing that fits now. **Suggested build:** Allow up to 2 main feelings (or several specific words), but give one short, guided activity path, starting with the feeling that is strongest. Keep "go back and choose another" always available (48:08 to 48:20). **Uncertain:** the team did not settle this; it was left to the mock-up (54:42 to 55:48). This is the main decision for you.

## 3. Sketch the feeling

**What was said (62:11 to 62:21, 69:05 to 70:14, 73:04 to 73:52, 75:20 to 75:38):** After choosing the feelings, ask "What does scared and nervous look like?" and let them sketch it, before the activity. Sketching felt good to testers and helps clarity. Sketching works better than typing for people who aren't comfortable writing in English. Sketching at the start, middle and end was called a unique strength of the app. **Suggested build:** Reuse the existing sketch pad as a step after the feeling summary, with a Skip button. Save the sketch with the check-in. **Also floated (73:29 to 73:45, 76:22 to 76:37):** an opening question like "What is one thing bothering you most?", answered with a sketch. **Uncertain** whether this replaces or adds to the current first-run sketch.

## 4. Where do you feel it in your body

**What was said (05:43 to 16:58, 37:59 to 38:14, 69:19 to 70:20):** A long discussion about body awareness: emotions show up in the body (heavy shoulders with stress, solar plexus with anxiety, throat with blocked communication). Body maps with warm and cool colours were shown. Many people have little body awareness, so starting with the body is hard. The agreed idea: after the feeling is chosen, ask "Where do you feel it in your body?" on a simple body outline where they can tap a dot anywhere, or skip. **Suggested build:** A plain grey body outline (front only) on the same page as or after the sketch, tap to place dots, Skip button, saved with the check-in. No colours or chakra labels. **Uncertain:** whether this goes in the first version (71:43 to 72:06 sounded like "let's leave this out at first", but the audio is unclear).

## 5. Activities

**What was said (49:38 to 50:46, 57:04 to 57:24):** Activities should match the chosen feeling or mix; around three activities per feeling. Questions to answer: does the person actually feel it, and is the activity a sensible next step after it. **Suggested build:** Keep the current activities; link them to the specific words from 1.4 once the team gives the mapping. No new activities until the mock-up is agreed.

## 6. Feedback after an activity

**What was said (63:33 to 67:41):** At the end, the person either writes a short message or makes a sketch, then taps Submit. If they don't want to, "No thanks" or Skip. A blank form shouldn't be submitted. **Suggested build:** End-of-session card with a text box and a "Sketch instead" option. Submit is enabled only when there is text or a sketch; "No thanks" is always there.

## 7. Notifications and daily reflection

**What was said (01:31 to 02:09, 44:43 to 45:15):** A tester got the 8 o'clock reminder, had mixed feelings and wasn't sure which notification button to tap, so skipped it. Also discussed: checking in once a day versus several times, since feelings change during the day. **Suggested build:** Possibly add a "Not sure" button on the notification that opens the new guided flow. **Uncertain:** the audio is unclear here, and no change was agreed.

## 8. Write how you feel, and AI suggests the feeling

**What was said (23:15 to 23:48):** An idea to let people type how they feel and have AI suggest which feeling it is. One person said they would try it out with AI to see if it works. **Suggested build:** Not for now. Park it until the guided flow is tested, since it needs a server and careful privacy handling.

## 9. Design

**What was said (35:46 to 36:45):** Keep the design clean and minimal, with little content per screen. Brainstorm the design together before building. **Suggested build:** Same simple, uncolourful style as today. One idea per screen.

## 10. Testing plan

**What was said (20:10 to 21:01, 26:08 to 26:21, 55:06 to 55:48, 77:01 to 77:14):** Real-use testing matters more than app testing. Plan: make a one-page mock-up, review it, build it quickly, test with 10 to 15 people (for example a classroom) within a week, run it for 1 to 2 weeks, then change what the tests show. Then meet again for the next version. **Suggested build:** Make the mock-up first (one image of the whole new flow) for the team to review.

## Decisions needed

1. Multiple feelings (section 2): allow up to 2 main feelings with one guided path, or keep one main feeling plus several specific words?
2. Body map (section 4): in the first version, or later?
3. Who writes the content: the "I might feel / I might react" lists, the specific words, and the plain meanings for the 8 feelings.
