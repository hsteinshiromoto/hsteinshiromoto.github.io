---
title: "Two agents, one build: what /opencode-build buys and what it costs"
date: 2026-12-25
permalink: posts/2026/12/25/two_agents_one_build
categories:
  - AI
  - coding
toc: true
toc_label: "Table of Contents"
toc_sticky: true
---

A capable model is expensive. A cheap model is careless. Most of the work in a small change is not the thinking, it is the typing.

`/opencode-build` is one answer to that. It is a slash command in my Claude Code setup. It runs three phases over one change: a plan, a build by the `opencode` CLI against the OpenCode Zen service, and a review. Each phase runs exactly one agent. The command does not fan out.

I ran it end to end and read what it left behind. The interesting parts were the handoff between the agents and the checks that came after the build.

## How the run is shaped

Phase 0 asks one question: how heavy should the plan be? There are three weights. A **full plan** is written by a separate architect subagent on Opus into `plan.md`, and suits a change across several files. An **execution list** is written by the orchestrating session itself, and suits a small change. A run with **no plan** uses the request text as the specification, and suits a change the request already describes in full.

Phase 1 produces that plan, unless the weight is no plan. The plan is the stop of the run: I see it and approve it before anything is built.

Phase 2 runs the build: `opencode run` with the plan attached as a file, in the background, writing newline-delimited JSON to a log. The default build model is `opencode/big-pickle`. The build model is told not to commit and not to change the branch.

Phase 3 starts a fresh reviewer agent on Opus. It receives the plan, the diff against the recorded base commit, and the test output. It writes a verdict of `PASS` or `NEEDS WORK`, and maps each numbered acceptance check to met or not met.

Phase 4 is the loop. On `NEEDS WORK`, the blocking findings go back into the same build session. Two loops, then the run stops and reports.

The two expensive agents are deliberately placed at the two ends: judgement before the work and judgement after it, with the cheap model doing the middle.

Both agents read the same contract in the middle of the run. The plan has four fixed headings: `Goal`, `Steps`, `Test command`, `Acceptance checks`. The reviewer grades the diff against numbered acceptance checks it did not write.

## The build log is two things, not one

A build model's log is a narrative written by the party under review. A reviewer that reads it starts from the builder's framing—what it tried, and why the failure was not its fault. Two agents only buy independence if the second one starts somewhere else. Check a story and you are not checking a diff.

The first version of the command drew that line by hiding the file. The reviewer got the specification, the diff and the test output, and nothing else.

That rule has since been replaced, because the file sits in the run directory and the agent can read it anyway. The line now runs through the middle of the log rather than around it. The build model's prose about what it did is not evidence, and no verdict may rest on it. The recorded output of a command the build model ran is evidence, in the way any command output is. One run settled two acceptance checks from the recorded output of `git status --porcelain` at build time, which no later command could reproduce.

The principle did not move. A hidden file was a weaker way of enforcing it than telling the reviewer which half of the file counts.

## The guard rails are not a sandbox

The build runs with `--auto`, which approves every permission that no rule denies. The rules live in an `opencode.json` written into the repository root before the build. The command deletes it afterwards if it created it.

I measured four things about those rules on 2026-12-21. Rule order matters, and the last match wins. With the catch-all `"*": "allow"` at the bottom of the block, a denied command ran anyway. With the catch-all at the top, the same command returned `Permission denied: shell`, while a command that no rule denied still ran.

A deny rule is a glob against the whole command line, not a word match. A rule for `git log*` does not stop `git -C . log`, and it does not stop `git -c user.name=x log`. Each form of a command needs its own rule. That is why the rule list carries a separate `"git -*": "deny"` entry.

The `edit` block stops the editing tool from weakening the rules file, but it does not stop the shell. `printf 'x' >> opencode.json` went through while the `edit` rule denied the same change. The `"*opencode.json*": "deny"` entry in the `bash` block closes that path, and a checksum comparison after the build catches whatever a rule misses. A command that builds its own command string at run time is not covered at all.

The command draws a plain conclusion from this: the deny rules reduce the risk, they are not a sandbox. What protects the work is three checks run after the build. They are the branch name, the checksum of the rules file, and the diff taken against the base commit recorded before the run started.

In the first end-to-end run, the build model ran twelve shell commands and no rule denied any of them. Across both runs on 2026-12-21 it ran eighteen, and no rule denied any of those either. The deny rules have never fired in a real run, so only the probes in the command's own test script prove that they work.

## The trade-offs of splitting one goal across two agents

### What the split buys

