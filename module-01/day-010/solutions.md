# Day 10: Train Your First Model: A No-Code Walkthrough - Worked Answers

These are worked answers, check after trying, not before.

## Exercise 1: You Are the Supervisor

1. You show the model many examples with labels attached: this is class one, this is class two. The model adjusts itself until it finds patterns that separate the classes. No rules are written.
2. The labels you give, and the examples you choose, are the whole curriculum. Choose them carelessly, and the model will faithfully learn the wrong lesson.
3. The site offers three kinds of project: image, sound, and pose. Sounds are taught from short recorded samples, and poses from your webcam or files. They all work the same way, examples in, model out, so everything learned with images transfers.

Two facts from the lesson worth keeping beside this: Teachable Machine is free to use, with no pricing page and no paid plan on Google's own site, and it runs entirely in your web browser, so there is nothing to install. These are small teaching models, built to sort examples into a handful of classes. You will not train the next ChatGPT here, and that is the point: a model small enough to understand completely.

## Exercise 2: Plan Your Classes Before You Train

1. Good class choices are things a camera can see clearly and that are different enough to be fair: the lesson's pair is a coffee mug and a water bottle. Your two or three classes, named plainly, are the right answer if a camera can tell them apart.
2. What you are really collecting is variety. Hold the object up to your webcam, turn it, move it closer and further away, change the lighting. Thirty photos from everywhere teach the model the object. Thirty from one angle teach it that one angle.
3. Call the background class Empty, or Background, and fill it with examples of the scene with nothing in it: your desk, your hand moving, the room behind you. The finished sentence: "Without it, the model must choose Mug or Bottle for everything it ever sees, including your face." The background class gives the model a way to say neither, and real systems fail exactly in the gaps between the classes they were taught.

## Exercise 3: Test Like a Skeptic, Fix With Data

1. Testing on the exact photos you trained with proves nothing because the model has seen those. Honest testing uses new examples it has never seen.
2. The lesson's hard tests: a different mug, the bottle half hidden behind the mug, and terrible lighting. Your list is good if all three tests are new to the model and at least one of them is genuinely awkward for it.
3. A model that says "Mug, fifty one percent" is a model shrugging. The top answer alone hides that. The confidence numbers show how close the call was.
4. The fix is data: when the model calls the bottle a mug in dim light, add dim light examples of the bottle, labelled Bottle, and train again. The fix is not settings, and it is not code. It is not a stern talk with the model either. Two or three rounds of test, add, retrain, and a toy model becomes visibly smarter.

## Try it

A good result is a completed loop, not a perfect model. Concretely, it looks like this worked example, following the lesson's own Mug vs Bottle build:

- Classes: Mug, Bottle, and Empty, with at least thirty varied examples each: the mug and bottle turned, moved closer and further away, and shown in changed lighting, and Empty filled with the desk, a moving hand, and the room behind.
- Training: one click on Train Model, training run in the browser tab, and a preview panel answering with a best guess plus a confidence percentage for each class.
- Honest tests: a different mug the model had never seen, the bottle half hidden behind the mug, and both objects in terrible lighting.
- One deliberate fooling attempt, and one recorded failure: for example, the bottle in dim light called a mug, with a low or middling confidence.
- The fix: dim light examples of the bottle, labelled Bottle, added to the training set, then retrained, and the same dim light test run again to see the answer and the confidence improve.

If your notes show a mistake, the examples you added for that exact failure, and a retrain, you did the job. That loop, not the button, is what training a model actually means. Export Model exists if you want to package the model for your own web projects or save the project to come back to, but nothing needs exporting to complete the lesson.

## Say it back

One good version, following the lesson's own recap: "A model learns from labelled examples you choose, so your examples are the curriculum. A background class gives the model a way to say neither, and saves it from confident nonsense. Honest testing uses new examples, and the fix for mistakes is more of the right data, then retrain. Supervised learning is no longer a definition for me. It is something my hands have done."

That is one good version. Your own words are the point, especially the last line: say it only if the loop is truly done.
