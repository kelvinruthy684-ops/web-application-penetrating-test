# OWASP Juice Shop --- Web Application Penetration Test Report

**Assessment type:** Controlled web application security assessment\
**Target:** Local OWASP Juice Shop at `http://localhost:3000`\
**Environment reported:** Kali Linux, Docker, Firefox ESR\
**Report status:** Draft based on the lab setup and documented Juice
Shop challenge patterns. The tester has not supplied raw successful
responses or finding screenshots. Therefore, the technical procedures
below are reproducible test cases, not claims that exploitation was
completed.

> **Integrity note:** Do not submit this document as a completed
> penetration-test report until you have run each test against your own
> local instance, captured the actual response, and attached the
> screenshots/request logs. Expected indicators below are not evidence.
> Never invent a successful response, token, user record, or screenshot.

------------------------------------------------------------------------

## 1. Executive Summary

This assessment is designed to evaluate common web application security
weaknesses in OWASP Juice Shop, an intentionally vulnerable training
application. The lab was deployed locally using Docker and accessed
through Firefox ESR on Kali Linux.

The assessment focuses on three challenge areas: authentication
injection, insecure direct object reference (IDOR) in basket access, and
missing authorization controls around administrative functionality. If
verified, these weaknesses can affect account confidentiality, integrity
of shopping data, and access to privileged application functions.

**Current verified setup facts:** The Juice Shop Docker container was
observed in a running state with port `127.0.0.1:3000` mapped to
container port `3000`, and the application homepage was opened in
Firefox.

**Results status:** No successful vulnerability reproduction, raw HTTP
response, or finding screenshot has been provided for this report.
Consequently, findings are classified as **not yet validated** and no
claim of a completed attack chain is made.

## 2. Scope and Rules of Engagement

### In scope

-   The locally hosted Juice Shop instance at `http://localhost:3000`.
-   The application's own login, basket, and administrative routes.
-   Non-destructive validation of the challenge behaviours in the local
    training application.

### Out of scope

-   Any public website, production environment, third-party service, or
    system without explicit authorization.
-   Denial-of-service, destructive testing, persistence, or access to
    real users' data.

All requests described below are intended only for the local Juice Shop
lab. Stop if the target host is not `localhost`.

## 3. Environment and Tools

  Item               Value
  ------------------ -----------------------------------
  Application        OWASP Juice Shop
  Deployment         Docker container
  Target URL         `http://localhost:3000`
  Operating system   Kali Linux
  Browser            Firefox ESR
  HTTP client        cURL
  Other tools        Browser developer tools (if used)

### Initial availability check

Run:

``` bash
curl -i http://localhost:3000/
```

Record the actual status line and relevant headers in
`evidence/availability.txt`. A successful homepage response confirms
reachability only; it does not prove a vulnerability.

## 4. Methodology

1.  Confirm that the target is the local training instance.
2.  Map relevant application routes and functionality.
3.  Test each suspected weakness using a minimal, non-destructive
    request.
4.  Save the exact request and unedited response, with
    credentials/tokens redacted.
5.  Repeat each test to establish reproducibility.
6.  Assess severity using CVSS v3.1 or a clearly explained qualitative
    rating.
7.  Determine whether the findings genuinely enable one another. Do not
    describe independent issues as a chain.

------------------------------------------------------------------------

## 5. Finding 1 --- SQL Injection in Login (authentication bypass test)

**Candidate challenge:** Login Admin\
**Endpoint:** `POST /rest/user/login`\
**OWASP Top 10 (2021):** A03 --- Injection\
**Validation status:** Not yet validated in this assessment\
**Provisional severity:** High, if authentication bypass is reproduced.
A final CVSS score requires confirming privileges obtained, scope, and
impact.

### Description

The login endpoint is a candidate for testing whether user-controlled
email input is incorporated unsafely into a database query. If the
server evaluates injected SQL as query logic rather than treating the
input as data, an attacker may bypass authentication.

### Controlled reproduction

Send this request only to the local lab:

``` bash
curl -i -s -X POST 'http://localhost:3000/rest/user/login' \
  -H 'Content-Type: application/json' \
  --data-raw '{"email":"'\'' OR 1=1--","password":"not-a-real-password"}'
```

The payload is a commonly used SQL-injection test string for this
training challenge. Application versions and database behaviour can
differ.

### Evidence to capture

Save the actual request and response:

``` bash
# Repeat the request with verbose output if needed, then save the output:
curl -i -s -X POST 'http://localhost:3000/rest/user/login' \
  -H 'Content-Type: application/json' \
  --data-raw '{"email":"'\'' OR 1=1--","password":"not-a-real-password"}' \
  -o finding-1-response.txt
```

