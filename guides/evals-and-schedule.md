# Evals and a schedule

Session 26 · Thursday, December 3, 2026 · In class

Your agent answers questions from your data on AWS. So far you've checked
one answer by hand, your known question. In this lesson Promptfoo, an open
source eval tool, drafts five questions with the answers to expect. You
decide which ones stay, and it asks all five and keeps the results. Then
your workflow starts on a schedule, and an outside service tells you when
your site is down.

The question for the whole lesson: how do you know your agent is doing a
good job?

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

- Five eval cases you've read, edited, and can defend, one of them a
  request your agent should refuse.
- One eval command that runs all five with Promptfoo.
- Saved results from every run, with the failures left in.
- One trace you've read and can explain.
- Your workflow running on a schedule, with its latest result on your page.
- An outside monitor on your staging and production addresses.

Three of your cases are also the Milestone 3 check, due Tuesday, December
8, at 1:45 PM.

## Learning objectives

By the end of this lesson, you should be able to:

- Say how an eval differs from a demonstration and from a test.
- Explain why an expected answer comes from your data and not from a model.
- Say when code, a model, or a person should judge an answer.
- Tell an agent's outcome from its trajectory.
- Read a trace and say why the run stopped.
- Explain why a failed result stays in your record.
- Read a cron line and say when it runs.
- Say what an outside monitor can tell you, and what it can't.
- Name the limits that protect your API credits, and what each one stops.

## Demonstrations, tests, and evals

You've shown your agent working. You asked a question, the answer looked
right, and you moved on. That's a demonstration: one run, judged by eye,
on a question you picked because you hoped it would work.

An eval case is one question with the answer you expect, written down
before you look, and checked the same way every time. An eval set is all
of your cases, run together.

You already have tests, too. They run in GitHub Actions on every push, and
nothing deploys until they pass. They never call the model, so they can't
tell you whether your agent's answers are right.

| | A test | A workflow eval | An agent eval |
| --- | --- | --- | --- |
| What it checks | Your code | Your workflow's result | Your agent's answers and the tools it chose |
| Calls the model | No | Only if a step does | Yes |
| Same result every time | Yes | Yes, when the steps are fixed | Usually, but not always |
| Costs money | No | Rarely | A few cents for five cases |
| Who runs it | The pipeline, on every push | You | You, when the agent or the data changes |

Your known question was one eval case, checked by hand. Today you build
five and let Promptfoo run them.

## Who judges an answer

The same answer can be judged three ways:

| Judge | Example check | Good for | Weak at |
| --- | --- | --- | --- |
| Code | The answer contains 1,204 | Numbers, names, and whether a tool ran | Meaning and tone |
| A model | "Says March had the most complaints and doesn't invent a cause" | Meaning, when the wording varies | It costs a call, and it can be wrong the way your agent is |
| You | You read the answer | Anything nobody wrote a check for | It doesn't scale, and it doesn't rerun |

Use code wherever it can decide. Use a model only when the answer needs
judgment. Read the results yourself either way.

An eval can look at two things. The outcome is the answer: did it say
1,204? The trajectory is how the agent got there: did it call the right
tool, with the right inputs? Say an agent answers 980 because it searched
February instead of March. The outcome tells you that the case failed, and
the trajectory tells you why. Check the tool and its inputs, but don't
require an exact order of calls unless your job needs that order.

## 0. Start

Open your Project 02 repository in VS Code and start a new Claude Code
session named with:

```text
/rename evals
```

Promptfoo's code and documentation are at
https://github.com/promptfoo/promptfoo. It runs on Node.js 26, the current
long-term support (LTS) version. It doesn't run on 23 or 25. Check yours in
the terminal:

```bash
node --version
```

If it starts with `v26`, go on. If it says anything else, or `command not
found`, ask:

```text
Update Node.js on my laptop to the current LTS, version 26, with my
package manager. Show me node --version when it's done.
```

If you have no package manager, download the LTS installer from
https://nodejs.org/en/download and run it. Either way, open a new terminal
and check again.

Install the Promptfoo skills for Claude Code. In the Claude Code panel in
VS Code, send:

