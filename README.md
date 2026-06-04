# 🔍 Three-Agent Research System

> A multi-agent AI pipeline built with the Anthropic API — designed to investigate flagged customer accounts using parallel subagents, structured error handling, and honest synthesis.

---

## 🧠 What Is This?

This project demonstrates a **real-world multi-agent architecture** where three Claude-powered agents work together as a team:

- One agent **looks up account data**
- One agent **looks up applicable policies**
- One agent **synthesizes everything** into a clear, sourced customer response

The two research agents run **simultaneously** (not one after the other), then hand off structured results to the synthesis agent — which produces a grounded, cited report that acknowledges exactly what it knows and what it doesn't.

This is not a chatbot. It's a **research pipeline** — the kind of system you'd build inside a fintech, bank, or SaaS support team to handle compliance-sensitive customer inquiries at scale.

---

## 🎯 What Problem Does It Actually Solve?

Imagine a customer contacts support asking:

> *"Why was my account flagged? Which features are restricted? What are my rights? How do I appeal?"*

Answering this well requires pulling from two completely independent data sources:


|
 Data Source 
|
 What's Needed 
|
|
---
|
---
|
|
 Account database 
|
 Flag type, trigger event, restriction details, timestamps 
|
|
 Policy documentation 
|
 Customer rights, appeal process, removal conditions 
|

**The naive approach** — a single agent doing both lookups sequentially — works, but it has real costs:

- ❌ Slower: waits for one lookup before starting the next
- ❌ Noisy context: both lookups compete in the same context window
- ❌ Hard to specialise: one system prompt can't be optimised for both jobs
- ❌ Fragile: if one lookup fails, everything stops

**This system solves all of that:**

- ✅ Both lookups run in **parallel** via `asyncio.gather()`
- ✅ Each subagent has a **focused context window** optimised for its task
- ✅ Failures are **captured and reported**, not thrown as exceptions
- ✅ Synthesis receives **clean structured data** with explicit coverage notes
- ✅ The final response is **honest about gaps** — it never guesses at missing data

---

## 🏗️ Architecture Overview

```
main.py  (entry point — runs 3 test cases)
    │
    └──▶  coordinator.py  (orchestrator)
               │
               ├──▶  account_subagent.py  ──┐
               │      • Runs its own         │  Both start at the
               │        agentic loop         │  same time via
               │      • Queries account data │  asyncio.gather()
               │                             │
               └──▶  policy_subagent.py   ──┘
                      • Runs its own
                        agentic loop
                      • Queries policy docs
                      • Preserves source URLs
                               │
                               ▼
                    coordinator synthesizes results
                    (with coverage notes if any agent failed)
                               │
                               ▼
                    Final customer-facing response
                    (specific, cited, honest)
```

### Agent Responsibilities


|
 Agent 
|
 Input 
|
 Output 
|
 Failure Behaviour 
|
|
---
|
---
|
---
|
---
|
|
`account_subagent`
|
`customer_id`
|
 Account record with flags & restrictions 
|
 Returns structured failure dict 
|
|
`policy_subagent`
|
`flag_type`
|
 Policy details with rights, appeal, removal 
|
 Returns structured failure dict 
|
|
`coordinator`
|
 Both results 
|
 Synthesized customer response 
|
 Continues with partial data + notes 
|

---

## 📁 Project Structure

```
research-agent/
│
├── .env                    ← Your Anthropic API key (never commit this)
├── .gitignore              ← Excludes .env and other sensitive files
│
├── mock_data.py            ← Simulated account records + policy documents
│                             (acts as a stand-in for a real database/API)
│
├── account_subagent.py     ← Specialist agent: account lookup
│                             Runs its own agentic loop
│                             Returns consistent success/failure shape
│
├── policy_subagent.py      ← Specialist agent: policy lookup
│                             Runs its own agentic loop
│                             Always preserves policy source URL
│
├── coordinator.py          ← Orchestrator: runs both subagents in parallel
│                             Handles partial failures gracefully
│                             Passes structured data to synthesis
│
└── main.py                 ← Entry point with 3 progressively complex test cases
```

---

## ⚙️ How It Works — Step by Step

**1. You call the coordinator** with a customer ID and the reason their account was flagged.

**2. The coordinator launches both subagents simultaneously** using `asyncio.gather()`. Neither waits for the other.

**3. Each subagent runs its own internal agentic loop:**
- It calls a tool (e.g. `get_account_details` or `get_policies`)
- The tool queries `mock_data.py` (or in production: your real database/API)
- The result feeds back into the agent's message history
- The loop ends when Claude returns `end_turn`

**4. Both results return to the coordinator.** Each result is always one of two shapes:

```python
# Success
{ "status": "success", "data": { ...structured findings... } }

# Failure
{
    "status": "failed",
    "error_type": "timeout" | "api_error" | "unknown",
    "retryable": True | False,
    "attempted": "description of what was being done",
    "message": "human-readable error detail"
}
```

**5. The coordinator builds a synthesis input** — structured JSON containing account data, policy data, and a `coverage_notes` list that explicitly records anything that failed.

