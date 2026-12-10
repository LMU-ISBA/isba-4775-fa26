# Final interview study guide

Your final interview is a simulated interview for the job you chose. You draw
the system you built for Project 02, explain it, defend your choices, and
adapt it. You work from memory, without notes, your repository, or a coding
agent.

Interviews run Monday, December 14, through Thursday, December 17, in Hilton
114, and are worth 300 points. Before yours, do these four things:

1. Update your resume so that it links to your GitHub profile and to your
   Project 02 blog post. Your Project 02 repository is private, so publish
   the post where anyone can open it: as a Markdown file in your public
   `career-platform` repository, as a page on your resume site, as a LinkedIn
   article, or on a blogging platform such as Medium or Substack. Your Tell
   me about yourself and the first practice prompt both draw on your resume.
2. Book one 25-minute appointment by Friday, December 11. The booking form
   asks for your Project 02 repository URL:

   https://calendly.com/greg-lontok/4775-final-interview-fa26

3. Submit your pre-interview recording by 11:59 PM the night before your
   appointment. A late recording earns 0 of its 30 points.
4. Practice aloud with a person, then with a coding agent.

You can change your appointment in Calendly until your recording deadline
passes. After that, the appointment and the deadline stand. The syllabus
says a missed interview can't be rescheduled and scores zero.

## How the 25 minutes run

| Minutes | What happens |
| --- | --- |
| 0 to 1 | Tell me about yourself. You answer in about 60 seconds, for the posting you chose |
| 1 to 7 | The opening question. You draw your system on the whiteboard and explain it as you draw |
| 7 to 13 | Follow-ups on your choices |
| 13 to 16 | A challenge you ran into, and how you overcame it |
| 16 to 20 | One changed constraint. You revise your drawing to answer it |
| 20 to 25 | Feedback. I'll name one strength and one thing to practice before a real interview |

Arrive five minutes early and bring nothing. Markers and the whiteboard
are in the room, and your phone and laptop stay in your bag. Your
appointment ends at its scheduled time, so a late start shortens your
interview.

End your Tell me about yourself with a bridge, a sentence that leads into
your project. The opening question follows from it, and it's the same for
everyone:

```text
Tell me about your project.
```

## How you're scored

| Part | Points |
| --- | --- |
| Pre-interview recording, pass or fail | 30 |
| Tell me about yourself | 30 |
| Explain it: your drawing and your explanation | 80 |
| Defend it: the follow-ups | 90 |
| Adapt it: your challenge and the changed constraint | 70 |

Explain it, Defend it, and Adapt it are the three interview areas. Each
area, and Tell me about yourself, gets one level. An A earns 100% of the
points, a B 85%, a C 70%, and a D 50%. No meaningful attempt is an F and
earns 0. When an answer sits between two levels, it gets the higher one.

You won't get a score in the room, so the feedback can stay on what to
practice. Scores post in Brightspace after all interviews finish.

| | A | B | C | D |
| --- | --- | --- | --- | --- |
| Tell me about yourself | About 60 seconds. Covers your education, your initiative (something you started on your own), your relevant work, one personal detail (something that makes you memorable, such as a hobby, and it can tie to the job), and two skills or responsibilities named in the posting. Ends with a clear bridge into your project | A clear bridge, but one target is missing or it runs past 90 seconds | Most targets, but the bridge is weak or missing | A list of facts with no tie to the posting and no bridge |
| Explain it | Draws all six parts from memory: how the posting leads to the page, `/ask`, the agent, its tool, the data on AWS, and the GitHub Actions pipeline that deploys it. Says what each part is for | Five parts are clear. One is missing, vague, or misplaced | The main parts, but the order or the data path is unclear | Names parts but can't connect them |
| Defend it | Gives a reason for each choice, and says what you decided and what your coding agent built | Reasons for most. One answer is only "what" or "the agent did it" | Says what for most, and why for few | Mostly guesses |
| Adapt it | The challenge has the symptom, how you found the cause, the fix, and how you checked it. The changed constraint has your assumptions, a revised drawing, one tradeoff, how you'd verify it, and what could get worse | Both done, with one step missing | One done well, and the other thin | Guesses a fix, or adds parts with no reason |