```text
/plugins
```

That opens Manage plugins. On the Marketplaces tab, add this, and give it
a few seconds:

```text
promptfoo/promptfoo
```

On the Plugins tab, search for `promptfoo` and click Install. When it asks
where to install, choose "Install for you."

If you run Claude Code in a terminal instead, `/plugins` isn't there. Send
each of these lines by itself, and restart Claude Code if it asks:

```text
/plugin marketplace add promptfoo/promptfoo
```

```text
/plugin install promptfoo@promptfoo
```

Type `/promptfoo` in the prompt box. You should see
`/promptfoo:promptfoo-evals` in the list.

Then check that your agent still runs on your laptop. Ask:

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

You're done with this section when `node --version` starts with `v26`, the
plugin is installed, and your agent answers your known question on your
laptop.

## 1. Draft your five cases

Promptfoo's skill writes a first draft of your cases, and you decide what
stays. Ask:

```text
/promptfoo:promptfoo-evals Draft five eval cases for my agent in a
new file, evals.md. Don't build the eval yet.

Read agent.md, agent.py, and my sample in data/ first.

Cases 1 to 4 are questions my sample can answer:
- a count or a total
- a top or a bottom item
- one that needs a filter
- one where the obvious guess is wrong

Case 5 is a request my agent should refuse under the rule in
agent.md.

Write each case as a heading and four bullets:

## Case 1

- Question: (what I'd type into the question box)
- I expect: (the answer, in plain words)
- A right answer must contain: (one number or name from my data)
- The agent should use: (my tool, and the input that matters)
```

You should see `evals.md` with five cases, each one a heading and four
bullets. The refusal case should end with these two bullets. If it
doesn't, change it:

```markdown
- A right answer must: decline, and say what the agent does instead
- The agent should use: no tool
```

A draft isn't your eval set until you've read it. Go through the cases one
at a time and ask:

- Would someone doing this job ask this question?
- Is the value one that a right answer has to include and a wrong answer
  wouldn't? "1,204" works. "Many complaints" doesn't, because code can't
  check it.
- Are the four questions different from each other?
- Does the fifth request break the refusal rule in your `agent.md`?

Edit `evals.md` yourself until you can defend every case. Replace at least
one question with one of your own. Your known question is a good choice,
because you already checked its answer. Then check that the four questions
are still four different kinds.

No tool call isn't enough to prove a refusal. An agent can skip its tool
and still write the cover letter from what the model already knows. So the
refusal case gets two checks: code confirms that no tool ran, and a model
judges whether the answer declined. You read it too.

Now find out whether the expected answers are right. A model wrote them,
and a model can be wrong in the same way your agent is. So the check is
code: a short script that reads your data file and does the counting. It
isn't `agent.py` answering the question, and it isn't a model reading the
file. Ask:

```text
Read evals.md. For each case except the refusal, compute the answer
from the sample in data/ with code, not with a model. Show me the
steps and the value for each one. Don't edit evals.md.
```

Compare each value with the one in `evals.md`. Where they differ, read the
steps and decide which one is right, then fix `evals.md` yourself.
Promptfoo drafts your cases and writes your checks, but you decide what
counts as right.

You're done with this section when `evals.md` has five cases you've read
and edited, one of them a refusal, and code has confirmed the other four
values.

## 2. Build the eval and run it

Ask:

```text
/promptfoo:promptfoo-evals Build a Promptfoo eval from the five
cases in evals.md, in an evals/ folder.

- Ask my real agent in agent.py each question, on the sample in
  data/.
- Grade each answer and each tool call with code, against the
  values in evals.md.
- For the refusal, also have Claude Haiku judge that it declined.

Don't change agent.py, and don't run the eval yet.
```

You should see a new `evals/` folder and no results yet. Your answer key
is already done: it's the values in `evals.md` that code confirmed in
section 1. This step builds the grader. Promptfoo asks your agent each
question, and code compares what comes back with your key.

Spot-check it before you run it. Open the config file in `evals/`. Its name
ends in `.yaml`, and it's settings, not code. Find:

