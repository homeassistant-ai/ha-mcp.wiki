# P1-HA-Addon: Package as Home Assistant Add-on

## Overview

Create a native Home Assistant add-on for seamless integration, providing zero-friction installation and HA ecosystem presence. The add-on will automatically discover Home Assistant connection details and integrate with the add-on store if possible.

## Current State Analysis

### Current State
- **Manual Setup**: Requires Python environment and manual configuration
- **External Deployment**: Runs outside Home Assistant ecosystem
- **Manual Token Management**: Users must create and configure tokens manually
- **No Auto-discovery**: Cannot automatically find Home Assistant URL/credentials

### Dependencies & Goals
- **Docker Image Deployment**: Requires P1-Docker-Image completion
- **Supervisor API Integration**: Leverage Home Assistant Supervisor APIs
- **Token/URL Discovery**: Find the way to get Home Assistant token and URL automatically
- **Store Integration**: Find how to get in the add-on store (if possible)

## Feature Requirements

### Core Add-on Features

#### 1. Add-on Configuration Structure
```yaml
# config.yaml - Add-on metadata
name: "Home Assistant MCP Server"
description: "AI assistant integration via Model Context Protocol (MCP)"
version: "1.0.0"
slug: "homeassistant-mcp"
arch:
  - aarch64
  - amd64
  - armhf
image: "homeassistant-mcp/addon-{arch}"
url: "https://github.com/jleclanche/homeassistant-mcp"
init: false
host_network: false
hassio_api: true
auth_api: true
supervisor_api: true
```

**Key Features:**
- **Automatic Discovery**: Uses Supervisor API to discover HA URL and generate tokens
- **Zero Configuration**: Minimal user configuration required
- **Native Integration**: Full integration with Home Assistant Supervisor
- **Secure**: Uses internal APIs for authentication

#### 2. Auto-Discovery Implementation
```python
# addon/discovery.py - Automatic Home Assistant discovery
class HADiscovery:
    async def get_ha_connection_info(self):
        """Discover HA URL and create authentication token."""
        # Use Supervisor API to get HA info
        supervisor_api = os.getenv('SUPERVISOR_TOKEN')

        # Get Home Assistant URL
        ha_url = await self._get_ha_url_from_supervisor()

        # Generate or retrieve authentication token
        auth_token = await self._create_or_get_auth_token()

        return {
            'url': ha_url,
            'token': auth_token
        }
```

**Discovery Process:**
- **URL Detection**: Automatically detect Home Assistant URL via Supervisor API
- **Token Generation**: Create long-lived access tokens programmatically
- **Permission Setup**: Configure appropriate permissions for MCP operations
- **Validation**: Test connection before starting MCP server

#### 3. Add-on Store Integration Research
**Investigation Areas:**
- **Official Store Requirements**: Research Home Assistant add-on store submission process
- **Quality Standards**: Understand code quality and security requirements
- **Review Process**: Document submission and approval workflow
- **Community Store Options**: Explore alternative distribution channels if official store isn't viable
- **Third-party Repositories**: HACS or custom repository as fallback options

## Implementation Approach

### Phase 1: Basic Add-on Structure
1. **Docker Integration**: Build on P1-Docker-Image foundation
2. **Add-on Scaffold**: Create basic Home Assistant add-on structure
3. **Supervisor API**: Implement connection to Home Assistant APIs
4. **Basic Discovery**: Implement URL and token discovery mechanisms

### Phase 2: Store Integration Research
1. **Requirements Analysis**: Document official add-on store requirements
2. **Quality Assessment**: Ensure code meets Home Assistant standards
3. **Submission Process**: Research and document submission workflow
4. **Alternative Channels**: Identify backup distribution options

### Phase 3: Zero-Configuration Experience
1. **Auto-Discovery**: Complete automatic Home Assistant detection
2. **Token Management**: Implement secure token generation and storage
3. **Validation**: Add connection testing and error handling
4. **User Experience**: Create simple, intuitive configuration interface

This add-on will significantly lower the barrier to entry for Home Assistant users wanting to integrate AI assistants via MCP.