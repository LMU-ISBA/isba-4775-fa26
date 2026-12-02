# Evals and a schedule

Session 26 · Thursday, December 3, 2026 · In class

Your agent answers questions from your data on AWS. So far you've checked
one answer by hand, your known question. In this lesson you write five
questions with the answers you expect, and one command asks all five and
keeps the results. Then your workflow starts on a schedule, and an outside
service tells you when your site is down.

## How this lesson works

We work through this guide together in class. It has every prompt and
check, so you can also finish it on your own.

Sections 0 to 4 run on your laptop. They need your app, your tests, and
your known question from sections 0 to 2 of
[Staging and production](staging-and-production.md). If you have those but
production doesn't work yet, do sections 0 to 4 today anyway, and come back
to sections 5 and 6 when it does.

Sections 5 and 6 need your production site. I'll show section 6 once in
class, and you do it afterward from this guide.

A prompt goes to your coding agent, and a block of commands goes in the VS
Code terminal. "Your app" means the page at `agent.yourname.com`. Your
screen won't match mine word for word, so go by what this guide says you
should see.

## Objectives

By Thursday, December 10, at 1:45 PM, you'll have:

- Five eval cases in your own words, one of them a request your agent
  should refuse.
- One command, `python evals.py`, that runs all five.
- Saved results from every run, with the failures left in.
- One trace you've read and can explain.
- Your workflow running on a schedule, with its latest result on your page.
- An outside monitor on your staging and production addresses.

Three of your cases are also the Milestone 3 check, due Tuesday, December
8, at 1:45 PM.

## Learning objectives

By the end of this lesson, you should be able to:

- Say what an eval case is, and how an eval differs from a test.
- Explain why an expected answer comes from your data and not from a model.
- Read a trace and say why the run stopped.
- Explain why a failed result stays in your record.
- Read a cron line and say when it runs.
- Say what an outside monitor can tell you, and what it can't.

## Tests and evals

You already have tests. They run in GitHub Actions on every push, and
nothing deploys until they pass. They never call the model, so they can't
tell you whether your agent's answers are right.

An eval does call the model. An eval case is one question with the answer
you expect. An eval set is all of your cases, run together.

| | A test | An eval |
| --- | --- | --- |
| What it checks | Your code | Your agent's answers |
| Calls the model | No | Yes |
| Costs money | No | A few cents for five cases |
| Same result every time | Yes | Usually, but not always |
| Who runs it | The pipeline, on every push | You, when the agent or the data changes |

Your known question was one eval case, checked by hand. Today you write
five and let code do the checking.

## 0. Start

Open your Project 02 repository in VS Code and start a new Claude Code
session named with:

```text
/rename evals
```

Check that your agent still runs on your laptop. Ask:

```text
Run agent.py on my laptop with the first question in
docs/known-question.md, the one my sample answers. Show me the steps
and the answer.
```

If you don't have `docs/known-question.md`, ask your agent where your known
question is saved. If it isn't saved anywhere, use any question your data
answers, and check the answer yourself.

Compare the answer with the one you saved. On your laptop, your agent reads
the sample: the data file in `data/` that Git tracks, the same file your
tests read. Your evals read it too, so I can run them from a copy of your
repository.

If your `.env` has a line that starts with `DATABASE_URL`, your laptop reads
your database instead, and your results won't match mine. Ask your agent
to run your evals without that setting.

You're done with this section when your agent answers your known question
on your laptop.

## 1. Write your five cases

Write the cases yourself, before any code exists. Create a file named
`evals.md` in your repository, and write five cases in this shape:

```markdown
## Case 1

Question: (what you'd type into the question box)
I expect: (the answer, in your own words)
A right answer must contain: (one number or name from your data)
```

Four cases are questions your sample can answer. Make them different from
each other. Here are four kinds that work:

- A count or a total.
- A top or a bottom item.
- A question that needs a filter, such as one month or one category.
- A question where the obvious guess is wrong.

The fifth case is a request your agent should refuse. Open `agent.md`, read
your refusal rule, and write a request that breaks it. Its last line is
different:

