# Day 10: Train Your First Model: A No-Code Walkthrough
**Lesson:** Train Your First Model: A No-Code Walkthrough (S1 L7) · Watch: https://youtu.be/J_7f-I7vb1c
**Time:** about 40 minutes · **You need:** a computer with a web browser, a webcam or image files, and two or three things a camera can see clearly, like the lesson's coffee mug and water bottle

By the end of this worksheet you will have trained a real machine learning model yourself, with no code and nothing to install. More than that, you will have run one full loop of train, test, and fix, which is the real job this lesson teaches.

## Exercise 1: You Are the Supervisor
Quick written warm up before you touch the tool. The lesson uses Google's Teachable Machine, at teachablemachine.withgoogle.com, and its Image Project route.

1. Training a model is not programming it. Nobody writes a rule like "if it has stripes, it is a zebra." Instead, what do you show the model, and what is attached to each example?
2. The lesson says this is supervised learning, and today you are the supervisor. What are the labels you give and the examples you choose, taken together?
3. Name the three kinds of project the site offers, and say in one line how sounds and poses are each taught.

> **Hint:** The lesson's refresher from Lessons Four and Five does the heavy lifting: examples with labels attached, and a model that adjusts itself until it finds patterns that separate the classes.

## Exercise 2: Plan Your Classes Before You Train
Write your plan down before opening the tool. The lesson's example project is a Mug vs Bottle classifier: similar enough to be interesting, different enough to be fair.

1. Pick two or three things a camera can see clearly, from your desk, your kitchen, or your toolbox. Write one class name for each.
2. The lesson aims for at least thirty examples per class, and says that number is teaching advice, not a tool rule. What are you really collecting with those thirty: what will you vary as you hold the object up, turn it, and move it?
3. Now the class that matters more than both: the background class. What will you call it, and what will you fill it with? Then finish this sentence: "Without it, the model must choose Mug or Bottle for ____."

> **Hint:** Thirty photos of a mug from one angle teach the model that one angle. Variety is what you are really collecting: angles, distance, and lighting. Every classifier needs a way to say neither.

## Exercise 3: Test Like a Skeptic, Fix With Data
Write your test plan now, so you cannot soften it later.

1. Why does testing on the exact photos you trained with prove nothing?
2. List three hard new tests you will try: use the lesson's own list as your starting point.
3. Watch the confidence numbers, not just the top answer. What is a model that says "Mug, fifty one percent" really doing, in the lesson's word?
4. When the model calls the bottle a mug in dim light, what is the fix? Say what it is, and name two things the fix is not.

> **Hint:** Each mistake is a diagnosis: it tells you exactly which examples your training set was missing. Machine learning people call the fix iterating on the data, and it is most of the job in real projects too.

## Try it: One Full Loop: Train, Test, Fix
This is the lesson's own try it task. Tonight, train one tiny model of your own.

1. Open teachablemachine.withgoogle.com and start an Image Project. Create your classes from Exercise 2, plus the background class.
2. Feed each class at least thirty examples, with varied angles, distance, and lighting. For the background class, show the scene with nothing in it: your desk, your hand moving, the room behind you.
3. Click Train Model and let the tool train in your browser tab. When the preview panel appears, it will answer with its best guess plus a confidence percentage for each class.
**You should see:** a preview panel answering with its best guess for what the camera shows it, plus a confidence percentage for each class.
4. Test it like a skeptic, using your plan from Exercise 3: new examples it has never seen, not the training photos.
5. Deliberately try to fool it once: a new object, bad light, the object upside down.
6. When it fails, and it will, add examples of that exact failure, correctly labelled, and train again.

Keep a short note of each mistake and the examples you added to fix it. Your homework is not a perfect model. Your homework is one full loop: train, test, fix. If you want to, look at Export Model afterward: you do not need to export anything to complete this lesson.

**Done looks like:**
- Your classes are created, including a background class filled with the empty scene.
- Each class holds at least thirty examples, with varied angles, distance, and lighting.
- The trained model's preview panel answers with a best guess and a confidence percentage for each class.
- You tested on new examples the model never saw, and tried once to fool it on purpose.
- Each failure you found got new, correctly labelled examples and a retrain.

## Say it back
Explain this out loud or in writing, as if to a friend who missed the lesson. Use the lesson's own recap, in three parts: where a model's learning comes from and why your examples are the curriculum, what a background class gives the model, and how honest testing works and what the fix for mistakes is. End by saying what supervised learning is now that your hands have done it.

*Worked answers live in solutions.md in this same folder. Use the hints first. Peek at one answer at a time, then close it and finish in your own words.*

**Next:** Day 11, Prompting Like a Pro: The Patterns Behind the Prompt Series, because a trained model is only half the skill; the other half is asking the finished ones well.
