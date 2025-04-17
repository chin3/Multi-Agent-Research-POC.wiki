# 🌐 External Services Integration

## Ollama Integration
- Model: `llama3:8b`
- Host: `http://host.docker.internal:11434`
- Connected via `OllamaChatCompletion`

## Brave Search Integration
### Option 1: Direct API
- Endpoint: `https://api.search.brave.com/res/v1/web/search`
- Auth: API key from env vars

### Option 2: MCP Plugin Server
- Endpoint: `http://localhost:3020`
- Requires local MCP server

[← Back to Home](Home)
