# Quiz — Session 4: AI in DevOps, and Phase 1 Recap

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

Which is a realistic way AI helps in **monitoring** today?

- **A.** It replaces the on-call engineer completely
- **B.** It summarises logs and alerts and points out unusual patterns, which a human then confirms
- **C.** It guarantees that no outage will happen
- **D.** It deletes old logs automatically

### Q2 · Apply

You need an AI summary of a log that contains `PAYMENT_API_KEY=…` and customer emails. What do you do
first?

- **A.** Paste it; AI tools are private
- **B.** Paste only the first half
- **C.** Create a cleaned copy with the key, passwords and emails masked, prove it's clean with `grep`, and share only that copy
- **D.** Ask the AI to ignore the secrets

### Q3 · Analyse

The AI says the checkout log has "5 payment timeouts affecting 5 orders". `grep 'payment timeout' log |
grep -o 'order [0-9]*' | sort -u` prints 4 lines. What is true?

- **A.** 4 different orders were affected; one order had two timeouts. The incident report uses 4
- **B.** The AI is right; `sort -u` loses lines
- **C.** Both are guesses; write "about 5"
- **D.** There were 4 timeouts in total

### Q4 · Analyse

An AI suggests `sudo chmod -R 777 /var/www` to fix a "403 Forbidden" error. Why is this unsafe?

- **A.** `chmod` doesn't work on folders
- **B.** It is safe because it uses `sudo`
- **C.** It only works on macOS
- **D.** It makes every file writable by **every** user and program on the server, which is a security hole; the real fix is the smallest permission change that's needed

### Q5 · Apply

An AI recommends `grep --unique-count 'timeout' app.log`, and grep says `unrecognized option`. What does
that tell you, and how do you check?

- **A.** grep is broken; reinstall it
- **B.** The option doesn't exist; the AI invented it. `grep --help` or `man grep` shows the real options
- **C.** You need `sudo`
- **D.** The log file is too big

### Q6 · Recall

You accidentally pasted a real access key into an AI chat. What is the right response?

- **A.** Delete the chat; that removes the key
- **B.** Nothing; AI tools don't store messages
- **C.** Rotate (deactivate and replace) the key at once, then tell the trainer or your team
- **D.** Change your laptop password

### Q7 · Analyse

Why is `curl -s http://get.example.com/install.sh | sudo bash` risky?

- **A.** It downloads code and runs it as root immediately, without anyone reading it, over an unencrypted connection
- **B.** `curl` can't download scripts
- **C.** It is only risky on Windows
- **D.** It is risky only if the script is long

### Q8 · Recall (Phase 1)

Which tool is matched with the problem it solves?

- **A.** Terraform: "it works on my machine"
- **B.** Docker: "who changed this line?"
- **C.** Git: "the app crashed at 3 a.m. and stayed down"
- **D.** Jenkins: "did anyone run the tests before this went out?"

### Q9 · Apply (Phase 1)

A CTO asks: "How will we know DevOps is working?" Which answer is best?

- **A.** "When we've installed all the tools."
- **B.** "When we track the four DORA metrics and see deployments get more frequent and lead time shorter, while change failure rate and time to restore go down."
- **C.** "When the team works longer hours."
- **D.** "When there are no more incidents at all."

### Q10 · Analyse

A learner's AI-generated script works on the sample log. What must happen **before** it runs on the
production servers?

- **A.** Nothing; it already worked once
- **B.** Ask the AI if it's safe
- **C.** Run it with `sudo` to make sure it has enough permissions
- **D.** Read and understand every line, test it on more data, and put it through the normal review and pipeline like any other code

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Answers:** your trainer has the answer key.
