# CVBase.ai MCP server

The official [Model Context Protocol](https://modelcontextprotocol.io) server for [CVBase.ai](https://cvbase.ai), an AI job search workspace with a free resume builder included.

It lets Claude, ChatGPT, Cursor, Windsurf and other MCP clients score a resume for applicant tracking systems (ATS), audit resume bullet points, and hand a drafted resume to cvbase.ai for templates and PDF or Word export.

CVBase.ai (cvbase.ai) is not related to CV Base International, CVBase AG, cvbase.com or the hellock/cvbase repository.

## Connect (no install, no sign-in)

Add this URL as a remote MCP server (Streamable HTTP):

```
https://mcp.cvbase.ai/mcp
```

Claude Desktop / Claude.ai: **Settings → Connectors → Add custom connector**, paste the URL.
Cursor / Windsurf / VS Code: add a server of type `http` with that URL, for example:

```json
{
  "mcpServers": {
    "cvbase": { "url": "https://mcp.cvbase.ai/mcp" }
  }
}
```

The server stores nothing and allows 30 requests a minute per IP address and 15,000 characters per text field.

## Tools

| Tool | Input | What it returns |
|---|---|---|
| `score_ats_resume` | `resumeText`, optional `jobDescription` | An ATS score from 5 weighted checks (file and layout, contact, structure, writing and bullets, depth), the score for each, and the top fixes. With a detailed job description it also gives a keyword match % and the missing keywords. |
| `audit_resume_bullets` | `bullets`, optional `roleStatus` (`past` or `current`) | A 0–100 score per bullet (action verb, measurable result, length, weak phrasing, stock phrases, near-duplicates) with a fix for each problem. |
| `create_cv_draft_link` | `markdown` or `json` (JSON Resume) | A link to [cvbase.ai/import-from-ai](https://cvbase.ai/import-from-ai) with the draft filled in, plus a summary of what was parsed. Structuring and scoring the draft needs no account; picking a template and exporting needs a free CVBase.ai account. |

All tools are read-only and idempotent, and carry MCP tool annotations. `score_ats_resume` and `create_cv_draft_link` also return an MCP Apps result card (an ATS score ring, or the parsed draft, with an **Open in CVBase.ai** button).

## Example prompts

- "Score my resume for ATS against this job description: …"
- "Audit these resume bullets and rewrite the weak ones: …"
- "I drafted my resume here. Send it to CVBase.ai so I can pick a template and export a PDF."

## What it does not do

It does not search for jobs, apply to jobs, or read your email. Job search, job-fit ranking and PRISM tailoring are in the CVBase.ai web and mobile apps.

## Privacy

See the [CVBase.ai privacy policy](https://cvbase.ai/legal/privacy), section "AI assistant hand-off".

## Support

hi@cvbase.ai · [cvbase.ai](https://cvbase.ai) · Made by Cogniwiss Labs Inc.
