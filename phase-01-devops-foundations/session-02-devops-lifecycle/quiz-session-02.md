# Quiz — Session 2: The DevOps Lifecycle

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the lab |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

Which is the correct order of the DevOps lifecycle?

- **A.** Code → Plan → Test → Build → Deploy → Feedback → Monitor
- **B.** Plan → Code → Build → Test → Deploy → Monitor → Feedback
- **C.** Plan → Build → Code → Deploy → Test → Monitor → Feedback
- **D.** Plan → Code → Test → Deploy → Build → Monitor → Feedback

### Q2 · Recall

What is a **build artifact**?

- **A.** A bug left in the code after a build
- **B.** The ticket that describes the change
- **C.** The packaged, versioned output of a build that is tested and deployed
- **D.** The log file of the web server

### Q3 · Apply

`./test.sh` printed two ❌ lines, and `echo $?` printed `1`. What does the `1` mean, and what should a
pipeline do?

- **A.** The tests failed; the pipeline must stop and not deploy
- **B.** One test passed; the pipeline may deploy
- **C.** It's the build number; deploy version 1
- **D.** The script ran once; run it again until it prints 0

### Q4 · Apply

Which acceptance criterion for the free-delivery banner is **testable**?

- **A.** "The banner looks modern."
- **B.** "Customers like the banner."
- **C.** "The homepage contains the text 'Free delivery on orders over ₹999', and the live site answers with status 200."
- **D.** "The banner is better than the old one."

### Q5 · Analyse

Why does a good pipeline deploy **the same artifact** that passed the tests, instead of building the
code again on the server?

- **A.** Building twice is slower but otherwise identical
- **B.** A new build can differ from the tested one (other files, other versions), so what runs would not be what was tested
- **C.** Servers can't build code
- **D.** Artifacts are smaller than code

### Q6 · Apply

In `./build.sh && ./test.sh && ./deploy.sh`, `test.sh` fails. What happens?

- **A.** `deploy.sh` runs anyway
- **B.** `build.sh` runs again
- **C.** Bash shows an error and closes the terminal
- **D.** `deploy.sh` does not run, because `&&` runs the next command only if the previous one succeeded

### Q7 · Analyse

In the 0102 Fix-it, a hotfix deployed with `--skip-tests` put a ₹1 price live. Which stage was skipped,
and which stage caught the problem?

- **A.** Test was skipped; Monitor caught it, but only after customers could see it
- **B.** Build was skipped; Test caught it
- **C.** Plan was skipped; Feedback caught it
- **D.** Deploy was skipped; Monitor caught it

### Q8 · Recall

Why is the DevOps lifecycle drawn as a **loop** (∞) rather than a line?

- **A.** Because each stage is repeated until it passes
- **B.** Because Dev and Ops take turns
- **C.** Because it's easier to draw
- **D.** Because feedback from monitoring and customers becomes the next plan, and the cycle repeats with each small change

### Q9 · Recall

What does **Continuous Integration (CI)** mean?

- **A.** Every change is built and tested automatically, and the result is visible to the team
- **B.** Every change is deployed to customers automatically
- **C.** Developers work in one office
- **D.** The servers run continuously without restarting

### Q10 · Analyse

The release was deployed at 10:00 and everyone went home. At 10:05 the site started returning errors,
and customers reported it at 13:00. Which practice was missing?

- **A.** Better acceptance criteria
- **B.** A bigger build server
- **C.** Monitoring the live site after deploying, so problems are seen in minutes, not hours
- **D.** More manual testing before the release

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Answers:** your trainer has the answer key.
