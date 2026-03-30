# Datologist User Guide

## Getting Started

### Connecting Your Database

1. Go to **Sources** and click **Add Source**
2. Choose your database type (PostgreSQL, MySQL, or MSSQL)
3. Enter your connection details:
   - **Connection Name** — A friendly name like "Production Analytics" or "CRM Database"
   - **Host** and **Port** — Your database server address
   - **Database Name** — Leave empty to browse all databases on the server
   - **Username** and **Password** — Read-only credentials recommended
   - **Use SSL** — Enable for cloud-hosted databases
   - **SSH Tunnel** — For databases behind a firewall or bastion host
4. Click **Save** — Datologist will automatically sync your schema

> **Security note:** Your credentials are encrypted with AES-256-GCM and stored server-side. Datologist only runs SELECT queries — it cannot modify your data.

### Selecting Tables

After connecting, you can choose which tables Datologist can access:

- Click **Select** on your source card to pick specific tables
- This is useful when your database has many tables but you only need a few
- Restricting tables also helps the AI give more focused answers

---

## Asking Questions

### How to Get Great Answers

The quality of Datologist's responses depends on how you phrase your questions. Here are best practices:

#### Be Specific

| Instead of... | Try... |
|--------------|--------|
| "Show me sales data" | "What were total sales by month for the last 6 months?" |
| "Customer info" | "How many active customers do we have, broken down by country?" |
| "Revenue" | "What is our average revenue per order this quarter compared to last?" |

#### Include Context

- **Time ranges:** "...in the last 30 days" or "...between January and March 2026"
- **Grouping:** "...broken down by region" or "...per product category"
- **Metrics:** "...average order value" or "...total count of unique customers"
- **Filters:** "...excluding test accounts" or "...only for premium users"

#### Use Follow-Up Questions

Datologist suggests follow-up questions after each answer. These are designed to help you dig deeper:

- Start broad: "What tables are available?"
- Then narrow: "Show me the top 10 customers by total spend"
- Then drill down: "What products does our top customer buy most?"

#### When the AI Asks for Clarification

Sometimes Datologist will ask you to clarify your question. This happens when:

- Your question could be interpreted multiple ways
- The database has terms that need context (e.g., "active" could mean different things)
- Multiple tables could answer your question

This is a good sign — it means the AI is being careful rather than guessing.

---

## Understanding Results

### Data Tables

Query results are shown as interactive tables. Key things to know:

- Results are limited to meaningful amounts (typically top 10-50 rows)
- Numbers are formatted with commas (1,234,567)
- Dates are shown in readable format (March 5, 2026)

### Charts and Visualizations

Datologist automatically creates charts when your data benefits from visualization:

- **Line charts** — Best for trends over time (monthly revenue, daily signups)
- **Bar charts** — Best for comparing categories (sales by region, top products)
- **Pie charts** — Best for proportions (market share, revenue split by channel)

You can also ask explicitly: "Show me a chart of monthly revenue for the last year."

---

## Semantic Model

A semantic model is an AI-generated "business dictionary" for your database. It describes what each table and column means in plain English.

### Why Use a Semantic Model?

Without a semantic model, the AI has to guess what columns like `amt`, `status`, or `cust_id` mean. With one:

- **Better answers** — The AI knows `amt` means "order total in USD"
- **Business language** — Responses use your terminology, not database jargon
- **Fewer mistakes** — The AI understands relationships between tables

### Generating a Semantic Model

1. Go to **Sources** and find your connected database
2. Click **Generate** next to "Semantic Model" (requires Pro plan or higher)
3. Wait for generation to complete (may take 1-2 minutes for large schemas)
4. Click **View** to review the generated model

### Editing Your Semantic Model

The AI does its best to infer business meaning, but you know your data best:

- Click the pencil icon next to any description to edit it
- Fix any incorrect descriptions (e.g., "user creation date" might actually be "subscription start date")
- Add context the AI couldn't infer (e.g., "status codes: 1=active, 2=suspended, 3=cancelled")
- Click **Save Changes** when done

Editing your semantic model directly improves the quality of future answers.

---

## Research Mode

Research Mode (Pro plan and above) performs deep, multi-step analysis of your data.

### When to Use Research Mode

Use standard mode for simple questions:
- "How many orders did we get last week?"
- "What are our top 5 products by revenue?"

Use Research Mode for complex analysis:
- "What are the key drivers of customer churn in our business?"
- "Analyze our pricing strategy — which products have the best margins and growth?"
- "Give me a complete customer segmentation analysis"

### How It Works

1. **Planning** — The AI breaks your question into 3-5 analytical steps
2. **Execution** — Each step runs targeted queries and builds on previous findings
3. **Synthesis** — A comprehensive report with key insights and recommendations

You'll see a progress indicator showing which step is being executed.

### Tips for Research Mode

- **Ask big questions** — Research Mode shines with questions that need multiple angles of analysis
- **Be patient** — A thorough analysis takes 1-3 minutes
- **Review the plan** — The AI shows its research plan before executing; this helps you understand the approach
- **Follow up** — After the report, switch back to standard mode to dig into specific findings

---

## Editing Messages

You can edit any message you've sent:

1. Hover over your message
2. Click the pencil icon
3. Edit your text
4. Press Enter to send (or Escape to cancel)

When you edit a message, all responses after it are removed and the AI answers your updated question fresh. This is useful when you want to rephrase a question without starting a new conversation.

---

## Saving Messages

Bookmark important answers for later:

1. Hover over an AI response
2. Click the bookmark icon
3. Find all saved messages at **Saved** in the sidebar

---

## Managing Your Account

### API Keys (Pro and above)

Pro, Supreme, and Team plan users can add their own API keys:

1. Go to **Settings > API Keys**
2. Click **Add Key** for Anthropic or OpenAI
3. Enter your API key — it's encrypted and stored securely

Using your own API key lets you:
- Access BYOK-only models
- Continue using Datologist beyond your token limit

### Token Usage

Your plan includes a monthly token allocation:

| Plan | Tokens/Month |
|------|-------------|
| Trial / Basic | 3M |
| Pro | 15M |
| Supreme | 30M |
| Pro Team | 45M (shared) |
| Supreme Team | 150M (shared) |

Check your usage in **Settings > Plan**. Token usage resets monthly.

### Teams

Team plans allow shared access to data sources:

- **Shared sources** — Team members can query databases connected by any team member
- **Table-level access** — Admins can restrict which tables each member can see
- **Usage tracking** — Monitor per-member token consumption
- **Per-member limits** — Optionally set individual token limits

---

## Tips for Best Results

1. **Start with schema exploration** — Ask "What tables are available?" or "Show me the schema" to understand your data first
2. **Generate a semantic model** — This single step dramatically improves answer quality
3. **Edit the semantic model** — Correct any descriptions the AI got wrong
4. **Use specific questions** — Include time ranges, groupings, and filters
5. **Follow the suggestions** — The AI suggests follow-up questions designed to deepen your analysis
6. **Use Research Mode for big questions** — Standard mode for quick lookups, Research Mode for comprehensive analysis
7. **Verify important results** — For critical business decisions, verify the SQL query the AI generated
8. **Select relevant tables** — If your database has many tables, select only the ones you need for faster, more focused answers
