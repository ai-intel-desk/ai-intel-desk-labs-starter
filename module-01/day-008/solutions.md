# Day 8: Neural Networks, Explained With Pictures in Words - Worked Answers

These are worked answers, check after trying, not before.

## Exercise 1: One Neuron, a Tiny Judge

1. The scorecards are the incoming signals the unit receives. The judge combines them into one overall impression.
2. A weight is the importance the unit gives each incoming signal. In the picture, singing counts double: that card has a bigger weight than the others.
3. The unit passes on a signal that is strong or weak depending on the total. If the combined impression is strong enough, the judge raises a paddle: the signal passed on is strong. If the total is low, the signal passed on is weak.
4. One unit alone knows almost nothing because its job is tiny: weigh a few signals and pass one on. Its power appears in crowds, in the layers, where thousands and millions of units each do their small job and the answer emerges from the chain.

## Exercise 2: A Photo Travels the Layers

1. The input layer receives measurements of light and colour from every part of the image, turned into numbers.
2. The first hidden layers notice edges, where light changes to dark, and small contrasts in particular spots.
3. The next layers combine edges into shapes: curves, corners, triangles.
4. Deeper layers combine shapes into recognisable parts: something arranged like an ear, something arranged like an eye, the texture of fur.
5. The output layer answers with a short list, like: cat, ninety percent likely, dog, five percent.

Why no hand written rules: nobody described a cat as rules. The network built the answer up itself, simple patterns into complex ones, from what its layers found in the photo. That build up is why trained photo networks need no hand written rules for cat.

## Exercise 3: Training, Nudging the Dials

1. The loop: **guess**, the system runs an example through and produces an output. **Check**, it compares the output with the correct answer. **Adjust**, it works backwards, nudging millions of dials by tiny amounts, each one blamed or credited according to its contribution to the mistake.
2. Billions of nudges tune the whole line until its guesses are usually right. The finished set of dial settings is, in a real sense, what the model is.
3. The two hungers:
   - Data: a network with millions, nowadays often billions, of dials can only be tuned sensibly if it practises on matching mountains of examples, which is why builders gather such large collections.
   - Computing power: all that guessing, checking, and nudging has to happen somewhere, on large banks of specialised computers, during the training phase. Afterward, using the tuned network is comparatively quick.

## Exercise 4: Depth and the Honest Limit

1. Deep learning simply means a network with many layers. Depth matters because of the assembly line effect: simple patterns become shapes, shapes become parts, parts become whole things, and each extra layer lets the system build one more level of combination. A shallow network can spot edges and blobs. A deep one can work its way up to faces, voices, and sentences. Same units, same learning loop: the difference is stacking.
2. A network spots patterns it was trained on, and it does not understand the world the way you do. On inputs unlike its training, the assembly line still always outputs something, so it can produce a wrong answer stated with complete confidence. That is a reason to check their work.

## Try it

A good result has three short lines per photo, moving from simple to complex, and the two photos should take visibly different journeys. One worked example, for a photo of a cat:

- Early layers: edges where light fur meets a dark sofa, small contrasts around the whiskers, the texture of fur.
- Middle layers: curves and triangles combine into an ear shape, two round shapes with dark centres become eyes, a small triangle becomes a nose.
- Output layer: cat, with a high likelihood, and dog a distant second.

A second photo, say a plate of food, would start from different edges and textures and end at a different answer. If your lines jump straight from the photo to the answer with nothing in the middle, redo the middle line: that combining step is the whole idea.

## Say it back

One good version, following the lesson's own recap: "A neural network is made of many small units, each weighing incoming signals and passing on a stronger or weaker signal to the next layer. Stacked into layers, those units build simple patterns into complex ones, edges into ears into cats, sounds into words into sentences, which is why depth, many layers, is so powerful. And the whole system learns by guessing, checking against correct answers, and nudging millions of tiny dials until its guesses are usually right: an assembly line that tunes itself."

That is one good version. Your own words are the point, and the picture matters more than matching this wording.
