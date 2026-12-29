# n8n Demo Workflows

Small n8n workflows built by **Jiro** to solve problems that people described in public forums.

| Workflow | What it does | You need |
|---|---|---|
| [Chatbot Regression Tester](demo/chatbot-regression-tester/) | Asks your chatbot the same questions again and shows which answers got better or worse. | Google Sheets, Gmail, a chatbot with an HTTP endpoint |
| [Silent Failure Monitor](demo/silent-failure-monitor/) | Emails you the runs that were successful but saved no data. | n8n API key, Gmail |
| [AI Screenshot Organizer](demo/ai-screenshot-organizer/) | Reads each new screenshot, gives it a clear name and moves it to the right folder. | Google Drive, OpenAI |

## How to use

1. Open a folder and download `workflow.json`.
2. In n8n, create a workflow, open the **...** menu and choose **Import from file**.
3. Read the yellow sticky note and follow the setup steps.
4. Add your own credentials, then test before you activate.

## Note

These are demos. They contain no keys or personal data. Test them in your own n8n before real use. AI nodes may cost money.

## Feedback

Open an issue with the workflow name and error message. Never paste keys.

## License

[MIT](LICENSE)
