# Home Assistant MCP Server - Development Roadmap


## Random Ideas

### 1
This idea: https://github.com/hpohlmann/home-assistant-mcp?tab=readme-ov-file#dynamic-entity-exposure
Could be done with elicitation or with conversation.process.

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

### P1: Foundation & Distribution (Q3 2025)
**Immediate impact features**

#### P1-MCP-Registry: Official MCP Registry Publication
- **Objective**: Publish to official Model Context Protocol Registry
- **Impact**: Massive discoverability boost, official ecosystem recognition
- **Dependencies**: Package validation, registry CLI setup, pypi project?
- **[📋 Detailed Specification](2025-Q3-MCP-Registry)**

#### P1-Docker-Image: Container Deployment Platform
- **Objective**: Resolve the dependency for the next step (the HA Addon)
- **Impact**: Simplified deployment, adoption
- **Dependencies**: none
- **Success Criteria**: Can deploy without uv, can run along side an HA container (eg: with docker-compose)
- **[📋 Detailed Specification](2025-Q3-Docker-Image)**

#### P1-HA-Addon: Package as Home Assistant Add-on
- **Objective**: Native Home Assistant add-on for seamless integration
- **Impact**: Zero-friction installation, HA ecosystem presence
- **Dependencies**: Docker image deployment, Supervisor API integration, find the way to get a token and url of HA, find how to get in the store (if possible)
- **[📋 Detailed Specification](2025-Q3-HA-Addon)**

#### P1-WebSocket-Events: Enhanced Real-time Processing
- **Objective**: Advanced WebSocket event filtering and data streaming
- **Impact**: Superior real-time capabilities, performance optimization
- **Dependencies**: Event processor architecture, pattern recognition
- **Success Criteria**: can look back the events in the past minutes and can also listen for n seconds before getting back
- **Notes**: We could use elicitation to ask to continue listening or not and for how much seconds. we can use progress fast mcp feature to stream the info back to the client
- **[📋 Detailed Specification](2025-Q3-WebSocket-Events)**

### P2: Advanced Features & Integration (Q4 2025)
**Enhanced capabilities**

#### P2-Backup-Handling: Configuration Backup and Rollback
- **Objective**: Let MCP user have confidence it won't break their smart home
- **Impact**: More adoption and unlock more workflows
- **Success Criteria**: backup should not interrupt the flow of the LLM (for example, be fast or be done async) and be smartly triggered in a fashion that data loss would be minimal without storage or performance hog.
- **Notes**: backup could be with HA implementation of backup, with version control, and/or with versioning of the objects.
- **[📋 Detailed Specification](2025-Q4-Backup-Handling)**

#### P2-MCP-Resources: Enhanced Resource Endpoints
- **Objective**: resource system with entity data access
- **Impact**: Richer AI context, improved assistant responses
- **Dependencies**: some understanding of how resources are used by LLM
- **[📋 Detailed Specification](2025-Q4-MCP-Resources)**

#### P2-Token-Efficiency: AI Optimization System
- **Objective**: Field filtering and response optimization for AI interactions (prevent wall of json answers to mcp tools)
- **Impact**: Reduced token usage, faster responses, cost optimization
- **Notes**: verbosity system? the client can ask for specific fields or short-long answers?
- **Dependencies**: stats on response length by tool (can be generated with an automated performance test. make a small, medium and large home setup. run the tests and get stats on the tool uses.)
- **Success Metrics**: 50% token reduction on large home assistant instance
- **[📋 Detailed Specification](2025-Q4-Token-Efficiency)**

#### P2-Core-Integration: Home Assistant Core MCP Bridge
- **Objective**: Seamless integration with HA's native MCP server
- **Impact**: Best of both worlds, native HA features + enhancements
- **Dependencies**: SSE client, protocol translation, hybrid registry
- **Success Metrics**: Transparent operation, enhanced tool coverage
- **[📋 Detailed Specification](2025-Q4-Core-Integration)**

### P3: Ecosystem & Management (Q1 2026)
**Tune it**

#### P3-Support-More-Use-Cases
- **Objective**: Assess tool coverage and add missing features
- **Dependencies**: Real world feedback (open issue please)

#### P3-Tool-Disabling: Selective Tool Management
- **Objective**: Toggle to disable tools that are redundant with core MCP implementation (no need to have 2 tools to turn off an entity)
- **Dependencies**: P2-Core-Integration: Home Assistant Core MCP Bridge
- **[📋 Detailed Specification](2026-Q1-Tool-Disabling)**

#### P3-HA-Update-Assistant: Intelligent Update Management
- **Objective**: AI-powered Home Assistant update analysis and planning
- **Impact**: Safer updates, changelog assessment, automated planning and execution.
- **[📋 Detailed Specification](2026-Q1-HA-Update-Assistant)**

### P4: Innovation & Community (Q2 2026)
**Advanced features that push the boundaries of AI-home automation**

#### P4-Guided-Conversations: Interactive Conversation System
- **Objective**: Multi-turn conversation workflows for common use cases (MCP prompt resource)

#### P4-Register-with-More-MCP-Registries
- **Objective**: Check at https://mastra.ai/mcp-registry-registry for registries for this MCP.

#### P4-Addon-Management: Complete Add-on Lifecycle
- **Objective**: Full Home Assistant add-on management capabilities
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

This section tracks technical debt items and future enhancement ideas.

### High Priority

#### 1. Split registry.py into Separate Modules
**Issue:** `src/ha_mcp/tools/registry.py` is over 1100 lines and growing

**Proposed Structure:**
```
src/ha_mcp/tools/
├── __init__.py
├── registry.py (orchestrator only)
├── backup.py - Backup/restore tools ✅
├── config.py - Configuration management (automations, scripts, helpers)
├── device_control.py - Device control tools
├── search.py - Entity search and discovery
└── system.py - System info, weather, energy, etc.
```

**Benefits:**
- Better code organization
- Easier to maintain and test
- Clearer separation of concerns

**Location:** `src/ha_mcp/tools/registry.py:4-11`

---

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

#### 8. Automated Changelog Generation
**Improvement:** Use `semantic-release` more effectively
- Auto-generate CHANGELOG.md
- Link PRs in release notes
- Include breaking change warnings

---

### Contributing

When adding new technical debt items:
1. Add them to this wiki page
2. Reference the specific location in code (file:line)
3. Explain the issue and why it's debt
4. Propose a solution approach
5. Estimate priority (High/Medium/Low)

When resolving debt items:
1. Create a feature branch
2. Reference this document in PR description
3. Update/remove the item from this list
4. Add any new debt discovered during work



## ✅Done

split ha_manage_* into 3 : ha_manage_get_*, ha_manage_upsert_* and ha_manage_del_* to fillout the hints https://gofastmcp.com/servers/tools#param-annotations

Review the ha_get_overview tool to get less details by default - Added detail_level parameter (minimal/standard/full) with configurable options

