# Day 9: Attention, Explained With Pictures in Words: How AI Knows What Matters - Worked Answers

These are worked answers, check after trying, not before.

## Exercise 1: The Honest Gap

1. In a long piece of text, the early words pass through so many stations that their influence fades. The assembly line machine is best at whatever it read most recently.
2. Your chatbot can quote your first message back to you an hour later. It can follow a long, wandering conversation and remember what "it" referred to six messages ago, which the fading design cannot explain.
3. The paper, published in 2017 by Vaswani and colleagues, is titled "Attention Is All You Need." The mechanism is attention, and the architecture it introduced is called the transformer. Under names you never see, it is what every major chatbot since has been built on.

## Exercise 2: Every Word Weighs Every Word

1. In "we sat on the bank of the river," the words river and sat come through loud, and bank settles as the edge of the water.
2. In "the bank raised its rates," rates and raised shout instead, and the same four letters settle as a financial institution.
3. A good finish: "The word did not change. The weighing did."

Scaled up, that is attention: every word, in every sentence, in your whole conversation, weighing every other word simultaneously, in layer after layer of rooms. The model holds the whole thing in the room at once and lets every part of it vote on what every other part means.

## Exercise 3: The Two Sentence Test, on Paper

1. In the first sentence, "it" refers to the trophy: a thing too big to fit. The words "too big" and "trophy" pulled it that way.
2. In the second sentence, "it" refers to the suitcase: too small to hold the trophy. One word flipped, from big to small, and "too small" pulls "it" to the only thing that can be too small for the job.
3. A good sentence: language is full of words whose meaning is decided by their company, like it, that, and the other one, so a machine that reads in a line and forgets as it goes drowns in them, while a machine that weighs the whole room at once can let the deciding words pull each word to its meaning here.

## Exercise 4: Addresses, Rooms, and the Limit

1. Embeddings: the map's one rule is that similar meanings live near each other. The lesson's pair: king and queen are neighbours; king and carburettor are not. A word arrives carrying its address, everything its usage history says it usually means, and attention then adjusts that starting meaning for this particular room.
2. Context window: it is the size of the room, how much text the model can hold in the weighing at once. When a chat grows past it, the oldest words leave the room entirely, which is why very long chats can lose their beginnings so abruptly. Nothing had to be carried forward station by station while the words were in the room, so nothing essential had to fade until they left it.
3. The limit: the weights attention assigns are learned statistics, what usually matters, not what matters here. In your conversation the decisive word might be the quiet one, the negation, the date, the exception in the final clause, and the model can weigh a louder, more familiar pattern straight past it, then report the result with total confidence. There is no little reader inside who notices, because the weighing is the whole event.

The lesson also names why a buried instruction can still be followed: weighing is about relevance, not position, so a firm command in the middle of a long prompt can outweigh paragraphs of softer text around it.

## Try it

A good result looks like this: the model answers the trophy in the first sentence and the suitcase in the second, and when you change one deciding word, its answer moves with the change. In step three, a good account from the model names the deciding words, "too big" or "too small" and the thing each one can describe, which matches the lesson's picture of the loud voices deciding the meaning.

If the model gets one wrong, that is not a failed exercise. Note which word it weighed loudest and which word should have decided it. A confident wrong answer here is the lesson's limit, seen live, and writing down what happened is the real product of the task.

## Say it back

One good version, using the lesson's own short answers: "A word weighs its whole room: it listens to every other word at once, with learned weights, and lets the loudest relevant voices decide what it means here. A buried instruction gets followed because weighing is about relevance, not position, so a firm command can outweigh the softer text around it wherever it sits. And a confidently wrong pronoun means the weighing went wrong: a more familiar pattern outweighed the word that actually decided it, and since the weighing is the whole event, the answer arrived with confidence and no checker."

That is one good version. Your own words are the point, so keep yours if it carries the room, the weighing, and the address.
