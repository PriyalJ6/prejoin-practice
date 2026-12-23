# Day 02: SDLC and STLC

Read: Guru99 "SDLC" and "STLC" pages, plus the Waterfall vs Agile section.

## SDLC (Software Development Life Cycle)

This is the whole journey of a product, from the idea to the day it's retired.

requirements -> design -> development -> testing -> deployment -> maintenance

| Phase | What happens | Where QA comes in |
|---|---|---|
| Requirements | Team works out what the product should do | Read the requirements and look for unclear or missing parts |
| Design | Architecture, screens, how data flows | Review the design, think about what could go wrong |
| Development | Developers write the code and unit tests | Start writing test cases at the same time |
| Testing | The software is checked against the requirements | The main QA phase, running tests and reporting bugs |
| Deployment | The build goes to an environment or to production | Smoke test the new deployment |
| Maintenance | Fixes, updates, new changes after release | Retesting, regression, hotfix testing |

My takeaway: QA is not only in the "testing" box. In a good team QA is involved from the requirements phase.

## STLC (Software Testing Life Cycle)

This is only the testing side, a set of steps that testers follow inside the SDLC.

requirement analysis -> test planning -> test design -> test execution -> defect reporting -> test closure

1. **Requirement analysis**: understand what is to be tested. Find what is testable, and ask questions about anything unclear.
2. **Test planning**: decide scope, approach, who does what, and what tools and environments are needed.
3. **Test design**: write the test cases and prepare the test data.
4. **Test execution**: run the test cases, record pass or fail, and keep evidence.
5. **Defect reporting**: log the bugs with clear steps, then retest after the fix.
6. **Test closure**: summarize what was tested, what passed, what defects are open, and what was learned.

## SDLC vs STLC, in my own words

SDLC covers building the whole product. STLC covers only how the testing is done. STLC runs inside SDLC, and it overlaps with it. The testing steps do not wait for development to finish.

## Waterfall vs Agile

- **Waterfall**: each phase finishes before the next starts. Testing comes late, so a requirement mistake is found late and costs a lot to fix. Works when requirements are fixed and well known.
- **Agile**: work happens in short cycles (sprints). Requirements, development and testing all happen in every sprint. Changes are expected, and QA works alongside developers.


## Things I learned today

- STLC is not a separate process from SDLC. It's the testing part of it, spread through the cycle.
- Test design can start as soon as requirements exist, so I don't need to wait for a finished build.
- Test closure is easy to skip, but it's what tells everyone whether the product is ready.
- Waterfall pushes testing to the end, which is exactly the thing the early testing principle warns about.
