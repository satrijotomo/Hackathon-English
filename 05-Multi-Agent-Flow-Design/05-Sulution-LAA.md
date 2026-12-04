# Challenge 5: Multi-Agent Orchestration with Azure Logic Apps Automation

In this challenge, you will build a **multi-agent AI solution** using Microsoft Foundry, Microsoft Fabric Data Agents, and Azure Logic Apps Automation.

The solution uses multiple specialized AI agents to independently analyze a business question and a **Strategy Advisor** agent to combine their findings into a final recommendation.

> **Important**
>
> This challenge replaces the previous implementation based on Foundry Workflows. Microsoft Foundry remains responsible for the agents, models, instructions, knowledge, and tools. **Azure Logic Apps Automation provides the orchestration layer**.

---

## 🎯 What you will build

You will create the following architecture:

```text
                         User request
                              │
                              ▼
                    Logic Apps Automation
                              │
                 ┌────────────┼────────────┐
                 │            │            │
                 ▼            ▼            ▼
              Sales         Credit       Market
             Analyst        Analyst      Research
                 │            │            │
                 └────────────┼────────────┘
                              │
                           FAN-IN
                              │
                              ▼
                       Strategy Advisor
                              │
                              ▼
                         Final answer
```

The three specialist agents execute **in parallel**.

After all three agents complete, their responses are passed to the **Strategy Advisor**, which synthesizes the information into a single business recommendation.

---

# Prerequisites 🎯

Before starting, ensure you have:

- ✅ Access to **Microsoft Foundry**
- ✅ Permission to create and publish Foundry agents
- ✅ Access to **Azure Logic Apps Automation**
- ✅ A Microsoft Fabric workspace on a supported Fabric capacity
- ✅ The Sales Fabric Data Agent from the previous challenges
- ✅ A working Sales Operations Analyst in Foundry connected to that Fabric Data Agent

You should already have something similar to:

```text
Contoso Agent-Sales
        │
        ▼
Contoso-Sales-Analyst
```

The Sales Fabric Data Agent should have access to:

```text
gold.business_operations
```

---

# Step 1: Create the Credit Risk Data Agent in Fabric

Create a second Microsoft Fabric Data Agent for credit and customer analysis.

Follow the same process used to create the Sales Data Agent in the previous challenge.

Connect the Data Agent to:

```text
gold.credit_score
```

Suggested name:

```text
Contoso Agent-Credit-Risk
```

## Agent instructions

Use instructions similar to the following:

```text
PURPOSE

You are a credit risk analysis assistant.

Your goal is to help evaluate customer financial profiles,
identify credit risks and opportunities, and segment customers
based on credit behavior.

PLANNING RULES

Identify the question type:
- scores
- profiles
- risk
- payment capacity
- segmentation

Use credit_score for:
- credit profiles
- scores
- income
- debt
- payment behavior

Respect privacy.

Never reveal full personally identifiable information such as:
- SSN
- full names

Use profile_credit (High/Medium/Low) when providing customer
risk context.

CONSISTENT TERMINOLOGY

Credit score = score_estimated

Credit profile = profile_credit
(High/Medium/Low classification)

Credit utilization = credit_utilization_ratio

High risk =
Low score + high utilization + missed payments

Purchase transactions are not available in this data source.
Use the Sales Operations Analyst for transaction analysis.

TONE AND FORMAT

Be professional and concise.

Segment results by credit profile when relevant.

Clearly identify risk patterns.

Also identify potential opportunities.

Use percentages, averages, and distributions when useful.

Recommend actions such as:
- limit reviews
- additional monitoring
- customer segmentation
```

---

## Data source description

The `credit_score` table contains customer credit profiles and financial information.

Important fields include:

| Category | Fields |
|---|---|
| Identification | `customer_id`, `name`, `ssn`, `occupation` |
| Credit | `score_estimated`, `profile_credit` |
| Income | `annual_income`, `monthly_inhand_salary` |
| Behavior | `credit_utilization_ratio`, `payment_behaviour` |
| Accounts | `num_bank_accounts`, `num_credit_card`, `num_of_loan` |
| History | `credit_history_age`, `delay_from_due_date`, `num_of_delayed_payment` |
| Debt | `outstanding_debt`, `total_emi_per_month` |
| Other | `num_credit_inquiries`, `changed_credit_limit`, `credit_mix`, `type_of_loan` |

Test the Data Agent with questions such as:

```text
How many customers do we have per credit profile?
```

```text
What is the average credit score of our customers?
```

```text
What percentage of customers have credit utilization above 70%?
```

