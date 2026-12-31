# Current PortSwigger Lab -- Technical Progress Handover

**File:** `Current_PortSwigger_Lab.md`\
**Scope:** Only the current lab discussed in this conversation.\
**Evidence standard:** This document distinguishes user-confirmed
results from examples suggested by the assistant. Missing information is
marked **Not documented**.

------------------------------------------------------------------------

## 1. Lab Information

-   **Exact lab name:** SQL injection UNION attack, determining the
    number of columns returned by the query
-   **Platform:** PortSwigger Web Security Academy
-   **Vulnerability category:** SQL injection
-   **Technique:** UNION-based SQL injection
-   **Difficulty:** Practitioner
-   **Lab URL:** **Not documented.** The exact lab instance URL or lab
    identifier was never provided in the conversation.
-   **Lab objective:** Determine how many columns are returned by the
    original product-category query by performing a UNION attack that
    returns an additional row containing NULL values.

### Vulnerable functionality

The lab description identifies the product category filter as
vulnerable. The parameter is:

``` text
category
```

A representative request shown during instruction was:

``` http
GET /filter?category=Gifts HTTP/2
Host: YOUR-LAB-ID.web-security-academy.net
```

The hostname above was a placeholder in the assistant's example, not the
user's actual lab URL.

------------------------------------------------------------------------

## 2. Progress

### Completed

-   Identified the lab's vulnerable functionality from its description:
    the product category filter.
-   Worked with the `category` query parameter in a GET request example.
-   Tested the UNION column-count technique using NULL values.
-   Reported that the test with **three NULL values succeeded**.

The successful technical finding is that the UNION SELECT statement with
three result expressions was accepted by the application. This indicates
that the original query returns **three columns**, assuming the
successful response was caused by the UNION query being accepted as
intended.

### Unfinished / not verified

-   The official PortSwigger lab completion state has **not been
    confirmed**.
-   The user has not reported seeing the PortSwigger "Congratulations,
    you solved the lab" message.
-   The actual response status, response body, and screenshot for the
    successful request were not supplied.
-   The user has not explicitly reported clicking **Submit solution**.

### Exact stopping point

The user said:

> at 3 null i got success.

The assistant explained that this indicates three columns and asked
whether PortSwigger displayed the lab-solved confirmation. The user then
requested this handover document without answering that confirmation
question.

**Therefore: technical objective apparently achieved; official lab
status remains unverified.**

------------------------------------------------------------------------

## 3. Technical Details

### Endpoint and parameter

-   **Endpoint path:** `/filter`
-   **Parameter:** `category`
-   **HTTP method:** GET
-   **Protocol shown:** HTTP/2
-   **Actual host:** Not documented
-   **Cookies / session identifiers:** Not documented; none should be
    inferred.
-   **Other request headers:** Not documented, apart from the
    placeholder `Host` header in the example.

### HTTP request examples discussed

The assistant initially provided this representative request:

``` http
GET /filter?category=Gifts HTTP/2
Host: YOUR-LAB-ID.web-security-academy.net
```

The assistant then suggested testing the following requests. These are
assistant-provided examples; the user did not separately paste the
complete raw requests or responses for each test.

**One NULL:**

``` http
GET /filter?category=Gifts' UNION SELECT NULL-- HTTP/2
```

**Two NULL values:**

``` http
GET /filter?category=Gifts' UNION SELECT NULL,NULL-- HTTP/2
```

**Three NULL values:**

``` http
GET /filter?category=Gifts' UNION SELECT NULL,NULL,NULL-- HTTP/2
```

### Payloads and results

  ----------------------------------------------------------------------------------------
  Payload                                  Provenance              Result documented
  ---------------------------------------- ----------------------- -----------------------
  `Gifts' UNION SELECT NULL--`             Suggested by assistant  No individual result
                                                                   reported by user

  `Gifts' UNION SELECT NULL,NULL--`        Suggested by assistant  No individual result
                                                                   reported by user

  `Gifts' UNION SELECT NULL,NULL,NULL--`   Suggested by assistant; **User-confirmed
                                           user later reported     successful response**
                                           success at three NULLs  
  ----------------------------------------------------------------------------------------

The successful payload, preserving the exact syntax shown in the
conversation:

``` sql
Gifts' UNION SELECT NULL,NULL,NULL--
```

### HTTP responses

-   **Successful test:** User reported "success" for the three-NULL
    test.
-   **HTTP status code:** Not documented.
-   **Response body:** Not documented.
-   **Response headers:** Not documented.
-   **Responses for one and two NULL values:** Not documented by the
    user.

Do not state that the one- and two-NULL tests definitely returned a
particular error. The assistant described an error as the expected
result if the column counts did not match, but the user did not report
the actual responses for those tests.

### Burp Suite tools and configuration

The assistant instructed the user to:

1.  Open the lab in a browser.
2.  Select a product category.
3.  Intercept or inspect the request using Burp Suite.
4.  Send the request to **Repeater**.
5.  Edit the `category` parameter and send the modified request.

**Important evidence distinction:** The user did not explicitly confirm
in this current-lab exchange which Burp tools they actually used.
Repeater was part of the provided workflow, but the exact tool use and
configuration are not independently documented.

Not documented: - Burp Proxy listener address or port. - Browser proxy
configuration. - TLS certificate setup. - Burp version. - Cookies or
session details. - Exact raw Repeater request. - Whether the request was
sent through Proxy first.

------------------------------------------------------------------------

## 4. Exploitation Process

The following reconstructs the instructed workflow and the one result
explicitly confirmed by the user. It does not claim that every
intermediate action was independently confirmed.

### Step 1: Identify the injection point

The lab description says the product category filter contains the SQL
injection vulnerability.

