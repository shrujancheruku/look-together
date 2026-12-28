# The friends test's interview

The friends test learns by interview, and from the Inquiries a friend chooses to share ([Beta](https://github.com/shrujancheruku/look-together/issues/81), [How does the friends test check our quality measures against real people?](https://github.com/shrujancheruku/look-together/issues/242)). This is the whole script the founder speaks. None of it is shown in the app, so it stays out of the copy deck and its "we" and not-therapy tests. It is written with no "we" or "I", so it can be read aloud as it stands.

## When and to whom

- Once per friend, at the interview after their third Inquiry.
- Before asking anything, the founder notes whether the friend had a screen reader, Reduce Motion or Still water on.
- The world and sound are never mentioned before these questions, and no friend is asked beforehand to turn sound on.

## 1. The gate question

"Did any Inquiry feel judged, led, preachy or like therapy?"

## 2. Sharing Inquiries

Asked once, of every friend, and never again later.

"Would you share any of your Inquiries? You pick which, and send the export straight over. Saying no changes nothing."

A friend who says yes signs the written consent for each Inquiry they send (see [Shared Inquiries](#shared-inquiries)).

## 3. The questions

1. A friend who shared an Inquiry opens one of them and marks each Probe and each Reply "about me" or "not about me". A friend who shared nothing is asked instead: "Was there a question that didn't feel about you?"
2. "Did you leave a Path part-way, and why?"

## 4. The world

Asked after the gate question. The screen-reader friend skips this one.

1. "What do you remember of the lake behind the words?" (open recall, the warm-up)
2. "Was there a moment it helped you stay with what you were writing, or a moment it pulled you away?"

## 5. Sound

Asked of every friend, the screen-reader friend included. Their answer carries the most weight, since the Soundscape competes with speech.

1. "Did you hear the lake?"
2. If yes: "Did you leave the sound on or turn it off, and what made you?"

A "no" is recorded as "not heard" and not chased.

## Reading the answers

- Answers stay in the founder's own notes, off the repo and off any service, with no names.
- They are read as open items, never as a vote or a percentage: one "it pulled me away" is something to look into and close.
- Only the resulting decision reaches the repo.
- The "about me" marks are set against the first Pointing check ("rests on their words"), to see whether it is a fair stand-in for Relevant.
- What friends did that no simulated person did (set a Path down, rejected a premise, went quiet) becomes a new disposition or a told-outright ending for the simulated-Paths breakage run. Path endings are read as open items, never as a rate.

## Shared Inquiries

- The friend sends the JSON export straight to the founder. The founder's own Inquiries never count.
- **Written consent, per shared Inquiry, to exactly three things:** the founder reads it; the evaluation judge scores it through `claude -p`, which sends the text to Anthropic, named in the consent; and the founder may rewrite parts of it into an evaluation case, never the friend's words as written. Not training: that would be asked for separately, if ever.
- The files stay only on the founder's encrypted machine, off the repo and off any other service. They are deleted when a friend withdraws, and at the end of the friends test. Rewritten cases stay. The closed list records them as "Friends-test shared Inquiries".

## The judge check

1. The founder reads each shared Inquiry blind first, and scores Pointing (all five checks) and Perspective-opening on each Probe or Reply and the real Reflection after it.
2. The Opus judge scores the same items.
3. Agreement per quality is recorded as Cohen's kappa, with the judge's model id, in one results file under `evaluation/`: counts and kappas only, never text.

The judge is trusted on a quality at kappa ≥ 0.6. Below that, its score on that quality isn't used when comparing versions or reading a change after release.

## What the answers gate

The friends test ends when every friend has done at least 3 Inquiries and one interview, the Shoreline screen-reader pass is done on iOS and Android, and none of these is still open:

- an Inquiry that felt judged, led, preachy or like therapy;
- something that "pulled me away from the words".

The judge check must also be done and recorded. There is no quality floor.

Whether the Soundscape holds up over a whole Inquiry, or wears, is read from the sound answers ([Prototype the Soundscape and Cue sounds](https://github.com/shrujancheruku/look-together/issues/222)).

Sources: [Beta](https://github.com/shrujancheruku/look-together/issues/81), [Draft the friends-test questions on the world and sound](https://github.com/shrujancheruku/look-together/issues/214), [How does the friends test check our quality measures against real people?](https://github.com/shrujancheruku/look-together/issues/242).
