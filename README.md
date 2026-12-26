# Instant Dashboard (Matix Skills)

Public AI skills for **Matix** (*One View, Every Insight*).

Install a skill from `instant-dashboard` in Claude, ChatGPT, or OpenMausBot to connect to your Matix workspace with a personal API token and build dashboards directly from CSV or Excel files.

> This repository contains only public AI skill definitions and documentation. The Matix server and web app live in a separate private repository.

## Available Skills

| Skill | Command | Description |
|---|---|---|
| [`matix-dashboard`](./matix-dashboard/) | `/dashboard` | Upload a CSV or Excel file, preview every query, create reports with fitting charts, and build a Matix dashboard with date filters. |

## Quick Start

1. In Matix, open **Your account → API tokens**, create a token (give it a clear name and expiry), and copy it once.
2. Add [`matix-dashboard/SKILL.md`](./matix-dashboard/SKILL.md) to your AI tool as a skill, custom instructions, or paste it into chat.
3. Share your Matix URL, your API token, and attach one or more `.csv` or `.xlsx` files.
4. Type `/dashboard` followed by the questions you want answered.

```bash
git clone https://github.com/raymondsugiarto/instant-dashboard.git
```

## Security

- Never share your Matix password with an AI tool — use a revocable API token only.
- Files shared with an AI tool are sent to that tool's provider. Review sensitive or personal data before uploading.
- Tokens cannot create other tokens, change your password, or access operator endpoints.

## License

[MIT](./LICENSE)
