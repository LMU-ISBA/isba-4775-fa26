# Exercise 10: One real failure, and data access

Due Tuesday, December 8, 2026, at 1:45 PM. 15 points. Submit your Project 02
repository URL and the path to `docs/exercise-10.md` in Brightspace.

This exercise has two parts in one file, and credit needs both. Part 1 is
one real failure from your project, and it hasn't changed. Part 2 was added
on December 1. It's your evidence for the
[data access lesson](../guides/data-access.md), which replaced the class
meeting that day.

## Part 1: one real failure

Things have broken while you built Project 02. A deploy failed, a page
showed a 502, SSH timed out, or your agent gave a wrong answer. Choose one
failure that happened to you and write down how you worked through it. Your
final interview asks you to diagnose a failure, and this is the practice
for it.

### Choose the failure

It has to come from your own Project 02 work. Nothing is staged for this
exercise. If you can't remember one, ask your coding agent in your Project
02 repository:

```text
Look through this repository's history, my notes, and our past
sessions. List the failures I worked through in this project, with
the date and what broke. Don't write them up. I'll choose one.
```

### Write it in your own words

In `docs/exercise-10.md`, answer five questions, in a few sentences each:

1. What did you see? Give the error or the wrong result, and where you saw
   it.
2. What did you think the cause was at first?
3. What did you check, and what did each check tell you?
4. What was the cause?
5. What fixed it, and how do you know it's fixed?

Your agent can remind you what happened. The writing has to be yours,
because you'll tell this story in the interview without notes.

## Part 2: data access

Do the [data access lesson](../guides/data-access.md) first. It moves your
data to S3 or RDS and gives your app an identity that can only read it.
Section 4 of that guide walks through this part.

In the same `docs/exercise-10.md`, add a heading named "Part 2: data
access" with three things under it:

1. Your agent's answer to a question only your data answers. Copy the
   question, the answer, and the line at the bottom of the page as text
   from your production page. That line has the environment, the commit,
   and the data source.
2. One denied write, copied as text. On the S3 path, it's the error from
   an upload you tried on your instance. On the RDS path, it's the error
   from an INSERT by your read-only database user.
3. One sentence, in your own words, on what your agent can reach and what
   it can't.

Paste the two results as text, not as screenshots, so I can read and search
them.

## Before you submit

Keep passwords, keys, and connection strings out of the file. Then commit
and push.

## How credit works

This exercise is credit/no credit: 15 points or 0 points, and credit needs
both parts. For Part 1, credit reflects a real failure from your own
project and an honest account of how you worked through it. A failure you
haven't fully fixed can earn credit if you say what you tried and what
you'd check next. For Part 2, credit reflects both results from your own
system and a sentence that's yours. If a step in the lesson stopped you,
paste what you saw and say where you stopped. Absent work or a made-up
failure receives no credit.
