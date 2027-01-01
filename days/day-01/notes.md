# Day 1: Data Engineering Fundamentals and Git

## 1. Learning Objectives

By the end of this lesson, I should be able to:

- Explain the purpose and responsibilities of a Data Engineer.
- Define a data pipeline.
- Distinguish successful execution from correct output.
- Clarify business requirements before building a pipeline.
- Explain the difference between Git and GitHub.
- Create a repository, stage changes, commit and push.
- Use .gitignore and explain its limitations.

## 2. What Is Data Engineering?

Data engineering is the discipline of designing, building and operating
systems that collect, store, transform and deliver data so that people
and applications can use it reliably.

Its responsibilities include:

1. Collecting data from source systems.
2. Storing data appropriately.
3. Validating and transforming data.
4. Delivering usable datasets.
5. Monitoring pipelines and investigating failures.
6. Maintaining correctness and reliability as systems change.

A Data Engineer does more than write a script that runs once.
They help ensure that the process continues working correctly over time.

### What makes data usable?

Useful data should meet the needs agreed with its consumers. Depending
on the use case, this includes:

- Accuracy: values correctly represent the relevant business events.
- Completeness: required records and fields are present.
- Consistency: definitions and representations agree.
- Freshness: the data is recent enough for its intended use.
- Uniqueness: records are not unexpectedly duplicated.

Moving data into a destination does not automatically make it reliable.

## 3. Retailer Example

An online retailer stores information in several systems:

| Source system    | Information                        |
| ---------------- | ---------------------------------- |
| Shop database    | Orders and products                |
| Payment service  | Payments and refunds               |
| Delivery service | Shipment status and delivery times |

A manager asks:

"What was yesterday's revenue from delivered orders, after refunds?"

A Data Engineer may need to:

1. Clarify the meaning of the requested metric.
2. Read relevant data from each system.
3. Preserve source data where needed for investigation or reprocessing.
4. Validate identifiers, amounts and timestamps.
5. Connect orders with payments, refunds and deliveries.
6. Calculate results using the agreed business rules.
7. Store and deliver the resulting dataset.
8. Monitor whether the data remains correct and current.

The business question guides the engineering work.

## 4. What Is a Data Pipeline?

A data pipeline is a sequence of processing steps that moves data from
sources to destinations, potentially validating, transforming or
enriching it along the way.

### Important components

- Source: where the data originates.
- Ingestion: reading or collecting the source data.
- Processing: applying rules, checks or transformations.
- Destination: where the resulting data is written.
- Consumer: the person or application that uses the data.

Not every pipeline needs a complex transformation. Some primarily move
data while preserving its original structure.

### Example

A retailer pipeline could:

1. Read order and delivery records.
2. Check for missing order identifiers.
3. Standardize timestamps.
4. Match deliveries to orders.
5. Calculate daily delivered-order revenue.
6. Write a dataset used by a reporting dashboard.

### Analogy: a restaurant kitchen

- Ingredients represent source data.
- Storage and preparation represent processing.
- The finished meal represents a usable dataset.
- Quality checks help ensure the output meets expectations.

Receiving ingredients alone does not produce a usable meal.
Similarly, collecting data alone does not answer a business question.

## 5. What Happens Behind the Scenes?

A pipeline is implemented through programs and supporting systems.

A program typically:

1. Reads bytes from a file, database or API.
2. Interprets them as records.
3. Applies processing rules.
4. Writes results to a destination.

Each step can fail.

Examples:

- An API does not respond.
- A required field disappears.
- A timestamp has an unexpected format.
- A database rejects a write.
- The same records are processed twice.

This is why data engineering includes testing, error handling,
logging and monitoring.

## 6. Execution Success Versus Data Correctness

### Execution success

The program finishes without an execution error.

### Data correctness

The output satisfies the agreed business definitions and data rules.

These are different conditions.

### Example

A pipeline loads every order twice and finishes without an error.

If the destination permits duplicate records, the write may succeed.
However, a report might now count each order twice and overstate revenue.

The execution succeeded, but the result is incorrect.

### Important qualification

Whether repeated order identifiers are wrong depends on what each row
represents.

- If one row represents one order, repeated orders may be unexpected.
- If one row represents one product within an order, several rows can
  legitimately share the same order identifier.

Before checking duplicates, establish what one row is supposed to represent.

"Duplicate records" or "data quality issue" is more precise here than
"corrupted data," which can also describe damaged or unreadable files.

## 7. Clarifying Business Requirements

Before implementing a report, clarify ambiguous language.

For a report called "yesterday's sales," ask:

1. Which event determines the date?
   - Order placement?
   - Successful payment?
   - Delivery?

2. Which timezone defines yesterday?

Other useful questions include:

- Should cancelled orders be excluded?
- How should refunds affect the total?
- Does the amount include tax and delivery fees?
- When must the report be available?

### Why timezone matters

An event can occur before midnight in one timezone and after midnight
in another.

The agreed reporting timezone determines which calendar day contains
that event.