The relevant parameter is `category`, in a request such as:

``` http
GET /filter?category=Gifts HTTP/2
```

**Reasoning:** The category value is supplied to the application's
database query. The lab states that query results are reflected in the
application response, making UNION-based testing possible.

### Step 2: Send the request to Burp Repeater

The assistant recommended sending the category-filter request to
Repeater so the parameter could be changed and requests resent.

**Reasoning:** Repeater supports controlled manual testing of different
SQL payloads while retaining the request context.

### Step 3: Test a one-column UNION query

Suggested payload:

``` sql
Gifts' UNION SELECT NULL--
```

**Reasoning:** A UNION query must return the same number of columns as
the original query. One NULL tests whether the original query returns
one column.

**Actual result:** Not documented.

### Step 4: Test a two-column UNION query

Suggested payload:

``` sql
Gifts' UNION SELECT NULL,NULL--
```

**Reasoning:** Two NULL expressions test whether the original query
returns two columns.

**Actual result:** Not documented.

### Step 5: Test a three-column UNION query

Payload:

``` sql
Gifts' UNION SELECT NULL,NULL,NULL--
```

**User-reported result:** Success.

**Reasoning:** The injected SELECT has three expressions. A successful
UNION response indicates that the original query has a compatible
three-column result structure.

### Step 6: Interpret the finding

The current technical conclusion is:

**The original query returns three columns.**

This is the lab's stated objective. The remaining administrative check
is to verify that PortSwigger has registered the lab as solved.

------------------------------------------------------------------------

## 5. Current Status

### Is the lab solved?

**Official status: Not confirmed.**

### Evidence available

-   The user explicitly reported: "at 3 null i got success."
-   The corresponding three-NULL payload in the preceding instructions
    was:

``` sql
Gifts' UNION SELECT NULL,NULL,NULL--
```

This is evidence of a successful technical test and supports the
three-column conclusion.

### Evidence not available

-   No screenshot of the successful Burp response.
-   No HTTP status code or response body.
-   No PortSwigger "Congratulations, you solved the lab" message.
-   No explicit confirmation that the lab page displays **Solved**.

### Exact next step

1.  Return to the current PortSwigger lab page.
2.  Check whether the lab displays the solved confirmation.
3.  If it does, record the lab as solved.
4.  If it does not, return to the successful three-NULL request in
    Repeater, resend it if necessary, and inspect the response to ensure
    the additional UNION row was accepted.
5.  Recheck the lab page for the official completion notification.

Do not repeat the one-NULL and two-NULL tests unless the successful
three-NULL result cannot be reproduced or needs verification.

------------------------------------------------------------------------

## 6. Important Learning

### UNION column-count requirement

A UNION combines the results of two SELECT statements. Both SELECT
statements must return the same number of columns, and corresponding
columns must have compatible data types.

### Why NULL is useful

NULL represents the absence of a value. It is useful during column-count
testing because the tester does not yet need to know the data types of
the original query's columns.

NULL is not the same as: - Numeric zero (`0`). - An empty string
(`''`). - The literal text `'NULL'`.

### What the three-NULL result means

The injected SELECT:

``` sql
SELECT NULL,NULL,NULL
```

contains three output expressions. The user's successful result
indicates that this matches the original query's three-column structure.

### Mistakes or uncertainties

-   The exact lab URL was not captured.
-   The individual outcomes of the one- and two-NULL tests were not
    reported.
-   "Success" was not accompanied by the raw response, so its HTTP
    status and response contents are unknown.
-   A successful Repeater response and an officially solved PortSwigger
    lab are related but distinct pieces of evidence.

### Concepts not covered in this current lab conversation

Do not add unrelated topics such as XSS, authentication bypass, SSRF,
file upload, Oracle metadata enumeration, or credential extraction to
this lab's record. They appeared in other learning conversations, not in
the current lab exchange documented here.

------------------------------------------------------------------------

## 7. Next ChatGPT Handover

Use the following instructions when continuing this lab with the user:

1.  Treat the current lab as **Practitioner: SQL injection UNION attack,
    determining the number of columns returned by the query**.

2.  Preserve the confirmed technical finding: the user reported success
    with three NULL values.

3.  Preserve the exact successful payload:

    ``` sql
    Gifts' UNION SELECT NULL,NULL,NULL--
    ```

4.  Do not restart the lab or ask the user to repeat the one- and
    two-NULL tests without a reason.

5.  First ask only whether the PortSwigger page displayed the official
    solved confirmation, unless the user has already supplied that
    confirmation.

6.  If the user confirms the solved message, record the lab as
    completed.

7.  If not, help verify the existing three-NULL request in Repeater and
    inspect the actual response.

8.  Do not invent the lab URL, host, cookies, headers, HTTP status, or
    response body.

9.  Explain the reasoning behind each action rather than only supplying
    payloads.

10. Keep this lab's notes separate from the user's other SQL injection
    experiments.

### Compact state to carry forward

``` text
Lab:
SQL injection UNION attack, determining the number of columns returned by the query

Platform:
PortSwigger Web Security Academy

Difficulty:
Practitioner

Vulnerable endpoint:
 /filter

Vulnerable parameter:
 category

Technique:
 UNION-based SQL injection using NULL values

Successful payload:
 Gifts' UNION SELECT NULL,NULL,NULL--

User-reported result:
 Success at 3 NULL values

Technical conclusion:
 Original query returns 3 columns

Official PortSwigger solved status:
 Not confirmed

Exact stopping point:
 User reported success with 3 NULL values.
 The assistant asked whether the official solved message appeared.
 The user did not answer that question.

Next action:
 Check the PortSwigger lab page for the official solved confirmation.
```

------------------------------------------------------------------------

**End of current-lab handover document.**