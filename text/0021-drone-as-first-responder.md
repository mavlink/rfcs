  * Start date: 2026-12-01
  * State: Draft for discussion
    * Not prototyped, and therefore expected to change.
  * Type: Informational. It adds no definitions. Besides the two protocols, it depends on one change upstream, in the text of `CONTROL_STATUS` (development.xml), which RFC 0023 asks for (1.2).
  * Contributors: Nuno Marques <n.marques21@hotmail.com>
  * Related RFCs:
    * [RFC 0022](https://github.com/mavlink/rfcs/pull/33), Dock protocol, with ground weather.
    * [RFC 0023](https://github.com/mavlink/rfcs/pull/34), Tasking protocol.
  * Related issues:
    * Builds on: GCS control handover, `CONTROL_STATUS` and `MAV_CMD_REQUEST_OPERATOR_CONTROL` ([mavlink/mavlink#2158](https://github.com/mavlink/mavlink/pull/2158), [#2313](https://github.com/mavlink/mavlink/pull/2313)).

# Summary

This RFC describes how to use MAVLink for Drone as First Responder (DFR) operations. These are public-safety programs that launch an aircraft, usually from a dock, when an emergency call comes in. They fly it to the incident ahead of ground units, stream its video to dispatchers and responders, and return it to its dock. A drone that a crew carries in its car, or an aircraft already in the air on another call, can respond in the same way.

It is a **profile**: it adds no messages, commands or enums. It states which MAVLink services a DFR system uses and how, and maps them to dispatch and TAK (Team Awareness Kit) systems. Aircraft, docks, remote operations software and dispatch software from different makers can then work together.

This RFC asks for a review of one thing: whether Part 1 uses the existing services as they are meant.

Most of what DFR needs exists in MAVLink: identity, standard modes, camera and video, Open Drone ID, events and message signing. Control handover between ground stations is there too, as work in progress. Two things are missing: a common interface to docks, and a way to ask for a flight and follow it. Other uses of drones need both as much, so two general protocols propose them, each in an RFC of its own.

**[RFC 0022](https://github.com/mavlink/rfcs/pull/33), Dock protocol**, proposes one interface for docks of every make (Part 2):

| It proposes | A DFR system uses it to |
|---|---|
| `DOCK_STATUS` | See whether a dock is ready, whether its aircraft is in it and charging, and every reason why it would not launch or take the aircraft back |
| `MAV_CMD_DO_DOCK` | Open the dock for a call, and later take the aircraft back, secure it and charge it |
| `MAV_CMD_DOCK_STOP` | Stop everything that moves in the dock, and the charging, at once and from afar |
| `DOCK_INFO` | Learn what the dock can do, for example take its aircraft back when the links are down, and in which weather it launches |
| `GROUND_WEATHER` | Show the remote pilot the wind, gusts and rain at the dock, before the launch and during the flight |
| `DOCK_APPROACH_STATUS` | Let docks that share airspace take turns, such as those of two agencies on one roof |

**[RFC 0023](https://github.com/mavlink/rfcs/pull/34), Tasking protocol**, proposes a way to ask an automated unit for a job, follow it and end it (Part 3). A unit is an aircraft with the place it starts from.

| It proposes | A DFR system uses it to |
|---|---|
| `TASK_REQUEST` | Send an aircraft to a call, with a deadline after which it must not start |
| `MAV_CMD_TASK_RESPOND` | Let the remote pilot accept or decline the call |
| `TASK_STATUS` | Follow the aircraft on the dispatch screen, and find out what became of a call after a lost reply |
| `MAV_CMD_TASK_CANCEL` | Release the aircraft when it is no longer needed |
| `TASK_MANAGER_STATUS` | See which units can take a call now, and why the others cannot |
| `TASK_ESTIMATE` | Compare how soon each unit could reach a call |
| `TASK_MANAGER_INFO` | Find the units, and learn what each can do |

Figure 1 shows how the three fit together.

<p align="center">
  <img src="0021-drone-as-first-responder/rfcs.png" alt="The DFR profile stands on two general protocols and on what MAVLink already has; others can use the protocols without it">
</p>

<p align="center"><em>Figure 1. The DFR profile stands on two general protocols and on the services that MAVLink already has. Others use one protocol or both without the profile, and neither protocol needs the other.</em></p>

The two protocols do not depend on this profile or on each other. A program without docks needs only the tasking protocol.

## What each need uses

| DFR needs to | It uses | Where |
|---|---|---|
| Know every system and its maker | `HEARTBEAT`, `COMPONENT_INFORMATION_BASIC`, Open Drone ID | 1.1 |
| Keep one remote pilot in command | `CONTROL_STATUS`, `MAV_CMD_REQUEST_OPERATOR_CONTROL` | 1.2 |
| Fly to a call and back | Standard modes, reposition, orbit, region of interest, geofence, rally points | 1.4 |
| Show the aircraft on maps | Position, altitude, battery and landed state | 1.5 |
| Show the scene | Camera protocol, gimbal manager, video stream information | 1.6 |
| Be seen, and see traffic | Open Drone ID, `ADSB_VEHICLE`, `UTM_GLOBAL_POSITION` | 1.7 |
| Keep records per incident | `TASK_REQUEST.reference`, UTC times, logs | 1.9 |
| Launch from a dock and come back to it | [RFC 0022](https://github.com/mavlink/rfcs/pull/33) | Part 2 |
| Judge the weather at the launch site | `GROUND_WEATHER`, `DOCK_INFO`, `DOCK_STATUS` | 2.2 |
| Choose a unit, send it to a call and follow it | [RFC 0023](https://github.com/mavlink/rfcs/pull/34) | Part 3 |
| Report to dispatch and TAK | The mappings of this profile | Part 5 |

# Motivation

## Background: how a DFR response works

A DFR program places aircraft in docks across its service area (on rooftops, at stations, sometimes on vehicles). It staffs a remote operations position, often inside a real-time information center. Some programs also fly drones that officers carry in patrol cars ([NIJ/CJTTEC, NCJ 311130](https://cjttec.org/files/696505cbb7939)). A response from a dock runs in these steps, numbered as in Figure 2:

1. When an emergency call arrives, the computer-aided dispatch (CAD) system creates an incident.
2. A dispatcher, the remote pilot or a standing policy decides to send an aircraft.
3. The remote pilot in command accepts the request.
4. The dock opens.
5. The aircraft takes off and flies beyond visual line of sight (BVLOS) to the incident, and the pilot points the camera at the scene.
6. Live video goes to dispatch, to the operations center and to responders' phones.
7. When ground units arrive, the aircraft keeps watching over them.
8. The aircraft then returns to its dock, lands, is secured and recharges for the next call.

<p align="center">
  <img src="0021-drone-as-first-responder/response.png" alt="A drone leaves its dock for a call, shows the scene before ground units arrive, and returns to charge">
</p>

<p align="center"><em>Figure 2. A DFR response: the aircraft reaches the scene before the ground units, and is back in its dock and charging when the call is over. The video travels outside MAVLink.</em></p>

The purpose of a DFR program is to reach the scene quickly. Brookhaven, Georgia, reported more than 1,700 DFR calls in 2024. It also reported the aircraft first on scene in 72 % of them and an average response time of 70 seconds ([NIJ/CJTTEC, NCJ 311130](https://cjttec.org/files/696505cbb7939)). The rules for these flights differ between countries and change often (4.3).

Many DFR systems are sold as integrated products, from the aircraft and the dock to a cloud API. Agencies integrate their CAD, real-time crime center and evidence systems with each vendor's API separately. These APIs model docks, readiness and launch requests in different ways.

MAVLink has no concepts for the dispatch side of a response. A DFR system built on PX4 or ArduPilot therefore invents its own dock interface and its own way to receive a request. Integrations do not carry over.

## What is missing in MAVLink

DFR exposes each of the gaps below, but none of them is specific to DFR (Figure 3). The two general protocols therefore close them.

<p align="center">
  <img src="0021-drone-as-first-responder/gaps.png" alt="MAVLink links the remote pilot and the aircraft; five more links to a DFR unit are missing, and two RFCs add them">
</p>

<p align="center"><em>Figure 3. What MAVLink is missing for a DFR unit, numbered as in the list below, with the RFC that adds each link. The bridge that stands is the link between the remote pilot and the aircraft.</em></p>

1. **Docks.** `MAV_TYPE_CHARGING_STATION` has no messages or commands to go with it, so every dock defines its own interface. [RFC 0022](https://github.com/mavlink/rfcs/pull/33) proposes one.

2. **Durable tasks.** The command protocol answers the sender of a command, for as long as the two are connected. If a launch request times out, dispatch cannot tell whether an aircraft is in the air. Sending the same request to another unit can then put two uncoordinated aircraft over the same scene. [RFC 0023](https://github.com/mavlink/rfcs/pull/34) proposes tasks with an identity, a start deadline and a status that outlive the link.

3. **Dispatch readiness.** Flight stacks report whether they can arm, each in its own way. A dispatcher asks more before sending a unit. Is the dock working, is the weather within limits, is airspace authorized, and is a remote pilot available? How soon can it launch, and how long can it stay? RFC 0023 gives that answer in one message.

4. **Correlation and records.** No field carries an external job or incident reference. So no capture or log can be tied to the incident it served, although records rules ask for that (1.9). RFC 0023 adds the reference to the task.

5. **Ground weather.** No message carries the gusts, precipitation, visibility or lightning that a weather station on the ground measures. The remote pilot, who is not at the dock, needs such readings for each launch. RFC 0022 adds `GROUND_WEATHER`.

## Why part of DFR belongs in MAVLink

A DFR response crosses several systems: CAD, the operations center, the provider's remote operations software, the dock and the aircraft. Most of the coordination belongs above MAVLink, in those systems. Two properties can only be guaranteed at the point where a request turns into a launch, which is the MAVLink side (Figure 4):

- **One commitment per aircraft.** Two agencies under mutual aid, or a dispatch system and the pilot's own station, can reach the same unit. A requester can also ask twice after losing a reply. Only the task manager sees every request for its aircraft.
- **A start deadline.** A delayed request must not launch for a call that has since been handled. Only the receiver knows when it is about to take off.

<p align="center">
  <img src="0021-drone-as-first-responder/guarantees.png" alt="Only the receiver of a request can guarantee one commitment per aircraft and a start deadline">
</p>

<p align="center"><em>Figure 4. The task manager sees every request for its aircraft, and only it knows when the aircraft is about to take off.</em></p>

## User stories

1. A dispatcher sends the nearest available unit to an emergency call from the CAD screen, and the remote pilot accepts. The CAD unit board follows the unit from the task manager's own reports.
2. The remote pilot declines a request because of weather. The dispatcher sees the decline and the reason within seconds and sends another unit.
3. The link between dispatch and a dock drops right after a request is sent. When it returns, the software asks about that request, learns that the aircraft did take off, and sends no second unit.
4. A storm cuts the link to a site while its aircraft is out. The aircraft returns on its own, its dock opens at its request, and it lands and charges. When the link is back, dispatch sees the unit in its dock.
5. The officer closest to a call carries a drone in the car. The dispatcher tasks it from the same unit board as the docked units, and the officer launches it from the roadside.
6. A response runs long. The dispatcher sends a second aircraft, waits until it reports on scene, then releases the first, which returns to its dock.
7. A dock's weather station reports gusts above the unit's limit. The unit reports itself not ready with a weather blocker, and the dispatcher's map shows why the closest unit was skipped.
8. After a call, the agency's records system lists every flight, its incident reference and its times, from the manager's task records and the aircraft's logs.
9. A structure fire needs two views at once for as long as it burns. The dispatcher asks one fleet manager for two aircraft, and each is relieved before it must recharge.

## Non-goals

- MAVLink alone does not make a system a qualified DFR system. Airspace authorization, crew qualification, detect and avoid, evidence custody, privacy policy and legal purpose stay with the operating organization and the systems around MAVLink.
- This RFC does not define CAD or NG911 (Next Generation 911) exchange, multi-agency coordination, video transport, evidence storage or user identity. It gives those systems stable references to use: the task key, the external reference and UTC times.
- The profile changes no rule of RFC 0022 or RFC 0023. Where it asks for more than they do, it says so.
- It is not a way around a vendor's control of its own aircraft. A closed system takes part only if its vendor chooses to implement a role, for example in its cloud gateway.

# Detailed Design

## Overview

"Must" marks what a DFR system needs to interoperate; "should" marks strong recommendations. A number in parentheses is a section of this RFC: (1.2) means section 1.2. [RFC 0022](https://github.com/mavlink/rfcs/pull/33) and [RFC 0023](https://github.com/mavlink/rfcs/pull/34) leave many parts optional. Section 2.1 and the start of Part 3 say which of them DFR needs.

### Roles

One system or component can hold more than one of these roles. A **unit** is an aircraft with the place it starts from: a dock, a rooftop pad, or the car of a crew.

| Role | What it does | Typical host | MAVLink identity |
|---|---|---|---|
| Aircraft | Flies; reports telemetry, health, camera and Remote ID | Flight controller | Its own system, `MAV_COMP_ID_AUTOPILOT1`, vehicle `MAV_TYPE` |
| Dock (units that have one) | Stores, charges, launches and recovers aircraft; reports its state and weather ([RFC 0022](https://github.com/mavlink/rfcs/pull/33)) | Dock computer | Its own system, `MAV_TYPE_CHARGING_STATION` |
| Task manager | Accepts tasks for one or more aircraft, decides how to fly them within its limits, drives the docks and the aircraft, reports task status and unit readiness ([RFC 0023](https://github.com/mavlink/rfcs/pull/34)) | Companion computer, flight controller, dock computer, the ground station of a field crew, site computer, or a provider's gateway | Any component that sets `MAV_PROTOCOL_CAPABILITY_TASK_MANAGER`. A **fleet manager** serves several aircraft, and also sets `TASK_MANAGER_CAP_FLAGS_FLEET` |
| Remote pilot station | The ground station of the remote pilot in command; holds control of the aircraft; confirms or declines tasks; can take direct control at any time | GCS | `MAV_TYPE_GCS`, `CONTROL_STATUS.gcs_main` |
| Requester | Asks for tasks, follows their status, cancels them | Dispatch or operations software, a CAD bridge, or a GCS | Any system the task manager authorizes |
| Observer | Displays or records status without changing anything: a CAD unit board, a map, a TAK bridge, a records system | Anything | Read only |

```mermaid
flowchart TB
  REQ["Requester<br/>dispatch software, CAD bridge or GCS"]
  TM["Task manager<br/>companion, flight controller, dock, crew's ground station, site computer or gateway"]
  GCS["Remote pilot station<br/>CONTROL_STATUS gcs_main"]
  subgraph unit["Unit"]
    AC["Aircraft<br/>flight controller"]
    DK["Dock, if there is one<br/>MAV_TYPE_CHARGING_STATION"]
  end
  OBS["Observers<br/>CAD board, map, TAK bridge, records"]
  REQ -- "TASK_REQUEST, MAV_CMD_TASK_CANCEL" --> TM
  TM -- "TASK_STATUS, TASK_MANAGER_STATUS, TASK_ESTIMATE" --> REQ
  TM -- "TASK_STATUS (pending confirmation)" --> GCS
  GCS -- "MAV_CMD_TASK_RESPOND" --> TM
  GCS -- "direct control at any time" --> AC
  TM -- "standard modes and commands" --> AC
  TM -- "MAV_CMD_DO_DOCK" --> DK
  DK -- "DOCK_STATUS, GROUND_WEATHER" --> TM
  DK -- "DOCK_STATUS, GROUND_WEATHER" --> GCS
  TM -. "broadcast status" .-> OBS
```

The remote pilot in command is the "operator" of RFC 0023, and the remote pilot station its "operator station". In the words of RFC 0022, the task manager and the remote pilot station are "controllers" of the dock.

Figure 5 shows the places where the task manager can run, with the other roles around it. Placement decides which links a response depends on (RFC 0023, Roles). A deployment that expects poor links places the manager on the aircraft, at the dock or with the crew.

<p align="center">
  <img src="0021-drone-as-first-responder/roles.png" alt="The task manager can run in four places, and its place decides which link a response depends on">
</p>

<p align="center"><em>Figure 5. With the task manager on the aircraft, in a crew's station or in a dock, the start deadline and the recovery still work when the dashed link drops. With it in a gateway, only the aircraft's own failsafes remain. Wherever it runs, the manager starts no aircraft while it does not hear the pilot's station (RFC 0023, section 11). Logos name example implementations.</em></p>

A first implementation needs no new flight stack function, if a component on a docked aircraft hears and checks the dock before landing (2.1). A flight controller between the radio and a component on board must pass on signed messages, and those that it does not know (1.4). A manager that is a system of its own must be allowed to command the aircraft (1.2).

### Design principles

The profile keeps the design principles of both protocols. Three of them shape DFR most:

1. **Tasks state intent.** A dispatcher says what is needed, and the task manager plans and flies it.
2. **Decisions and observations are kept apart.** An accepted task is not a takeoff, and a landed aircraft is not yet secured.
3. **Uncertainty is never resolved by launching another aircraft.** Dispatch asks the unit about the first request. To send another one is a new, deliberate decision.

## Part 1: Existing MAVLink services

This part states how a DFR system uses services that MAVLink already has. What it says about PX4 and ArduPilot describes their code in December 2026.

### 1.1 Identity and discovery

Every role publishes `HEARTBEAT`, and all but the flight controller set `MAV_AUTOPILOT_INVALID`. The Roles table gives the types of the aircraft, the dock and the remote pilot station, and this one the others. None in this table identifies as a ground station:

| Who | `HEARTBEAT` identity |
|---|---|
| Task manager inside the flight controller, or inside the dock's own component | Part of that component's `HEARTBEAT` |
| Task manager anywhere else, also as a component of its own on a dock computer or in a crew's ground station | `MAV_TYPE_ONBOARD_CONTROLLER`, the closest existing type, with any component ID but `MAV_COMP_ID_AUTOPILOT1` |
| Dispatch software, a bridge or an observer whose heartbeat can reach the aircraft | The same, or any other type but `MAV_TYPE_GCS` |

- Only the remote pilot station looks like a ground station to the aircraft. PX4 counts any `MAV_TYPE_GCS` heartbeat as a live ground control link ([source](https://github.com/PX4/PX4-Autopilot/blob/main/src/modules/mavlink/mavlink_receiver.cpp)). ArduPilot counts any heartbeat from its ground station IDs (MAV_GCS_SYSID to MAV_GCS_SYSID_HI, 255 by default; [source](https://github.com/ArduPilot/ardupilot/blob/master/libraries/GCS_MAVLink/GCS_Common.cpp)). Such a heartbeat from another system would stop the lost-link action after the remote pilot's link is gone.
- No requester, bridge, observer, dock or task manager sends the aircraft either kind of heartbeat. The aircraft hears its dock, so the dock's system ID, which a task manager on the dock shares, lies outside that range. A task manager inside the pilot's ground station has that station's system ID. It therefore sends the aircraft no `HEARTBEAT` at all, whatever the flight stack ([RFC 0022](https://github.com/mavlink/rfcs/pull/33) and [RFC 0023](https://github.com/mavlink/rfcs/pull/34), section 1).
- Docks and task managers on companion computers answer a request for `COMPONENT_INFORMATION_BASIC` with vendor, model, serial number, and software and hardware versions. The flight controller gives its versions in `AUTOPILOT_VERSION`. Flight logs, records rules and approved-equipment lists need them.
- The aircraft publishes `OPEN_DRONE_ID_BASIC_ID` with its serial number or registration, which identifies it in records independently of its MAVLink system ID.
- Requesters find task managers by `MAV_PROTOCOL_CAPABILITY_TASK_MANAGER` or by requesting `TASK_MANAGER_INFO` (RFC 0023, section 1).
- Each unit has stable identities, to which an agency maps its call signs: the task manager (system and component ID), the aircraft and the dock. `TASK_MANAGER_STATUS` names them (for a fleet, the ones that it would use next), and `TASK_STATUS` names each aircraft of a task.

Figure 6 shows what a wrong heartbeat does once the pilot's link is gone.

<p align="center">
  <img src="0021-drone-as-first-responder/heartbeat.png" alt="An aircraft that takes another system for its ground station does not notice that it has lost its remote pilot">
</p>

<p align="center"><em>Figure 6. The upper scene must not happen (1.1): PX4 takes every heartbeat of the type MAV_TYPE_GCS for its ground station's, and ArduPilot every heartbeat from a ground station's system ID, 255 by default. The heartbeat in the lower scene is neither, so the aircraft takes its lost-link action, here a return, once link_loss_timeout has passed.</em></p>

### 1.2 Control authority

- The remote pilot station holds control of the aircraft through GCS control handover (`CONTROL_STATUS`, `MAV_CMD_REQUEST_OPERATOR_CONTROL`). It is work in progress in development.xml. No release of PX4 or ArduPilot has it (December 2026), and ArduPilot has a draft ([ArduPilot#33332](https://github.com/ArduPilot/ardupilot/pull/33332)).
- A dispatch system that sends tasks is in the task manager's configured list of requesters. It is not added to the aircraft's `CONTROL_STATUS`, which would give it direct command of the aircraft.
- A task manager on the aircraft, or in the pilot's ground station, can command the aircraft. One that is a system of its own (a dock computer, a site computer or a gateway) must be listed in `CONTROL_STATUS.gcs_secondary`. Otherwise an aircraft with control status rejects or ignores its commands, and the manager reports `TASK_READINESS_FLAGS_CONFIGURATION` ([RFC 0023](https://github.com/mavlink/rfcs/pull/34), section 1).
- Upstream, that field lists ground stations, and the aircraft takes its lost-link action only when all stations in control are gone. A task manager in it must not count as one: the loss of the remote pilot's link alone must start the action. This needs a change upstream (RFC 0023, Unresolved Questions).
- The manager takes the remote pilot in command from the `CONTROL_STATUS.gcs_main` of each aircraft of a task. Where the aircraft has no control status, or is switched off, the manager uses its configured pilot stations (RFC 0023, section 1).
- Only the remote pilot station confirms tasks (`MAV_CMD_TASK_RESPOND`). Commands from systems that are not in control are rejected with `MAV_RESULT_NOT_IN_CONTROL`.
- Authority over the gimbal is separate from flight authority. The gimbal manager has primary and secondary control of its own (`GIMBAL_MANAGER_STATUS`, `MAV_CMD_DO_GIMBAL_MANAGER_CONFIGURE`), and ignores everybody else. A task manager that points the camera therefore needs one of the two.
- The camera protocol has no such control. Where a camera supports it, control handover can be requested for the camera alone (`MAV_CMD_REQUEST_OPERATOR_CONTROL`).

### 1.3 Time

- Every role keeps UTC from GNSS (satellite navigation) or a network time source. DFR records, start deadlines and freshness checks compare times from different systems, which boot-relative timestamps alone cannot support.
- Systems publish `SYSTEM_TIME`, which gives UTC and the time since boot together. Others check clock agreement with it. They also turn the boot time of messages such as `GLOBAL_POSITION_INT` into UTC, for the freshness checks of 1.5.
- A task manager without valid UTC reports `TASK_READINESS_FLAGS_TIME` and declines requests, because it cannot enforce their deadline. A clock that has lost GNSS stays valid while its uncertainty allows ([RFC 0023](https://github.com/mavlink/rfcs/pull/34), section 8).

### 1.4 Flight behavior

A task manager flies tasks with existing modes and commands, and with the behavior its aircraft supports. A multirotor holds position or orbits. A fixed-wing aircraft circles at a radius that it can hold in the wind, which can be wider than the standoff (RFC 0023, section 3). A VTOL aircraft takes off and lands vertically, and flies forward in transit and, when it suits the task, on scene.

The profile asks flight stacks and managers to support:

| Need | Existing definition |
|---|---|
| Takeoff from the dock, a pad or a runway | `MAV_STANDARD_MODE_TAKEOFF`, `MAV_CMD_NAV_TAKEOFF`; `MAV_CMD_NAV_VTOL_TAKEOFF` for a VTOL aircraft that then flies forward |
| Transition between hover and forward flight | `MAV_CMD_DO_VTOL_TRANSITION` (VTOL aircraft) |
| Fly to the incident and hold or orbit | `MAV_CMD_DO_REPOSITION`, `MAV_CMD_DO_ORBIT`, or a mission (`MAV_STANDARD_MODE_MISSION` in PX4, `MAV_CMD_MISSION_START` in ArduPilot), for example with `MAV_CMD_NAV_LOITER_UNLIM` for a fixed-wing aircraft |
| Point the camera at the incident | `MAV_CMD_DO_SET_ROI_LOCATION`, `MAV_CMD_DO_SET_ROI_NONE`, gimbal manager commands |
| Operating area | Geofence plan (`MAV_MISSION_TYPE_FENCE`); with PX4, a change is visible through `MISSION_CURRENT.fence_id` |
| Return to the dock or the landing site | `MAV_STANDARD_MODE_SAFE_RECOVERY`, `MAV_CMD_NAV_RETURN_TO_LAUNCH`, `MAV_CMD_DO_LAND_START` (a mission landing pattern, such as a fixed-wing approach to a runway); the dock to return to is the home position (`HOME_POSITION`, `MAV_CMD_DO_SET_HOME`; RFC 0022, section 5) |
| Land | `MAV_STANDARD_MODE_LAND` where the aircraft is; in a mission, `MAV_CMD_NAV_LAND` or, for a VTOL aircraft, `MAV_CMD_NAV_VTOL_LAND` at a position |
| Alternate landing sites | Rally points (`MAV_MISSION_TYPE_RALLY`), which by default do not take the place of home (below) |
| Precision landing on the dock pad (a multirotor, or a VTOL aircraft after its transition to hover) | In a mission, `MAV_CMD_NAV_LAND` with `PRECISION_LAND_MODE_REQUIRED` (`MAV_CMD_NAV_VTOL_LAND` has no such option), which still lands without a landing target (RFC 0022, section 5.1); on a return, a setting that is off by default (below); `LANDING_TARGET` from the dock (RFC 0022, section 1) or the aircraft's own sensor |
| Detect a failsafe, or a pilot who takes over | `CURRENT_MODE.intended_custom_mode`, `HEARTBEAT`; `POSITION_TARGET_GLOBAL_INT` when the mode stays the same (RFC 0023, section 11) |

Four limits matter to a task manager:

- `MAV_STANDARD_MODE_POSITION_HOLD` is a manual mode, for the remote pilot's direct control (3.3). A flight stack can refuse it without stick input, as PX4 does. Upstream calls `MAV_STANDARD_MODE_ORBIT` manual too, and it names no place. A task manager uses neither, and orbits with `MAV_CMD_DO_ORBIT`.
- Sent as a command, `MAV_CMD_NAV_LAND` lands the aircraft where it is, whatever position or landing mode it names, and ArduPilot's Plane refuses it ([PX4](https://github.com/PX4/PX4-Autopilot/blob/main/src/modules/commander/Commander.cpp), [ArduPilot](https://github.com/ArduPilot/ardupilot/blob/master/ArduCopter/GCS_MAVLink_Copter.cpp)). In a mission, both fly to its position, but ArduPilot ignores its landing mode and goes by a setting (below).
- PX4 takes the altitude of `MAV_CMD_DO_REPOSITION`, `MAV_CMD_DO_ORBIT` and `MAV_CMD_DO_SET_ROI_LOCATION` as above mean sea level, whatever frame the command names ([PX4-Autopilot#10246](https://github.com/PX4/PX4-Autopilot/issues/10246), [#28257](https://github.com/PX4/PX4-Autopilot/issues/28257)). A manager therefore sends them in `MAV_FRAME_GLOBAL`, which ArduPilot takes as well. For `MAV_CMD_NAV_TAKEOFF`, PX4 expects the same, and ArduPilot's Copter takes only an altitude above home (`MAV_FRAME_GLOBAL_RELATIVE_ALT`).
- ArduPilot announces no standard modes, sends no `CURRENT_MODE` ([ArduPilot#34754](https://github.com/ArduPilot/ardupilot/pull/34754), not merged) and has no `MAV_CMD_DO_ORBIT` ([#32434](https://github.com/ArduPilot/ardupilot/pull/32434), open). There, a manager uses the other commands, and a mission to orbit. PX4 rejects `MAV_CMD_MISSION_START` since December 2026 ([PX4-Autopilot#30010](https://github.com/PX4/PX4-Autopilot/pull/30010)), so a manager starts a mission there by its mode.

The aircraft's own failsafes (link loss, low battery, geofence) stay in charge once they are set. A manager reports `TASK_READINESS_FLAGS_CONFIGURATION` when it cannot confirm the actions for a lost link and a low battery.

The manager starts an aircraft only once the pilot's station is connected to it (RFC 0023, section 11). ArduPilot takes no lost-link action for a station that it has not heard since it was switched on ([guide](https://ardupilot.org/copter/docs/gcs-failsafe.html)).

Settings decide several of these steps, so they are checked before an aircraft enters service. PX4 and ArduPilot's Copter ship with these (December 2026, parameters of [PX4](https://docs.px4.io/main/en/advanced_config/parameter_reference.html) and [ArduPilot](https://ardupilot.org/copter/docs/parameters.html)):

| What it decides | PX4 | ArduPilot's Copter |
|---|---|---|
| Action on a lost link | NAV_DLL_ACT: none | FS_GCS_ENABLE: none |
| Action on a low battery | COM_LOW_BAT_ACT: a warning only | BATT_FS_LOW_ACT, BATT_FS_CRT_ACT: a warning only; the critical level itself (BATT_CRT_VOLT, BATT_CRT_MAH) is off |
| Where a return leads | RTL_TYPE: to home or a rally point, whichever is closer | RALLY_INCL_HOME, RALLY_LIMIT_KM: the same, with rally points up to 300 m away |
| Height of a return | RTL_RETURN_ALT: at least 60 m above the destination | RTL_ALT_M: at least 15 m above home |
| Precision landing at the end of a return | RTL_PLD_MD: off | PLND_ENABLED: off |
| Passing on signed messages, and those that it does not know | MAV_0_FORWARD: on for the first port, but both pass only after v1.18 ([PX4-Autopilot#28891](https://github.com/PX4/PX4-Autopilot/pull/28891)) | MAVx_OPTIONS, bit 3: off |

Figure 7 follows a multirotor's response flight from the dock to the scene and back.

<p align="center">
  <img src="0021-drone-as-first-responder/flight.png" alt="A response flight uses commands that MAVLink already has, from the dock to the scene and back">
</p>

<p align="center"><em>Figure 7. A multirotor's response flight with the command for each leg, and what differs for VTOL and fixed-wing aircraft; the orbit command is PX4's (ArduPilot has none, December 2026). A multirotor's return ends with a landing of its own; the fixed-wing loiter and the other landings are items of a mission (1.4), and the aircraft's own failsafes, once set, stay in charge throughout.</em></p>

### 1.5 Telemetry for maps and dispatch

DFR status reaches CAD maps, unit boards and responder devices. The aircraft should stream these, on request where its flight stack needs one (`MAV_CMD_SET_MESSAGE_INTERVAL`):

- `GLOBAL_POSITION_INT` and `GPS_RAW_INT` (with `alt_ellipsoid`) at 1 Hz or more on the dispatch link; `ATTITUDE` and `VFR_HUD` as configured.
- `EXTENDED_SYS_STATE` (landed state) and `HEARTBEAT` (armed state), so that landed and disarmed are reported as separate facts. For a VTOL aircraft, `EXTENDED_SYS_STATE.vtol_state` also says whether it is in hover or forward flight, or in transition.
- `BATTERY_STATUS` with `time_remaining`, so that the remaining flight time is known (0 means no estimate).
- `HIGH_LATENCY2` on satellite and other high-latency links, under the rules of the high-latency protocol.

Receivers must keep altitude references apart:

- `GLOBAL_POSITION_INT.alt` is above mean sea level;
- `GPS_RAW_INT.alt_ellipsoid` is above the WGS84 ellipsoid (which map formats such as Cursor on Target use);
- `relative_alt` is above home, which can be another place than the launch site (1.4).

A bridge must not put one reference into a field that expects another. It must not invent a position for an aircraft whose position is unknown (for example by placing it at its dock). It keeps the last known position, altitude, direction of flight and battery state, with their time. A pilot may have to report them at once (4.3).

Freshness is judged from the source time and the stream rate, never from the time a message arrived. The exception is a message without valid source time (see `TASK_MANAGER_STATUS.validity`).

### 1.6 Camera, video and lights

- Cameras implement camera protocol v2. `VIDEO_STREAM_INFORMATION` advertises live streams (RTSP, WHEP, SRT and others). `CAMERA_FOV_STATUS` and `CAMERA_TRACKING_GEO_STATUS` let maps draw where the camera looks and what it tracks. Thermal streams are flagged (`VIDEO_STREAM_STATUS_FLAGS_THERMAL`).
- Stream URIs must not contain long-lived credentials. A URI in a broadcast message reaches every system on the network and is often logged. In 2026 a police department's drone feeds were exposed for about six months through a link with no access code ([WIRED](https://www.wired.com/story/sfpd-drone-video-leak-surveillance/)). Credentials are obtained outside MAVLink, for example from a media server that issues short-lived access.
- Recording state (`CAMERA_CAPTURE_STATUS.video_status`) is separate from streaming state (`VIDEO_STREAM_STATUS`). Stopping a stream to a viewer does not stop recording, and agencies that allow recording only on scene audit the recording transitions. A task says nothing about recording: the pilot starts and stops it, or the manager does as the agency's policy sets.
- Spotlights use the illuminator protocol (`MAV_CMD_ILLUMINATOR_ON_OFF`).
- Anti-collision lighting is not controlled through these definitions, and a task must never switch it off. Rules may require it to be lit. For example, 14 CFR 107.29 requires it at night and in civil twilight. The remote pilot may then dim it, but not switch it off.

Figure 8 shows the camera, gimbal and lights of the aircraft, and who receives what.

<p align="center">
  <img src="0021-drone-as-first-responder/camera.png" alt="MAVLink describes the camera, its view and its streams, and the video itself travels outside MAVLink">
</p>

<p align="center"><em>Figure 8. MAVLink tells where the video is, where the camera looks, what it tracks and whether it records. The video itself travels outside MAVLink, here through a media server that gives short-lived access. Logos name example implementations.</em></p>

### 1.7 Airspace and identification

- The aircraft broadcasts Remote ID (its identity and position) by radio. The Open Drone ID messages (`OPEN_DRONE_ID_BASIC_ID`, `OPEN_DRONE_ID_LOCATION` and others) feed its transmitter. For a dock-based operation, the remote pilot station sends the control station location (`OPEN_DRONE_ID_SYSTEM.operator_location_type` and operator position) as the regulator requires. A manager reports `TASK_READINESS_FLAGS_REMOTE_ID` when Remote ID is not ready, which the transmitter says in `OPEN_DRONE_ID_ARM_STATUS`.
- `ADSB_VEHICLE` carries the traffic that an onboard or ground receiver picks up. An aircraft that does not transmit its position is not in it. `UTM_GLOBAL_POSITION` carries the aircraft's position for UTM (drone traffic management) services. A ground component forwards it to them through the service's own interface. These are traffic awareness for the remote pilot and do not by themselves provide detect and avoid.
- Airspace authorization stays outside MAVLink. A manager reports `TASK_READINESS_FLAGS_AIRSPACE` when it knows that authorization is missing.

Figure 9 shows the identification and traffic around a DFR flight.

<p align="center">
  <img src="0021-drone-as-first-responder/airspace.png" alt="MAVLink feeds Remote ID and brings crewed traffic to the remote pilot, while authorization stays outside it">
</p>

<p align="center"><em>Figure 9. Identification and traffic around a DFR flight. Remote ID and ADS-B are radio broadcasts outside MAVLink; MAVLink messages from the aircraft and the remote pilot's station feed the Remote ID transmitter, and others carry the traffic that receivers pick up. Logos name example implementations.</em></p>

### 1.8 Health, readiness detail and notifications

- The flight stack reports health and arming checks through the events interface where it supports it (PX4), or through `SYS_STATUS` and `STATUSTEXT` otherwise. These remain authoritative for arming.
- Docks and task managers announce changes as events, such as a dock fault or a declined task ([RFC 0022](https://github.com/mavlink/rfcs/pull/33), section 9, and [RFC 0023](https://github.com/mavlink/rfcs/pull/34), section 14).
- Smoke or fire in a dock (`DOCK_FAULT_FLAGS_FIRE`) is an emergency of its own. The pilot's station sounds an alarm at once, and dispatch treats it as a call. Only somebody at the site can reset it (RFC 0022, section 2).

### 1.9 Records

- The aircraft logs as usual, and the task manager logs each task with its reference, aircraft and UTC times ([RFC 0023](https://github.com/mavlink/rfcs/pull/34), section 2). `CAMERA_IMAGE_CAPTURED` carries UTC time and position. This way flight logs, captures and task records can be joined.
- For DFR, the manager also writes which pilot station was in command of each aircraft (`CONTROL_STATUS.gcs_main`), with every handover. It should add when video was recorded (`CAMERA_CAPTURE_STATUS.video_status`) and where the aircraft landed. Records rules ask for such facts. Examples are Illinois law on police drones (725 ILCS 167, [guidance](https://www.illinoisattorneygeneral.gov/Page-Attachments/DroneGuidanceforLEA.pdf)) and the proposed 14 CFR 108.40 ([90 FR 38212](https://www.govinfo.gov/content/pkg/FR-2025-08-07/html/2025-14992.htm)).
- The agency's records system copies each record before `record_retention` ends, which can be after a day. The manager may then delete it.

### 1.10 Security

- Links between aircraft, docks, task managers, pilot stations and requesters use MAVLink 2 message signing, which PX4, ArduPilot and QGroundControl implement. Signing authenticates messages and does not encrypt them. It rejects replays only while the receiver keeps its signing time, also across a restart.
- Docks and task managers act only on signed messages, the emergency stop included, and so does an aircraft that lands in a dock. The only exception is a link that is configured as physically protected ([RFC 0022](https://github.com/mavlink/rfcs/pull/33), section 12.2, and [RFC 0023](https://github.com/mavlink/rfcs/pull/34), section 20.2).
- Signing does not keep out a stranger's `HEARTBEAT`, which PX4 accepts unsigned on every link ([documentation](https://docs.px4.io/main/en/mavlink/message_signing)). Only a protected network does.
- Links that leave a protected network (for example cellular backhaul) run over an encrypted, authenticated transport such as a VPN or TLS tunnel.
- MAVLink messages carry no names, phone numbers, addresses, narrative or long-lived credentials.

## Part 2: Docks in a DFR system

This part applies only to units with a dock. [RFC 0022](https://github.com/mavlink/rfcs/pull/33) proposes one interface for docks of every make (see the Summary).

### 2.1 What DFR needs from its docks

| A DFR system | Because | RFC 0022 |
|---|---|---|
| must give each dock its own system ID, and publish `DOCK_STATUS` for every bay (the place for one aircraft) | Dispatch counts units, and a docked unit is an aircraft with its dock | 1, 2 |
| must start a launch only on a `DOCK_STATUS` no more than 3 s old that shows its aircraft, `DOCK_STATE_READY_FOR_LAUNCH` and no launch blocker, in weather within every limit that it knows. The remote pilot can decide otherwise after a warning, except while the bay is stopped or under local control | A launch happens within seconds of the call, with nobody at the dock | 2, 4 |
| must have docks that prepare for the recovery of their aircraft without a link (`DOCK_CAP_FLAGS_RECOVERY_WITHOUT_LINK`) | The storms and power outages that cause calls also cut links | 5 |
| must check on the aircraft, before it lands in a dock, that the dock is ready and that it sees the landing target it needs, or recover at an alternate | A closed dock on a rooftop is an obstacle | 5.1 |
| must have docks that sense whether an aircraft is in the bay | An aircraft lands only in a bay that is known to be empty | 5.1 |
| must make docks that share airspace take turns (`DOCK_CAP_FLAGS_TURNS`), and the bays of one dock as well | Two agencies can have docks on one roof | 6 |
| must stop charging before the aircraft arms | The low-battery failsafe must work from takeoff | 7 |
| should publish the weather at each dock (`DOCK_CAP_FLAGS_WEATHER`) | The remote pilot decides on the weather and is somewhere else (2.2) | 8 |
| should give each dock the limits of its aircraft for a launch | The dock then holds the launch itself, and no pilot has to remember the numbers (2.2) | 8.1 |

Without the check before landing, the aircraft does not recover into a covered dock, or one that takes turns. Its home position is then an alternate (RFC 0022, section 5.1), and readiness carries a warning (`TASK_READINESS_FLAGS_RECOVERY_SITE`).

A pilot who sees that a dock is damaged stops it (`MAV_CMD_DOCK_STOP`). Its unit is then not ready until a person allows the dock to move again.

Where docks take turns, the aircraft send their position at 2 Hz or more. The site's local link must reach the points where they hold (RFC 0022, section 6).

A dock on a vehicle sets `DOCK_CAP_FLAGS_MOBILE` and publishes its position. The return point of its aircraft follows that position, within the geofence (RFC 0022, section 5). An aircraft that cannot follow it without a link needs an alternate that does not move.

In a power outage, `DOCK_STATUS_FLAGS_ON_BACKUP_POWER` shows which docks have lost their external power. Some docks can then still launch and recover an aircraft, but not recharge it. `launch_blockers` and `recovery_blockers` say which.

### 2.2 Weather at the dock

The remote pilot in command must know the weather before each launch, and is often kilometers away from the dock. The nearest airport report can be far from the dock and an hour old. The dock's own station shows the wind and the rain on that roof at that moment, and with some docks the gusts. The NIJ brief on DFR programs asks for such monitoring at launch sites ([NIJ/CJTTEC, NCJ 311130](https://cjttec.org/files/696505cbb7939)).

A dock says three things about the weather (RFC 0022, section 8.1), and a DFR system uses all of them:

- **The limits** (`DOCK_INFO`). The agency gives each dock the limits of its aircraft once: wind, gusts, temperature, precipitation and battery charge. No pilot has to remember them for each type of aircraft.
- **The blockers** (`launch_blockers` in `DOCK_STATUS`). Outside a limit, the dock holds the launch and names the reason, for example the wind. The unit then has a weather blocker, and dispatch sees why the closest unit is skipped.
- **The readings** (`GROUND_WEATHER`). The remote pilot's station shows each one next to its limit. The pilot decides, with other weather sources as well, because no dock knows the minima of the authorization.

The readings also serve the way back. Rising wind tells the pilot in time to come back early or to use another dock. Weather that only stops launches leaves the way back open. In wind above the limit to open, only an aircraft close to its open bay can still come in (RFC 0022, section 8.1).

## Part 3: Tasking in a DFR system

[RFC 0023](https://github.com/mavlink/rfcs/pull/34) proposes a way to ask an automated unit for a job, to follow it and to end it. In a DFR system, the job is the response to a call, wherever the aircraft starts.

RFC 0023 has a core and optional parts, which it lists under What an implementation needs. A manager announces its parts in `TASK_MANAGER_INFO`. A DFR system uses them as follows:

| Part | RFC 0023 | A DFR task manager | Because |
|---|---|---|---|
| Core, with `TASK_TYPE_OBSERVE_POINT` | Its core sections | must have it | Every call has a place, and an outcome that dispatch must learn |
| Optional request fields: altitude, standoff, time on scene, docks, required capabilities | 3 | should apply them, and must apply the altitude where aircraft of different managers can meet (3.7) | The scene, the authorization and other aircraft set limits (3.1) |
| Confirmation | 6 | must have it, unless every launch runs under a standing policy, with a pilot on duty | The remote pilot decides (3.2) |
| `TASK_TYPE_OBSERVE_AREA` | 3 | should have it | Searches |
| Updates and preemption | 9 | should have them | Locations are corrected, and aircraft are rerouted (3.1) |
| All records, also after a restart | 10 | should keep them | After a power cut, dispatch can still learn whether a call was flown |
| Estimates | 13.1 | should have them | Dispatch compares units for one location (3.6) |
| Several aircraft, continuous coverage | 13.2 to 13.4, 13.6 | has them where incidents need more than one aircraft | One view, or one battery, is not enough (3.7) |
| Docks | 19 | uses them for units with a dock | Part 2 |
| Stored plans, groups, chained managers | 3, 13.5, 18 | has them where the program needs them | Flights planned in advance (3.1); several providers (3.7) |

A manager that lacks a part declines a request that needs it (RFC 0023, section 5).

### 3.1 From a call to a task

The requester is the dispatch software, a bridge from the CAD system, or the remote pilot's own station. All positions of a dispatch center share one requester identity, which its backup center takes over. Any dispatcher can then release or reroute an aircraft. A flight that the pilot starts should be a task as well, so that it has a reference and a record (1.9). The requester fills in `TASK_REQUEST` from the call:

| Field | In a DFR system |
|---|---|
| `task_type` | `TASK_TYPE_OBSERVE_POINT` for a call with a location, `TASK_TYPE_OBSERVE_AREA` for a search. `TASK_TYPE_STORED_PLAN` for a flight planned in advance, where the agency's policy allows one, such as the overview of a public event or a training flight, but never where another manager's aircraft fly (RFC 0023, section 13.6) |
| `latitude`, `longitude`, `target_radius` | The target, which is the location of the call, with its uncertainty as a 95 % radius, or for a search the center and radius of the area. A call location is an estimate, never a precise destination (RFC 0023, section 3) |
| `latest_start_usec` | Tens of seconds to a few minutes after sending: after that, ground units are closer (3.4). It leaves time for the pilot's decision and for the unit's `time_to_launch` |
| `flags` | `TASK_REQUEST_FLAGS_REQUIRE_CONFIRMATION`, unless a standing policy allows a launch that the pilot only monitors (3.2) |
| `priority` | The priority of the call, converted to MAVLink's scale: 1 is the highest, and 0 means not stated |
| `origin` | Dispatcher, field unit, information center, remote pilot or an automated rule |
| `reference` | The CAD incident number, in at most 32 characters. An NG911 incident identifier is longer, and the dispatch software maps it. It carries no personal data (1.10) |
| `observation_altitude` | Where several managers serve an area, the layer of the manager that is asked, as a binding altitude (3.7). Otherwise what the scene needs. The manager lowers an altitude above its ceiling, and declines a binding one |
| `standoff_distance` | What the scene needs, for example so that the aircraft does not hover over people |
| `required_features` | Every optional field that the call depends on, such as the layer or the standoff. A manager that cannot apply it then declines (RFC 0023, section 15) |
| `on_scene_duration` | 0 for most calls, which the dispatcher releases. Set with continuous coverage (RFC 0023, section 13.4) |
| `vehicle_min`, `vehicle_max` | 0 for a single aircraft; more for a scene that needs several views (3.7) |
| `required_vehicle_caps` | What the call needs, for example thermal imaging for a search at night |
| `recovery_system_id`, `launch_system_ids` | Usually 0. They name docks and limit the choice, for example to keep the aircraft of another district available |

Later information about the call goes out as an update of the same task (RFC 0023, section 9). Examples are a better location, a larger search radius, and an incident number that came late or changed when two calls were merged. The aircraft follows an update at once, so the pilot's station announces it and shows the new target.

A different call is always a new task. So is a target far from the one that the pilot accepted, for example more than 500 m away. Agencies also reroute an aircraft in flight to a more urgent call ([NIJ/CJTTEC, NCJ 311130](https://cjttec.org/files/696505cbb7939)).

When the same aircraft goes, the new task preempts the old one, and the aircraft flies to it from where it is. The old task goes on until the new one is active, so no call is dropped while the pilot decides (3.2). An aircraft on its way back can take the next call in the same way. If its pilot called it back or steers it, the pilot must accept first, also under a standing policy (RFC 0023, section 9.2).

### 3.2 The remote pilot's decision

The remote pilot in command has final authority over the flight (RFC 0023, section 6). In most programs, a person decides whether to launch for each call ([NIJ/CJTTEC, NCJ 311130](https://cjttec.org/files/696505cbb7939)). A DFR task therefore waits as `MAV_TASK_STATE_PENDING_CONFIRMATION` until the pilot answers with `MAV_CMD_TASK_RESPOND`. The pilot's station shows the task with its reference, its priority and its target or stored plan. Dispatch sees at the same time that the unit is asked, and not yet on its way.

Without an answer, the task ends at its deadline at the latest. A DFR manager should decline it sooner, for example after 20 s (`TASK_REASON_STAFFING`), so that dispatch can ask another unit in time. The pilot then counts as absent until they report back (RFC 0023, section 12).

With several aircraft, each remote pilot answers for those under their own command (RFC 0023, section 13.3). The authorization says how many aircraft one pilot may have in the air, often one (4.3). A pilot can cover more units than that. Only a manager of all the pilot's units sees that limit, so one fleet manager should serve them. At the limit, it counts the others as not ready (`vehicle_ready`), and dispatch sends a unit of another pilot.

Some programs launch without a pilot's decision for each call, under a standing policy: an automated launch that the pilot monitors. A remote pilot must still be on duty for the aircraft. Without one, the unit reports `TASK_READINESS_FLAGS_OPERATOR`, and nothing launches (how it learns that is an open question in RFC 0023). A manager advertises such launches with `TASK_MANAGER_CAP_FLAGS_AUTO_ACCEPT`. Dispatch cannot take the decision away from the pilot: a manager set to ask the pilot asks, whatever the request says.

Figure 10 shows how a pending task reaches the remote pilot's station, and what follows from the pilot's answer or from none.

<p align="center">
  <img src="0021-drone-as-first-responder/confirm.png" alt="The remote pilot in command accepts or declines a pending task; without an answer it ends at its deadline at the latest">
</p>

<p align="center"><em>Figure 10. The remote pilot's station shows a pending task with its reference, its priority, and its target or stored plan; the screen is an example. The aircraft launches only when the pilot accepts, and a DFR manager should decline a task without an answer sooner than at its deadline (3.2). Logos name example implementations.</em></p>

### 3.3 A response, message by message

Figure 11 draws a call answered by a docked unit, with the pilot's confirmation.

<p align="center">
  <img src="0021-drone-as-first-responder/sequence.png" alt="A docked unit answers a call: the pilot confirms, the dock opens, and the task ends when the aircraft is secured">
</p>

<p align="center"><em>Figure 11. The main messages of a call answered by a docked unit (RFC 0023, sections 16 and 19). The task manager broadcasts each TASK_STATUS, so dispatch and the remote pilot see the same reports; acknowledgements and the dock's own status are left out.</em></p>

Figure 12 follows one response through the fields of `TASK_STATUS` and `DOCK_STATUS`. The task is accepted before the aircraft moves, active from the command to arm, and completed when the aircraft is secured in its dock.

<p align="center">
  <img src="0021-drone-as-first-responder/states.png" alt="One response in eight moments: the task's state, the aircraft's phase, its flags and its dock are reported separately">
</p>

<p align="center"><em>Figure 12. A call answered from a dock, with what TASK_STATUS (RFC 0023, section 4) and DOCK_STATUS (RFC 0022, section 2) report at each moment. The task is completed when the dock reports the aircraft secured, or after a configured time; enum prefixes are omitted.</em></p>

A drone that a crew carries goes through the same states without a dock. The task ends when the aircraft has landed at the crew and is disarmed.

Where the crew launches from its own station, without the task manager, the manager cannot hold the aircraft back. The task is then active as soon as the pilot accepts it, while its phase is still `TASK_PHASE_PREPARING`. Such a crew launches only while a signed report of its own aircraft, at most 5 s old, shows the task active with `TASK_REASON_NONE`. It launches the aircraft once for a task. When the call is cancelled or its deadline comes close, the report gives that reason instead (RFC 0023, section 4).

"On scene" is `TASK_PHASE_ON_SCENE`, which keeps "aircraft first on scene" comparable with ground units. The aircraft becomes useful when `TASK_STATUS_FLAGS_TARGET_IN_VIEW` is set, and dispatch should show both. It should also show `remaining_time`, so that a relief can leave in time.

On scene, the pilot can take direct control to follow what happens. The manager then stops steering and reports `TASK_STATUS_FLAGS_OPERATOR_CONTROL`, and the task goes on, still on scene (RFC 0023, sections 4 and 11). It does not take the aircraft back, so the pilot also starts the return. The manager still prepares the dock for it (RFC 0023, section 19).

A pilot who ends a task says why (RFC 0023, section 7), for example because a rescue helicopter comes in (`TASK_REASON_SAFETY`). Dispatch reads that reason before it sends another unit.

The dispatcher ends the response by releasing the task, and the aircraft returns. The unit stays busy until the aircraft is secured in its dock or, without a dock, is back at its recovery site and disarmed.

### 3.4 The start deadline

The deadline in the request stops a late launch for a call that has since been handled, wherever the request waited (RFC 0023, section 8). A dispatcher's local timeout cannot do that.

Figure 13 follows four requests against one deadline.

<p align="center">
  <img src="0021-drone-as-first-responder/deadline.png" alt="No aircraft starts for a call after the deadline in its request, wherever the request waited">
</p>

<p align="center"><em>Figure 13. Four requests against one deadline: the manager starts the aircraft only while its UTC time plus its time uncertainty is before latest_start_usec (RFC 0023, section 8). The one later start is a relief for continuous coverage.</em></p>

### 3.5 Lost replies and lost links

Dispatch software follows the rules for requesters in RFC 0023, sections 10 and 15. Four of them matter most to a dispatcher:

- A request without an answer counts as possibly launched. The unit is shown as "Assigned (outcome unknown)", never as available (5.1).
- The software sends the same request again, which is safe, and asks for the task's status when the link returns. A final state, such as completed or cancelled, settles the question: nothing is under way for the call, and nothing will start. Another unit can then go. If the pilot still flies the first aircraft, the report says so. An acknowledgement alone settles nothing.
- While the unit does not know the request or has not started, the software can cancel it with `Only If Not Started` and ask for the status again. Without an answer, the outcome stays unknown.
- It never sends the call to another unit as an automatic retry, which NG911 guidance would allow (5.2).

A dispatcher who cannot wait calls the remote pilot, or sends another unit and accepts that two aircraft may arrive. Where the units have different managers, each request already carries its manager's altitude layer, so the aircraft stay apart over the scene (3.7).

Figure 14 shows six links of a DFR unit, and what goes on when each one is lost (RFC 0023, section 10).

<p align="center">
  <img src="0021-drone-as-first-responder/links.png" alt="When one of the six links of a DFR unit is lost, what happens next is fixed beforehand">
</p>

<p align="center"><em>Figure 14. Six links of a DFR unit, numbered as in the table of RFC 0023, section 10, which also says what is reported and what happens when each one returns.</em></p>

### 3.6 Readiness on the dispatch screen

Dispatch decides which unit to send before any task exists. `TASK_MANAGER_STATUS` tells, for each unit or fleet, whether it can take a call now, and if not, why not. It also tells how soon the unit would be in the air, how far it can go and for how long (RFC 0023, section 12). For a particular location, dispatch asks each unit for an estimate (RFC 0023, section 13.1).

A drone in the car of a crew reports in the same way, with a `time_to_launch` that includes the unpacking. So does an aircraft that its dock keeps switched off between calls (RFC 0023, section 19). After a flight, `time_until_ready` says when the unit can take the next call.

Figure 15 shows how dispatch sees that answer for several units and a fleet.

<p align="center">
  <img src="0021-drone-as-first-responder/readiness.png" alt="Dispatch sees which of its units can take a call now, how soon, and why the others cannot">
</p>

<p align="center"><em>Figure 15. Four units and a fleet as dispatch sees them when a call comes in. TASK_MANAGER_STATUS (RFC 0023, section 12) answers its questions about each unit or fleet, and one that has gone silent for longer than its validity counts as unknown.</em></p>

### 3.7 Several aircraft on one incident

A structure fire or a large search can need several aircraft, and one task asks one fleet manager for them. With `TASK_REQUEST_FLAGS_CONTINUOUS`, the manager also sends a relief before each one must recharge (RFC 0023, sections 13.3 and 13.4).

Figure 16 shows one task flown by several aircraft of a mixed fleet, each with its own remote pilot in command and its own `TASK_STATUS` report. One task manager places A and B on different sides of the scene, keeps them apart, and sends C to relieve A. A pilot who takes direct control keeps that aircraft clear of the others, and the manager keeps the others clear of it (RFC 0023, section 13.6).

<p align="center">
  <img src="0021-drone-as-first-responder/fleet.png" alt="One task manager has two aircraft watch a structure fire from two sides, and sends a third to relieve one of them">
</p>

<p align="center"><em>Figure 16. One task for two aircraft, with continuous coverage for two hours (RFC 0023, sections 13.3 and 13.4). Each aircraft has its own remote pilot in command and its own TASK_STATUS report, and A leaves only when C reports on scene with the fire in view.</em></p>

Two managers do not separate their aircraft from each other, so docks that can reach the same scene are best served by one fleet manager. Aircraft of different managers can still meet: from docks with a manager each, under mutual aid, or beside the drone of a crew. The same happens when a second unit goes because the first does not answer (3.5). Their docks take turns where they share airspace, for example on one roof ([RFC 0022](https://github.com/mavlink/rfcs/pull/33), section 6).

By then, often nobody can set both altitudes. Agencies should therefore agree beforehand, also for their own docks and crews, on one altitude layer for each task manager, and tell the pilots. Every request in a shared area carries the layer of the manager that it goes to, from the first one on. It is a binding altitude, counted from the ground at the request's own target (RFC 0023, section 13.6). The agreement therefore also names one reference for all layers, for example mean sea level.

Figure 17 shows three such requests, and the layer that each one carries.

<p align="center">
  <img src="0021-drone-as-first-responder/layers.png" alt="Over a shared area each task manager keeps to its own altitude layer, whoever asks it">
</p>

<p align="center"><em>Figure 17. The agencies agree beforehand on one altitude layer for each task manager, and every request in the shared area carries the layer of the manager that it goes to, as a binding altitude. The same rule covers a second dock of one agency and a crew's own drone; away from the scene the remote pilots keep the aircraft apart (RFC 0023, section 13.6).</em></p>

When a helicopter comes to the scene, each pilot gives way at once. Dispatch can end all its tasks at a manager with one command (RFC 0023, section 7).

## Part 4: Safety, security and regulatory considerations

### 4.1 Hazards of a DFR integration

The table lists the hazards that a link protocol can affect, and Figure 18 shows where in a deployment each one arises. [RFC 0022](https://github.com/mavlink/rfcs/pull/33), section 12, and [RFC 0023](https://github.com/mavlink/rfcs/pull/34), section 20, give the full mechanisms, their known limits and what stays outside MAVLink.

<p align="center">
  <img src="0021-drone-as-first-responder/hazards.png" alt="Hazards arise in every part of a DFR deployment, from the dispatch desk to the scene">
</p>

<p align="center"><em>Figure 18. Each pin marks where a hazard arises, numbered as in the table. The table gives what addresses it.</em></p>

| No. | Hazard | What addresses it | Defined in |
|---|---|---|---|
| 1 | A second aircraft is sent because the outcome of the first request is unknown (lost reply, timeout, restart) | Safe resends under the requester's key; a final state that settles the outcome; cancellation of an unknown key; no automatic retry elsewhere | RFC 0023, 2, 7, 10, 15 |
| 2 | A delayed or queued request launches after the call is over | A start deadline enforced by the manager; no tasks without valid UTC; no launch command through a link that can deliver it late; a launch by the crew only on a signed report at most 5 s old | RFC 0023, 4, 8 |
| 3 | Acceptance read as takeoff, or a closed cover read as a secured aircraft | Separate state, phase and facts; phases only from observations; separate cover, aircraft presence and charge state | RFC 0022, 2; RFC 0023, 4 |
| 4 | "Help is coming" when it is not | Pending, accepted and active are distinct states; declines with reasons; pending tasks end by their deadline | RFC 0023, 6, 8 |
| 5 | Two controllers fly the same aircraft, or a stale controller acts after a takeover | Control handover; only the controlling pilot confirms tasks; the manager stops steering when the pilot takes over, its late commands have no effect, and it does not take control back | 1.2; RFC 0023, 6, 11 |
| 6 | The wrong aircraft or location | Task key, reference, target or stored plan, and assigned aircraft in every status; location uncertainty carried with the target; updates by explicit revision, and a new decision of the pilot for a distant target | 3.1; RFC 0023, 3, 4, 9 |
| 7 | An optional constraint is silently ignored (for example a standoff) | Required features, and limits that rank above the request: managers decline what they cannot apply | RFC 0023, 3, 13 |
| 8 | Another system's heartbeat hides the loss of the remote pilot's link | No other system, dock or manager sends the aircraft a heartbeat that it takes for its ground station's | 1.1, 1.2; RFC 0022, 1; RFC 0023, 1, 15 |
| 9 | A broadcast request or dock command reaches every unit | Requests and commands are addressed to one component; broadcasts are ignored | RFC 0022, 3; RFC 0023, 5, 7 |
| 10 | Two task managers task the same aircraft | One task manager per aircraft; a manager that sees another report one of its aircraft, outside a chain, holds it back and reports the conflict | RFC 0023, 1, 18.2 |
| 11 | The dock moves, or an aircraft launches or lands, while a person is at the dock | Local control and the stop at the site end every ready state, survive a restart and are released only there; allowing motion again after a remote stop moves nothing | RFC 0022, 3 |
| 12 | Energy runs out, or the dock cannot receive the aircraft | Endurance and service radius in readiness; a bay assigned before takeoff; a dock that prepares without a link; a return point that follows a mobile dock; alternates | 1.4; RFC 0022, 4, 5; RFC 0023, 12, 19 |
| 13 | The aircraft descends onto a dock that is not open or not ready | It lands in a dock only after it has seen the bay ready for recovery, and otherwise at an alternate; the bay stays open for it when the link drops during the descent | 2.1; RFC 0022, 3, 5.1 |
| 14 | Dock mechanisms move with an aircraft on the pad or armed | Dock interlocks and refusal reasons; no motion without current evidence that the aircraft is disarmed, or while a launch command can be on its way; a stop command that no running action holds up | RFC 0022, 3 |
| 15 | The aircraft arms while still charging and loses its low-battery failsafe | Charging stops before arming; the aircraft's battery never reports charging while armed | RFC 0022, 7 |
| 16 | Links are lost, disrupted, intermittent or limited | A fixed behavior for the loss of each link; progress never inferred; resends with backoff; reduced rates with a stated validity; clocks that hold over without GNSS | RFC 0022, 5, 10; RFC 0023, 8, 10, 17 |
| 17 | Stale or missing information looks current | UTC timestamps, sequence numbers and nominal rates; unknown values marked invalid; readiness with a stated validity | RFC 0022, 2; RFC 0023, 4, 12 |
| 18 | A remote tasking component disables a safety function | Managers never disable flight stack safety functions, anti-collision lights or failsafes, never steer against an acting failsafe, and never command flight termination | 1.6; RFC 0023, 11 |
| 19 | Aircraft of one task or group come too close to each other | The manager keeps the aircraft that it steers apart in every phase, and clear of one that it does not steer; the returns, holds and landing places that it set before each launch keep them apart without it; docks that share airspace take turns | RFC 0022, 6; RFC 0023, 13.6 |
| 20 | Coverage silently drops below what was asked | One report per aircraft; flags for a shortfall and for a gap in every report; reliefs for continuous coverage | RFC 0023, 13.3, 13.4 |
| 21 | Part of a group is accepted when all of it was needed | All or none: the manager accepts every task of the group or none | RFC 0023, 13.5 |
| 22 | A manager flies one aircraft where several were asked, or sends no relief where continuous coverage was asked | Required features: a manager that does not apply those fields declines the request | RFC 0023, 3, 13.3, 13.4 |
| 23 | A relief launches long after the call | After the start deadline, only a relief for an active task with continuous coverage, within the task's time on scene | RFC 0023, 13.4 |
| 24 | An aircraft is asked for a view it cannot give, for example a fixed-wing aircraft asked to hold over a point | Required capabilities; the manager flies the geometry its aircraft can fly, with the standoff as a minimum | 1.4; RFC 0023, 3, 13.2 |
| 25 | Aircraft of two managers over one scene (a relief sent as a second task, units of two docks, or a chain of managers) | Each manager gets its own binding altitude layer; docks of different managers that share airspace take turns | 3.7; RFC 0022, 6; RFC 0023, 13.6 |
| 26 | A task circulates between managers | No automatic retry at any hop; a manager declines a loop; the start deadline ends any loop that is not detected | RFC 0023, 10, 18.2 |

RFC 0022, section 12.1, also covers the weather at the dock (2.2) and a battery fire in it.

### 4.2 Security and privacy

The security rules of 1.10 and of both protocols apply. DFR adds:

- **Protected data.** Where an agency's rules protect any carried data, the transport encryption must meet them, for example with validated cryptographic modules. One such rule is the FBI CJIS Security Policy. Signing alone does not meet it.
- **Signing keys.** Any holder of a key can act in another's name. The pilot's link needs a key that no requester holds, or a requester could confirm its own request. PX4 and ArduPilot use one key for all links of an aircraft (RFC 0022, section 12.2). So every dock or requester on such a link can also command the aircraft.
- **Mutual aid.** Each agency's link to a task manager or a dock should have its own key. Docks of two agencies that take turns share a key for that alone (RFC 0022, section 12.2). Where agencies join their networks, their aircraft and docks need different system IDs (RFC 0023, section 18.2).
- **Location sensitivity.** Dock positions, the control station position broadcast by Remote ID and live aircraft positions reveal operations. Systems should not republish them beyond what is required.
- **Incident location.** The target in `TASK_STATUS` and `TASK_ESTIMATE` is the incident location, often a residence. Where it must not be broadcast, the manager withholds it on those links ([RFC 0023](https://github.com/mavlink/rfcs/pull/34), section 20.2). The aircraft's position and its camera's view lead there too, so a bridge holds them back as well.

### 4.3 Regulatory considerations

In the United States, most programs fly under Part 107 or a public safety waiver of the Federal Aviation Administration, FAA ([NIJ/CJTTEC, NCJ 311130](https://cjttec.org/files/696505cbb7939)).

Its expedited waiver for public safety organizations comes in two versions ([FAQ](https://www.faa.gov/uas/public_safety_gov/public_safety_toolkit/Public_Aircraft-Public_Safety_Operation_CoW-COA_FAQ.pdf)). One is generally for flights up to 200 ft above the ground, the other for up to 400 ft with electronic detect and avoid. Both assume one remote pilot per aircraft (FAQ version 9, question 28). Other waivers are granted case by case, and [one of March 2026](https://www.faa.gov/sites/faa.gov/files/91-113-2026-00182%20New%20York%20City%20Police%20Department%20-%20CoW.pdf) lets a police remote pilot fly up to four aircraft (provision 11).

Several conditions of the expedited waiver are among the themes below ([checklist](https://www.faa.gov/uas/public_safety_gov/public_safety_toolkit/PAO-PSO_91_BVLOS_200_foot_Waiver_Checklist.pdf)). For example, the lost-link return is programmed before takeoff. When an aircraft flies away and can endanger others, the pilot at once reports its last position, altitude, direction and remaining flight time (item 18).

A general rule for routine beyond-visual-line-of-sight operations (14 CFR part 108) was proposed in 2025 ([90 FR 38212](https://www.govinfo.gov/content/pkg/FR-2025-08-07/html/2025-14992.htm)). The final rule is not published yet (December 2026).

The European Union, the United Kingdom, Canada and Australia authorize comparable civil operations through risk assessments such as SORA (Specific Operations Risk Assessment). In the European Union, each state regulates police and fire flights unless it opts in to the EU rules ([Regulation (EU) 2018/1139](https://eur-lex.europa.eu/eli/reg/2018/1139/oj/eng), Article 2).

The profile and the two protocols support what these rules ask of operating organizations:

| Requirement theme found in current and proposed rules | How MAVLink supports it |
|---|---|
| Ground equipment such as docks monitors and reports the information needed for safe flight | `DOCK_STATUS` broadcast continuously, faults as conditions, events for changes |
| A predetermined action on loss of the command and control link, set before flight | `TASK_MANAGER_INFO.link_loss_action` and `link_loss_timeout`; readiness blocker when not configured |
| Designated alternate landing sites and access-controlled takeoff and landing areas | Rally points, recovery dock in the task, recovery site blocker or warning, dock identity |
| The operating organization knows the location and altitude of each aircraft at all times | Telemetry profile with explicit altitude references; contact loss reported, and the last known position kept |
| Awareness of other traffic | `ADSB_VEHICLE` (1.7); detect and avoid stays outside MAVLink |
| Weather minima and limits, including icing | `GROUND_WEATHER` (visibility, cloud base, precipitation, icing, gusts); the limits for a launch in `DOCK_INFO`; weather blockers and warnings |
| Anti-collision lighting on in flight, dimmed or switched off only by a person and only for safety | Anti-collision lights are never commandable by a task |
| Remote ID for beyond-visual-line-of-sight flight, including the control station or takeoff location | Open Drone ID profile; Remote ID blocker |
| One remote pilot per aircraft unless authorized otherwise, and handover procedures between remote pilots | Operator blocker; an aircraft counted ready only with a pilot; confirmation per aircraft; control handover; pilot override |
| Airspace authorization, temporary flight restrictions and emergency authorizations | Kept outside MAVLink; reported as an airspace blocker or decline reason |
| Records of each flight, and reports of close encounters with crewed aircraft | Task records with reference, UTC times, aircraft and pilot station; logs with positions and traffic (`ADSB_VEHICLE`) |

## Part 5: Interoperability mappings

These mappings are informative.

### 5.1 Dispatch unit status

CAD systems track units with status codes, which agencies map to common codes when they exchange data. APCO ANS 1.116.2 and the NENA Emergency Incident Data Object (EIDO) define such codes. The EIDO also has a resource type for drones, "UnmannedAerialVehicle". A bridge can derive a unit's status from `TASK_MANAGER_STATUS` and `TASK_STATUS`:

| MAVLink | Dispatch unit status |
|---|---|
| Readiness ready, no task | Available |
| Not ready: maintenance | Out of service |
| Not ready: aircraft, dock or equipment fault, or energy when nothing charges, conditions or swaps the battery (battery health) | Equipment issues |
| Not ready: no remote pilot | Unmanned (not staffed; for a drone, a board should say "no remote pilot") |
| Not ready: weather or airspace, or energy while the dock charges, conditions or swaps the battery (`DOCK_STATUS.charge_state`) | Not available, at station (a hold, not a fault) |
| Request sent with no status yet or with `MAV_TASK_STATE_NO_RECORD`, a state that the bridge does not know, or outcome unknown ([RFC 0023](https://github.com/mavlink/rfcs/pull/34), section 10) | Assigned (outcome unknown), never Available |
| `MAV_TASK_STATE_PENDING_CONFIRMATION` | Assigned (decision pending) |
| `MAV_TASK_STATE_ACCEPTED` | Acknowledged |
| `TASK_PHASE_LAUNCHING` | Dispatched |
| `TASK_PHASE_EN_ROUTE` | En route |
| `TASK_PHASE_ON_SCENE` | On scene (arrived) |
| `TASK_PHASE_RETURNING` | Cleared, returning to station |
| `TASK_PHASE_LANDED` with `TASK_STATUS_FLAGS_LANDED_AWAY` | At location (landed away from the unit's docks and normal landing sites) |
| `TASK_PHASE_LANDED` at the dock, not secured | At station, not available |
| `TASK_PHASE_SECURED`, then readiness ready again | Available |

An EIDO splits these names. Its primary status is Available in the first and last rows, and NotAvailable in all others. A program that reroutes aircraft (3.1) can give ConditionallyAvailable for one on a call or on its way back. The rest of the name is the secondary status, for example Station, Assigned or EnRoute. The standard requires at least one, and its registry has neither Available nor NotAvailable. A unit with nothing more to say gives Station in its dock, and InService elsewhere.

A unit on a task takes its status from the task, whatever its blockers are. For a unit without one, the first row that fits gives the status when several blockers apply.

Dispatched marks the launch here, so a program that measures turnout time counts from Assigned.

With a fleet manager, an aircraft on a task is its own dispatch unit. A task with several aircraft, or a group, then maps to one incident with several units.

The aircraft takes its status from its current assignment, among the reports that name it in tasks that are not terminal. An active task comes first, then an accepted one, then one that waits for confirmation. So during a preemption, the board shows the old task until the new one is active. Within one task, the assignment with the highest `vehicle_index` that has not ended counts.

MAVLink readiness does not tell idle aircraft apart, so a board shows the fleet's idle aircraft as one entry, with `vehicle_ready` of `vehicle_total` available. The state of a dock bay (`DOCK_STATUS`) never makes an aircraft available: the bay knows neither the aircraft's checks nor its pilot.

A unit without a dock has no `TASK_PHASE_SECURED`: landed and disarmed at its recovery site counts as secured. A drone that a crew carries is with the crew, so the board leaves "at station" out for it.

The rest maps as follows:

- `MAV_TASK_STATE_RECEIVED` shows Assigned (decision pending), and so does `TASK_STATUS_FLAGS_AWAITING_CONFIRMATION`, whatever the state. `TASK_PHASE_PREPARING` shows Acknowledged (also in an active task, 3.3), and `TASK_PHASE_LANDING` shows Cleared, returning to station.
- A task that ends without a flight returns the unit to its readiness status.
- `TASK_READINESS_UNKNOWN`, or a status whose `validity` has passed, shows Not available, never Available.
- The blockers for link, navigation, Remote ID, payload and time show Equipment issues. Those for configuration, policy and recovery site show Not available, at station.
- The blocker for no aircraft shows Not available. So do the busy blocker of a unit without a task and a blocker that the bridge does not know.
- `TASK_STATUS_FLAGS_VEHICLE_CONTACT_LOST` keeps the last status on the board, marked as not current. So does an open task whose reports stop for five periods (5 s at 1 Hz).
- An aircraft that landed away stays At location after its task has ended, until it is back and its unit is ready. A lost one (`TASK_REASON_VEHICLE_LOST`) shows Equipment issues until it is back or replaced. The board gives the last known position and its time, because people must go there.
- When dispatch did not release the task, returning shows the reason, for example energy, a lost link or the pilot's decision.
- Without a dock, an energy blocker with a known `time_until_ready` is a hold, for example while the crew swaps the battery.
- A flight on a stored plan answers no call. The common codes have Event and Training for such flights.

Figure 19 shows the status board that dispatch sees, and the statuses of one response.

<p align="center">
  <img src="0021-drone-as-first-responder/unitstatus.png" alt="Dispatch sees every drone unit on its status board, derived from two MAVLink messages">
</p>

<p align="center"><em>Figure 19. The unit status board of dispatch, with units in five states, and the steps of one response as the board shows them; enum prefixes are omitted. The unit is available again only when its aircraft is secured and its readiness is ready.</em></p>

### 5.2 NG911 requests and emergency resource messages

NG911 conveyance (NENA-STA-024.1.1-2025) and OASIS EDXL-RM 1.0 describe how requests for resources are answered. The task states map onto the response codes for a `RequestForService` in the first and onto the response types of the second:

| MAVLink | NENA-STA-024 response | EDXL-RM |
|---|---|---|
| `MAV_TASK_STATE_RECEIVED` | 182 Queued | |
| `MAV_TASK_STATE_PENDING_CONFIRMATION` | 180 Offered | |
| `MAV_TASK_STATE_ACCEPTED`, or `MAV_TASK_STATE_ACTIVE` where the bridge has seen no accepted report | 200 (accepted) | Accept |
| The same with `TASK_STATUS_FLAGS_CONDITIONAL` | 200 (accepted) | Provisional |
| `MAV_TASK_STATE_DECLINED`, `TASK_REASON_OUT_OF_AREA` | 606 | Decline |
| `MAV_TASK_STATE_DECLINED`, `TASK_REASON_NOT_AUTHORIZED` or `TASK_REASON_POLICY` | 403 | Decline |
| `MAV_TASK_STATE_DECLINED`, `TASK_REASON_UNSUPPORTED` | 488 | Decline |
| `MAV_TASK_STATE_DECLINED`, other reasons (including `TASK_REASON_BUSY` and `TASK_REASON_NOT_READY`) | 603 | Decline |
| `MAV_TASK_STATE_EXPIRED` before acceptance | 408 | Decline |
| `TASK_STATUS.eta`, `remaining_time` | | EstimatedArrival, EndAvailable |
| No answer, or `MAV_TASK_STATE_NO_RECORD` (outcome unknown) | 504 | |

With several aircraft, the response follows the task's state, which is the same in every report. EstimatedArrival and EndAvailable come from each aircraft's report, one resource per aircraft.

This profile differs from NG911 guidance in one case. For a 504 (no answer), that guidance is to retry or to find an alternate agency. The software retries only the same unit, because the unanswered request may already have launched an aircraft (3.5).

A `CancelRequest` from NG911 and a "ReleaseResource" from EDXL-RM become `MAV_CMD_TASK_CANCEL`. "RequestReturn" in EDXL-RM does not: there, an owner wants its resource back.

### 5.3 TAK and Cursor on Target

TAK clients exchange tasking and replies as Cursor on Target (CoT) events. A bridge links each reply to its tasking with the `p-t` relation. It maps task states to the CoT reply types (named as in MITRE CoTtypes.xml):

| MAVLink | CoT reply |
|---|---|
| `MAV_TASK_STATE_RECEIVED` | `y-a-r` received |
| `MAV_TASK_STATE_PENDING_CONFIRMATION` (the remote pilot is deciding) | `y-s-r` reviewing |
| `MAV_TASK_STATE_ACCEPTED`, or `MAV_TASK_STATE_ACTIVE` while every aircraft is still in `TASK_PHASE_PREPARING` (3.3) | `y-a-w` wilco |
| `MAV_TASK_STATE_ACTIVE` | `y-s-e` executing |
| `MAV_TASK_STATE_ACTIVE` with a reason for its end | `y-s-c` canceling |
| `MAV_TASK_STATE_COMPLETED` | `y-c-s` complete, success |
| `MAV_TASK_STATE_DECLINED` with `TASK_REASON_BUSY`, `TASK_REASON_NOT_READY`, `TASK_REASON_EQUIPMENT` or `TASK_REASON_STAFFING` (no aircraft or crew available) | `y-c-f-a` fail, no assets |
| `MAV_TASK_STATE_DECLINED` with `TASK_REASON_INVALID` or `TASK_REASON_UNSUPPORTED` | `y-c-f-b` fail, bad request |
| `MAV_TASK_STATE_DECLINED` with `TASK_REASON_NOT_AUTHORIZED` or `TASK_REASON_POLICY` | `y-c-f-d` fail, denied |
| `MAV_TASK_STATE_DECLINED` with `TASK_REASON_DECLINED_BY_OPERATOR` (the remote pilot's decline without a reason) or any other reason | `y-c-f-r` fail, rejected |
| `MAV_TASK_STATE_EXPIRED`, or `MAV_TASK_STATE_DECLINED` with `TASK_REASON_DEADLINE` | `y-c-f-s` fail, stale |
| `MAV_TASK_STATE_CANCELLED` | `y-c-f-x` fail, cancelled |
| `MAV_TASK_STATE_FAILED` | `y-c-f` fail |

A remote pilot's decline with a reason maps as that reason does. Once a report of the active task gives a reason for its end, a bridge sends `y-s-c` in place of `y-s-e` or `y-a-w`. Three reasons do not count: the manager can withdraw `TASK_REASON_DEADLINE`, and `TASK_REASON_DONE` and `TASK_REASON_DURATION_ELAPSED` cancel nothing.

With several aircraft, each aircraft is its own marker, from its own position and its current assignment (5.1). The reply stays per task, because the task's state is the same in every report.

A bridge places each aircraft from `GLOBAL_POSITION_INT` (latitude and longitude). It marks the tasking point from the target of a `TASK_STATUS` report, when that has one (`latitude`, `longitude`, `target_radius`). The CoT `hae` value is the ellipsoid height, `GPS_RAW_INT.alt_ellipsoid` (1.5). When the aircraft does not provide `alt_ellipsoid`, the bridge sends the CoT unknown height (hae 9999999.0) rather than 0.

A tasking that arrives from TAK is a candidate for a decision by the person at the requester. A bridge must not turn it into a `TASK_REQUEST` without the requester's authorization. A bridge that sends one acts as a requester (Roles) and is authorized as one (1.2).

Figure 20 shows what a bridge sends to TAK for the unit, its camera (1.6) and the task, and how a tasking from TAK waits for a person.

<p align="center">
  <img src="0021-drone-as-first-responder/tak.png" alt="A TAK bridge shows the unit and its task on TAK maps, and a tasking from TAK stays a person's decision">
</p>

<p align="center"><em>Figure 20. A TAK bridge turns MAVLink positions, camera status, video and task status into what a TAK map shows. A tasking from TAK is a candidate for a decision by the person at the requester. Logos name example implementations.</em></p>

### 5.4 Other related work

- **UNIVIP** ([univip.org](https://univip.org/), draft 0.3) is a draft protocol for connecting vehicles and docks to video management and fleet systems. Its dock states map onto `DOCK_STATE` and the weather flags in `launch_blockers`, its availability state onto `TASK_READINESS` with its blockers and quantities. Its dock commands map onto `MAV_CMD_DO_DOCK` actions, and its operation identifier onto the task key with its reference. The launch command maps to a task, because no dock action launches an aircraft.
- **Vendor lifecycle events.** At least one dock vendor's public event interface ([event API](https://fh.dji.com/user-manual/en/custom-development/flighthub-sync-release/event-api.html)) reports DFR stages close to the task phases here. A gateway can map them, with their event and incident identifiers, onto `TASK_STATUS`.
- **Video metadata.** Systems that carry MISB ST 0601 KLV in their video can put the task reference in the Mission ID (tag 3). They can also put the task's start time in the Event Start Time (tag 72).

## Part 6: Compatibility and implementation

### 6.1 Compatibility

The profile changes nothing for systems that do not follow it. Most of Part 1 needs only services that exist today. Docks (Part 2) and tasking (Part 3) can follow in either order.

### 6.2 Implementation and prototyping plan

The author ([TSC21](https://github.com/TSC21)) will implement what DFR systems need in the open-source projects they already use, PX4 and QGroundControl first:

1. PX4: the dock check before landing (RFC 0022, section 5.1). A return or a lost-link landing then never descends onto a dock that is not ready. PX4 releases carry the check once `DOCK_STATUS` is in common.xml (RFC 0022, section 13.3). PX4 gets no task manager: the role runs beside it, for example on a companion computer or a dock computer.
2. QGroundControl: dock status, weather and actions, task confirmation, task status and readiness.

The dock's side is for dock makers to build, and the requester for makers of dispatch software. The task manager is for integrators, and for makers of docks and remote operations software.

### 6.3 Interoperability tests

A DFR system passes the tests of RFC 0022 and RFC 0023 that concern its roles. These tests cover what the profile adds.

<details>
<summary>Nine tests</summary>

1. **One response end to end.** A CAD test call becomes a task for a docked unit. The remote pilot accepts it, the dock opens, and the aircraft flies to the scene, is released, returns and is secured. The unit board shows each status of 5.1 in order. The test site, or the simulated one, lies well above sea level, so that a wrong altitude reference shows (1.4).
    - The task record carries the incident and the pilot station in command, and should carry the times of the recording. The UTC times of the record, the aircraft's log and the captures agree within 2 s, so that all three can be joined (1.9).
    - In a second run, another station takes control in flight, and the record shows both stations with the time of the handover. In a third, dispatch corrects the address in flight, and the pilot's station announces it.
2. **Recovery without a link.** The link between the operations side and the unit drops during a response. The aircraft returns under its lost-link action, asks its dock to prepare for recovery, and lands. The board marks the unit's last status as not current until the link returns, and then shows the real one.
3. **Weather skips the closest unit.** The wind at one dock rises above the limit for a launch in its `DOCK_INFO`. The unit reports a weather blocker, and dispatch sends the next unit. The remote pilot's station shows the readings of both docks next to their limits. An aircraft that is out still comes back to its dock.
4. **Heartbeats on a shared link.** The heartbeats of the dispatch software and the dock reach the aircraft while the remote pilot station's link is cut. The aircraft takes its lost-link action after `link_loss_timeout`, because it takes neither for its ground station (1.1). The test runs also with a task manager that the aircraft lists in `CONTROL_STATUS.gcs_secondary` (1.2).
5. **TAK replies.** For each row of the table in 5.3, a bridge sends the CoT reply, linked to its tasking with `p-t`.
6. **Altitude references.** A bridge sends the aircraft's ellipsoid height to TAK, and the CoT unknown height when the aircraft provides none. It never sends a height measured from mean sea level.
7. **A unit without a dock.** A drone carried by a crew is tasked for a call. The board shows Acknowledged from the pilot's acceptance until the launch. The unit is available again once the aircraft has landed at the crew, is disarmed and reports ready.
8. **The board in special cases.** An aircraft on scene is sent to a more urgent call. The board shows On scene for the first call until the new task is active. A unit whose battery is cooled or swapped after a flight shows a hold, never Equipment issues. An aircraft that lands in a park stays At location until it is back and ready. A request that gets `MAV_TASK_STATE_NO_RECORD` shows Assigned (outcome unknown).
9. **A pilot's limit.** A pilot who may have one aircraft in the air covers the two units of a fleet manager. While one of them flies, the manager reports `vehicle_ready` 0 with `TASK_READINESS_FLAGS_OPERATOR` among its blockers, and dispatch sends a unit of another pilot. With a limit of two, it reports 1.
    - Where launches are automatic (3.2) and no pilot is on duty, every unit reports `TASK_READINESS_FLAGS_OPERATOR`, and nothing launches.

</details>

# Alternatives

## A DFR message family

DFR could get its own family of messages and commands. MAVLink services are named for what they do (camera, gimbal, winch), so that every application can use them. A DFR family would duplicate them under another name. What is specific to DFR (CAD references, unit status, NG911 responses) stays in this profile and in the bridges to dispatch systems.

## The dock and tasking protocols inside this profile

The two protocols could be parts of this RFC. They have other readers: a dock maker or a ground station developer does not need to know how a dispatch center works. As RFCs of their own, each can be reviewed, prototyped and promoted at its own pace.

## Keeping DFR above MAVLink

Dispatch systems, TAK and cloud services could integrate with docks only through vendor cloud interfaces or a higher-level protocol such as the UNIVIP draft. But the guarantees of a safe response must hold at the component that launches the aircraft (see the Motivation). With open autopilots, that component speaks MAVLink.

## Dispatch flies the aircraft directly

Dispatch could upload a mission or send `MAV_CMD_DO_REPOSITION` and `MAV_CMD_DO_ORBIT` to the aircraft. That puts flight control in software that does not know the aircraft's limits, energy or dock, and is not the remote pilot in command. RFC 0023 gives the full comparison in its Alternatives.

# Unresolved Questions

The questions about docks and tasks are in [RFC 0022](https://github.com/mavlink/rfcs/pull/33) and [RFC 0023](https://github.com/mavlink/rfcs/pull/34). These concern the profile:

- [ ] **Remote ID for remote operations.** A docked aircraft flown from a remote station reports an operator location type (`OPEN_DRONE_ID_SYSTEM.operator_location_type`). Should that type be the aircraft's takeoff location or the remote pilot's station? Rules differ between jurisdictions and are changing.
- [ ] **Control handover.** `CONTROL_STATUS` is work in progress, and the profile depends on it for the remote pilot in command (1.2). RFC 0023 asks how an aircraft can list a task manager there. What else does DFR need from it before it can leave development.xml?
- [ ] **Levels of the profile.** A program can start with docks and add tasking later. Should the profile define named levels, so that a product can say which part it supports?
- [ ] **Further implementers.** The author will implement the parts named in 6.2. Which dock vendors, task manager and dispatch integrators, and other flight stacks and ground stations will implement the profile?

# References

MAVLink:

- [RFC 0022](https://github.com/mavlink/rfcs/pull/33) (dock protocol) and [RFC 0023](https://github.com/mavlink/rfcs/pull/34) (tasking protocol).
- [RFC 0001: RFC format](https://github.com/mavlink/rfcs/blob/master/text/0001-rfc-format.md), [RFC 0014: Events interface](https://github.com/mavlink/rfcs/blob/master/text/0014-events_interface.md) and [RFC 0016: Standard modes](https://github.com/mavlink/rfcs/blob/master/text/0016-standard-modes.md).
- [MAVLink developer guide: microservices](https://mavlink.io/en/services/): command, mission, events, component metadata, camera, gimbal, Open Drone ID, high latency, standard modes and message signing.
- Pull requests: [mavlink/mavlink#2158](https://github.com/mavlink/mavlink/pull/2158) and [#2313](https://github.com/mavlink/mavlink/pull/2313) (GCS control handover).
- PX4: [#10246](https://github.com/PX4/PX4-Autopilot/issues/10246) and [#28257](https://github.com/PX4/PX4-Autopilot/issues/28257) (altitude frames), [#28891](https://github.com/PX4/PX4-Autopilot/pull/28891) (messages passed on), [#30010](https://github.com/PX4/PX4-Autopilot/pull/30010) (mission start), [parameters](https://docs.px4.io/main/en/advanced_config/parameter_reference.html) and [message signing](https://docs.px4.io/main/en/mavlink/message_signing).
- ArduPilot: [#32434](https://github.com/ArduPilot/ardupilot/pull/32434) (orbit), [#33332](https://github.com/ArduPilot/ardupilot/pull/33332) (control handover), [#34754](https://github.com/ArduPilot/ardupilot/pull/34754) (standard modes), [parameters](https://ardupilot.org/copter/docs/parameters.html) and [ground station failsafe](https://ardupilot.org/copter/docs/gcs-failsafe.html).

Public safety and interoperability:

- [NENA-STA-024.1.1-2025](https://cdn.ymaws.com/www.nena.org/resource/resmgr/standards/NENA-STA-024.1.1-2025_EIDO_C.pdf) (conveyance between NG9-1-1 systems, with request and response codes).
- [NENA-STA-021.1b-2021](https://cdn.ymaws.com/www.nena.org/resource/resmgr/standards/NENA-STA-021.1b-2021_2024121.pdf) (Emergency Incident Data Object, EIDO, including unit status and resource types).
- [APCO ANS 1.116.2-2020](https://www.apcointl.org/~documents/standard/11162-2020-common-status-codes-for-data-exchange/?layout=file) (public safety communications common status codes for data exchange).
- OASIS [Emergency Data Exchange Language Resource Messaging (EDXL-RM) 1.0](https://docs.oasis-open.org/emergency/edxl-rm/v1.0/os/EDXL-RM-v1.0-OS.html).
- Cursor on Target event types and link relations (MITRE CoTtypes.xml, as distributed with TAK) and the CoT event schema ([ATAK-CIV takcot/xsd](https://github.com/TAK-Product-Center/atak-civ/tree/main/takcot/xsd)).
- MISB ST 0601 (UAS Datalink Local Set).
- [UNIVIP](https://univip.org/), draft 0.3.
- Vendor interface: [DJI FlightHub event API](https://fh.dji.com/user-manual/en/custom-development/flighthub-sync-release/event-api.html).

Operations, regulation and policy:

- [NIJ/CJTTEC, NCJ 311130](https://cjttec.org/files/696505cbb7939) (Drone as First Responder: Practical Insights into Law Enforcement Implementation, technology brief).
- FAA: [public aircraft and public safety operations COA FAQ](https://www.faa.gov/uas/public_safety_gov/public_safety_toolkit/Public_Aircraft-Public_Safety_Operation_CoW-COA_FAQ.pdf), [200 ft BVLOS waiver checklist](https://www.faa.gov/uas/public_safety_gov/public_safety_toolkit/PAO-PSO_91_BVLOS_200_foot_Waiver_Checklist.pdf) and a [waiver for up to four aircraft](https://www.faa.gov/sites/faa.gov/files/91-113-2026-00182%20New%20York%20City%20Police%20Department%20-%20CoW.pdf) of March 2026.
- 14 CFR 107.29 (night and anti-collision lighting).
- [90 FR 38212](https://www.govinfo.gov/content/pkg/FR-2025-08-07/html/2025-14992.htm) (proposed beyond visual line of sight rule).
- JARUS Specific Operations Risk Assessment (SORA), for example in the [UK](https://www.caa.co.uk/drones/specific-category/uk-sora-based-operational-authorisations/getting-started-with-uk-sora/) and in [Canada](https://tc.canada.ca/en/aviation/reference-centre/advisory-circulars/advisory-circular-ac-no-903-001).
- [Regulation (EU) 2018/1139](https://eur-lex.europa.eu/eli/reg/2018/1139/oj/eng), Article 2 (scope: police and fire flights, and the opt-in).
- FBI CJIS Security Policy v6.1 (controls SC-8 and SC-13, encryption of criminal justice information in transit).
- [WIRED, July 2026](https://www.wired.com/story/sfpd-drone-video-leak-surveillance/) (police drone video feeds exposed through a shared link).
- [Illinois Attorney General guidance on 725 ILCS 167](https://www.illinoisattorneygeneral.gov/Page-Attachments/DroneGuidanceforLEA.pdf) (drone use by law enforcement).