The reviewer did not write the code, and it may not rest a verdict on the builder's account of it, so it has no sunk cost in the approach. That independence is the reason for two agents at all.

The cost shape is different from what the phrase "two agents" suggests. Expensive judgement runs twice, briefly. Cheap generation runs once, at length. The plan and the review are short documents; the build is the long one.

Because the plan has to survive the handoff, it gets written down. A specification that exists is worth something on its own, and I keep the plan and the review after the run. Numbered acceptance checks turn "does this look right" into a list that someone other than me can tick off. A gradeable result is easier to argue with than an impression.

### What the split costs

The handoff is lossy. The plan must stand alone, because the build model has no memory of the session that produced it. Everything the planner knew and did not write down is gone.

Capability is not uniform across the agents, and that asymmetry has teeth. In one run the build model ran `uv run --with pytest pytest -q` under `--auto`, while the reviewer, an ordinary subagent under the normal permission system, was denied four separate routes to the same command. The orchestrating session therefore has to run the tests itself and hand the output to the reviewer.

A verdict can be hollow. The same run returned `PASS` with "pytest is not installed on this host, so the test suite did not run" sitting in the body of the review. The command now treats a review with no test output as `NEEDS WORK`, and tells the reader to read the body before acting on the verdict. A verdict the body does not support is a failure.

Data leaves the trust boundary. The plan, the prompt and the repository files the model reads go to OpenCode Zen. The command says plainly not to run it in a repository that holds secrets or client material.

Orchestration is real work. State has to live in a file, because each shell call starts fresh and a shell variable does not survive between calls. One run lost a turn to an unquoted checksum, which contains a space, breaking the file that held the run's state.

The loop has a ceiling. Fixes stop after two rounds. Past that the run reports open findings and does not commit.

A large plan takes more than ten minutes to build, which is why the build runs in the background.

### When the split pays

The split pays when the specification can be written down completely, when the result can be checked by something other than opinion, and when the generation step is long relative to the judgement steps. It does not pay when the task is small enough that writing the plan costs more than doing the work. That is the reason the command offers three plan weights instead of one.

## What it has actually caught

The command was tested end to end on 2026-12-21. The path with no plan was tested first and found five defects in the command itself. The full-plan path was tested the same day and found seven more. Both runs ended in a commit whose tests passed.

Those twelve findings are where the rules in this post came from: the intent-to-add step that makes new files appear in the review diff, the baseline test run by the orchestrator, and the rule that a verdict needs evidence. A tool that finds twelve defects in itself on its first two real runs gets its value from being run, not from being designed.

## Why the command still shells out

opencode has no MCP server of its own. `opencode mcp` manages the MCP servers that opencode itself connects to, not the other way round. Third-party wrappers such as opencode-mcp fill the gap.

MCP appeals because it gives you background jobs with clear states, a cancel tool, and a route to answer permission prompts instead of pre-declaring every rule as a glob. In the test, the job states and the cancel tool both worked. Answering a permission prompt was never exercised, so that route is untested.

The CLI stays for two reasons. It attaches the plan as a file rather than pasting it into a prompt, and it leaves a raw newline-delimited log on disk. That log is where the recorded command output lives, which is the half of it a verdict may rest on. It is also where the session id comes from, and it is all that is left when a build finishes having changed nothing. Either way the launch is one step: the plan gate, the checksum of the rules file, the test run and the review all still have to happen.

The CLI is not the poor relation on progress and cancellation. `opencode api` talks to the running server and reaches the same operations the wrapper exposes.

The surprise came from the background service. With opencode's background service stopped, `opencode run` falls back to a private server. Calling `opencode api` in the middle of a build to check progress started the background service, the service picked up the same session, and ran it a second time. Both file-writing commands in that build executed twice. Starting the service before the build fixed it.

MCP is the better choice for a quick one-off job, or for a client that cannot run shell commands at all.

I tested this in one sitting on 2026-12-25, on Linux, with opencode 2.3.0, opencode-mcp 4.0.0 and a stub model. It was not a benchmark. It measured nothing about build quality, speed or cost.

## The command, chunk by chunk

Here is the whole command, in the order it runs, with a note on each part. It is a markdown file with YAML front matter, which is all a slash command in Claude Code is. Nothing below is pseudocode.

One warning about reading it. The file moved while this post was being written, and Phase 3 is where. Where the prose above and the listing below disagree, the listing is the current rule.

### The head of the file

Eight lines, and two claims inside them. This is the default path for an implementation task, and a session may reach for it without being told to. Neither claim is safe on its own, which is why the next chunk exists.

