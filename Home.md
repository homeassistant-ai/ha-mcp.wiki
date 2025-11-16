# Home Assistant MCP Server - Development Roadmap


## Random Ideas

### 1
This idea: https://github.com/hpohlmann/home-assistant-mcp?tab=readme-ov-file#dynamic-entity-exposure
Could be done with elicitation or with conversation.process.

2025-11 : tried to make it work, but here is the problems:
- Kind of hard to get one shots
- the agents are too cautious. (Codex have instructions to "inspect before acting". Claude on Desktop is favoring other tools to know more before acting)
- Could be tried later again by only enabling this tool or with a dedicated MCP.

here is a base for the spec: 

<details>
<summary><b>Spec</b></summary>
Add a new MCP tool that lets an AI run a Home Assistant script by name, while automatically filling in “placeholder” variables with real entity IDs.

The tool itself creates a temporary script in Home Assistant from the provided script definition (actions + optional metadata); you do not create or store the script in HA ahead of time. Scripts define placeholders (like TARGET_LIGHT) plus search hints (names/keywords, optional weights, minimum confidence, optional fallback entity, and result limit) in a small manifest structure passed to the tool. When the tool is called, it fetches all HA entities and uses fuzzy matching (on entity_id, friendly_name, domain), combining the weighted search terms to pick the best entity for each placeholder. If a placeholder has a clearly best match above the confidence threshold, the tool resolves it automatically and remembers that choice for future calls; if it’s ambiguous, it returns an “elicitation” response with candidate entities, guidance text, and an elicitation_state token so the client can ask the user to choose or refine search terms, up to a small round limit. Once all placeholders are resolved, the tool calls script.turn_on on the temporary script with a variables map {placeholder_id: entity_id} plus any extra script_args, then deletes the temporary script from Home Assistant and returns a structured result describing resolution details and script execution status. The tool’s user-facing description (schema/metadata) should clearly explain this flow and include a couple of brief usage examples (e.g., a one-off light-control script and an example that goes through an elicitation step).

ref: https://gofastmcp.com/servers/elicitation.md

</details>


### 2

when in a addon, backup using git instead of full backup feature
when in a addon, use a self-containned git-versionned yaml file system to get fast revision of automation
when in a addon, use a self-containned git-versionned custom_component to make advanced automations

###  3

**BACKUP_HINT auto-detection ideas:**
- Detect operation type (delete vs modify)
- Check if entity definition can be fetched
- Parse user's HA backup schedule
- Track time since last backup
- Identify first operation of day/session

### 4

Update the roadmap for when the native MCP server will have more tools : we should integrate with it rather than duplicate.

## Overview

This roadmap outlines the development path for enhancing the Home Assistant MCP Server. The roadmap is organized by priority levels (P1-P4) and focuses on expanding capabilities, improving user experience, and strengthening ecosystem integration.

## Priorities

### P1: Foundation & Distribution

#### P1-WebSocket-Events: Real-time Event Processing
- **Objective**: WebSocket event filtering and data streaming
- **Dependencies**: Event processor architecture, pattern recognition
- **Success Criteria**: can look back the events in the past minutes and can also listen for n seconds before getting back
- **Notes**: We could use elicitation to ask to continue listening or not and for how much seconds. we can use progress fast mcp feature to stream the info back to the client
- **[📋 Detailed Specification](2025-Q3-WebSocket-Events)**

### P2: Advanced Features & Integration

#### P2-MCP-Resources: Resource Endpoints
- **Objective**: resource system with entity data access
- **Dependencies**: some understanding of how resources are used by LLM
- **[📋 Detailed Specification](2025-Q4-MCP-Resources)**

#### P2-Token-Efficiency: Response Optimization
- **Objective**: Field filtering and response optimization for AI interactions (prevent wall of json answers to mcp tools)
- **Notes**: verbosity system? the client can ask for specific fields or short-long answers?
- **Dependencies**: stats on response length by tool (can be generated with an automated performance test. make a small, medium and large home setup. run the tests and get stats on the tool uses.)
- **Success Metrics**: 50% token reduction on large home assistant instance
- **[📋 Detailed Specification](2025-Q4-Token-Efficiency)**

### P3: Ecosystem & Management


### P4: Innovation & Community

#### P4-Register-with-More-MCP-Registries
- **Objective**: Check at https://mastra.ai/mcp-registry-registry for registries for this MCP.

#### P4-Addon-Management: Add-on Lifecycle
- **Objective**: Home Assistant add-on management capabilities
- **[📋 Detailed Specification](2026-Q2-Addon-Management)**

#### P4-HACS-Integration: Custom Component Management
- **Objective**: HACS integration for custom components
- **[📋 Detailed Specification](2026-Q2-HACS-Integration)**

## Future Vision (2026+)

- Long history search and analysis
> "My automation is not starting once or twice a month. check the problem and fix it"

