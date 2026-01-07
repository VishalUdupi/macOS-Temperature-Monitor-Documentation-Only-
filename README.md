# macOS Temperature Monitor

This project documents the design and behavior of a lightweight macOS utility
built to observe average CPU and GPU temperature values during normal system
operation.

The focus of the project is on maintaining a simple, predictable monitoring
loop rather than exposing detailed sensor-level data.

## Overview

The application provides a minimal interface for viewing average temperature
readings derived from system-exposed metrics.

It is designed to run continuously with stable resource usage and without
interfering with other workloads.

## Design Considerations

Several constraints guided the design:

- Average temperature trends are sufficient for general monitoring
- Sampling does not need to be high frequency to be meaningful
- CPU wakeups should be minimized
- UI updates should reflect state changes rather than raw polling cycles

These constraints informed both the internal structure and user-facing behavior.

## Data Access Model

Temperature values are read from system interfaces and reduced to average CPU
and GPU readings suitable for display.

The application treats these readings as transient signals. No sensor history
or long-term aggregation is retained.

This keeps the monitoring loop simple and avoids unnecessary background work.

## Update Strategy

Temperature values are refreshed at a fixed interval chosen to balance visibility
with overhead.

Because only average values are tracked, the update cadence remains conservative
and stable over time.

UI updates are synchronized with value changes to prevent redundant rendering.

## User Interface

The interface is intentionally minimal and focused on readability.

The displayed information is limited to:

- Average CPU temperature
- Average GPU temperature

No secondary configuration or navigation is introduced.

## Performance Characteristics

Under normal operation:

- CPU usage remains low and stable
- Memory usage does not grow over time
- The application does not impact system responsiveness

The design supports long-running usage.

**# Screenshot**

Example Screenshot attached for reference
<img width="137" height="59" alt="image" src="https://github.com/user-attachments/assets/9fbfe3c6-9bba-4424-8938-82b08ff57f53" />


## Limitations

The project intentionally limits scope:

- Individual sensor readings are not exposed
- Temperature history is not persisted
- No alerts or thresholds are implemented

These trade-offs simplify behavior and reduce operational complexity.

## Audience

This project may be of interest to readers exploring:

- Basic macOS temperature monitoring concepts
- Average-based metric aggregation
- SwiftUI utility design with minimal overhead
- Trade-offs in narrowly scoped personal tools