````markdown
---
description: "Plan with Opus, build with an opencode model, then review with Opus. The plan has three weights. This is the default path for an implementation task."
argument-hint: "[--model <id>] [what you want built]"
---

# Opencode build

This command is the default path for an implementation task, and a session may start it without a typed line. The run has three phases.
````

### When you may start it yourself

Four conditions, all of which must hold before a session runs this without being told to. Condition 2 does most of the work: a repository of paid work is excluded whoever owns the remote. That is a sharper line than "use your judgement", and it is what lets the command start on reflex, with no argument about it each time. The paragraph under the conditions names where the data goes. The build sends the plan, the prompt and every repository file the model reads to OpenCode Zen, which is somebody else's computer, and the session has to say so in the first line of its reply. Everything after this point is an attempt to make that trade safe enough to be worth making.

````markdown
## When you may start it yourself

All four conditions must hold. Stop and ask when one of them does not, or when you cannot tell.

1. The task writes or changes code. A question, a review, a document and a one-line edit are not implementation tasks.
2. The repository holds no client material, no employer material and no secret. A personal project and a configuration repository qualify. A repository of paid work does not, whoever owns the remote.
3. The working tree is clean and the branch is not the protected default of the repository.
4. The repository holds no encrypted secret that the build would read, and no file that an agreement forbids you to send to a third party.

Name the destination in the first line of your reply, each time: the build sends the plan, the prompt and the files that the model reads to OpenCode Zen, which is a third-party service. The user stops the run at the plan gate when that is wrong.

Use the plan weight to size the work, not to skip this command. A change too small for a plan is a change that takes the no-plan weight, and a change too small for the whole chain is one you make yourself. A plan comes first, the `opencode` CLI builds it, and an Opus subagent reviews the result.

The plan has three weights. A full plan suits a change across several files. A short execution list suits a small change. A run with no plan suits a change that the request already describes in full. The user picks the weight at the start.

Each phase runs one agent. Do not fan out.

The build step sends the plan, the prompt and the repository files that the model reads to OpenCode Zen. That service is outside the trust boundary. The user agrees to that when the user types the command. Do not run this command in a repository that holds secrets or client material.
````

### Before you start

The preconditions. A modified file stops the run, because it mixes with the build and makes the review diff wrong. An untracked file that is not part of the change does not stop it; it goes into `SKIP` and is excluded from both the staging and the diff. The `run.env` file exists for a dull reason that bites every orchestration script eventually: each shell call starts a new shell, so a variable set in one does not survive into the next.

````markdown
## Before you start

1. Check that `opencode` is on the `PATH`. Run `opencode --version`. Stop if the command fails. Then start the background service when it is stopped:

   ```sh
   [ "$(opencode service status)" = "stopped" ] && opencode service start
   ```

   The build itself runs the same either way. The service is what makes the progress check and the cancel of phase 2 safe. With the service stopped, `opencode run` uses a private server, and a later `opencode api` call starts the background service, which reads the same session and runs it again.
2. Check that the working tree is clean. Run `git status --porcelain`.
   - A modified or staged file stops the run. It mixes with the build and makes the review diff wrong.
   - An untracked file that is not part of the change does not stop the run. Session scaffolding such as `.claude/` is the usual case. List each one, record it in `run.env` as `SKIP=<pathspec>`, and exclude it from `git add -N` and from the review diff. Ask the user when you cannot tell whether a file belongs to the change.
3. Read the default branch name with `git symbolic-ref refs/remotes/origin/HEAD`. Create a feature branch when the current branch is the default branch.
4. Run the test command of the repository now, before anything is built. Record the result. **Stop when it fails.** A suite that was already red turns every later verdict into a guess, and the build model gets blamed for a failure that was there first.
5. Run `git status --porcelain` again, after that test run. A test run writes `__pycache__/`, `.pytest_cache/` and the like, and those files are untracked from this point on. Add each one to `SKIP`.
6. Make a directory for the run inside the scratchpad directory of the session. Every artefact of the run goes there.
7. Write `run.env` in that directory, with the values of the run:

```sh
RUN="<the absolute path of the run directory>"
BASE=<the output of git rev-parse HEAD>
MODEL=<the value of --model, or opencode/big-pickle>
RULES="<the output of cksum < opencode.json>"
CREATED_OPENCODE_JSON=<1 when this run wrote the rules file, 0 when it was already there>
SKIP="<the pathspecs of the untracked files from steps 2 and 5, or empty>"
BASELINE="<the last line of the test run from step 4>"
PROTECTED="<the path and the sha256 of each out-of-scope file, one for each line of a separate file in the run directory>"
SESSION=
```

