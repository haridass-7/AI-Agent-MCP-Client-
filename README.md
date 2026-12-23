# n8n GitHub AI Agent (MCP Client)

An AI Agent workflow built in **n8n** that connects directly to GitHub repositories using the **Model Context Protocol (MCP)**. Instead of manually configuring separate REST API calls for each GitHub action, this workflow uses the **MCP Client Tool** node to authenticate with GitHub's remote MCP server and give the agent dynamic access to repository tools through natural language.

## Overview

This workflow lets you chat with an AI Agent that can interact with your GitHub account securely using a Personal Access Token (PAT) and **Bearer Auth** over **HTTP Streamable** transport.

### Architecture

- **Chat Trigger (`chat`)**: Entry point for user messages and prompts.
- **AI Agent**: Orchestrates reasoning, maintains context, and decides when to call MCP tools.
- **OpenAI Chat Model**: Powers natural language understanding and tool-calling decisions.
- **Simple Memory**: Preserves conversation history for follow-up questions.
- **MCP Client Tool**: Connects to `https://api.githubcopilot.com/mcp/` to expose GitHub tools to the agent.

## Configuration

| Parameter | Value |
| :--- | :--- |
| **Endpoint** | `https://api.githubcopilot.com/mcp/` |
| **Server Transport** | `HTTP Streamable` |
| **Authentication** | `Bearer Auth` |
| **Credential** | GitHub Personal Access Token (PAT) |
| **Tools to Include** | `All` (or `Selected` to restrict specific tools) |

## Setup Guide

### 1. Generate a GitHub Personal Access Token (PAT)
1. Go to **GitHub → Settings → Developer settings → Personal access tokens**.
2. Create a **Fine-grained token** (recommended) or a classic token.
3. Grant only the repository access and permissions your agent needs (e.g., **Contents: Read-only**, **Issues: Read and write**).
4. Copy the generated token.

### 2. Configure the MCP Client Tool in n8n
1. Open the **MCP Client** node attached to the **AI Agent** tool port.
2. Set **Endpoint** to `https://api.githubcopilot.com/mcp/`.
3. Set **Server Transport** to **HTTP Streamable**.
4. Set **Authentication** to **Bearer Auth**.
5. Create a new **Bearer Auth** credential and paste your GitHub PAT.
6. Set **Tools to Include** to **All** (or choose **Selected** to limit the exposed tool schemas).

### 3. Run the Workflow
1. Save your n8n workflow.
2. Open the built-in Chat window in n8n.
3. Start asking questions about your repositories, issues, or code.

## Troubleshooting Authentication Errors

- **401 Unauthorized / Invalid Credentials**: Verify that your GitHub PAT is pasted correctly inside the **Bearer Auth** credential (without extra spaces) and that the token has not expired.
- **403 Forbidden / Missing Access**: Check that your token includes the required scopes or repository selections for the action the AI Agent is attempting.
- **Transport Mismatch**: Ensure **Server Transport** is set to **HTTP Streamable** when connecting to the remote GitHub MCP endpoint.

## Security Best Practices

- Always store your GitHub PAT inside n8n's encrypted credentials—never hardcode tokens in prompts, nodes, or public repositories.
- Follow the principle of least privilege by scoping fine-grained tokens to only the repositories your workflow needs.
- Consider changing **Tools to Include** from `All` to `Selected` in production to limit unnecessary actions and reduce token usage.

## License

MIT
