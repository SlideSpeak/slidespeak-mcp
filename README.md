# SlideSpeak MCP server

Generate PowerPoint presentations from a prompt or a document in an MCP client. The hosted service uses SlideSpeak API credits. You can also run the Python server in this repository on your own machine.

## Connect Claude Desktop to the hosted MCP

1. Open **Plugins** in the Claude sidebar, or **Customize → Connectors** on the older menu. Add a custom web connector. On a team account, an owner may need to add SlideSpeak in **Organization settings → Connectors** first.
2. Name the connector **SlideSpeak** and enter `https://mcp.slidespeak.co/mcp`.
3. Continue to authentication and sign in to SlideSpeak. If Claude asks how to identify the OAuth client, choose **Register automatically**. Check the requesting client and account, then select **Authorize**.
4. In a chat with the connector enabled, ask Claude to list your SlideSpeak presentation templates.

For file limits, API credits and download steps, see [Connect SlideSpeak to an MCP client](https://slidespeak.co/help/articles/how-do-i-connect-slidespeak-to-an-mcp-client).

### Use an API key with a local bridge

If you have a SlideSpeak API key and your client launches MCP servers from a desktop config file, install [Node.js](https://nodejs.org/en/download) and add this entry to `claude_desktop_config.json`. Replace the placeholder with your own API key and keep this file private.

```json
{
  "mcpServers": {
    "slidespeak": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://mcp.slidespeak.co/mcp",
        "--header",
        "Authorization:${AUTH_HEADER}"
      ],
      "env": { "AUTH_HEADER": "Bearer YOUR-SLIDESPEAK-API-KEY" },
      "timeout": 300000
    }
  }
}
```

### Docker

This will allow you to run the MCP Server on your own computer. This approach requires Docker to be installed on your system.

([Download Docker Desktop for free here](https://docs.docker.com/get-started/introduction/get-docker-desktop/))

```json
{
  "mcpServers": {
    "slidespeak": {
      "command": "docker",
      "args": [
        "run",
        "-i",
        "--rm",
        "-e",
        "SLIDESPEAK_API_KEY",
        "slidespeak/slidespeak-mcp:latest"
      ],
      "env": {
        "SLIDESPEAK_API_KEY": "YOUR-SLIDESPEAK-API-KEY-HERE"
      }
    }
  }
}
```

## Getting an API key

Open [Developer settings](https://app.slidespeak.co/settings/developer) if your SlideSpeak account has API key access. To try the public MCP with trial credits, use browser sign-in and ask the connected client to check your API balance.

## Development of SlideSpeak MCP

The following information is related to development of the SlideSpeak MCP. These steps are not needed to use the MCP.

### Building the Docker Image

This is for local testing, if you want to publish a new docker container check out the "Making a new version" section
below.

```bash
docker build . -t slidespeak/slidespeak-mcp:TAG-HERE
```

### Development

#### Install uv

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

#### Create virtual environment and activate it

uv venv
source .venv/bin/activate

#### Install dependencies

```bash
uv pip install -r requirements.txt
```

### Using the server directly without Docker

Add the following to your claude_desktop_config.json:

```json
{
  "mcpServers": {
    "slidespeak": {
      "command": "/path/to/.local/bin/uv",
      "args": [
        "--directory",
        "/path/to/slidespeak-mcp",
        "run",
        "slidespeak.py"
      ],
      "env": {
        "SLIDESPEAK_API_KEY": "API-KEY-HERE"
      }
    }
  }
}
```

### Making a new release

Version naming should be in the format of `MAJOR.MINOR.PATCH` (e.g., `1.0.0`).

The version needs to be updated in the following files:

- pyproject.toml -> version
- slidespeak.py -> USER_AGENT

Make a new release in GitHub and tag it with the version number.
This will trigger a GitHub Action.
The release will be automatically built and pushed to Docker Hub.

https://hub.docker.com/r/slidespeak/slidespeak-mcp
