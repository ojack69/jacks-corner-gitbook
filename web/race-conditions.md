# Race Conditions

Following a list of checks to perform in order to understand the applicability of a race condition attack:

- Check if delay is due endpoint logic or back-end connection by sending **sequential requests** (i.e "connection warming"): if the first takes way more time than the others, the latency is due the back-end  and not due the logic implemented by the endpoint. **Back-end connection delays don't usually interfere with race condition attacks because they typically delay parallel requests equally, so the requests stay in sync.**
-  Check if any session-based lock mechanism; for example, PHP locks on the session id by default, so a separate session for every request in the batch is needed in order to make them be processed in parallel.
- Web servers often delay the processing of requests if too many are sent too quickly. If connection warming doesn't make any difference, sending a large number of dummy requests to intentionally trigger the rate or resource limit, may allow to cause a suitable server-side delay.

Reference: [https://portswigger.net/web-security/race-conditions](https://portswigger.net/web-security/race-conditions)