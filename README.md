# Automation & QA Developer Take-Home Skills Assessment
### Candidate: Asritha
This repository contains the complete implementation, deliverables, and architecture documentation for the Automation & QA Developer Take-Home Skills Assessment.

---

## 📂 Repository Structure
* **`Task1_QA_Report_Asritha.pdf`**: The professionally formatted, executive-ready PDF report covering 6 structural web app vulnerabilities and a deep-dive Root-Cause Analysis (RCA).
* **`Task2_Workflow_Asritha.json`**: The complete, production-ready n8n morning brief data integration workflow.
* **`Bonus_UptimeMonitor_Asritha.json`**: The enterprise-grade Uptime Monitoring workflow with retry logic and response-time tracking.
* **`generate_pdf.py`**: The underlying Python ReportLab compiler script used to dynamically generate the styled PDF report.
* **`README.md`**: This technical documentation and presentation guide.

---

## 🛡️ Task 1 — QA & Debug Report Summary
An exhaustive QA audit was performed on the **RealWorld Conduit Web Application** architecture. The analysis uncovered several critical issues which were compiled into a structured PDF report:
1. **Critical (Security)**: Stored Cross-Site Scripting (XSS) in Markdown article rendering.
2. **High (Session)**: Broken local state-handling upon JWT session expiration (causing unhandled 401s and frozen actions).
3. **High (Data Integrity)**: Indefinite client-side spinner/white screen on unhandled Slug Collision duplicate titles.
4. **Medium (Validation)**: Complete client-side validation bypass on registration (submitting raw invalid controls to API).
5. **Medium (Performance)**: High latency (2.8 seconds) on Feed Load due to severe N+1 Database queries.
6. **Low (Accessibility)**: Missing keyboard tabindex/roles and focus traps on feed toggle elements.

### 📝 Root-Cause Analysis (RCA) Highlights: Stored XSS in Article Renderer
The Markdown parser accepts HTML strings from the backend and injects them directly into the active Document Object Model (DOM) using a dangerous pattern equivalent to `element.innerHTML` without a sanitization filter. By submitting a payload such as `<img src="x" onerror="alert(document.cookie)">`, the Javascript execution engine compiles the handler on all reader sessions. The fix entails running the markdown engine output through **DOMPurify.sanitize()** and establishing a strict server-side **Content Security Policy (CSP)**.

---

## 🔗 Task 2 — n8n API Integration Workflow
The morning brief workflow automates high-value content curation and corporate account tracking.

```mermaid
graph TD
    Trigger[Schedule Trigger OR Webhook] --> Fetch[GET JSONPlaceholder /posts]
    Fetch --> Code[JS Code: Sort & Filter Top 5]
    Code --> Enrich[GET /users/:userId]
    Enrich --> IF{Company Name Length > 15?}
    IF -- Yes --> DiscordPremium[Discord HTTP Request: Premium Alert]
    IF -- No --> DiscordStandard[Discord HTTP Request: Standard Brief]
    
    GlobalError[Error Trigger] --> DiscordError[Discord HTTP Request: Emergency Alarm]
```

### ⚙️ Workflow Details:
1. **Triggering**: Uses a dual-trigger architecture. It is scheduled to run every 1 hour, but also exposes a Webhook trigger (`/webhook/morning-brief`) which responds to external POST requests for immediate execution testing.
2. **APIs Utilized**:
   * **JSONPlaceholder (`/posts`)**: Fetches routine user-generated feeds.
   * **JSONPlaceholder (`/users/{userId}`)**: Enriches data by fetching author demographics (Name, Company, Address, Contact details) dynamically mapped via the parent object's `userId`.
3. **Reshaping (JavaScript Code Node)**:
   * Sorts the collection dynamically by the character length of the article title (descending), putting the most "descriptive" articles at the top.
   * Standardizes error outputs and filters the top 5 records.
4. **Enrichment & Conditional Logic (IF Node)**:
   * Routes the dataset based on whether the author's company name is greater than 15 characters (e.g. corporate enterprise accounts vs standard entities).
5. **Credentials Management**:
   * Utilizes the **n8n Credentials Store** (Header/Generic Credentials mapping `discordWebhookUrl`) to pull webhook strings. Absolutely no keys are hardcoded in the codebase.
6. **Error Mitigation (Global Fault Tolerance)**:
   * The fetch nodes are configured with `"onError": "continueRegularInfo"`.
   * A **Global Error Trigger** watches the entire active pipeline. If any API is unreachable, it halts execution and fires an emergency card to the Discord notification panel containing the exact node name, error class, and active Execution ID for immediate triage.

---

## 📈 Bonus Task — Uptime Monitor
The Uptime Monitor maintains an active 5-minute heartbeat ping against the target application (`https://demo.realworld.io`).