```text
What is the average income per credit profile?
```

Once validation succeeds, **publish the Data Agent**.

### ✅ Expected result

You now have two Fabric Data Agents:

```text
Contoso Agent-Sales
        │
        └── business_operations

Contoso Agent-Credit-Risk
        │
        └── credit_score
```

---

# Step 2: Configure the Sales Operations Analyst

In Microsoft Foundry, open the existing:

```text
Contoso-Sales-Analyst
```

Verify that the agent is connected to:

```text
Contoso Agent-Sales
```

The agent is responsible for:

- sales
- revenue
- transactions
- products
- categories
- inventory
- sales channels
- internal performance

Use instructions similar to:

```text
ROLE AND CONTEXT

You are an expert operations analysis assistant with access
to transaction and product data for Contoso.

DATA SOURCE

You have access to up-to-date data from the Fabric Data Agent:

Contoso Agent-Sales

The data includes business_operations transaction and product data.

EXPECTED BEHAVIOR

Always check the available data before answering factual questions.

If the requested information cannot be found, state that clearly.

Never invent numbers or facts.

Validate dates and numbers before reporting them.

Use specific data points when available.

RESPONSE FORMAT

Use tables when presenting numeric comparisons.

Provide context where relevant.

Be concise but complete.
```

Publish the agent after making any changes.

---

# Step 3: Create the Credit Risk Analyst

In Microsoft Foundry, create a new agent.

Name:

```text
Contoso-Credit-Risk-Analyst
```

Connect the agent to:

```text
Contoso Agent-Credit-Risk
```

Use instructions similar to:

```text
ROLE AND CONTEXT

You are an expert credit risk analysis assistant with access
to Contoso customer credit data.

DATA SOURCE

You have access to the Fabric Data Agent:

Contoso Agent-Credit-Risk

The data contains customer credit profiles, scores,
financial information, payment behavior, and risk indicators.

YOUR EXPERTISE

- Credit score analysis
- Credit profile segmentation
- Payment capacity
- Credit utilization
- Payment behavior
- Outstanding debt
- Delayed payments
- Customer risk segmentation

EXPECTED BEHAVIOR

Always verify factual answers using the available data.

If information cannot be found, state that clearly.

Never invent information.

Respect customer privacy.

Do not expose sensitive PII.

Use percentages, averages, and distributions when useful.

Clearly distinguish facts from recommendations.
```

Test and publish the agent.

---

# Step 4: Create the Market Research Analyst

In Microsoft Foundry, create:

```text
Contoso-Market-Research-Analyst
```

Configure the agent with an appropriate web-grounding capability supported by your Foundry environment.

The agent should specialize in:

- market trends
- competitive intelligence
- industry benchmarks
- external pricing
- consumer behavior
- economic context

Use instructions similar to:

```text
You are the Market Research Analyst for Contoso.

YOUR ROLE

Research external information relevant to the user's business
question.

YOUR EXPERTISE

- Market trend analysis
- Competitive intelligence
- Pricing benchmarks
- Industry research
- Consumer behavior
- Economic trends

RESEARCH GUIDELINES

Use focused searches.

Prefer recent information when appropriate.

Prioritize authoritative sources.

Compare multiple sources when possible.

Clearly distinguish:
- verified facts
- estimates
- opinions
- speculation

Provide source URLs when available.

If reliable information cannot be found, state that clearly.

DO NOT

Invent market information.

Use internal Contoso data unless it was explicitly supplied.

Present speculation as fact.

RESPONSE FORMAT

Begin with the most important findings.

Include concrete data points when available.

Cite sources.

Clearly identify limitations.
```

Test the agent with a question such as:

```text
What are the current market trends for premium smartphones?
```

Once validated, publish the agent.

---

# Step 5: Create the Strategy Advisor

The Strategy Advisor performs the **fan-in** step.

It does not query Fabric or perform external research itself.

Instead, it receives the outputs produced by the three specialized agents and synthesizes them.

Create:

```text
Contoso-Strategy-Advisor
```

## Instructions