A technically correct calculation can still answer the wrong question
if the business definition is unclear.

## 8. Data Engineer Versus Data Analyst

| Role          | Main responsibility                                              |
| ------------- | ---------------------------------------------------------------- |
| Data Engineer | Builds and operates reliable pipelines and datasets.             |
| Data Analyst  | Uses data to answer business questions and communicate insights. |

Data Analysts often create analyses, reports and dashboards.

Both roles collaborate on business definitions and data quality.
An analyst may notice an unexpected result, and an engineer may
investigate whether ingestion or transformation caused it.

### Interview-ready explanation

A Data Engineer builds and maintains reliable data pipelines and
datasets. A Data Analyst uses those datasets to answer business
questions and communicate insights through analysis, reports
and dashboards.

## 9. Git and GitHub

### Git

Git is a version-control system that tracks changes to project files.

It allows developers to save checkpoints, inspect history and
collaborate through branches and merges.

### GitHub

GitHub hosts Git repositories remotely and provides collaboration
features.

Git can be used locally without GitHub.

### Repository

A repository is a project whose files and history Git manages.

Running git init creates a hidden .git directory containing Git's
repository information.

### Local and remote repositories

- Local repository: the repository on my computer.
- Remote repository: a repository accessible elsewhere, such as GitHub.

Creating a local repository does not automatically create or upload
anything to GitHub.

### My repository

Local folder:

D:\Asif - DE\data-engineering-90-days

GitHub repository:

https://github.com/asifalieas/data-engineering-90-days

## 10. The Three Main Git Areas

| Area              | Purpose                               |
| ----------------- | ------------------------------------- |
| Working directory | Files I currently edit.               |
| Staging area      | Changes selected for the next commit. |
| Commit history    | Saved local checkpoints.              |

### Key principle

Editing, staging, committing and pushing are separate actions.

- Editing changes my working files.
- Staging selects content for a commit.
- Committing saves that selected content locally.
- Pushing uploads committed history.

## 11. Commands Practised

### Change directory

```powershell
cd "D:\Asif - DE\data-engineering-90-days"
```

cd changes the current directory.

Quotes keep a path containing spaces together.

### Create a directory

```powershell
mkdir data-engineering-90-days
```

mkdir creates a directory.

This is a shell command, not a Git command.

### Initialize a repository

```powershell
git init -b main
```

- init initializes a Git repository.
- -b main names the initial branch main.
- A branch is a line of development.

This does not upload files.

### Inspect repository status

```powershell
git status
```

Shows information such as:

- Current branch.
- Relationship with the tracked remote branch.
- Staged changes.
- Unstaged changes.
- Untracked files.

An untracked file exists in the working directory but is not yet
tracked in Git's index.

### Stage a file

```powershell
git add README.md
```

Stages the current contents of README.md for the next commit.

If I edit the file afterward, those later edits are not automatically
staged. I must run git add again to include them.

### Review staged changes

```powershell
git diff --staged
```

Shows changes selected for the next commit compared with the last commit.

Before the first commit, it shows the content being introduced.

In the diff output:

- Lines beginning with + are additions.
- Lines beginning with - are removals.

These markers describe the changes; they are not added to the file.

Reviewing staged changes helps catch mistakes and accidentally
included sensitive information.

### Create a commit

```powershell
git commit -m "docs: add learning journey README"
```

- commit saves the staged changes as a local checkpoint.
- -m supplies the commit message.

A commit has an identifier that can be used to reference it.
The first commit is called the root commit.

Committing does not upload anything to GitHub.

### Register the remote repository

```powershell
git remote add origin https://github.com/asifalieas/data-engineering-90-days.git
```

- remote add registers a remote repository address.
- origin is a conventional nickname for that remote.

This stores the address; it does not upload files.

### Inspect remote addresses

```powershell
git remote -v
```

Lists remote names and their fetch and push addresses.

### Push and establish tracking

```powershell
git push -u origin main
```

- push uploads committed history.
- origin identifies the remote.
- main identifies the branch being pushed.
- -u establishes the upstream tracking relationship.

After this setup, future pushes from this branch can usually use:

```powershell
git push
```

Uncommitted edits are not uploaded by git push.

## 12. Understanding "Working Tree Clean"

The message:

"nothing to commit, working tree clean"

means Git sees no pending changes to commit, excluding ignored files.

It does not prove that:

- The code is correct.
- Tests have passed.
- All commits have been pushed.
- No local ignored files exist.

The working directory can be clean while the local branch contains
commits that have not yet been pushed.

## 13. README Files

README.md introduces a repository.

The .md extension means Markdown, a plain-text format supporting
headings, lists, tables, links and code blocks.

A useful project README eventually explains:

- What the project does.
- Why it exists.
- How to install and run it.
- How to test it.
- Its architecture and limitations.

My initial README describes my learning goal, background, approach
and progress.

## 14. What Is .gitignore?

.gitignore contains patterns telling Git which untracked files or
directories to ignore.

