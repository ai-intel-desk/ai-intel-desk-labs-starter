# Day 8: Neural Networks, Explained With Pictures in Words
**Lesson:** Neural Networks, Explained With Pictures in Words (S1 L6) · Watch: https://youtu.be/EMpNuAHBVu4
**Time:** about 25 minutes · **You need:** paper and a pen, and your phone for the Try it

By the end of this worksheet you will be able to describe what a neural network is, what its layers do, and how it learns, using the lesson's own pictures. No formula in sight, just as the lesson promised.

## Exercise 1: One Neuron, a Tiny Judge
The lesson pictures one unit, often called a neuron, as a judge at a talent show holding several scorecards: singing, dancing, stage presence. The judge does not treat every card equally; maybe singing counts double.

Answer these in your own words:

1. In the picture, what are the scorecards, and what does the judge combine them into?
2. What is a weight, in this picture?
3. What does the unit pass on, and what decides whether it is strong or weak?
4. Why does one unit alone know almost nothing, and where does its power appear?

> **Hint:** Keep the picture and the plain words together: incoming signals, a different importance for each one, a combined total, and a signal passed on to the next layer.

## Exercise 2: A Photo Travels the Layers
Follow the lesson's picture of a cat through a photo network. Fill in each stage:

1. The input layer receives the raw facts. For a photo, what are they, turned into numbers?
2. The first hidden layers notice very simple things. Name two.
3. The next layers combine those into what?
4. Deeper layers combine those into recognisable parts. Name the three the lesson uses for the cat.
5. The output layer delivers the answer. Write it the way the lesson gives an example answer, with a likelihood.

Then answer: why does this network need no hand written rules for cat?

> **Hint:** The build up runs simple patterns into complex ones. Think edges first, whole animal last, and hold the picture lightly: it is a guide, not the machinery itself.

## Exercise 3: Training, Nudging the Dials
The lesson pictures every connection between units as having a small dial, its weight, controlling how much that signal counts.

1. Write the training loop in three steps, using the lesson's words: guess, check, adjust. Say what happens at each step, including which way the system works when it nudges the dials.
2. One nudge does nothing visible. What do billions of them do, and what is the finished set of dial settings, in a real sense?
3. The lesson says this picture explains two hungers. Name both, and say in one sentence each why a network needs so much of each.

> **Hint:** For the two hungers, think back to what training consumes: practice material, and somewhere for all that guessing, checking, and nudging to happen. Training is the expensive education; answering your question is the cheap part.

## Exercise 4: Depth and the Honest Limit
Two short answers:

1. Deep learning is not a separate invention. What does it simply mean, and why does each extra layer help?
2. The lesson ends with an honest limit: a network can produce a wrong answer stated with complete confidence. Why does that happen, in the lesson's terms?

> **Hint:** For the first, use the assembly line effect: simple patterns become shapes, shapes become parts, parts become whole things. For the second, remember that the assembly line always outputs something, and the network only spots patterns it was trained on.

## Try it: Write the Journey of Two Photos
This is the lesson's own try it task, and it is pure imagination on paper.

Choose any photo on your phone: a pet, a person, a plate of food. Write the journey it would take through a network, in three short lines:

- Line one: what the early layers might notice: edges, contrasts, textures.
- Line two: what middle layers could combine those into: shapes and parts.
- Line three: the final answer the output layer should give.

Now do the same three lines for a second, different photo. Write those three lines for two different photos, and you genuinely understand the layered idea.

## Say it back
Explain this out loud or in writing, as if to a friend who missed the lesson. Try to match the shape of the lesson's own recap, which takes three sentences: what a network is made of and what each unit does, how layers build simple patterns into complex ones and why depth is powerful, and how the whole system learns during training. End with the lesson's own summary picture if you can: an assembly line that tunes itself.

*Worked answers live in solutions.md in this same folder. Use the hints first. Peek at one answer at a time, then close it and finish in your own words.*

**Next:** Day 9, Attention, Explained With Pictures in Words: How AI Knows What Matters, because layers alone do not explain your chatbot, and attention is the missing mechanism.
