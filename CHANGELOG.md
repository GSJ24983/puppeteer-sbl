# Changelog

The Studio's version shows in its header, beside the title. Every exported scenario carries it too: hover 'Learn by deciding' in the top bar, or look for `<meta name="generator">` in the file. `index.html` is always the latest; `releases/` keeps a named copy of each version.

## v0.7.6 - 15 Dec 2026

- **Visuals on decisions and notices.** A choice or multi node takes `blocks` (post, people, image), drawn above or below the prompt and always above the options. For a decision the learner should make with the evidence in front of them, without an extra screen.
- What a post or people card on a decision says goes into the Briefing panel. Rearview can show these blocks from a later card.
- The validator checks blocks on choice and multi nodes.

## v0.7.5 - 5 Dec 2026

- **Next on an ending.** An ending can carry `next`. It then shows only its own consequences and a Next button; the send box, persona card and path diagram move to the last ending (the first with no Next). The result and the path keep the ending reached first.
- **Collapsible sections.** A line `[+] Heading` in any formatted text starts a folded section, `[-] Heading` an open one, and `[/]` ends it.
- The validator checks every ending Next leads to a last ending.

## v0.7.4 - 5 Dec 2026

So a learner's saved report is enough to read their result.

- **The saved report carries the result.** The 'my report' page now holds the result code and the persona card code in a hidden data block, the same codes the send box copies. It also shows the attempt count under the written answer, and a line saying the file can go to the trainer.
- **Open saved report** on the Learner result tab. Reports from v0.7.4 on read exactly. Older reports are read by matching their text against the loaded scenario, and say 'attempts not recorded' instead of guessing. A report that no longer matches the scenario is refused, naming the step.
- (v0.7.3 changed only the trainer edition.)

## v0.7.2 - 2 Dec 2026

So a learner who finishes and then loses the page does not lose the result.

- **Finished result kept on the device.** At the ending, the result is saved in the learner's own browser (local storage), on that device only; nothing is sent until they send it. Opening the same link again on that device returns to their ending, with a 'Welcome back' line showing when it is from. **Run it again** clears it. Kept for 30 days, and tied to the scenario's content, so a changed export starts fresh.
- **Ending notes say what is true.** 'Refreshing or closing loses your result' becomes 'kept on this device only ... open the same link again', in both the send box and the persona card box. Where the browser blocks storage, the old warning stays.
- **No leave prompt at a kept ending.** Mid-run progress is still not kept, and still warns.
- Not in trainer view, the Studio preview or the builder preview.

## v0.7.1 - 1 Dec 2026

From a tester's run on a phone.

- **No second Submit on the notice.** The button stayed on screen next to Continue after the feedback, so it read as a retry. It now says **Lock in my picks**, with 'One try - then you see why for each' beside it. Once pressed it goes, the feedback scrolls into view, and a line says the picks are locked in.
- **Written answer.** The spent 'Submit for grading' button hides once graded. 'Submit as is' is now **Keep this answer and continue**. Disabled buttons look disabled.
- **Ending boxes.** Persona card box in violet (its button too), send box in mint, in both themes. Both warn that refreshing or closing the page loses the result. Copy result and Save my report sit beside the name box; the mail buttons sit below the consent line.

## v0.7 - 1 Dec 2026

- **Rearview.** Any screen, decision, notice, written card, ending or option consequence can carry `rearview`: a list of `{from, show, label}` pointing at earlier screens (`text`, `image`, `post`, `people`, `block:<n>`, `choice`, `picks`). The learner taps Rearview and sees the real picture, post or card again in a pop-up, only from screens they have already passed. There is still no Back button, on purpose.
- **Highlighter.** The first Rearview a learner meets pulses with a short 'New: Rearview' note until they use it once.
- **Browser Back is caught.** A Back or swipe-back asks before losing the run and points to Rearview and Briefing.
- The result code records Rearview opens (`rv`), and the validator checks every Rearview item points at a real, earlier screen.

## v0.6 - 30 Nov 2026

- **'Where you are' recap** above the written answer (`recap` on an evaluate node): fixed story lines plus slots filled from the learner's own choices (`{did:node}`) and picks (`{picks:node}`).
- **Helper line** just above the text box, highlighted: write it your way - full sentences, bullets, or notes for an AI assistant; voice typing works. `helper` on the node changes it, `""` hides it.
- Persona card and Revelation (trainer edition) show no anchor number; the card has band icons and a legend.