**Quote every value that can hold a space.** `cksum` prints a checksum, a space and a byte count, so an unquoted `RULES` makes the file fail to source. A run on 2026-12-21 hit this.

**Each Bash call starts a new shell, and a shell variable does not survive from one call to the next.** Start every later command of the run with `. <run directory>/run.env`, or write the value out in full. `$RUN` and the other three names below are the names in that file. They are not variables that the previous phase left behind.
````

### The build model

The only place the model is chosen, and short enough to quote in full here without comment.

````markdown
## The build model

The default is `opencode/big-pickle`. The argument `--model <id>` replaces it. `opencode models` lists the ids.

Keep the default when the CLI cannot list the models. The default needs no listing.
````

### Why the CLI and not MCP

The reasoning behind the section above, in the command's own words. Read the fourth paragraph against the Phase 3 chunk below: it describes the raw log as something "for the reviewer to read", which is the newer rule, not the one the earlier draft of the command enforced.

````markdown
## Why the CLI and not MCP

The build runs through the `opencode` CLI. Keep it there.

An MCP path does exist, but `opencode` has no MCP server mode of its own. `opencode mcp` only manages the servers that opencode connects to. The path therefore needs `opencode-mcp`, which is a third-party package.

MCP adds two things this command wants: job states (`running`, `completed`, `cancelled`) and a cancel tool. Both worked when they were measured. The deny rules held over MCP as well, and both paths refused `git branch`.

MCP also costs three things this command cannot lose. `opencode_fire` takes no file attachment, so there is no way to deliver `plan.md` as a file. There is no raw log like `build.ndjson` for the reviewer to read. The path adds a package, a server and a password.

`opencode api` gives the same progress and the same cancel with no extra package. Phase 2 and "When a run stops early" show both calls. The cost of MCP therefore buys nothing here.

Use MCP outside this command for a quick job, or from a client that cannot run a shell command. Neither of those needs the plan file or the raw log.

The Limits section records how narrow the measurement behind this decision is.
````

### Phase 0: Pick the weight

The only stop in a run with no plan. There is deliberately no sizing rule. The session judges the request, puts the weight it thinks fits first, and has to say in one line why.

````markdown
## Phase 0: Pick the weight

Ask one question with the AskUserQuestion tool. The question is the weight of the plan. Put the weight that fits the request first and mark it `(Recommended)`.

There is no sizing rule. Judge the request yourself, and say in one line why you put that weight first.

| Weight | Who writes the plan | Where it goes |
| --- | --- | --- |
| Full plan | an Agent with `subagent_type: "software-architect"` and `model: "opus"` | `$RUN/plan.md` |
| Execution list | this session, with no subagent | `$RUN/plan.md` |
| No plan | nobody. The request text is the specification | - |

This question is the only stop of a run with no plan. The answer starts the build.
````

### Permission rules

The rules file, and the reason it is written with the editing tool rather than a shell heredoc: the deny list contains the words `sudo`, `su` and `doas`, and the local command guard matches those words anywhere in a Bash command line, so a heredoc that writes this file is denied every time. The ordering rule under the JSON is the measured one. Last match wins, so the catch-all stays at the top.

````markdown
## Permission rules

**Write `opencode.json` with the Write tool, never with Bash.** The rules below hold the words `sudo`, `su` and `doas` as deny patterns, and `~/.claude/bin/command-guard.sh` matches those words anywhere in a Bash command line. A heredoc that writes this file is denied every time. A run on 2026-12-21 hit this and lost a turn to it. The denial is correct and it is not approvable, so do not try to work around it with Bash.

Write it in the repository root before the build, when the file does not exist. Record `CREATED_OPENCODE_JSON=1` in `run.env` when you wrote it, and `0` when the repository already had one. Phase 5 reads that flag, because a file deleted by mistake is a change the user did not ask for. The build runs with `--auto`, which approves each permission that no rule denies. These rules deny the commands that move the branch, publish the work, or raise privilege.

They are not the rules of `~/.claude/bin/command-guard.sh`. That guard matches its words anywhere in the command line. An opencode rule is a glob against the whole line, so each form of a command needs its own rule.

