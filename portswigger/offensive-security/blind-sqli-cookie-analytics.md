# Lab Write-up: Blind SQL Injection via Tracking Cookie

**Date Completed:** 2026-05-18  
**Difficulty:** Medium  
**Platform:** PortSwigger Web Security Academy  
**Tags:** Web Exploitation, Blind SQL Injection, Burp Suite, Intruder, Cookie Injection

## Objective

Exploit a blind SQL injection vulnerability in an application that uses a tracking cookie for analytics. The SQL query incorporates the cookie value, and the page shows a `Welcome back` message only when the query returns rows. The goal is to recover the administrator password and log in as the administrator.

## Tools Used

- Burp Suite Community Edition
- Burp Proxy
- Burp Repeater
- Burp Intruder / manual request modification
- Web browser

## Methodology

### Phase 1: Reconnaissance

1. Use Burp Proxy to capture normal requests to the target application.
2. Identify the tracking cookie used by the application. Common names are `TrackingId`, `analytics`, `session`, or similar.
3. Confirm that the cookie value is submitted on every request and that the application behavior changes based on the cookie value.

### Phase 2: Vulnerability Confirmation

1. Send a request through Burp Repeater with the tracking cookie modified to a benign SQL injection payload.
2. Example test payloads:
   - `test' OR '1'='1`  
   - `test' OR 1=1--`
3. Observe whether the page returns the `Welcome back` message when the injected condition is true.
4. Since the application does not return query results or SQL errors, this is a blind SQL injection vulnerability.

### Phase 3: Exploitation with Burp Intruder

1. Confirm the application returns `Welcome back` only on true conditions, then use grep search on the response body to locate that text reliably.
2. Determine the password length first. In this lab the password was found to be 20 characters long before brute-forcing individual characters.
3. Use the following type of payload in the `TrackingId` cookie value:

   `TrackingId=1ECNIzOcAnNvhsat' AND (SELECT SUBSTRING(password,1,1) FROM users WHERE USERNAME='administrator') = 'a'--`

4. This payload checks whether the first administrator password character is `a`. If the request returns `Welcome back`, the guess is correct.

Because Burp Suite Community Edition has more limited automation, the attack was performed with repeated request variations and response grep search rather than fully automated Intruder Cluster Bomb payload sets.

#### Burp Intruder Configuration

1. Go to the request in Burp Proxy and send it to Intruder.
2. In the Intruder target, set the attack type to **Cluster Bomb**.
3. Place two payload markers in the tracking cookie value. Use a payload template such as:

   `trackingCookie=test' OR (SELECT ASCII(SUBSTRING(password, §, 1)) FROM users WHERE username='administrator') = §--`

   - The first marker (`§`) is the character position in the password.
   - The second marker (`§`) is the ASCII code for the guessed character.

4. Configure payload set 1 as the password positions, for example:
   - `1`, `2`, `3`, ..., `20` (or a safe maximum length, e.g. `1` through `32`)

5. Configure payload set 2 as the ASCII character codes to test.
   - Ideally use a restricted set based on expected password characters, for example `48-57` for digits and `97-122` for lowercase letters.
   - If the password may include more characters, use `32-126` to cover printable ASCII.


#### Example Payloads

For position 1 and ASCII code 97 (`a`):

`test' OR (SELECT ASCII(SUBSTRING(password, 1, 1)) FROM users WHERE username='administrator') = 97--`

For position 2 and ASCII code 98 (`b`):

`test' OR (SELECT ASCII(SUBSTRING(password, 2, 1)) FROM users WHERE username='administrator') = 98--`

### Phase 4: Detecting True Responses

1. Launch the Intruder attack.
2. Inspect the responses for the `Welcome back` message.
3. When the guessed ASCII value is correct, the injected boolean expression evaluates to true and the page returns `Welcome back`.
4. Record the character for each position and continue until the full password is reconstructed.

### Phase 5: Login as Administrator

1. Once the administrator password is recovered, use it to log into the application as `administrator`.
2. Confirm successful authentication.

## Key Findings

- The application used the tracking cookie value directly in a SQL query.
- The page did not return SQL results or errors, but did include `Welcome back` when the query returned rows.
- This behavior made it a classic boolean blind SQL injection vulnerability.
- Burp Intruder Cluster Bomb was effective because it allowed brute-forcing both password position and character in one attack.
- In Community Edition the attack was adapted to repeated manual request modifications and grep-based response inspection for letters and numbers.
- First use a length enumeration payload to determine the password was 20 characters long, then brute-force each character.
- Recovering the administrator password enabled successful login as the administrator.

## Notes on Burp Intruder Cluster Bomb

- A Cluster Bomb attack is useful when the request needs multiple dynamic values in the injection payload.
- In this case, the two dynamic values were:
  1. the character position in the password
  2. the ASCII code of the guessed character
- Burp iterates over every combination of the two payload sets, which is ideal for blind brute-force where each request tests one character guess.

## Example Burp Payload Setup

Payload set 1: password position
- `1`
- `2`
- `3`
- `4`
- `5`
- ...

Payload set 2: ASCII values for characters
- `97`
- `98`
- `99`
- ...
- `122`

Cookie value example with markers:

`TrackingId=xyz' OR (SELECT ASCII(SUBSTRING(password, §, 1)) FROM users WHERE username='administrator') = §--`

## Lessons Learned

- Blind SQL injection can be exploited even when no data is returned.
- Boolean-based response differences are enough to infer sensitive information.
- Determining the password length first (20 characters in this lab) reduced the brute-force scope significantly.
- Carefully choosing payload sets greatly reduces the number of requests.
- Burp Intruder remains a powerful tool for controlled brute-force attacks in web exploitation.

## References

- OWASP Blind SQL Injection
- Burp Suite Intruder documentation
- SQL `SUBSTRING` and `ASCII` blind injection techniques
