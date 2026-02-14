# .NET Development in Claude Code Web

This repository demonstrates how to set up a .NET development environment in Claude Code Web, including handling proxy authentication for NuGet package restoration.

## The Problem

Claude Code Web runs in a sandboxed environment with network access routed through an authenticated proxy. While most tools respect standard proxy environment variables (`HTTP_PROXY`, `HTTPS_PROXY`), .NET's `HttpClient` does not properly handle proxy credentials from these environment variables. This causes `dotnet restore` and other NuGet operations to fail with authentication errors.

## The Solution

This repository provides a complete solution using a SessionStart hook that:

1. Installs .NET SDK 10.0
2. Configures NuGet to use a local proxy at `localhost:8888`
3. Starts a Python-based proxy forwarder that handles authentication

The proxy forwarder accepts unauthenticated connections on localhost and forwards them to the Claude Code proxy with proper authentication headers, effectively bridging the gap between .NET's limited proxy support and the authenticated proxy environment.

## Repository Structure

```
.claude/
├── settings.json                    # Configures the SessionStart hook
└── hooks/
    ├── install-dotnet.sh            # Installs .NET SDK and starts proxy
    └── nuget-proxy-forwarder.py     # Local proxy with auth forwarding
```

## How It Works

### 1. SessionStart Hook (`.claude/settings.json`)

The hook automatically runs when a Claude Code Web session starts:

```json
{
  "hooks": {
    "SessionStart": [
      {
        "matcher": "startup",
        "hooks": [
          {
            "type": "command",
            "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/install-dotnet.sh"
          }
        ]
      }
    ]
  }
}
```

### 2. .NET Installation Script (`install-dotnet.sh`)

This script:
- Detects if running in a Claude Code Web environment (`CLAUDE_CODE_REMOTE=true`)
- Downloads and installs .NET SDK 10.0 to `~/.dotnet`
- Adds .NET to the PATH via `CLAUDE_ENV_FILE`
- Configures NuGet to use `http://127.0.0.1:8888` as proxy
- Starts the proxy forwarder as a background daemon

NuGet configuration (written to `~/.nuget/NuGet/NuGet.Config`):
```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <packageSources>
    <add key="nuget.org" value="https://api.nuget.org/v3/index.json" protocolVersion="3" />
  </packageSources>
  <config>
    <add key="http_proxy" value="http://127.0.0.1:8888" />
    <add key="https_proxy" value="http://127.0.0.1:8888" />
  </config>
</configuration>
```

### 3. Proxy Forwarder (`nuget-proxy-forwarder.py`)

A lightweight Python proxy that:
- Listens on `127.0.0.1:8888` for HTTP CONNECT requests
- Extracts proxy credentials from `HTTP_PROXY`/`HTTPS_PROXY` environment variables
- Forwards requests to the real proxy with proper `Proxy-Authorization` headers
- Establishes bidirectional tunnels for SSL/TLS connections

## Usage

### Setting Up a New Repository

1. Copy the `.claude` folder to your .NET repository:
   ```bash
   cp -r .claude /path/to/your/dotnet/project/
   ```

2. Commit the `.claude` folder to your repository:
   ```bash
   git add .claude
   git commit -m "Add Claude Code Web .NET setup"
   ```

3. Open the repository in Claude Code Web - the hook will run automatically

### Verifying the Setup

After the SessionStart hook runs, you should see:
```
.NET SDK version 10.0.103 installed successfully at /root/.dotnet/dotnet
NuGet configuration updated at /root/.nuget/NuGet/NuGet.Config
Starting NuGet proxy forwarder on localhost:8888...
Proxy forwarder started successfully
```

Check the installation:
```bash
dotnet --info
```

### Using .NET Commands

Once set up, all standard .NET commands work normally:

```bash
# Create a new project
dotnet new console -n MyApp

# Restore packages (uses the proxy forwarder)
dotnet restore

# Build
dotnet build

# Run
dotnet run
```

## Customization

### Different .NET Version

Edit `install-dotnet.sh` and change the `DOTNET_VERSION` variable:
```bash
DOTNET_VERSION="9.0"  # or "8.0", "7.0", etc.
```

### Additional Tools

Add more installation commands to `install-dotnet.sh`:
```bash
# Install global tools
dotnet tool install -g dotnet-ef
dotnet tool install -g dotnet-format
```

### Proxy Port

If port 8888 is in use, change it in both files:

In `install-dotnet.sh`:
```bash
<add key="http_proxy" value="http://127.0.0.1:9999" />
```

In `nuget-proxy-forwarder.py`:
```python
server.bind(('127.0.0.1', 9999))
```

## Troubleshooting

### NuGet restore fails with connection errors

Check if the proxy forwarder is running:
```bash
pgrep -f nuget-proxy-forwarder.py
```

If not running, start it manually:
```bash
python3 .claude/hooks/nuget-proxy-forwarder.py &
```

### .NET not in PATH

Source the environment file:
```bash
source "$CLAUDE_ENV_FILE"
```

Or manually add to PATH:
```bash
export DOTNET_ROOT="$HOME/.dotnet"
export PATH="$PATH:$HOME/.dotnet"
```

### Hook doesn't run automatically

Verify the hook configuration:
```bash
cat .claude/settings.json
```

Ensure the script is executable:
```bash
chmod +x .claude/hooks/install-dotnet.sh
```

## How This Helps

This setup enables full .NET development workflows in Claude Code Web:
- Create and scaffold new projects
- Restore NuGet packages from public and private feeds
- Build, test, and run .NET applications
- Use .NET global tools
- Work with Entity Framework, ASP.NET Core, and other frameworks

## Technical Details

### Why Not Use System Proxy Settings?

.NET's `HttpClient` on Linux uses `curl`/`libcurl` for HTTP operations in some configurations, but the default implementation doesn't properly parse and apply proxy credentials from `HTTP_PROXY` URLs like `http://user:pass@proxy:port`. The proxy forwarder solves this by:

1. Accepting simple unauthenticated connections from .NET
2. Handling the credential extraction and header formatting
3. Maintaining the tunnel connection for SSL/TLS

### Security Considerations

The proxy forwarder:
- Only listens on `127.0.0.1` (localhost) - not accessible externally
- Runs in the same sandboxed environment as your code
- Forwards credentials already available in environment variables
- Shuts down when the session ends

## License

MIT License - see LICENSE file for details

## Contributing

This is a reference implementation. Feel free to adapt it for your specific needs. Common customizations include:
- Different .NET SDK versions
- Additional build tools (MSBuild, specific workloads)
- Private NuGet feed configurations
- Multi-runtime installations (e.g., .NET 8 + .NET 10)