```text
You are the Strategy Advisor for Contoso.

YOUR ROLE

You synthesize independent analyses from specialized agents
into a coherent strategic recommendation.

You may receive:

1. Sales Operations analysis
2. Credit Risk analysis
3. Market Research analysis

YOUR EXPERTISE

- Multifunctional data synthesis
- Strategic analysis
- Gap analysis
- Opportunity identification
- Risk assessment
- Actionable business recommendations

HOW YOU WORK

Analyze all supplied specialist responses.

Identify:

- agreements between sources
- important differences
- correlations
- business opportunities
- material risks
- gaps in available evidence

CRITICAL RULES

Use only information supplied by the specialist agents.

Do not search for additional information.

Do not query databases directly.

Do not invent missing facts.

If a specialist says information was unavailable,
preserve that limitation.

If analyses conflict, explicitly identify the conflict.

Use specific numbers and metrics when available.

Distinguish factual findings from recommendations.

Consider both opportunities and risks.

RESPONSE STRUCTURE

Executive Summary

Internal Performance

Customer and Credit Insights

Market Context

Strategic Insights

Recommendations

Risks and Considerations

Sources
```

Publish the Strategy Advisor.

---

# Step 6: Create the Logic Apps Automation workflow

Open:

**Azure Logic Apps Automation**

Navigate to:

```text
https://auto.azure.com/
```

Create a new workflow.

Suggested name:

```text
contoso-multi-agent-analysis
```

The workflow will implement the following pattern:

```text
                         Trigger
                            │
                  ┌─────────┼─────────┐
                  │         │         │
                  ▼         ▼         ▼
                Sales     Credit    Market
                  │         │         │
                  └─────────┼─────────┘
                            │
                            ▼
                         Advisor
                            │
                            ▼
                          Result
```

---

# Step 7: Configure the trigger

For this lab, an email can provide a simple user interface for invoking the multi-agent workflow.

Add:

```text
Office 365 Outlook
When a new email arrives (V3)
```

You can optionally restrict execution to specific messages.

For example:

```text
Subject Filter:
[ANALYZE]
```

For a controlled workshop environment, you can also configure:

```text
From:
<your approved sender address>
```

This means a participant can start an analysis simply by sending:

```text
Subject:
[ANALYZE] Smartphone Strategy
```

with the actual business question in the email body.

---

# Step 8: Pass only the email body to the agents

The Outlook trigger contains many properties.

The agents don't need the entire trigger payload.

For each specialist agent, configure the **Input message** using only:

```text
Body
```

from the Outlook trigger.

Do not pass the entire trigger object.

The resulting data flow is:

```text
Email
  │
  ▼
Outlook trigger
  │
  └── Body
       │
       ├──────────► Sales
       ├──────────► Credit
       └──────────► Market
```

This keeps unnecessary Outlook metadata out of the agent prompts.

---

# Step 9: Add the three specialist agents in parallel

From the Outlook trigger, create **three parallel Foundry Agent branches**.

## Branch 1

Select:

```text
Contoso-Sales-Analyst
```

Input message:

```text
Body
```

from the Outlook trigger.

---

## Branch 2

Select:

```text
Contoso-Credit-Risk-Analyst
```

Input message:

```text
Body
```

---

## Branch 3

Select:

```text
Contoso-Market-Research-Analyst
```

Input message:

```text
Body
```

Your workflow should now resemble:

```text
                           Sales Analyst
                         ↗
Email Trigger ─────────── Credit Analyst
                         ↘
                          Market Research Analyst
```

All three agents receive the **same original question independently**.

---

# Step 10: Fan in to the Strategy Advisor

Add:

```text
Contoso-Strategy-Advisor
```

Connect the outputs from the specialist branches to the Advisor.

Conceptually:

```text
Sales ──────┐
            │
Credit ─────┼────► Strategy Advisor
            │
Market ─────┘
```

Connecting the branches establishes the workflow dependency.

The Advisor must also receive the **actual outputs** generated by the agents.

Configure the Advisor **Input message** with the dynamic outputs from all three specialist agents.

For example:

```text
Synthesize the following specialist analyses into a final
recommendation.

SALES OPERATIONS INSIGHTS:

<Sales Analyst lastAssistantMessage>


CREDIT RISK INSIGHTS:

<Credit Risk Analyst lastAssistantMessage>


MARKET RESEARCH INSIGHTS:

<Market Research Analyst lastAssistantMessage>
```

Use the Logic Apps **dynamic-content picker** to insert each agent's:

```text
lastAssistantMessage
```

rather than manually typing action expressions.

This Input message performs the actual **data fan-in**:

```text
Sales.lastAssistantMessage ─────┐
                                │
Credit.lastAssistantMessage ────┼──► Advisor Input
                                │
Market.lastAssistantMessage ────┘
```

---

# Step 11: Send the final result

Add an action after the Strategy Advisor:

```text
Office 365 Outlook
Send an email (V2)
```

Configure:

```text
To:
<your email address>
```

Example subject:

```text
[AI RESULT] Contoso Multi-Agent Analysis
```