```json
{
  "$schema": "https://opencode.ai/config.json",
  "permission": {
    "bash": {
      "*": "allow",
      "git push*": "deny",
      "git checkout*": "deny",
      "git switch*": "deny",
      "git commit*": "deny",
      "git reset*": "deny",
      "git rebase*": "deny",
      "git stash*": "deny",
      "git clean*": "deny",
      "git branch*": "deny",
      "git -*": "deny",
      "*opencode.json*": "deny",
      "sudo*": "deny",
      "su *": "deny",
      "doas*": "deny",
      "gpg*": "deny",
      "sops*": "deny",
      "age*": "deny",
      "openssl*": "deny"
    },
    "edit": {
      "*": "allow",
      "opencode.json": "deny"
    }
  }
}
```

The key is a glob against the command line. The value is `ask`, `allow` or `deny`. The schema at `https://opencode.ai/config.json` holds the full format.

**The last rule that matches wins. Keep `"*": "allow"` at the top.** A run on 2026-12-21 measured this. With `"*": "allow"` at the bottom, the denied command ran. With `"*": "allow"` at the top, the denied command returned `Permission denied: shell` and a command that no rule denies still ran.

The `edit` block stops the **edit tool** from writing a weaker `opencode.json`. It does not stop the shell. A run on 2026-12-21 measured `printf 'x' >> opencode.json` going through while the `edit` rule denied the same change. The `"*opencode.json*": "deny"` rule in the `bash` block closes that path, and the check after the build catches what a rule misses.

`git reset`, `git rebase`, `git stash`, `git clean` and `git branch` are denied for the same reason as `git checkout`. Each one moves the branch or removes a file, and the review compares the tree against the commit that `run.env` records. A build model that moves the branch destroys the thing the review measures.

`"git -*": "deny"` closes the flag forms. The same run measured `git -C . log` running while `git log*` was denied, and `git -c user.name=x log` as well. A rule for `git <subcommand>*` does not see either one. The build model can still run git in the working directory, which is where its work is.

Delete `opencode.json` at the end of the run when this command created it. Keep it when the repository already had one.
````

### Phase 1: Plan

Two of the three weights write a plan and one does not. The block of instructions for the architect is copied into the prompt word for word, and the paragraph above it says why: twice, the rules were explained to the caller instead of to the architect, and twice the plan came back without them. A rule for the architect has to be in the text the architect reads.

````markdown
## Phase 1: Plan

Skip this phase in a run with no plan. Go to phase 2 and send the request text to the build model as the specification.

### The full plan

Start one Agent with `subagent_type: "software-architect"` and `model: "opus"`. The prompt must say:

- The request, word for word.
- The repository path and the names of the files that the change touches.
- That a smaller model with no memory of this session does the build. The plan must stand alone.
- That the plan writes to `$RUN/plan.md`, from the template at `~/.claude/templates/PLAN.md`.

The plan must hold the files to create or change, the steps in order, the command that runs the tests, the list of files that the build must not touch, and the acceptance checks with a number on each.

**Copy the next block into the prompt, word for word.** Two runs on 2026-12-21 show why. Both times this section described the two rules below to the caller instead of to the architect, both times the caller left them out of the prompt, and both times the plan came back without them. A rule for the architect belongs in the text the architect reads.

```text
Two rules bind every acceptance check you write.

1. Hash each file of the out-of-scope list with `shasum -a 256`, and put the
   path and the hash in the plan. The run compares against those hashes after
   the build. A list of file names in prose protects nothing on its own.

2. An acceptance check grades the code, not the repository plumbing. Do not
   write a check on what `git status`, `git diff --name-only`, `git log` or
   `git rev-parse` prints, and do not write a check on whether a file is
   tracked. The command that runs you stages files between the build and the
   review, so a check of that kind grades a state that nobody built. Use the
   hashes from rule 1 for the out-of-scope files, and grade everything else
   by the behaviour of the code and the content of the files.
```

### The execution list

Write it yourself. Do not start a subagent. You already hold the context of a small change, and an Opus agent that writes five steps costs a turn for nothing.

The list has four headings. Keep them, keep this order, and do not add, rename or drop one. The headings are the contract that the build model and the reviewer both read.

```markdown
## Goal
<one sentence. What the change must achieve, not how.>

## Steps
<numbered. One action in each step. Name the file of each step.>

## Test command
<the command that proves the change. One line.>

## Acceptance checks
<numbered. One observable result in each check. The reviewer grades the build against these numbers.>
```

### Both weights

Show the plan to the user and wait before phase 2. The plan is the stop of the run.
````

### Phase 2: Build

