# AI Screenshot Organizer

Reads each new screenshot, gives it a clear name and moves it to the right folder.

## Problem

Screenshots pile up with names you cannot search.

Where people described it:

- [Manually organising screenshots and downloads](https://news.ycombinator.com/item?id=48045237)

## Flow

```mermaid
flowchart LR
    A["New screenshot"] --> B["Download"]
    B["Download"] --> C["AI reads it"]
    C["AI reads it"] --> D["Plan name"]
    D["Plan name"] --> E["Rename"]
    E["Rename"] --> F["Move to folder"]
```

## Setup

Import `workflow.json`, then:

1. Make 5 Drive folders: Inbox, Work, Receipt, Chat, Other
2. Select the Inbox folder in **New Screenshot**
3. Paste the other folder IDs in **Plan New Name**
4. Connect Google Drive and OpenAI
5. Activate the workflow

Your screenshots are sent to OpenAI. Do not use it for private images.

## Limits

Your screenshots are sent to OpenAI. Do not use it for private images.
