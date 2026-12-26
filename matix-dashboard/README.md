# matix-dashboard

A skill that lets an AI tool (Claude, ChatGPT, OpenMausBot) build a Matix dashboard from a CSV or Excel file with `/dashboard`. It uses only the public HTTP API of Matix.

## Set up

1. In Matix open *Your account → API tokens*, create a token (name it after the tool, choose an expiry) and copy it. It is shown once.
2. Give the tool `SKILL.md`: add it as a skill or custom instructions, or paste it into the chat.
3. Tell the tool your Matix address and the token, attach a file, and type `/dashboard` with what you want to know.

## What it does

Checks the token, uploads the file, previews every query before saving it, creates reports with fitting charts, creates a dashboard with date range, month or year filters, and returns its address.

## Safety

- A token acts as you, with your roles. Use short expiries and revoke tokens you no longer use.
- The file you give an AI tool is sent to that tool's provider. Do not use files with personal or sensitive data unless you trust the provider; the skill asks first.
- A token cannot make tokens, change your password or reach the operator area.