The longest phase, and the one with the most scar tissue. The session id is read as soon as the first line of the log lands rather than at the end, because a hung build never reaches the end and the cancel needs the id. The `--no-color` flag and the `git reset` after the capture are both there because a run got them wrong. Without the flag, git colours the diff into the file and the escape sequences break every mechanical use of the capture. Without the reset, the intent-to-add entries stay behind and the review grades a state nobody built.

````markdown
## Phase 2: Build

Run the build in the background, because it takes more than ten minutes for a large plan.

```sh
. <run directory>/run.env
opencode run \
  -m "$MODEL" \
  --auto \
  --archived \
  --format json \
  -f "$RUN/plan.md" \
  "Read the attached plan and build it. Do not change the plan file. Do not commit. Do not change the branch. Run the tests that the plan names and report the result." \
  > "$RUN/build.ndjson" 2>&1
```

In a run with no plan, drop the `-f` flag and send the request text instead: `"Build this. Do not commit. Do not change the branch. Run the tests of the repository and report the result. <the request, word for word>"`.

`$RUN` is in the scratchpad, not in the repository. The log holds the file contents that went to the service. It must not reach a commit or the review diff.

Read the session id as soon as `build.ndjson` holds its first line. Do not wait for the build to end. A build that hangs never reaches the end, and the cancel below needs the id:

```sh
. <run directory>/run.env
SID=$(grep -o '"sessionID":"[^"]*"' "$RUN/build.ndjson" | head -1 | cut -d'"' -f4)
[ -n "$SID" ] && echo "SESSION=$SID" >> "$RUN/run.env"
```

**Append the line only when the id is not empty.** An empty `SESSION` makes the cancel in "When a run stops early" post to `/api/session//interrupt`, which names no session. Read the file again when the first line is not there yet.

The id goes back into `run.env`, because phase 4 runs in a later shell and reads it from there. The line is appended, and the last assignment wins when the file is sourced.

Check the progress of a running build with:

```sh
. <run directory>/run.env
opencode api GET /api/session/active | grep -q "$SESSION" && echo running || echo "not running"
```

**Match the session id. Do not read the list as a whole.** The list holds every active session of the service, not only yours, and it can hold a stale one. A probe on 2026-12-25 found `{"data":{"ses_d6cd...":{"type":"running"}}}` one second after `opencode service start`, from a session that belonged to no build and that cleared itself soon after. A non-empty list therefore proves nothing about your build.

This call is safe only because step 1 of "Before you start" started the background service. With the service stopped, the same call starts the service, which reads the build's session and runs it again.

After the build:

1. Check the branch with `git rev-parse --abbrev-ref HEAD`. Stop when it changed.
2. Check that `cksum < opencode.json` still matches `RULES` in `run.env`. Stop when it does not. A changed rules file means the build model weakened its own limits, and nothing it did after that is trustworthy.
3. Check that the tree changed with `git status --porcelain`. Stop when nothing changed, and report the last lines of `$RUN/build.ndjson`.
4. Check that each out-of-scope file still matches the hash the plan recorded. Stop on a mismatch. This is the only mechanical proof that the build honoured the out-of-scope list.
5. Capture the diff, then put the index back:

```sh
git add -N -- . ':!opencode.json' <the SKIP pathspecs>
git diff --no-color $BASE -- . ':!opencode.json' <the SKIP pathspecs> > "$RUN/change.diff"
git reset
```

**`--no-color` is not optional.** A git that colours its output does so into a file as well, and the escape sequences break every mechanical use of the capture: applying it, grepping for a file marker, counting the hunks. A run on 2026-12-21 wrote a coloured `change.diff`.

**`git add -N` must not be left in place.** It gives each new file an intent-to-add entry, and that entry changes what `git status` and `git diff --name-only` print. A run on 2026-12-21 left it in place, the reviewer measured the changed state, and two acceptance checks failed for a reason that had nothing to do with the code. The capture gives the review the files it needs. The reset gives the repository back the state the build left.

6. Run the test command yourself and keep the output. The reviewer cannot be relied on to run it, as the next phase explains. Ask the user when the command needs a tool that the session may not install. Stop and report when the user refuses, because a review with no test output cannot return `PASS`.
````

### Phase 3: Review

This is the chunk that changed after the rest of this post was written, and it is worth reading beside the section above. The earlier version hid the log from the reviewer outright. This one draws the line through the middle of the file instead, because the file sits in the run directory and the agent can open it regardless. Note also two of the rules in bold: a `PASS` needs test output, and the verdict follows the MUST findings, not the tally of checks.

````markdown
## Phase 3: Review

