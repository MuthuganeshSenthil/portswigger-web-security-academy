# Current PortSwigger Lab Handover

## Scope and evidence

This document covers only the current PortSwigger Web Security Academy lab discussed in this conversation:

**SQL injection UNION attack, finding a column containing text**

Evidence comes from the user's lab description, messages, and final screenshot showing the lab as solved and the successful Burp Repeater request. Details not visible or not explicitly reported are marked **Not documented**. Session-cookie values and other secrets are intentionally omitted.

## 1. Lab information

- **Exact lab name:** SQL injection UNION attack, finding a column containing text
- **Lab URL:** `https://0a8400350430133188574c2000fe0039.web-security-academy.net/`
- **Vulnerability category:** SQL injection — UNION-based SQL injection; identifying a column compatible with string data.
- **Difficulty:** Practitioner.
- **Final status:** Solved.
- **Lab objective:** Use a UNION attack to add a row containing the lab-provided random value to the query results. Determine the number of columns returned by the original query and identify a column compatible with string data.

## 2. Progress

### Completed

1. Located the product category filter request and worked with it in Burp Suite Repeater.
2. Determined that the original query returns **three columns**.
3. Tested string compatibility and found that the text appeared when placed in **column 2**.
4. Sent the final request using `ANYVALUE` in column 2.
5. Verified the PortSwigger **"LAB Solved"** and **"Congratulations, you solved the lab!"** confirmation.

### Remaining

Nothing remains for this lab's stated objective. The lab is solved.

The user did not report testing columns 1 and 3 individually; their compatibility is unknown.

## 3. Technical details

### Vulnerable endpoint and parameter

- **Endpoint:** `GET /filter`
- **Parameter:** `category`
- **Observed category value:** `Gifts`
- **Host:** `0a8400350430133188574c2000fe0039.web-security-academy.net`

### Column count

The user confirmed that the original query returns **three columns**. The exact original column-count request and response were not preserved.

### String-compatible column

The user reported that the test text appeared when placed in column 2.

Suggested tests:

**Column 1**
```sql
' UNION SELECT 'test123', NULL, NULL--
```

**Column 2**
```sql
' UNION SELECT NULL, 'test123', NULL--
```

**Column 3**
```sql
' UNION SELECT NULL, NULL, 'test123'--
```

The user confirmed text visibility for column 2. Whether columns 1 and 3 were tested is not documented.

### Final successful request

The final screenshot's Burp Repeater request shows:

```http
GET /filter?category=Gifts' UNION SELECT NULL,'ANYVALUE',NULL-- HTTP/2
Host: 0a8400350430133188574c2000fe0039.web-security-academy.net
Cookie: session=[REDACTED]
```

The screenshot also showed ordinary browser/client headers, which are not reproduced because their full values are not needed.

### Final response

The response pane showed:

```http
HTTP/2 200 OK
Content-Type: text/html; charset=utf-8
X-Frame-Options: SAMEORIGIN
Content-Length: 8240
```

The PortSwigger page visibly displayed **"LAB Solved"** and **"Congratulations, you solved the lab!"**

### Payload results

- **Confirmed successful text-compatibility test:** `' UNION SELECT NULL, 'test123', NULL--` — user reported the text appeared in the response.
- **Confirmed final successful request:** `' UNION SELECT NULL,'ANYVALUE',NULL--` — visible in the final screenshot.
- **Unsuccessful payloads:** None reported.
- **Column 1 and 3 outcomes:** Not documented; do not label them as failed.

## 4. Exploitation process

1. **Identify the injection point.** The product category filter at `/filter` accepts the vulnerable `category` parameter.
2. **Use Burp Repeater.** The final screenshot shows Burp Suite Repeater with request and response panes.
3. **Determine the number of columns.** The user established that the original query returns three columns. The exact successful column-count payload was not retained.
4. **Identify a text-compatible column.** With three columns established, use NULL placeholders in the other positions and a quoted string in a candidate position. The user reported that `test123` appeared in column 2.
5. **Send the final UNION query.** The screenshot shows `Gifts' UNION SELECT NULL,'ANYVALUE',NULL--` in the `category` parameter.
6. **Verify completion.** The response was `HTTP/2 200 OK`, and the PortSwigger page displayed its solved confirmation.

No SQL errors or failed HTTP responses were reported. No troubleshooting was needed after the text-compatible column was identified.

## 5. Current status

**Solved.**

Evidence:
- The final screenshot shows a green **"LAB Solved"** indicator.
- The page displays **"Congratulations, you solved the lab!"**
- Burp Repeater shows the UNION request with `ANYVALUE` in the second column and an `HTTP/2 200 OK` response.

No next exploitation step is required for this lab.

## 6. Important learning

- A UNION-based SQL injection combines the results of the original query with results from an injected SELECT.
- Both SELECT statements used with UNION must return the same number of columns.
- NULL can be used as a placeholder while testing candidate column positions.
- A quoted string such as `'test123'` can be placed in a candidate column to check whether that column supports text.
- In this lab, the original query had **three columns**, and **column 2** was confirmed to accept text.
- The `--` sequence was used to comment out the remainder of the original SQL statement in the demonstrated payload.
- The final confirmation should be the PortSwigger solved banner, not merely an HTTP 200 response.

## 7. Next ChatGPT handover

Continue from this state without restarting the lab or repeating the column-count and text-compatibility exercises.

**Current state:**
- Lab: **SQL injection UNION attack, finding a column containing text**
- Difficulty: Practitioner
- Endpoint: `GET /filter`
- Injection parameter: `category`
- Original query column count: **3**
- Text-compatible column confirmed: **column 2**
- Final successful request: `GET /filter?category=Gifts' UNION SELECT NULL,'ANYVALUE',NULL-- HTTP/2`
- Final response status: `HTTP/2 200 OK`
- PortSwigger status: **Solved**, confirmed by the screenshot's solved banner.

**Instructions for the next assistant:**
1. Treat this lab as completed.
2. Do not ask the user to find the number of columns again.
3. Do not ask the user to repeat the string test.
4. Do not claim that columns 1 and 3 were tested or failed.
5. If the user wants a recap, explain the three-column UNION structure and why the second column was used for the text value.
6. If the user wants to continue learning, move to the next lab only after confirming which lab they want to work on.
7. Keep session cookies and other secrets redacted.

---

**Handover conclusion:** The user successfully completed this PortSwigger lab. They identified a three-column query, confirmed that the second column accepts text, and verified completion through the PortSwigger solved banner.
