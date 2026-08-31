# claude

Project-scoped Claude Code configuration.

## Cakto MCP server

This repo wires up the Cakto MCP server (`https://mcp.cakto.com.br`) via
`.mcp.json`, using the `http` transport with client credentials passed as
headers.

Credentials are **not** committed to this repo. Instead, `.mcp.json`
references two environment variables:

- `CAKTO_CLIENT_ID`
- `CAKTO_CLIENT_SECRET`

### Setup

1. Copy `.env.example` to `.env`:
   ```
   cp .env.example .env
   ```
2. Fill in your Cakto client ID and secret in `.env`.
3. Export the variables into your shell before starting Claude Code (or use
   a tool like `direnv` to load `.env` automatically), e.g.:
   ```
   export $(grep -v '^#' .env | xargs)
   ```
4. Run `claude` from this directory — Claude Code will pick up `.mcp.json`
   and expand `${CAKTO_CLIENT_ID}` / `${CAKTO_CLIENT_SECRET}` from your
   environment.

`.env` is gitignored so real secrets never end up in version control.
