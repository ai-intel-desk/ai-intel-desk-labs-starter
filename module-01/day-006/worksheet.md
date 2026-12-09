# Day 6: Machine Learning Without the Math Fear
**Lesson:** Machine Learning Without the Math Fear (S1 L4) · Watch: https://youtu.be/wOliOe5EsPI
**Time:** about 25 minutes · **You need:** paper and a pen, or a notes app

By the end of this worksheet you will be able to explain the difference between programming and training in plain words. You will also be able to look at a system behaving oddly and ask the right first question: what was it shown?

## Exercise 1: Rules by Hand, or Patterns Learned?
For each case below, write **rules** if a person wrote the rules by hand, or **learned** if the system found patterns from examples. Then write one short reason for your choice.

1. A spam rule says: if a message shouts FREE MONEY in capital letters, send it to junk. A spammer then writes M0NEY with a zero and slips straight past.
2. A system studies thousands of emails real people marked as spam, and thousands marked as not spam, and finds the patterns that separate the two piles on its own.
3. A calculator works out what seven times eight is, the same exact way every time.
4. A phone finds every picture of your dog after being shown enormous numbers of photos, each labelled with what they showed.

> **Hint:** Ask who found the pattern. If a person typed the rule in advance, it is rules. If the system worked the pattern out from examples, it is learned.

## Exercise 2: Walk the Flashcard Loop
The lesson pictures training as a student revising with flashcards. Put these steps in order, numbering them 1 to 4, then answer the question below.

- It checks the correct answer, because during training the examples come with the right answers.
- The system looks at an example and makes a guess: spam, or not spam?
- It moves to the next example and goes round again, millions of times.
- If it guessed wrong, it adjusts itself a tiny amount, so it is slightly less likely to repeat that mistake.

Question: why does no single correction matter much, while the millions of small corrections added together are what learning means here?

> **Hint:** Think about one flashcard versus the whole stack, revised round after round. One tiny adjustment is small on purpose.

## Exercise 3: Data Is the Textbook
The lesson says: if the system is the student, the data is its textbook, and students learn what is in their textbook, errors included. For each problem below, name what is wrong with the textbook, not with the program.

1. A spam system was trained only on old examples, so it misses the tricks spammers use now.
2. A photo collection mostly shows one kind of dog, so other dogs are spotted poorly.
3. The labels are sloppy, with spam and real messages mixed together in the training piles.

Then finish this sentence in your own words: "Garbage in, garbage out means..."

> **Hint:** Use the lesson's own three suspects: examples that are old, examples that leave kinds of cases out, and labels that are wrong or mixed up.

## Try it: Three Examples and One Mistake
Pick one app you already use: your spam folder, your photo search, or your streaming suggestions. This is the lesson's own try it task.

1. On paper, write down three examples it probably learned from. For the spam folder, that might be three junk messages you marked yourself.
2. Find one mistake it makes, like a real message filed as junk, or a baffling film suggestion.
3. Write down what example might teach it better.

Keep your notes. You will use this same instinct again and again in this course: whenever a system surprises you, ask what it was shown.

## Say it back
Explain this out loud or in writing, as if to a friend who missed the lesson. Cover the lesson's three recap ideas: what ordinary programming is and why hand written rules break, how machine learning flips that around with examples and small corrections, and why the examples a system learns from matter more than almost anything else. Two or three sentences per idea is plenty.

*Worked answers live in solutions.md in this same folder. Use the hints first. Peek at one answer at a time, then close it and finish in your own words.*

**Next:** Day 7, The 3 Kinds of Machine Learning, because learning from examples comes in three kinds, told apart by the feedback each one gets.
