# P2-Backup-Handling: Configuration Backup and Rollback System

## Overview

Let MCP users have confidence it won't break their smart home by implementing intelligent backup and rollback capabilities. Backup should not interrupt the flow of the LLM (be fast or async) and be smartly triggered to minimize data loss without storage or performance overhead.

## Current State Analysis

### Current Backup Situation
- **No Automated Backups**: Users must manually create Home Assistant backups
- **No Change Tracking**: No versioning of configuration changes made via MCP
- **Risk of Breakage**: MCP operations could potentially break Home Assistant configurations
- **Manual Recovery**: Users must manually restore from backups if issues occur

### Backup Options Available
- **Home Assistant Native Backups**: Built-in backup system via Supervisor API
- **Version Control**: Git-based versioning of configuration files
- **Object Versioning**: Track individual entity/automation changes

## Technical Requirements

### 1. Smart Backup Triggers

#### Automatic Backup Detection
```python
# src/homeassistant_mcp/backup/trigger_manager.py
class BackupTriggerManager:
    """Manages when backups should be created."""

    def should_create_backup(self, operation_type: str, target_entities: List[str]) -> bool:
        """Determine if operation warrants a backup."""
        high_risk_operations = [
            "ha_create_automation",
            "ha_manage_helper",
            "ha_call_service",  # for configuration services
            "ha_backup_config"  # explicit backup requests
        ]

        # Check if operation is high-risk
        if operation_type in high_risk_operations:
            return True

        # Check time since last backup
        if self._time_since_last_backup() > timedelta(hours=1):
            return True

        return False

    def get_backup_strategy(self, operation_type: str) -> str:
        """Determine backup strategy based on operation."""
        strategies = {
            "ha_create_automation": "configuration_snapshot",
            "ha_manage_helper": "entity_backup",
            "ha_call_service": "service_backup",
            "bulk_operations": "full_backup"
        }
        return strategies.get(operation_type, "incremental")
```

### 2. Async Backup Implementation

#### Non-Blocking Backup System
```python
@log_tool_usage
async def ha_create_smart_backup(
    backup_type: str = "auto",
    include_database: bool = False,
    async_mode: bool = True,
    reason: str = None
) -> str:
    """Create intelligent backup without interrupting LLM flow."""

    if async_mode:
        # Start backup in background
        backup_task = asyncio.create_task(
            self._create_backup_async(backup_type, include_database, reason)
        )

        # Return immediately with task ID
        return f"Backup initiated (Task: {backup_task.get_name()}). Operation can continue."
    else:
        # Synchronous backup for critical operations
        result = await self._create_backup_sync(backup_type, include_database, reason)
        return f"Backup completed: {result['backup_id']}"

async def _create_backup_async(self, backup_type: str, include_database: bool, reason: str):
    """Create backup asynchronously in background."""
    try:
        if backup_type == "ha_native":
            # Use Home Assistant's native backup
            await self.client.call_service("hassio", "backup_full")
        elif backup_type == "configuration_snapshot":
            # Quick config file snapshot
            await self._snapshot_configuration_files()
        elif backup_type == "entity_backup":
            # Entity-specific state backup
            await self._backup_entity_states()

    except Exception as e:
        logger.error(f"Async backup failed: {e}")
```

### 3. Backup Methods Integration

#### Multiple Backup Strategies
```python
@log_tool_usage
async def ha_backup_with_strategy(
    strategy: Literal["ha_native", "git_versioning", "object_versioning"] = "ha_native",
    scope: Literal["full", "configuration", "entities", "automations"] = "configuration",
    compression: bool = True
) -> str:
    """Create backup using specified strategy and scope."""

class BackupStrategies:
    """Different backup implementation strategies."""

    async def ha_native_backup(self, scope: str) -> dict:
        """Use Home Assistant's built-in backup system."""
        if scope == "full":
            result = await self.client.call_service("hassio", "backup_full")
        else:
            result = await self.client.call_service("hassio", "backup_partial",
                                                   service_data={"addons": [], "folders": ["config"]})
        return result

    async def git_versioning_backup(self, scope: str) -> dict:
        """Version control approach for configuration files."""
        config_dir = await self._get_config_directory()

        # Create git commit with current state
        repo = git.Repo(config_dir)
        repo.git.add(A=True)
        commit = repo.index.commit(f"MCP Backup: {scope} - {datetime.now()}")

        return {"commit_hash": commit.hexsha, "message": commit.message}

    async def object_versioning_backup(self, scope: str) -> dict:
        """Track individual object changes."""
        backup_data = {}

        if scope in ["entities", "full"]:
            backup_data["entities"] = await self._backup_entity_states()
        if scope in ["automations", "full"]:
            backup_data["automations"] = await self._backup_automations()
        if scope in ["configuration", "full"]:
            backup_data["configuration"] = await self._backup_configuration()

        # Store with timestamp
        backup_id = f"backup_{int(time.time())}"
        await self._store_object_backup(backup_id, backup_data)

        return {"backup_id": backup_id, "objects": len(backup_data)}
```

