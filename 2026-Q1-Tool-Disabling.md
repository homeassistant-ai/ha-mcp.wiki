# Tool Disabling: Selective Tool Management

## Overview

Simple toggle system to disable ha-mcp tools that are redundant with Home Assistant Core MCP implementation. When Core Integration is active, users can choose to disable ha-mcp tools that duplicate Core functionality to avoid having two tools that do the same thing.

## Current State Analysis

### ha-mcp Tool Architecture
- **Registry Pattern**: `ToolsRegistry` manages 20+ MCP tools
- **Tool Categories**: Search, device control, convenience tools
- **Core Integration**: With Core Integration, some tools may be redundant

### Redundancy Problem
- **Duplicate Functionality**: ha-mcp and Core may both provide entity control tools
- **User Confusion**: Multiple tools for same operation
- **Performance**: Unnecessary tool registration overhead

## Technical Requirements

### 1. Configuration System

```python
# src/homeassistant_mcp/config.py (additions)
class ToolDisablingSettings(BaseModel):
    """Settings for disabling redundant tools."""
    disable_redundant_tools: bool = False
    redundant_tools: list[str] = [
        "ha_call_service",  # If Core has equivalent
        "ha_get_entity_state",  # If Core has equivalent
        "ha_set_state"  # If Core has equivalent
    ]

class GlobalSettings(BaseSettings):
    # ... existing settings ...
    tool_disabling: ToolDisablingSettings = ToolDisablingSettings()
```

#### Environment Configuration
```env
# .env additions
DISABLE_REDUNDANT_TOOLS=true
REDUNDANT_TOOLS=["ha_call_service", "ha_get_entity_state"]
```

### 2. Simple Registry Enhancement

#### Conditional Tool Registration
```python
# src/homeassistant_mcp/tools/registry.py (modifications)
class ToolsRegistry:
    def register_all_tools(self) -> None:
        """Register tools, skipping redundant ones if Core integration is active."""
        self._register_smart_search_tools()
        self._register_device_control_tools()
        self._register_convenience_tools()

    def _should_register_tool(self, tool_name: str) -> bool:
        """Check if tool should be registered based on redundancy settings."""
        settings = self.server.settings.tool_disabling

        if not settings.disable_redundant_tools:
            return True

        if tool_name in settings.redundant_tools:
            # Check if Core integration is active
            core_integration = getattr(self.server.settings, 'enable_core_integration', False)
            if core_integration:
                logger.info(f"⏹️ Skipping redundant tool: {tool_name} (Core equivalent available)")
                return False

        return True
```

### 3. Management Tools

#### Simple Toggle Commands
```python
@log_tool_usage
async def ha_list_redundant_tools() -> str:
    """List tools that can be disabled due to Core integration."""

@log_tool_usage
async def ha_toggle_redundant_tools(enable: bool = True) -> str:
    """Enable or disable redundant tools."""
```

## Implementation Strategy

### Phase 1: Basic Toggle System
1. **Configuration Settings**: Add redundant tool configuration
2. **Registry Modification**: Modify tool registration to check redundancy
3. **Core Integration Check**: Detect when Core MCP integration is active

### Phase 2: Management Interface
1. **Toggle Commands**: Simple enable/disable commands
2. **Status Tools**: List redundant and active tools
3. **Configuration Persistence**: Save toggle state

## Dependencies

- **Core Integration**: Required to detect when Core MCP tools are available

## Benefits

- **Avoid Duplication**: No two tools doing the same thing
- **Cleaner Interface**: Reduced tool clutter for users
- **Performance**: Fewer registered tools when redundant

This simple toggle system ensures users don't have duplicate tools when using both ha-mcp and Core MCP implementations.