Also capture a screenshot showing the resulting application state.
Redact any authentication token before committing evidence.

**Successful validation indicator:** The response and resulting browser
state must demonstrate that an authenticated session was actually issued
without valid credentials. A `200` response alone is not sufficient.

### Impact

If the test confirms authentication bypass, an attacker may access an
account without knowing its password. The actual impact depends on which
account is reached and what permissions it has. Do not claim
administrator access unless the returned identity/role is verified.

### Remediation

-   Use parameterized queries or prepared statements for every database
    operation.
-   Never concatenate untrusted input into SQL query strings.
-   Validate email format as a secondary control; validation is not a
    substitute for parameterization.
-   Return generic authentication errors and avoid leaking database
    details.
-   Add regression tests confirming that SQL metacharacters are treated
    as ordinary input.

------------------------------------------------------------------------

## 6. Finding 2 --- Insecure Direct Object Reference in Basket Access

**Candidate challenge:** View Basket\
**Endpoint pattern:** `GET /rest/basket/{basketId}`\
**OWASP Top 10 (2021):** A01 --- Broken Access Control\
**Validation status:** Not yet validated in this assessment\
**Provisional severity:** Medium to High, depending on whether another
user's basket can be read or modified and what data it contains.

### Description

An IDOR occurs when an application uses an object identifier supplied by
the client but does not verify that the authenticated user is authorized
to access that object. A basket endpoint is a candidate for checking
whether changing the basket identifier exposes another user's shopping
data.

### Controlled reproduction

1.  Use two test accounts that you own in the local Juice Shop instance.
2.  Add a harmless item to each account's basket.
3.  Authenticate as the first test account and record its own basket
    request and identifier using browser developer tools.
4.  Change only the basket identifier to the second test account's known
    test basket identifier.
5.  Compare the response with the first account's authorized response.

Request pattern:

``` http
GET /rest/basket/SECOND_TEST_BASKET_ID HTTP/1.1
Host: localhost:3000
Accept: application/json
Authorization: Bearer FIRST_TEST_ACCOUNT_TOKEN
```

Replace the placeholders with values obtained from your own local test
sessions. Do not publish live tokens; redact them in the report.

**Successful validation indicator:** The first test account receives the
second test account's basket contents, despite not being authorized to
view them. A denial response or the first account's own basket does not
confirm IDOR.

### Evidence to capture

-   Screenshot of the first test account's own basket.
-   Screenshot of the response after changing only the object
    identifier.
-   Raw request and response for both requests, with tokens redacted.
-   A note identifying which test account owns each basket.

### Impact

If confirmed, an authenticated user may read another user's basket
details. Depending on the data returned, this can expose shopping
activity or personal information and may undermine customer privacy.

### Remediation

-   Derive the current user identity from the validated server-side
    session or token.
-   Enforce object-level authorization on every basket read, update, and
    delete operation.
-   Query baskets using both the requested object ID and the
    authenticated user's owner ID.
-   Return `403 Forbidden` or a non-disclosing `404 Not Found` for
    unauthorized objects.
-   Add automated tests that attempt cross-account access for every
    object endpoint.

------------------------------------------------------------------------

## 7. Finding 3 --- Missing Authorization on Administrative Functionality

**Candidate challenge:** Admin Section\
**Candidate route:** `/administration` (verify the route and API calls
used by the installed version)\
**OWASP Top 10 (2021):** A01 --- Broken Access Control\
**Validation status:** Not yet validated in this assessment\
**Provisional severity:** High if a non-administrator can access
privileged administrative data or perform administrative actions. Lower
severity may apply if only a client-side page shell is visible and
server-side APIs remain protected.

### Description

A client-side route being visible is not, by itself, proof of broken
access control. The security test must determine whether a
non-administrator can retrieve protected administrative data or execute
a privileged action through the server API.

### Controlled reproduction

1.  Sign in using a normal test account that you own.
2.  Navigate to `http://localhost:3000/administration`.
3.  Record what the page displays.
4.  Use the browser Network panel to identify the API requests made by
    the page.
5.  Replay only the relevant read-only request while authenticated as
    the normal test account.
6.  Check whether the server returns protected administrative data or
    denies access.

Example route check:

``` bash
curl -i 'http://localhost:3000/administration'
```

This checks route behaviour only. It does not prove access to
administrative data. The API request and its actual response are
required for validation.

**Successful validation indicator:** A normal user receives protected
administrative data or successfully performs a privileged operation. A
rendered page shell, JavaScript bundle, or generic `200` response alone
is not sufficient.

### Evidence to capture

-   Screenshot showing the normal test account's identity/role.
-   Screenshot of the administrative page or denial.
-   Exact API request and response from the Network panel.
-   Evidence of the server-side authorization result, with secrets
    redacted.

