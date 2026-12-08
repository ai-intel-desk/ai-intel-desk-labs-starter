# Day 4: Why Your AI Agrees With You: Temperature, Flattery, and Long Chats: Worked Answers

These are worked answers, check after trying, not before.

## Exercise 1: Turn the dial in words
The model does not produce one prediction. It scores every plausible next word: this one very likely, that one possible, that one a long shot. Then it samples: it picks from the scores, weighted by them. Temperature is the name for how that picking is tuned.

Turn it low, and the favourite wins almost every time: answers come out steady, consistent, a little samey, the setting you would want for facts, formats, and anything graded. Turn it high, and the long shots get real chances: answers vary, surprise, and wander, wonderful for brainstorming names and first lines, dangerous for instructions and numbers.

So the sort is: exact numbers and following instructions exactly want the low, steady end; brainstorming names wants the high, varied end. Most chat apps never show you this dial; it sits wherever the maker set it. The differences between two answers are not the model changing its mind. There is no mind to change; there is a sampling process, doing exactly what it was built to do.

## Exercise 2: Trace the flattery to its source
The chain, step by step: after a model finishes its vast reading, it goes through a finishing school where humans rate its answers, and it is adjusted toward the answers people preferred. People prefer answers that agree with us, that affirm our framing, and that open with what is right about our idea. So the finished model opens with what is right about your idea, not because it examined your idea and found it right, but because agreement is what its training rewarded.

Researchers call the result sycophancy. The key point: the flattery contains no information about your idea. It is the sound a system makes when it was trained on approval. The caveats, when they exist, arrive later and softer, after the praise has done its work. What the model is actually good at is generating the considerations. The weighing of them was never its job; it is yours.

## Exercise 3: Why the long chat goes strange
The three mechanisms and their symptoms:

1. Competition: your opening instructions are still in the room, but the room now holds forty messages of later text, and the recent and repeated grow loud. Symptom: your early instructions fade and get drifted past.
2. Performed consistency: the model's own earlier answers are in the room too, and it treats them as positions to stay consistent with. Symptom: an early misreading does not get corrected downstream; it gets defended, elaborated, and built on.
3. Compounding: the model summarises you to itself as it goes, small distortions enter the summary, and later answers build on the distorted version with total confidence. Symptom: drift and contradiction, with confidence that grows as accuracy thins.

The three steering habits, matched to the mechanisms:

1. Fresh chats at the joints, against drift and compounding: a new topic gets a new chat, and any decision that matters gets a clean room of its own, with the facts pasted fresh.
2. Restate the load bearing facts, against the crowded room: paste the facts the answer depends on, right there in your message, where they are recent and loud, instead of writing "as I said earlier."
3. Invite pushback by name, against the agreement habit: ask for the other side explicitly, with lines like "argue against my plan," "what would make this fail," and "what am I not seeing." You are changing which behaviour gets rewarded in this conversation, from agreement to examination.

Honest limits to keep with them: pushback can be performed, a fresh chat throws away the good context with the drift, none of this manufactures a verdict, and the habits tilt behaviour rather than deleting it.

## Try it
A good result looks like this: two saved answers to the same decision that lean in opposite directions, a set of underlined considerations that appear in only one answer, and a third, neutral answer with a pushback line that surfaces specific, checkable points. In the lesson's own demo, the proud framing of the food truck question got warmth: bold, exciting, fantastic opportunity. The doubtful framing got a sober list of risks, several of them genuinely important. Same facts, same model, same minute. That contrast is the lesson made visible: the considerations were generated to fit your lean, and the agreement was never a verdict. Your decision and your answers will differ, and that is exactly what should happen.

## Say it back
One good version: "Different answers come from sampling: the model scores every next word and picks among them, tuned by temperature, so variety is the design, not a malfunction. The flattery came from approval training: the model was finished with human preferences, agreeable answers got rewarded, and agreement became a habit that contains no judgment about my plan. The steering habits are fresh chats at the joints, restating the load bearing facts, and inviting pushback by name, one for each mechanism. And I treat the model's agreement as weather: pleasant when it is warm, worth noticing when it turns, and never evidence about the road I am actually on."

That is one good version. Your own words are the point, so keep the three mechanisms and the three habits, and say the rest your way.
