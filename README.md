# NinjaPear Skill for AI Coding Agents

Helps AI coding agents (Claude Code, Cursor, Codex, OpenCode, and more) integrate [NinjaPear's B2B data API](https://nubela.co) into your product.

## Installation

### Claude Code

```bash
# Project-level (this project only)
npx skills add NinjaPear/ninjapear-skill -a claude-code

# Global (all your projects)
npx skills add NinjaPear/ninjapear-skill -a claude-code -g
```

### Other agents (Cursor, Codex, OpenCode, etc.)

```bash
npx skills add NinjaPear/ninjapear-skill
```

Use the `-a` flag to target a specific agent (e.g. `-a cursor`, `-a opencode`).

## What This Skill Does

Once installed, your AI coding agent knows how to:

- **Set up authentication** -- environment variables, SDK configuration
- **Choose the right endpoint** -- compact reference of all NinjaPear APIs with costs
- **Generate correct integration code** -- using the official Python and JavaScript SDKs
- **Handle edge cases** -- pagination, rate limiting, error handling, timeouts
- **Be cost-aware** -- annotates generated code with credit costs per API call

## Prerequisites

You need a NinjaPear API key. Get one at [nubela.co/dashboard](https://nubela.co/dashboard).

## What You Can Build

Ask your AI agent to help you build:

- **Customer discovery** -- Find customers, investors, and partners of any company
- **Competitive intelligence** -- Identify competitors and why they compete
- **Company enrichment** -- Get full company profiles (industry, executives, addresses, financials)
- **Contact enrichment** -- Look up person profiles from work email or name
- **Funding research** -- Get complete funding history with investor details
- **Email validation** -- Check if emails are disposable or from free providers
- **Company monitoring** -- Track blog posts, tweets, and website changes via RSS

## Related Resources

- [API Documentation](https://nubela.co/docs/api-reference) -- Full API reference
- [LLM-friendly docs](https://nubela.co/llms-full.txt) -- Plain text API docs for AI tools
- [OpenAPI Spec](https://nubela.co/api/openapi3.yaml) -- Machine-readable API schema
- [Python SDK](https://pypi.org/project/ninjapear/) -- `pip install ninjapear`
- [JavaScript SDK](https://www.npmjs.com/package/ninjapear) -- `npm install ninjapear`
- [MCP Server](https://github.com/NinjaPear/ninjapear-mcp) -- For querying data directly from AI assistants

## License

Apache-2.0
