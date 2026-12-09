# Day 12: Prompting Like a Pro, Part Two: Make It Show Its Work
**Lesson:** Prompting Like a Pro, Part Two: Make It Show Its Work (S1 L8 Part Two) · Watch: https://youtu.be/FMTPLEQH58M
**Time:** about 35 minutes · **You need:** a chat assistant, some messy notes of your own (meeting notes work well), and a notebook or notes app for your log

Part One taught you to brief the model. This lesson teaches you to direct how it works. After this worksheet you will be able to ask for reasoning you can inspect, specify the exact shape an answer arrives in, split a stubborn prompt into a short chain, and debug a failing prompt one variable at a time.

## Exercise 1: Use a reasoning request, then inspect it
Take a question with moving parts: a decision, a comparison, or a small calculation. Add the lesson's reasoning request to it: work through it step by step, show each step briefly, say so at any step that depends on a fact you are not sure of, then give the final answer in one line. Run it. Now inspect the steps like a skeptic: circle the step the answer leans on most, and write down whether that fact is checked, flagged as unsure, or simply assumed.
> **Hint:** The value is not the final line, it is the steps, because steps can be checked. Tidy steps can still march to a wrong answer, so look hardest at the steps that feel smoothest.

## Exercise 2: Write a shape spec that stops invented facts
Take a set of notes with tasks in them, your own or a small set you write for practice. Write a shape spec in plain English using the lesson's pattern: answer as a table with exactly three columns, Item, Owner, and Due, one row per task, no introduction, no closing paragraph. Add the missing information rule: if a task has no owner in the notes, write UNASSIGNED, never invent one. Run it and check every row against your notes.
**You should see:** a table with exactly three columns, Item, Owner, and Due, one row per task, UNASSIGNED wherever the notes name no owner, and no introduction or closing paragraph around it.
> **Hint:** Two details do the heavy lifting: name what happens when information is missing, and ban the wrapping, so the answer pastes straight into a spreadsheet, a form, or the next prompt in a chain.

## Exercise 3: Draw the privacy line on your own material
Pick a document you might want help with, such as a long email thread or a set of notes. Do not paste it yet. First, find the smallest excerpt that contains the answer to one question you would ask. Second, list any names or identifiers you would strip out before pasting, if the names are not the point. Third, write the instruction you would use: answer only from what I pasted, and if it is not there, say so. Last, write one line naming a kind of material you would never paste at all.
> **Hint:** The lesson's line is clear: financial records, medical details, and other people's private information do not get pasted. Treat anything you paste into a consumer AI tool as material that company may store or review under its terms.

## Exercise 4: Name a failure, change one variable
Think of a prompt that has disappointed you. Name its failure in one phrase first: wrong facts, wrong shape, wrong tone, or missing pieces. Then write down the single variable that addresses that failure, and only that variable: a missing fact gets context, a wrong shape gets a shape spec, drift gets an example. Write the first two lines of a debugging log for it: what you changed, and what you will check when you rerun the same input.
> **Hint:** The frustrated rewrite changes role, context, and shape at once and teaches you nothing, because any of the moved variables could deserve the credit or the blame.

## Try it: Build and run a three link chain
This is the lesson's own try it task, about fifteen minutes, spent on one real prompt of yours that is almost right every time. Step one, two to three minutes: write that prompt's failure down in one phrase. Step two, about five minutes: split it into a chain of at most three links, on paper first: extract, then shape, then judge, one job per link, each link briefed the Part One way. Step three, about four minutes: run the chain once, and stop at each link to check the output before it feeds the next. Step four, about three minutes: start your debugging log with two honest lines, what the chain fixed and what still fails.
> **Hint:** Almost right forever is the signature of a job that is secretly three jobs. Keep the chain short: three links beat ten, because every link is a place to inspect.

## Say it back
Use the lesson's own recap questions, and answer out loud or in writing, in your own words. One: what does a reasoning request actually buy you, and what does it not? Two: your summary keeps inventing owners for tasks, which spec fixes that, and how? Three: a prompt fails and you rewrite everything at once, what did you lose? Finish with the explain back from the lesson: tell your AI, in your own words, why changing one variable at a time beats the frustrated rewrite, and ask what you left unclear.

*Worked answers live in solutions.md in this same folder. Use the hints first. Peek at one answer at a time, then close it and finish in your own words.*

**Next:** Day 13, Build Your AI Tool Stack for Work or School, because prompting well in one chat becomes a system when each job in your week has its own tool.
