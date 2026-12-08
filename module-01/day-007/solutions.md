# Day 7: The 3 Kinds of Machine Learning - Worked Answers

These are worked answers, check after trying, not before.

## Exercise 1: The Feedback Fingerprint

1. Supervised learning: every training example arrives with a **label** attached, the correct answer, supplied by a person.
2. Unsupervised learning: the data arrives with no **answers** (no labels) at all, and the system hunts for natural **groups** in the data.
3. Reinforcement learning: there are no ready made examples, only **actions** and **scores**, and the system learns a **strategy** that earns more reward over time.

The one sorting question, in the lesson's words: while it was learning, what feedback did it get? Answers, no answers, or rewards.

## Exercise 2: Spot the Family

1. **Supervised.** Feedback: the correct answers. People had already marked each email spam or not spam, so the filter studied examples with an answer key.
2. **Unsupervised.** Feedback: none. No categories were given. The retailer handed over raw purchase data and the system found the clusters itself.
3. **Reinforcement.** Feedback: a score. The program tried actions, kept score across millions of practice matches against itself, and favoured whatever earned more reward.
4. **Unsupervised.** Feedback: none. The bank's pattern finding looks for a transaction that belongs to no normal group. Nobody labelled the odd one in advance.
5. **Supervised.** Feedback: the correct answers. Each recording arrived paired with an accurate transcript, so the tool could compare its guess with the label and adjust.
6. **Reinforcement.** Feedback: scores for attempts. The robot practises grasping in simulation, where attempts are cheap and safe, and learns a strategy for acting before touching anything real.

If you said supervised, unsupervised, reinforcement for the first three, in that order, you matched the lesson's own quick check exactly.

## Exercise 3: The Honest Costs

1. **Supervised.** It depends on labels because every example needs the correct answer attached, and a person has to supply those answers. That human work is the cost, which is why a huge labelled collection was expensive to build. Sloppy labels teach sloppy lessons, so the answers also have to be good, not just numerous.
2. **Unsupervised.** The system finds groups in raw data, but it does not know what the groups mean or what to do about them. For the shop, a cluster like the late night snack shoppers is only useful once a person interprets it. The machine finds the groups, people decide what they mean.
3. **Reinforcement.** Trial and error has a huge appetite for attempts, far more than any person would sit through, so these systems practise where attempts are cheap and safe: inside games and simulations. What it learns is different in kind: not labels, not groups, but a strategy for acting.

## Try it

A good result is three sentences, one per family, and each sentence names the feedback. One worked example:

- Supervised: "My spam filter learned from emails people had already marked spam or not spam, so its feedback was the correct answers."
- Unsupervised: "My music app built collections of similar songs for me from listening data with no categories given, so its feedback was none: it found the groups itself."
- Reinforcement: "A game playing system I read about played millions of practice matches against itself and kept score, so its feedback was rewards for good moves."

Your examples will differ. The check is the same each time: does the sentence name the feedback, not just the app?

## Say it back

One good version: "There are three kinds of machine learning, and what separates them is the feedback during training. Supervised learning studies examples that come with correct answers and learns to predict answers for new cases. Unsupervised learning gets no answers and finds groups and odd ones out in raw data. Reinforcement learning gets scores for its actions and learns a strategy by trial and error, usually practising at huge scale inside games and simulations. One question classifies them all: what feedback did it learn from?"

That is one good version. Your own words are the point, so keep yours if it names all three kinds of feedback clearly.