If your design differs from the one we built in class, draw your own
equivalent of each part. A part you didn't build still counts when you draw
where it goes, say it's missing, and say what it's for.

## Rules that can cost points

- A hint is when I give you the answer to a question about your project.
  I'll ask before I give one, and you can decline and say what you'd check
  instead. The first hint in the interview is free. Each later hint takes
  10 points from the interview area it came in, but never below that area's
  D level. I set each level first, then subtract hint points. A question
  that guides you through your own system isn't a hint.
- Say what you decided and what your coding agent built. One "the agent did
  it" answer is the B line in Defend it. If you can't separate the two at
  all in an interview area, that area scores a D.
- "I don't know, I'd check X" scores better than an invented detail. An
  invented detail drops its interview area one level, at most once per area
  and never below D. Saying a part works when you didn't build it counts as
  an invented detail.

The interview scores your explanation, and Project 02's points score the
build. An honest, accurate account of what exists and what's missing can
still earn an A.

## What you know in advance

You know the rubric, the opening question, the seven kinds of follow-up,
the challenge question, and the four categories of changed constraint. You
don't know which follow-ups I'll ask or which specific change you'll get,
so prepare all of them.

I'll ask about three follow-ups, from these seven kinds:

1. Why you chose this posting, and how your system fits it.
2. Why you chose X over Y, from your decision record.
3. Where the workflow ends and the agent starts.
4. How the agent reaches its data, and what it can't reach.
5. How a change gets from your laptop to production.
6. How you know it works: your evals, a trace, and the monitor.
7. What you decided and what your coding agent built.

For each one, say what you did and why, because Defend it scores the reason.

The challenge question is also the same for everyone:

```text
What was a challenge you ran into on this project, and how did you
overcome it?
```

Pick something that broke or didn't work in your system. Give the symptom,
how you found the cause, the fix, and how you checked it. Your Exercise 10
write-up in `docs/exercise-10.md` is a good place to start.

The changed constraint comes from one of four categories. Use these to
practice the method, since the interview uses a different change.

| Category | A change to practice with |
| --- | --- |
| Model cost | Your model's price doubles next month |
| Model performance | After a model update, your agent gets one kind of question wrong |
| Provider goes down | The AWS region your instance runs in is unavailable for four hours |
| Smaller budget | You have $5 a month for the whole system |

Two of these are about cost, so know what your system costs each month and
which part costs the most.

For any change, state your assumptions, revise the affected part of your
drawing, and give one tradeoff. Then say how you'd verify the new design
and what it could make worse. The LMU Data Center tour on December 8 gives
you material for "provider goes down": power, cooling, network, and what
happens when a part fails.

## Make your pre-interview recording

The pre-interview recording is a practice run of both questions, Tell me
about yourself and the opening question, at a whiteboard. I ask for it so
that your first full attempt doesn't happen in the interview. It's worth 30
points, pass or fail. It passes when all four of these are true:

- You submitted the link by 11:59 PM the night before your appointment. A
  late recording earns 0.
- The link opens for me and the transcript shows. If you used the Box or
  Google Drive fallback below, both files open for me.
- You answer both questions in the recording.
- Your drawing is visible. A sheet of paper counts as a whiteboard, and
  your face doesn't have to be on camera.

There's no length check. Aim for the interview's lengths, about 60 seconds
and about 6 minutes. Record at least a day before your deadline. Zoom
usually takes about twice the recording's length to process it, and
sometimes much longer.

Record it as a cloud recording in your LMU Zoom account:

1. Sign in at https://lmula.zoom.us with your LMU account.
2. Open Settings, then Recording. Under "Advanced cloud recording
   settings," check "Create audio transcript." Select Save.
3. Start a meeting by yourself. Point the camera at your whiteboard or
   paper.
