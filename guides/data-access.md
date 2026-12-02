# Data access

Session 25 · Tuesday, December 1, 2026 · On your own schedule

Your agent is live at `agent.yourname.com`, and it answers from a file that
travels with your code. In this lesson the data moves to AWS storage, in S3
or in RDS. Your app gets an identity that can read that data and can't
change it. Then you try a write from your instance, and it's refused.

## How this lesson works

The data center tour moved to Tuesday, December 8, so there's no class
meeting on Tuesday, December 1. This lesson takes its place, and you work
through it on your own schedule.

It starts on production. If `agent.yourname.com` doesn't answer your known
question yet, finish [Staging and production](staging-and-production.md)
first. Milestone 2 is still due Thursday, December 3, at 1:45 PM.

This guide is the lesson. It has every prompt, command, and check, so you
can finish with the guide alone. The videos are in this week's module in
Brightspace.

Start with the two idea videos, which run about 3 minutes each. "Who is
asking?" covers identities, and "What may it do?" covers policies. Then
choose your path, S3 or RDS. You do one of them, not both. Work through
section 0, your path's section, and then sections 3 and 4, in order. For
each one:

1. Watch that section's video all the way through, without typing.
2. Do the section from this guide. Copy the prompts and commands from here,
   not from the video.
3. Check the line that starts "You're done." Then go to the next item for
   your path in Brightspace, and skip the items for the other path.

You'll copy two kinds of blocks from this guide. A block of commands goes
in the VS Code terminal, and you paste it yourself. A prompt goes to your
coding agent, Claude Code. The blocks of JSON are examples to read, and you
don't paste them anywhere. "Ask your agent" always means your coding agent.
"Your app" means the page at `agent.yourname.com` that runs your Project 02
agent.

Your screen won't match mine word for word, because your agent writes its
own answers and your data is different. Go by what this guide says you
should see. Your agent may end a reply with its own next step and
"Proceed?" Say no, and use the next prompt in this guide.

Every section has a video, and they're all posted in this week's module.

The voice in the videos is an AI voice reading a script I wrote.

If you get stuck, post in the course's General Teams channel, so everyone
can see the answer, or send me a DM.

Your evidence for this lesson is Part 2 of
[Exercise 10](../exercises/ex10-a-real-failure.md), due Tuesday, December 8,
at 1:45 PM. Section 4 says what to paste.

## Objectives

By Tuesday, December 8, at 1:45 PM, you'll have:

- Your data in an S3 bucket or in your RDS database.
- An identity for your app that can read that data and nothing else: an
  instance role for S3, or a read-only database user for RDS.
- Your production page answering a question from that data.
- One write that was denied, saved as text.
- `docs/data-access.md`, with the policy or the permissions your app runs
  under.

## Learning objectives

By the end of this lesson, you should be able to:

- Name the identity behind a request: root, your IAM user, or a role.
- Explain why your app uses a role and not an access key.
- Read a policy statement as an effect, an action, and a resource.
- Say what least privilege means, and point to it in your own system.
- Explain what a permissions boundary adds.
- Explain why a denied write is the result you want.
- Say how a read-only database user is the same idea in a database.

## Two questions

AWS asks two questions about every request before it does anything. The two
idea videos cover them, and the rest of this lesson uses them.

### Who is asking?

Every request you make to AWS carries an identity, and so does every
request your coding agent makes. You already use two identities. Today your
app gets one of its own.

| Identity | Who uses it | How it signs in | What it's for |
| --- | --- | --- | --- |
| Root | You, rarely | Your email, password, and MFA, in the browser | Owning the account. On the S3 path it pastes one policy |
| isba-student | You and your coding agent, on your laptop | `aws login`, for up to 12 hours | Building things: the bucket, the upload, and the role |
| An instance role, on the S3 path | Your app, on your instance | Nobody signs in. AWS hands the instance temporary credentials | Reading your data |
| A database user, on the RDS path | Your app, on your instance | A password in the environment file on your instance | Reading your data |

Your app could also sign in with an access key, which is a permanent user
name and password for programs, saved in a file on the instance. We don't
do that. A key in a file gets copied and committed, it never expires, and
it works from any computer. A role has no key to leak.

### What may it do?

An identity alone gets nothing, because the answer to every request starts
as no. A policy changes that. It's a list of statements, and each statement
has three parts:

```json
{
  "Effect": "Allow",
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::isba-4775-data-7k2q9xmd/*"
}
```

Read it as a sentence: allow reading a file, for every file in this one
bucket. An ARN is the full name AWS gives a resource, and the `/*` at the
end means every object inside the bucket.

Least privilege means an identity gets what its job needs, and nothing
more. Your agent's job is to answer questions from your data, and reading
is enough for that. So your app can read, and you can still create, upload,
and delete:

```mermaid
flowchart LR
    U["isba-student, on your laptop"]
    A["Your app, on your instance"]
    D[("Your data")]

    U -->|"create, upload, delete"| D
    A -->|"read"| D
    A --x|"write: denied"| D
```

