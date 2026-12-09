# Day 3: How ChatGPT & Friends Really Work
**Lesson:** How ChatGPT & Friends Really Work (S1 L2) · Watch: https://youtu.be/5YsZX3k5Ako
**Time:** about 30 minutes · **You need:** a pen and paper or a notes app, and any chatbot you can open for free

By the end of this worksheet, you will be able to explain how a chatbot produces an answer using three ideas from the lesson: tokens, prediction, and the context window. You will also have three small habits that help you work with the machine instead of fighting it.

## Exercise 1: See text the way a model sees it
Explain what a token is, in your own words. Then break these two words into likely token pieces the way the lesson describes: "learning" and one longer word of your own choosing. Finish with two reasons the lesson gives for why you should care about tokens at all.
> **Hint:** A token is often a whole short word, like "the," or a piece of a longer word, like the "ing" at the end of "learning." On average, a token is roughly three quarters of a word in English, so a page of text is a little over a thousand tokens.

## Exercise 2: Walk the loop by hand
Write out the predict, pick, and repeat loop in order, step by step, as if you were the model answering a question. Then use the lesson's own example: start with "the capital of France is" and explain why the next token scores so high. Then change one word to "the capital of France is famous for" and explain why the scores reshuffle. End with one sentence on why this loop means a chatbot that invents a book title or a date is not lying.
> **Hint:** Lying requires knowing the truth and hiding it. The loop has a different job: it rewards tokens that fit the pattern of a good answer, and a made up detail can fit that pattern just as smoothly as a true one.

## Exercise 3: Work the desk
The lesson calls the context window the model's desk. Explain what that picture means: what the model can use, what it cannot use, and why a chatbot can seem to forget what you told it an hour ago in a very long chat. Then write the lesson's three habits for working with the machine, and match each habit to the problem it solves.
> **Hint:** The three habits are about where the important facts live, what to do when you change topics completely, and what to do when a long conversation starts feeling fuzzy or contradictory. One of them uses a summary as a bridge into a fresh chat.

## Exercise 4: Training versus using
In a short paragraph, clear up one common confusion: what happened during training, and what happens when you chat. Include why your conversation does not teach the model new things for tomorrow, and why two people using the same model start from exactly the same place.
> **Hint:** Training happened once, before you ever met the model, over months on enormous computers. When you chat, you are using the finished model, and when the chat ends, the model itself is unchanged.

## Try it: Watch it predict
This is the lesson's own try it task. Open any chatbot and ask it to finish this sentence: "my favorite way to spend a Sunday is." Copy the ending. Then ask again, fresh, several times. Write down two or three of the different endings you got, and note what they show about the prediction loop and the touch of randomness the lesson describes. Then try the second part: paste a long document into a chat and ask questions about the start of it, and note what you feel the context window doing.

## Say it back
Explain the engine out loud or in writing, as if to a friend who missed this lesson. Use the lesson's own recap as your guide: a chatbot reads and writes in tokens, it produces every answer with one loop (predict the likely next token, pick one, and repeat), and it can only see what fits in its context window, its limited desk. Add one sentence on why your habits as the human on the other side matter so much.

*Worked answers live in solutions.md in this same folder. Use the hints first. Peek at one answer at a time, then close it and finish in your own words.*

**Next:** Day 4, Why Your AI Agrees With You: Temperature, Flattery, and Long Chats, because the same loop that writes the answers also explains why they change and why they flatter.
