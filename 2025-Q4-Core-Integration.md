# Core Integration: Home Assistant Core MCP Server Integration

## Overview

Seamless integration with Home Assistant's native MCP server to deliver the best of both worlds: native HA features combined with ha-mcp's enhancements. This creates a unified MCP ecosystem where users can choose between standalone operation (current ha-mcp) and native Home Assistant integration (Core), with the ability to combine both approaches for enhanced functionality.

## Current State Analysis

### ha-mcp Implementation (FastMCP-based)
- **Architecture**: Standalone FastMCP server with `HomeAssistantSmartMCPServer`
- **Transport**: stdio/HTTP with FastMCP protocol handling
- **Tools**: 20+ comprehensive tools via `ToolsRegistry`
- **Features**: Fuzzy search, WebSocket monitoring, device control, convenience tools
- **Deployment**: External server connecting via REST API + WebSocket

### Core Implementation (Native Integration)
- **Architecture**: Home Assistant custom integration (`mcp_server` domain)
- **Transport**: Server-Sent Events (SSE) over HTTP endpoints
- **Tools**: Exposes Home Assistant's native LLM API tools
- **Features**: Native integration, built-in security, automatic tool discovery
- **Deployment**: Integrated within Home Assistant Core

## Technical Requirements

### 1. Protocol Bridge Architecture

#### Core Integration Module
```python
# src/homeassistant_mcp/integrations/core_bridge.py
class CoreMCPBridge:
    """Bridge between ha-mcp FastMCP and Core MCP Server."""

    def __init__(self, core_endpoint: str, session_config: dict):
        self.core_endpoint = core_endpoint  # SSE endpoint
        self.session_config = session_config
        self.sse_client = None

    async def establish_session(self) -> str:
        """Establish SSE session with Core MCP server."""

    async def proxy_tool_call(self, tool_name: str, args: dict) -> Any:
        """Proxy tool calls to Core MCP server."""

    async def sync_tool_definitions(self) -> list[Tool]:
        """Sync tool definitions from Core MCP server."""
```

#### Hybrid Tool Registry
```python
# src/homeassistant_mcp/tools/hybrid_registry.py
class HybridToolsRegistry(ToolsRegistry):
    """Extended registry supporting both FastMCP and Core tools."""

    def __init__(self, server, core_bridge: CoreMCPBridge = None):
        super().__init__(server)
        self.core_bridge = core_bridge
        self.core_tools = {}
        self.tool_sources = {}  # Track tool origins

    async def register_core_tools(self):
        """Register tools from Core MCP server."""

    async def route_tool_call(self, tool_name: str, args: dict):
        """Route tool calls to appropriate handler."""
```

### 2. Configuration Integration

#### Settings Extension
```python
# src/homeassistant_mcp/config.py (additions)
class GlobalSettings(BaseSettings):
    # ... existing settings ...

    # Core MCP Integration
    enable_core_integration: bool = False
    core_mcp_endpoint: str = "http://localhost:8123/mcp_server/sse"
    core_auth_token: str = ""
    hybrid_mode: Literal["replace", "augment", "fallback"] = "augment"
    core_tool_prefix: str = "core_"
    sync_interval: int = 300  # seconds
```

#### Mode Definitions
- **replace**: Use only Core tools, ha-mcp acts as enhanced client
- **augment**: Combine ha-mcp tools + Core tools (default)
- **fallback**: Use Core tools when ha-mcp tools fail

### 3. Enhanced Tool Integration

#### Tool Synchronization Service
```python
# src/homeassistant_mcp/integrations/tool_sync.py
class ToolSynchronizationService:
    """Manages tool synchronization between ha-mcp and Core."""

    async def sync_tools(self):
        """Periodically sync tool definitions."""

    async def handle_tool_conflicts(self, jld_tools: list, core_tools: list):
        """Resolve conflicts between tool definitions."""

    async def create_unified_tool_list(self) -> list[Tool]:
        """Create unified tool list with proper namespacing."""
```

#### Core Tool Wrapper
```python
# src/homeassistant_mcp/tools/core_wrapper.py
@log_tool_usage
async def core_tool_wrapper(
    tool_name: str,
    bridge: CoreMCPBridge,
    **kwargs
) -> str:
    """Generic wrapper for Core MCP tools."""
    try:
        result = await bridge.proxy_tool_call(tool_name, kwargs)
        return json.dumps(result, indent=2)
    except Exception as e:
        return f"Core tool error: {str(e)}"
```

### 4. Authentication & Security

#### Token Management
```python
# src/homeassistant_mcp/integrations/auth.py
class CoreAuthManager:
    """Manages authentication with Core MCP server."""

    def __init__(self, ha_client: HomeAssistantClient):
        self.ha_client = ha_client

    async def get_core_session_token(self) -> str:
        """Get session token for Core MCP access."""

    async def validate_core_access(self) -> bool:
        """Validate access to Core MCP endpoints."""
```

#### Permission Bridging
- Map ha-mcp configuration to Core LLM API permissions
- Ensure tool access follows both ha-mcp and Core security models
- Handle authentication token rotation

### 5. Enhanced Features

