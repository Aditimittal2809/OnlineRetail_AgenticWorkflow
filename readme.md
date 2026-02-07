# Agentic AI Workflow: Natural Language to MySQL Query Agent

This project implements an **Agentic AI workflow** that allows users to query a MySQL database using **natural language**. The system leverages an LLM-driven agent orchestrated through **n8n** to interpret user intent, generate safe SQL queries, and return human-readable results.

The workflow is adapted from the **agent template provided in the course syllabus** and customized to operate on the **UCI Online Retail dataset**, satisfying all requirements for an Agentic AI system, including reasoning, tool use, and safety constraints.

---

## What is n8n?

**n8n** (pronounced *n-eight-n*) is a source-available workflow automation platform that enables users to build integrations using a visual, node-based interface.

It supports:
- No-code / low-code workflow creation  
- Database integrations (MySQL, PostgreSQL, etc.)  
- AI-powered agents and tools  
- Webhooks and API orchestration  

In this project, n8n acts as the **agent runtime**, coordinating reasoning and database access while enforcing strict safety rules.

---

## Agent Capabilities

The AI agent:
- Accepts questions in plain English  
- Determines whether a database query is required  
- Generates safe, read-only SQL queries  
- Executes queries against MySQL when needed  
- Returns concise, human-readable answers  

All database access is **read-only**, and the agent is prevented from modifying data under any circumstances.

---

## High-Level Architecture

- MySQL runs locally on the host machine (macOS)
- n8n runs inside a Docker container
- Docker connects to MySQL using `host.docker.internal`
- A dedicated MySQL user is created for the agent
- Database access is restricted to SELECT-only operations

---

## Prerequisites

- Docker Desktop  
- MySQL Community Server  
- DBeaver (or any SQL client)  
- Python 3 (optional, for dataset preprocessing)

---

## Step-by-Step Setup

## Step 1: Run n8n Using Docker

```bash
docker volume create n8n_data
```

```bash
docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -e GENERIC_TIMEZONE="America/New_York" \
  -e TZ="America/New_York" \
  -e N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS=true \
  -e N8N_RUNNERS_ENABLED=true \
  -v n8n_data:/home/node/.n8n \
  docker.n8n.io/n8nio/n8n
```

Access the UI:
```
http://localhost:5678
```

---

## Step 2: Install and Verify MySQL

```bash
mysql -u root -p
```

(Optional):
```bash
export PATH="/usr/local/mysql/bin:$PATH"
```

---

## Step 3: Dataset Preparation (Online Retail)

```bash
(head -n 1 retail_2009_2010.csv && \
 tail -n +2 retail_2009_2010.csv && \
 tail -n +2 retail_2010_2011.csv) > online_retail_all.csv
```

---

## Step 4: Create Database and Table

```sql
CREATE DATABASE retail_db
CHARACTER SET utf8mb4
COLLATE utf8mb4_unicode_ci;
```

```sql
USE retail_db;

CREATE TABLE online_retail (
  id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  invoice_no VARCHAR(20),
  stock_code VARCHAR(20),
  description VARCHAR(255),
  quantity INT,
  invoice_ts VARCHAR(20),
  unit_price DECIMAL(10,2),
  customer_id INT,
  country VARCHAR(100)
);
```

---

## Step 5: Import Data

```sql
SELECT COUNT(*) FROM online_retail;
```

---

## Step 6: MySQL User and Docker Networking

```sql
CREATE USER 'agent_user'@'%' IDENTIFIED BY 'StrongPassword123!';
GRANT SELECT ON retail_db.* TO 'agent_user'@'%';
FLUSH PRIVILEGES;
```

---

## Step 7: Configure MySQL Credentials in n8n

| Field     | Value                |
|----------|----------------------|
| Host     | host.docker.internal |
| Port     | 3306                 |
| Database | retail_db            |
| User     | agent_user           |
| Password | StrongPassword123!   |
| SSL      | Off                  |

---

## Webhook Endpoint

```
http://localhost:5678/webhook/<your-webhook-id>/chat
```

---

## Final Outcome
![Workflow Diagram](Workflow_image.png)

You now have a fully functional **Agentic AI-powered MySQL Query Assistant**.
