# Day 3: How ChatGPT & Friends Really Work: Worked Answers

These are worked answers, check after trying, not before.

## Exercise 1: See text the way a model sees it
A token is a small chunk of text. A model does not read letter by letter or word by word; it reads in tokens. A token is often a whole short word, like "the," or a piece of a longer word, like the "ing" at the end of "learning," so "learning" breaks into pieces such as "learn" and "ing." On average, a token is roughly three quarters of a word in English, so a page of text is a little over a thousand tokens.

Why you should care: everything a model does is counted in tokens. How much it can read at once, how long its answers can be, and, if you ever pay for it directly, what you are charged for.

## Exercise 2: Walk the loop by hand
The loop, step by step: the model reads everything so far, your question plus whatever it has already written. Then it scores every token that could come next, thousands of them ranked in an instant, this one very likely, that one unlikely. Then it picks one of the likely ones, adds it to the text, and runs the loop again. A long answer is just this loop repeated hundreds of times, incredibly fast. There is no draft, no outline, and no little writer inside.

The example: given "the capital of France is," the token "Paris" scores sky high, because in its training that pattern appeared again and again. Change one word to "the capital of France is famous for," and the scores reshuffle, and tokens like "the," "art," or "food" rise to the top. Nothing was looked up and no fact was retrieved.

Why invention is not lying: the loop rewards tokens that fit the pattern of a good answer, and a made up book title, a fake date, or a law that does not exist can fit the pattern just as smoothly. Lying requires knowing the truth and hiding it. The model is doing the only job it has: predicting likely words.

## Exercise 3: Work the desk
The context window is the limited amount of text the model can see at any moment: your conversation so far, up to a size measured in tokens. Think of it as the model's desk. Whatever is on the desk, it can use. Whatever has fallen off the desk, it cannot. The model has no memory of your other conversations, and in a very long chat the earliest messages can slide out of the window as new ones pile in, which is why a chatbot can seem to forget what you told it an hour ago.

The three habits, matched to their problems:

1. Put the important facts in the chat itself: paste the document, restate the key details, do not assume it remembers. This solves facts never reaching the desk.
2. When you change topics completely, start a fresh chat, so old material stops crowding the desk.
3. When a long conversation starts feeling fuzzy or contradictory, ask the model to summarize the important points, then start a new chat with that summary. This solves a desk that has grown too crowded to work from.

## Exercise 4: Training versus using
Training happened once, before you ever met the model. Over months, on enormous computers, it read vast amounts of text and adjusted billions of internal settings so its predictions kept getting better. That finished product is the model. When you chat, you are using the finished model, not training it. Your conversation does not teach it new things for tomorrow; when the chat ends, the model itself is unchanged. That is why two people using the same model start from exactly the same place.

## Try it
A good result looks like this: several different endings to the same sentence, all plausible, all invented on the spot. Endings will vary every time you run it, because the model does not always pick the single top scoring token; it often picks among the likely ones, with a touch of randomness mixed in. That randomness is a feature, not a bug: turn it up and you get more creativity and more surprises, turn it down and you get straighter, steadier answers. For the document part, a good note sounds like: "Questions about the start of the long document got weaker as the chat grew, which is the context window at work." If your endings were all different and you can say why, the experiment worked.

## Say it back
One good version: "A chatbot reads and writes in tokens, small chunks of text. It produces every answer with one loop: predict the likely next token, pick one, and repeat, hundreds of times in a few seconds. And it can only see what fits in its context window, its limited desk, so in a long chat the earliest messages can slide off. That is why my habits matter: I put the important facts in the chat, I start fresh when the topic changes, and I carry a summary into a new chat when an old one gets fuzzy."

That is one good version. Your own words are the point, so keep the three ideas and drop the rest.
