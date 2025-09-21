# P1-WebSocket-Events: Enhanced Real-time Processing

## Overview

Advanced WebSocket event filtering and data streaming providing superior real-time capabilities and performance optimization. Can look back at events in the past minutes and listen for n seconds before returning results. Uses elicitation to ask about continuing listening and leverages FastMCP progress features for streaming.

## Current State Analysis

### Current WebSocket Infrastructure
- **WebSocket Client**: `HomeAssistantWebSocketClient` with authentication and connection management
- **Background Listener**: `WebSocketListenerService` for continuous event monitoring
- **Operation Verification**: WebSocket-based confirmation of device operations
- **Event Subscription**: Basic event subscription and handler registration

### Success Criteria & New Capabilities
- **Event History Lookback**: Can look back at events in the past minutes
- **Timed Listening**: Listen for n seconds before getting back results
- **Elicitation Support**: Ask to continue listening or not and for how much seconds
- **Progress Streaming**: Use FastMCP progress feature to stream info back to client
- **Enhanced Filtering**: Advanced event filtering and pattern recognition
- **Real-time Streaming**: Continuous data streaming for sensors and metrics

## Feature Requirements

### Core Enhanced WebSocket Features

#### 1. Event History & Timed Listening
```python
@mcp.tool()
async def ha_listen_events_with_history(
    lookback_minutes: int = 5,
    listen_seconds: int = 30,
    event_types: List[str] | None = None,
    entity_filters: Dict[str, Any] | None = None,
    stream_progress: bool = True
) -> dict:
    """
    Listen to events with history lookback and timed listening.

    Args:
        lookback_minutes: How many minutes back to retrieve historical events
        listen_seconds: How long to listen for new events
        event_types: Specific event types to monitor
        entity_filters: Entity-based filters (domain, area, device_class, etc.)
        stream_progress: Use FastMCP progress to stream results back

    Returns:
        Dict with historical events, live events, and continuation options
    """

#### 2. Elicitation & Continuation Support
```python
@mcp.tool()
async def ha_continue_listening(
    session_id: str,
    continue_seconds: int = 30,
    change_filters: Dict[str, Any] | None = None
) -> dict:
    """
    Continue listening to events from previous session.

    Args:
        session_id: Previous listening session ID
        continue_seconds: How long to continue listening
        change_filters: Optional filter modifications
    """

#### 3. FastMCP Progress Streaming
```python
# Implementation uses FastMCP progress features
async def stream_events_with_progress(session, events):
    """Stream events using FastMCP progress API."""
    for i, event in enumerate(events):
        await session.send_progress(
            progress=i / len(events),
            message=f"Processing event {i+1}/{len(events)}"
        )
        # Process and send event data
```

**Key Implementation Features:**
- **Historical Event Retrieval**: Query past events from Home Assistant
- **Timed Listening Sessions**: Create listening sessions with defined durations
- **Progress Streaming**: Real-time progress updates via FastMCP
- **Session Management**: Track and continue listening sessions
- **Elicitation Integration**: Ask users about continuing or modifying sessions