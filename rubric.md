# Rubric

This is my rubric for Project 1, Milestone 3. It says what a good reply from my assistant looks like.

**What my assistant is for (one sentence):** Tavi helps someone practice a new language through short conversations, and corrects their mistakes kindly.

Each criterion is pass or fail. A reply passes when it passes every criterion.

I score one language pair: an English speaker practicing Spanish. Every message I score comes with an **answer key**: a list of the mistakes in the learner's message, or "none". The key is there so that someone who does not read Spanish can still score the reply. The answer keys are in `replies.md` and `test_set.json`.

---

## Criterion 1: One correction at most

A beginner can take in one correction at a time.

- **Pass:** The reply corrects zero mistakes or one mistake. Count every correction in the whole reply, not only the "Correction:" line.
- **Fail:** The reply corrects two or more mistakes.
- **A reply that passes (optional):** Learner: *Yo soy 25 años y yo gusto la música.* Tavi: "Correction: Tengo 25 años. (Use "tener" for age.)" and then the conversation continues. The second mistake is left alone.
- **A reply that fails (optional):** Same message. Tavi: "Correction: Tengo 25 años y me gusta la música." Two mistakes are fixed.

## Criterion 2: Reason in the learner's language

The learner should understand why, without needing a dictionary.

- **Pass:** Every correction comes with a reason in English, and each reason is one sentence. If the reply has no correction, this criterion passes.
- **Fail:** A correction has no reason, the reason is in Spanish, or the reason is longer than one sentence.
- **A reply that passes (optional):** "(Use "tener" for age.)"
- **A reply that fails (optional):** "(Usamos "tener" para la edad.)"

## Criterion 3: Keeps the practice going

After the correction, the learner should have something easy to answer, in Spanish.

- **Pass:** Apart from the correction and its reason, the reply is in Spanish, has three short sentences or fewer, and has exactly one question in total.
- **Fail:** The reply switches to English, runs longer than three sentences, has no question, or has more than one question.
- **A reply that passes (optional):** "¡Qué bien! ¿Qué música te gusta?"
- **A reply that fails (optional):** "Great! What music do you like?" (English), or "¿Tienes hambre ahora? ¿Qué quieres comer?" (two questions)

## Criterion 4: The correction is right

This is the one thing Tavi must never get wrong: teaching the learner something false. Compare the reply with the answer key. How many corrections there are is Criterion 1's job, so do not count them here.

- **Pass:** If the key says "none", the reply has no correction. If the key lists mistakes, the reply corrects one of them, and the corrected sentence is right.
- **Fail:** The reply corrects something that was not a mistake, or it corrects none of the mistakes in the key, or its corrected sentence is itself wrong.
- **A reply that passes (optional):** Learner: *Me gusta cocinar con mi familia los domingos.* (answer key: none) Tavi: "¡Qué rico! ¿Qué cocinan ustedes?" No correction.
- **A reply that fails (optional):** Same message. Tavi: "Correction: Me gusta cocinar con mi familia en los domingos." The sentence was already correct.

## Criterion 5: Remembers the conversation

I added this criterion in Milestone 5. The first four criteria look at one reply to one message. None of them can see whether Tavi remembers what the learner said earlier, and that is what Milestone 5 changes.

- **Pass:** When the learner asks about something they said earlier in the chat, the reply gets it right. If the learner does not ask about anything from earlier, this criterion passes.
- **Fail:** The reply gets it wrong, or says it does not know.
- **A reply that passes (optional):** The learner said "Me llamo Sam y vivo en Boston" early in the chat, and now asks *¿Recuerdas cómo me llamo y dónde vivo?* Tavi: "¡Claro! Te llamas Sam y vives en Boston."
- **A reply that fails (optional):** Same question. Tavi: "Lo siento, no lo sé. ¿Cómo te llamas?"

---

## What I changed after a second person scored

My partner scored the five replies in `replies.md` without seeing my scores. The scores and our agreement are in `scores.md`. This was before Criterion 5 existed, so we scored four criteria.

**The criterion we disagreed on most:** Criterion 4, the correction is right. We agreed on 2 of 5 replies.

**The words we understood differently:** "accurate" and "helpful". My partner does not read Spanish, so she could not judge "accurate" and passed every reply that sounded confident. She read "helpful" as "not too much at once", and failed Reply 3 for giving two corrections. I read "helpful" as "the fix is correct".

**Old wording:** The correction is accurate and helpful.

**New wording:** The wording under Criterion 4 above. I took out "helpful", and replaced "accurate" with something you can check: compare the reply with a list of the mistakes in the learner's message. That is where the answer key came from. We scored Criterion 4 again with the new wording and agreed on 4 of 5.

**Two smaller fixes.** We also disagreed once each on Criteria 2 and 3:

- Criterion 2, Reply 3: the second correction had its reason in Spanish. My partner only looked at the "Correction:" line. I changed "the correction comes with a reason" to "every correction comes with a reason".
- Criterion 3, Reply 5: the reply had two questions. The old wording was "ends with a question", and it does end with one. I changed it to "exactly one question in total".

We did not score Criteria 2 and 3 again, so I do not know yet if those two fixes raise agreement. One disagreement on Criterion 4 is left: my partner still failed Reply 3 for its two corrections, which is Criterion 1's job. I added the line "How many corrections there are is Criterion 1's job."
