# AI Agent Design Cheat Sheet

Quick reference for designing n8n AI agents.

---

## NodeType Formats

### Search/Validate Tools
```
nodes-base.webhook
nodes-base.httpRequest
nodes-base.code
nodes-langchain.agent
```

### Workflow JSON
```
n8n-nodes-base.webhook
n8n-nodes-base.httpRequest
n8n-nodes-base.code
@n8n/n8n-nodes-langchain.agent
@n8n/n8n-nodes-langchain.lmChatOpenAi
```

---

## AI Connection Types

| Type | Purpose | Example Node |
|------|---------|--------------|
| `ai_languageModel` | Language model | OpenAI, Claude, Gemini |
| `ai_tool` | Tools for agent | HTTP Request, Database |
| `ai_memory` | Conversation memory | Buffer, Window Buffer |
| `ai_outputParser` | Parse AI output | Structured Output Parser |
| `ai_textSplitter` | Split text | Recursive Character Splitter |
| `ai_embedding` | Text embeddings | OpenAI Embeddings |
| `ai_vectorStore` | Vector database | Pinecone, Qdrant |
| `ai_document` | Document loaders | PDF, CSV, JSON |

---

## Common Node Configurations

### Webhook Trigger
```json
{
  "parameters": {
    "httpMethod": "POST",
    "path": "webhook-path",
    "responseMode": "responseNode"
  },
  "type": "n8n-nodes-base.webhook"
}
```

### AI Agent
```json
{
  "parameters": {
    "agent": "conversationalAgent",
    "promptType": "define",
    "text": "={{ $json.message }}",
    "options": {
      "systemMessage": "Your system prompt here"
    }
  },
  "type": "@n8n/n8n-nodes-langchain.agent"
}
```

### OpenAI Chat Model
```json
{
  "parameters": {
    "model": "gpt-4",
    "options": {
      "temperature": 0.7,
      "maxTokens": 500
    }
  },
  "type": "@n8n/n8n-nodes-langchain.lmChatOpenAi"
}
```

### Window Buffer Memory
```json
{
  "parameters": {
    "sessionIdType": "customKey",
    "sessionKey": "={{ $json.sessionId }}",
    "contextWindowLength": 10
  },
  "type": "@n8n/n8n-nodes-langchain.memoryBufferWindow"
}
```

### HTTP Request Tool
```json
{
  "parameters": {
    "name": "tool_name",
    "description": "What this tool does",
    "method": "GET",
    "url": "https://api.example.com/endpoint"
  },
  "type": "@n8n/n8n-nodes-langchain.toolHttpRequest"
}
```

### Code Node
```json
{
  "parameters": {
    "mode": "runOnceForAllItems",
    "jsCode": "return $input.all();"
  },
  "type": "n8n-nodes-base.code"
}
```

### Respond to Webhook
```json
{
  "parameters": {
    "respondWith": "json",
    "responseBody": "={{ $json }}"
  },
  "type": "n8n-nodes-base.respondToWebhook"
}
```

---

## Connection Structure

### Simple Connection
```json
"connections": {
  "Source Node": {
    "main": [[{
      "node": "Target Node",
      "type": "main",
      "index": 0
    }]]
  }
}
```

### AI Agent Connections
```json
"connections": {
  "AI Agent": {
    "main": [[{"node": "Next Node", "type": "main", "index": 0}]],
    "ai_languageModel": [[{"node": "OpenAI", "type": "ai_languageModel", "index": 0}]],
    "ai_memory": [[{"node": "Memory", "type": "ai_memory", "index": 0}]],
    "ai_tool": [[
      {"node": "Tool 1", "type": "ai_tool", "index": 0},
      {"node": "Tool 2", "type": "ai_tool", "index": 1}
    ]]
  }
}
```

### IF Node (Multi-Output)
```json
"connections": {
  "IF": {
    "main": [
      [{"node": "True Handler", "type": "main", "index": 0}],
      [{"node": "False Handler", "type": "main", "index": 0}]
    ]
  }
}
```

---

## Validation Commands

```javascript
// Search nodes
search_nodes({query: "slack", includeExamples: true})

// Get node details
get_node({nodeType: "nodes-base.slack", detail: "standard"})

// Validate node
validate_node({
  nodeType: "nodes-base.slack",
  config: {...},
  mode: "full",
  profile: "runtime"
})

// Validate workflow
validate_workflow(workflowJson)
```

---

## Workflow Patterns

### Simple Q&A Agent
```
Webhook → AI Agent (+ Model) → Respond
```

### Agent with Tools
```
Webhook → AI Agent (+ Model + Tools) → Respond
```

### Agent with Memory
```
Webhook → AI Agent (+ Model + Memory) → Respond
```

### Complex Agent
```
Webhook → Extract → AI Agent (+ Model + Tools + Memory) → Format → Respond
```

---

## Common Expressions

```javascript
// Access webhook body
{{ $json.body.message }}

// Access previous node
{{ $node["Node Name"].json.field }}

// Access all items
{{ $input.all() }}

// Access first item
{{ $input.first().json }}

// Current timestamp
{{ new Date().toISOString() }}
```

---

## Validation Profiles

- `minimal` - Only required fields
- `runtime` - Values + types (recommended)
- `ai-friendly` - Reduce false positives
- `strict` - Maximum validation

---

## Common Mistakes

### ❌ Wrong NodeType
```json
"type": "slack"  // Missing prefix
```

### ✅ Correct NodeType
```json
"type": "n8n-nodes-base.slack"  // For workflows
```

### ❌ Wrong Connection Type
```json
"ai_languageModel": [[{"type": "main"}]]  // Wrong type
```

### ✅ Correct Connection Type
```json
"ai_languageModel": [[{"type": "ai_languageModel"}]]
```

### ❌ Missing Parameters
```json
{"resource": "message", "operation": "post"}  // Incomplete
```

### ✅ All Parameters
```json
{
  "resource": "message",
  "operation": "post",
  "select": "channel",
  "channelId": "C123",
  "text": "Hello"
}
```

---

## Troubleshooting

| Error | Cause | Solution |
|-------|-------|----------|
| "Node not found" | Wrong nodeType format | Use correct prefix |
| "Missing required field" | Incomplete config | Add all required params |
| "Invalid connection" | Wrong connection type | Use correct AI type |
| "Validation failed" | Config errors | Run validate_node |
| "Runtime error" | Default values used | Set all params explicitly |

---

## Quick Workflow Template

```json
{
  "name": "Agent Name",
  "nodes": [
    {
      "parameters": {...},
      "id": "unique-id",
      "name": "Node Name",
      "type": "n8n-nodes-base.nodeType",
      "typeVersion": 1,
      "position": [x, y]
    }
  ],
  "connections": {
    "Source": {
      "main": [[{"node": "Target", "type": "main", "index": 0}]]
    }
  },
  "active": false,
  "settings": {},
  "versionId": "1"
}
```

---

## Resources

- [System Instruction](file:///Users/rayees/n8n%20whatsapp/.antigravity/rules/system%20instruction.md)
- [AI Agent Design Guide](file:///Users/rayees/.gemini/antigravity/brain/bec681ae-836c-4eda-a52b-e3f6f850f475/ai_agent_design_guide.md)
- [Example WhatsApp Agent](file:///Users/rayees/.gemini/antigravity/brain/bec681ae-836c-4eda-a52b-e3f6f850f475/example_whatsapp_ai_agent.json)
