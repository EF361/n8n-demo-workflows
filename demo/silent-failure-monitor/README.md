# Silent Failure Monitor

Emails you the runs that were successful but saved no data.

![Silent Failure Monitor in n8n](workflow.png)

## Problem

A workflow shows green, but it wrote nothing. You notice days later.

Where people described it:

- [How do you catch workflows that run fine but do nothing?](https://community.n8n.io/t/how-do-you-catch-workflows-that-run-fine-but-do-nothing/308708)

## Flow

```mermaid
flowchart LR
    A["Every hour"] --> B["Watch list"]
    B["Watch list"] --> C["Get successful runs"]
    C["Get successful runs"] --> D["Count saved records"]
    D["Count saved records"] --> E["Keep empty runs"]
    E["Keep empty runs"] --> F["Email alert"]
```

## Setup

Import `workflow.json`, then:

1. Create an n8n API key and add it as an **n8n API** credential in **Get Successful Runs**
2. In **Watch List**, set your n8n address, workflow IDs and the node that must output data
3. Set your email in **Email Alert** and connect Gmail
4. Activate the workflow

The watched workflow must save its successful executions. It reads the latest 20 runs.

## Testing

Run live in n8n on 29 December 2026 against a small test workflow. Five runs were green and two of them saved nothing. The workflow found both, with 0 false alarms, and emailed the links in under 1 second.

## Limits

Other free tools for this exist. This one is small and easy to read. It checks the latest 20 runs per workflow.