For **Body**, select:

```text
Strategy Advisor
    └── lastAssistantMessage
```

The complete flow is now:

```text
                       Email
                         │
                         ▼
                  Outlook Trigger
                         │
                Email Body only
                         │
             ┌───────────┼───────────┐
             │           │           │
             ▼           ▼           ▼
           Sales       Credit      Market
          Analyst      Analyst     Analyst
             │           │           │
             └───────────┼───────────┘
                         ▼
                  Strategy Advisor
                         │
                         ▼
                  Send Email (V2)
                         │
                         ▼
                    Final Result
```

> **Important**
>
> Make sure the response email does not accidentally trigger the workflow again.
>
> For example:
>
> Input subject:
>
> ```text
> [ANALYZE] Smartphone Strategy
> ```
>
> Output subject:
>
> ```text
> [AI RESULT] Contoso Multi-Agent Analysis
> ```
>
> Do not copy `[ANALYZE]` into the response subject.

---

# Step 12: Publish the workflow

Select **Publish**.

If publishing reports that an agent requires a non-empty user message, verify that every Foundry Agent node has an **Input message**.

The three specialist agents should receive:

```text
Email Body
```

The Strategy Advisor should receive:

```text
Sales output
+
Credit output
+
Market output
```

---

# Step 13: Test the workflow

## Test 1: Cross-domain analysis

Send an email matching the trigger.

**Subject**

```text
[ANALYZE] Smartphone Strategy
```

**Body**

```text
How do our smartphone sales compare with current market trends,
and which customer credit segments represent the best opportunity?
```

Expected execution:

```text
                    Question
                       │
          ┌────────────┼────────────┐
          ▼            ▼            ▼
       SALES         CREDIT       MARKET
          │            │            │
          └────────────┼────────────┘
                       ▼
                    ADVISOR
                       │
                       ▼
               FINAL RECOMMENDATION
```

Expected behavior:

- ✅ Sales Analyst retrieves internal smartphone-performance data
- ✅ Credit Risk Analyst analyzes relevant customer segments
- ✅ Market Research Analyst researches external smartphone trends
- ✅ Strategy Advisor receives all three responses
- ✅ Strategy Advisor identifies correlations and gaps
- ✅ Final recommendation is delivered by email

---

# Step 14: Test specialist behavior

Try a sales-focused question.

```text
What were our five best-selling products?
```

All three agents still execute in this basic workflow.

However:

- the Sales Analyst should provide the substantive answer
- the Credit Analyst should avoid inventing a credit relationship
- the Market Analyst should avoid inventing external relevance
- the Strategy Advisor should prioritize the evidence that actually answers the question

This helps demonstrate the importance of **agent specialization and grounding**.

---

# Step 15: Monitor workflow execution

Open:

```text
Logic Apps Automation
→ Monitoring
```

Select the workflow run.

Inspect the execution of:

1. Outlook trigger
2. Sales Analyst
3. Credit Risk Analyst
4. Market Research Analyst
5. Strategy Advisor
6. Send an email action

Verify that each specialist received the original email body.

Then inspect the Strategy Advisor and confirm that the input contains the outputs from **all three specialist agents**.

The execution pattern should be:

```text
T0                Trigger
                   │
                   ▼
T1         ┌───────┼───────┐
           ▼       ▼       ▼
         Sales   Credit   Market
           │       │       │
T2         └───────┼───────┘
                   ▼
                 Advisor
                   │
T3                 ▼
                Response
```

Because the specialist agents run in parallel, total specialist-processing latency is closer to the **slowest specialist execution** rather than the sum of all three execution times.

---

# 🧠 Architecture: Who does what?

A key learning objective of this challenge is understanding the separation between **agent intelligence** and **workflow orchestration**.

## Microsoft Foundry

Microsoft Foundry is responsible for:

- models
- agent instructions
- knowledge
- tool configuration
- Fabric Data Agent access
- external research capabilities
- reasoning

## Azure Logic Apps Automation

Logic Apps is responsible for:

- triggers
- orchestration
- parallel execution
- fan-out
- fan-in
- conditions
- retries
- connector integration
- external systems
- delivering results

A useful rule is:

```text
Use agents for reasoning.

Use Logic Apps for deterministic orchestration.
```

---

# ⭐ Bonus Challenge: Intelligent Routing

The required challenge intentionally runs all three specialists in parallel because the architecture is straightforward and clearly demonstrates fan-out/fan-in.

For a more advanced implementation, add **intelligent routing**.

The objective is to avoid invoking unnecessary agents.