## v0.5 - 25 Nov 2026

- **Exports stay out of search results.** Every exported scenario file carries a noindex tag, so a file put on a public site is not listed by Google or Bing. Anyone with the link can still open it.
- **No Rubric button for learners.** The written answer shows 'Graded against 3 criteria', then '2 of 3 criteria met'. The coaching after each attempt still says what is missing. `"showRubric": true` still shows the rubric, open, for a rubric-teaching scenario.
- **Send with Gmail or Outlook.** The send box opens Gmail or Outlook on the web with the email written, keeps a Mail app link and Copy result, and every send also copies the result. WhatsApp is gone; email goes to `sendTo.email`, or swanubhava.by.gsj@gmail.com when none is set, with a consent line under the name field.
- **Persona card.** Scenarios tagged with a Swanubhava anchor end with 'Make my persona card', which opens the card page on swanubhava-play with indicative bands and no answers.
- **Open scenario file** on the Learner result tab reads an exported scenario file back into the JSON pane.

## v0.3 - 19 Nov 2026

- **Text formatting (23 Nov).** Narrative, consequence, lesson, prompt, question and verdict text take `**bold**`, `__underline__`, `- ` bullets and `1. ` numbering, shown formatted to learners and in their report. Plain places drop the marks; everything else is still escaped.
- **Two editions.** This public Studio is now the **trainee edition**: it builds scenarios and trainee files and has a Learner result tab that reads one learner's result and draws their path. The trainer view, trainer export, class dashboard, sample class and projection mode are in a private trainer edition built from the same source. The trainee engine never shows trainer notes, tags or the model answer button, whatever view a file is built with.
- **Trainee and trainer views.** Export the same scenario twice. The trainer file shows, on every option, whether it is the expert move or the trap and what choosing it reveals about the learner's thinking (`reveals`), plus debrief notes (`trainerNote`) on any screen. The trainee file strips `reveals`, `trainerNote` and `redFlags` from the data, not just the screen.
- **Briefing and Rubric buttons** replace the `i` and `e` keys, so it works on a phone.
- **Written answer: 3 attempts.** The learner sees how many rubric points they missed and the coaching, then chooses Improve my answer (the text stays) or Submit as is. The last submitted answer counts. Set `tries` on the node or deck to change the number. The model answer button is now trainer-only.
- **Send to trainer.** The ending has a name box and WhatsApp, email, copy and save buttons. The message carries the plain summary and a `PUP2:` result code with every choice, pick and written answer. Optional deck-level `sendTo {whatsapp, email}`. The separate session summary box is gone.
- **Your path.** A decision-and-consequence diagram on the ending (folded) and in the saved report, which also gives what happened at each step, the stronger move where the learner took a trap, what they noticed and missed, and the model answer.
- **Session dashboard** (Studio tab). Paste whatever learners sent you; every `PUP2:` code is read. Decision splits with what each choice reveals, multi-select misses, criteria met, answers to discuss, a drill-down per learner with their path, a projection mode with no names, and sample results to try it.
- **Pictures.** `"scene": "none"` drops the banner, `sceneImg` (with `sceneAlt`) replaces it with your own image, scenario-level `hideArt` removes the built-in art everywhere, and `thumbImg` replaces the hub card picture.
- **Validator** knows the new fields. `build.py` strips trainer-only fields from the public demo.

## v0.2 - 19 Oct 2026

- **Line breaks.** A `\n` in any text field shows as a line break, `\n\n` as a new paragraph.
- **Red flags.** Optional `redFlags {rule, phrases}` on a written node. Shown inside the folded rubric for the facilitator; never graded. The validator refuses a model answer that crosses its own red line.
- **Visual blocks.** Narrative screens, consequences and endings take `blocks`: `post` (a message with a quoted reply styled like a screenshot), `people` (a cast card) and `image` (a picture, or a dashed placeholder until `src` is set). Block text is added to the i panel.
- **Multi-select feedback.** Every right answer plus an extra no longer says 'You are still missing:' with an empty list. Options take an optional `why`; when any option has one, Submit shows every option with what the learner did and why. Options lock after Submit.
- **Version stamp** in the Studio header and in every exported file.

## v0.1

- First Studio: frozen engine plus scenario JSON, validator, model-answer grading, i and e buttons, session summary, dark and light themes.
