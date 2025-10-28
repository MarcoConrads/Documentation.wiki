# Functional Requirements Document  
**Component:** CM_MOTION  
**Version:** 0.3  
**Status:** Draft  
**Department:** Electro/Electronics & Mechanics  
**Wiki:** /Products/Motion/  
**Short Description:** Controls a motion motor  
**Long Description:**  
This control module can be used to control motion objects such as servos, steppers and virtual axis.  
It supports multiple hardware I/O configurations including **AX5000**, **AX8000**, **EL7200**, and stepper motors.

---

## History

| Version | Date | Author | Comment |
|----------|------|---------|----------|
| 0.1 | 28-05-2024 | WBo | First draft |
| 0.2 | 02-09-2024 | MCo | Update alarm descriptions and remove comments |
| 0.3 | 01-10-2025 | A. Palazzo | Update state machine |

---

## Functional Description

### Hardware Requirements

| Item | Type | Description |
|------|------|-------------|
| Motion axis | HW motion | Motion axis |
| Home sensor | Digital input | Sensor for home position |
| End switch forward | Digital input | Detects end of forward motion |
| End switch reverse | Digital input | Detects end of reverse motion |

---

## Functional Device State Diagram

```mermaid
stateDiagram-v2
    [*] --> NOT_READY
    NOT_READY --> HOMING : proc_home
    HOMING --> READY : Homing complete
    READY --> MOVING : Move command
    MOVING --> STOPPING : req_stop
    STOPPING --> READY : Stop complete
    READY --> TRANS_OFF : req_off
    TRANS_OFF --> NOT_READY : Power off complete
    READY --> MODIFIED : Child controlled (Service)
    MODIFIED --> READY : Service complete
