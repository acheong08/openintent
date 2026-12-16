# Open Intent

Open Intent is a way to open source software written by agents: you publish the
intent behind it. That means the goals, the decisions made to reach them, and
the research behind those decisions. The code is a build output.

## Open source when agents write the code

Open source works because the source is something people read, understand, and
change. Agent-written code is closer to a binary. Nobody reads it, the people
who shipped it often can't explain its choices, and the design and taste that
shaped it live in prompts and in someone's head. Publishing that code shares
very little of what went into it.

In an Open Intent project, the intent is the source. It is plain text in Git:
what the project is trying to do, what was decided and why, which decisions a
human made and which an agent made, and how firmly each one is held. Anyone can
read it, and anyone with an agent can build from it.

Contributing changes too. If you think a decision is wrong, you change the
decision, and review is about whether the decision is right. Agents do the
implementation.

It also changes what a rewrite costs. New models often do better starting from
scratch, which is why [you should never rewrite from
scratch](https://www.joelonsoftware.com/2000/04/06/things-you-should-never-do-part-i/)
is harder advice to follow than it used to be. The danger is the same as it
always was: an old codebase carries defenses nobody wrote down, and [complex
systems are heavily and successfully defended against
failure](https://how.complexsystems.fail/). When the reasons are recorded as
intent, a rewrite starts from them.

## Why existing places don't work

- Code no longer communicates intent. Nobody reads an implementation to find
  out why a feature exists.
- Agent transcripts are long and noisy, and they record what happened, not what
  was decided. They also contain things that shouldn't be published.
- RFCs and ADRs are single documents. There is no standard way to relate a goal,
  a decision, the research behind it, and the decisions that depend on it.
- Reviewing code can confirm an implementation is correct and miss that it
  solves the wrong problem.

## How it works

A project's intent is a set of Markdown files with YAML frontmatter, one node
per file. A node is a goal, a decision, a question, or a research note.

- Every node has an author, human or agent, and that never changes. Humans make
  the decisions that matter; agents make the decisions below them, and those
  are recorded too.
- Goals and decisions have a strength: hard, firm, or tentative. That tells a
  reader what is safe to change.
- A decision sits under the decision it was made from and names the goals it
  serves, so you can follow any decision up to why it exists.
- Research notes hold what was learned. Raw prompts and sessions stay out of the
  repository.
- The files are readable on any Git host without installing anything, and a
  linter checks that contributions are valid.

Open Intent covers intent only. Code review, and tying code back to the intent
it implements, are separate problems.

Open Intent's own intent is in this repository. The goals in [goals/](goals/)
are reviewed; the decisions in [decisions/](decisions/) are agent proposals that
haven't been reviewed yet.

## TODO

- Compile the requirements and design into an actual specification
- Create UI and tools to work with this system (linters etc.)

## Status

Early. I literally just started working on this. Lots of unknown unknowns. Gonna dogfood on my other projects.