**6. The synthesis agent** receives this structured input and produces the final response: specific dates, cited policy URLs, honest acknowledgment of any data gaps.

---

## 🚀 Quickstart

### Prerequisites

- Python 3.8 or higher
- An [Anthropic API key](https://console.anthropic.com/)

### Installation

```bash
# 1. Clone the repository
git clone 
cd research-agent

# 2. Install dependencies
pip install anthropic python-dotenv

# 3. Create your environment file
echo "ANTHROPIC_API_KEY=your_key_here" > .env

# 4. Run the system
python main.py
```

You should see output for all three test cases with `---` separators between them.

---

## 🧪 Test Cases Explained

The project ships with three test cases that progressively stress the system.

### Test Case 1 — Happy Path ✅

```python
customer_id = "CUST-4492"   # Sarah Chen — flagged account
flag_reason = "payment_dispute"
```

**What to expect:**
- Both subagents succeed
- Synthesis references the exact flag trigger: *"Chargeback filed on order ORD-8821"*
- Response names the specific restricted features: `international_payments`, `instant_transfers`
- Policy URL is cited: `https://policies.example.com/payment-dispute`
- Appeal timeline is included: *"reviewed within 5 business days"*

**What to check:** Is the synthesis using *specific data* from the research, or generic filler language? Specific data means the pipeline is working correctly.

---

### Test Case 2 — Edge Case: No Active Flag 🔍

```python
customer_id = "CUST-2201"   # James Okafor — active, unflagged account
flag_reason = "payment_dispute"
```

**What to expect:**
- Account lookup succeeds and returns `flag_type: None`
- Policy lookup succeeds (for `payment_dispute`) but the policy doesn't actually apply
- Synthesis must notice the mismatch: the account data shows no active flag

**What to check:** Does the synthesis catch that the account has no active flag? Does it correctly handle the contradiction between the stated reason and the account record? This tests whether structured data is actually being read carefully.

---

### Test Case 3 — Unknown Customer 🚫

```python
customer_id = "CUST-9999"   # Does not exist in mock data
flag_reason = "payment_dispute"
```

**What to expect:**
- Account subagent returns a not-found error (structured failure dict, not an exception)
- Policy lookup still runs and succeeds independently
- `coverage_notes` in the synthesis input records the account failure
- Final response explicitly says the account could not be found

**What to check:** Does the system continue gracefully? Does the synthesis acknowledge the missing data rather than inventing account details?

---

## 🔧 Simulating Failures Manually

To test the partial-failure path yourself, temporarily override the account subagent.

Open `account_subagent.py` and add this at the very top of `lookup_account()`:

```python
def lookup_account(customer_id: str) -> dict:
    # ← Add this block to simulate a timeout
    return {
        "status": "failed",
        "error_type": "timeout",
        "retryable": True,
        "attempted": f"account lookup for {customer_id}",
        "partial_data": None,
        "message": "Account lookup timed out (simulated for testing)."
    }
```

Now run Test Case 1. You should see:
- Policy lookup still completes successfully
- `coverage_notes` in the synthesis input contains the simulated failure
- The final response says account data was unavailable rather than pretending it succeeded

Remove the block when you're done testing.

---

## 🔑 Key Concepts Demonstrated

### Parallel Execution

```python
account_result, policy_result = await asyncio.gather(
    run_account_subagent_async(customer_id),
    run_policy_subagent_async(flag_reason)
)
```

Both API calls are in-flight simultaneously. Total time ≈ the slower subagent, not both added together.

### Consistent Return Contract

Every subagent always returns the same top-level shape. The coordinator never has to guess what it got back.

### Honest Synthesis

`coverage_notes` carries failure information into the synthesis prompt. The final response can never accidentally present partial data as complete data.

### Context Isolation

Each subagent has its own message history, its own system prompt, and its own tool set. They don't share state and can't interfere with each other.

---

## 🔄 Adapting to a Real System


|
 This project uses 
|
 In production, replace with 
|
|
---
|
---
|
|
`mock_data.py`
 accounts 
|
 Your customer database or internal API 
|
|
`mock_data.py`
 policies 
|
 Your policy service or documentation index 
|
|
`anthropic.APITimeoutError`
 catch 
|
 Your actual timeout thresholds and retry logic 
|
|
`claude-sonnet-4-6`
|
 Whichever model fits your latency/cost requirements 
|

The agent structure, the parallel execution pattern, the failure handling shape, and the synthesis handoff all carry over directly — only the data sources change.

---

## 🤝 Contributing

Pull requests are welcome. If you're adding a new subagent, follow the same return contract:

```python
# Always return one of these two shapes
{ "status": "success", "data": { ... } }
{ "status": "failed", "error_type": "...", "retryable": bool, "message": "..." }
```

This keeps the coordinator simple and prevents surprise shapes from breaking the pipeline.

---

## 📋 Requirements


|
 Requirement 
|
 Version 
|
|
---
|
---
|
|
 Python 
|
 3.8 or higher 
|
|
`anthropic`
|
 Latest 
|
|
`python-dotenv`
|
 Latest 
|
|
 Anthropic API key 
|
 Required 
|

---

## 📄 License

MIT — use freely, adapt liberally, attribute kindly.
