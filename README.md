# Vigil One

Vigil One is a standalone Real-Time Alert and Response (RTAR) device designed to provide rapid emergency escalation, early threat detection, live evidence transmission, and response coordination.

## Purpose

The device is intended to improve the chances of early intervention during suspicious, escalating, or active threat situations by providing immediate communication with a dedicated monitoring service.

## Key Principles

- Standalone operation (no smartphone required)
- Simple operation under stress
- Real-time alerting and response
- Early activation before an attack escalates
- Continuous evidence preservation
- Everyday carry (EDC) usability

## Operation

### State 0 – Normal

- Low-power utility torch mode
- Everyday carry functionality

### State 1 – Duress Mode

Activated by a single press.

Actions:

- Silent activation
- GPS tracking
- Audio recording
- Live transmission to monitoring centre
- Event logging

Purpose:

- Suspicious behaviour detected
- Potential threat situation
- Early situational awareness

### State 2 – Emergency Mode

Activated by a second press.

Actions:

- Priority alert escalation
- Continuous live transmission
- Emergency response initiation
- Optional siren and strobe activation
- Enhanced evidence capture

Purpose:

- Active threat
- Immediate assistance required

## System Architecture

### Core Communications Module

Mission-critical subsystem.

Functions:

- LTE cellular connectivity
- GPS tracking
- Live audio streaming
- Cloud/call-centre integration
- Event logging
- Alert management

Requirements:

- Independent power source
- Highest system priority
- Remains operational during subsystem failures

### Response Module

Potential functions:

- High-intensity strobe
- Audible siren
- Photo capture
- Flash illumination
- Future identification assistance features

### Utility Module

Functions:

- Low-power LED torch

Purpose:

- Everyday usefulness
- Increased carry compliance
- Familiar and discreet form factor

## Hardware Concept

### Controller

ESP32

Responsibilities:

- State machine control
- User input handling
- Peripheral control
- Power management

### Communications

Preferred LTE modules:

- Quectel EG91
- Quectel EG915
- Quectel EG916

Requirements:

- LTE Cat-1
- GPS support
- Real-time uplink capability

### Sensors

- MEMS microphone
- Optional future camera module

### Outputs

- LED torch
- Emergency strobe
- Siren

## Power Architecture

### Power Domain A

Dedicated to:

- LTE modem
- GPS
- Audio streaming
- Processing

Purpose:

- Mission-critical communications

### Power Domain B

Dedicated to:

- Torch
- Strobe
- Siren
- Flash

Purpose:

- Auxiliary functions

## Development Roadmap

### Phase 1

Proof of concept

Goal:

- Button press → live GPS and audio received remotely

### Phase 2

Emergency escalation workflows

### Phase 3

Camera integration

### Phase 4

Industrial design and manufacturability

## Core Principle

Press once to monitor.

Press twice to escalate.
