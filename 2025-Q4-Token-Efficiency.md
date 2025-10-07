# Token Efficiency: AI Optimization System

## Overview

Implement field filtering and response optimization for AI interactions to prevent wall of JSON answers to MCP tools. This system will provide reduced token usage, faster responses, and cost optimization through a configurable verbosity system that allows clients to request specific fields or short/long answers.

## Current State Analysis

### Existing ha-mcp Token Usage
ha-mcp currently returns full entity data in most tool responses, leading to higher token consumption:
- Full attribute sets returned regardless of relevance
- No systematic field filtering based on domain or use case
- Consistent response format across all tools
- Domain handlers define `state_attributes` but don't actively filter responses

### Key Requirements
- **Field Filtering System**: Selective attribute inclusion to reduce response size
- **Verbosity System**: Client can request specific fields or short/long answers
- **Performance Testing**: Automated performance tests with small, medium, and large Home Assistant setups
- **Response Length Statistics**: Generate stats on tool usage and response sizes
- **Success Target**: 50% token reduction on large Home Assistant instances

## Feature Requirements

### Core Features

#### 1. Field Filtering System
```python
# Client can request specific fields
filter_fields(entity_data, ["entity_id", "state", "attr.brightness"])
```

#### 2. Verbosity System
```python
@tool
async def ha_get_entity_state(entity_id: str, verbosity: str = "short"):
    """
    verbosity options:
    - "short": Essential fields only (token-optimized)
    - "long": Full entity data
    """
```

#### 3. Performance Testing Infrastructure
```python
class PerformanceTestSuite:
    """Automated performance tests for different HA setup sizes."""

    async def test_small_setup(self):
        """Test with <50 entities."""

    async def test_medium_setup(self):
        """Test with 50-200 entities."""

    async def test_large_setup(self):
        """Test with >200 entities."""

    def generate_response_stats(self):
        """Generate statistics on tool usage and response lengths."""
```

#### 4. Response Length Analytics
```python
class ResponseAnalytics:
    def track_response_size(self, tool_name: str, response_size: int):
        """Track response sizes by tool."""

    def get_optimization_report(self) -> dict:
        """Generate optimization recommendations."""
```

## Technical Implementation

### Performance Testing Requirements

#### Automated Test Suites
Create comprehensive performance testing infrastructure:

```python
# /tests/performance/test_token_efficiency.py
class TokenEfficiencyTests:
    async def test_small_setup_response_sizes(self):
        """Test response sizes with <50 entities."""
        pass

    async def test_medium_setup_response_sizes(self):
        """Test response sizes with 50-200 entities."""
        pass

    async def test_large_setup_response_sizes(self):
        """Test response sizes with >200 entities."""
        pass

    def generate_optimization_stats(self):
        """Generate stats on tool usage and response lengths."""
        pass
```

### Core Implementation

#### Field Filtering System
```python
def filter_fields(data: dict, fields: list) -> dict:
    """Filter entity data to include only specified fields."""
    # Implementation for selective field inclusion
    pass

def apply_verbosity_filter(data: dict, verbosity: str) -> dict:
    """Apply verbosity filtering: short vs long responses."""
    # Implementation for verbosity system
    pass
```

#### Tool Integration
```python
@mcp.tool()
async def ha_get_entity_state(
    entity_id: str,
    verbosity: str = "short"
) -> dict:
    """Get entity state with configurable response length."""
    # Implementation with verbosity support
    pass
```

## Implementation Strategy

### Phase 1: Performance Analysis (Q4 2025)
1. **Setup Testing Infrastructure**: Create small, medium, and large HA test environments
2. **Baseline Measurement**: Generate current response length statistics by tool
3. **Optimization Opportunity Analysis**: Identify which tools have highest token usage

### Phase 2: Core Implementation
1. **Field Filtering System**: Implement selective attribute inclusion
2. **Verbosity System**: Add short/long response options to tools
3. **Tool Integration**: Update existing tools with verbosity parameters

### Phase 3: Validation & Optimization
1. **Performance Testing**: Validate 50% token reduction target on large instances
2. **Response Analytics**: Track optimization effectiveness
3. **Fine-tuning**: Adjust filtering based on usage patterns

## Success Metrics

- **Token Reduction**: 50% reduction on large Home Assistant instances
- **Performance**: Automated tests show response size improvements across setup sizes
- **Usability**: Client can successfully request specific fields or response lengths
- **Analytics**: Comprehensive stats on tool usage and response optimization

This feature focuses on preventing wall of JSON responses while providing clients flexible control over response verbosity and specific field selection.