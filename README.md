# Backend, System Design & Production Readiness — Simple One-Line Explanations

## Table of Contents

| # | Section | Topics |
|---|---|---|
| 1 | [Infrastructure & API Fundamentals](#1-infrastructure--api-fundamentals) | 1–14 |
| 2 | [Database & Data Management](#2-database--data-management) | 15–24 |
| 3 | [Performance & Scalability](#3-performance--scalability) | 25–35 |
| 4 | [Reliability, Observability & Distributed Systems](#4-reliability-observability--distributed-systems) | 36–51 |
| 5 | [Security & Application Protection](#5-security--application-protection) | 52–87 |
| 6 | [DevOps & Deployment](#6-devops--deployment) | 88–95 |
| 7 | [Testing & Debugging](#7-testing--debugging) | 96–102 |
| 8 | [Application Engineering & Best Practices](#8-application-engineering--best-practices) | 103–107 |
| – | [Suggested learning order](#suggested-learning-order) | |

---

## 1. Infrastructure & API Fundamentals

1. **Load Balancing** – Like many billing counters at a supermarket: requests are shared across several servers so none gets overloaded.
2. **Rate Limiting** – A limit on how many requests someone can make per minute (e.g. 5 login tries), to stop spam and attacks.
3. **Environment Variables** – Settings like the database URL kept outside the code, so the same code works on your laptop and on the live server.
4. **Secrets Management** – Keeping passwords and API keys in a safe locker (AWS Secrets Manager, Vault), never written inside the code or GitHub.
5. **Input Validation** – Checking that what users send makes sense (valid email, age is a number) before using it.
6. **HTTP Status Codes** – The server's short reply about how a request went: 200 OK, 404 not found, 401 not logged in, 429 too many requests, 500 server broke.
7. **Error Handling** – When something fails, the app catches it and shows a clear message instead of crashing.
8. **Reverse Proxies** – A receptionist server (like Nginx) that takes every request first and passes it to the right app behind it.
9. **API Gateways** – One main entrance for all your APIs that checks login, limits traffic and sends each request to the right service.
10. **HTTPS / TLS** – Locks the conversation between browser and server so nobody in between can read or change it (the padlock in the address bar).
11. **API Versioning** – Keeping `/v1` working while you build `/v2`, so old apps don't break when the API changes.
12. **API Documentation** – A user manual for your API: what each endpoint does, what to send and what you get back (Swagger/OpenAPI).
13. **Webhooks** – "Don't call us, we'll call you": another service hits your URL when something happens, like Razorpay telling you a payment succeeded.
14. **API Keys** – A secret code an app sends with each request to prove which app is calling.

[↑ Back to top](#table-of-contents)

## 2. Database & Data Management

15. **Database Indexing** – Like the index at the back of a book: the database jumps straight to the rows you want instead of reading every row.
16. **Database Migrations** – Step-by-step, saved scripts that change your tables, so every environment's database has the same structure.
17. **Backups** – Saved copies of your data so you can get it back after a mistake or crash; test restoring them, or they may not work when needed.
18. **Connection Pooling** – Keeping a few database connections open and reusing them, instead of opening a new one for every request (which is slow).
19. **Database Normalization** – Storing each piece of information in one place only, so you never have two different versions of the same data.
20. **Soft Deletes** – Marking a row as "deleted" instead of really deleting it, so it can be recovered later.
21. **Read Replicas** – Copies of the main database that only answer read queries, so the main one has less work.
22. **Cache Invalidation** – Clearing or updating cached data when the real data changes, so users don't see old information.
23. **Data Validation on the Server** – Always checking data again on the backend, because anyone can skip the checks in the browser.
24. **Data Privacy (GDPR)** – Rules for handling personal data properly: ask for consent, keep it safe and delete it when asked (in India, the DPDP Act).

[↑ Back to top](#table-of-contents)

## 3. Performance & Scalability

25. **Caching** – Keeping frequently used data in fast memory (Redis) so you don't ask the database the same question again and again.
26. **CDNs** – Servers around the world that keep copies of your images and files, so users download from the nearest one.
27. **Timeouts** – Giving up after a fixed wait (e.g. 5 seconds) instead of waiting forever for a slow service.
28. **Exponential Backoff** – When retrying a failed request, waiting longer each time (1 s, 2 s, 4 s, 8 s) so you don't overwhelm a struggling server.
29. **Idempotency** – Doing the same request twice gives the same result as once, so a double-clicked "Pay" button charges only once.
30. **Circuit Breakers** – Like a home fuse: if a service keeps failing, stop calling it for a while, then test it carefully before using it again.
31. **Horizontal vs Vertical Scaling** – Horizontal means adding more servers; vertical means making one server bigger.
32. **Stateless Services** – Servers that don't remember users between requests, so any server can answer any request and adding servers is easy.
33. **Performance Budgets** – Speed limits you set and don't cross, like "page loads in under 2 seconds" or "JavaScript under 200 KB."
34. **Memory Leaks** – The app keeps holding memory it no longer needs, so it slowly uses more and more until it slows down or crashes.
35. **Cost Monitoring** – Watching your cloud, database and AI API bills so spending doesn't surprise you.

[↑ Back to top](#table-of-contents)

## 4. Reliability, Observability & Distributed Systems

36. **Message Queues** – A waiting line for tasks: one part of the app drops a message, and another picks it up when it's ready (RabbitMQ, Kafka, SQS).
37. **Background Jobs** – Doing slow work (sending emails, making reports) behind the scenes so the user doesn't wait.
38. **Cron Jobs** – Tasks that run automatically at set times, like a backup every night at 2 AM.
39. **Race Conditions** – A bug when two things happen at the same moment and the result depends on which finishes first, like two people buying the last ticket.
40. **Concurrency** – Handling many things in overlapping time, like one waiter serving several tables.
41. **Async / Await** – Letting the code wait for slow things (API calls, database) without freezing everything else.
42. **Health Checks** – A simple URL like `/health` that tells the load balancer "I'm alive and working."
43. **Graceful Shutdown** – When the app stops, it first finishes the requests it's handling, then closes connections cleanly.
44. **Disaster Recovery** – A tested plan to bring the system and data back after a major failure, such as a whole data center going down.
45. **Distributed Tracing** – Following one request as it travels through many services to see where it got slow or failed.
46. **Uptime Monitoring** – An outside service that checks your site every minute and alerts you if it goes down.
47. **Alerting** – Automatically messaging the team (Slack, email, phone) when something goes wrong.
48. **Logging** – A diary of what the app did and what went wrong, for investigating problems later.
49. **Monitoring** – Live dashboards of your app's health: CPU, memory, speed and error rate.
50. **Structured Logging** – Writing logs as neat JSON fields (time, user, error) so they're easy to search, not messy sentences.
51. **Error Tracking** – A tool (like Sentry) that collects every crash in production with full details so you can fix it.

[↑ Back to top](#table-of-contents)

## 5. Security & Application Protection

52. **Authentication** – Checking *who you are*, for example by logging in with email and password.
53. **Authorization** – Checking *what you're allowed to do*, for example only admins can delete users.
54. **Session Management** – How the app remembers you're logged in across pages, and safely logs you out.
55. **Two-Factor Authentication (2FA)** – Login needs a second proof besides the password, like an OTP on your phone.
56. **SQL Injection** – A hacker types database commands into a form field; prevented by never building SQL from raw user input.
57. **XSS (Cross-Site Scripting)** – A hacker sneaks JavaScript into your page that runs in other users' browsers; prevented by escaping user content.
58. **CSRF** – A malicious site makes your logged-in browser send a request you didn't intend; prevented with CSRF tokens and SameSite cookies.
59. **Dependency Vulnerabilities** – Security holes in packages you installed from npm or pip; fix them by updating (`npm audit`, Dependabot).
60. **Principle of Least Privilege** – Give every user and service only the access it really needs, nothing extra.
61. **File Upload Security** – Checking type, size and content of uploaded files so nobody can upload a virus or a script.
62. **Content Security Policy (CSP)** – A rule list that tells the browser which sites your page may load scripts from, blocking injected ones.
63. **Security Headers** – Extra HTTP headers that switch on the browser's built-in protections.
64. **Clickjacking** – Your site is hidden inside an invisible frame so users click something they didn't mean to; blocked with headers.
65. **SSRF** – Tricking your server into calling internal URLs it shouldn't; prevented by allowing only approved destinations.
66. **Open Redirects** – An attacker uses your site's redirect link to send users to a fake site; only redirect to known pages.
67. **Path Traversal** – Using `../` in a file name to read files outside the allowed folder.
68. **Command Injection** – User input gets run as a system command on your server; never pass user input straight to the shell.
69. **Mass Assignment** – Saving every field a user sends, so they can sneak in `isAdmin: true`; only accept the fields you expect.
70. **IDOR** – Changing an ID in the URL (`/orders/124` to `/orders/125`) shows someone else's data because the server didn't check ownership.
71. **Brute Force Protection** – Stopping attackers from trying thousands of passwords, by slowing or blocking repeated attempts.
72. **Account Lockout** – Locking an account for a while after too many wrong passwords.
73. **Password Reset Flows** – A safe "forgot password" process using a one-time link that expires quickly.
74. **Magic Links** – Logging in by clicking a one-time link sent to your email, with no password.
75. **Passkeys** – Logging in with your fingerprint or Face ID instead of a password; very hard to phish.
76. **Single Sign-On (SSO)** – Log in once (with Google or your company account) and get into many apps.
77. **Role-Based Access Control (RBAC)** – Permissions are given to roles (admin, editor, viewer), and users get a role.
78. **Row-Level Security** – The database itself only shows each user the rows they're allowed to see.
79. **Token Expiration and Refresh** – Login tokens expire quickly, and a refresh token quietly gets a new one, so a stolen token is useful only briefly.
80. **Cookie Flags (HttpOnly, Secure, SameSite)** – HttpOnly hides the cookie from JavaScript, Secure sends it only over HTTPS, and SameSite stops other sites from using it.
81. **Secret Rotation** – Changing passwords and API keys regularly so a leaked one soon stops working.
82. **Audit Logs** – A permanent record of who did what and when, like logins, permission changes and deletions.
83. **Encryption at Rest** – Stored data is scrambled, so a stolen disk or backup is unreadable.
84. **Encryption in Transit** – Data is scrambled while travelling between computers (HTTPS).
85. **Hashing vs Encryption** – Hashing is one-way and can't be reversed (used for passwords); encryption can be unlocked with a key.
86. **Salting** – Adding a random extra value to each password before hashing, so two users with the same password get different hashes.
87. **Penetration Testing** – Hiring ethical hackers to attack your app and find weak spots before real hackers do.

[↑ Back to top](#table-of-contents)

## 6. DevOps & Deployment

88. **Docker** – Packs your app with everything it needs into a container, so it runs the same on every computer.
89. **CI/CD** – Every time you push code, it's automatically tested, built and deployed (GitHub Actions, Jenkins).
90. **Feature Flags** – On/off switches for features, so you can enable something for some users without redeploying.
91. **Staging Environments** – A copy of the live site where you test changes before real users see them.
92. **Infrastructure as Code** – Writing your servers and databases as code files (Terraform), so you can recreate them anytime.
93. **Code Review** – A teammate checks your code for bugs and problems before it's merged.
94. **Branching Strategies** – Team rules for using Git branches, like feature branches merged into main.
95. **Semantic Versioning** – Version numbers like 2.4.1: the first changes for breaking updates, the second for new features, the last for bug fixes.

[↑ Back to top](#table-of-contents)

## 7. Testing & Debugging

96. **Automated Testing** – Code that tests your code automatically, so bugs are caught before release.
97. **Unit vs Integration vs End-to-End Tests** – Unit tests one small function, integration tests parts working together, end-to-end tests a whole user journey like signup to checkout.
98. **Load Testing** – Pretending thousands of users arrive at once to see when your app slows down or breaks.
99. **Debugging** – Finding why something is broken step by step, using logs, breakpoints and reproducing the issue.
100. **Profiling** – Measuring exactly which part of your code is slow or uses too much memory.
101. **Reading Error Messages** – Actually reading the error and stack trace to find the file and line, instead of guessing.
102. **Reading Documentation** – Checking the official docs first to see how a tool really works.

[↑ Back to top](#table-of-contents)

## 8. Application Engineering & Best Practices

103. **Time Zones** – Save all times in UTC and convert to the user's local time only when showing them.
104. **Character Encoding** – How text is stored as bytes; use UTF-8 everywhere so Hindi, Telugu and emoji display correctly.
105. **Accessibility** – Making your app usable by everyone, including people using screen readers or only a keyboard.
106. **Mobile Responsiveness** – Your layout adjusts nicely to phones, tablets and laptops.
107. **Technical Debt** – Shortcuts taken today that make future changes slower and harder, like borrowing that you repay with interest.

[↑ Back to top](#table-of-contents)

---

## Suggested learning order

| Level | Focus | Sections |
|---|---|---|
| 1 | Foundation | 1, 2 (APIs, HTTP, databases) |
| 2 | Intermediate | 5, 7 (security, testing) |
| 3 | Advanced | 3, 6 (performance, Docker, CI/CD) |
| 4 | System design | 4, 8 (reliability, architecture) |

[↑ Back to top](#table-of-contents)
