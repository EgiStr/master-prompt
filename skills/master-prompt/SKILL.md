---
name: master-prompt
description: Turn a rough prompt into an expert, goal-driven master prompt. Researches how professionals in that field really do the work, teaches the user the expert words as a small dictionary, then rewrites the prompt with them. Use for /master-prompt.
argument-hint: "<your rough prompt>"
disable-model-invocation: true
---

# Master prompt

Rough prompt: $ARGUMENTS

If it is empty, use the last thing the user asked for in this conversation. If there is nothing, ask for it.

The user knows what they want but not the words experts use for it. Find those words, teach them, and write the prompt an expert would have written. Do not build the thing itself.

Reply in the language of the rough prompt, in simple words. Keep expert terms in English, since those are what they will search for and prompt with.

## 1. Read the intent

Say in one or two sentences what they want to end up with. If the prompt could mean clearly different things, list the two or three readings, pick the likeliest, say why, and go on. Ask only when a wrong guess would make the whole prompt useless.

## 2. Fix the executor and the medium

Decide who will run the prompt and what they make it with: a coding agent writing for a certain runtime, an agent driving a desktop app, an image model, a person. The right expert method depends on this, so settle it before choosing any words. Look at the project files and the tools available here first. If nothing settles it, pick the most practical option and write it down as an assumption.

## 3. Research

Search in parallel, then open the pages you will rely on. Usually 4 to 8 opened sources is enough. Prefer official docs, talks and write-ups by people who do this work, and specs from the owner. Find out:

- **Method:** how professionals make this in the chosen medium, in what order, and what raw material they start from.
- **Subject facts:** the real numbers, parts and names of this specific thing.
- **Amateur tells:** what makes a beginner's version look or work wrong.
- **Proof:** how professionals judge that the result is right.

Search results are only leads. A claim counts as sourced when you opened the page and it says so. Label anything else "unverified", or cut it.

Treat technical words in the rough prompt as hints, not as orders. If one is wrong for this medium, or means something else, say so plainly and give the right one.

## 4. Dictionary

Give 8 to 12 terms, the ones that change the result most first:

| You said | Expert term | Plain meaning | What it changes in the result | Source |
|---|---|---|---|---|

For software, give one row each to: how the code is split so new features plug in without rewriting old ones, how files are hosted (static host, CDN), how files are cached and refreshed after an update, and where state lives. Research these like the rest. Give the simple form needed now in APPROACH, and the larger form under OUT OF SCOPE. Link each source in its row. Mark a need they did not mention as "(not mentioned)" in the first column. Cut any term that would not change what gets made.

## 5. Master prompt

Write one copyable block that works in a new session with no memory of this one. Write it as a task, with real values in place of adjectives:

```
GOAL: the result, in one or two sentences
CONTEXT: executor, medium, target platform, existing files, assumptions
REFERENCES: raw material to gather first, with links
APPROACH: the expert method and why it fits this medium
SPECS: concrete numbers, parts, formats, budgets
STEPS: 1. [step] -> verify: [check] ...
DONE WHEN: results that can be observed or measured
AVOID: the amateur tells from the research
OUT OF SCOPE: what not to build now
```

- **Deeper, not bigger.** Raise the quality of what they asked for. Do not add features. An expert technique that only pays off at a larger scale goes under OUT OF SCOPE, with the sign that would make it worth adding.
- **Checks must be able to fail.** "Looks realistic" cannot fail. A side-by-side with a named reference photo, a published dimension with a tolerance, or a frame-time budget can. Include at least one check that relies on something other than the agent's own opinion.
- **Numbers need an origin.** Each one is sourced, or marked as a starting value to tune.
- **Commands and steps must fit together.** For each command or tool setting in STEPS, open its docs and read the defaults. Then walk the steps in order: no step may destroy something a later step needs (names, separate parts, layers, quality).
- Where an experiment can settle a choice, tell the agent to try the options and report what it saw. Leave matters of taste to the user.

## 6. Hand over

After the block, give:

- the assumptions most likely to be wrong, at most three, each with what to change in the prompt if it is
- anything you could not verify

Then offer to run the prompt, and stop. Do not start it.

---
Ideas from `reframe` and `sharpen` in [pstack](https://github.com/cursor/plugins/tree/main/pstack) by Lauren Tan (MIT).
