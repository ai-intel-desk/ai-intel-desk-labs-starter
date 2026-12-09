# Day 9: Attention, Explained With Pictures in Words: How AI Knows What Matters
**Lesson:** Attention, Explained With Pictures in Words: How AI Knows What Matters (S1 L6 Part Two) · Watch: https://youtu.be/U3xTvJ63tsY
**Time:** about 30 minutes · **You need:** paper and a pen, plus an AI chat open for the Try it

By the end of this worksheet you will be able to explain attention, the mechanism that runs every AI chatbot you have used, in plain words: what a word does before it settles into its meaning, and why weighing is not understanding.

## Exercise 1: The Honest Gap
Part One gave you the classic picture: a network of layers, sorting features like an assembly line. This lesson names where that picture stops matching your chatbot.

1. In the assembly line design, information flows station to station. What weakness does that create in a long piece of text?
2. Your chatbot does not behave that way. What can it do that shows the difference?
3. In 2017, a team of researchers proposed building the whole machine on a single different mechanism. Write the paper's title, the mechanism, and the name of the architecture it introduced.

> **Hint:** The paper's title is the whole lesson in five words, and the architecture's name starts with the same letter as the word transformer does in ordinary speech: it transforms one thing into another. Part One taught the ancestor; this lesson teaches the descendant.

## Exercise 2: Every Word Weighs Every Word
Picture a room where each word in a sentence can hear every other word at once. Before a word settles into its meaning for this sentence, it asks the room: which of you matters to me, here?

Now work the lesson's own example. The word is **bank**.

1. "We sat on the bank of the river." Which words come through loud for bank, and what does bank settle as?
2. "The bank raised its rates." Which words shout instead, and what does bank settle as this time?
3. Finish in your own words: "The word did not change. The ____ did."

> **Hint:** Some voices come through loud, most come through faint, many not at all. Follow the loud voices in each sentence and the meaning follows them.

## Exercise 3: The Two Sentence Test, on Paper
Here are the lesson's two sentences, identical except one word:

- "The trophy does not fit in the suitcase because it is too big."
- "The trophy does not fit in the suitcase because it is too small."

1. In the first sentence, what does "it" refer to? Which words pulled it that way?
2. In the second sentence, what does "it" refer to? What changed?
3. In one sentence, say why a machine that reads in a line, forgetting as it goes, struggles with words like it, that, and the other one, while a machine that weighs the whole room at once does better.

> **Hint:** You performed attention yourself just now. Flip one word and watch which thing can be too big, and which thing can be too small, for the job.

## Exercise 4: Addresses, Rooms, and the Limit
Three short answers, one per idea:

1. Embeddings: before any weighing happens, each word is given coordinates, a location on a vast map of meaning. What is the map's one rule, and what pair does the lesson use to show it?
2. Context window: the lesson calls the room's capacity by this name. What happens to the oldest words when a chat grows past it, and why can very long chats lose their beginnings so abruptly?
3. The limit: attention can weigh the wrong thing with total confidence. In one or two sentences, say why, using the lesson's own reasons.

> **Hint:** Address first, weighing second: that two step is the whole engine room. For the limit, remember there is no little reader inside who notices the mistake, because the weighing is the whole event.

## Try it: Run the Two Sentence Test
This is the lesson's own try it task, about 15 minutes, in an AI chat.

1. Two to three minutes: paste the two trophy sentences from Exercise 3 and ask what "it" refers to in each. That is the whole step; starting is the product.
2. About five minutes: change one more word of your own. Swap the roles of trophy and suitcase, or build your own pair, like the lesson's example: "the box would not close because it was too full." Ask again, and watch whether the answer follows the weighing as the picture predicts.
3. About four minutes: ask the model to explain which words decided its answer, and compare its story against this lesson's picture.
4. About three minutes: the explain back. Tell the AI, in your own words, what attention is: a room, a weighing, an address. Ask what you left unclear.

Write down, in two or three lines, what the model answered and whether its account matched the weighing picture.

## Say it back
Answer the lesson's own recap questions out loud or in writing, as if to a friend who missed it. One: in one picture, what does a word do before it settles into its meaning in a sentence? Two: why can the model follow an instruction buried in the middle of a long prompt? Three: your chatbot gets a pronoun confidently wrong; in attention's terms, what happened?

*Worked answers live in solutions.md in this same folder. Use the hints first. Peek at one answer at a time, then close it and finish in your own words.*

**Next:** Day 10, Train Your First Model: A No-Code Walkthrough, because after nine days of ideas, your hands get their first model to train.
