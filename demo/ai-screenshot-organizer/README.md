# AI Screenshot Organizer

Reads each new screenshot, gives it a clear name and moves it to the right folder.

![AI Screenshot Organizer in n8n](workflow.png)

## Problem

Screenshots pile up with names you cannot search.

Where people described it:

- [Manually organising screenshots and downloads](https://news.ycombinator.com/item?id=48045237)

## Flow

```mermaid
flowchart LR
    A["Every 5 minutes"] --> G["Find new screenshots"]
    G --> B["Download"]
    B["Download"] --> C["AI reads it"]
    C["AI reads it"] --> D["Plan name"]
    D["Plan name"] --> E["Rename"]
    E["Rename"] --> F["Move to folder"]
```

## Setup

Import `workflow.json`, then:

1. Make 5 Drive folders: Inbox, Work, Receipt, Chat, Other
2. Put the Inbox folder ID in **Find New Screenshots**
3. Paste the other folder IDs in **Plan New Name**
4. Connect Google Drive and OpenAI
5. Activate the workflow

Your screenshots are sent to OpenAI. Do not use it for private images.

## Testing

Run live in n8n on 29 December 2026 with 8 made-up screenshots (receipts, chats, work pages and others). All 8 got a clear name and went to the correct folder in 36 seconds. That run was started by hand. The 5 minute schedule was tested on 30 December 2026 with one more screenshot, and it was named and filed without a click.

## Limits

Your screenshots are sent to OpenAI. Do not use it for private images.