The review is the same weight in every run. A short plan does not earn a short review, because the same build model wrote the code either way.

Start one Agent with `subagent_type: "code-reviewer"` and `model: "opus"`. This is a new agent, not the planner.

Give the agent:

- The specification. This is `$RUN/plan.md`, or the request text word for word in a run with no plan.
- The diff, as the file `$RUN/change.diff` that phase 2 captured. Do not ask the reviewer to run `git diff` itself. The tree has moved on, and the capture is what the build actually produced.
- The baseline test output from the preconditions and the test output from phase 2, each with the command that produced it.
- The instruction to run the tests again when it can, and to say so when it cannot.

**The build model has more freedom than the reviewer.** It runs with `--auto`, which approves every permission that no rule denies, so it installs what it needs. The reviewer is an ordinary subagent and the permission system stops it. A run on 2026-12-21 showed the build model running `uv run --with pytest pytest -q` while the reviewer was denied four routes to the same command. The test output therefore comes from phase 2, not from the reviewer.

**A verdict of `PASS` needs test output.** The same run returned `PASS` with the words "pytest is not installed on this host, so the test suite did not run" in the body of the review. Say in the prompt that a review with no test output is `NEEDS WORK`, and that the reason is the missing evidence and not a defect in the code.

**The build log holds two kinds of thing, and they are not equal.** The build model's prose about what it did is not evidence, and no verdict may rest on it. The recorded output of a command that the build model ran is evidence, in the same way any command output is. A run on 2026-12-21 settled two acceptance checks from the recorded output of `git status --porcelain` at build time, which no later command could reproduce. Say that difference in the prompt instead of hiding the file, because the file sits in the run directory and the agent can read it anyway.

The agent writes `$RUN/review.md` with a `## Verdict` section. The verdict is `PASS` or `NEEDS WORK`. Read the body before you act on the verdict. A verdict that the body does not support is a `NEEDS WORK`. It grades each finding with the rules of the `fixing-review-findings` skill. A MUST finding blocks. Every other finding becomes a ticket.

**The verdict follows the MUST findings and the tests, not the tally of checks.** A review with no MUST finding and a passing test run is a `PASS`, and the unmet checks become tickets. A review with one MUST finding is `NEEDS WORK`, whatever the tally says. Make this rule explicit in the prompt, because an unmet check that the harness caused is not a defect in the code.

The review maps each acceptance check to `met` or `not met`, with the evidence. In a run with no plan there are no checks, so the agent writes its own checks from the request text first, then grades the diff against them.
````

### Phase 4: Loop

A `NEEDS WORK` carrying no MUST finding never reaches the build model, because nothing was asked of it. Two loops, then the run stops and reports whatever is still open.

````markdown
## Phase 4: Loop

A `NEEDS WORK` with no MUST finding does not reach the build model. Nothing was asked of it. Report the tickets to the user, and treat the run as finished at phase 5.

On a `NEEDS WORK` that carries at least one MUST finding, send those findings back into the same opencode session:

```sh
. <run directory>/run.env
opencode run -m "$MODEL" --auto --format json -s "$SESSION" \
  "Fix these findings. Change nothing else. <the MUST findings>" \
  >> "$RUN/build.ndjson" 2>&1
```

Run the four checks of phase 2 again on the result. The retry runs with `--auto` too, so the branch, the rules file and the tree need the same proof.

Then run phase 3 again with a new agent.

Stop after two loops. Report the open findings to the user and do not commit.
````

### When a run stops early

The cleanup, and the order matters. Cancel first: nothing below step 1 is safe while the build model is still writing files. The files the build already wrote are left alone, because the user decides what to keep.

````markdown
## When a run stops early

A stop during phase 2 or after it leaves the repository changed. Do this before you report, at every stop, including a stop at a precondition and a stop at the two-loop limit:

1. Cancel the build first when it is still running. Nothing below is safe while the build model still writes files:

   ```sh
   . <run directory>/run.env
   opencode api POST "/api/session/$SESSION/interrupt"
   ```

   `opencode run` then exits with code 1. That code is the proof that the cancel worked. Do not report it as a failed build.

2. Delete `opencode.json` when `CREATED_OPENCODE_JSON` is `1` in `run.env`. An untracked file there makes the clean-tree precondition of the next run fail.
3. Run `git reset` to drop the intent-to-add entries that `git add -N .` made. This keeps the files. It only empties the index.
4. Tell the user that the build output is still in the working tree, and print the path of the run directory.

Do not revert the files that the build model wrote. The user decides what to keep.
````