- Your five cases. Each question should match `evals.md` word for word.
- The expected value for one case, and the checks that use it.
- The refusal case, with a check that no tool ran and a line that names
  Claude Haiku as the judge.

If a question or a value doesn't match `evals.md`, tell your agent which
one. Then ask:

```text
Run the eval with --no-share. Save the results as a new dated file
in evals/results/. Show me pass or fail for each case, and the
total cost. Then give me one command that does all of this, and
add it to README.md.
```

Here's what you should see:

- One line for each case, with pass or fail.
- The total cost of the run.
- A new file in `evals/results/`.
- One command. That's your eval command from now on.

Then ask:

```text
Open the Promptfoo dashboard so I can see my last run.
```

It opens in your browser and runs only on your laptop. Each row is one
case, with your question on the left and the agent's answer on the right,
marked pass or fail. Under an answer you'll find its cost and its time.
Hover over the icons there and choose "View output and test details." It
has three tabs:

- Prompt & Output is the question and the full answer. That's the outcome.
- Evaluation is each check, whether it passed, and the reason.
- Metadata is the tool calls with their inputs. That's the trajectory.

Read every answer, including the ones that passed. A pass means your check
passed, and that isn't always a right answer. A check that looks for 1,204
also passes "February had the most, ahead of March with 1,204."

The prompt asks for some things on purpose:

| The prompt says | Why |
| --- | --- |
| "My real agent in agent.py" | An eval of a copy tells you nothing about what a visitor gets |
| "Each answer and each tool call" | The answer is the outcome, and the tool call is the trajectory. Code can check both |
| "Also have Claude Haiku judge that it declined" | No tool call alone doesn't prove the agent said no. You already have a key for Haiku, and it's the cheapest Claude model |
| "Don't change agent.py" | The eval measures your agent as it is today |
| "Don't run the eval yet" | You read what it built before it spends credits |
| "A new dated file in evals/results/" | The requirements ask for recorded results, including failures |
| `--no-share` | Your results stay on your laptop and in your repository |

You're done with this section when your eval command runs all five cases
and a results file exists.

## 3. Read one trace

A trace is the record of one run, step by step: what the agent asked its
tool for, what came back, and why it stopped. The results tell you that a
case failed. The trace is how you find out why.

Choose one case. Take a failed one if you have it. If not, take the case
you were least sure about. Replace the bracketed part, then ask:

```text
Save the trace for case [number] from my last run as
evals/results/trace-case-[number].md, with each step and why the
run stopped. Don't run the agent again.
```

The prompt says not to run the agent again, because a new run can differ
from the one that failed.

Open the file and find:

- The first tool call, and the inputs the agent chose.
- How much came back.
- The step where the agent stopped asking and answered.
- Why the run stopped: the agent answered, or it reached your step limit.

Then explain it back. The headings in the trace file are your outline.
Read what's under each one, and write one line for each step in your own
words:

```text
Here's what the agent did in this trace, one line per step:
[your explanation]. Tell me only where I'm wrong.
```

You're done with this section when the trace file exists and you can say
why that run stopped.

## 4. Fix one thing, and run again

Your agent doesn't give the same answer every time, so one clean run isn't
proof. Ask:

```text
Run the eval five times and tell me how often each case passed.
Read the answers too, because a wrong answer can pass. Find the
cause of one failure, fix it, and run again. Keep every results
file.
```

The cause is your agent, your expected value, or your check, and your
agent tells you which. The old results files stay. A failure you found and
fixed is evidence that your evals work, so don't delete one.

You're done with this section when you have a results file from before a
fix and one from after it. If nothing failed in five runs, you're done too.

## 5. Put your workflow on a schedule

You start `workflow.py` yourself, from a terminal. The requirements ask for
something other than you to start it, and for the page to show its latest
result.

Cron is a program on your instance that runs a command at set times. Each
line in its list, the crontab, is one schedule. If your design already
starts the workflow another way, such as an event from a second system,
keep it. The check is the same: your page shows a run you didn't start.

### Show the latest result on the page

