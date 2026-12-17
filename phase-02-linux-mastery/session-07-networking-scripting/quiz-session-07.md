# Quiz — Session 7: Networking Basics and Your First Scripts

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

What does a **CNAME** record do?

- **A.** Maps a name to an IPv4 address
- **B.** Says which servers receive mail for a domain
- **C.** Makes a name an alias of **another name**
- **D.** Sets how long an answer may be cached

### Q2 · Apply

`ss -tln` shows `127.0.0.1:8205` for the shop. Customers on other machines can't reach it. Why?

- **A.** The shop only listens on loopback, so only connections from the same machine reach it; it should listen on `0.0.0.0` (behind a firewall or load balancer)
- **B.** Port 8205 is too high for the internet
- **C.** DNS is broken
- **D.** The shop needs `sudo`

### Q3 · Analyse

`curl http://shop.orbit.test:8226` fails with `curl: (6) Could not resolve host`. Which rung of the ladder
do you check first?

- **A.** The application logs
- **B.** Whether the process is running
- **C.** The HTTP status code
- **D.** Name resolution: `getent hosts shop.orbit.test`, `/etc/hosts`, DNS

### Q4 · Analyse

A request hangs for 5 seconds, then fails with a **timeout** (curl exit 28). Another fails at once with
**connection refused** (exit 7). What's the difference?

- **A.** There's no real difference
- **B.** Refused: a machine answered that nothing listens on the port. Timeout: nothing answered at all (wrong IP, machine down, or a firewall dropping packets)
- **C.** Timeout means the page is too big
- **D.** Refused means DNS failed

### Q5 · Apply

`dig +short shop.orbit.test` prints nothing, but `curl http://shop.orbit.test:8226` works. Why?

- **A.** The name is in `/etc/hosts`; `curl` reads it, `dig` only asks DNS servers
- **B.** `dig` is broken
- **C.** `curl` caches every name forever
- **D.** The site uses IPv6

### Q6 · Recall

What does `curl -s -o /dev/null -w '%{http_code}' <url>` print for a page that doesn't exist on a working
server?

- **A.** `000`
- **B.** `200`
- **C.** `404`
- **D.** The page's HTML

### Q7 · Apply

A script line reads `COUNT = 5`. What happens?

- **A.** `COUNT` becomes 5
- **B.** Bash tries to run a command called `COUNT`, and prints `COUNT: command not found`
- **C.** `COUNT` becomes the text `= 5`
- **D.** Nothing; the line is ignored

### Q8 · Analyse

`[ $code = 200 ]` fails with `[: =: unary operator expected`. What's the cause and the fix?

- **A.** `=` doesn't exist in bash; use `-eq`
- **B.** The brackets need to be `(( ))`
- **C.** `$code` is empty, so the test became `[ = 200 ]`; quote it (`[ "$code" = "200" ]`) and make sure it's set
- **D.** 200 must be in single quotes

### Q9 · Recall

What is the safe way to process a file **one line at a time** in bash?

- **A.** `for line in $(cat file); do … done`
- **B.** `cat file | for line; do … done`
- **C.** `read file; do … done`
- **D.** `while read -r line; do … done < file`

### Q10 · Analyse

A health-check script prints `FAIL` correctly, but cron and Jenkins never raise an alert. What is the
most likely problem?

- **A.** The script exits `0` even when something failed, so callers think it succeeded
- **B.** The output isn't in colour
- **C.** It's missing comments
- **D.** It runs too quickly

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Answers:** your trainer has the answer key.