It acts when Git identifies files to track or stage.
It is not a filter applied during git push.

Typical exclusions include:

- Local credentials.
- Python virtual environments.
- Generated caches.
- Runtime logs.
- Downloaded or generated datasets.

### Rules added to this repository

```gitignore
# Local credentials and environment configuration
.env
.env.*
!.env.example

# Python environments and generated caches
.venv/
venv/
__pycache__/
*.pyc
.pytest_cache/

# Generated runtime files
logs/
*.log

# Local datasets
data/raw/
data/processed/
```

### Pattern meanings

| Pattern         | Meaning                                                      |
| --------------- | ------------------------------------------------------------ |
| #               | Starts a comment.                                            |
| .env            | Ignores files with this name.                                |
| .env.\*         | Also matches names such as .env.local.                       |
| !.env.example   | Makes an exception for the example configuration file.       |
| Trailing /      | Matches directories.                                         |
| \*.log          | Matches filenames ending in .log.                            |
| data/raw/       | Ignores the raw-data directory at the repository root.       |
| data/processed/ | Ignores the processed-data directory at the repository root. |

An .env.example file should contain placeholders only, never real secrets.

We can keep small, non-sensitive test fixtures in a separate,
deliberately tracked location.

### Why commit .gitignore?

It contains shared project rules.

Committing it allows other developers who clone the repository to
receive the same exclusions.

### Why exclude .env?

.env commonly stores local configuration, potentially including:

- API keys.
- Database passwords.
- Access tokens.

These values should not be published in the repository.

### Limitations

- .gitignore does not stop tracking files already committed.
- It does not remove sensitive information from Git history.
- It is not a security scanner.
- It does not prevent committed secrets from being pushed.

I must still review staged changes.

## 15. Debugging Today's Ignore Issue

### What happened?

git status initially listed both .env and .gitignore as untracked.

### Cause

I had not added the ignore rules to .gitignore.

### Fix

I added the rules and saved the file.

### Verification

Afterward, git status listed .gitignore but no longer listed .env,
which remained in the local folder.

### Diagnostic command introduced

```powershell
git check-ignore -v .env
```

This identifies the ignore rule matching .env.

The -v option displays details, including the rule's file and line number.

## 16. Professional Commit Messages

A useful commit message describes what changed.

Examples used today:

```text
docs: add learning journey README
chore: ignore local secrets and generated files
```

- docs: commonly identifies documentation changes.
- chore: commonly identifies repository maintenance.

These prefixes are conventions, not mandatory Git syntax.

Avoid vague messages such as:

- update
- changes
- done

Prefer messages that help a future reader understand the purpose.

## 17. Daily Git Workflow

1. Edit the relevant files.
2. Save them.
3. Run git status.
4. Stage the intended files.
5. Run git diff --staged.
6. Review for mistakes and sensitive information.
7. Run relevant checks or tests when applicable.
8. Commit with a meaningful message.
9. Push the commit.
10. Check the command output for success or errors.

Example for these notes:

```powershell
git status
git add days/day-01/notes.md
git diff --staged
git commit -m "docs: record day 1 data engineering and Git notes"
git push
```

## 18. Common Mistakes to Avoid

- Assuming a successful program produced correct data.
- Building a report before clarifying its business definition.
- Treating every repeated identifier as an invalid duplicate.
- Confusing Git with GitHub.
- Thinking git add creates a commit.
- Thinking git commit uploads files.
- Expecting git push to upload uncommitted edits.
- Forgetting to save files before staging.
- Assuming .gitignore protects already-committed secrets.
- Committing downloaded datasets or credentials without review.

## 19. Interview Revision Questions

1. What does a Data Engineer do?
2. What is a data pipeline?
3. How can a pipeline run successfully but produce incorrect results?
4. What would you clarify before implementing "yesterday's sales"?
5. How do Data Engineers and Data Analysts collaborate?
6. What is the difference between Git and GitHub?
7. What is the purpose of the staging area?
8. How is committing different from pushing?
9. Why should .gitignore be committed?
10. Can .gitignore protect a secret already committed?

## 20. Independent Challenge — My Answer

Scenario:

I edit notes.md and stage it with git add. Then I add another paragraph
and save the file. I commit without running git add again.

Questions:

1. Which version enters the commit?
2. What happens to the new paragraph?
3. What would I need to do to include that paragraph in a later commit?

My answer:

1. The version after the git add. not te latest one
2. It will not be committed.
3. git add again

## 21. Day 1 Progress

Completed with guidance:

- Explained the purpose of data engineering.
- Identified ambiguous business requirements.
- Distinguished execution success from data correctness.
- Initialized a local Git repository.
- Created a README.
- Staged, reviewed and committed changes.
- Connected the repository to GitHub.
- Pushed commits successfully.
- Added ignore rules and resolved an ignore-file issue.

Still pending:

- Answer the final independent challenge.
- Commit and push the completed Day 1 notes.

Not yet assessed:

- Independent pipeline implementation.
- Independent use of the full Git workflow without guidance.