#### Bidirectional Tool Discovery
```python
# New MCP tools for Core integration
@log_tool_usage
async def ha_discover_core_tools(
    include_descriptions: bool = True,
    filter_domains: list[str] = None
) -> str:
    """Discover available Core MCP tools."""

@log_tool_usage
async def ha_execute_core_tool(
    tool_name: str,
    parameters: dict,
    timeout: int = 30
) -> str:
    """Execute a Core MCP tool with parameters."""

@log_tool_usage
async def ha_compare_tool_capabilities(
    jld_tool: str,
    core_tool: str = None
) -> str:
    """Compare capabilities between ha-mcp and Core tools."""
```

#### Advanced Integration Features
```python
@log_tool_usage
async def ha_sync_llm_context(
    sync_conversation_history: bool = False,
    sync_preferences: bool = True
) -> str:
    """Sync LLM context between ha-mcp and Core."""

@log_tool_usage
async def ha_manage_integration_mode(
    mode: Literal["replace", "augment", "fallback"],
    tool_filter: list[str] = None
) -> str:
    """Dynamically change integration mode."""
```

## Implementation Strategy

### Phase 1: Core Bridge Foundation
1. **SSE Client Implementation**: Build robust SSE client for Core communication
2. **Protocol Translation**: Handle MCP message format differences
3. **Basic Tool Proxying**: Route simple tool calls to Core server
4. **Authentication Setup**: Implement Core server authentication

### Phase 2: Hybrid Registry
1. **Tool Discovery**: Auto-discover Core tools on startup
2. **Conflict Resolution**: Handle duplicate tool names with prefixing
3. **Dynamic Registration**: Register Core tools as ha-mcp MCP tools
4. **Error Handling**: Graceful fallbacks for Core unavailability

### Phase 3: Advanced Features
1. **Bidirectional Sync**: Two-way tool capability sharing
2. **Context Sharing**: Share conversation context between systems
3. **Performance Optimization**: Cache Core responses, batch operations
4. **Monitoring**: Integration health monitoring and metrics

### Phase 4: Production Features
1. **High Availability**: Handle Core server restarts/updates
2. **Configuration Management**: Hot-reload integration settings
3. **Security Hardening**: Token rotation, permission validation
4. **Documentation**: Complete integration guide and examples

## Configuration Examples

### Basic Augmentation Mode
```env
# .env additions
ENABLE_CORE_INTEGRATION=true
CORE_MCP_ENDPOINT=http://localhost:8123/mcp_server/sse
CORE_AUTH_TOKEN=eyJhbGciOiJIUzI1NiIs...
HYBRID_MODE=augment
CORE_TOOL_PREFIX=core_
```

### Tool Filtering Configuration
```python
# Advanced configuration
CORE_INTEGRATION = {
    "enabled": True,
    "endpoint": "http://localhost:8123/mcp_server/sse",
    "mode": "augment",
    "tool_mapping": {
        "ha_call_service": "core_call_service",  # Use Core version
        "ha_get_state": "jld_get_state",         # Use ha-mcp version
    },
    "excluded_core_tools": ["conversation.process"],
    "sync_interval": 300
}
```

## User Experience

### Transparent Operation
- Users interact with unified tool set without knowing origins
- Automatic failover from ha-mcp to Core tools when appropriate
- Clear tool provenance in responses when requested

### Configuration Flexibility
- Simple enable/disable toggle for Core integration
- Multiple integration modes for different use cases
- Per-tool routing configuration for advanced users

### Enhanced Capabilities
- Access to Home Assistant's latest LLM API features
- Reduced external dependencies for certain operations
- Native Home Assistant security and permission models

## Integration Benefits

### For Users
- **Best of Both Worlds**: Combine ha-mcp's advanced features with Core's native integration
- **Future-Proof**: Automatically gain access to new Core MCP features
- **Simplified Setup**: Optionally reduce external server complexity
- **Enhanced Security**: Leverage Home Assistant's built-in security

### For Developers
- **API Completeness**: Access to both REST API and internal Home Assistant APIs
- **Testing Flexibility**: Test against both external and internal MCP implementations
- **Feature Development**: Focus on unique ha-mcp features while leveraging Core basics
- **Community Benefits**: Contribute improvements back to Home Assistant Core

## Technical Considerations

### Performance Impact
- Additional HTTP overhead for Core tool calls
- Caching strategies to minimize latency
- Async operation to prevent blocking
- Connection pooling for SSE sessions

### Compatibility Requirements
- Home Assistant 2024.12+ (Core MCP Server availability)
- MCP protocol version alignment
- Graceful degradation for older HA versions
- Forward compatibility planning

### Testing Strategy
- Mock Core MCP server for unit tests
- Integration tests with real Core server
- Performance benchmarks for hybrid operations
- Failure scenario testing (Core unavailable, auth issues)

## Success Metrics

- **Tool Coverage**: >95% Core tool compatibility
- **Performance**: <100ms additional latency for Core tools
- **Reliability**: 99.9% successful Core tool routing
- **User Adoption**: Opt-in rate for Core integration feature
- **Issue Resolution**: Zero critical integration bugs in production

This integration positions ha-mcp as the premium MCP server experience while maintaining compatibility and leveraging Home Assistant's native capabilities.