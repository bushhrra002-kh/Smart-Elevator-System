# Smart Elevator System (Logisim)

A digital logic design simulation of a **4-floor smart elevator controller** built in **Logisim**. The circuit coordinates latched floor requests, priority arbitration, target floor storage, current-vs.-target floor comparison, finite-state machine (FSM) control, door/emergency states, and 2-bit floor movement tracking.

## Architecture Overview

The project organizes the elevator control logic into modular subcircuits connected in `main` and `xyx`:

* **Request Manager (`Request Manager`)**: Latches incoming floor requests (`REQ_0`–`REQ_3`) via D flip-flops and gates them with inverted clear signals (`clear0`–`clear3`) so active requests hold until cleared.
* **Priority Encoder (`Priority_Encoder`)**: Arbitrates active floor calls (`R0`–`R3`) to produce a 2-bit target floor (`T1`, `T0`) along with a `VALID` indicator.
* **Target Register (`Target_Register`)**: A 2-bit register that latches the selected target floor on a clock edge when enabled (`IDLE` and `VALID` conditions)[cite: 5, 6].
* **Comparator (`Comparator`)**: Compares the 2-bit `Current` floor against the 2-bit `Target` floor to generate directional/arrival status signals (`UP`, `ARRIVED`, `DOWN`)[cite: 6].
* **FSM Controller (`FSM_Controller`)**: Sequential control logic using D flip-flops, logic gates, and control inputs (`Sys_Req`, `Emergency`, `Reset`, `V`, `LT`, `GT`, `EQ`, `TD`) to drive state and actuator outputs (`IDLE`, `Load_Target`, `Move_up`, `Move_down`, `Door_Open`, `Door_Closed`, `Emrgency_State`)[cite: 6].
* **Floor Controller (`Floor_Controller`)**: Updates and outputs the 2-bit `Current_Floor` (`Current1`, `Current0`) synchronized with the clock using movement controls (`Move Up`, `Move Down`, `Step Enable`)[cite: 6].

## System Block Flow

```text
  REQ_0..REQ_3 / clear0..clear3
                │
                ▼
       [ Request Manager ]
                │
                ▼
       [ Priority_Encoder ] ──► VALID
                │
                ▼
       [ Target_Register ] ──► Target (2-bit) ──┐
                                                ▼
  Current_Floor (2-bit) ──────────────► [ Comparator ] ──► UP / ARRIVED / DOWN
          ▲                                     │
          │                                     ▼
  [ Floor_Controller ] ◄── Move_up / Move_down / Step_Enable ── [ FSM_Controller ]
                                                                     │
                                              IDLE, Load_Target, Door_Open,
                                              Door_Closed, Emrgency_State