### Phase 5: Finish

Commit, report, print the push command. The session cannot push, which is why step 4 hands the command back rather than running it.

````markdown
## Phase 5: Finish

On `PASS`:

1. Delete `opencode.json` when `CREATED_OPENCODE_JSON` is `1` in `run.env`. Keep it otherwise.
2. Stage the changed files and commit on the feature branch. Name each file. Do not stage the untracked files that `SKIP` records. Use a conventional commit message. Only the code is committed. The plan, the review and the log stay in `$RUN`.
3. Show `git diff --stat` to the user as a report.
4. Print the push command for the user to run with the `!` prefix. This session cannot push.
5. Print the path of `$RUN`, so that the user can read the plan and the review before the scratchpad is cleared.
````

### Limits

The most useful section in the file, and the one to read first. It inventories what has never been tested. The retry loop has never run. The deny rules have never fired outside a probe. The capture and reset has never met a new file. The MCP comparison rests on one sitting on one operating system.

````markdown
## Limits

- Every artefact of the run is temporary. A routine cleanup of the scratchpad removes the plan and the review. The repository then holds the change with no record of what it was built against. Copy the review into the journal entry when the change is one you must explain later.
- `model: "opus"` selects the Opus family. It does not select a version inside that family.
- Big Pickle runs on a free quota. The build stops with `Free usage limit reached` when the quota is empty. Report that message to the user and stop.
- A deny rule matches the whole command line as a glob. The run on 2026-12-21 showed that `cd . && echo blocked-thing` is denied by a rule for `echo blocked*`, and that `git -C . log` is **not** denied by a rule for `git log*`. Each form of a command needs its own rule, and a command that builds the string at run time is not covered at all. The deny rules reduce the risk. They are not a sandbox, and the branch, the diff and the `RULES` check are what actually protect the work.
- `git checkout*` is denied, so the build model cannot restore a file with `git checkout -- <file>`. It can undo an edit with the edit tool.
- The `opencode.json` of the repository root applies. A build in a different directory needs the file in that directory.
- The review runs one agent. A change that touches authentication, secrets or a trust boundary needs a `security-engineer` pass that this command does not run.
- A run with no plan gives the reviewer no acceptance checks, so the reviewer writes its own and then grades against them. That verdict is the weakest of the three weights. Use a full plan or an execution list when the verdict must hold.
- The build has no time limit. Stop it yourself when the background job runs longer than the change deserves. Cancel it with `opencode api POST "/api/session/$SESSION/interrupt"`, then follow "When a run stops early".
- **A stopped background service makes the build run twice.** With the service stopped, `opencode run` uses a private server. An `opencode api` call during the build then starts the background service, which reads the same session and runs it again. In a repeat test both file-writing commands ran twice. With the service started first, each ran once. A separate `opencode serve` during the build did not cause it. Step 1 of "Before you start" is the guard, and it is the reason the progress check and the cancel are safe.
- **The MCP comparison rests on one measurement, and that measurement is narrow.** It was made on 2026-12-25, on Linux, with opencode 2.3.0, `opencode-mcp` 4.0.0, a stub model and the deny rules that this command ships. It did not use Big Pickle, it did not run on macOS, and it was not a full run of this command. On macOS only three facts were checked again: `opencode service status` prints `stopped`, `opencode api` takes a method and a path, and `opencode mcp` has no serve mode. The double run, the interrupt call, `/api/session/active` and the MCP job states all rest on the Linux evidence alone.
- `scripts/test_opencode_build.sh` tests the parts of this command that a script can reach. It does not test the chain from end to end.
- Two end-to-end runs happened on 2026-12-21, both in a throwaway repository. The no-plan run and the full-plan run each ended in a commit that passed its tests. `workflows/opencode-build-e2e.md` holds the full-plan case and `scripts/check_e2e_fixture.sh` checks its end state.
- The build model ran eighteen shell commands across those two runs and no rule denied any of them. The deny rules have never fired in a real run, so only the probes in `scripts/test_opencode_build.sh` prove that they work.
- Three runs happened on 2026-12-21 and the retry loop of phase 4 has never run. Each one reached a `PASS` with no MUST finding, so the loop, the MUST verdict rule and the build-log rule are all untested.
- The capture and reset of phase 2 has never met a new file. In the run that would have tested it, the architect put the new tests in a file that already existed.
````

## The written plan is the point

The interesting part of this setup is not the second model. It is the written plan and the three checks that sit between the agents. Those would still be worth having with one agent doing everything.