### 4. Rollback Capabilities

#### Intelligent Rollback System
```python
@log_tool_usage
async def ha_rollback_changes(
    backup_id: str = None,
    rollback_scope: str = "last_operation",
    confirm_destructive: bool = True
) -> str:
    """Rollback to previous state with safety checks."""

@log_tool_usage
async def ha_list_available_backups(
    backup_type: str = "all",
    max_age_days: int = 30
) -> str:
    """List available backups for rollback."""

class RollbackManager:
    """Manages rollback operations with safety checks."""

    async def rollback_to_backup(self, backup_id: str, scope: str) -> dict:
        """Rollback to specific backup."""
        # Validate backup exists and is restorable
        backup_info = await self._validate_backup(backup_id)

        if not backup_info["valid"]:
            raise ValueError(f"Backup {backup_id} is not valid or restorable")

        # Create rollback point before restoring
        rollback_backup = await self._create_rollback_point()

        try:
            if backup_info["type"] == "ha_native":
                await self._restore_ha_backup(backup_id)
            elif backup_info["type"] == "git_versioning":
                await self._restore_git_commit(backup_info["commit_hash"])
            elif backup_info["type"] == "object_versioning":
                await self._restore_object_backup(backup_id, scope)

            return {"success": True, "rollback_backup": rollback_backup}

        except Exception as e:
            # Restore the rollback point if restore fails
            await self._restore_rollback_point(rollback_backup)
            raise e
```

### 5. Performance Optimization

#### Storage and Performance Management
```python
class BackupOptimizer:
    """Optimize backup storage and performance."""

    def __init__(self):
        self.max_backups = 50  # Keep last 50 backups
        self.compression_enabled = True
        self.incremental_enabled = True

    async def cleanup_old_backups(self):
        """Remove old backups to manage storage."""
        backups = await self._list_all_backups()

        # Sort by creation time
        backups.sort(key=lambda x: x["created_at"])

        # Keep recent backups and important milestones
        to_keep = self._select_backups_to_keep(backups)
        to_delete = [b for b in backups if b not in to_keep]

        for backup in to_delete:
            await self._delete_backup(backup["id"])

    def _select_backups_to_keep(self, backups: List[dict]) -> List[dict]:
        """Intelligent selection of which backups to keep."""
        keep = []

        # Always keep last 10 backups
        keep.extend(backups[-10:])

        # Keep daily backups for last month
        daily_backups = self._get_daily_backups(backups, days=30)
        keep.extend(daily_backups)

        # Keep weekly backups for last 3 months
        weekly_backups = self._get_weekly_backups(backups, weeks=12)
        keep.extend(weekly_backups)

        return list(set(keep))  # Remove duplicates

    async def create_incremental_backup(self, last_backup_id: str) -> dict:
        """Create backup of only changed items since last backup."""
        last_backup = await self._get_backup(last_backup_id)
        current_state = await self._get_current_state()

        changes = self._calculate_changes(last_backup["state"], current_state)

        if not changes:
            return {"status": "no_changes", "message": "No changes since last backup"}

        incremental_backup = {
            "type": "incremental",
            "base_backup": last_backup_id,
            "changes": changes,
            "created_at": datetime.now().isoformat()
        }

        backup_id = await self._store_backup(incremental_backup)
        return {"backup_id": backup_id, "changes_count": len(changes)}
```

## Implementation Strategy

### Phase 1: Basic Backup Integration
1. **Home Assistant Native**: Integrate with existing HA backup system
2. **Async Implementation**: Non-blocking backup creation
3. **Smart Triggers**: Determine when backups should be created
4. **Basic Rollback**: Simple restore functionality

### Phase 2: Advanced Backup Strategies
1. **Git Versioning**: Configuration file version control
2. **Object Versioning**: Track individual entity/automation changes
3. **Incremental Backups**: Only backup changes since last backup
4. **Performance Optimization**: Storage management and cleanup

### Phase 3: Intelligent Automation
1. **Risk Assessment**: Evaluate operation risk levels
2. **Predictive Backups**: Create backups before risky operations
3. **Automated Recovery**: Suggest rollbacks when issues detected
4. **User Confidence Metrics**: Track backup success and user trust

This backup system will give users confidence that MCP operations won't permanently break their smart home setup, encouraging more experimental and advanced automation usage.