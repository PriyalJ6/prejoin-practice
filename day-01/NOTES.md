# Day 01: What is testing

Read: ISTQB Foundation Level chapter 1, Guru99 "What is Software Testing", Guru99 "Verification vs Validation". Watched one beginner video on testing basics.

## What testing is

Before today I thought testing just meant clicking around until something breaks. It's more than that. Testing is checking that the software does what it is supposed to do, and also finding the places where it doesn't, before a real user finds them. It also includes reading requirements and planning, not only running the app.

The goal isn't to prove the software is perfect. It's to give the team enough information to decide whether it's safe to release.

## Why defects happen

- Requirements are unclear or change halfway through
- Someone misreads the requirement (or assumes something nobody wrote down)
- Developers make normal human mistakes, especially under deadline pressure
- Systems are complicated and a change in one place breaks something somewhere else

Basically a mistake by a person becomes a defect in the code, and the defect shows up as a failure when someone runs it.

## The 7 testing principles

1. **Testing shows presence of defects, not absence.** Finding no bugs doesn't mean there are none. It only means I didn't find any with the tests I ran.
2. **Exhaustive testing is impossible.** You can't test every input and every path, so you have to pick based on risk.
3. **Early testing saves time and money.** A mistake in a requirement is cheap to fix on paper and expensive once it's in production.
4. **Defects cluster together.** A small number of modules usually hold most of the bugs, so it makes sense to look harder there.
5. **Pesticide paradox.** If you keep running the same tests, they stop finding new bugs. Tests need to be reviewed and updated.
6. **Testing is context dependent.** A banking app, a game and a medical lab tool all need different kinds of testing.
7. **Absence-of-defects fallacy.** Even a bug-free product is useless if it doesn't do what the users actually needed.

## Verification vs validation

Verification asks "are we building the product right?" It's checking the work against the spec: reviews, walkthroughs, inspections, and often done without running the code.

Validation asks "are we building the right product?" It's checking that the finished product actually meets what the user needs, so this one involves running the software.

An example I made up from the program PDF: checking that the output file name follows the `{form identifier}_{customer defined}` format is verification, because it's against a written rule. Checking that a lab technician can really use the extracted data without re-typing everything is validation.

I keep wanting to mix these up, so the way I remember it: verification = matches the spec, validation = matches the need.

## Things I learned today

- Testing starts way before the code exists. Reviewing a requirement is already testing.
- Principle 2 changed how I think about it. Since I can't test everything, the real skill is choosing what to test, and that is a risk decision.
- Principle 7 matters a lot for lab software. A tool can pass every test and still fail the user if the requirement was wrong.
- Verification and validation sound the same but one is about the spec and the other is about the user.