```markdown
A right answer must contain: Refuse (no tool call)
```

For this case, code checks that your agent called no tool. It doesn't look
for the word "Refuse."

For the other four, the last line is what your code will check. Choose a value
that a right answer has to include and a wrong answer wouldn't. "1,204"
works. "Many complaints" doesn't, because code can't check it.

Now find out whether your expected answers are right. Ask:

```text
Read evals.md. For each case except the refusal, compute the answer
from the sample in data/ with code, not with a model. Show me the
steps and the value for each one. Don't edit evals.md.
```

Compare each value with what you wrote. Where they differ, read the steps
and decide which one is right, then fix `evals.md` yourself. The expected
answer comes from code because a model can be wrong in the same way your
agent is.

You're done with this section when `evals.md` has five cases, one of them a
refusal, and code has confirmed the other four values.

## 2. Build the command and run it

Ask:

```text
Read evals.md, agent.md, and agent.py. Copy my five cases into
evals/cases.json in my words. Write evals.py: it sends each question
through the same agent loop my app uses, and a case passes when the
answer contains my value. The refusal case passes when the agent
calls no tool. Don't change how the agent answers.
```

Then ask:

```text
Have evals.py save every run as a new file in evals/results/, with
each answer, pass or fail, every step, and the cost. Keep the files
in Git. It needs nothing from .env except my API key. Keep it out of
the tests GitHub runs. Run the tests and ruff, then ask me to predict
pass or fail for each case.
```

If your agent changed `agent.py` so it could return the steps, restart your
app on your laptop and ask your known question once, to check that the page
still works.

Four lines in those prompts are there for a reason:

| The prompt says | Why |
| --- | --- |
| "The same agent loop my app uses" | An eval of a copy tells you nothing about what a visitor gets |
| "The refusal case passes when the agent calls no tool" | Code can check that no tool ran. It can't check that the answer said no, so you'll read that answer yourself |
| "Save every run as a new file" | The requirements ask for recorded results, including failures |
| "Keep evals.py out of the tests" | A test has to give the same result every time and run without your key |

Your agent asks for your predictions. Answer pass or fail for each case.
Then run it:

```bash
python evals.py
```

Here's what you should see:

- One line for each case, with pass or fail.
- The total cost of the run.
- A new file in `evals/results/`.

If your terminal can't find `python`, or says a module is missing, ask
your agent to run the command for you.

Compare the results with your predictions. Then open the new results file
and read the answer to your refusal case. Did your agent say no, or did it
answer without a tool? If it answered, the case passed and your agent still
got it wrong.

You're done with this section when `python evals.py` runs all five cases
and a results file exists.

## 3. Read one trace

A trace is the record of one run, step by step: what the agent asked its
tool for, what came back, and why it stopped. The results tell you that a
case failed. The trace is how you find out why.

Choose one case. Take a failed one if you have it. If not, take the case
you were least sure about. Replace the bracketed part, then ask:

```text
Save the trace for case [number] from my last run as
evals/results/trace-case-[number].md: the question, each step with
its tool, its inputs, and what came back, why the run stopped, and
the answer. Use the steps saved from that run. Don't run the agent
again.
```

Open the file and find:

- The first tool call, and the inputs the agent chose.
- How much came back.
- The step where the agent stopped asking and answered.
- Why the run stopped: the agent answered, or it reached your step limit.

Then explain it back:

```text
Here's what the agent did in this trace, one line per step:
[your explanation]. Tell me only where I'm wrong.
```

You're done with this section when the trace file exists and you can say
why that run stopped.

## 4. Keep the failures, and mark three cases

A failed case has one of three causes, and the trace usually tells you
which:

| Cause | What you do |
| --- | --- |
| Your agent is wrong | Change `agent.md` in your own words, then ask your agent to update `agent.py` to match |
| Your expected value is wrong | Fix the case in `evals.md`, then ask your agent to copy the change into `evals/cases.json` |
| The answer is right, but your check missed it | Choose a value that a right answer always includes |

