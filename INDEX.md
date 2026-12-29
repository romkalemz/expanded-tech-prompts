# Index

This file is the entry point for an AI agent.

When someone says to run a prompt from this repo, resolve the name as follows:

1. Prompt files live at `prompts/<name>.md`.
2. Fetch the file over plain HTTPS. No authentication.
3. Raw URL pattern: `https://raw.githubusercontent.com/romkalemz/expanded-tech-prompts/main/prompts/<name>.md`

Replace `<name>` with the kebab-case name from the table (for example, `social-setup`). Read that file and follow it. If the fetch fails, say so instead of inventing the steps.

If you have access to the owner's private context repo, load it too.

## Prompts

| Name | What it does | Raw URL |
| --- | --- | --- |
| social-setup | Walk an agency and its client through Facebook, Instagram, and Nextdoor so the client owns the accounts and the agency gets admin or partner access with no password sharing. | https://raw.githubusercontent.com/romkalemz/expanded-tech-prompts/main/prompts/social-setup.md |
| meta-ads-lessons | Check or improve Meta (Facebook and Instagram) lead ads for a local home-improvement contractor against lessons on campaign structure, new videos, radius and budget, pixel events, learning phase, Call Now buttons, social proof, and empty drafts. | https://raw.githubusercontent.com/romkalemz/expanded-tech-prompts/main/prompts/meta-ads-lessons.md |

Also in this repo: [prompts/_template.md](prompts/_template.md) for new prompts, [skills/](skills/) for reusable multi-step skills, and [context/](context/) for generic templates.
