# Day 6: Machine Learning Without the Math Fear - Worked Answers

These are worked answers, check after trying, not before.

## Exercise 1: Rules by Hand, or Patterns Learned?

1. **Rules.** A programmer wrote that rule by hand in advance. It only covered what someone imagined, so the new spelling slipped past. That is why the lesson calls hand written rules brittle.
2. **Learned.** Nobody typed in the rule that separates the piles. The system compared the spam pile and the not spam pile and found the patterns itself. When spammers change their tricks, you show it fresh examples and it learns the new patterns.
3. **Rules.** A calculator follows exact rules that never change, and it should never guess what seven times eight probably is. The lesson is clear that for a few exact, unchanging rules, ordinary programming wins.
4. **Learned.** The system was shown labelled photos of dogs, cats, beaches, and birthday cakes, and it picked out the patterns that tend to mean dog, like shapes of ears and snouts and textures of fur, in combinations a person would struggle to describe as rules.

## Exercise 2: Walk the Flashcard Loop

The correct order is:

1. The system looks at an example and makes a guess: spam, or not spam?
2. It checks the correct answer, because during training the examples come with the right answers.
3. If it guessed wrong, it adjusts itself a tiny amount, so it is slightly less likely to repeat that mistake.
4. It moves to the next example and goes round again, millions of times.

Why the small corrections add up: each adjustment is deliberately tiny, so one example cannot teach much on its own. Learning here is the total of millions of those small corrections, made round after round across millions of examples. That total is what shifts the system from guessing badly to guessing well.

## Exercise 3: Data Is the Textbook

1. The textbook is out of date. Old spam examples teach yesterday's tricks, so the system is prepared for a problem that has already moved on.
2. The textbook is too narrow. If most of the dog photos show one kind of dog, the system learns that kind well and other dogs poorly. The missing cases are the problem.
3. The textbook is confused. Sloppy labels, with spam and real messages mixed together, teach the system the confusion itself. It faithfully learns what it was shown.

A good finish to the sentence: "Garbage in, garbage out means a system becomes what its data teaches it, so poor, old, narrow, or badly labelled examples produce a poor system, no matter how clever the code is."

## Try it

A good result names real examples from your own app, not general guesses. One worked example, using a spam folder:

- Three examples it probably learned from: three junk messages you marked as spam yourself, for instance a message shouting about prize money, one mixing money words with urgency, and one from a strange sender address.
- One mistake it makes: a real message from a person you know gets filed as junk, perhaps because it mentioned money or an urgent deadline.
- The example that might teach it better: more real messages like that one, correctly labelled as not spam, so the system learns that money words and urgency can also appear in genuine mail.

Your app and your examples will differ. What matters is the shape: examples first, then a mistake, then the example that would teach it better.

## Say it back

One good version: "Ordinary programming means a person studies a problem and writes the rules by hand, and those rules break when the world invents cases nobody imagined. Machine learning flips that around: you show the system many examples with the right answers attached, it guesses, checks, and adjusts a tiny amount each time, and after millions of small corrections it has found the patterns itself. Underneath it all, the system becomes what its data teaches it, so good, honest, well labelled examples matter more than clever code."

That is one good version. Your own words are the point, so if yours covers the same three ideas in a different way, it counts.