4. If you don't see Record, open More. Select Record, then Record to the
   Cloud. If Record to the Cloud is missing, check that Zoom is signed in
   with your LMU account.
5. Answer both questions, and draw while you explain.
6. Stop the recording and end the meeting.
7. Wait for two emails from Zoom. The first says the recording is ready,
   and the second says the transcript is ready.
8. Back at https://lmula.zoom.us, open "Recordings & Transcripts," then the
   Cloud recordings tab. Open your recording and select Share.
9. Set "Who can view" to "Everyone with the recording link."
10. Open More settings. Turn on "Viewers can download" and "Viewers can
    see transcript."
11. Turn off Passcode, and don't set an expiration date. Select Save.
12. Copy the link and open it in a private browser window. You can also
    ask a classmate to open it.
13. Confirm that the video plays and the transcript shows.
14. Submit the link in Brightspace, in the assignment named "Pre-interview
    recording."

You're done when Brightspace shows your submission before your deadline.

If your link won't open in the private window, open the recording in Zoom
and download the video file and the transcript file. Upload both to one
folder in Box or Google Drive, and share the folder so anyone with the link
can view it. Open that link in a private window, then submit it in the same
assignment. If the transcript email hasn't come after a day, check the
setting in step 2 and record again.

Your link has to work by your deadline, 11:59 PM the night before your
appointment. A link that doesn't open or a missing transcript fails the
check, so don't skip steps 12 and 13.

## Rehearse out loud, five times

Reading your notes isn't practice. Stand at a whiteboard or a sheet of
paper, say both answers out loud, and draw as you talk. Do that at least
five times before your interview. Your pre-interview recording can be one
of the five.

Record each run on your phone or in Zoom, then watch it once. Look for
where you stopped, where you said "the agent did it," and which part you
skipped. Fix one thing in the next run.

The recording covers Tell me about yourself and the opening question. You
can rehearse the challenge question the same way, so it doesn't surprise
you.

Your coding agent can score a run. Give it the transcript, the video
file, or a link to the recording under this prompt:

```text
Here is my practice run. Read
https://github.com/LMU-ISBA/isba-4775-fa26/blob/main/guides/final-interview-study-guide.md
and score it on the rubric. Give me a level for each part, the reason, and
one thing to fix in my next run. Don't rewrite my answer.
```

If you give it only the transcript, it can't see your drawing. Add a photo
or a screenshot of the drawing, so it can check the six parts in the
rubric.

## Practice with a person first

Say your answers aloud to a classmate, friend, family member, or roommate
before you type them to a coding agent. Give your partner the rubric and
three questions to ask after any claim: why, how do you know, and what if
that's wrong.

Run the first 20 minutes in the interview's shape, on a whiteboard or
paper. Then score each part together on the rubric, pick your weakest
part, and try that answer again. We do this in pairs in class on Thursday,
December 10.

## Practice with a coding agent

Run these three prompts in your Project 02 repository. Say each answer aloud
before you send it, and draw on paper when your coding agent asks about your
system.

To draft your Tell me about yourself, paste this with your resume's link
or text under it:

```text
Read my posting and my resume without changing files. Ask me one question
at a time about my education, initiative, relevant work, and one personal
detail. Then help me write a 60-second "Tell me about yourself" in my own
words. Use two skills or responsibilities named in the posting and end
with a bridge into my project.
```

To run a full mock interview:

```text
Read this repository and
https://github.com/LMU-ISBA/isba-4775-fa26/blob/main/guides/final-interview-study-guide.md
without changing files. Run a mock final interview in that shape. Ask one
question at a time and wait for my answer. Score me on the rubric at the
end.
```

To drill one interview area, swap in the name of your weakest:

```text
Drill me on Defend it. Ask one follow-up at a time and wait for my answer
before you give feedback. Don't change files.
```

Check your coding agent's corrections against your own repository, since it
can make mistakes.

### Study your four flows