### Impact

If a normal user can access administrative data or functions, the impact
may include unauthorized disclosure or modification of business records
and administrative settings. State only the impact demonstrated by the
test.

### Remediation

-   Enforce role-based authorization on the server for every
    administrative API.
-   Deny access by default and grant only the permissions required for
    each role.
-   Do not rely on hidden menu items or client-side route guards as
    security controls.
-   Verify role and permission claims from a trusted, validated
    server-side identity.
-   Add automated tests for anonymous, ordinary-user, and administrator
    access to each privileged endpoint.

------------------------------------------------------------------------

## 8. Attack-Chain Analysis

**Chain status: Not demonstrated.**

The three candidate weaknesses must be validated independently before
any chain can be claimed. A possible relationship to investigate is:

1.  If Finding 1 permits login bypass, record exactly which account and
    role the server authenticates.
2.  If the resulting identity is a normal user, test whether Finding 2
    permits access to a different test user's basket.
3.  Separately, test whether the same identity can access protected
    administrative APIs under Finding 3.

These steps do **not** automatically form a valid chain. In particular,
a basket IDOR does not necessarily enable administrative access. The
final report may claim a chain only if the evidence shows that step N
enabled or materially assisted step N+1. Otherwise, report the findings
as separate vulnerabilities and state that chaining was not established.

### Chain evidence table

  -----------------------------------------------------------------------------------
  Step                    Required proof          Evidence file
  ----------------------- ----------------------- -----------------------------------
  1                       Login bypass and        `evidence/finding-1-response.txt`
                          returned identity/role  

  2                       Cross-account basket    `evidence/finding-2-response.txt`
                          data returned to the    
                          first account           

  3                       Normal user's request   `evidence/finding-3-response.txt`
                          returns protected admin 
                          data/action             
  -----------------------------------------------------------------------------------

Do not describe account takeover, administrator compromise, or data
exfiltration unless those outcomes were explicitly and safely
demonstrated.

------------------------------------------------------------------------

## 9. Severity and Risk Rating

The provisional ratings above are triage estimates, not final CVSS
scores. Before submission, calculate CVSS v3.1 using the actual attack
vector, attack complexity, privileges required, user interaction, scope,
and confidentiality/integrity/availability impact. Include the full
vector and explain the selected metrics.

  -----------------------------------------------------------------------
  Finding                 Provisional rating      Evidence needed for
                                                  final rating
  ----------------------- ----------------------- -----------------------
  SQL injection login     High if bypass          Account/role reached
  test                    confirmed               and impact

  Basket IDOR test        Medium--High if         Data exposed and
                          cross-account access    whether modification is
                          confirmed               possible

  Administrative          High if privileged API  Exact protected
  authorization test      access confirmed        data/action and role
                                                  required
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 10. Remediation Priority

1.  Fix any confirmed authentication bypass using parameterized database
    queries and regression tests.
2.  Enforce object ownership checks for every basket operation.
3.  Enforce server-side role and permission checks for administrative
    endpoints.
4.  Review logs for suspicious authentication and authorization
    failures.
5.  Retest each finding after fixes and retain before/after evidence.

## 11. Conclusion

The local Juice Shop lab was deployed and the homepage was accessed.
This report defines reproducible validation procedures for three
relevant challenge areas. However, the available project record does not
yet contain successful vulnerability responses or finding screenshots.
The assessment therefore remains incomplete until the procedures are
executed, the results are recorded, and the chain status is determined
from evidence.

## 12. AI Usage Disclosure

ChatGPT was used to help plan the assessment, explain OWASP
vulnerability classes, draft controlled test requests, structure the
report, and develop remediation recommendations. The tester must
personally execute the requests, verify the responses, capture
screenshots, and ensure that every reported result accurately reflects
the local lab.

------------------------------------------------------------------------

## Evidence and Submission Checklist

-   [ ] Confirm target is `http://localhost:3000`.
-   [ ] Save the homepage/availability screenshot.
-   [ ] Run Finding 1 test and save actual request, response, and
    screenshot.
-   [ ] Run Finding 2 test using two test accounts and save both
    requests/responses.
-   [ ] Run Finding 3 test using a normal test account and save the
    protected API response or denial.
-   [ ] Record exact application version and date of testing.
-   [ ] Calculate final severity/CVSS from verified impact.
-   [ ] Demonstrate a real chain, or explicitly state that chaining was
    not established.
-   [ ] Remove credentials, session tokens, and personal data from
    public evidence.
-   [ ] Commit report and evidence to the GitHub repository.
-   [ ] Update this report so it contains only results actually
    observed.
