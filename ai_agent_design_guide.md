# AI Agent Design Guide: Anetan MCP & Skills

Complete guide to understanding Anetan MCP tools, Anetan skills, and designing custom AI agents with proper JSON structure.

---

## Table of Contents

1. [Understanding Anetan MCP](#understanding-anetan-mcp)
2. [Understanding Anetan Skills](#understanding-anetan-skills)
3. [Workflow JSON Structure](#workflow-json-structure)
4. [Designing Custom AI Agents](#designing-custom-ai-agents)
5. [Best Practices & Common Patterns](#best-practices--common-patterns)

---

## Understanding Anetan MCP

### What is Anetan MCP?

Anetan MCP (Model Context Protocol) is a comprehensive toolset for building n8n automation workflows. It provides tools for:

- **Node Discovery** - Finding and understanding n8n nodes
- **Configuration Validation** - Ensuring node configurations are correct
- **Workflow Management** - Creating, updating, and deploying workflows
- **Template Library** - Access to 2,700+ pre-built workflow templates
- **Documentation & Guides** - Comprehensive documentation for all tools

### Core Principles

#### 1. Silent Execution
Execute tools without commentary. Only respond AFTER all tools complete.

```
❌ BAD: "Let me search for Slack nodes... Great! Now let me get details..."
✅ GOOD: [Execute search_nodes and get_node in parallel, then respond]
```

#### 2. Parallel Execution
When operations are independent, execute them in parallel for maximum performance.

#### 3. Templates First
ALWAYS check templates before building from scratch (2,709 available).

#### 4. Multi-Level Validation
Use `validate_node(mode='minimal')` → `validate_node(mode='full')` → `validate_workflow` pattern.

#### 5. Never Trust Defaults
⚠️ CRITICAL: Default parameter values are the #1 source of runtime failures. ALWAYS explicitly configure ALL parameters.

### Essential MCP Tools

| Tool | Purpose | When to Use |
|------|---------|-------------|
| `search_nodes` | Find nodes by keyword | Finding the right node for your task |
| `get_node` | Get node details & configuration | Understanding node operations |
| `validate_node` | Validate node configuration | Before building workflows |
| `validate_workflow` | Validate complete workflow | After building workflows |
| `n8n_create_workflow` | Create new workflow | Deploying to n8n instance |
| `n8n_update_partial_workflow` | Update existing workflow | Iterative workflow building |
| `search_templates` | Find workflow templates | Quick starts and inspiration |
| `get_template` | Get template details | Using pre-built workflows |

### NodeType Formats (CRITICAL!)

**Two different formats for different tools:**

#### Format 1: Search/Validate Tools
```javascript
"nodes-base.slack"
"nodes-base.httpRequest"
"nodes-base.webhook"
"nodes-langchain.agent"
```

**Used by:** `search_nodes`, `get_node`, `validate_node`, `validate_workflow`

#### Format 2: Workflow Tools
```javascript
"n8n-nodes-base.slack"
"n8n-nodes-base.httpRequest"
"n8n-nodes-base.webhook"
"@n8n/n8n-nodes-langchain.agent"
```

**Used by:** `n8n_create_workflow`, `n8n_update_partial_workflow`

### Workflow Creation Process

```
1. Template Discovery (parallel execution)
   ├─ search_templates({searchMode: 'by_metadata'})
   ├─ search_templates({searchMode: 'by_task'})
   └─ search_templates({query: 'keyword'})

2. Node Discovery (if no template - parallel)
   ├─ search_nodes({query: 'keyword', includeExamples: true})
   └─ search_nodes({query: 'trigger'})

3. Configuration Phase (parallel)
   ├─ get_node({nodeType, detail: 'standard', includeExamples: true})
   └─ get_node({nodeType, detail: 'minimal'})

4. Validation Phase (parallel)
   ├─ validate_node({nodeType, config, mode: 'minimal'})
   └─ validate_node({nodeType, config, mode: 'full', profile: 'runtime'})

5. Building Phase
   ├─ Build from validated configurations
   ├─ ⚠️ EXPLICITLY set ALL parameters
   ├─ Connect nodes with proper structure
   └─ Add error handling

6. Workflow Validation
   ├─ validate_workflow(workflow)
   ├─ validate_workflow_connections(workflow)
   └─ validate_workflow_expressions(workflow)

7. Deployment (if n8n API configured)
   ├─ n8n_create_workflow(workflow)
   ├─ n8n_validate_workflow({id})
   └─ n8n_update_partial_workflow({id, operations: [...]})
```

---

## Understanding Anetan Skills

### What are Anetan Skills?

Skills are specialized instruction sets that extend AI capabilities for specific tasks. Each skill is a folder containing:

- **SKILL.md** (required) - Main instruction file with YAML frontmatter and detailed markdown instructions
- **Additional guides** - Supporting documentation files
- **Examples** - Reference implementations

### Available Skills

#### 1. n8n-mcp-tools-expert
**Purpose:** Expert guide for using n8n-mcp MCP tools effectively

**Use when:**
- Searching for nodes
- Validating configurations
- Accessing templates
- Managing workflows
- Using any n8n-mcp tool

**Key Topics:**
- Tool selection guidance
- Parameter formats
- Common patterns
- NodeType formats
- Validation strategies

#### 2. n8n-workflow-patterns
**Purpose:** Proven workflow architectural patterns from real n8n workflows

**Use when:**
- Building new workflows
- Designing workflow structure
- Choosing workflow patterns
- Planning workflow architecture

**The 5 Core Patterns:**

1. **Webhook Processing** (Most Common)
   - Pattern: Webhook → Validate → Transform → Respond/Notify
   - Use: Receiving data from external systems

2. **HTTP API Integration**
   - Pattern: Trigger → HTTP Request → Transform → Action → Error Handler
   - Use: Fetching from REST APIs

3. **Database Operations**
   - Pattern: Schedule → Query → Transform → Write → Verify
   - Use: Read/Write/Sync database data

4. **AI Agent Workflow**
   - Pattern: Trigger → AI Agent (Model + Tools + Memory) → Output
   - Use: AI agents with tools and memory

5. **Scheduled Tasks**
   - Pattern: Schedule → Fetch → Process → Deliver → Log
   - Use: Recurring automation workflows

#### 3. n8n-expression-syntax
**Purpose:** Write expressions in workflow fields correctly

**Key Topics:**
- Expression syntax
- Accessing webhook data
- Referencing previous nodes
- Common gotchas

#### 4. n8n-validation-expert
**Purpose:** Interpret and fix validation errors

**Key Topics:**
- Validation profiles
- Error interpretation
- Auto-sanitization
- Fixing validation errors

#### 5. n8n-node-configuration
**Purpose:** Configure specific operations for nodes

**Key Topics:**
- Operation-specific requirements
- Property dependencies
- Conditional fields

#### 6. n8n-code-javascript
**Purpose:** Write JavaScript in Code nodes

#### 7. n8n-code-python
**Purpose:** Write Python in Code nodes

### Skill Structure

Each skill follows this format:

```markdown
---
name: skill-name
description: Brief description of what the skill does and when to use it
---

# Skill Title

Detailed instructions and guidance...

## Sections
- Overview
- Usage patterns
- Examples
- Best practices
- Related skills
```

---

## Workflow JSON Structure

### Basic Workflow Structure

```json
{
  "name": "Workflow Name",
  "nodes": [
    {
      "parameters": {
        // Node-specific parameters
      },
      "id": "unique-node-id",
      "name": "Node Display Name",
      "type": "n8n-nodes-base.nodeType",
      "typeVersion": 1,
      "position": [x, y]
    }
  ],
  "connections": {
    "Node Name": {
      "main": [
        [
          {
            "node": "Target Node Name",
            "type": "main",
            "index": 0
          }
        ]
      ]
    }
  },
  "active": false,
  "settings": {},
  "versionId": "version-id"
}
```

### Node Structure Breakdown

#### 1. Webhook Trigger Node
```json
{
  "parameters": {
    "httpMethod": "POST",
    "path": "webhook-path",
    "responseMode": "onReceived",
    "options": {}
  },
  "id": "webhook-node-id",
  "name": "Webhook",
  "type": "n8n-nodes-base.webhook",
  "typeVersion": 1,
  "position": [250, 300],
  "webhookId": "unique-webhook-id"
}
```

#### 2. HTTP Request Node
```json
{
  "parameters": {
    "method": "GET",
    "url": "https://api.example.com/endpoint",
    "authentication": "none",
    "options": {}
  },
  "id": "http-node-id",
  "name": "HTTP Request",
  "type": "n8n-nodes-base.httpRequest",
  "typeVersion": 4.1,
  "position": [450, 300]
}
```

#### 3. AI Agent Node
```json
{
  "parameters": {
    "agent": "conversationalAgent",
    "promptType": "define",
    "text": "={{ $json.body.message }}",
    "options": {}
  },
  "id": "agent-node-id",
  "name": "AI Agent",
  "type": "@n8n/n8n-nodes-langchain.agent",
  "typeVersion": 1.5,
  "position": [650, 300]
}
```

#### 4. Code Node (JavaScript)
```json
{
  "parameters": {
    "mode": "runOnceForAllItems",
    "jsCode": "// JavaScript code here\nreturn $input.all();"
  },
  "id": "code-node-id",
  "name": "Code",
  "type": "n8n-nodes-base.code",
  "typeVersion": 2,
  "position": [850, 300]
}
```

### Connection Structure

#### Simple Connection
```json
{
  "connections": {
    "Webhook": {
      "main": [
        [
          {
            "node": "HTTP Request",
            "type": "main",
            "index": 0
          }
        ]
      ]
    }
  }
}
```

#### IF Node Connection (Multi-Output)
```json
{
  "connections": {
    "IF": {
      "main": [
        [
          {
            "node": "True Handler",
            "type": "main",
            "index": 0
          }
        ],
        [
          {
            "node": "False Handler",
            "type": "main",
            "index": 0
          }
        ]
      ]
    }
  }
}
```

#### AI Agent Connections
```json
{
  "connections": {
    "AI Agent": {
      "ai_languageModel": [
        [
          {
            "node": "OpenAI Chat Model",
            "type": "ai_languageModel",
            "index": 0
          }
        ]
      ],
      "ai_tool": [
        [
          {
            "node": "HTTP Request Tool",
            "type": "ai_tool",
            "index": 0
          }
        ]
      ],
      "ai_memory": [
        [
          {
            "node": "Window Buffer Memory",
            "type": "ai_memory",
            "index": 0
          }
        ]
      ]
    }
  }
}
```

---

## Designing Custom AI Agents

### Step 1: Define Agent Purpose

Before designing, clearly define:

1. **What does the agent do?** (e.g., "Answers customer questions about products")
2. **What triggers it?** (e.g., Webhook, Schedule, Manual)
3. **What tools does it need?** (e.g., Database access, API calls, Email)
4. **What data does it process?** (e.g., User messages, Form data)
5. **What output does it produce?** (e.g., Response message, Database update)

### Step 2: Choose Workflow Pattern

Based on your agent's purpose, select the appropriate pattern:

- **Webhook Processing** → For real-time interactions (chatbots, form submissions)
- **Scheduled Tasks** → For periodic operations (reports, data sync)
- **HTTP API Integration** → For fetching external data
- **AI Agent Workflow** → For conversational AI with tools
- **Database Operations** → For data management

### Step 3: Design Node Structure

#### Example: WhatsApp AI Assistant

**Purpose:** Respond to WhatsApp messages with AI-powered answers

**Pattern:** Webhook Processing + AI Agent Workflow

**Nodes Required:**
1. Webhook Trigger (receive WhatsApp message)
2. AI Agent (process message)
3. OpenAI Chat Model (language model)
4. HTTP Request Tool (fetch data if needed)
5. WhatsApp Response (send reply)

### Step 4: Create JSON Structure

```json
{
  "name": "WhatsApp AI Assistant",
  "nodes": [
    {
      "parameters": {
        "httpMethod": "POST",
        "path": "whatsapp-webhook",
        "responseMode": "responseNode",
        "options": {}
      },
      "id": "webhook-1",
      "name": "WhatsApp Webhook",
      "type": "n8n-nodes-base.webhook",
      "typeVersion": 1,
      "position": [250, 300],
      "webhookId": "whatsapp-webhook-id"
    },
    {
      "parameters": {
        "agent": "conversationalAgent",
        "promptType": "define",
        "text": "={{ $json.body.message }}",
        "options": {
          "systemMessage": "You are a helpful WhatsApp assistant."
        }
      },
      "id": "agent-1",
      "name": "AI Agent",
      "type": "@n8n/n8n-nodes-langchain.agent",
      "typeVersion": 1.5,
      "position": [450, 300]
    },
    {
      "parameters": {
        "model": "gpt-4",
        "options": {
          "temperature": 0.7
        }
      },
      "id": "openai-1",
      "name": "OpenAI Chat Model",
      "type": "@n8n/n8n-nodes-langchain.lmChatOpenAi",
      "typeVersion": 1,
      "position": [450, 150]
    },
    {
      "parameters": {
        "respondWith": "text",
        "responseBody": "={{ $json.output }}"
      },
      "id": "respond-1",
      "name": "Respond to Webhook",
      "type": "n8n-nodes-base.respondToWebhook",
      "typeVersion": 1,
      "position": [650, 300]
    }
  ],
  "connections": {
    "WhatsApp Webhook": {
      "main": [
        [
          {
            "node": "AI Agent",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "AI Agent": {
      "main": [
        [
          {
            "node": "Respond to Webhook",
            "type": "main",
            "index": 0
          }
        ]
      ],
      "ai_languageModel": [
        [
          {
            "node": "OpenAI Chat Model",
            "type": "ai_languageModel",
            "index": 0
          }
        ]
      ]
    }
  },
  "active": false,
  "settings": {},
  "versionId": "1"
}
```

### Step 5: Validation Checklist

Before finalizing your agent JSON:

- [ ] All node IDs are unique
- [ ] All node types use correct format (`n8n-nodes-base.*` or `@n8n/n8n-nodes-langchain.*`)
- [ ] All parameters are explicitly set (no relying on defaults)
- [ ] Connections reference correct node names
- [ ] AI connections use correct types (`ai_languageModel`, `ai_tool`, `ai_memory`)
- [ ] Positions are set for visual layout
- [ ] Webhook paths are unique
- [ ] Credentials are configured (if needed)
- [ ] Error handling is included

---

## Best Practices & Common Patterns

### 1. Agent Design Patterns

#### Pattern A: Simple Q&A Agent
```
Webhook → AI Agent (+ Language Model) → Respond
```

**Use for:** Basic question answering, simple chatbots

#### Pattern B: Agent with Tools
```
Webhook → AI Agent (+ Language Model + Tools) → Respond
```

**Use for:** Agents that need to fetch data, call APIs, query databases

#### Pattern C: Agent with Memory
```
Webhook → AI Agent (+ Language Model + Memory) → Respond
```

**Use for:** Conversational agents that need context

#### Pattern D: Complex Agent
```
Webhook → AI Agent (+ Language Model + Tools + Memory) → Process → Respond
```

**Use for:** Advanced agents with multiple capabilities

### 2. Common Mistakes to Avoid

#### ❌ Wrong NodeType Format
```json
// WRONG
"type": "slack"  // Missing prefix
"type": "n8n-nodes-base.slack"  // Wrong prefix for search tools

// CORRECT
"type": "n8n-nodes-base.slack"  // For workflow JSON
```

#### ❌ Missing Required Parameters
```json
// WRONG - Will fail at runtime
{
  "resource": "message",
  "operation": "post",
  "text": "Hello"
}

// CORRECT - All parameters explicit
{
  "resource": "message",
  "operation": "post",
  "select": "channel",
  "channelId": "C123",
  "text": "Hello"
}
```

#### ❌ Incorrect Connection Types
```json
// WRONG - Using "main" for AI connections
"connections": {
  "AI Agent": {
    "main": [[{"node": "OpenAI", "type": "main"}]]
  }
}

// CORRECT - Using proper AI connection types
"connections": {
  "AI Agent": {
    "ai_languageModel": [[{"node": "OpenAI", "type": "ai_languageModel"}]]
  }
}
```

### 3. Naming Conventions

- **Workflow names:** Descriptive, action-oriented (e.g., "WhatsApp AI Customer Support")
- **Node names:** Clear purpose (e.g., "Fetch Customer Data", "Send Email Notification")
- **Node IDs:** Unique, lowercase with hyphens (e.g., "webhook-1", "ai-agent-main")
- **Webhook paths:** Lowercase, hyphenated (e.g., "whatsapp-webhook", "form-submit")

### 4. Performance Optimization

- Use **parallel execution** when possible
- Validate configurations **before** building
- Use **templates** as starting points
- Keep workflows **simple** - break complex logic into sub-workflows
- Add **error handling** to all critical nodes

### 5. AI Agent Best Practices

#### Language Model Selection
- **GPT-4** - Complex reasoning, high accuracy
- **GPT-3.5-Turbo** - Fast, cost-effective
- **Claude** - Long context, detailed responses

#### Tool Configuration
- Keep tools **focused** - one purpose per tool
- Provide **clear descriptions** for AI to understand
- Validate tool **outputs** before using

#### Memory Configuration
- **Window Buffer Memory** - Recent conversation context
- **Buffer Memory** - Full conversation history
- **Summary Memory** - Condensed conversation summary

### 6. Testing Strategy

1. **Unit Testing** - Test individual nodes
2. **Integration Testing** - Test node connections
3. **Validation Testing** - Use `validate_workflow`
4. **Manual Testing** - Test with real data
5. **Error Testing** - Test error scenarios

---

## Quick Reference

### Essential Commands

```javascript
// Search for nodes
search_nodes({query: "slack", includeExamples: true})

// Get node details
get_node({nodeType: "nodes-base.slack", detail: "standard"})

// Validate node config
validate_node({nodeType: "nodes-base.slack", config: {...}, profile: "runtime"})

// Create workflow
n8n_create_workflow({name: "My Workflow", nodes: [...], connections: {...}})

// Update workflow
n8n_update_partial_workflow({id: "workflow-id", operations: [...]})

// Validate workflow
validate_workflow(workflowJson)
```

### AI Connection Types

1. `ai_languageModel` - Language model (OpenAI, Claude, etc.)
2. `ai_tool` - Tools the agent can use
3. `ai_memory` - Conversation memory
4. `ai_outputParser` - Parse AI output
5. `ai_textSplitter` - Split text for processing
6. `ai_embedding` - Text embeddings
7. `ai_vectorStore` - Vector database
8. `ai_document` - Document loaders

### Validation Profiles

- `minimal` - Only required fields (fast, permissive)
- `runtime` - Values + types (recommended for pre-deployment)
- `ai-friendly` - Reduce false positives (for AI configuration)
- `strict` - Maximum validation (for production)

---

## Summary

**Key Takeaways:**

1. **Anetan MCP** provides comprehensive tools for n8n workflow automation
2. **Anetan Skills** offer specialized guidance for specific tasks
3. **Workflow JSON** follows a structured format with nodes and connections
4. **AI Agents** require proper connection types and configuration
5. **Validation** is critical - validate early and often
6. **Templates** are your friend - use them as starting points
7. **Explicit configuration** prevents runtime failures

**Next Steps:**

1. Review the system instruction for MCP usage rules
2. Study the workflow patterns skill for architectural guidance
3. Practice with simple workflows before complex agents
4. Always validate before deploying
5. Use templates as learning resources

**Related Documentation:**

- [System Instruction](file:///Users/rayees/n8n%20whatsapp/.antigravity/rules/system%20instruction.md)
- [n8n-mcp-tools-expert Skill](file:///Users/rayees/n8n%20whatsapp/n8n-skills/skills/n8n-mcp-tools-expert/SKILL.md)
- [n8n-workflow-patterns Skill](file:///Users/rayees/n8n%20whatsapp/n8n-skills/skills/n8n-workflow-patterns/SKILL.md)