```mermaid
graph TD
    Start[Every 5 Mins] --> Ping1[HTTP GET: Ping Web App]
    Ping1 --> Analyze[Code Node: Status & Latency Analysis]
    Analyze --> Gateway1{Is status 200 OK?}
    Gateway1 -- Yes --> Success[Terminates Gracefully]
    Gateway1 -- No --> Wait[Wait 10 Seconds Debouncer]
    Wait --> Ping2[HTTP GET: Double-Check Ping]
    Ping2 --> Gateway2{Is Still Down?}
    Gateway2 -- Yes --> Alert[Discord Down Notification]
    Gateway2 -- No --> Success
```

### ⚙️ Resilience Mechanics:
1. **Debounce / Anti-Flapping Delay**: If the primary heartbeat yields a non-200 code or times out, the workflow enters a 10-second sleep state.
2. **Double-Check Ping**: After sleeping, it triggers a secondary HTTP GET request to verify if it was a temporary packet drop or local load balancer scaling issue.
3. **Detailed Alerting**: If both fail, it broadcasts a Discord webhook detailing: target URL, initial and secondary status failure, current latency, and the event timestamp.

---

## 🎥 Loom Video Presentation Script & Talking Points
*Use these structure points to deliver a flawless, high-impact Loom recording that demonstrates your senior developer mindset:*

### 1. Introduction (0:00 - 0:45)
> "Hi team, my name is Asritha, and today I will walk you through my implementation for the Automation & QA Developer assessment. As a veteran in QA Automation, I approached these challenges prioritizing security, robust data validation, clean API orchestration, and comprehensive error resilience."

### 2. Task 1 — QA & Vulnerability Audit (0:45 - 2:00)
* **Show the PDF**: Scroll through `Task1_QA_Report_Asritha.pdf`.
* **Talk Track**: 
  > "For the web application QA phase, I audited the RealWorld Conduit app. I identified six distinct issues. Two critical ones are a stored XSS security vulnerability inside the Markdown article parser, and session desynchronization due to broken handling of expired JWTs. 
  > I’ve provided a thorough Root-Cause Analysis for the XSS defect in Section 3 of the PDF. By injecting unescaped tags directly into the DOM using an innerHTML-equivalent pattern, attackers can hijack user JWTs. The resolution involves wrapping the parser's output with DOMPurify on the client side, ensuring safe frontend data bindings, and establishing a strict server-side Content Security Policy."

### 3. Task 2 — n8n Data Integration Workflow (2:00 - 3:45)
* **Show the n8n Canvas Structure** (refer to JSON):
* **Talk Track**: 
  > "For Task 2, I constructed an automated morning brief data integration workflow in n8n. It leverages a dual-trigger structure: it can run automatically every hour or be invoked via an external POST webhook trigger. 
  > The workflow calls the JSONPlaceholder API to retrieve posts, uses a JavaScript Code node to dynamically sort them by descriptive title length, and keeps only the top five. 
  > Next, it enriches the data by calling a secondary endpoint to fetch detailed user metadata. I implemented an IF condition node checking the company name length to isolate enterprise corporate entities from standard users, routing them to custom Discord embeds.
  > Under credentials management, the Webhook URLs are mapped securely to n8n's Credentials Store. For error handling, if an API call fails, the global Error Trigger intercepts the failure and posts an emergency notification card with the exact failed node name, error logs, and execution ID."

### 4. Bonus Task — Uptime Monitor (3:45 - 4:30)
* **Show the Uptime Monitor Structure**:
* **Talk Track**: 
  > "Finally, I implemented the optional Uptime Monitor. Scheduled to run every five minutes, it pings the web application. To prevent false alerts due to transient network spikes, it incorporates an anti-flapping design: upon primary failure, it pauses for ten seconds, executes a secondary double-check ping, and only broadcasts a critical alert if the target remains offline. 
  > Thank you so much for your time, and I look forward to discussing how we can scale your automation and testing infrastructure!"

---

## 🚀 How to Run locally

### Pre-requisites
Make sure you have Node.js and npm installed.

### Step 1: Clone and Setup Workspace
```bash
# Verify files in the directory
ls -la
```

### Step 2: Start n8n Local Server
```bash
# Start your local self-hosted n8n instance
npx n8n start
```
Once n8n starts:
1. Open your browser and navigate to `http://localhost:5678`.
2. Navigate to **Workflows > Import from File** and select `Task2_Workflow_Asritha.json` or `Bonus_UptimeMonitor_Asritha.json`.
3. In n8n, configure a generic Header auth credential for the Discord webhook (set value of parameter to your Discord Webhook URL) and activate the workflows!
