# Open Intent

Open Intent is a way of developing software where **human intent is the primary
artifact**: what we want, what we decided, and why. Code is a derivative
output.

## The problem

Software is increasingly written by agents. The bottleneck is moving from
writing code to understanding what the code is supposed to do and why.

- **Code no longer communicates intent.** Nobody reads an implementation to
  find out why a feature exists or why it was built a certain way. With
  agent-written code, the human understanding behind it erodes faster than
  ever.
- **Agent transcripts are the wrong place for intent.** They are long, noisy,
  and full of ephemeral reasoning. They record what happened, not what was
  decided.
- **Existing design documents do not compose.** RFCs and ADRs are monolithic,
  one-off documents with no standard way to relate a goal, a decision, the
  research behind it, and the decisions that depend on it.
- **Reviewing code no longer verifies intent.** A review can check that an
  implementation is correct while missing that it solves the wrong problem.
- **Projects become unintentional.** When the people maintaining a product no
  longer know why things are the way they are, features accrete and nothing
  can be changed safely.

## What Open Intent is

Open Intent is a project's second brain. It records the problems and goals, the
decisions made to reach them, the research that informed those decisions, and
the decisions that follow from them — in a form that can be reviewed and
versioned like code.

The result should be that anyone can look at a project and see what it is
trying to do, why a decision was made, where it came from, and what is safe to
change.

## Goals

- **Review intent, not code.** The primary thing a person reviews and approves
  is intent and decisions. Implementation is downstream.
- **Preserve where decisions come from.** Every decision has an author (human
  or agent) and links to the intent it serves. When useful, it cites the
  research, conversation, or evidence that informed it.
- **Let humans decide what matters and agents decide below.** Human decisions
  set goals and constraints. Agents make subordinate design and implementation
  decisions that satisfy those constraints, and those decisions are recorded.
- **Make intent composable.** Intent is organized into areas of concern with
  explicit imports, so intent can be shared between projects and combined into
  a larger whole.
- **Show what is safe to change.** Goals and human decisions are durable
  constraints. Design decisions can be replaced by another design that serves
  the same intent. Implementation details can be replaced freely beneath them.
- **Stay simple.** The method should be explicit, plain-text, Git-native, and
  light enough to use every day. Evidence and lengthy justification are
  optional, not a tax on every decision.
- **Keep private things private.** Raw prompts, sessions, and sources are not
  the project's memory. The useful record is distilled intent and research;
  raw provenance can be referenced without being published or loaded into
  context.

Open Intent should be how I actually work day to day, and it should be open
enough for others to adopt.

## Status

Early. The goals are being refined first; the design is being explored through
readable prototypes.