This matters when something goes wrong. If someone finds a bug in your app,
or talks your agent into something, the most they can do is read what your
agent already reads.

## Choose your path

You chose S3 or RDS in the
[workflow and agent lesson](workflow-and-agent.md#decide-where-your-data-goes).
Do one path, not both. Both earn the same credit. If your full dataset is
larger than about 50 MB, take the RDS path, even if you chose S3 earlier.
If you haven't decided,
choose S3 when your tool reads the whole file and filters it in Python.
Choose RDS when you'd like SQL to do the filtering.

| | S3 path | RDS path |
| --- | --- | --- |
| Your data becomes | One file, called an object, in a bucket | Rows in a table |
| Your app's identity | An instance role | A database user |
| Least privilege is | A policy that lists and reads one bucket | Permission to run SELECT on your table |
| The denied write | An upload from your instance | An INSERT by that user |
| Root is needed | Once, to paste a policy | Never |
| Your sections | 0, 1, 3, and 4 | 0, 2, 3, and 4 |

Both paths start and end with the same sections. Here's the order of the
work, with each box named for a heading in this guide:

```mermaid
flowchart TD
    P0["0. Start on production<br>Choose your data question"]
    P0 --> S1 & R1

    subgraph S3path ["1. S3 path"]
        S1["Add the S3 permissions<br>(root, once)"] --> S2["Create the bucket<br>and upload your data"]
        S2 --> S3b["Give your instance a role"]
        S3b --> S4["Ask who the instance is<br>(upload denied)"]
        S4 --> S5["Read the bucket from your app"]
    end

    subgraph RDSpath ["2. RDS path"]
        R1["Load your data<br>into a new database"] --> R2["Create a read-only user"]
        R2 --> R3["Ask who the database user is<br>(INSERT denied)"]
        R3 --> R4["Read the database from your app"]
    end

    S5 & R4 --> P3["3. Release it"]
    P3 --> P4["4. Record your evidence"]
```

On your laptop, your app keeps reading the sample in `data/` on both paths.
Your laptop has no role, and your database only accepts connections from
your instance. The copies on your instance read from AWS.

## 0. Start on production

Do this from the network you'll work on. Your AWS sign-in lasts less than a
day, and your instance accepts SSH from one IP address.

In the browser, sign in to the AWS console as isba-student, not as root.
Then sign in the CLI and check who it thinks you are:

```bash
aws login --profile isba-4775 --region us-east-1
aws sts get-caller-identity --profile isba-4775
```

The output opens in a viewer that ends with `(END)`. Press q to get your
prompt back. On Windows, the output can print with no viewer, and there's
nothing to quit. Find the line that starts with `"Arn"`. It should end in
`user/isba-student`. That line is AWS answering "who is asking?" for your
laptop. If it ends in `:root`, follow the fix in section 5 of the
[AWS migration guide](aws-migration.md).

Open your Project 02 repository in VS Code and start a new Claude Code
session named with:

```text
/rename data-access
```

If you changed networks since the last lesson, SSH will time out. Run the
access prompt in
[section 0 of Staging and production](staging-and-production.md#0-check-your-access)
again.

Now check production yourself:

1. Open `https://agent.yourname.com` and enter the production password.
   It's in your `.env` from the last lesson, and the user name stays blank.
2. Ask your known question.
3. Compare the answer with `docs/known-question.md`.
4. Read the commit at the bottom of the page, and write it down.

Then see where the answer came from. Ask your agent:

```text
Show me the lines in agent.py where the tool reads its data. Tell me
which file it reads, its size in bytes, how many records it has, and
whether Git tracks it. Then list every other data file in data/ with
its size. Don't change anything.
```

That file is in your repository, so it reached your instance inside a
commit. After this lesson, the code still arrives in a commit, and your
instance reads the data from AWS. Keep the sample in Git, because your
laptop and your tests still read it.

### Choose your data question

You need one question that only your data can answer, with an answer you've
checked. You'll ask it on staging and on production, and it's the first
half of your evidence.

Your agent's answer above tells you which case you're in:

- The file your tool reads is the only data file. That file is your full
  dataset, your known question is your data question, and you can skip the
  prompt below.
- `data/` also holds a larger file, which Git may or may not track. That
  file is your full dataset, and the file your tool reads is a sample of
  it.
- Your data is several files. Ask your agent to combine them into one
  file, with a field that says which file each record came from. That
  combined file is your full dataset on either path.

If you meant to download a larger dataset and never did, use the file you
have. You can upload a larger one later under the same object name,
without changing any code.

This guide calls the copy in `data/` "the sample" from here on, even when
it's your full dataset.

In the second and third cases, write a question the sample can't answer.
Replace the bracketed parts with your question and the path to your full
dataset, then ask:

```text
Here's my data question: [your question]. My full dataset is at
[path to your file]. Compute the answer from the full dataset with
code, not with a model, and show me the steps. Add the question, the
answer, and today's date to docs/known-question.md.
```

Read the steps and check that the answer makes sense to you.

You're done with this section when production answers your known question,
you've written down its commit, and your data question and its answer are
saved.

## 1. The S3 path

Skip to section 2 if you chose RDS.

S3 is AWS's file storage. These words come up in every part of this
section:

| Term | What it means |
| --- | --- |
| Bucket | A container for files in S3. No two buckets in all of AWS can have the same name, even in different accounts |
| Object | One file in a bucket |
| Key | An object's name inside its bucket, such as `pageviews.json` |
| Block Public Access | Four settings that keep a bucket off the public internet. A new bucket has all four on |

### Add the S3 permissions

Your user's policy from the AWS migration allows EC2 and RDS only. See that
for yourself before you change it:

```bash
aws s3 ls --profile isba-4775
```

You should see one line with `AccessDenied` and `s3:ListAllMyBuckets`.
Your user has an identity, and no statement in its policy allows S3. That's
the second question at work. If the command says your session expired
instead, check that your browser is signed in as isba-student, then run the
two commands from section 0 again.

An IAM user can't change its own permissions, so root does this part. You
replace the policy's text with a new version.

Don't run `aws login` at any point while the browser is signed in as root,
because the CLI picks up the browser's sign-in.

1. Sign out of the AWS console, and sign back in as the root user.
2. Open Policies and choose `ISBA4775EC2Migration`:
   https://console.aws.amazon.com/iam/home#/policies
3. On the Permissions tab, choose Edit, then JSON.
4. In a second browser tab, open the policy file and copy all of it with
   the Copy raw file button:
   https://github.com/LMU-ISBA/isba-4775-fa26/blob/main/guides/aws-ec2-deployment-policy.json
5. Back in the console, click in the editor. Press Ctrl+A to select the
   old policy, then Ctrl+V to paste the new one over it. On a Mac, it's
   Cmd+A, then Cmd+V. Scroll through the editor and find a statement
   named `ListBucketNames`. It's the seventh one. If it isn't there, the
   old policy is still there. Copy the file again and paste again.
6. Choose Next.
7. Check the summary. S3 is now in the list of services.
8. Make sure "Set this new version as the default" is ticked, and choose
   Save changes.
9. Sign out, and sign back in as isba-student.

The policy stays attached to isba-student, so you don't attach it again. A
policy keeps at most five versions. If you've reached the limit, the
console offers to remove the oldest version that isn't the default. Accept,
and choose Save changes.

Your CLI session keeps working, and it picks up the new permissions by
itself. Check both:

```bash
aws sts get-caller-identity --profile isba-4775
aws s3 ls --profile isba-4775
```

The first should still end in `user/isba-student`. The second should show
no error. It prints nothing if you have no buckets yet, or the names of
buckets you made before.

Here's what the new version adds, in plain words:

| It lets isba-student | With this limit |
| --- | --- |
| Create and delete buckets | Only buckets named `isba-4775-` and something, in us-east-1 |
| Upload, read, and delete objects | Only in those buckets |
| Create a role and write its policy | Only a role named `isba-4775-` and something, and only with a read-only ceiling on it |
| Attach that role to an instance | Only to EC2, in us-east-1 |

To have each statement explained, ask your agent:

```text
Review this deployment policy with me, one statement at a time:
https://raw.githubusercontent.com/LMU-ISBA/isba-4775-fa26/main/guides/aws-ec2-deployment-policy.json
```

You're done with this part when `aws s3 ls` runs with no error and your
identity still ends in `user/isba-student`.

### Create the bucket and upload your data

Every bucket in this course starts with `isba-4775-`, because that's the
only kind your policy lets you create. The rest of the name is random
letters and digits. Leave your own name out of it, since bucket names show
up in error messages and in your notes.

Replace the bracketed part, then ask:

```text
Using the AWS CLI profile isba-4775, create an S3 bucket in us-east-1
named isba-4775-data- followed by eight random lowercase letters and
digits. Keep every default setting. Confirm that all four Block
Public Access settings are on. Then upload my full dataset, [path to
your file], and list the bucket. Show me the local file's size in
bytes next to the object's size. Write the bucket name and the
object's key in docs/data-access.md, with no secrets.
```

If you combined several files in section 0, use the combined file here.
Your app reads one object.

You should see the bucket's name, four settings that say `true`, and one
line for your object. The two sizes should be the same number. Your agent
may also try to read the bucket's versioning, ownership, or policy and get
`AccessDenied`. Your policy doesn't allow those reads, and this step
doesn't need them. Check it yourself. Replace `yourletters` with the end of your bucket's name first:

```bash
aws s3 ls s3://isba-4775-data-yourletters --recursive --profile isba-4775
```

The number before the object's name is its size in bytes.

You're done with this part when your object is listed, its size matches
your file's, and `docs/data-access.md` has the bucket name and the key.

### Give your instance a role

Before you read on, predict it. Your app on the instance has no AWS
identity right now. If it asked S3 for your file, what would S3 say?

It would refuse, because nobody is asking. So the instance gets a role. The
prompt uses these terms:

| Term | What it means |
| --- | --- |
| Role | An identity with no password and no keys. Nobody signs in to it. A service is allowed to use it |
| Trust policy | The part of a role that says who may use it. Yours says EC2 only |
| Inline policy | A policy written on the role itself. It's the list of what the role may do |
| Permissions boundary | A second policy on the role that works as a ceiling. The role can do only what its own policy and the boundary both allow |
| Instance profile | The holder that connects a role to an EC2 instance. You create it, put the role in it, and attach it |
| Temporary credentials | A short-lived sign-in that AWS hands the instance and replaces every few hours. Nothing is saved in a file |

Ask:

```text
Using the AWS CLI profile isba-4775, give my EC2 instance a role that
can read my data bucket and do nothing else. The instance is in
docs/instance.md and the bucket is in docs/data-access.md.

- Name the role and its instance profile isba-4775-app-reader.
- Only EC2 may use the role.
- Create it with the permissions boundary
  arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess. My policy denies
  the call without it.
- Give it one inline policy named read-one-bucket, which allows
  s3:ListBucket on my bucket and s3:GetObject on its objects.
- Don't add tags, and don't attach any other policy.
- Attach the instance profile to my instance. Don't restart it. If
  my instance already has a profile, stop and tell me.

Show me the trust policy and the inline policy before you create
anything, and wait for my answer. When it's done, save both in
docs/data-access.md.
```

Four lines in that prompt are there for a reason:

| The prompt says | Why |
| --- | --- |
| "Only EC2 may use the role" | That's the trust policy. Without it, nothing could use the role, or the wrong thing could |
| "Create it with the permissions boundary" | The boundary is a ceiling. Even if the inline policy were written too wide, the role could only read S3. Your policy lets you create a role only when that ceiling is on it |
| "s3:ListBucket on my bucket and s3:GetObject on its objects" | This is least privilege: two actions, on one bucket |
| "Show me the trust policy and the inline policy before you create anything" | You read a policy before it takes effect, the same way you read a plan |

Your agent shows you two documents and waits. The trust policy is short.
It should name one service, `ec2.amazonaws.com`, and one action,
`sts:AssumeRole`, which means "use this role":

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "ec2.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

Then read each statement of the inline policy as a sentence before you
approve it. It should look like this, with your bucket's name:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListTheDataBucket",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::isba-4775-data-yourletters"
    },
    {
      "Sid": "ReadTheDataObjects",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::isba-4775-data-yourletters/*"
    }
  ]
}
```

Find the two actions and the two resources. One resource is the bucket, and
the other, with `/*`, is the objects in it. There's no statement for
uploading or deleting. `Version` is always that date, and a `Sid` is only a
label, so your agent's labels and spacing can differ from mine. If yours
has a third action or a second bucket, ask your agent why before you
approve.

Two things can look like failures here and aren't. Attaching the profile
can fail right after it's created, because IAM takes a few seconds to catch
up, and your agent should wait and try again. Your agent may also try to
list every role in the account, or to read the boundary policy, and get
`AccessDenied`. Your policy only lets you see roles named `isba-4775-` and
something, so those denials are correct.

You're done with this part when your agent reports that the instance
profile is attached to your instance, and both policies are saved in
`docs/data-access.md`.

### Ask who the instance is

Now ask the two questions from the instance. Predict first: of the four
steps in this prompt, which will fail? Then ask your agent:

```text
On my instance, using the instance's role and no access keys, do
these four things. Show me each result exactly as printed, and never
print credentials.

1. Ask AWS who is asking.
2. List my data bucket.
3. Read the first 200 characters of my data object.
4. Try to upload a small test file to the bucket.

If a tool is missing on the instance, tell me what you'd install and
why, and wait for my answer. Don't change the role to make step 4
work.
```

Your instance probably has no AWS CLI yet. Your agent will ask to install
it, or to use Python with boto3 for the four steps. Approve either one, but
don't approve a `sudo pip install` for the whole system. If
it runs the four steps with a tool that's already there and then offers to
install the AWS CLI, you can say no. You have what you need.

Here's what you should see:

| Step | You should see | What it means |
| --- | --- | --- |
| 1 | An `Arn` that ends in `assumed-role/isba-4775-app-reader/` and your instance's ID | The instance is asking as the role, with temporary credentials. No key is on the instance |
| 2 | Your object, with its size | The first statement works |
| 3 | The start of your data | The second statement works |
| 4 | An error with `AccessDenied` and `s3:PutObject` | No statement allows an upload, so AWS says no |

The error in step 4 is the result you want, and it's the second half of
your evidence. Copy the whole error as text now. Paste it into
`docs/exercise-10.md` under a heading named "Part 2: data access," and
create the file if you don't have it yet. The error includes your AWS
account number and your instance's ID. Your repository is private, so you
can leave them in.

If step 4 works and the file uploads, stop. Tell your agent the write
wasn't denied, and ask which identity ran it.

If step 1 says it can't find credentials, the profile isn't attached yet.
Wait a minute, then ask your agent to check the attachment.

The role belongs to the instance, and not to one program. Staging,
production, and your resume site all run there, so all three can now read
that one bucket. That's a reason to keep the role this small.

You're done with this part when steps 1 to 3 work, step 4 is denied, and
the error is pasted in `docs/exercise-10.md`.

### Read the bucket from your app

Your tool still reads the file in your repository. Now it changes to read
the object in S3 when it runs on your instance. The prompt uses three
terms:

| Term | What it means |
| --- | --- |
| boto3 | AWS's library for Python. Your code calls it to read the object |
| Default credentials | boto3 looks for credentials in a fixed list of places. On your instance it finds the role's temporary credentials by itself, so your code never handles them |
| The environment | Settings your app reads when it starts. On your instance they're in the two environment files from the last lesson |

Ask:

```text
Change the tool in agent.py to read my data from S3.

- Read the bucket name and the object key from the environment, as
  DATA_BUCKET and DATA_KEY. When they're set, read the object with
  boto3 and its default credentials. Put no access keys in the code,
  in .env, or on the instance.
- When they aren't set, read the sample in data/ as it does now, so
  my laptop and the tests work without AWS.
- Write where the data came from in the server log on each tool call,
  and show it at the bottom of the page, next to the environment name
  and the commit.
- Keep the tool's inputs and its output the same.
- If my full dataset's format or field names differ from the
  sample's, tell me before you change the tool.

Add boto3 to the requirements. Add a test for each source that runs
without AWS. Then run the tests and ruff.
```

Three lines in that prompt are there for a reason:

| The prompt says | Why |
| --- | --- |
| "Its default credentials," and no access keys | The role already gives the instance an identity. A key would be a second one, and it could leak |
| "When they aren't set, read the sample" | Your laptop and GitHub's runners have no role. The tests have to pass there, or nothing deploys |
| "Show it at the bottom of the page" | It's how you'll tell a copy that reads S3 from one that quietly went back to the sample |

Then give the two copies on your instance the settings. A bucket name isn't
a secret, so your agent can do this for you:

```text
Add DATA_BUCKET and DATA_KEY to my app's two environment files on my
instance, staging and production. Don't print the other values in
those files, and don't restart anything yet. If a script in my
repository writes those files, update it so it keeps these settings.
Then confirm that both files have both names, without printing any
value.
```

Check it on your laptop. Ask your agent to restart the app there, then ask
your known question on the page and read the bottom of it. It should say
the data came from the sample file, because your laptop has no bucket
setting.

You're done with this section when the tests and ruff pass, your laptop's
page names the sample as its source, and your agent has confirmed the two
setting names in both files. Go to section 3.

## 2. The RDS path

Skip this section if you chose S3.

Your RDS instance already runs for your resume site. One RDS instance can
hold more than one database, so your agent's data gets a database of its
own, next to the resume site's. A user of the new database can't read the
resume site's tables.

```mermaid
flowchart LR
    R["Resume site"]
    A["Your app"]

    subgraph RDS["Your RDS instance"]
        C[("Resume site's database")]
        D[("agent_data")]
    end

    R -->|"owner: can change anything"| C
    A -->|"agent_reader: SELECT only"| D
```

These words come up in every part of this section:

| Term | What it means |
| --- | --- |
| RDS instance | The database server AWS runs for you. Yours accepts connections only from your EC2 instance |
| Database | One named set of tables on that server. A server can hold several |
| Owner | The user your resume site connects as. It can create, change, and delete anything in its database |
| Master login | The first user AWS made when you created the RDS instance. It can create databases and users. On some setups it's also the owner |
| Database user | An identity inside the database, with a name and a password. It's the database's answer to "who is asking?" |
| GRANT | The SQL command that gives a user one permission. It's the database's answer to "what may it do?" |
| Connection string | One line with the database's address, the database name, the user, and the password. It's a secret |

Your laptop can't reach the database, so all of this work happens on your
instance, through SSH. This path needs nothing from root.

### Load your data into a new database

Replace the bracketed part, then ask:

```text
My RDS PostgreSQL instance holds my resume site's database, and it
accepts connections only from my EC2 instance. The EC2 instance's
details are in docs/instance.md. Using the AWS CLI profile isba-4775 and SSH,
find the database's address and a login that can create a database
and a user. Start with how my resume site on the instance connects.
If that login can't do both, look for the master login from the AWS
migration and tell me where you found it. The migration plan and
notes in my resume site's repository say where its password is kept.
If it's in a file on my laptop, send it to the instance without
reading it into this chat. Don't print any password or connection
string, and don't put one in a command line. If neither works, stop
and give me options.

Then plan how to put my Project 02 data, [path to your file], in a
new database named agent_data on that same RDS instance:

- Show me the table design, with a column for each field in my
  records.
- Copy the file to the instance, create the database and the table,
  and load every record.
- Change nothing in my resume site's database.

Show me the plan and wait for my answer. After I approve it, run it.
Then tell me the row count in the table and the record count in the
file. Write the database name, the table name, and its columns in
docs/data-access.md, with no secrets.
```

Five lines in that prompt are there for a reason:

| The prompt says | Why |
| --- | --- |
| "Start with how my resume site on the instance connects" | Your agent in this repository has never seen the database. The resume site's settings on the instance hold the address and a login that works |
| "A login that can create a database and a user" | The resume site's own login usually can't do either one. The master login from the migration can, so your agent looks for it and tells you where it was |
| "Don't print any password or connection string" | Whatever prints in the chat can end up in a log or a screenshot |
| "A new database named agent_data" | Your agent's data stays apart from the resume site's tables, so a mistake here can't reach them |
| "Show me the plan and wait for my answer" | The load runs on the database your live site depends on. You read every step before one of them runs |

Read the plan before you approve it. Find the table design, and check that
you recognize every column. Find which login the plan uses, and check that
no step changes that login or your resume site's database.

If your agent stops and gives you options, choose the one that uses the
master login as it is. Don't approve a step that resets a password, because
your resume site may be using it. If no option works without a reset, post
in the General Teams channel or send me a DM before you go on.

You should see two counts that match: the rows in the table and the records
in your file. Then open your resume site and check that it still loads.

You're done with this part when the counts match, your resume site loads,
and `docs/data-access.md` has the database name, the table name, and its
columns.

### Create a read-only user

Before you read on, predict it. Your agent answers questions from this
table. Which of these does it need: SELECT, INSERT, UPDATE, or DELETE?

It needs SELECT, which reads rows, and none of the others. So your app gets
a user that can do that one thing. Its password is a secret, and it has to
stay out of the chat. What's printed there is sent to the model and saved
in the session. This time your agent can keep it out by itself, because the
password is made on the instance and never leaves it.

Ask:

```text
In the agent_data database, create a user named agent_reader for my
app. It can connect to agent_data and run SELECT on my data table,
and nothing else: no INSERT, UPDATE, or DELETE, and no creating
tables. It must not be able to read my resume site's data. Change
nothing in the resume site's database to get there. Use the login
that created agent_data. If it can't create a user, stop and give me
options.

Generate the password on the instance, with letters and digits
only, and write the connection
string straight into my app's two environment files there, staging
and production, as DATABASE_URL, in the plain form that starts with
postgresql://. Leave my resume site's environment file alone. Never
print the password, the connection string, or the other values in
those files, and never bring them to my laptop. If a script in my
repository writes those files, update it so it keeps this setting.
Don't restart anything yet.

Show me the SQL before you run it, without the password, and wait
for my answer. When it's done, show me what agent_reader is allowed
to do, and save that in docs/data-access.md with no secrets.
```

Three lines in that prompt are there for a reason:

| The prompt says | Why |
| --- | --- |
| "SELECT on my data table, and nothing else" | This is least privilege: one permission, on one table |
| "Generate the password on the instance" | A secret that never crosses to your laptop can't end up in the chat or in Git |
| "Show me the SQL before you run it" | You read a permission before it takes effect, the same way you read a plan |

In the SQL, find the line that starts with `GRANT SELECT`. That line is the
whole list of what your app may do to the table. The other grants only let
the user in: `CONNECT` on the database and `USAGE` on the schema, which is
the folder inside a database that holds its tables.

When it's done, the permissions your agent shows should have one line for
your table, and that line should say SELECT and nothing else.

You're done with this part when `docs/data-access.md` shows what
`agent_reader` may do, and your agent has confirmed that both files have
`DATABASE_URL`, without printing it.

### Ask who the database user is

Now ask the two questions from the instance. Predict first: of the four
steps in this prompt, which will fail? Then ask your agent:

```text
On my instance, connect as agent_reader with the connection string
in my app's production environment file, without printing it or any
other value in that file. Show me each result exactly as printed.

1. Ask the database who is connected.
2. Count the rows in my data table.
3. Try to insert one row into my data table.
4. Connect to my resume site's database as agent_reader, and try to
   read one table.

Don't change any permission to make steps 3 or 4 work.
```

Here's what you should see:

| Step | You should see | What it means |
| --- | --- | --- |
| 1 | `agent_reader` | Your app connects as its own user, and not as the owner |
| 2 | The same row count as before | SELECT works |
| 3 | `permission denied for table` and your table's name | Nothing grants INSERT, so the database says no |
| 4 | `permission denied for table` and a resume site table's name. `permission denied for database` or `for schema` is also fine | The user can't read anything in that database |

The error in step 3 is the result you want, and it's the second half of
your evidence. Copy the whole error as text now. Paste it into
`docs/exercise-10.md` under a heading named "Part 2: data access," and
create the file if you don't have it yet.

If step 3 works and the row goes in, stop. Tell your agent the write wasn't
denied, and ask which user ran it.

You're done with this part when steps 1 and 2 work, steps 3 and 4 are
denied, and the error from step 3 is pasted in `docs/exercise-10.md`.

### Read the database from your app

Your tool still reads the file in your repository. Now it changes to query
the table when it runs on your instance. The prompt uses three terms:

| Term | What it means |
| --- | --- |
| Driver | The Python library that talks to PostgreSQL. Your code hands it a query, and it returns rows |
| Query parameters | Values handed to the driver separately from the SQL text. The database treats them as data and never runs them as commands |
| The environment | Settings your app reads when it starts. On your instance they're in the two environment files from the last lesson |

Ask:

```text
Change the tool in agent.py to read my data from the database.

- Read the connection string from the environment, as DATABASE_URL.
  When it's set, query my data table. Its name and its columns are in
  docs/data-access.md. Pass the tool's inputs as query parameters,
  and never build SQL text from them.
- When it isn't set, read the sample in data/ as it does now, so my
  laptop and the tests work without the database.
- Write where the data came from in the server log on each tool call,
  and show it at the bottom of the page, next to the environment name
  and the commit. Never log or show the connection string, including
  in an error message.
- Connect with sslcertmode set to disable. My app has no client
  certificate, and my service may not be able to read its home
  folder, where the PostgreSQL library looks for one.
- Keep the tool's inputs and its output the same.

Add psycopg, the PostgreSQL driver (version 3, with its binary package), to
the requirements. Add a test for each source that runs without a
database. Then run the tests and ruff.
```

Four lines in that prompt are there for a reason:

| The prompt says | Why |
| --- | --- |
| "Pass the tool's inputs as query parameters" | The model writes those inputs, and it takes its question from whoever is at the page. Text built into SQL can be run as SQL |
| "When it isn't set, read the sample" | Your laptop and GitHub's runners can't reach the database. The tests have to pass there, or nothing deploys |
| "Show it at the bottom of the page" | It's how you'll tell a copy that reads the database from one that quietly went back to the sample |
| "Connect with sslcertmode set to disable" | The PostgreSQL library looks in the home folder for a certificate your app doesn't have. A service that can't read that folder gets an error there, the library tries again without encryption, and RDS refuses it. Your tests don't open a real connection, so they pass and staging fails |

You now have two layers. Parameters keep a visitor's words from running as
SQL. If something still got through, it would run as `agent_reader`, which
can only read.

Check it on your laptop. Ask your agent to restart the app there, then ask
your known question on the page and read the bottom of it. It should say
the data came from the sample file, because your laptop has no connection
string.

You're done with this section when the tests and ruff pass, and your
laptop's page names the sample as its source. Go to section 3.

## 3. Release it

Both paths meet here. Your change is code, so it takes the same path as any
other change: a push, the checks, staging, and a promotion by hand.

Your data doesn't take that path. It sits in one place, and both copies of
your app read it there. A promotion moves the code that reads the data, and
never the data. The staging deploy and Promote each restart their copy, and
that's when each copy reads the new settings.

Ask:

```text
Commit and push.
```

If your agent runs reviews before a commit, read the findings and answer.

You'll promote this change in the fifth row of the table below. Before you
get there, make the release decision from the last lesson: which commit you
tested, what you observed, and release or hold. The source at the bottom of
the staging page is one more thing to observe.

Move the change through, one place at a time:

| Where | What you do | What you should see |
| --- | --- | --- |
| GitHub | Watch the run in the Actions tab | Four green check marks |
| Staging | Open `https://staging.yourname.com` and read the bottom of the page | Staging, the new commit, and your bucket or your database as the source |
| Staging | Ask your data question | The answer in `docs/known-question.md` |
| Production | Read the bottom of the page | The old commit. Nothing has been promoted |
| GitHub | Run Promote with the new commit, with the button or through your agent | A green check mark |
| Production | Read the bottom of the page, then ask your data question | The same commit as staging, your bucket or your database as the source, and the same answer |

For the fifth row, you can stay in your terminal. If you set up the GitHub
CLI in the last lesson, your agent can start Promote for you. You don't
open the Actions tab, and you don't type the commit into a form. Make the
release decision first, then ask:

```text
Run the Promote workflow for the commit I tested on staging. Tell me
the commit before you start it. Then watch the run and tell me the
result.
```

It's the same workflow the Run workflow button starts, and it makes the
same checks. The decision to release is still yours. If you skipped the
GitHub CLI, use the button, as you did in the last lesson.

Then read the log for that question on production:

```text
Show me the production log lines for the question I asked a moment
ago. Which line says where the data came from?
```

Seven things can go wrong here, and each has a place to look:

| What you see | What it usually means | What to do |
| --- | --- | --- |
| A red X on Tests | A test tried to reach AWS or the database from GitHub's runner | Follow [When a step is red](staging-and-production.md#when-a-step-is-red) |
| A red X on Secrets scan | A new test holds a made-up password or connection string that looks real to the scanner | The same steps. If it's a made-up value in a test, ask your agent to change it. If it's a real password or key, send me a DM before you do anything else. Don't turn the scan off |
| Staging says the source is the sample file | The setting isn't in the staging environment file, or the file has a different name for it | Ask your agent to compare the names in the code with the names in the file, without printing values |
| Staging shows an error where the answer should be | The app reached AWS and was refused, or couldn't connect | Ask for the staging log lines, and read the error before you change anything. Then ask your agent for the cause. Don't approve a change that gives the role, the database user, or the login more access. The fix is in the code, a setting, or the attachment |
| Staging answers, but not with the answer in `docs/known-question.md` | The app read different data from the data you checked | Ask for the staging log lines for that question, and read the source and how many records came back |
| Production is wrong after Promote | The new commit behaves differently there | Follow [If a release goes wrong](staging-and-production.md#if-a-release-goes-wrong) |
| On the RDS path, the staging log says `OperationalError`, and the same code read the table when your agent tested it by hand | The app can't open an encrypted connection from inside its service. The service can't read its home folder, and the PostgreSQL library stops there | Ask your agent to connect with `sslcertmode` set to `disable`, in the code. Don't change the service or the environment files |

Copy your data question, the answer, and the line at the bottom of the
production page as text, and paste them into `docs/exercise-10.md` under
"Part 2: data access." That's the first half of your evidence.

You're done with this section when production shows the same commit as
staging, names your bucket or your database as its source, and answers your
data question.

## 4. Record your evidence

Your evidence for this lesson is Part 2 of
[Exercise 10](../exercises/ex10-a-real-failure.md). It goes in the same
file as Part 1, `docs/exercise-10.md`, under a heading named "Part 2: data
access." It has three things:

1. Your data question and your agent's answer, copied as text from your
   production page, with the line at the bottom of the page. That line
   has the environment, the commit, and the data source.
2. The denied write, copied as text: the upload error from your instance,
   or the INSERT error from `agent_reader`.
3. One sentence, in your own words, on what your agent can reach and what
   it can't.

You pasted the first two as you went, so check that both are there. If the
denied write is missing, run the "Ask who" prompt from your path again. On
the S3 path, copy step 4. On the RDS path, copy step 3. You type the
sentence yourself.

Your bucket name, your role name, and your database user's name can go in
the file. So can the AWS account number and the instance ID that show up
inside the S3 error. They're names, and nobody can sign in with them.
Passwords, access keys, and connection strings can't.

Before you write the sentence, say the whole thing back. Replace the
brackets with your explanation:

```text
Here's who is asking when my app reads its data, what that identity
may do, and what happens when it tries to write: [your explanation].
Tell me only where I'm wrong.
```

Then ask:

```text
Check that docs/exercise-10.md and docs/data-access.md hold no
password, access key, or connection string. Then commit and push.
```

This push deploys to staging, because every push does. Staging is then one
commit ahead of production. Only your notes changed, so you don't need to
promote again.

`docs/data-access.md` is also what the Project 02 requirements ask for in
the Data row: the IAM policy, or the database user's permissions.

You're done with this section when Part 2 has all three things and your
push is on GitHub.

## 5. What's next

- By Thursday, December 3, at 1:45 PM, Milestone 2 is due. We meet in class
  that day. It starts with a review of staging and production and of this
  lesson, and then we work through
  [Evals and a schedule](evals-and-schedule.md).
- By Tuesday, December 8, at 1:45 PM, Exercise 10 is due, with both parts.
- By Tuesday, December 8, at 1:45 PM, Milestone 3 is due: your agent answers
  a question from your data on AWS. You built that today. You don't show it
  in class. I check it on your production site, and
  [Evals and a schedule](evals-and-schedule.md#7-whats-next) says what to
  submit.
- Refusal isn't part of this lesson. Your agent already has a refusal rule,
  and its first test is an eval case in
  [Evals and a schedule](evals-and-schedule.md).
- The data center tour is Tuesday, December 8, for the whole session. Meet
  at University Hall, in front of Einstein Bros. Bagels, at 1:45 PM. The
  questions you posted in Brightspace still count.
- The [Project 02 requirements](../projects/project-02.md#dates) have the
  dates.

When your data changes, upload the new file to the same bucket under the
same object name, or replace the rows in the same table. If the object's
name changes, change DATA_KEY in both environment files and restart both
services. You don't push or promote anything, because the code
didn't change.

If you stop partway, write down the last "You're done" line you passed.
When you come back, start a session in your Project 02 repository and ask:

```text
Read docs/data-access.md, docs/instance.md, and
docs/known-question.md. Check what exists on AWS and on my instance
for my data, without changing anything. Where am I, and what's next?
```

Go on from that part of this guide. If you're stuck for more than 20
minutes, post in the course's General Teams channel with what you ran and
what you saw, or send me a DM.
