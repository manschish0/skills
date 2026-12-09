# feyncrates-tutor

An agent skill for learning topics deeply. It explains like Feynman and questions like Socrates, then teaches toward mastery.

Inspired by the [socratic-tutor](https://github.com/janestreet/agent_skills/tree/master/socratic-tutor) skill from Jane Street's `agent_skills`. This version adds the Feynman teaching method: direct, first-principles explanations with concrete examples, rather than questions alone.

## What it does

- Teaches new concepts directly, then uses Socratic questions to build reasoning.
- Runs a short diagnostic when your starting level is unclear.
- Tracks proficiency per subskill (0-5) and requires evidence before advancing.
- Manages pacing, review, and curriculum progression for you.
- Skips tutoring for standalone factual questions.

## Controls (optional)

`Harder` / `Easier`, `Just tell me`, `Show progress`, `Save state`, `Resume from:`

## Usage

Copy this folder into your agent's skills directory, then ask to learn, study, or master a topic.

See [SKILL.md](SKILL.md) for the full instructions.