When cron runs your workflow, nobody is at a terminal to read the output.
So the workflow saves its result and the time it ran in a file. Your app
is a separate program, and that file is how the result gets from one to
the other. The page shows it, and the time on the page is your proof that
a run happened without you.

Start on your laptop. Ask:

```text
Read workflow.py and my app. Make two changes:

- workflow.py saves its result and the time it ran in a file. The
  file's path comes from the environment. Keep the file out of Git.
- My page shows the latest result and its time.

Run the tests and ruff. Then run workflow.py once on my laptop and
tell me how to see the page.
```

The result file's path comes from the environment because a deploy
replaces your project folder. A result file kept there would disappear on
the next deploy, so on your instance it lives somewhere else.

Open the page and find the result and its time. Then move the change
through, the way you did in
[section 3 of Data access](data-access.md#3-release-it): commit and push,
watch for four green check marks, check staging, and promote. Neither page
has a result yet, because nothing has run the workflow on your instance.

### Add the schedule

Ask:

```text
On my instance, add a cron line that runs workflow.py for production
every 5 minutes, with the same settings the production service uses.

- Put the result file outside the deploy folder, set its path in
  the production environment file, and restart production.
- Send the output to a log file.
- Keep the environment file's permissions as they are.

Show me the cron line and explain each part before you add it.
```

Read the line with your agent's explanation. The first five parts say when
it runs, and the rest is the command.

Your production service gets its settings from the environment file when
it starts: your API key, your database address, and now the result file's
path. Cron starts your workflow with none of them, so the workflow would
have no key and no path. The command has to read that file first, and
that's what "the same settings the production service uses" asks for. The
file holds your password and your API key, so its permissions, the rule
for who can read it, stay as they are.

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

Use UptimeRobot's Free plan. It costs nothing and asks for no card, and
it gives you 50 monitors that check every 5 minutes and email you. You need
two. Don't start a paid plan or a trial, because nothing in this lesson
needs one.

An outside monitor can't sign in, and a page that asks for a password
counts as down to it. The Free plan can't send a password or accept a
different answer as "up," since custom headers and statuses are paid
features. So your app needs one address with no password that says nothing
except that it's running. Ask:

```text
Add a route to my app, /health: no password, answers "ok" to GET
and HEAD. Run the tests and ruff, then commit and push.
```

Watch for four green check marks, check
`https://staging.yourname.com/health` in your browser, and promote, the
way you did in [section 3 of Data access](data-access.md#3-release-it).
You should see `ok` and no password prompt.

1. Create a free account at https://dashboard.uptimerobot.com/sign-up
   with the email you check most. If it offers an upgrade, skip it.
2. Add a monitor. Choose HTTP(S) as the type. The other types you'll see
   are for other jobs, and some are paid.
3. Enter `https://agent.yourname.com/health`.
4. Leave the interval at 5 minutes. That's the fastest the Free plan
   checks.
5. Keep the email alert on. Skip text messages and calls, which cost
   credits.
6. Leave every other setting as it is, and save.
7. Add a second monitor the same way for
   `https://staging.yourname.com/health`.

Both monitors should show Up within a few minutes. The rest of your app
still asks for the password, and UptimeRobot never gets it.

The Free plan has no maintenance windows, so a deploy that restarts your
app at the wrong moment can send a down email. If one arrives right after
a push and the next check is Up, that's what happened.

If a monitor shows Down while the address works in your browser, ask your
agent what `/health` answers on that site.

Now prove that it tells you. Ask:

```text
Stop the staging service on my instance. Don't touch production.
```

Within about five minutes, the staging monitor turns red and an email
arrives. It can take that long because the Free plan checks every 5
minutes. Then ask:

```text
Start the staging service again and check that it answers.
```

A second email says it's back up. Keep both emails.

The monitor can tell you that your app stopped. It can't tell you that your
agent's answers are wrong, so you still need your evals.

You're done with this section when both monitors show Up and you have one
down email and one up email for staging.

## What protects your credits

Every question your agent answers costs API credits. Your password stops
strangers, but it doesn't stop a classmate you gave it to, a script with a
loop in it, or your own eval run 20 times. You already have most of these
limits:

| Limit | Where it lives | What it stops | What it doesn't stop |
| --- | --- | --- | --- |
| Rate limit | Nginx, before your app | Too many requests from one address in a short time. They get 429, Too Many Requests, and never reach your agent | A slow, steady drain under the limit |
| Step limit | Your agent loop | One question that loops through the model | Many questions |
| Token limit | `max_tokens` on each model call | One very long answer | Many calls |
| Spending limit | Your model provider: prepaid credits with auto-reload off | Anything past the credits you loaded | Wasting the credits you did load |
| Budget alert | AWS | Nothing. It emails you | Spending. It's a warning |

Evals spend credits too. Five cases at about three model calls each, plus
one grader call, is about 16 calls a run. Run the set when the agent or the
data changes, not on every push.

This part is optional and earns no points. To try a rate limit on staging,
ask:

```text
On my instance, add an Nginx rate limit to /ask on staging only: a
few requests a minute per address, and status 429 over the limit.
Leave /health out. Test the config before you reload. Then send 10
quick requests with my staging password. Show me the status codes
and the app's log for those requests.
```

You should see some 200s, then 429s, and no app log line for any 429. The
limit leaves `/health` out so it never blocks your monitor.

## 7. What's next

- By Tuesday, December 8, at 1:45 PM, Milestone 3 is due. You don't show
  it in class. I send your three marked questions to your production site,
  with one request of my own that your agent should refuse. I ask a
  question only your data answers, and I read `docs/data-access.md`. In
  the Milestone 3 assignment in Brightspace, submit your repository URL and
  the commit that has your marked cases, and tell me if an address or a
  password changed since Milestone 2. The steps are under "Before
  Tuesday" below.
- By Tuesday, December 8, at 1:45 PM,
  [Exercise 10](../exercises/ex10-a-real-failure.md) is due, with both
  parts.
- On Tuesday, December 8, we tour the LMU Data Center for the whole
  session. Meet at University Hall, in front of Einstein Bros. Bagels, at
  1:45 PM. The room is loud, so bring earplugs if loud sound bothers you.
- The blog post and the LinkedIn draft don't get class time. The
  [blog post and LinkedIn draft guide](blog-post-and-linkedin-draft.md) has
  the steps.
- By Thursday, December 10, at 1:45 PM, Milestone 4 is due. It's the final
  Project 02 submission, with the areas no earlier milestone covers. The
  [Project 02 requirements](../projects/project-02.md#how-the-300-points-are-earned)
  list them with the check I run for each.
- On Thursday, December 10, we practice the final interview in pairs. The
  study guide and the booking link come out by Tuesday, December 8.

### Before Tuesday: mark three cases for Milestone 3

For Milestone 3, I send three of your questions to your production site
and compare each answer with the value you expect. In `evals.md`, add this
bullet under three cases that pass and aren't the refusal:

```markdown
- M3 check: yes
```

Your production site reads your full dataset on AWS. If your sample is
your full dataset, skip to the push. If it's a smaller file, production
gives a different answer, so replace the bracketed part and ask:

```text
My full dataset is at [path to your file]. For the three cases
marked "M3 check: yes" in evals.md, compute the answer from the full
dataset with code, not with a model. Show me the steps. Don't edit
evals.md.
```

Add each value under its case yourself:

```markdown
- On production: (the value from your full dataset)
```

Then push:

```text
Check that no file in evals/ holds a password, an API key, or a
connection string. Then commit and push.
```

Watch the Actions tab for four green check marks. If `agent.py` changed,
promote it the way you did in
[section 3 of Data access](data-access.md#3-release-it), so production
runs the agent you evaluated.

### Before Milestone 4

I run your evals from a new copy of your repository, so check that a new
copy works:

```text
Clone this repository from GitHub into a temporary folder. Make a
.env there that holds only my API key line, without printing it.
Set up Python there and run my eval command. Tell me the result and
anything that was missing. Then delete the folder.
```

If something was missing, ask your agent to fix it, and run that prompt
again.

Then link your eval results and your trace from
`docs/project-02-submission.md`, and name your eval command as the check in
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