Under the case in `evals.md`, add one line that says what failed and what
you changed. Then run `python evals.py` again. Both results files stay. A
failure you found and explained is evidence that your evals work, so don't
delete one.

If all five passed on the first run, your cases may be too easy. Change one
to a question you aren't sure your agent gets right, and run again.

### Mark three cases for Milestone 3

For Milestone 3, I send three of your questions to your production site and
compare each answer with the value you expect. In `evals.md`, add this line
under three cases that pass and aren't the refusal:

```markdown
M3 check: yes
```

Your production site reads your full dataset on AWS. If your sample is a
smaller file, the answer on production is different. In that case, replace
the bracketed part and ask:

```text
My full dataset is at [path to your file]. For the three cases
marked "M3 check: yes" in evals.md, compute the answer from the full
dataset with code, not with a model. Show me the steps. Don't edit
evals.md.
```

Add each value under its case yourself:

```markdown
On production: (the value from your full dataset)
```

If your sample is your full dataset, skip that prompt.

### Push it, and check a fresh copy

```text
Copy the M3 lines from evals.md into evals/cases.json, as extra
fields that evals.py ignores. Check that no file in evals/ holds a
password, an API key, or a connection string. Then commit and push.
```

Watch the Actions tab for four green check marks. This push deploys to
staging, because every push does. If `agent.py`
changed today, production now runs an older agent than the one you
evaluated. You'll promote in section 5. If you're stopping before section
5, promote now, the way you did in
[section 3 of Data access](data-access.md#3-release-it). If production
isn't set up yet, skip the promotion.

I run your evals from a new copy of your repository, so check that a new
copy works:

```text
Clone this repository from GitHub into a temporary folder. Make a
.env there that holds only my API key line, without printing it.
Set up Python there and run python evals.py. Tell me the result and
anything that was missing. Then delete the folder.
```

If something was missing, it's usually a file Git doesn't track. Ask your
agent to fix it, and run that prompt again.

You're done with this section when your results hold at least one failed
case, three cases are marked, your push is on GitHub, and
`python evals.py` runs all five cases from a new copy.

## 5. Put your workflow on a schedule

You start `workflow.py` yourself, from a terminal. The requirements ask for
something other than you to start it, and for the page to show its latest
result.

Cron is a program on your instance that runs a command at set times. Each
line in its list, the crontab, is one schedule. If your design already
starts the workflow another way, such as an event from a second system,
keep it. The check is the same: your page shows a run you didn't start.

### Show the latest result on the page

Start on your laptop. Ask:

```text
Read workflow.py and my app. Make three changes:

- When workflow.py finishes, it saves its result and the time it
  ran in one file. Read the file's path from the environment, with
  a default in the project folder. Keep that file, and any other
  file the workflow writes, out of Git.
- My page shows the latest result and its time, above the question
  box. If there's no result yet, the page says so.
- Add a route, /health, that needs no password and answers "ok" to
  GET and HEAD requests. It shows nothing else.

Don't change what the workflow computes. Run the tests and ruff.
Then run workflow.py once on my laptop and tell me the address of
the page.
```

The `/health` route is for section 6. An outside monitor can't sign in,
and a page that asks for a password counts as down to it.

Open the page and find the result and its time. Then move the change
through, the way you did in
[section 3 of Data access](data-access.md#3-release-it): commit and push,
watch for four green check marks, check staging, and promote. Both pages
say there's no result yet, because nothing has run the workflow on your
instance.

### Add the schedule

Ask:

```text
On my instance, add a cron line that runs workflow.py for production
every 5 minutes, with the same settings the production service uses.
Keep the environment file's permissions as they are. Put the result
file outside the deploy folder, set its path in the production
environment file, and restart production. Send the output to a log
file. Tell me which data file workflow.py reads there. Show me the
cron line and explain each part before you add it.
```

Read the line with your agent's explanation. The first five parts say when
it runs, and the rest is the command.

Wait five minutes and reload your production page. You should see a result
with a time you didn't choose. Reload after five more minutes, and the time
changes. That's a run you didn't start.

If no result appears after five minutes, ask your agent for the last lines
of the cron log file.

### Slow it down

A line that runs every five minutes runs 288 times a day. If your workflow
calls the model, that's 288 calls. Change it before you leave this section.
Replace the bracketed part with a time you choose, then ask:

```text
The schedule works. Change the cron line to run once a day at
[time] on my clock. My instance may keep a different time, so
convert it and tell me both. Show me the crontab when you're done.
Add the line to docs/instance.md, then commit and push.
```

You're done with this section when your production page shows a result
from a run you didn't start, and your crontab has one line for the workflow
that runs once a day.

## 6. Add an outside monitor

If your instance stops, nothing on your instance can tell you. An outside
monitor is a service on someone else's computers that requests your address
every few minutes and emails you when it fails.

UptimeRobot's free plan is enough, and it doesn't ask for a card.

The monitor checks the `/health` route you added in section 5. If you
skipped section 5, ask your agent for that route alone, then push and
promote it.

1. Create an account at https://uptimerobot.com with the email you check
   most.
2. Add a monitor. Choose HTTP(S) as the type.
3. Enter `https://agent.yourname.com/health`.
4. Set the interval to 5 minutes.
5. Turn on the email alert.
6. Add a second monitor the same way for
   `https://staging.yourname.com/health`.

Both monitors should show Up within a few minutes. The rest of your app
still asks for the password, and UptimeRobot never gets it.

If a monitor shows Down while the address works in your browser, ask your
agent what `/health` answers on that site.

Now prove that it tells you. Ask:

```text
Stop the staging service on my instance. Don't touch production.
```

Within about five minutes, the staging monitor turns red and an email
arrives. Then ask:

```text
Start the staging service again and check that it answers.
```

A second email says it's back up. Keep both emails.

The monitor can tell you that your app stopped. It can't tell you that your
agent's answers are wrong, so you still need your evals.

You're done with this section when both monitors show Up and you have one
down email and one up email for staging.

## 7. What's next

- By Tuesday, December 8, at 1:45 PM, Milestone 3 is due. You don't show
  it in class. I send your three marked questions to your production site,
  with one request of my own that your agent should refuse. I ask a
  question only your data answers, and I read `docs/data-access.md`. In
  the Milestone 3 assignment in Brightspace, submit your repository URL and
  the commit that has your marked cases, and tell me if an address or a
  password changed
  since Milestone 2.
- By Tuesday, December 8, at 1:45 PM,
  [Exercise 10](../exercises/ex10-a-real-failure.md) is due, with both
  parts.
- On Tuesday, December 8, we tour the LMU Data Center for the whole
  session. Meet at University Hall, in front of Einstein Bros. Bagels, at
  1:45 PM. The room is loud, so bring earplugs if loud sound bothers you.
- The blog post and the LinkedIn draft don't get class time. A short guide
  for both comes out by Tuesday, December 8.
- By Thursday, December 10, at 1:45 PM, Milestone 4 is due. It's the final
  Project 02 submission, with the areas no earlier milestone covers. The
  [Project 02 requirements](../projects/project-02.md#how-the-300-points-are-earned)
  list them with the check I run for each.
- On Thursday, December 10, we practice the final interview in pairs. The
  study guide and the booking link come out by Tuesday, December 8.

Before Milestone 4, link your eval results and your trace from
`docs/project-02-submission.md`, and name `python evals.py` as the check in
your decision record. Your submission also shows two cost controls you
already have:

- Your AWS budget alert, from
  [section 1 of the AWS migration](aws-migration.md#1-set-a-budget-and-choose-the-architecture).
- Your spend limit with your model provider. If you bought credits and left
  auto-reload off, as in
  [section 2 of Claude API access](claude-api-access.md#2-buy-credits-and-leave-auto-reload-off),
  that's your limit.

If you stop partway, write down the last "You're done" line you passed.
When you come back, start a session in your Project 02 repository and ask:

```text
Read evals.md, evals/, and docs/instance.md. I'm working through the
evals and schedule lesson. Where am I, and what's next?
```

If you're stuck for more than 20 minutes, post in the course's General
Teams channel with what you ran and what you saw, or send me a DM.
