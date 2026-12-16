# Open Intent

Open Intent is a way of developing software where **human intent is the primary
artifact**: what we want, what we decided, and why. Code is a derivative
output.

## The problem

Software is increasingly written by agents. The bottleneck is moving from
writing code to understanding what the code is supposed to do and why.

- Code no longer communicates intent. Nobody reads an implementation to find
  out why a feature exists or why it was built a certain way. With agent-written
  code, the people maintaining it often cannot explain the choices in it.
- Agent transcripts are the wrong place for intent. They are long and noisy,
  and they record what happened, not what was decided.
- Existing design documents do not compose. RFCs and ADRs are single documents
  with no standard way to relate a goal, a decision, the research behind it, and
  the decisions that depend on it.
- Reviewing code no longer verifies intent. A review can check that an
  implementation is correct and miss that it solves the wrong problem.
- Projects become unintentional. When nobody knows why things are the way they
  are, features pile up and changes become risky.

## What Open Intent is

Open Intent is a project's second brain. It records problems, goals, the
decisions made to reach them, the research behind those decisions, and the
decisions that follow. The record can be reviewed and versioned like code.

Anyone reading a project should be able to see what it is trying to do, why a
decision was made, where it came from, and what is safe to change.

## Goals

- Intent and decisions are what a person reviews and approves. Implementation
  is downstream.
- Every decision has an author, human or agent, and links to the intent it
  serves. When useful, it cites the research, conversation, or evidence that
  informed it.
- Humans set goals and constraints. Agents make design and implementation
  decisions below them that satisfy those constraints, and those decisions are
  recorded.
- Intent is organized into areas of concern with explicit imports, so it can be
  shared between projects and combined into a larger whole.
- Goals and human decisions are durable constraints. Design decisions can be
  replaced by another design that serves the same intent. Implementation details
  can be replaced beneath them.
- The method should be explicit and plain text, work with normal Git review, and
  stay light enough to use every day. Evidence and long explanations are
  optional.
- Raw prompts, sessions, and sources are not the project's memory. The record is
  distilled intent and research; raw provenance can be referenced without being
  published or loaded into context.

Open Intent should be how I work day to day, and open enough for others to
adopt.

## Status

The goals are being written first. The design is still open and is being tried
in temporary prototypes.