- Historical Data Analysis and predictive smart home (might not be an MCP, but MCP could be used to focus research area)
Source comprehensive entity history and apply AI-powered insights. Propose new automation. Detect bugs.

- Have an automated butler for your HA instance. Clean unused code and resources once in a while.

- We should port features to Home Assistant Core when they are battle tested and not too edgy (this mcp would remain here for cutting edge features).

## Quick Links

- [Main Repository](https://github.com/homeassistant-mcp/homeassistant-mcp)
- [Project Board](https://github.com/orgs/homeassistant-mcp/projects/1)
- [Issues](https://github.com/homeassistant-mcp/homeassistant-mcp/issues)

## Technical Debt & Future Improvements


#### 2. Implement Actual Backup Restore Testing
**Issue:** Current tests only validate restore parameters, don't actually test restore functionality

**Challenges:**
- Need to handle Home Assistant restart
- Must verify system state before/after restore
- Test environment must be able to recover from restore
- Need mechanism to wait for HA to come back online

**Possible Approach:**
1. Create backup of known state
2. Make changes to config
3. Restore from backup
4. Wait for HA restart
5. Verify config returned to original state

**Location:** `tests/src/e2e/workflows/convenience/test_backup.py:146-148`

---

### Medium Priority

#### 3. Auto-detect BACKUP_HINT Level
**Issue:** `BACKUP_HINT=auto` currently defaults to `normal`

**Enhancement:** Implement intelligent backup hint detection based on:
- Operation type (delete vs modify)
- Entity type (can definition be fetched?)
- User's backup schedule (from HA config)
- Time since last backup
- Session context (first operation of day/session)

**Configuration:** `src/ha_mcp/config.py:53` - `backup_hint` field

---

### Low Priority / Future Ideas

#### 4. WebSocket Connection Pooling
**Issue:** Each backup operation creates a new WebSocket connection

**Enhancement:** Implement connection pooling to reuse WebSocket connections across operations
- Reduce connection overhead
- Improve performance for multiple backup operations
- Add connection health checks

---

#### 5. Backup Progress Reporting
**Issue:** Users don't see progress during long backup operations

**Enhancement:** Use MCP Context for progress reporting
- Report percentage complete
- Show estimated time remaining
- Update status messages during poll loop

---

#### 6. Incremental Backups
**Issue:** Every backup is full backup (except database exclusion)

**Enhancement:** Support incremental backups
- Only backup changed files
- Faster backup times
- Smaller backup sizes
- Requires HA API support (may not be available)

### x. cleanup old backups
Deletion of backup is not exposed to as service. We would need to put a timestamp on the name. (ex: + 7 days). then have something async that check for old backup... not that clean, but  this async pattern could be also used to clean temporary automation (scheduled actions, helpers, ...).


---

### Process Improvements

#### 7. Add Pre-commit Hooks
**Improvement:** Automate code quality checks
- `black` formatting
- `ruff` linting
- `mypy` type checking
- Prevent direct commits to master

---



## ✅ Done

### Configuration Backup and Restore
Fast local backups with configurable hint system (BACKUP_HINT). Backups exclude database for speed and use Home Assistant's default encryption password. Restore includes safety backup before operation.

### Tool Parameter Annotations
Split ha_manage_* into separate functions (ha_config_get_*, ha_config_set_*, ha_config_delete_*) to use FastMCP parameter hints for better AI understanding.

### Overview Tool Detail Levels
Added detail_level parameter (minimal/standard/full) to ha_get_overview for configurable response verbosity.





#### P1-Docker-Image: Container Deployment Platform
- **Objective**: Resolve the dependency for the next step (the HA Addon)
- **Dependencies**: none
- **Success Criteria**: Can deploy without uv, can run along side an HA container (eg: with docker-compose)
- **[📋 Detailed Specification](2025-Q3-Docker-Image)**

#### P1-HA-Addon: Package as Home Assistant Add-on
- **Objective**: Native Home Assistant add-on for seamless integration
- **Dependencies**: Docker image deployment, Supervisor API integration, find the way to get a token and url of HA, find how to get in the store (if possible)
- **[📋 Detailed Specification](2025-Q3-HA-Addon)**



#### P1-MCP-Registry: Official MCP Registry Publication
- **Objective**: Publish to official Model Context Protocol Registry
- **Dependencies**: Package validation, registry CLI setup, pypi project?
- **[📋 Detailed Specification](2025-Q3-MCP-Registry)**



#### P2-Core-Integration: Home Assistant Core MCP Bridge
- **Objective**: Seamless integration with HA's native MCP server
- **Dependencies**: SSE client, protocol translation, hybrid registry
- **Success Metrics**: Transparent operation, tool coverage
- **[📋 Detailed Specification](2025-Q4-Core-Integration)**

superseeded with https://github.com/homeassistant-ai/ha-mcp/issues/44

