# Building Multi-Agent Applications with Microsoft Agent Framework
## A Hands-On Workshop

---

## Workshop Overview

This workshop teaches developers how to build multi-agent applications using the **Microsoft Agent Framework**. You'll learn to create AI agents that collaborate to automate complex organizational tasks.

**Target Audience:** Developers familiar with Azure OpenAI APIs who are new to the Microsoft Agent Framework

**Duration:** 2-3 hours

**Prerequisites:**
- Azure subscription with appropriate permissions (Contributor + RBAC roles)
- Familiarity with Azure OpenAI Service APIs
- Basic Python knowledge
- Docker Desktop installed
- Azure CLI and Azure Developer CLI (azd v1.18.0+)

---

## Table of Contents

1. [Understanding Multi-Agent Architecture](#1-understanding-multi-agent-architecture)
2. [Setting Up Your Environment](#2-setting-up-your-environment)
3. [Deploying Required Azure Services](#3-deploying-required-azure-services)
4. [Understanding the Agent Framework](#4-understanding-the-agent-framework)
5. [Building Your First Agent](#5-building-your-first-agent)
6. [Orchestrating Multiple Agents](#6-orchestrating-multiple-agents)
7. [Testing and Running Locally](#7-testing-and-running-locally)
8. [Next Steps](#8-next-steps)

---

## 1. Understanding Multi-Agent Architecture

### What are Multi-Agent Systems?

Multi-agent systems coordinate multiple specialized AI agents to accomplish complex tasks. Each agent has:
- **Specialized role**: Focused expertise (e.g., planning, execution, validation)
- **Instructions**: Specific guidance on how to perform tasks
- **Tools**: Access to capabilities like code interpreter, search, or custom functions
- **Communication**: Ability to collaborate with other agents

### Architecture Overview

```
┌─────────────────────────────────────────────────────┐
│                    User Interface                    │
│                   (Frontend App)                     │
└──────────────────────┬──────────────────────────────┘
                       │
┌──────────────────────┴──────────────────────────────┐
│              Orchestration Manager                   │
│         (Coordinates agent interactions)             │
└──────────────────────┬──────────────────────────────┘
                       │
        ┌──────────────┼──────────────┐
        │              │               │
   ┌────┴────┐   ┌────┴────┐   ┌─────┴─────┐
   │ Agent 1 │   │ Agent 2 │   │  Agent 3  │
   │(Planner)│   │(Executor)│   │(Validator)│
   └────┬────┘   └────┬────┘   └─────┬─────┘
        │             │               │
        └─────────────┴───────────────┘
                      │
        ┌─────────────┴─────────────┐
        │                           │
   ┌────┴─────┐              ┌─────┴──────┐
   │  Azure   │              │  Cosmos DB │
   │ OpenAI   │              │  (Memory)  │
   └──────────┘              └────────────┘
```

### Key Components

1. **Azure OpenAI Service**: Provides the LLM capabilities for agents
2. **Azure AI Foundry**: Agent hosting and management platform
3. **Cosmos DB**: Stores conversation history and agent state
4. **Container Apps**: Hosts the backend API
5. **Azure Container Registry**: Stores container images

---

## 2. Setting Up Your Environment

### Option A: Azure Deployment (Primary Method)

This method deploys all services to Azure and sets up local development tools.

#### Step 1: Install Required Tools

**Windows (PowerShell):**
```powershell
# Install Azure Developer CLI
winget install microsoft.azd

# Verify installation
azd version
```

**macOS/Linux:**
```bash
# Install Azure Developer CLI
curl -fsSL https://aka.ms/install-azd.sh | bash

# Verify installation
azd version
```

Ensure you have:
- PowerShell 7.0+ or Bash
- Python 3.9+
- Docker Desktop
- Git

#### Step 2: Clone the Repository

```bash
# Initialize the project
azd init -t microsoft/Multi-Agent-Custom-Automation-Engine-Solution-Accelerator/

# Navigate to project directory
cd Multi-Agent-Custom-Automation-Engine-Solution-Accelerator
```

#### Step 3: Authenticate with Azure

```bash
# Login to Azure
azd auth login

# Or specify a tenant
azd auth login --tenant-id <your-tenant-id>
```

---

## 3. Deploying Required Azure Services

### Understanding What Gets Deployed

The deployment creates these **required services**:

| Service | Purpose | Configuration |
|---------|---------|---------------|
| **Azure AI Foundry** | Agent hosting platform | Includes AI project and hub |
| **Azure OpenAI** | LLM model endpoint | Deploys gpt-4o model |
| **Cosmos DB** | Agent memory & state | NoSQL database |
| **Container Apps** | Backend API hosting | FastAPI application |
| **Container Registry** | Container image storage | Docker images |
| **Key Vault** | Secrets management | Connection strings |
| **Application Insights** | Monitoring & telemetry | Logs and metrics |

### Deployment Steps

#### Step 1: Configure Environment (Optional)

```bash
# Set custom environment name (default: macae)
azd env new my-workshop-env

# Configure VM credentials (if needed)
azd env set AZURE_ENV_VM_ADMIN_USERNAME <username>
azd env set AZURE_ENV_VM_ADMIN_PASSWORD <password>
```

#### Step 2: Deploy All Services

```bash
# Deploy infrastructure and application
azd up
```

You'll be prompted for:
- **Environment name**: Unique identifier (e.g., "workshop-demo")
- **Azure subscription**: Select your subscription
- **Location**: Choose a region (e.g., eastus2, swedencentral)

**Deployment takes 4-6 minutes**

#### Step 3: Verify Deployment

After successful deployment, you'll see:
```
✓ Provisioning Azure resources completed
✓ Deploying services completed

Deployed services:
- Frontend: https://<your-app>.azurewebsites.net
- Backend API: https://<your-backend>.azurecontainerapps.io
```

#### Step 4: Upload Team Configuration

Run the provided script to configure agent teams:

**PowerShell:**
```powershell
infra\scripts\Selecting-Team-Config-And-Data.ps1
```

**Bash:**
```bash
bash infra/scripts/selecting_team_config_and_data.sh
```

### Quota Check (Important!)

Before deploying, verify you have sufficient Azure OpenAI quota:

```bash
# Check current quota
az cognitiveservices account list-skus \
  --resource-group <your-rg> \
  --name <your-openai-resource>
```

The deployment requires:
- **GPT-4o**: 150K tokens per minute (TPM)
- **Region availability**: eastus2, swedencentral, uksouth, etc.

---

## 4. Understanding the Agent Framework

### Core Concepts

#### 4.1 Agent Framework Components

The **Microsoft Agent Framework** provides these key abstractions:

```python
from agent_framework import ChatAgent, ChatMessage, Role
from agent_framework_azure_ai import AzureAIAgentClient
```

**Key Classes:**
- `ChatAgent`: Represents an individual agent
- `ChatMessage`: Message format for agent communication
- `Role`: Defines agent role (user, assistant, system)
- `AzureAIAgentClient`: Client for Azure AI Foundry integration

#### 4.2 Agent Lifecycle

```python
# 1. Create agent client
client = AzureAIAgentClient(
    endpoint=project_endpoint,
    credential=DefaultAzureCredential()
)

# 2. Define agent
agent = ChatAgent(
    name="planner_agent",
    description="Plans task execution steps",
    instructions="You are an expert at breaking down complex tasks...",
    model=model_deployment_name
)

# 3. Execute agent
response = await agent.run(
    messages=[ChatMessage(role=Role.USER, content="Plan this task...")]
)

# 4. Process response
result = response.messages[-1].content
```

#### 4.3 Agent Tools

Agents can be equipped with tools:

```python
from agent_framework import HostedCodeInterpreterTool

# Code Interpreter for running Python code
code_tool = HostedCodeInterpreterTool()

# Azure AI Search for RAG scenarios
search_tool = AzureAISearchTool(
    connection_name="search-connection",
    index_name="documents-index"
)

# Create agent with tools
agent = ChatAgent(
    name="analyst_agent",
    tools=[code_tool, search_tool],
    # ... other configuration
)
```

### How It Differs from Direct OpenAI API

| Feature | Direct OpenAI API | Agent Framework |
|---------|------------------|-----------------|
| **Agent Management** | Manual state handling | Built-in lifecycle management |
| **Tool Integration** | Custom function calling | Pre-built tool abstractions |
| **Memory** | External implementation | Automatic thread management |
| **Deployment** | Self-hosted | Azure AI Foundry hosting |
| **Orchestration** | Custom logic | Framework-provided patterns |

**Example Comparison:**

**Direct OpenAI API:**
```python
import openai

response = openai.ChatCompletion.create(
    model="gpt-4",
    messages=[{"role": "user", "content": "Hello"}]
)
# Manual state management, tool calling, memory handling
```

**Agent Framework:**
```python
from agent_framework import ChatAgent

agent = ChatAgent(name="assistant", model="gpt-4")
response = await agent.run(messages=[...])
# Automatic state, tools, memory management
```

---

## 5. Building Your First Agent

### Exercise: Create a Simple Planning Agent

#### Step 1: Understand the Agent Template

Navigate to `src/backend/v4/magentic_agents/foundry_agent.py`:

```python
class FoundryAgentTemplate(AzureAgentBase):
    """Agent that uses Azure AI Search OR MCP tool + optional Code Interpreter."""
    
    def __init__(
        self,
        agent_name: str,
        agent_description: str,
        agent_instructions: str,
        use_reasoning: bool,
        model_deployment_name: str,
        project_endpoint: str,
        enable_code_interpreter: bool = False,
        # ... other parameters
    ):
        # Agent initialization
        pass
```

#### Step 2: Configure Your Agent

Create a simple agent configuration:

```python
# Example agent configuration
{
    "name": "task_planner",
    "description": "Breaks down complex tasks into actionable steps",
    "instructions": """
You are an expert task planner. When given a complex task:
1. Analyze the requirements
2. Break it into 3-5 clear steps
3. Identify dependencies between steps
4. Suggest responsible parties for each step

Always provide structured, actionable plans.
""",
    "model": "gpt-4o",
    "use_reasoning": false,
    "tools": []
}
```

#### Step 3: Test the Agent

You can test agents using the provided frontend or API directly:

**API Endpoint:**
```bash
POST http://localhost:8000/v4/chat
Content-Type: application/json

{
    "message": "Plan the launch of a new product feature",
    "team_id": "default",
    "thread_id": "test-thread-001"
}
```

### Understanding Agent Configuration Files

Agent teams are defined in JSON files located in `data/agent_teams/`:

```json
{
    "team_name": "Product Launch Team",
    "agents": [
        {
            "name": "planner_agent",
            "role": "lead",
            "description": "Plans the overall strategy",
            "instructions": "You are responsible for...",
            "model_deployment": "gpt-4o"
        },
        {
            "name": "executor_agent",
            "role": "worker",
            "description": "Executes planned tasks",
            "instructions": "You follow the plan and...",
            "model_deployment": "gpt-4o"
        }
    ],
    "orchestration": {
        "strategy": "sequential",
        "max_iterations": 5
    }
}
```

---

## 6. Orchestrating Multiple Agents

### Understanding Orchestration

The `OrchestrationManager` coordinates multiple agents:

```python
from v4.orchestration.orchestration_manager import OrchestrationManager

# Initialize orchestrator
orchestrator = OrchestrationManager(
    team_config=team_configuration,
    team_service=team_service,
    memory_store=database
)

# Execute multi-agent workflow
result = await orchestrator.process_message(
    user_message="Complete this complex task",
    thread_id="session-123"
)
```

### Orchestration Patterns

#### 1. Sequential Processing
Agents work one after another:
```
User Input → Agent 1 (Plan) → Agent 2 (Execute) → Agent 3 (Validate) → Output
```

#### 2. Parallel Processing
Multiple agents work simultaneously:
```
User Input → ┌─ Agent 1 (Research)
             ├─ Agent 2 (Analysis)
             └─ Agent 3 (Design)
                     ↓
              Aggregator Agent → Output
```

#### 3. Hierarchical Processing
Lead agent delegates to worker agents:
```
User Input → Lead Agent
                ↓
        ┌───────┼───────┐
    Worker 1  Worker 2  Worker 3
        └───────┴───────┘
                ↓
          Lead Agent → Output
```

### Exercise: Create a Multi-Agent Team

#### Scenario: Document Review Team

Create a team with three agents:

1. **Analyst Agent**: Reviews content for clarity
2. **Compliance Agent**: Checks regulatory requirements
3. **Summary Agent**: Aggregates findings

**Team Configuration:**

```json
{
    "team_name": "Document Review Team",
    "agents": [
        {
            "name": "content_analyst",
            "description": "Reviews document clarity and structure",
            "instructions": "Analyze the document for:\n- Clear structure\n- Logical flow\n- Completeness\nProvide specific improvement suggestions.",
            "model_deployment": "gpt-4o"
        },
        {
            "name": "compliance_checker",
            "description": "Validates regulatory compliance",
            "instructions": "Check the document against:\n- Industry standards\n- Legal requirements\n- Company policies\nFlag any compliance issues.",
            "model_deployment": "gpt-4o"
        },
        {
            "name": "summary_agent",
            "description": "Aggregates team findings",
            "instructions": "Consolidate inputs from other agents:\n1. Summarize key findings\n2. Prioritize issues\n3. Recommend actions",
            "model_deployment": "gpt-4o"
        }
    ],
    "orchestration": {
        "strategy": "sequential",
        "max_iterations": 3
    }
}
```

Save this as `data/agent_teams/document_review_team.json`

---

## 7. Testing and Running Locally

### Local Development Setup

#### Step 1: Set Up Backend

```bash
# Navigate to backend directory
cd src/backend

# Create virtual environment
python -m venv .venv

# Activate virtual environment
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate

# Install dependencies
pip install uv
uv sync
```

#### Step 2: Configure Environment Variables

Create `src/backend/.env` file:

```env
# Azure OpenAI
AZURE_OPENAI_ENDPOINT=https://<your-openai>.openai.azure.com/
AZURE_OPENAI_DEPLOYMENT_NAME=gpt-4o
AZURE_OPENAI_API_VERSION=2024-08-01-preview

# Azure AI Foundry
AZURE_AI_PROJECT_ENDPOINT=https://<your-project>.api.azureml.ms
AZURE_AI_AGENT_API_VERSION=2025-01-01-preview

# Cosmos DB
COSMOSDB_ENDPOINT=https://<your-cosmos>.documents.azure.com:443/
COSMOSDB_DATABASE=macae
COSMOSDB_CONTAINER=memory

# Local development
APP_ENV=dev
BACKEND_API_URL=http://localhost:8000
FRONTEND_SITE_NAME=http://127.0.0.1:3000
MCP_SERVER_ENDPOINT=http://localhost:9000/mcp

# Application Insights
APPLICATIONINSIGHTS_CONNECTION_STRING=<your-connection-string>
```

#### Step 3: Run Backend

```bash
# From src/backend
python app.py
```

Backend runs at: `http://localhost:8000`
API docs: `http://localhost:8000/docs`

#### Step 4: Set Up Frontend

```bash
# Navigate to frontend directory
cd src/frontend

# Install dependencies
npm install

# Build frontend
npm run build

# Install Python dependencies
pip install -r requirements.txt

# Run frontend server
python frontend_server.py
```

Frontend runs at: `http://localhost:3000`

#### Step 5: Test Your Agents

1. Open browser to `http://localhost:3000`
2. Select your agent team from dropdown
3. Enter a test message
4. Observe agent interactions in real-time

### Debugging Tips

#### Enable Debug Logging

Add to `.env`:
```env
UVICORN_LOG_LEVEL=debug
PYTHONPATH=./src/backend
```

#### Use VS Code Debugger

Create `.vscode/launch.json`:

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Debug Backend (FastAPI)",
            "type": "debugpy",
            "request": "launch",
            "program": "${workspaceFolder}/src/backend/app.py",
            "cwd": "${workspaceFolder}/src/backend",
            "console": "integratedTerminal",
            "justMyCode": false,
            "env": {
                "PYTHONPATH": "${workspaceFolder}/src/backend",
                "UVICORN_LOG_LEVEL": "debug"
            }
        }
    ]
}
```

#### Monitor Agent Interactions

Check Application Insights in Azure Portal:
1. Navigate to your Application Insights resource
2. View "Live Metrics" for real-time monitoring
3. Use "Logs" to query agent execution traces

---

## 8. Next Steps

### Extend Your Learning

1. **Add Custom Tools**
   - Implement custom tool interfaces
   - Integrate external APIs
   - Create domain-specific functions

2. **Advanced Orchestration**
   - Implement conditional branching
   - Add human-in-the-loop approvals
   - Create dynamic agent selection

3. **Production Deployment**
   - Set up authentication (see `docs/azure_app_service_auth_setup.md`)
   - Configure monitoring and alerts
   - Implement CI/CD pipelines

4. **Customize for Your Use Case**
   - Adapt agent instructions for your domain
   - Integrate with your data sources
   - Build custom frontend interfaces

### Resources

- **Agent Framework Documentation**: [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/)
- **Azure AI Foundry**: [Documentation](https://learn.microsoft.com/azure/ai-foundry/)
- **Sample Questions**: See `docs/SampleQuestions.md`
- **Troubleshooting**: See `docs/TroubleShootingSteps.md`

### Workshop Completion Checklist

- [ ] Deployed Azure services successfully
- [ ] Understood multi-agent architecture
- [ ] Created your first agent
- [ ] Configured a multi-agent team
- [ ] Tested agents locally
- [ ] Explored orchestration patterns
- [ ] Reviewed monitoring and debugging tools

### Clean Up Resources

When done, remove all Azure resources:

```bash
azd down
```

---

## Appendix: Common Issues and Solutions

### Issue: Deployment Fails with Quota Error

**Solution:**
```bash
# Check quota availability
az cognitiveservices account list-skus \
  --resource-group <rg-name> \
  --name <openai-resource>

# Request quota increase in Azure Portal
```

### Issue: Agent Not Responding

**Checklist:**
1. Verify Azure OpenAI endpoint is accessible
2. Check agent configuration in team JSON
3. Review backend logs: `docker logs <container-id>`
4. Confirm Cosmos DB connection

### Issue: Local Environment Variables Not Loading

**Solution:**
```bash
# Verify .env file location
ls src/backend/.env

# Check environment variables are loaded
python -c "from dotenv import load_dotenv; load_dotenv(); import os; print(os.getenv('AZURE_OPENAI_ENDPOINT'))"
```

---

## Summary

You've learned to:
- ✅ Deploy Azure services for multi-agent applications
- ✅ Understand the Microsoft Agent Framework
- ✅ Create and configure individual agents
- ✅ Orchestrate multiple agents for complex tasks
- ✅ Test and debug locally
- ✅ Prepare for production deployment

**Next Steps:** Start customizing agents for your specific business scenarios!

---

*Last Updated: December 2024*
*Workshop Version: 1.0*