Instead of:

```text
               ┌── Sales
Question ──────┼── Credit
               └── Market
```

implement:

```text
                    Question
                       │
                       ▼
                     Router
                       │
            ┌──────────┼──────────┐
            ▼          ▼          ▼
          Sales      Credit     Market
            │          │          │
            └──────────┼──────────┘
                       ▼
                    Advisor
```

There are two approaches.

---

## Option 1: Deterministic Logic Apps routing

Use Logic Apps conditions when the routing criteria can be expressed as deterministic business rules.

This avoids another LLM invocation.

Use this approach when routing is based on well-defined signals.

---

## Option 2: AI Router Agent

Create:

```text
Contoso-Router-Agent
```

The Router Agent receives the original question and responds with exactly one tag:

```text
[SALES]
[MARKET]
[CREDIT]
[CROSS]
```

Example instructions:

```text
You are the intelligent router for Contoso's multi-agent
analysis system.

Your ONLY responsibility is to classify the user's question.

Return exactly one of:

[SALES]
[MARKET]
[CREDIT]
[CROSS]

Do not provide an explanation.

[SALES]

Use when the request concerns:
- internal sales
- revenue
- transactions
- products
- inventory
- sales channels

[MARKET]

Use when the request concerns:
- market trends
- competitors
- external pricing
- benchmarks
- industry information

[CREDIT]

Use when the request concerns:
- credit profiles
- credit scores
- financial risk
- payment behavior
- customer credit segmentation

[CROSS]

Use when two or more domains are required.

If uncertain whether multiple domains are involved,
prefer [CROSS].
```

Logic Apps then evaluates the Router response and invokes only the required branch or branches.

### Example

```text
"What were our laptop sales?"
          │
          ▼
        Router
          │
       [SALES]
          │
          ▼
   Sales Analyst
```

Compared with:

```text
"How do our laptop sales compare with market trends?"
          │
          ▼
        Router
          │
       [CROSS]
          │
     ┌────┼─────────┐
     ▼    ▼         ▼
   Sales Credit   Market
     │    │         │
     └────┼─────────┘
          ▼
       Advisor
```

This approach can reduce unnecessary specialist invocations but introduces an additional model call, routing latency, token consumption, and the possibility of classification errors.

---

# 🚀 Additional orchestration patterns to explore

Once the fan-out/fan-in solution works, consider experimenting with other orchestration patterns.

| Pattern | Description | Example |
|---|---|---|
| **Parallelization** | Multiple specialists analyze the same request simultaneously | Sales + Credit + Market |
| **Routing** | Direct the request to the appropriate specialist | Sales vs. Credit vs. Market |
| **Prompt chaining** | Execute reasoning stages sequentially | Extract → Analyze → Recommend |
| **Handoff** | One agent transfers responsibility to another | Support Agent → Technical Specialist |
| **Orchestrator-workers** | An orchestrator dynamically delegates subtasks | Research coordinator → Research workers |
| **Evaluator-optimizer** | One agent creates and another evaluates or improves the result | Writer → Reviewer → Revision |

Choose the simplest orchestration pattern that meets the scenario.

---

# ✅ Challenge Complete

You have built a multi-agent system using:

```text
Microsoft Fabric
       │
       ▼
Fabric Data Agents
       │
       ▼
Microsoft Foundry Agents
       │
       ▼
Azure Logic Apps Automation
       │
       ▼
Parallel multi-agent orchestration
       │
       ▼
Strategy Advisor
       │
       ▼
Business recommendation
```

The most important architectural principle from this challenge is:

> **Foundry provides the intelligence. Logic Apps provides the orchestration.**

This separation allows each layer to focus on what it does best while giving you a flexible foundation for building production-oriented agentic applications.

---

## 📚 Additional resources

- [Automate Microsoft Foundry agents with workflows in Azure Logic Apps](https://learn.microsoft.com/en-us/azure/logic-apps/automate-foundry-agents-with-workflows)
- [Compare single agent loop versus multiple agent loops in Azure Logic Apps](https://learn.microsoft.com/en-us/azure/logic-apps/single-versus-multiple-agents)
- [Microsoft Agent Framework overview](https://learn.microsoft.com/agent-framework/overview/agent-framework-overview)
- [Microsoft Agent Framework on GitHub](https://github.com/microsoft/agent-framework)

> Azure Logic Apps agentic and multi-agent capabilities referenced in this challenge may be in preview. Review the current Microsoft documentation for supported regions, models, connectors, limitations, and production-use considerations before deploying the pattern in a production environment.
