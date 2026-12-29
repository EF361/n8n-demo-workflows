# Chatbot Regression Tester

Asks your chatbot the same questions again and shows which answers got better or worse.

![Chatbot Regression Tester in n8n](workflow.png)

## Problem

After you change a prompt or a document, old answers can break without you noticing. n8n has a built-in Evaluations feature. This is a simpler option that only needs a Google Sheet.

Where people described it:

- [People ask how to re-run the same questions after a change](https://community.n8n.io/t/building-a-knowledge-base-chatbot-for-a-client-what-s-still-stopping-you-from-handing-it-over/322405)
- [An agent passed its tests and still failed](https://community.n8n.io/t/how-to-test-an-n8n-ai-agent-or-workflow-before-go-live-5-failure-tests-ours-scored-94-100-and-still-failed/339887)

## Flow

```mermaid
flowchart LR
    A["Run"] --> B["Read questions"]
    B["Read questions"] --> C["Ask chatbot"]
    C["Ask chatbot"] --> D["Compare with last run"]
    D["Compare with last run"] --> E["Save results"]
    E["Save results"] --> F["Email summary"]
```

## Setup

Import `workflow.json`, then:

1. Google Sheet, tab `Tests`, headers: `Question`, `Expected Keyword`, `Answer`, `Result`, `Change`, `Tested At`
2. Put your sheet ID in both Sheets nodes
3. Set your chatbot URL and email in **Your Settings**. The bot receives `question` and returns `answer`
4. Connect Google Sheets and Gmail
5. Press **Execute workflow** after every change

## Limits

It checks for a keyword, so it does not judge the meaning of an answer.

## Testing

Run live in n8n on 29 December 2026 with a small test chatbot for a made-up shop, a real Google Sheet and Gmail.

1. First run with 20 questions: 18 passed.
2. The prompt was then changed: one new fact added, and two mistakes planted on purpose (wrong opening hours, parking removed). These break 5 old answers.
3. Second run: 5 of 5 broken answers found, 0 false alarms, 1 better answer found.

| | By hand | With the workflow |
|---|---|---|
| Steps for 20 questions | 60 (ask, check, write down) | 1 click |
| Time | not measured | 6.5 seconds |

This is one small test. Your result depends on your chatbot and keywords.