A flow is one path through your system. Your system has four: the request
flow, the automation flow, the deployment flow, and the verification flow.
The flows are a way to study, and the rubric still scores the six parts in
Explain it.

| Flow | What it follows | What it prepares |
| --- | --- | --- |
| Request | A question from the page to `/ask`, the agent, its tool, the data on AWS, and back | Five of the six parts, and follow-ups 1 and 4 |
| Automation | The schedule, the workflow, and the latest result on the page | Follow-up 3 |
| Deployment | A change from your laptop through GitHub Actions to staging and production | The sixth part, and follow-up 5 |
| Verification | Your evals, a trace, the monitor, and your cost limits | Follow-up 6, and "how you'd verify it" in Adapt it |

To see your own four flows on one page, paste this in your Project 02
repository:

```text
Read this repository. Don't change my project files. Add interview-prep/
to .git/info/exclude. Then write one page, interview-prep/four-flows.html,
and open it. Draw four diagrams of my system as it's built: request
flow, automation flow, deployment flow, and verification flow. Mark
each part as built, missing, or not verified, and name the file that
shows it. Under each diagram, list the rubric parts and the follow-ups
it covers, from
https://github.com/LMU-ISBA/isba-4775-fa26/blob/main/guides/final-interview-study-guide.md
```

You're done when the page opens in your browser and shows four diagrams.
Check one "built" mark against your repository, since your coding agent can
make mistakes.

Explain each diagram aloud. Then close your laptop and draw all four flows
as one drawing, from memory, in six minutes. Open the page again and circle
what you missed.

### Study with /teach

`/teach` is a Claude Code skill that builds short lessons and remembers
what you've learned between sessions. We use it in class on Thursday,
December 10. It works only in Claude Code. With another coding agent, or
if the install fails, use the four-flows prompt above.

`/teach` writes files, so the prompt below keeps them in one folder that
Git ignores. That keeps new files out of the repository you submitted.

1. Open your Project 02 repository in VS Code and start a new Claude Code
   session. Name it, so you can find it again:

   ```text
   /rename interview-prep
   ```

   Then send:

   ```text
   /plugins
   ```

   That opens Manage plugins. On the Plugins tab, search for
   `mattpocock-skills` and click Install. When it asks where to install,
   choose "Install for you."

   If the search finds nothing, open the Marketplaces tab, add this, and
   give it a few seconds. Then search again:

   ```text
   anthropics/claude-plugins-official
   ```

   If you run Claude Code in a terminal instead, `/plugins` isn't there.
   Send this line, and restart Claude Code if it asks:

   ```text
   /plugin install mattpocock-skills@claude-plugins-official
   ```

   Type `/teach` in the prompt box. You should see
   `/mattpocock-skills:teach` in the list.

2. Paste this prompt:

   ```text
   /mattpocock-skills:teach my Project 02 system for my final interview.
   My goal is to draw and explain it from memory. First add
   interview-prep/ to .git/info/exclude and make that folder. Use
   interview-prep/ as your teaching workspace, and write every file there.
   Change no other file.
   Use this repository and
   https://github.com/LMU-ISBA/isba-4775-fa26/blob/main/guides/final-interview-study-guide.md
   as your only sources. Write four short visual lessons: request flow,
   automation flow, deployment flow, and verification flow. Write all four
   now, without waiting for me between lessons. Mark each part as built,
   missing, or not verified. End each lesson by asking me to draw it from
   memory.
   ```

   If it asks about your goal, answer in one sentence. It writes each
   lesson as an HTML file in `interview-prep/lessons/`.

You're done when all four lessons open in your browser.

Then check two things. Check one "built" mark in each lesson against your
repository, since your coding agent can make mistakes. And ask your coding
agent to run `git status`. It should list no new or changed files. If it
lists any, ask your coding agent to move them into `interview-prep/`.

Explain each lesson's diagram aloud. Then close your laptop and draw all
four flows as one drawing, from memory, in six minutes.

To continue another day, open your `interview-prep` session and send:

```text
/mattpocock-skills:teach continue in interview-prep/
```
