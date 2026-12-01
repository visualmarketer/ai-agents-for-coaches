# Contributing a new agent

Thanks for helping coaches grow! To add an agent:

1. Copy the folder `agents/_template/` and rename it using lowercase words joined by hyphens (for example `webinar-script-writer`).
2. Fill in:
   - `README.md`: what the agent does, who it's for, and what the coach gets at the end
   - `system-prompt.md`: the full instructions
   - `example-output.md`: one real sample (remove any client names or private details)
   - `knowledge-base/`: optional reference files (only content you own or have permission to share)
3. Add a row for your agent to the table in the main `README.md`.
4. Open a Pull Request.

## Rules
- No API keys, passwords, phone numbers or client data in any file.
- Only share frameworks and content you have the right to publish.
- Write in simple language. Our users are coaches, not developers.
