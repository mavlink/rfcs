  * Start date: 2026-12-01
  * State: Draft for discussion
    * Not prototyped, and therefore expected to change.
    * Each part (profile, dock protocol, remote tasking protocol, ground weather) can be accepted, prototyped and promoted separately.
  * Contributors: Nuno Marques <nmarques@riis.com>
  * Related issues:
    * Development XML PR: to follow agreement at the MAVLink developer call.
    * Builds on: GCS control handover, `CONTROL_STATUS` and `MAV_CMD_REQUEST_OPERATOR_CONTROL` ([mavlink/mavlink#2158](https://github.com/mavlink/mavlink/pull/2158), [#2313](https://github.com/mavlink/mavlink/pull/2313)).
    * Uses where available: per-command correlation, `command_opaque_id` (open pull request [mavlink/mavlink#2458](https://github.com/mavlink/mavlink/pull/2458)); the design does not depend on it.
    * Earlier dock discussion: [mavlink/mavlink#1146](https://github.com/mavlink/mavlink/pull/1146) (pull request on charging station identity, 2019 to 2021).

# Summary

This RFC proposes MAVLink support for Drone as First Responder (DFR) operations. These are public-safety programs that launch an aircraft, usually from a dock, when an emergency call comes in. They fly it to the incident ahead of ground units, stream its video to dispatchers and responders, and return it to its dock.

The proposal has four parts:

1. A **DFR profile** that states how a DFR system uses existing MAVLink services. It covers identity and control handover, standard modes and response flight commands, camera and video, Open Drone ID and traffic, events, logging and message signing. The profile adds no definitions.
2. A **dock protocol** for drone-in-a-box docks: `DOCK_INFO`, `DOCK_STATUS` and `MAV_CMD_DO_DOCK`, with the existing `MAV_TYPE_CHARGING_STATION` as the dock's type.
3. A **remote tasking protocol**. A requester (for example dispatch software) asks a task manager to perform a task such as "go to this location and observe it". The task manager runs on the aircraft, a companion computer, a dock controller, a site computer or a provider's gateway.
   - Tasks have a durable identity chosen by the requester, and requests are idempotent: resending one creates no second task.
   - A lifecycle keeps acceptance apart from physical progress, and the receiver enforces a start deadline.
   - Tasks support cancellation, confirmation by the remote pilot in command, and reconciliation after link loss. The protocol also gives a launch readiness summary for the unit or fleet.
   - A task is flown by one aircraft or by several at the same time, and, if asked, without a gap in coverage. Tasks that belong together can form a group.
   - A task manager serves one aircraft or a fleet, at one dock or several. Tasks do not depend on the kind of aircraft, and a fleet can mix multirotors, VTOL (vertical takeoff and landing) aircraft and fixed-wing aircraft.
   - Definitions: `TASK_REQUEST`, `TASK_STATUS`, `TASK_MANAGER_INFO`, `TASK_MANAGER_STATUS`, `TASK_ESTIMATE`, `MAV_CMD_TASK_CANCEL`, `MAV_CMD_TASK_RESPOND`.
4. A **ground weather message**, `GROUND_WEATHER`, for the weather sensors of docks and launch sites.

The new definitions are named by function. Drone-in-a-box inspection and security patrols, utility response and search and rescue have the same needs as DFR, and can use them unchanged.

The proposal is a pure addition: it has no effect on systems that do not implement it. Apart from new messages, enums and `MAV_CMD` entries, the only changes to existing definitions are a clarified description of `MAV_TYPE_CHARGING_STATION` and one new `MAV_PROTOCOL_CAPABILITY` bit.

# Motivation

## Background: how a DFR response works

A DFR program places aircraft in docks across its service area (on rooftops, at stations, sometimes on vehicles). It staffs a remote operations position, often inside a real-time information center. A response runs in these steps (Figure 1):

- When an emergency call arrives, the computer-aided dispatch (CAD) system creates an incident.
- A dispatcher, the remote pilot or a standing policy decides to send an aircraft.
- The remote pilot in command (RPIC) accepts the request, and the dock opens.
- The aircraft takes off and flies beyond visual line of sight (BVLOS) to the incident, and the pilot points the camera at the scene.
- Live video goes to dispatch, to the operations center and to responders' phones.
- When ground units arrive, the aircraft keeps watching over them.
- The aircraft then returns to its dock, lands, is secured and recharges for the next call.

<p align="center">
  <img src="0021-drone-as-first-responder/response.svg" alt="A city seen from the side, with eight numbered steps listed below the picture. On the left, a building cut open shows two rooms. Upstairs, the operations center: a video wall with a map of the incident and the flight track, the live camera view and a unit board, and the remote pilot with a headset, seated at a laptop. Downstairs, dispatch: a dispatcher with a headset at a console with the CAD map, showing the incident, and the live video. In the middle, a dock labeled Dock, with its lid open and its weather mast, on a rooftop among city blocks. A dashed orange flight track climbs from the dock and arcs over the city to the aircraft, which hovers over an incident, marked by a pin and a ring on a street on the right, with its camera pointed at it. Below the aircraft, a responder vehicle drives toward the scene and a responder van is parked there; the caller stands near the incident with a phone at the ear, and a responder in a cap and a vest holds up a phone showing the live video. Trees and street lights line the street. Dotted gray lines, labeled live video, outside MAVLink, carry the video from the aircraft, which sends radio waves, up to a network cloud labeled network, and from there over the city to the roof of the operations and dispatch building, and down to the responder's phone. A second dashed orange track, with shorter dashes, leads from the aircraft back over the weather mast and down into the open dock. Numbered badges mark the steps in the picture: 1, Call, above the dispatcher; 2, Decision, on the floor between dispatch and the operations center; 3, Acceptance, beside the remote pilot's laptop; 4, Launch, beside the dock; 5, Flight, above the outbound track; 6, On scene, beside the camera's view; 7, Watch, above the arriving responder vehicle; 8, Recovery, above the return track. The list gives each step with an icon (a headset, a monitor with a map, a laptop, an open dock, the aircraft, a live video screen, a responder vehicle and a charging battery): 1, Call: a call arrives; the CAD system creates an incident. 2, Decision: dispatch, the remote pilot or a standing policy decides to send an aircraft. 3, Acceptance: the remote pilot in command accepts the request. 4, Launch: the dock opens and the aircraft takes off. 5, Flight: it flies beyond visual line of sight to the incident. 6, On scene: live video of the scene goes to dispatch, the operations center and responders. 7, Watch: when ground units arrive, it keeps watching over them. 8, Recovery: it returns to its dock, lands, is secured and recharges for the next call.">
</p>

<p align="center"><em>Figure 1. A DFR response, from the emergency call until the aircraft is back in its dock and charging.</em></p>

The purpose of a DFR program is to reach the scene quickly. Brookhaven, Georgia, reported more than 1,700 DFR calls in 2024. It also reported the aircraft first on scene in 72 % of them and an average response time of 70 seconds ([NIJ/CJTTEC, NCJ 311130](https://cjttec.org/files/696505cbb7939)).

In the United States most programs fly under Part 107 or under an FAA certificate of waiver for public safety operations ([NIJ/CJTTEC, NCJ 311130](https://cjttec.org/files/696505cbb7939)).

The FAA's expedited waiver for public safety organizations comes in two versions ([FAA PAO/PSO COA FAQ](https://www.faa.gov/uas/public_safety_gov/public_safety_toolkit/Public_Aircraft-Public_Safety_Operation_CoW-COA_FAQ.pdf)). One relies on obstruction shielding. It keeps the aircraft at or below 200 ft above the ground. Alternatively, it keeps the aircraft no more than 100 ft above an obstruction within 100 ft of it and never above 400 ft. The other version allows up to 400 ft with an electronic detect-and-avoid system.

The expedited waiver's conditions include ([FAA 200 ft waiver checklist](https://www.faa.gov/uas/public_safety_gov/public_safety_toolkit/PAO-PSO_91_BVLOS_200_foot_Waiver_Checklist.pdf)):

- weather minima observed from the control station;
- access to ADS-B traffic (the position reports that crewed aircraft broadcast);
- a lost-link return programmed before takeoff;
- Standard Remote ID (a broadcast of the aircraft's identity and position).

The expedited waiver also assumes one remote pilot per aircraft ([FAA PAO/PSO COA FAQ](https://www.faa.gov/uas/public_safety_gov/public_safety_toolkit/Public_Aircraft-Public_Safety_Operation_CoW-COA_FAQ.pdf), question 28). A general rule for routine beyond-visual-line-of-sight operations (14 CFR part 108) was proposed in 2025 ([90 FR 38212](https://www.govinfo.gov/content/pkg/FR-2025-08-07/html/2025-14992.htm)) and is not in force ([OIRA status](https://www.reginfo.gov/public/do/eoDetails?rrid=1457213)).

Many DFR systems are sold as integrated products: aircraft, dock, remote operations software and a cloud API from one vendor or partnership. Agencies integrate their CAD, real-time crime center and evidence systems with each vendor's API separately. The public vendor APIs model docks, readiness, launch requests and their outcomes in different ways.

MAVLink is the common protocol of open-autopilot aircraft, the docks and companion computers built around them, and the ground software that flies them. It has no concepts for the dispatch side of a response. A DFR system built on PX4 or ArduPilot therefore has to invent its own dock interface. It also has to invent its own way to receive a response request and report what happened to it. As a result, integrations do not carry over from one such system to the next.

## What is missing in MAVLink

DFR exposes each of the gaps below, but none of them is specific to DFR (Figure 2). They come from a review of every service in the developer guide and every dialect in mavlink/mavlink. The review also covered the open pull requests and the issue and forum history (see References).

<p align="center">
  <img src="0021-drone-as-first-responder/gaps.svg" alt="Five gaps, numbered as in the list below the figure. On the left, the dispatch side, drawn as gray cards outside MAVLink: Dispatch (CAD), calls, incidents and units, drawn as a monitor and a headset, linked by a dashed gray line labeled outside MAVLink to Dispatch software, which sends units and follows the response, drawn as a monitor; and Records, flights and video kept per incident, drawn as pages and a video frame. In the middle, the indigo card Remote pilot station, in command of the aircraft, drawn as a laptop showing the QGroundControl logo; its solid indigo link to the aircraft is labeled MAVLink today, with a green check. On the right, a panel titled DFR unit, a city street: the aircraft, labeled Aircraft, with the PX4 and ArduPilot logos beside it, just launched along a dotted orange flight track from the open dock below it on a rooftop, and a ground weather station beside the dock with a cup anemometer, a wind vane, a sensor shield and a rain gauge. Dashed amber arrows, dashed amber outlines and numbered amber badges mark what has no MAVLink definition, each with a label and an amber icon of what is missing: 1, Docks, an outline around the dock, with a dock icon; 2, Durable tasks, an arrow from the dispatch software to the unit, with an identity tag; 3, Dispatch readiness, a thinner arrow from the unit back to the dispatch software, with a gauge; 4, Correlation and records, an arrow from the unit to the records system, with a folder; 5, Ground weather, an outline around the weather station, with a cloud, rain and lightning. The legend shows a solid indigo line, MAVLink today; a dashed amber outline and line, missing: each system invents its own; a dashed gray line, outside MAVLink; and a dotted orange line, flight track.">
</p>

<p align="center"><em>Figure 2. What is missing in MAVLink, numbered as in the list below. Amber marks what has no MAVLink definition, so each system invents its own. Logos name example implementations.</em></p>

1. **Docks.** `MAV_TYPE_CHARGING_STATION` (31) was added in 2018 ([mavlink/mavlink#862](https://github.com/mavlink/mavlink/pull/862)) with no messages or commands; no flight stack (autopilot software) or upstream ground station uses it. A 2019 pull request proposed giving one vendor's charging station its own `MAV_AUTOPILOT` value ([mavlink/mavlink#1146](https://github.com/mavlink/mavlink/pull/1146)). It was closed in 2021 with the developer-call decision to use `MAV_TYPE_CHARGING_STATION` with `MAV_AUTOPILOT_GENERIC` and to patch QGroundControl, and no station interface was defined. No dialect defines a dock message, command or enum. Dock integrators use custom modes, Lua scripts or private messages.

2. **Durable tasks.** The command protocol confirms that a command was accepted. It has no operation identity, and the acknowledgement goes only to the sender. Only one instance of a given long-running command can run, and after a link loss the sender cannot ask what became of its command. `COMMAND_CANCEL` has been work in progress since 2020 and no stack implements it.

   For a launch request this is a safety problem, because the obligation that the acknowledgement creates continues long after the acknowledgement has been sent. If a request times out, the requester cannot tell whether an aircraft is in the air. Sending the same request to another unit can then put two uncoordinated aircraft over the same scene.

   For example, one public dock API lets the caller set how long a request waits for the vehicle to pick it up ([schedule now](https://apidocs.skydio.com/reference/missions_post_v0_mission_schedule_now)). The wait can be set from 60 to 300 seconds. The API does not say whether a request that has timed out can still start later. Only the component that acts on a request can guarantee that it does not.

3. **Dispatch readiness.** Arming readiness is reported in two incompatible ways, and [QGroundControl#15353](https://github.com/mavlink/qgroundcontrol/pull/15353) needs code for each. PX4 reports health and arming checks per mode through the events interface, and ArduPilot uses one `SYS_STATUS` pre-arm bit with `STATUSTEXT`. Neither covers what a dispatcher asks before sending a unit. Is the dock working, is the weather within limits, is airspace authorized, and is a remote pilot available? How long until takeoff, and how long can the aircraft stay on scene?

4. **Correlation and records.** No field carries an external job or incident reference. `FLIGHT_INFORMATION.flight_uuid` is a local counter, and plan identifiers are generated by the vehicle and change on every edit. No capture or log can be tied to the incident it served.

   Records rules ask for related information: per-flight records of when, where and why each flight was made and whether video was recorded. They also ask for retention or destruction of recordings according to the flight's purpose. One example is Illinois law on police drone use, 725 ILCS 167, as amended in 2023 by the Drones as First Responders Act. See the [Illinois Attorney General's guidance](https://www.illinoisattorneygeneral.gov/Page-Attachments/DroneGuidanceforLEA.pdf).

5. **Ground weather.** `WIND_COV` carries the vehicle's own wind estimate and `HYGROMETER_SENSOR` temperature and humidity. No message carries a ground station's observations of gusts, precipitation, visibility or lightning, which docks measure and launch decisions depend on.

## Why part of DFR belongs in MAVLink

A DFR response crosses several systems: CAD, the operations center, the provider's remote operations software, the dock and the aircraft. Most of the coordination belongs above MAVLink, in those systems. Two properties can only be guaranteed at the point where a request turns into a launch, which is the MAVLink side (Figure 3):

- **One commitment per aircraft.** Several requesters can reach the same unit. Examples are two agencies under mutual aid; a dispatch system and the pilot's own station; and a retry after a restart. Bookkeeping in any one requester cannot stop a second requester from launching the same aircraft. Nor can it stop the same requester from launching twice after losing a reply. The task manager can prevent both, because it sees every request for its aircraft.
- **A start deadline.** A request can be delayed in a queue, a broker or a dock. It must not launch minutes later for a call that has since been handled. Only the receiver knows when it is about to take off.

<p align="center">
  <img src="0021-drone-as-first-responder/guarantees.svg" alt="Two panels. On the left, titled One commitment per aircraft, with the subtitle The task manager sees every request for its aircraft: three requests, drawn as indigo arrows from dispatch screens down to the task manager, each with the manager's verdict beside the arrow where it arrives. Agency A sends a request, which the task manager accepts (a green check, labeled accepted); the manager's reply, a thin dashed line rising from the task manager, is cut by a red zigzag and never reaches agency A (labeled reply lost). Agency A then resends the same request, drawn as a dashed box and a dashed arrow, which the manager recognizes as the same task (an equals sign, labeled resent after a lost reply: same task). Agency B, under mutual aid, sends a request for the same aircraft, which the manager receives and declines because the unit is committed (a red cross, labeled mutual aid: declined: unit busy). The task manager, drawn as a processor, holds at most one accepted or active task per aircraft, so one arrow labeled one launch leads to the aircraft, which rises once from its open dock. On the right, titled A start deadline, with the subtitle Only the receiver knows when it is about to take off: a request leaves dispatch and waits on its way, in a dashed box with a clock, in a network, a queue or broker, or a busy dock controller, drawn as a cell tower, a server rack and a closed dock, before it reaches the task manager. Below, a time axis runs from sent to time. A red stopwatch and a red line mark the start deadline, which divides a green zone, may start, from a red zone, must not start. The request, an indigo dot at sent, then envelopes carrying a small red stopwatch, its deadline, on a gray bar labeled waiting on the way, waits; a clock marks that the dispatcher's local timeout cannot recall it. The bar ends at a red dot in the red zone, labeled arrives late: declined, above a closed dock with the aircraft inside, labeled no launch.">
</p>

<p align="center"><em>Figure 3. Two guarantees that only the receiver of a request can give: one commitment per aircraft, and a start deadline that it enforces.</em></p>

Docks, readiness and task status are also the same in every industry that runs drones from docks. A MAVLink definition therefore lets ground software, dispatch software and gateways integrate open systems once.

## User stories

1. A dispatcher sends the nearest available unit to a 911 call from the CAD screen. The dispatch software sends a task to the unit's task manager. The remote pilot sees the request and accepts it. The CAD unit board shows the unit as dispatched, en route and on scene from the manager's own reports.
2. The remote pilot declines a request because of weather. The dispatcher sees the decline and the reason within seconds and sends another unit.
3. The cellular link between dispatch and a dock drops right after a request is sent. When it returns, the dispatch software asks the manager about that request. It learns that the aircraft did take off, and does not send a second unit.
4. A response runs long. The dispatcher sends a second aircraft, waits until it reports on scene, then releases the first, which returns to its dock. When the two aircraft come from different managers, each task has its own altitude layer.
5. A dock's weather station reports gusts above the unit's limit. The unit reports itself not ready with a weather blocker, and the dispatcher's map shows why the closest unit was skipped.
6. After a call, the agency's records system lists every flight, its incident reference and its times, from the manager's task records and the aircraft's logs.
7. A structure fire needs two views at once for as long as it burns. The dispatcher asks one fleet manager for two aircraft with continuous coverage. The manager launches them from the nearest docks, places them on two sides of the fire, and sends a relief before each one must recharge. The CAD board shows each aircraft as its own unit.

## Non-goals

- MAVLink alone does not make a system a qualified DFR system. Airspace authorization, crew qualification, detect and avoid, evidence custody, privacy policy and legal purpose stay with the operator and the systems around MAVLink.
- This RFC does not define CAD or NG911 (Next Generation 911) exchange, multi-agency coordination, video transport, evidence storage or user identity. It gives those systems stable references to use: the task key, the external reference and UTC times.
- Tasks do not control the flight. A task states intent, and the task manager flies it with the flight stack's own modes and commands. The remote pilot in command keeps final authority.
- The protocol defines no coordination between aircraft: a task manager coordinates the aircraft it serves through their normal modes and commands.
- The protocol is not a way around a vendor's control of its own aircraft. A closed system takes part only if its vendor chooses to implement a role, for example in its cloud gateway.

# Detailed Design

## Overview

### Roles

A DFR deployment on MAVLink has these roles. One system or component can hold more than one role.

| Role | What it does | Typical host | MAVLink identity |
|---|---|---|---|
| Aircraft | Flies; reports telemetry, health, camera and Remote ID | Flight controller | Its own system, `MAV_COMP_ID_AUTOPILOT1`, vehicle `MAV_TYPE` |
| Dock | Stores, charges, launches and recovers aircraft; reports its state and weather | Dock controller | Its own system, `MAV_TYPE_CHARGING_STATION` |
| Task manager | Accepts tasks for one or more aircraft, decides how to fly them within its limits, drives the docks and the aircraft, reports task status and unit readiness | Companion computer, flight controller, dock controller, site computer, or a provider's gateway | Any component that sets `MAV_PROTOCOL_CAPABILITY_TASK_MANAGER` |
| Remote pilot station | The ground station of the remote pilot in command; holds control of the aircraft; confirms or declines tasks; can take direct control at any time | GCS | `MAV_TYPE_GCS`, `CONTROL_STATUS.gcs_main` |
| Requester | Asks for tasks, follows their status, cancels them | Dispatch or operations software, a CAD bridge, or a GCS | Any system the task manager authorizes |
| Observer | Displays or records status without changing anything: a CAD unit board, a map, a TAK (Team Awareness Kit) bridge, a records system | Anything | Read only |

```mermaid
flowchart LR
  subgraph agency["Agency"]
    REQ["Requester<br/>dispatch software or CAD bridge"]
    OBS["Observers<br/>CAD board, map, TAK bridge, records"]
  end
  subgraph ops["Remote operations"]
    GCS["Remote pilot station<br/>CONTROL_STATUS gcs_main"]
  end
  subgraph unit["DFR unit"]
    TM["Task manager<br/>companion, flight controller, dock or gateway"]
    AC["Aircraft<br/>flight controller"]
    DK["Dock<br/>MAV_TYPE_CHARGING_STATION"]
  end
  REQ -- "TASK_REQUEST, MAV_CMD_TASK_CANCEL" --> TM
  TM -- "TASK_STATUS, TASK_MANAGER_STATUS, TASK_ESTIMATE" --> REQ
  TM -- "TASK_STATUS (pending confirmation)" --> GCS
  GCS -- "MAV_CMD_TASK_RESPOND" --> TM
  TM -- "standard modes and commands" --> AC
  TM -- "MAV_CMD_DO_DOCK" --> DK
  DK -- "DOCK_STATUS, GROUND_WEATHER" --> TM
  GCS -- "direct control at any time" --> AC
  TM -. "broadcast status" .-> OBS
```

The task manager can run in several places, and the protocol is the same in each:

- **On the vehicle side** (flight controller or companion computer): the manager flies the task with local modes and commands. It keeps going if the link to the requester drops.
- **On the dock controller**: the manager drives the dock directly and commands the aircraft over the local link. A dock that holds several aircraft has one manager for all of them, and each of its aircraft can be dispatched on its own.
- **In a site computer or a provider's gateway**: a fleet service accepts tasks for many aircraft, at one site or at docks across an area. It assigns aircraft to each task. This is how a provider with its own cloud can provide a standard interface without exposing its aircraft directly.

A manager that serves more than one aircraft is a fleet manager (`TASK_MANAGER_CAP_FLAGS_FLEET`) wherever it runs. This is as true on a dock controller as in a gateway. A fleet manager allocates its aircraft to tasks, one or several per task, and keeps them separated (3.13).

Placement decides which links a task depends on. With the manager on the aircraft or at the dock, acceptance, the deadline check, cancellation and recovery are local. The requester then needs only occasional contact, and deployments that expect poor or intermittent links should place the manager there. With the manager in a gateway or cloud service, the backhaul sits between the manager and the aircraft. When the backhaul fails, the aircraft continues on its last instruction under its own failsafes (3.10).

Figure 4 shows each role, where it runs and its MAVLink identity, and the three places where the task manager can run, with the same protocol in each.

<p align="center">
  <img src="0021-drone-as-first-responder/roles.svg" alt="Top, six cards, one per role, each with a drawing, what the role does, where it runs and its MAVLink identity. Aircraft: flies and reports telemetry, health, camera and Remote ID; its own system, on a flight controller; MAV_COMP_ID_AUTOPILOT1 and its vehicle MAV_TYPE. Dock: stores, charges, launches and recovers aircraft and reports its state and weather; its own system, on a dock controller; MAV_TYPE_CHARGING_STATION. Task manager: accepts tasks and decides how to fly them, and reports task status and readiness; it runs in place A, B or C below; MAV_PROTOCOL_CAPABILITY_TASK_MANAGER. Remote pilot station: holds control, confirms or declines tasks and can take direct control at any time; on a ground control station; MAV_TYPE_GCS and CONTROL_STATUS.gcs_main. Requester: asks for tasks, follows their status and cancels them; dispatch software, a CAD bridge or a GCS; any system the task manager authorizes. Observer: shows or records status and changes nothing, for example a unit board, a map, a TAK bridge or records; on anything; read only. Below, a band for the requester, dispatch software or a CAD bridge, says that it uses the same messages wherever the task manager runs: TASK_REQUEST, TASK_STATUS, TASK_MANAGER_STATUS, TASK_ESTIMATE and MAV_CMD_TASK_CANCEL. A line runs from the band into each of three scenes, which show the three places. A, on the vehicle side, in the flight controller or a companion computer: the requester's link reaches a cell tower and then, dashed, the aircraft, which carries the task manager; a local link joins the aircraft to its closed dock on a rooftop. The manager flies the task with local modes and commands, and keeps going if the requester's link drops. B, on the dock controller: the requester's link reaches the dock over the cell tower, and the dock, which carries the task manager, commands the aircraft above it over a local link. C, in a provider's gateway: the requester's link reaches a gateway server in the provider's cloud, which carries the task manager and reaches its fleet over the cell tower: one aircraft out on a task and two aircraft in their docks. It accepts tasks for many aircraft and assigns aircraft to each task (TASK_MANAGER_CAP_FLAGS_FLEET). A green note under A and B says that acceptance, the deadline check, cancellation and recovery are local there, and that the requester needs only occasional contact, which suits poor or intermittent links. An amber note under C says that the backhaul sits between the manager and the aircraft, and that when it fails the aircraft continues on its last instruction under its own failsafes. A legend explains the solid MAVLink link, the dashed backhaul to the unit, which can drop, and the ring that marks where the task manager runs.">
</p>

<p align="center"><em>Figure 4. The roles of a DFR system, where each runs, and its MAVLink identity; one system or component can hold more than one role. The task manager can run in three places, and the requester uses the same protocol with each.</em></p>

A first implementation needs no flight stack changes, provided a component on the aircraft checks the dock before landing (2.5). A manager on a companion computer or a dock controller uses the existing modes and commands of PX4 or ArduPilot.

### Arrangements of managers

The protocol has two roles for tasking, the requester and the task manager, and a manager may also act as a requester toward other managers. Every arrangement of managers is built from these two roles:

| Arrangement | Who allocates aircraft | Who keeps aircraft apart | Typical deployment |
|---|---|---|---|
| Central | One manager, for every aircraft and dock | That manager (3.13) | A site computer or a provider's gateway |
| Hierarchical | A coordinating manager over site or vendor managers, acting as their requester | Each manager its own aircraft; the coordinator gives each downstream task its own altitude layer | A regional coordinator over several sites |
| Federated | Each manager its own aircraft; a common requester chooses between managers | Each manager its own aircraft; the requester gives each task its own altitude layer | Dispatch that uses two providers |
| Per-aircraft | A manager on each aircraft (on the vehicle side) | Altitude layers from the requester over the scene; elsewhere, the operators' procedures, the remote pilots and airspace services (1.7) | Aircraft without a fleet service |
| Mesh | Managers ask one another for help, each acting as a requester to the others | As in the federated arrangement | Mutual aid between agencies or providers |

Every arrangement keeps the protocol's guarantees, because its rules hold at every hop:

- the requester's idempotent task key;
- the start deadline, passed down unchanged or earlier;
- one commitment per aircraft;
- no automatic retry elsewhere while an outcome is unknown;
- reconciliation after a link loss;
- required features declined end to end.

Each arrangement has its cost. A central manager is a single point of failure. The lost-link behavior it sets up before each takeoff keeps its aircraft apart without it (3.13). A redundant pair of managers can stand in for it (below).

In a mesh every manager must apply the rule against automatic retries, or a task can circulate. A manager declines a request as a loop (`TASK_REASON_INVALID`) in only two cases:

1. The request's requester is the manager itself.
2. The request comes from a manager to which it has itself sent the same task, and that task is still open. The same task means the same non-empty reference and the same target latitude and longitude. Such a request with an empty reference is never declined as a loop.

A manager that receives a task from another manager serves or declines its own requesters' tasks for that scene itself. It does not send them to the manager that asked it. Chained managers pass the reference down unchanged, and the start deadline ends any loop that is not detected.

The protocol defines no messages between aircraft: every arrangement coordinates aircraft through managers and each aircraft's normal modes and commands.

- **Peers.** Several managers serve different aircraft in one area. A requester discovers each one (`HEARTBEAT`, `MAV_PROTOCOL_CAPABILITY_TASK_MANAGER`, `TASK_MANAGER_INFO`, `TASK_MANAGER_STATUS`), compares them with estimates (3.13), and sends each task to exactly one manager. Choosing between managers stays the requester's decision. Task keys are per requester and manager, so the same task ID at two managers names two tasks. Docks of different managers that share airspace take turns for their launches and recoveries (2.4, 2.5); a deployment can instead serve them with one manager.
- **Chained managers.** Toward its own requesters a chained manager is one manager, normally a fleet manager. Toward the managers it sends tasks to, it is a requester and follows every rule for requesters (3.15). It also follows the rules for chained managers below.
- **Handover between managers.** A task never moves between managers by itself. Relief by another manager's aircraft is two tasks coordinated by the requester (3.9), on separate altitude layers while both aircraft are on scene.
- **Redundant managers.** A deployment that runs a standby manager for the same aircraft presents the pair as one manager. How the pair stays consistent is outside MAVLink.
  - The pair has one system and component ID and one set of task records (`TASK_MANAGER_CAP_FLAGS_PERSISTENT_RECORDS`), and only one of its members is active.
  - Until the active one has stopped, the standby sends nothing under the shared IDs, `HEARTBEAT` included, and commands no aircraft or dock.
  - The conflict rule cannot detect two active members of a pair, so the deployment must ensure that only one is active.
  - On takeover the standby signs on its own link ID, or with a timestamp newer than any the active one used.
- **One manager per aircraft.** However managers are arranged, each aircraft is tasked by one manager at a time. A manager that sees another report one of its aircraft, outside a chain, holds that aircraft back and reports the conflict (3.1, 3.14).

#### Rules for chained managers

A chained manager follows these rules:

1. **Passing a task down.** It passes each task's start deadline down unchanged or earlier, never later, and its reference unchanged. Each part of its task is one aircraft, or for continuous coverage one position that keeps the scene in view. It sends each part as one downstream task. It passes `TASK_REQUEST_FLAGS_CONTINUOUS` and `on_scene_duration` down with it, so that the reliefs after the start deadline come from the downstream manager within that task. It sends no new downstream task after the start deadline.
2. **Reports.** It reports each downstream assignment as an assignment of its own task, under its own sequence. The report gives the downstream assignment's aircraft, launch dock, aircraft type, phase, flags and `aircraft_reason`. For aircraft that it reaches only through other managers, it reports 0 in `TASK_MANAGER_STATUS.aircraft_system_id`. The managers downstream do not count its reports of their aircraft as conflicts (3.1).
3. **Retries and link loss.** It never sends a task to another manager while the first outcome is unknown (3.10). After a link loss it reconciles with the managers downstream, as any requester does.
4. **The state of its task.** Its own task follows its downstream tasks. It becomes `TASK_STATE_ACTIVE` when a downstream task becomes active, or may have (the downstream manager accepted it and its outcome is now unknown). The chained manager reports a downstream assignment whose outcome is unknown with `TASK_STATUS_FLAGS_AIRCRAFT_CONTACT_LOST` and its last known phase. A task that is active only as a precaution ends as `TASK_STATE_EXPIRED` or `TASK_STATE_CANCELLED` once the manager downstream confirms that no aircraft started for it. Such a task did not cause a flight (3.4, rule 1).
5. **How its task ends.** Its task reaches a terminal state only when every downstream task is known to be terminal. It then ends as the end table (3.4) gives for its assignments, the downstream assignments included. When no downstream aircraft started, it ends as `TASK_STATE_DECLINED` if it never accepted. If it accepted and no downstream aircraft started, it ends as `TASK_STATE_EXPIRED` or `TASK_STATE_CANCELLED`, as its own deadline or a cancellation decided.
6. **A request without an answer.** A request that was sent and not answered keeps the chained task in its current state. While it has no answer, the chained manager reports that part of its task with `aircraft_system_id` 0 and `TASK_STATUS_FLAGS_AIRCRAFT_CONTACT_LOST`. It uses the task's single report when the task has no assignment yet. Otherwise it uses a new assignment, which the downstream aircraft takes over once it is known.
7. **Cancellation.** It refuses a cancellation with `Only If Not Started` at once, with `TASK_COMMAND_ERROR_ALREADY_STARTED`, when one of its downstream tasks is known to be active. When one is active only as a precaution, it handles the cancellation as when a manager cannot be reached (below). In that case it forwards the cancellation, keeps it in force, sends the task to no other manager and answers `MAV_RESULT_TEMPORARILY_REJECTED`.
8. **Forwarding a cancellation.** Otherwise it forwards the cancellation to every manager it sent the task to, and answers `MAV_RESULT_IN_PROGRESS` until they have answered. Until then it sends the task to no other manager. A manager that has not answered within the chained manager's link-loss timeout counts as one that cannot be reached. That timeout is a configured time, for example 30 s.
9. **Answers from downstream.** When every manager downstream accepts the cancellation, its task ends as `TASK_STATE_CANCELLED` once every downstream task has ended. When one refuses with `TASK_COMMAND_ERROR_ALREADY_STARTED`, it refuses with the same error, and its task goes on with the parts that started. The parts whose managers accepted end as assignments cancelled by the requester (`aircraft_reason` `TASK_REASON_CANCELLED_BY_REQUESTER`), with `TASK_STATUS_FLAGS_BELOW_MINIMUM` when fewer than `aircraft_min` remain.
10. **Unreachable managers.** If a manager downstream cannot be reached, the chained manager ends the command with `MAV_RESULT_TEMPORARILY_REJECTED`, so that its requester escalates (3.10, step 3). It then keeps the forwarded cancellation in force and sends the task to no other manager. When that manager answers later, the chained manager's task ends or goes on by the same rules, and its `TASK_STATUS` reports which.
11. **Groups.** It coordinates the tasks of a group that it sends to several managers. A downstream manager may start a task as soon as it accepts it. So a chained manager accepts a group all or none only if it sends every task of the group to one manager. Otherwise it declines the group with `TASK_REASON_UNSUPPORTED`. The manager that gets the whole group applies `TASK_REQUEST_FLAGS_ALL_OR_NONE` itself.
12. **Required features.** Its `required_features` are the union of what it needs from the managers downstream. So a feature that one of them does not apply is declined end to end.

### Design principles

These rules apply to every part of the proposal.

1. **Tasks state intent.** A task says what is needed ("observe this location, from at least 50 m away, until released"). The task manager plans and flies it with the flight stack's own modes, commands, geofence and failsafes. It never disables a flight stack safety function. The remote pilot in command keeps final authority (14 CFR 107.19(b) for Part 107 operations, 14 CFR 91.3(a) for public aircraft). The pilot can take direct control at any time; the manager then stops steering and reports it.
2. **Decisions and observations are kept apart.** Each message keeps apart what was decided, what was observed and what is unknown. Separate fields hold a task's lifecycle state (accepted, active, completed) and the physical phase of each of its aircraft (launching, en route, on scene, landed, secured). Independent facts (armed, airborne, target in view) are separate fields too. A dock's cover, aircraft presence and charging are separate fields. A closed cover does not prove a landing, and a landing does not prove the aircraft is disarmed or secured.
3. **Requests are idempotent.** The requester chooses the task ID. So a requester can resend a request until it receives an answer, without creating a second task. The same task ID with different content is detected as a conflict and changes nothing.
4. **The receiver enforces the deadline.** A request carries a start deadline, and the task manager enforces it. The deadline is the latest time at which the request's aircraft may take off, or be started on it if already in the air. The only later launch is a relief that keeps the continuous coverage of a task that is already active (3.8).
5. **Uncertainty is never resolved by launching another aircraft.** A requester that does not know what became of a request asks the manager about that request. Sending the task to another unit is a new, deliberate decision.
6. **A task can be ended at any time.** Each task can be cancelled before and after takeoff. Cancellation is accepted even when the unit is not ready or the manager would refuse a new task.
7. **Unknown values are explicit.** Every field that can be unknown has an `invalid` value. Receivers do not read an unknown value as zero, as current or as ready.
8. **Pure addition.** Nothing changes for systems that do not implement these messages.

## Part 1: DFR profile

The profile states how a DFR system uses existing MAVLink services. It adds no definitions. "Must" marks what a DFR system needs to interoperate; "should" marks strong recommendations.

### 1.1 Identity and discovery

Every role publishes `HEARTBEAT`, and a task manager never identifies as a ground station:

| Role | `HEARTBEAT` identity |
|---|---|
| Aircraft | Its vehicle `MAV_TYPE` |
| Dock | `MAV_TYPE_CHARGING_STATION` with `MAV_AUTOPILOT_INVALID`, the value for components that are not flight controllers |
| Remote pilot station | `MAV_TYPE_GCS` |
| Task manager inside the flight controller | Part of the aircraft's own `HEARTBEAT` |
| Task manager on a companion computer, a site computer or a gateway | `MAV_TYPE_ONBOARD_CONTROLLER`, the closest existing type |
| Task manager on a dock controller | The dock's type |

- Only the remote pilot station sends `HEARTBEAT` with `MAV_TYPE_GCS` on links that reach the aircraft. Requesters, bridges and observers send none toward it, because flight stacks count any `MAV_TYPE_GCS` heartbeat as a live ground control link (PX4 does). That would stop the aircraft's lost-link action after the remote pilot's link is gone.
- Components that are not flight controllers (docks, task managers on companion computers) publish `COMPONENT_INFORMATION_BASIC` with vendor, model, serial number and software and hardware versions. Records rules and approved-equipment lists need the identity of each aircraft and dock, and flight logs need the versions that flew.
- The aircraft publishes `OPEN_DRONE_ID_BASIC_ID` with its serial number or registration, which identifies it in records independently of its MAVLink system ID.
- A task manager sets `MAV_PROTOCOL_CAPABILITY_TASK_MANAGER` in `COMPONENT_INFORMATION_BASIC.capabilities` (or in `AUTOPILOT_VERSION` when it runs in the flight controller). Requesters can also find task managers by broadcasting `MAV_CMD_REQUEST_MESSAGE` for `TASK_MANAGER_INFO`.
- Each dispatchable unit has stable identities: a task manager (system and component ID), and the aircraft and dock it uses. The manager reports those through `TASK_MANAGER_STATUS` (for a fleet, the ones it would use next). Each aircraft of a fleet has its own system ID, which `TASK_STATUS` names for each aircraft of a task. This way each aircraft on a task can be shown as its own unit (5.1). Agency call signs are assigned outside MAVLink and map to the task manager, or to the aircraft of a fleet.

### 1.2 Control authority

- The remote pilot station holds control of the aircraft through GCS control handover (`CONTROL_STATUS`, `MAV_CMD_REQUEST_OPERATOR_CONTROL`). The remote pilot in command is `CONTROL_STATUS.gcs_main`.
- A dispatch system that sends tasks is authorized by the task manager, never by the aircraft. It is in the manager's configured list of requesters. It is not added to the aircraft's `CONTROL_STATUS`, which would give it direct command of the aircraft.
- A manager that is a component of the aircraft's system takes the remote pilot in command from the aircraft's `CONTROL_STATUS.gcs_main`. For each aircraft of a task, a manager that is its own system (dock controller, gateway, fleet manager) takes it from that aircraft's `CONTROL_STATUS.gcs_main`. Such a manager takes it from its configured pilot stations while no aircraft is assigned or where control status is not implemented. Where the aircraft of one task are under several remote pilots, each pilot acts for the aircraft under its command (3.6, 3.7).
- Only the remote pilot station confirms tasks (`MAV_CMD_TASK_RESPOND`). Commands from systems that are not in control are rejected with `MAV_RESULT_NOT_IN_CONTROL`.
- Authority over the camera and gimbal is separate from flight authority and uses the gimbal manager's primary and secondary control (`GIMBAL_MANAGER_STATUS`, `MAV_CMD_DO_GIMBAL_MANAGER_CONFIGURE`). A pilot can, for example, hand camera control to an operator in the operations center while keeping the aircraft.
- GCS control handover is still work in progress in development.xml. This profile depends on it and adds DFR as a use case for finishing it.

### 1.3 Time

- Every role keeps UTC from GNSS (satellite navigation) or a network time source. DFR records, start deadlines and freshness checks compare times from different systems, which boot-relative timestamps cannot support.
- Systems publish `SYSTEM_TIME` so others can check clock agreement. Message signing timestamps also depend on a sane clock.
- A task manager that has no valid UTC reports `TASK_READINESS_FLAGS_TIME` and declines requests that carry a deadline (`TASK_REASON_TIME_UNAVAILABLE`), because it cannot enforce them. A clock that holds over after losing GNSS stays valid while its uncertainty allows (3.8).

### 1.4 Flight behavior

A task manager flies tasks with existing modes and commands. Tasks do not depend on the kind of aircraft: the manager flies each task with the behavior its aircraft supports.

- A multirotor holds position or orbits.
- A fixed-wing aircraft orbits or loiters at a radius it can hold in the current wind. The radius is no smaller than the aircraft's minimum turn radius at its highest ground speed on the orbit. A standoff distance is a minimum, so a wider orbit complies.
- A VTOL aircraft takes off and lands vertically, and flies forward in transit and, when it suits the task, on scene.

The profile asks flight stacks and managers to support:

| Need | Existing definition |
|---|---|
| Takeoff from the dock, a pad or a runway | `MAV_STANDARD_MODE_TAKEOFF`, `MAV_CMD_NAV_TAKEOFF`; `MAV_CMD_NAV_VTOL_TAKEOFF` for a VTOL aircraft |
| Transition between hover and forward flight | `MAV_CMD_DO_VTOL_TRANSITION` (VTOL aircraft) |
| Fly to the incident and hold or orbit | `MAV_CMD_DO_REPOSITION`, `MAV_CMD_DO_ORBIT`, `MAV_STANDARD_MODE_POSITION_HOLD` (aircraft that can hover), `MAV_STANDARD_MODE_ORBIT`, `MAV_CMD_NAV_LOITER_UNLIM` (a fixed-wing loiter), or a mission with `MAV_STANDARD_MODE_MISSION` |
| Point the camera at the incident | `MAV_CMD_DO_SET_ROI_LOCATION`, `MAV_CMD_DO_SET_ROI_NONE`, gimbal manager commands |
| Operating area | Geofence plan (`MAV_MISSION_TYPE_FENCE`); a change is visible through `MISSION_CURRENT.fence_id` |
| Return to the dock or the landing site | `MAV_STANDARD_MODE_SAFE_RECOVERY`, `MAV_CMD_NAV_RETURN_TO_LAUNCH`, `MAV_CMD_DO_LAND_START` (a mission landing pattern, such as a fixed-wing approach to a runway); for an aircraft in a fixed dock, the dock is the home position (`HOME_POSITION`), and a mobile dock publishes its own position (2.1) |
| Land | `MAV_STANDARD_MODE_LAND`, `MAV_CMD_NAV_LAND`; `MAV_CMD_NAV_VTOL_LAND` for a VTOL aircraft |
| Alternate landing sites and docks | Rally points (`MAV_MISSION_TYPE_RALLY`) |
| Precision landing on the dock pad (a multirotor, or a VTOL aircraft after its transition to hover with `MAV_CMD_DO_VTOL_TRANSITION`) | `MAV_CMD_NAV_LAND` with `PRECISION_LAND_MODE_REQUIRED`, `LANDING_TARGET` from the dock or the aircraft's own sensor (`MAV_CMD_NAV_VTOL_LAND` has no precision landing option) |
| Detect a failsafe or a pilot mode change | `CURRENT_MODE.intended_custom_mode`, `HEARTBEAT` |

`MAV_STANDARD_MODE_TAKEOFF` and `MAV_STANDARD_MODE_LAND` behave by vehicle type, as their upstream definitions say, and `MAV_STANDARD_MODE_POSITION_HOLD` is not available to fixed-wing aircraft. A unit without a dock, for example a fixed-wing aircraft that takes off from and lands on a runway, uses the aircraft's own takeoff and landing procedures.

The aircraft's own failsafes (link loss, low battery, geofence) stay in charge. Rules may require the lost-link return to be programmed before takeoff, as the FAA's public safety waiver does (see Motivation). A manager reports `TASK_READINESS_FLAGS_CONFIGURATION` when it cannot confirm that.

Figure 5 follows a response flight from the dock to the scene and back, with the modes, commands and messages for each part.

<p align="center">
  <img src="0021-drone-as-first-responder/flight.svg" alt="Left, the flight seen from the side, headed Seen from the side: a street with lane marks, near buildings, a far skyline and two clouds. On the left a dock with its lid open stands on a rooftop labeled Dock; an H beside it marks the home position. A dashed orange track rises from the dock (1, takeoff), crosses the city (2, fly to the incident) and ends with its arrowhead on a dashed orange orbit drawn around the aircraft on scene, which holds or orbits (3, hold or orbit) above an incident marked by a pin on the street; an arrowhead on the orbit shows its direction. The aircraft's camera view widens down to the incident (4, camera on the incident). A dashed orange track leaves the orbit and returns toward the dock (5, return), ending with its arrowhead on a smaller aircraft that descends over the dock (6). Under that aircraft the dock's landing aid, a sensor on the pad, looks up at it with a narrow view; beside them a LANDING_TARGET label reads from the dock or the aircraft's own sensor. From the return a dotted orange branch, labeled or to an alternate, leads to an alternate dock on a lower roof, which carries a rally flag marked R. Right, the same flight seen from above, headed Seen from above, with a north arrow: city blocks of a map, a red dashed outline labeled operating area, the dock with an H beside it, two rally flags marked R inside the area, the route out (2) from the dock to a dashed orbit around the incident pin (3) with a small aircraft on the orbit, and the return (5) to the dock. Below, a key headed by the MAVLink logo and modes, commands and messages for each part of the flight, with the PX4 and ArduPilot logos after for example, as flight stacks that implement them: 1, take off from the dock: MAV_STANDARD_MODE_TAKEOFF, MAV_CMD_NAV_TAKEOFF; 2, fly to the incident: MAV_CMD_DO_REPOSITION or a mission with MAV_STANDARD_MODE_MISSION; 3, hold or orbit on scene: MAV_STANDARD_MODE_POSITION_HOLD, MAV_STANDARD_MODE_ORBIT, MAV_CMD_DO_ORBIT; 4, point the camera at the incident: MAV_CMD_DO_SET_ROI_LOCATION, MAV_CMD_DO_SET_ROI_NONE, gimbal manager commands; 5, return to the dock: MAV_STANDARD_MODE_SAFE_RECOVERY, MAV_CMD_NAV_RETURN_TO_LAUNCH, MAV_CMD_DO_LAND_START; 6, precision landing on the dock pad: MAV_CMD_NAV_LAND with PRECISION_LAND_MODE_REQUIRED and LANDING_TARGET. An H, the dock is the home position: HOME_POSITION. A red dashed square, operating area: MAV_MISSION_TYPE_FENCE; a change shows in MISSION_CURRENT.fence_id. An R flag, alternate landing sites and docks: MAV_MISSION_TYPE_RALLY. A heartbeat trace, detect a failsafe or a pilot mode change: CURRENT_MODE.intended_custom_mode and HEARTBEAT. Under a line, a shield: the aircraft's own failsafes stay in charge: link loss, low battery, geofence; a manager reports TASK_READINESS_FLAGS_CONFIGURATION when it cannot confirm that a lost-link return is set.">
</p>

<p align="center"><em>Figure 5. A response flight with existing modes and commands, numbered as in the key below: the task manager flies it within the operating area, and the aircraft's own failsafes stay in charge. Logos name example implementations.</em></p>

### 1.5 Telemetry for maps and dispatch

DFR status reaches CAD maps, unit boards and responder devices. The aircraft should stream:

- `GLOBAL_POSITION_INT` and `GPS_RAW_INT` (with `alt_ellipsoid`) at 1 Hz or more on the dispatch link; `ATTITUDE` and `VFR_HUD` as configured.
- `EXTENDED_SYS_STATE` (landed state) and `HEARTBEAT` (armed state), so that landed and disarmed are reported as separate facts. For a VTOL aircraft, `EXTENDED_SYS_STATE.vtol_state` also says whether it is in hover or forward flight, or in transition.
- `BATTERY_STATUS` with `time_remaining`, so remaining flight time is known.
- `HIGH_LATENCY2` on links that cannot carry the full stream, under the rules of the high-latency protocol.

Receivers must keep altitude references apart:

- `GLOBAL_POSITION_INT.alt` is above mean sea level;
- `GPS_RAW_INT.alt_ellipsoid` is above the WGS84 ellipsoid (which map formats such as Cursor on Target use);
- `relative_alt` is above home, which is the dock.

A bridge must not put one reference into a field that expects another. It must not invent a position for an aircraft whose position is unknown (for example by placing it at its dock).

Freshness is judged from the source time and the stream rate, never from the time a message arrived. The exception is a message without valid source time (see `TASK_MANAGER_STATUS.validity`). For example, a dispatch display might treat a position as stale after 2 s and a camera footprint after 5 s.

### 1.6 Camera, video and lights

- Cameras implement camera protocol v2. `VIDEO_STREAM_INFORMATION` advertises live streams (RTSP, WHEP, SRT and others). `CAMERA_FOV_STATUS` and `CAMERA_TRACKING_GEO_STATUS` let maps draw where the camera looks and what it tracks. Thermal streams are flagged (`VIDEO_STREAM_STATUS_FLAGS_THERMAL`).
- Stream URIs must not contain long-lived credentials. A URI in a broadcast message reaches every system on the network and is often logged. A link that needs no further authentication gives anyone who obtains it the video. In 2026 a police department's drone feeds were exposed for about six months through a one-year link with no access code ([WIRED](https://www.wired.com/story/sfpd-drone-video-leak-surveillance/)). Credentials are obtained outside MAVLink, for example from a media server that issues short-lived access.
- Recording state (`CAMERA_CAPTURE_STATUS.video_status`) is separate from streaming state (`VIDEO_STREAM_STATUS`). Stopping a stream to a viewer does not stop recording, and agencies that allow recording only on scene audit the recording transitions.
- Spotlights use the illuminator protocol.
- Anti-collision lighting is not controlled through these definitions, and a task must never switch it off. Rules may require it to be lit. For example, 14 CFR 107.29 requires it at night and in civil twilight. That rule allows the remote pilot to reduce its intensity but not to extinguish it. The FAA's public safety BVLOS waiver requires it in all flight, day or night.

Figure 6 shows the camera, gimbal and lights of the aircraft, and which systems receive the video and the camera's MAVLink messages.

<p align="center">
  <img src="0021-drone-as-first-responder/camera.svg" alt="Left, headed Seen from the front, the aircraft seen from the front over a street, with lettered parts and a magnified view of its gimbal camera in a round inset: a, the camera with a visible lens and, b, a thermal lens; c, the gimbal; d, a spotlight under the right arm, whose light falls on the street; e, an anti-collision light on top of the body; a red light on the camera shows that it is recording on board. The camera's view widens down to the street, where its footprint, f, is outlined, and brackets, g, mark a plain car that the camera tracks. A MAVLink line, labeled MAVLink, runs from the aircraft's antenna to the four receivers that use MAVLink, with an arrowhead at the antenna too: status goes out to all four, and camera control comes back from the remote pilot station and the operations center, whose branches have arrowheads at both ends. A band of film, the video stream, leaves the camera behind the landing gear and runs to a media server, labeled media server, outside MAVLink, with a key for short-lived access, and from there on to three receivers; where the film crosses the MAVLink line, the MAVLink line breaks around it. On the right, headed Receivers, five cards: records, drawn as two pages, which audit when recording starts and stops (recording on board); map: CAD map or TAK bridge, drawn as a map screen with the camera's footprint and the TAK logo, which draws where the camera looks and what it tracks (f, g); remote pilot station, a laptop showing the QGroundControl logo, with live video and camera status, which can hand camera control to an operator (c); operations center and dispatch, a video wall showing the tracked car and a camera operator's controller, where an operator can be given camera control (c); and responders' phones, in gray as outside MAVLink, with live video and short-lived access from the media server. Below, a key headed by the MAVLink logo and parts, protocols and messages, with a legend: a line for MAVLink and a band of film for video outside MAVLink. a, camera, protocol v2: VIDEO_STREAM_INFORMATION advertises the live streams: RTSP, WHEP, SRT and others; b, thermal stream: flagged VIDEO_STREAM_STATUS_FLAGS_THERMAL; c, gimbal: GIMBAL_MANAGER_STATUS, MAV_CMD_DO_GIMBAL_MANAGER_CONFIGURE, primary and secondary control; d, spotlight: MAV_CMD_ILLUMINATOR_ON_OFF and ILLUMINATOR_STATUS of the illuminator protocol; e, anti-collision light: outside the DFR protocol; a task never switches it off; f, where the camera looks: CAMERA_FOV_STATUS; g, what it tracks: CAMERA_TRACKING_GEO_STATUS; a red dot, recording on board: CAMERA_CAPTURE_STATUS.video_status, apart from streaming: VIDEO_STREAM_STATUS; a red crossed circle, stream URIs: no long-lived credentials: a URI in a broadcast reaches every system and is often logged.">
</p>

<p align="center"><em>Figure 6. The camera, gimbal and lights of the aircraft, and who receives what. MAVLink describes the streams, the camera's view and the recording; the video itself travels outside MAVLink, here through a media server that issues short-lived access. Logos name example implementations.</em></p>

### 1.7 Airspace and identification

- The aircraft broadcasts Remote ID through the Open Drone ID messages. For a dock-based operation the control station location (`OPEN_DRONE_ID_SYSTEM.operator_location_type` and operator position) is set as the regulator requires. Remote ID and dock locations are sensitive in public-safety use; systems should not republish them beyond what the rules require. A manager reports `TASK_READINESS_FLAGS_REMOTE_ID` when Remote ID is not ready.
- `ADSB_VEHICLE` carries crewed traffic from an onboard or ground receiver. `UTM_GLOBAL_POSITION` carries the aircraft's position for UTM (drone traffic management) services. A ground component forwards it to them through the service's own interface. These are traffic awareness for the remote pilot and do not by themselves provide detect and avoid.
- Airspace authorization stays outside MAVLink. A manager reports `TASK_READINESS_FLAGS_AIRSPACE` when it knows that authorization is missing.

Figure 7 shows the identification and traffic around a DFR flight and the MAVLink messages that carry them.

<p align="center">
  <img src="0021-drone-as-first-responder/airspace.svg" alt="A city scene. Top left, a box marked with a map pin and a lock reads: control station location in Remote ID: the dock or the remote pilot's station, as the regulator requires; the same indigo pins stand on the roof of the operations center and on the roof beside the dock. On the left, the operations center, cut open, is the remote pilot station: a traffic display with the aircraft and a traffic symbol, labeled traffic, and a laptop showing the QGroundControl logo. Next to it, a dock on a rooftop and a ground ADS-B receiver on a mast, labeled ground ADS-B receiver, with waves on the side that faces the traffic. In the middle, a green dashed area, marked with a document icon and labeled airspace authorization, holds the DFR aircraft. The aircraft carries an onboard ADS-B receiver on the left of its body, labeled onboard ADS-B receiver, and broadcasts Remote ID, drawn as waves that reach two people below who hold up phones (Remote ID broadcast, received nearby). On the right, a crewed helicopter broadcasts ADS-B, drawn as waves in front of it (crewed helicopter, broadcasts ADS-B). Two MAVLink lines carry ADSB_VEHICLE, labeled between them, from the onboard receiver and from the ground receiver to the remote pilot station. A third MAVLink line, labeled UTM_GLOBAL_POSITION, carries the aircraft's position from its GNSS antenna up to a server rack labeled bridge, beside a cloud labeled UTM service. Below, a key headed by the MAVLink logo and identification, traffic and authorization, with a legend: a line for MAVLink and waves for a radio broadcast outside MAVLink. Waves, Remote ID broadcast: OPEN_DRONE_ID_BASIC_ID, OPEN_DRONE_ID_LOCATION, OPEN_DRONE_ID_SYSTEM and others feed it. A card, identity in records: OPEN_DRONE_ID_BASIC_ID, serial number or registration, apart from the system ID. A pin, control station location: OPEN_DRONE_ID_SYSTEM.operator_location_type and position, as the regulator requires. A traffic symbol, crewed traffic: ADSB_VEHICLE, from an onboard or a ground receiver. A cloud, drone traffic management: UTM_GLOBAL_POSITION, the aircraft's position for UTM services. An eye, traffic awareness: for the remote pilot; these messages do not by themselves provide detect and avoid. A document, airspace authorization: TASK_READINESS_FLAGS_AIRSPACE when a manager knows it is missing; it stays outside MAVLink. A lock, sensitive locations: Remote ID and dock locations should not be republished beyond what the rules require.">
</p>

<p align="center"><em>Figure 7. Identification and traffic around a DFR flight. Remote ID and ADS-B are radio broadcasts outside MAVLink; MAVLink messages feed the aircraft's broadcast and carry the traffic that receivers pick up. Logos name example implementations.</em></p>

### 1.8 Health, readiness detail and notifications

- The flight stack reports health and arming checks through the events interface where it supports it (PX4), or through `SYS_STATUS` and `STATUSTEXT` otherwise. These remain authoritative for arming.
- Task managers and docks send notifications (task accepted, task declined, dock fault raised, dock fault cleared) as events. This RFC proposes common events for this in mavlink/libevents (see 3.14). Current conditions are always carried in status messages; an event announces a change and never replaces the status.

### 1.9 Records

- The aircraft logs as usual. The task manager writes each task's key, reference, revisions and state changes with UTC times. For each assignment it also writes the aircraft, its launch dock and its recovery site. This way flight logs, captures and task records can be joined.
- `CAMERA_IMAGE_CAPTURED` carries UTC time and position, so captures can be tied to the task by time.
- Video metadata (for example MISB ST 0601 KLV in MPEG transport streams) can carry the task reference as the Mission ID (tag 3).

### 1.10 Security

- Every link that carries tasks or dock commands uses MAVLink 2 message signing, which PX4, ArduPilot and QGroundControl implement. Signing authenticates messages and rejects replays; it does not encrypt them. A task manager and a dock ignore `TASK_REQUEST`, `MAV_CMD_TASK_CANCEL`, `MAV_CMD_TASK_RESPOND` and `MAV_CMD_DO_DOCK` that are not signed (`MAV_CMD_DO_DOCK` with `DOCK_ACTIONS_STOP_MOTION` excepted). This does not apply to those that arrive on a link that the configuration marks as physically protected.
- Links that leave a protected network (for example cellular backhaul) run over an encrypted, authenticated transport such as a VPN or TLS tunnel.
- MAVLink messages carry no credentials, personal data or narrative. The external reference in a task is an opaque identifier.
- Authorization (who may request, confirm or cancel) uses control status and the task manager's configuration. Identity of people, approvals and legal purpose stay in the requesting systems; the external reference links to them.

## Part 2: Dock protocol

A dock (also called a drone-in-a-box, nest or hangar) stores one or more aircraft and charges or swaps their batteries. It opens to launch them and receives them back. It serves aircraft that take off and land vertically, VTOL aircraft included.

This part gives docks a MAVLink interface that follows the pattern of recent component services:

- a `MAV_TYPE` (as winches and illuminators have),
- an information message on request (as `CAMERA_INFORMATION` and `GIMBAL_MANAGER_INFORMATION`),
- a status message at a regular rate and on change (as `WINCH_STATUS` and `ILLUMINATOR_STATUS`), and
- one command with an action parameter (as `MAV_CMD_DO_WINCH`).

Figure 8 gives an overview.

<p align="center">
  <img src="0021-drone-as-first-responder/dock.svg" alt="Two panels and a banner. The upper panel shows DOCK_STATE, moved by MAV_CMD_DO_DOCK actions or by the dock on its own. A key gives three line styles: a solid arrow for a change by an action, a dashed arrow for a change the dock makes on its own, and a dashed orange arrow for the aircraft's flight. Each state is a card with a small drawing of the bay from the side, standing on a roof, colored as in the launch figure; a key at the bottom right gives the colors: indigo for idle, amber for preparing or securing, green for ready. The IDLE card, cover closed, shows two bays, labeled aircraft and empty. PREPARE_LAUNCH leaves IDLE above the bay that holds the aircraft and goes to PREPARING_LAUNCH, where curved arrows show the two cover halves opening over the aircraft; when ready, the bay is READY_FOR_LAUNCH, its cover open and the aircraft powered, shown by a power symbol and the word powered. PREPARE_RECOVERY leaves IDLE below the empty bay and goes to PREPARING_RECOVERY, where the cover opens over an empty pad; a dashed arrow beside it, labeled on its own (2.5), shows that the dock may also prepare without a command. When ready, the bay is READY_FOR_RECOVERY, its cover open and the landing aid on: a sensor on the pad that looks up, labeled landing aid on. SECURE, after landing, takes it to SECURING, where curved arrows show the cover closing and two bars hold the aircraft in the middle of the pad; a line labeled aircraft secured, cover closed takes it back to IDLE. RETURN_TO_IDLE goes back to IDLE from all four preparing and ready states: one line gathers PREPARING_LAUNCH and READY_FOR_LAUNCH, another gathers PREPARING_RECOVERY and READY_FOR_RECOVERY, each joined at a dot. Between them, a dashed line from both ready states to IDLE is labeled: on its own: no takeoff or landing in time, or controllers lost; not while an aircraft is unsecured on the pad or expected back. A dashed orange line is the aircraft's flight: it takes off from the bay that is ready for launch, flies the task over a city with its camera on an incident pin, and lands in the bay that is ready for recovery. Along the bottom of the panel, OUT_OF_SERVICE, drawn with a padlock beside a closed bay, is an operator lockout in which launch and recovery are refused, and FAULT, drawn with a red warning sign beside a closed bay, applies when a fault prevents normal operation; see faults. The lower panel has two parts. On the left, under the words Parts of a dock, and other messages it may send, a cut-away drawing shows a dock on a roof receiving its aircraft, under two clouds: the open cover; a landing aid in the middle of the pad that looks up at the descending aircraft and measures it, labeled landing aid and LANDING_TARGET; charging contacts on the pad; a charger and a battery store under the pad, the charger labeled; a stop button on a post beside the dock; and a weather mast with a cup anemometer and a wind vane, labeled GROUND_WEATHER. On the right, DOCK_STATUS, for each bay, at 1 Hz and on change, reports four lists, each value with a small drawing. cover (cover_state): CLOSED, OPENING, OPEN, CLOSING and STOPPED, drawn as the cover's position, with a faint earlier position for the two moving values and red bars when stopped. aircraft (aircraft_state): ABSENT, PRESENT and SECURED, drawn as an empty pad, the aircraft on it, and the aircraft with a padlock. charging (charge_state): NOT_CHARGING, CHARGING, CHARGED, CONDITIONING, SWAPPING and FAULT, drawn as batteries: part full without a bolt, with a bolt, full, with a thermometer, two batteries changing places, and red with a cross. faults, as conditions (faults), for example COVER, CHARGER, OBSTRUCTION, EMERGENCY_STOP, drawn as a stop button with radio waves, and EMERGENCY_STOP_LOCAL, a stop button with a person beside it, each set while the dock observes the condition and cleared only when it observes the end. A note says cover, aircraft, charging and the state also have UNKNOWN (0). A row of conditions (flags) gives, for example, AIRCRAFT_POWERED with the power symbol and LANDING_AID_ACTIVE with the landing aid. A note says: a closed cover does not prove a secured aircraft, and a secured aircraft can still be armed. A red banner, with a stop button sending radio waves and a stop button inside a circular arrow, says: STOP_MOTION stops all mechanisms and engages the emergency stop, in every state, also out of service and under local control. While a stop is engaged, every action other than STOP_MOTION and RESET_STOP is refused. RESET_STOP clears a remote stop without moving anything; a stop pressed at the site is cleared only there.">
</p>

<p align="center"><em>Figure 8. The dock protocol: MAV_CMD_DO_DOCK actions, and the dock on its own, move a bay's DOCK_STATE, while DOCK_STATUS reports the cover, the aircraft, charging, faults and conditions separately. Enum prefixes are omitted.</em></p>

### 2.1 Identity and topology

- A dock publishes `HEARTBEAT` with `MAV_TYPE_CHARGING_STATION` and `MAV_AUTOPILOT_INVALID`, and `COMPONENT_INFORMATION_BASIC` for vendor, model, serial number and versions. The existing description of `MAV_TYPE_CHARGING_STATION` is extended to say so:

```xml
<entry value="31" name="MAV_TYPE_CHARGING_STATION">
  <description>Charging station or dock (drone in a box): ground equipment that stores, charges, launches and recovers vehicles. See the dock protocol (DOCK_INFO, DOCK_STATUS, MAV_CMD_DO_DOCK).</description>
</entry>
```

- `MAV_AUTOPILOT_INVALID` differs from the 2021 decision in [mavlink/mavlink#1146](https://github.com/mavlink/mavlink/pull/1146) (`MAV_AUTOPILOT_GENERIC`). This is because a dock is not a flight controller, and `HEARTBEAT.autopilot` asks for `MAV_AUTOPILOT_INVALID` for such components. `MAV_AUTOPILOT_INVALID` also keeps ground stations from treating a dock as a vehicle to arm and fly. Ground stations add explicit dock support (6.3).
- A dock is its own MAVLink system, with its own system ID. This is because a dock exists when its aircraft is away, may host more than one aircraft, and can be replaced or serviced separately. Requests name a dock by its system ID (`launch_system_ids`, `recovery_system_id`). The task manager chooses the bay and, for a recovery, assigns it to the aircraft (`DOCK_ACTIONS_ASSIGN`). Commands are addressed to the dock's system ID and the component ID that its `HEARTBEAT` carries.
- A dock with several bays reports one `DOCK_STATUS` per bay (`bay_id`). Each bay reports the system ID of the aircraft it holds or is assigned to, so ground software can join dock and aircraft status. Each aircraft of a dock that holds several can be dispatched on its own. The task manager that serves them is a fleet manager (3.1, 3.12).
- A mobile dock (for example on a vehicle) sets `DOCK_CAP_FLAGS_MOBILE` and publishes its position with `GLOBAL_POSITION_INT`. A fixed dock's position is the home position of the aircraft it holds.
- A dock with an RTK base (a GNSS reference receiver for precise positioning) publishes corrections with `GPS_RTCM_DATA`. A dock with a landing aid that measures the aircraft's position publishes `LANDING_TARGET`.

Figure 9 shows two docks at one site, each its own MAVLink system. It shows the `DOCK_STATUS` of each bay joined to the aircraft that the bay holds or expects. It also shows how a request names a dock and a command names its bay.

<p align="center">
  <img src="0021-drone-as-first-responder/topology.svg" alt="At the top, a city scene. On the roof of one site stand two docks, each its own MAVLink system with an ID tag: a dock with two bays, system 20, and a dock with one bay, system 21. Bay 1 of system 20 holds aircraft system 1. Bay 2 is open and its landing aid looks up at aircraft system 2, which flies back to it along a dashed orange track. An RTK base beside the docks sends GPS_RTCM_DATA and the landing aid sends LANDING_TARGET to the aircraft over the local link. Dock system 21 holds aircraft system 3. On the street, a response van carries a mobile dock, system 22, which sets DOCK_CAP_FLAGS_MOBILE and publishes GLOBAL_POSITION_INT. Dotted network links join the site and the van to an operations center with the task manager and ground stations. Below, three panels. Panel 1, each dock is its own system with its own system ID, because it exists while its aircraft is away, may host more than one aircraft and can be replaced or serviced separately: its HEARTBEAT carries system ID 20, the dock's own component ID, type MAV_TYPE_CHARGING_STATION and autopilot MAV_AUTOPILOT_INVALID: a dock is not a flight controller, and this keeps ground stations from treating it as a vehicle to arm and fly, so they add explicit dock support. It also sends COMPONENT_INFORMATION_BASIC with vendor, model, serial number and versions. Panel 2, one DOCK_STATUS per bay, joined to the aircraft by system ID: system 20 bay_id 1 reports aircraft_state SECURED and aircraft_system_id 1; system 20 bay_id 2 reports ABSENT and aircraft_system_id 2, the aircraft assigned to it; system 21 bay_id 1 reports SECURED and aircraft_system_id 3. Arrows join each aircraft_system_id to the HEARTBEAT of that aircraft, systems 1, 2 and 3, component MAV_COMP_ID_AUTOPILOT1. Panel 3, a request names the dock and a command names the bay: TASK_REQUEST with recovery_system_id 20, after which the dock and the task manager choose the bay; MAV_CMD_DO_DOCK with target_system 20, the dock's own target_component, Bay 2 in param 1 and the action PREPARE_RECOVERY in param 2. A command with target system or component 0 is ignored except DOCK_ACTIONS_STOP_MOTION; bay 0 means the only bay of a single-bay dock, or every bay for DOCK_ACTIONS_STOP_MOTION. A fixed dock's position is the aircraft's home position, HOME_POSITION; a mobile dock publishes GLOBAL_POSITION_INT.">
</p>

<p align="center"><em>Figure 9. How a dock appears on a MAVLink network: each dock is its own system, each bay reports its own DOCK_STATUS with the aircraft it holds or expects, and commands name the dock's system and the bay. System IDs are examples; enum prefixes are omitted.</em></p>

### 2.2 Information and status

`DOCK_INFO` is static and sent on request. `DOCK_STATUS` is broadcast at 1 Hz for each bay and immediately on change.

```xml
<message id="520" name="DOCK_INFO">
  <wip since="2026-12"/>
  <!-- This message is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Static information about a dock (MAV_TYPE_CHARGING_STATION). Sent by the dock on request (MAV_CMD_REQUEST_MESSAGE). Vendor, model, serial number and versions are in COMPONENT_INFORMATION_BASIC.</description>
  <field type="uint32_t" name="capabilities" enum="DOCK_CAP_FLAGS">Dock capabilities.</field>
  <field type="uint32_t" name="supported_actions" display="bitmask">DOCK_ACTIONS supported by MAV_CMD_DO_DOCK: bit n set if the action with value n is supported. Covers values 0 to 31; support for other values is learned from the command's result.</field>
  <field type="uint16_t" name="max_wind_speed" units="cm/s" invalid="0">Maximum sustained wind speed in which the dock can launch or recover an aircraft. 0: not provided.</field>
  <field type="int8_t" name="min_temperature" units="degC" invalid="INT8_MAX">Minimum outside temperature for dock operation. INT8_MAX: not provided.</field>
  <field type="int8_t" name="max_temperature" units="degC" invalid="INT8_MAX">Maximum outside temperature for dock operation. INT8_MAX: not provided.</field>
  <field type="uint8_t" name="bay_count" minValue="1">Number of bays (each with its own DOCK_STATUS instance).</field>
</message>
<message id="521" name="DOCK_STATUS">
  <wip since="2026-12"/>
  <!-- This message is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Status of one dock bay. Broadcast by the dock for each bay at 1 Hz and immediately on any change of state, cover_state, aircraft_state, charge_state, faults or flags.
    Each field is the dock's own observation: a closed cover or a secured aircraft does not establish that the aircraft is disarmed or charged.</description>
  <field type="uint64_t" name="time_usec" units="us">Timestamp (UNIX Epoch time or time since system boot). Docks with a valid UTC time source should use UNIX Epoch time.</field>
  <field type="uint32_t" name="faults" enum="DOCK_FAULT_FLAGS">Faults present.</field>
  <field type="uint16_t" name="time_to_charged" units="s" invalid="UINT16_MAX">Estimated time until the charge is complete. UINT16_MAX: unknown or not charging.</field>
  <field type="uint16_t" name="flags" enum="DOCK_STATUS_FLAGS">Conditions that are not faults.</field>
  <field type="int16_t" name="internal_temperature" units="cdegC" invalid="INT16_MAX">Temperature inside the bay. INT16_MAX: unknown.</field>
  <field type="int16_t" name="recovery_margin" units="s" invalid="INT16_MAX">Flight time that the aircraft this bay is preparing or ready for will have left above its reserve when it reaches the bay, used when nearby docks take turns. It is the remaining flight time (BATTERY_STATUS.time_remaining; 0 there means not provided, and the dock then uses its own estimate, if it has one), minus the time to reach the bay, minus the reserve. The time to reach the bay uses the configured return speed, not the current ground speed; the reserve is the flight time needed to reach the alternate and land there, configured per aircraft. Negative: it will arrive below its reserve. Changes continuously and does not by itself force a report. INT16_MAX: unknown, or the bay is not preparing or ready for a recovery, or its aircraft has landed on the pad and disarmed; it ranks after every known margin.</field>
  <field type="uint8_t" name="bay_id" instance="true" minValue="1">Bay number, 1 to DOCK_INFO.bay_count.</field>
  <field type="uint8_t" name="state" enum="DOCK_STATE">Operational state.</field>
  <field type="uint8_t" name="cover_state" enum="DOCK_COVER_STATE">Cover state.</field>
  <field type="uint8_t" name="aircraft_state" enum="DOCK_AIRCRAFT_STATE">Aircraft presence in the bay.</field>
  <field type="uint8_t" name="aircraft_system_id" invalid="0">System ID of the aircraft in the bay, or of the aircraft assigned to it when absent. 0: none or unknown.</field>
  <field type="uint8_t" name="charge_state" enum="DOCK_CHARGE_STATE">Charging state.</field>
  <field type="uint8_t" name="battery_remaining" units="%" invalid="UINT8_MAX">Charge of the aircraft battery as measured by the dock. UINT8_MAX: unknown.</field>
  <field type="uint8_t" name="internal_humidity" units="%" invalid="UINT8_MAX">Relative humidity inside the bay. UINT8_MAX: unknown.</field>
</message>
```

The bay reports its operational state, cover, aircraft presence and charging separately, because each can be wrong while the others are right. For example, a cover can close on an aircraft that has not been secured, and a secured aircraft can still be armed. The dock reports only what it senses. The aircraft's own armed and landed state comes from the aircraft.

```xml
<enum name="DOCK_STATE">
  <wip since="2026-12"/>
  <!-- This enum is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Operational state of one dock bay (DOCK_STATUS.state). Extensions use values 128 to 191 (other dialects) and 192 to 254 (private); a receiver treats a value it does not know as a bay that is not ready for launch or recovery.</description>
  <entry value="0" name="DOCK_STATE_UNKNOWN">
    <description>State unknown or not reported.</description>
  </entry>
  <entry value="1" name="DOCK_STATE_IDLE">
    <description>Idle: no preparation, launch or recovery in progress. The cover (if any) is closed, or closing after DOCK_ACTIONS_RETURN_TO_IDLE or an automatic return to idle (DOCK_STATUS.cover_state CLOSING) until it is closed. The bay may be empty or hold an aircraft (see DOCK_STATUS.aircraft_state).</description>
  </entry>
  <entry value="2" name="DOCK_STATE_PREPARING_LAUNCH">
    <description>Preparing for launch: for example opening the cover, releasing the aircraft, stopping charging and powering the aircraft. Also reported by a bay that is otherwise ready for launch while a nearby bay reports DOCK_STATUS_FLAGS_APPROACH_IN_USE.</description>
  </entry>
  <entry value="3" name="DOCK_STATE_READY_FOR_LAUNCH">
    <description>Ready for the aircraft to take off: cover open (if any), aircraft released and powered. A task manager starts a takeoff only in this state; a remote pilot station warns the pilot before a takeoff in any other state.</description>
  </entry>
  <entry value="4" name="DOCK_STATE_PREPARING_RECOVERY">
    <description>Preparing to receive an aircraft: for example opening the cover, clearing the pad and enabling landing aids.</description>
  </entry>
  <entry value="5" name="DOCK_STATE_READY_FOR_RECOVERY">
    <description>Ready for an aircraft to land: cover open (if any), pad clear and landing aids active.</description>
  </entry>
  <entry value="6" name="DOCK_STATE_SECURING">
    <description>An aircraft is on the pad and the dock is securing it: for example centering, locking, closing the cover and connecting the charger.</description>
  </entry>
  <entry value="7" name="DOCK_STATE_OUT_OF_SERVICE">
    <description>Out of service by operator decision (for example a maintenance lockout). Launch and recovery actions are rejected.</description>
  </entry>
  <entry value="8" name="DOCK_STATE_FAULT">
    <description>A fault prevents normal operation. See DOCK_STATUS.faults.</description>
  </entry>
</enum>
<enum name="DOCK_COVER_STATE">
  <wip since="2026-12"/>
  <!-- This enum is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>State of the cover (lid, roof or doors) of a dock bay (DOCK_STATUS.cover_state). Extensions use values 128 to 191 (other dialects) and 192 to 254 (private); a receiver treats a value it does not know as a cover that is neither open nor closed: no launch and no landing.</description>
  <entry value="0" name="DOCK_COVER_STATE_UNKNOWN">
    <description>Unknown, or the bay has no cover (DOCK_CAP_FLAGS_COVER not set).</description>
  </entry>
  <entry value="1" name="DOCK_COVER_STATE_CLOSED">
    <description>Fully closed.</description>
  </entry>
  <entry value="2" name="DOCK_COVER_STATE_OPENING">
    <description>Opening.</description>
  </entry>
  <entry value="3" name="DOCK_COVER_STATE_OPEN">
    <description>Fully open.</description>
  </entry>
  <entry value="4" name="DOCK_COVER_STATE_CLOSING">
    <description>Closing.</description>
  </entry>
  <entry value="5" name="DOCK_COVER_STATE_STOPPED">
    <description>Partly open and not moving: for example after DOCK_ACTIONS_STOP_MOTION, an obstruction or a fault.</description>
  </entry>
</enum>
<enum name="DOCK_AIRCRAFT_STATE">
  <wip since="2026-12"/>
  <!-- This enum is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Presence of an aircraft in a dock bay, as sensed by the dock (DOCK_STATUS.aircraft_state). This is the dock's observation: it does not establish that the aircraft is disarmed. Extensions use values 128 to 191 (other dialects) and 192 to 254 (private); a receiver treats a value it does not know as an aircraft that is present and not secured.</description>
  <entry value="0" name="DOCK_AIRCRAFT_STATE_UNKNOWN">
    <description>Unknown.</description>
  </entry>
  <entry value="1" name="DOCK_AIRCRAFT_STATE_ABSENT">
    <description>No aircraft in the bay.</description>
  </entry>
  <entry value="2" name="DOCK_AIRCRAFT_STATE_PRESENT">
    <description>An aircraft is on the pad but is not secured.</description>
  </entry>
  <entry value="3" name="DOCK_AIRCRAFT_STATE_SECURED">
    <description>An aircraft is secured in the bay: positioned and, where the dock has such mechanisms, centered and locked.</description>
  </entry>
</enum>
<enum name="DOCK_CHARGE_STATE">
  <wip since="2026-12"/>
  <!-- This enum is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Charging state of the aircraft battery in a dock bay, as controlled by the dock (DOCK_STATUS.charge_state). Extensions use values 128 to 191 (other dialects) and 192 to 254 (private); a receiver treats a value it does not know as possibly charging: the aircraft must not arm.</description>
  <entry value="0" name="DOCK_CHARGE_STATE_UNKNOWN">
    <description>Unknown, or the dock does not charge (DOCK_CAP_FLAGS_CHARGING and DOCK_CAP_FLAGS_BATTERY_SWAP not set).</description>
  </entry>
  <entry value="1" name="DOCK_CHARGE_STATE_NOT_CHARGING">
    <description>Not charging: no aircraft, charging stopped or disabled.</description>
  </entry>
  <entry value="2" name="DOCK_CHARGE_STATE_CHARGING">
    <description>Charging.</description>
  </entry>
  <entry value="3" name="DOCK_CHARGE_STATE_CHARGED">
    <description>Charge complete.</description>
  </entry>
  <entry value="4" name="DOCK_CHARGE_STATE_CONDITIONING">
    <description>Heating or cooling the battery before or during charging.</description>
  </entry>
  <entry value="5" name="DOCK_CHARGE_STATE_SWAPPING">
    <description>Battery exchange in progress.</description>
  </entry>
  <entry value="6" name="DOCK_CHARGE_STATE_FAULT">
    <description>Charging or battery exchange fault.</description>
  </entry>
</enum>
```

Faults are reported as conditions. A fault flag stays set while the dock observes the condition, and clears only when the dock observes that it has ended. Acknowledging a fault in a ground station does not clear it. A ground station that joins late learns current faults from the next `DOCK_STATUS`. Docks should also send an event when a fault is raised and when it clears, for logs and operator notifications.

```xml
<enum name="DOCK_FAULT_FLAGS" bitmask="true">
  <wip since="2026-12"/>
  <!-- This enum is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Dock fault conditions (DOCK_STATUS.faults). A flag is set while the condition is present and cleared only when the dock observes that it has ended: acknowledging a fault does not clear it. Extensions use bits 24 to 27 (other dialects) and 28 to 31 (private); a receiver treats a bit it does not know as a fault.</description>
  <entry value="1" name="DOCK_FAULT_FLAGS_COVER">
    <description>Cover mechanism fault.</description>
  </entry>
  <entry value="2" name="DOCK_FAULT_FLAGS_CHARGER">
    <description>Charger fault.</description>
  </entry>
  <entry value="4" name="DOCK_FAULT_FLAGS_POSITIONING">
    <description>Aircraft centering or locking mechanism fault.</description>
  </entry>
  <entry value="8" name="DOCK_FAULT_FLAGS_CLIMATE">
    <description>Heating or cooling fault.</description>
  </entry>
  <entry value="16" name="DOCK_FAULT_FLAGS_POWER">
    <description>External power lost or power system fault.</description>
  </entry>
  <entry value="32" name="DOCK_FAULT_FLAGS_NETWORK">
    <description>Backhaul network link to the dock is down or degraded.</description>
  </entry>
  <entry value="64" name="DOCK_FAULT_FLAGS_WEATHER_SENSOR">
    <description>Weather sensor fault.</description>
  </entry>
  <entry value="128" name="DOCK_FAULT_FLAGS_OBSTRUCTION">
    <description>The pad or the cover path is obstructed.</description>
  </entry>
  <entry value="256" name="DOCK_FAULT_FLAGS_INTRUSION">
    <description>Enclosure opened or tampered with outside a dock action.</description>
  </entry>
  <entry value="512" name="DOCK_FAULT_FLAGS_FIRE">
    <description>Smoke, fire or battery thermal event detected.</description>
  </entry>
  <entry value="1024" name="DOCK_FAULT_FLAGS_LANDING_AID">
    <description>Landing aid (beacon, fiducial lighting or positioning) fault.</description>
  </entry>
  <entry value="2048" name="DOCK_FAULT_FLAGS_BATTERY_SWAP">
    <description>Battery exchange mechanism fault.</description>
  </entry>
  <entry value="4096" name="DOCK_FAULT_FLAGS_EMERGENCY_STOP">
    <description>Emergency stop engaged remotely (DOCK_ACTIONS_STOP_MOTION). Reset with DOCK_ACTIONS_RESET_STOP.</description>
  </entry>
  <entry value="8192" name="DOCK_FAULT_FLAGS_RTK_BASE">
    <description>RTK base station fault.</description>
  </entry>
  <entry value="16384" name="DOCK_FAULT_FLAGS_EMERGENCY_STOP_LOCAL">
    <description>Emergency stop engaged at the site (button or local panel). Reset only at the site.</description>
  </entry>
</enum>
<enum name="DOCK_STATUS_FLAGS" bitmask="true">
  <wip since="2026-12"/>
  <!-- This enum is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Dock conditions that are not faults (DOCK_STATUS.flags). Extensions use bits 12 and 13 (other dialects) and 14 and 15 (private); a receiver treats a bit it does not know as a fact it cannot use: shown and logged, never acted on.</description>
  <entry value="1" name="DOCK_STATUS_FLAGS_ON_BACKUP_POWER">
    <description>Running on backup power.</description>
  </entry>
  <entry value="2" name="DOCK_STATUS_FLAGS_HEATING">
    <description>Heating active.</description>
  </entry>
  <entry value="4" name="DOCK_STATUS_FLAGS_COOLING">
    <description>Cooling active.</description>
  </entry>
  <entry value="8" name="DOCK_STATUS_FLAGS_LANDING_AID_ACTIVE">
    <description>Landing aid active (for example beacon on, or LANDING_TARGET being published).</description>
  </entry>
  <entry value="16" name="DOCK_STATUS_FLAGS_AIRCRAFT_POWERED">
    <description>The aircraft in the bay is powered on.</description>
  </entry>
  <entry value="32" name="DOCK_STATUS_FLAGS_LOCAL_CONTROL">
    <description>The dock is under local control at the site (for example a maintenance panel): remote dock actions other than DOCK_ACTIONS_STOP_MOTION are rejected.</description>
  </entry>
  <entry value="64" name="DOCK_STATUS_FLAGS_RECOVERY_URGENT">
    <description>The aircraft this bay prepares for, or is ready for, reports a critical or emergency battery (BATTERY_STATUS.charge_state MAV_BATTERY_CHARGE_STATE_CRITICAL or MAV_BATTERY_CHARGE_STATE_EMERGENCY) or MAV_STATE_EMERGENCY in its HEARTBEAT. A failsafe return (MAV_STATE_CRITICAL) alone is not urgent. Where nearby docks take turns, an urgent recovery ranks before other recoveries. Cleared once the aircraft has landed on the pad and disarmed.</description>
  </entry>
  <entry value="128" name="DOCK_STATUS_FLAGS_APPROACH_IN_USE">
    <description>An aircraft of the bay is taking off or landing in the dock's approach area. Set from when the aircraft arms on the pad while the bay holds the turn until it has left the approach area, or has disarmed on the pad. Also set from when it enters the approach area to land until it is on the pad, or has left the area again. Also cleared when the dock has had no position from the aircraft for longer than a takeoff or an approach can take (a configured time), or when the aircraft reports itself landed (EXTENDED_SYS_STATE.landed_state) and disarmed anywhere. The bay holds the turn and does not yield while this flag is set; if two bays report it at once, the aircraft on the pad does not take off until the other approach is no longer in use. While this flag is set, a nearby bay that is ready for launch reports DOCK_STATE_PREPARING_LAUNCH, and a task manager starts a takeoff only from DOCK_STATE_READY_FOR_LAUNCH; a remote pilot station warns the pilot before a takeoff from any other state.</description>
  </entry>
  <entry value="256" name="DOCK_STATUS_FLAGS_NEARBY_NOT_HEARD">
    <description>The dock has not heard a nearby dock that shares its airspace for 3 s and treats it as holding the turn with its approach in use.</description>
  </entry>
</enum>
<enum name="DOCK_CAP_FLAGS" bitmask="true">
  <wip since="2026-12"/>
  <!-- This enum is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Dock capabilities (DOCK_INFO.capabilities). Extensions use bits 24 to 27 (other dialects) and 28 to 31 (private); a receiver treats a bit it does not know as a capability it does not use.</description>
  <entry value="1" name="DOCK_CAP_FLAGS_COVER">
    <description>Bays have a cover (lid, roof or doors).</description>
  </entry>
  <entry value="2" name="DOCK_CAP_FLAGS_CHARGING">
    <description>Charges the aircraft battery in place.</description>
  </entry>
  <entry value="4" name="DOCK_CAP_FLAGS_BATTERY_SWAP">
    <description>Exchanges the aircraft battery.</description>
  </entry>
  <entry value="8" name="DOCK_CAP_FLAGS_CLIMATE_CONTROL">
    <description>Controls the bay temperature (heating and/or cooling).</description>
  </entry>
  <entry value="16" name="DOCK_CAP_FLAGS_WEATHER">
    <description>Has weather sensors and publishes GROUND_WEATHER.</description>
  </entry>
  <entry value="32" name="DOCK_CAP_FLAGS_LANDING_TARGET">
    <description>Publishes LANDING_TARGET for precision landing.</description>
  </entry>
  <entry value="64" name="DOCK_CAP_FLAGS_RTK_BASE">
    <description>Provides RTK corrections (GPS_RTCM_DATA).</description>
  </entry>
  <entry value="128" name="DOCK_CAP_FLAGS_CENTERING">
    <description>Mechanically centers and/or locks the aircraft.</description>
  </entry>
  <entry value="256" name="DOCK_CAP_FLAGS_AIRCRAFT_POWER">
    <description>Can switch the aircraft power on and off (DOCK_ACTIONS_AIRCRAFT_POWER_ON and DOCK_ACTIONS_AIRCRAFT_POWER_OFF).</description>
  </entry>
  <entry value="512" name="DOCK_CAP_FLAGS_BACKUP_POWER">
    <description>Has a backup power supply.</description>
  </entry>
  <entry value="1024" name="DOCK_CAP_FLAGS_MOBILE">
    <description>Mobile dock (for example vehicle-mounted): its position can change and it publishes its position (GLOBAL_POSITION_INT).</description>
  </entry>
</enum>
```

### 2.3 Dock actions

`MAV_CMD_DO_DOCK` performs one action on one bay. Simple actions (open the cover, start charging) and composite actions (prepare for launch, prepare for recovery, secure) share the command. Composite actions run the dock's own sequence and interlocks, so a task manager does not need to know the dock's mechanics.

```xml
<entry value="5400" name="MAV_CMD_DO_DOCK" command="true">
  <wip since="2026-12"/>
  <!-- This command is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Perform an action on a bay of a dock (MAV_TYPE_CHARGING_STATION). Must be addressed to one component: a command with target_system or target_component 0 is ignored, except with DOCK_ACTIONS_STOP_MOTION.
    The dock answers with MAV_RESULT_IN_PROGRESS (with progress) while the action runs and a final COMMAND_ACK when it ends; a refusal or failure gives the reason in COMMAND_ACK.result_param2 (DOCK_ACTION_ERROR): MAV_RESULT_DENIED for an unsupported action or bay, MAV_RESULT_TEMPORARILY_REJECTED for a condition that clears by waiting (busy, weather, obstruction, aircraft armed or present), MAV_RESULT_FAILED for a condition that needs action first (fault, out of service, local control, emergency stop, aircraft absent).
    The dock runs its own interlocks for every action and rejects actions that are unsafe in its current state. It moves the aircraft, switches it off or closes the cover over it only with current evidence that the aircraft is disarmed; an unknown armed state counts as armed.
    Actions are per bay. A repeat of the action that is already in progress on the bay is answered with MAV_RESULT_IN_PROGRESS and does not restart it, and an action whose end state is already reached is answered with MAV_RESULT_ACCEPTED at once, so a repeat after a lost acknowledgement is harmless. Another action on the same bay while one is in progress is rejected with MAV_RESULT_TEMPORARILY_REJECTED (DOCK_ACTION_ERROR_BUSY), except DOCK_ACTIONS_STOP_MOTION, which replaces any running action of that bay, and DOCK_ACTIONS_RETURN_TO_IDLE, which replaces a running DOCK_ACTIONS_PREPARE_LAUNCH, DOCK_ACTIONS_PREPARE_RECOVERY, DOCK_ACTIONS_OPEN_COVER or DOCK_ACTIONS_CLOSE_COVER of that bay (during other actions, such as DOCK_ACTIONS_SECURE, it is rejected as busy), and DOCK_ACTIONS_PREPARE_RECOVERY from the task manager or from the bay's associated aircraft, which replaces a running DOCK_ACTIONS_RETURN_TO_IDLE (the cover reopens); the replaced action ends with MAV_RESULT_CANCELLED. Without command_opaque_id, a dock accepts at most one MAV_CMD_DO_DOCK in progress per sender, so that acknowledgements stay unambiguous.
    Nearby docks that share airspace take turns: a dock answers DOCK_ACTIONS_PREPARE_LAUNCH and DOCK_ACTIONS_PREPARE_RECOVERY with MAV_RESULT_TEMPORARILY_REJECTED and DOCK_ACTION_ERROR_BUSY while another bay holds the turn, and ends a running preparation the same way when it yields.
  </description>
  <param index="1" label="Bay" minValue="0" increment="1">Bay (DOCK_STATUS.bay_id). 0: the only bay of a single-bay dock, or all bays for DOCK_ACTIONS_STOP_MOTION; any other use of 0 is rejected with MAV_RESULT_DENIED (DOCK_ACTION_ERROR_UNSUPPORTED).</param>
  <param index="2" label="Action" enum="DOCK_ACTIONS">Action to perform.</param>
  <param index="3" label="Aircraft" minValue="0" maxValue="255" increment="1">With DOCK_ACTIONS_ASSIGN or DOCK_ACTIONS_PREPARE_RECOVERY: system ID of the aircraft the bay is to receive. 0: the aircraft already assigned to the bay. The bay reports it in DOCK_STATUS.aircraft_system_id and accepts DOCK_ACTIONS_PREPARE_RECOVERY from it.</param>
</entry>
```

```xml
<enum name="DOCK_ACTIONS">
  <wip since="2026-12"/>
  <!-- This enum is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Actions for MAV_CMD_DO_DOCK. Composite actions (PREPARE_LAUNCH, PREPARE_RECOVERY, SECURE, RETURN_TO_IDLE) run the dock's own sequence, including its interlocks. Extensions use values 128 to 191 (other dialects) and 192 to 254 (private); a dock rejects an action it does not know with MAV_RESULT_DENIED (DOCK_ACTION_ERROR_UNSUPPORTED), as any unsupported action.</description>
  <entry value="0" name="DOCK_ACTIONS_NONE">
    <description>No action. Rejected with MAV_RESULT_DENIED.</description>
  </entry>
  <entry value="1" name="DOCK_ACTIONS_OPEN_COVER">
    <description>Open the cover.</description>
  </entry>
  <entry value="2" name="DOCK_ACTIONS_CLOSE_COVER">
    <description>Close the cover.</description>
  </entry>
  <entry value="3" name="DOCK_ACTIONS_PREPARE_LAUNCH">
    <description>Prepare for launch, ending in DOCK_STATE_READY_FOR_LAUNCH. Where nearby docks take turns, rejected with MAV_RESULT_TEMPORARILY_REJECTED and DOCK_ACTION_ERROR_BUSY while another bay holds the turn.</description>
  </entry>
  <entry value="4" name="DOCK_ACTIONS_PREPARE_RECOVERY">
    <description>Prepare to receive an aircraft, ending in DOCK_STATE_READY_FOR_RECOVERY. Where nearby docks take turns, a request made before the bay is due stays in progress while the bay stays idle, and the dock repeats MAV_RESULT_IN_PROGRESS about once per second. It ends with MAV_RESULT_TEMPORARILY_REJECTED and DOCK_ACTION_ERROR_BUSY if the bay may not take the turn when it is due, or yields it.</description>
  </entry>
  <entry value="5" name="DOCK_ACTIONS_SECURE">
    <description>Secure the aircraft on the pad and close the cover, ending in DOCK_STATE_IDLE with the aircraft secured.</description>
  </entry>
  <entry value="6" name="DOCK_ACTIONS_RETURN_TO_IDLE">
    <description>Abandon a preparation for launch or recovery and return to DOCK_STATE_IDLE with the cover closed (if the bay has one). An aircraft on the pad is secured first, as with DOCK_ACTIONS_SECURE; otherwise the bay reports DOCK_STATE_IDLE at once, with cover_state CLOSING until the cover is closed, and the action completes when it is. Replaces a running DOCK_ACTIONS_PREPARE_LAUNCH, DOCK_ACTIONS_PREPARE_RECOVERY, DOCK_ACTIONS_OPEN_COVER or DOCK_ACTIONS_CLOSE_COVER; during other actions it is rejected as busy (DOCK_ACTION_ERROR_BUSY). A DOCK_ACTIONS_PREPARE_RECOVERY from the task manager, or from the aircraft associated with the bay, replaces it, and the cover reopens. Rejected with DOCK_ACTION_ERROR_EMERGENCY_STOP while an emergency stop is engaged.</description>
  </entry>
  <entry value="7" name="DOCK_ACTIONS_START_CHARGING">
    <description>Start charging the aircraft battery.</description>
  </entry>
  <entry value="8" name="DOCK_ACTIONS_STOP_CHARGING">
    <description>Stop charging the aircraft battery.</description>
  </entry>
  <entry value="9" name="DOCK_ACTIONS_SWAP_BATTERY">
    <description>Exchange the aircraft battery.</description>
  </entry>
  <entry value="10" name="DOCK_ACTIONS_AIRCRAFT_POWER_ON">
    <description>Switch the aircraft on.</description>
  </entry>
  <entry value="11" name="DOCK_ACTIONS_AIRCRAFT_POWER_OFF">
    <description>Switch the aircraft off. Accepted only with current evidence that the aircraft is disarmed; otherwise rejected with DOCK_ACTION_ERROR_AIRCRAFT_ARMED.</description>
  </entry>
  <entry value="12" name="DOCK_ACTIONS_STOP_MOTION">
    <description>Stop all dock mechanisms immediately and engage the emergency stop. Always accepted, including when out of service or under local control. The stop stays engaged until DOCK_ACTIONS_RESET_STOP.</description>
  </entry>
  <entry value="13" name="DOCK_ACTIONS_RESET_STOP">
    <description>Reset an emergency stop engaged with DOCK_ACTIONS_STOP_MOTION. Moves nothing: the bay stays as it is until a new action is sent. Rejected with DOCK_ACTION_ERROR_LOCAL_CONTROL while a stop engaged at the site is active.</description>
  </entry>
  <entry value="14" name="DOCK_ACTIONS_ASSIGN">
    <description>Assign the bay to the aircraft in param 3 for its recovery, without moving anything. Rejected with DOCK_ACTION_ERROR_AIRCRAFT_PRESENT while another aircraft is in the bay. A bay assigned to an aircraft that is airborne and expected back is reassigned only by its task manager, after it has given that aircraft another bay.</description>
  </entry>
</enum>
<enum name="DOCK_ACTION_ERROR">
  <wip since="2026-12"/>
  <!-- This enum is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Reason a MAV_CMD_DO_DOCK action was refused or failed, reported in COMMAND_ACK.result_param2. Extensions use values 128 to 191 (other dialects) and 192 to 254 (private); a receiver treats a value it does not know as a failure without a specific reason.</description>
  <entry value="0" name="DOCK_ACTION_ERROR_UNKNOWN">
    <description>Unknown or not given.</description>
  </entry>
  <entry value="1" name="DOCK_ACTION_ERROR_UNSUPPORTED">
    <description>The action or bay is not supported.</description>
  </entry>
  <entry value="2" name="DOCK_ACTION_ERROR_BUSY">
    <description>Another action is in progress on the bay, or a nearby dock that shares the airspace holds the turn.</description>
  </entry>
  <entry value="3" name="DOCK_ACTION_ERROR_AIRCRAFT_PRESENT">
    <description>An aircraft in the bay prevents the action.</description>
  </entry>
  <entry value="4" name="DOCK_ACTION_ERROR_AIRCRAFT_ABSENT">
    <description>The action needs an aircraft in the bay.</description>
  </entry>
  <entry value="5" name="DOCK_ACTION_ERROR_AIRCRAFT_ARMED">
    <description>The aircraft is armed, its motors are running, or its armed state is not known.</description>
  </entry>
  <entry value="6" name="DOCK_ACTION_ERROR_OBSTRUCTION">
    <description>The pad or the cover path is obstructed.</description>
  </entry>
  <entry value="7" name="DOCK_ACTION_ERROR_WEATHER">
    <description>Weather conditions are outside the dock's operating limits.</description>
  </entry>
  <entry value="8" name="DOCK_ACTION_ERROR_FAULT">
    <description>A dock fault prevents the action.</description>
  </entry>
  <entry value="9" name="DOCK_ACTION_ERROR_OUT_OF_SERVICE">
    <description>The dock is out of service.</description>
  </entry>
  <entry value="10" name="DOCK_ACTION_ERROR_LOCAL_CONTROL">
    <description>The dock is under local control at the site.</description>
  </entry>
  <entry value="11" name="DOCK_ACTION_ERROR_EMERGENCY_STOP">
    <description>An emergency stop is engaged (DOCK_FAULT_FLAGS_EMERGENCY_STOP or DOCK_FAULT_FLAGS_EMERGENCY_STOP_LOCAL).</description>
  </entry>
</enum>
```

Behavior:

- The command is long running. While the action runs, the dock answers `MAV_RESULT_IN_PROGRESS` with progress. It then answers `MAV_RESULT_ACCEPTED` when the state is reached, or `MAV_RESULT_FAILED` with a `DOCK_ACTION_ERROR` reason. A refusal before the action starts gives a reason in `COMMAND_ACK.result_param2`, with one of these results:
  - `MAV_RESULT_DENIED` for an unsupported action or bay;
  - `MAV_RESULT_TEMPORARILY_REJECTED` for a condition that clears by waiting (busy, weather, an obstruction, an aircraft that is armed or present);
  - `MAV_RESULT_FAILED` for a condition that needs action first (a fault, out of service, local control, an emergency stop, no aircraft).
- Resending the action that is already running returns `MAV_RESULT_IN_PROGRESS` and does not restart it. An action whose end state is already reached returns `MAV_RESULT_ACCEPTED` at once. A repeat after a lost acknowledgement is therefore harmless. With `command_opaque_id` ([mavlink/mavlink#2458](https://github.com/mavlink/mavlink/pull/2458)) the dock can tell a resend from a new command; without it, the rule above makes resends harmless. Without `command_opaque_id`, a dock accepts at most one `MAV_CMD_DO_DOCK` in progress per sender, so that acknowledgements stay unambiguous.
- Actions are per bay. Another action on the same bay while one runs is rejected as busy. The exceptions are these actions, which replace a running action on that bay only and end it with `MAV_RESULT_CANCELLED`:
  - `DOCK_ACTIONS_STOP_MOTION` replaces any running action of the bay.
  - `DOCK_ACTIONS_RETURN_TO_IDLE` replaces a running `DOCK_ACTIONS_PREPARE_LAUNCH`, `DOCK_ACTIONS_PREPARE_RECOVERY`, `DOCK_ACTIONS_OPEN_COVER` or `DOCK_ACTIONS_CLOSE_COVER`. During other actions, such as `DOCK_ACTIONS_SECURE`, it is rejected as busy.
  - `DOCK_ACTIONS_PREPARE_RECOVERY` from the task manager, or from the aircraft associated with the bay, replaces a running `DOCK_ACTIONS_RETURN_TO_IDLE`. The cover reopens, so that an aircraft that must come straight back can land.
- After `DOCK_ACTIONS_RETURN_TO_IDLE`, an aircraft on the pad is secured first, as with `DOCK_ACTIONS_SECURE`. Otherwise the bay reports `DOCK_STATE_IDLE` at once, with `DOCK_COVER_STATE_CLOSING` until the cover is closed. The action completes when the cover is closed.
- `DOCK_ACTIONS_STOP_MOTION` is always accepted, including out of service and under local control, and engages the emergency stop. A stop engaged at the site (button or local panel, `DOCK_FAULT_FLAGS_EMERGENCY_STOP_LOCAL`) is reset only at the site. A stop engaged with `DOCK_ACTIONS_STOP_MOTION` is reset only with `DOCK_ACTIONS_RESET_STOP`, which moves nothing. While a stop is engaged, every other action is rejected with `DOCK_ACTION_ERROR_EMERGENCY_STOP`.
- Interlocks belong to the dock. For example, the cover does not close while an aircraft that is not secured is on the pad or one is landing. Nor does the cover open beyond the dock's wind limit (`DOCK_INFO.max_wind_speed`).
- The dock moves the aircraft, switches it off or closes the cover over it only with current evidence that it is disarmed. Current evidence is either a `HEARTBEAT` from the aircraft without `MAV_MODE_FLAG_SAFETY_ARMED` within a configured time, or the dock's own sensing that motor power is off. The configured time is, for example, three heartbeat periods. An unknown armed state counts as armed.
- The dock accepts actions from its configured controllers. These are the task manager and the remote pilot stations of the aircraft it holds or expects. For `DOCK_ACTIONS_PREPARE_RECOVERY`, they also include the aircraft associated with the bay (2.5). Where the dock implements control status it rejects others with `MAV_RESULT_NOT_IN_CONTROL`. Commands must be addressed to the dock: a `MAV_CMD_DO_DOCK` with target system or component 0 is ignored, except `DOCK_ACTIONS_STOP_MOTION`.
- If a dock reaches `DOCK_STATE_READY_FOR_LAUNCH` and sees no takeoff within a configured time, or loses its controllers, it returns to `DOCK_STATE_IDLE` on its own. It first secures the aircraft again, with current evidence that it is disarmed.
- If a dock reaches `DOCK_STATE_READY_FOR_RECOVERY` and sees no landing within a configured time, or loses its controllers, it returns to `DOCK_STATE_IDLE` on its own. It stays ready while an aircraft that has landed is on the pad and not yet secured. Where nearby docks take turns, it releases the turn once that aircraft has disarmed. In that case, without its task manager, it also secures the aircraft on its own (2.5).
- A dock that is ready for recovery also stays ready while an aircraft of the bay is airborne and expected back. This does not apply while a nearby dock that shares its airspace waits for the turn (2.5).

The action results are reported in `COMMAND_ACK.result_param2`, as other commands do. Like `MAV_ARM_AUTH_DENIED_REASON`, `DOCK_ACTION_ERROR` is not referenced by a field and is added to the consistency-check allowlist.

### 2.4 Launch and recovery

```mermaid
sequenceDiagram
  participant TM as Task manager
  participant DK as Dock
  participant AC as Aircraft
  TM->>DK: MAV_CMD_DO_DOCK (PREPARE_LAUNCH)
  DK-->>TM: COMMAND_ACK (IN_PROGRESS, progress)
  DK-->>TM: DOCK_STATUS (PREPARING_LAUNCH, cover OPENING, charge NOT_CHARGING)
  DK-->>TM: COMMAND_ACK (ACCEPTED)
  DK-->>TM: DOCK_STATUS (READY_FOR_LAUNCH, cover OPEN, AIRCRAFT_POWERED)
  TM->>AC: arm and take off (standard mode or MAV_CMD_NAV_TAKEOFF)
  AC-->>TM: HEARTBEAT (armed), EXTENDED_SYS_STATE (in air)
  DK-->>TM: DOCK_STATUS (aircraft ABSENT)
  TM->>DK: MAV_CMD_DO_DOCK (RETURN_TO_IDLE)
  DK-->>TM: DOCK_STATUS (IDLE, cover CLOSING, then CLOSED)
  DK-->>TM: COMMAND_ACK (ACCEPTED)
  Note over TM,AC: The aircraft flies the task
  TM->>DK: MAV_CMD_DO_DOCK (PREPARE_RECOVERY)
  DK-->>TM: DOCK_STATUS (PREPARING_RECOVERY, cover OPENING)
  DK-->>TM: COMMAND_ACK (ACCEPTED)
  DK-->>TM: DOCK_STATUS (READY_FOR_RECOVERY, cover OPEN, LANDING_AID_ACTIVE)
  TM->>AC: return and precision land
  AC-->>TM: EXTENDED_SYS_STATE (on ground), HEARTBEAT (disarmed)
  DK-->>TM: DOCK_STATUS (aircraft PRESENT)
  TM->>DK: MAV_CMD_DO_DOCK (SECURE)
  DK-->>TM: DOCK_STATUS (SECURING, then IDLE, aircraft SECURED, CHARGING)
  DK-->>TM: COMMAND_ACK (ACCEPTED)
```

The dock closes after takeoff to protect the bay in bad weather, and opens again when the aircraft returns. A manager starts `DOCK_ACTIONS_PREPARE_RECOVERY` early enough for the dock to be ready before the aircraft arrives. The manager knows the time from the aircraft's distance and speed. If the dock cannot become ready, the manager diverts the aircraft to an alternate (a rally point or another dock). It does so before the aircraft runs short of energy.

Where bays of one dock, or nearby docks, share airspace, the manager launches and recovers one aircraft at a time. It holds the others clear until the bay and the approach are free (3.13).

Nearby docks that share airspace but are served by different managers take turns at all times, by the rule of 2.5. A dock does not start `DOCK_ACTIONS_PREPARE_LAUNCH` or `DOCK_ACTIONS_PREPARE_RECOVERY` while a nearby bay holds the turn, or is treated as holding it. The exception is a dock that may take the turn (2.5). Otherwise the dock refuses such a launch with `MAV_RESULT_TEMPORARILY_REJECTED` and `DOCK_ACTION_ERROR_BUSY`, and handles such a recovery as 2.5 describes.

Figure 10 draws this sequence with the dock's state and cover at each step, and the recovery without a link described in 2.5.

<p align="center">
  <img src="0021-drone-as-first-responder/launch.svg" alt="A sequence diagram with three lanes: the task manager, the dock and the aircraft. The dock's lifeline is colored by its DOCK_STATE: indigo for IDLE, amber while it prepares or secures, green when it is ready. Small drawings beside it show the bay as each DOCK_STATUS reports it. Launch: 1, the task manager sends MAV_CMD_DO_DOCK with PREPARE_LAUNCH; 2, the dock answers COMMAND_ACK IN_PROGRESS with progress; 3, DOCK_STATUS PREPARING_LAUNCH, cover OPENING, charge NOT_CHARGING; 4, COMMAND_ACK ACCEPTED; 5, DOCK_STATUS READY_FOR_LAUNCH, cover OPEN, AIRCRAFT_POWERED; 6, the task manager arms the aircraft and takes off with MAV_STANDARD_MODE_TAKEOFF or MAV_CMD_NAV_TAKEOFF; 7, the aircraft reports HEARTBEAT armed and EXTENDED_SYS_STATE in air; 8, DOCK_STATUS aircraft ABSENT; 9, MAV_CMD_DO_DOCK RETURN_TO_IDLE; 10, DOCK_STATUS IDLE, cover CLOSED, which protects the bay in bad weather. The aircraft's lifeline shows it in the bay, in the air and on the pad. The aircraft flies the task. Recovery: 11, MAV_CMD_DO_DOCK PREPARE_RECOVERY, started early enough for the dock to be ready before the aircraft arrives; 12, DOCK_STATUS READY_FOR_RECOVERY and LANDING_AID_ACTIVE; 13, the task manager has the aircraft return and precision land, with the modes and commands of section 1.4; 14, EXTENDED_SYS_STATE on ground and HEARTBEAT disarmed; 15, DOCK_STATUS aircraft PRESENT; 16, MAV_CMD_DO_DOCK SECURE; 17, DOCK_STATUS SECURING, then IDLE with the aircraft SECURED and CHARGING. If the dock cannot become ready, the manager diverts the aircraft to a rally point or another dock before it runs short of energy. A framed alternative shows recovery without a link: the link between the remote operations side and the unit drops; the aircraft returns under its own lost-link failsafe; as the return starts, its flight controller or onboard task manager sends MAV_CMD_DO_DOCK PREPARE_RECOVERY to the dock, or the dock prepares on its own when it sees its aircraft return in HEARTBEAT and position on the local link; the dock reports DOCK_STATUS READY_FOR_RECOVERY with the cover OPEN over any path; the aircraft lands in the bay only after a recent such report, and otherwise holds and then lands at an alternate; a dock that cannot open keeps reporting that. The check runs in the flight stack or in an onboard component (companion computer or onboard task manager) that can command a hold or a diversion without a ground link; without either, the return and lost-link landing site must not be a covered dock bay (a rally point beside it serves), and the manager reports TASK_READINESS_FLAGS_RECOVERY_SITE as a warning.">
</p>

<p align="center"><em>Figure 10. Launch and recovery of a docked aircraft (2.4), and recovery when the link to the unit is lost (2.5). Enum prefixes are omitted.</em></p>

### 2.5 Recovery without a link

When the link between the remote operations side and the unit drops, the aircraft returns under its own lost-link failsafe. Its dock must still be able to receive it. A dock must therefore be able to prepare for the recovery of the aircraft associated with its bays without its task manager or ground station.

An aircraft is associated with the bay that holds it, or that its manager has assigned to it for recovery (`DOCK_ACTIONS_ASSIGN`, reported in `DOCK_STATUS.aircraft_system_id`). An aircraft can have a recovery dock other than the one it launched from. Before it leaves for that dock, its manager assigns it a bay there and makes that dock its return destination (3.3). A manager never assigns a bay assigned to another aircraft still away, until it has assigned that aircraft another bay and set its return point.

The dock:

- accepts `MAV_CMD_DO_DOCK` with `DOCK_ACTIONS_PREPARE_RECOVERY` from the aircraft associated with the bay. The command is sent by the flight controller or by an onboard task manager when the aircraft starts its return.
- may also prepare on its own when it sees that aircraft returning on the local link (for example from `HEARTBEAT` and position).
- where its bays, or the bays of nearby docks, share airspace, takes turns with them (below) when it prepares without its task manager. When the nearby docks are served by different managers, it takes turns with them at all times (2.4).

#### Taking turns

Bays that share airspace take turns, whether they belong to one dock or to nearby docks. The site configures which docks share airspace. Each dock listens to the others' `DOCK_STATUS` on the site's local link. At most one bay among them is ready for a launch or a landing, or has its approach in use, at a time.

A bay holds the turn while it is preparing or ready for a launch or a recovery. After that, it holds the turn while its approach is in use. During a handover, the bay that takes the turn may prepare while the bay that held it releases it (below).

A bay whose aircraft has landed on the pad and disarmed is no longer ready for a landing and releases the turn. It then reports `recovery_margin` as unknown (`INT16_MAX`) and clears `DOCK_STATUS_FLAGS_RECOVERY_URGENT`. However, it stays in `DOCK_STATE_READY_FOR_RECOVERY` until the aircraft is secured (2.3). Without its task manager, the dock then secures the aircraft on its own, with current evidence that it is disarmed (2.3).

Other docks treat a bay as having released the turn when all of these hold:

- it is in `DOCK_STATE_READY_FOR_RECOVERY`,
- its `aircraft_state` is `DOCK_AIRCRAFT_STATE_PRESENT`,
- its `recovery_margin` is `INT16_MAX`, and
- its approach is not in use.

#### The approach area

A bay's approach area is the volume around it that its aircraft use for takeoff and the final approach, configured for the site. Holding points lie outside every approach area of the nearby docks.

The bay sets `DOCK_STATUS_FLAGS_APPROACH_IN_USE` during two intervals:

| From when | Until |
|---|---|
| its aircraft arms on the pad while the bay holds the turn | the aircraft has left the approach area, or has disarmed on the pad |
| its aircraft enters the approach area to land | the aircraft is on the pad, or has left the area again |

The flag also clears when either of these is true:

- the dock has had no position from the aircraft for longer than a takeoff or an approach can take (a configured time), or
- the aircraft reports itself landed (`EXTENDED_SYS_STATE.landed_state`) and disarmed anywhere.

The bay then falls back to the no-landing timeout (below).

A launch commits only when its aircraft arms on the pad while its bay holds the turn. A yielding bay counts as holding the turn for this rule, until it has left the ready state. If the aircraft arms while its dock is yielding, the launch has committed and the dock stops yielding. This is because a dock never moves or covers an armed aircraft (2.3). A landing commits when its aircraft enters the approach area after seeing the bay ready.

After a commitment nothing preempts the bay, urgent aircraft included. Aborting a takeoff or a final approach inside the shared airspace would create the conflict that the turn prevents. The commitment also lasts well under a minute. An aircraft that cannot wait that long lands under its failsafe.

A bay that takes the turn reports itself ready only after both of these hold:

- the bay that held the turn has released it, and
- that bay's approach is not in use.

The holder releases the turn when it has left the preparing and ready states. It also releases it when its aircraft has landed on the pad and disarmed (above). Since an aircraft lands only after seeing its bay ready, no landing starts while another approach is in use. An aircraft that arms in a bay that does not hold the turn does not commit it.

While a nearby bay reports `DOCK_STATUS_FLAGS_APPROACH_IN_USE`, a bay that is ready for launch reports `DOCK_STATE_PREPARING_LAUNCH`. A task manager starts a takeoff only from `DOCK_STATE_READY_FOR_LAUNCH`, and a remote pilot station warns the pilot before a takeoff from any other state.

As a second guard, a task manager commands takeoff only while its bay holds the turn and no nearby bay reports the flag. If two bays still report the flag at once, the aircraft on the pad waits. It does not take off until the other approach is no longer in use.

#### Which bay takes the turn

A dock that takes turns starts to prepare a recovery no earlier than its preparation time before its aircraft is expected at the bay. It estimates the arrival from the aircraft's distance at its configured return speed, using the aircraft's position on the local link (`GLOBAL_POSITION_INT`). An earlier `DOCK_ACTIONS_PREPARE_RECOVERY` stays in progress (`MAV_RESULT_IN_PROGRESS`) while the bay stays in `DOCK_STATE_IDLE`. The dock repeats `MAV_RESULT_IN_PROGRESS` about once per second while it waits.

If the turn is not free when the preparation is due, and the dock may not take it (below):

- the dock ends the command with `MAV_RESULT_TEMPORARILY_REJECTED` and `DOCK_ACTION_ERROR_BUSY`, and
- the aircraft then holds at its holding point and repeats its request.

An aircraft that is still far thus does not hold up one that is already near.

Every dock ranks the bays by the values they publish in `DOCK_STATUS`, and its own bay by the values it would publish. The ranking follows this strict order:

1. a bay whose approach is in use comes first, and never yields (if two do, the aircraft on the pad waits, above);
2. then a recovery before a launch;
3. among recoveries, an urgent aircraft (`DOCK_STATUS_FLAGS_RECOVERY_URGENT`) before one that is not;
4. then the smaller `recovery_margin`, with an unknown margin (`INT16_MAX`) last;
5. then the lower `aircraft_system_id`, for equal values only.

Among launches, the bay that took the turn first keeps it, and two that start together go by the lower aircraft system ID.

An aircraft is urgent when it reports a critical or emergency battery (`BATTERY_STATUS.charge_state` `MAV_BATTERY_CHARGE_STATE_CRITICAL` or `MAV_BATTERY_CHARGE_STATE_EMERGENCY`), or `MAV_STATE_EMERGENCY` in its `HEARTBEAT`. The bay that prepares for it, or is ready for it, sets `DOCK_STATUS_FLAGS_RECOVERY_URGENT`. A failsafe return (`MAV_STATE_CRITICAL`) alone is not urgent. Several urgent aircraft are ordered by margin, then by system ID.

A bay's `recovery_margin` is the flight time its aircraft will have left above its reserve when it reaches the bay. It is the aircraft's remaining flight time, minus its time to reach the bay, minus its reserve:

- The remaining flight time is `BATTERY_STATUS.time_remaining`. A value of 0 there means not provided, and the dock then uses its own estimate for that aircraft, if it has one.
- The time to reach the bay is taken at the aircraft's configured return speed, not its current ground speed.
- The reserve is the flight time the aircraft needs to reach its alternate and land there, configured per aircraft.

A deployment configures each dock with the return speed and reserve of every aircraft that may land there. Without them the dock reports that aircraft's margin as unknown. Without a remaining flight time, the margin is unknown.

A holding aircraft's margin falls by 1 s each second, so its rank rises by itself. At a margin of 0, it lands at its alternate under its failsafe configuration.

A dock that starts to prepare while another bay holds the turn (the challenger) does so only when both of these hold:

- that bay's approach is not in use, and
- its own aircraft ranks before that bay's aircraft.

Between two recoveries that are both urgent, or both not urgent, the challenger's own margin must also be smaller by more than a configured tolerance. The tolerance is, for example, 60 s. This hysteresis is the challenger's own choice and needs no agreement between docks.

Swaps cannot recur quickly. After a swap, the aircraft that yielded must lose more than twice the tolerance of margin before it can take the turn back. By then the other aircraft has normally committed.

A bay that holds the turn yields when it sees a bay that ranks before it also holding the turn. It stops and returns to idle. It ends its running preparation with `MAV_RESULT_TEMPORARILY_REJECTED` and `DOCK_ACTION_ERROR_BUSY`. It prepares again when the command is repeated, for a recovery when its aircraft repeats its request.

An aircraft whose bay was already ready sees the bay leave `DOCK_STATE_READY_FOR_RECOVERY`, and holds at its own point. When two bays start at once, the one that ranks after the other yields in the same way.

While a nearby dock waits for the turn, a bay that is ready for recovery, with its approach not in use, returns to idle after a configured time without a landing (2.3). It does so even with its aircraft expected back. It prepares again when that aircraft repeats its request.

An aircraft in `MAV_STATE_EMERGENCY` may be unable to land in the bay. Holding the turn for it still keeps the others clear until this timeout releases the turn, also after the aircraft has entered the approach area (above).

#### Silent neighbors and fixed turns

A dock can stop hearing a nearby dock that shares its airspace. After 3 s of silence (three of its 1 Hz status periods), it treats that dock as holding the turn with its approach in use. This holds for launches and recoveries alike, until the nearby dock is heard again.

The dock sets `DOCK_STATUS_FLAGS_NEARBY_NOT_HEARD` and sends the nearby dock not heard event with the silent dock's system ID (3.14). From that flag, its task manager, while connected, reports `TASK_READINESS_FLAGS_DOCK` in `TASK_MANAGER_STATUS.warnings`, or in `blockers` when no bay of the unit can launch. An operator who confirms that the nearby dock is not operating removes it from the dock's sequencing in its configuration. It is included again as soon as it is heard.

A site may instead configure fixed turns, which need no link between the docks. Each dock may then take the turn only in its own configured time slots, from a common clock. Fixed turns do not apply the order. An urgent aircraft that cannot wait for its dock's slot lands at its alternate.

While one task manager serves all the nearby docks and is connected, it sequences launches and landings itself (3.13), and these fields only inform it.

#### The aircraft's check before landing

The aircraft lands in a dock only after it has seen, in a recent `DOCK_STATUS` received over any path:

- that bay in `DOCK_STATE_READY_FOR_RECOVERY`, and
- for docks that have a cover, the cover open.

Otherwise it holds and then lands at an alternate under its failsafe configuration. A dock that cannot open keeps reporting that.

A deployment must provide this check on the aircraft, in one of these ways:

- the flight stack checks `DOCK_STATUS`, or
- an onboard component (a companion computer or an onboard task manager) checks it and can command a hold or a diversion without a ground link.

Without either, the aircraft's return and lost-link landing site must not be a covered dock bay (a rally point beside the dock serves). In that case the manager also reports `TASK_READINESS_FLAGS_RECOVERY_SITE` as a warning (see Unresolved Questions).

### 2.6 Charging and arming

A dock stops charging, and reports `DOCK_CHARGE_STATE_NOT_CHARGING` or `DOCK_CHARGE_STATE_CHARGED`, before its aircraft arms. While an aircraft is armed, its battery must not report `MAV_BATTERY_CHARGE_STATE_CHARGING`, and its low-battery failsafes must be valid from takeoff. PX4 fixed one such case. There, an aircraft that armed while still charging on a dock never got a low battery failsafe for the whole flight ([PX4-Autopilot#29012](https://github.com/PX4/PX4-Autopilot/pull/29012)).

### 2.7 Ground weather

Docks and launch sites usually have weather sensors, and the remote pilot checks weather before each launch. `GROUND_WEATHER` carries a ground station's observations. It is generic: any ground weather station can use it. A dock sets `DOCK_CAP_FLAGS_WEATHER` when it publishes it. Fields a station does not measure take their invalid value.

```xml
<message id="522" name="GROUND_WEATHER">
  <wip since="2026-12"/>
  <!-- This message is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Weather observed by a ground weather station, for example the sensors of a dock or launch site. Broadcast by the station at 0.2 Hz to 1 Hz and on a change of precipitation_type or flags. Fields the station does not measure are set to their invalid value.</description>
  <field type="uint64_t" name="time_usec" units="us">Timestamp (UNIX Epoch time or time since system boot) of the observation.</field>
  <field type="float" name="wind_speed" units="m/s" invalid="NaN">Mean wind speed over the station's averaging period (typically 2 or 10 minutes).</field>
  <field type="float" name="wind_gust" units="m/s" invalid="NaN">Peak short-period wind speed over the station's gust period (typically the last 10 minutes).</field>
  <field type="float" name="wind_direction" units="deg" invalid="NaN">Direction the wind is blowing from, clockwise from true north [0, 360).</field>
  <field type="float" name="pressure" units="hPa" invalid="NaN">Station air pressure.</field>
  <field type="float" name="precipitation_rate" units="mm/h" invalid="NaN">Precipitation rate.</field>
  <field type="float" name="visibility" units="m" invalid="NaN">Horizontal visibility.</field>
  <field type="float" name="cloud_base" units="m" invalid="NaN">Height of the lowest cloud base above the station.</field>
  <field type="int16_t" name="temperature" units="cdegC" invalid="INT16_MAX">Outside air temperature.</field>
  <field type="uint16_t" name="humidity" units="c%" invalid="UINT16_MAX">Outside relative humidity.</field>
  <field type="uint16_t" name="wind_averaging_period" units="s" invalid="0">Averaging period of wind_speed. 0: unknown.</field>
  <field type="uint16_t" name="gust_period" units="s" invalid="0">Period over which wind_gust is the peak. 0: unknown.</field>
  <field type="uint8_t" name="id" instance="true">Station instance, for systems with more than one weather station.</field>
  <field type="uint8_t" name="precipitation_type" enum="GROUND_WEATHER_PRECIPITATION">Precipitation type.</field>
  <field type="uint8_t" name="flags" enum="GROUND_WEATHER_FLAGS">Weather hazards detected.</field>
</message>
```

```xml
<enum name="GROUND_WEATHER_PRECIPITATION">
  <wip since="2026-12"/>
  <!-- This enum is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Type of precipitation observed by a ground weather station (GROUND_WEATHER.precipitation_type). Extensions use values 128 to 191 (other dialects) and 192 to 254 (private); a receiver treats a value it does not know as precipitation of an unknown type.</description>
  <entry value="0" name="GROUND_WEATHER_PRECIPITATION_UNKNOWN">
    <description>Unknown or not measured.</description>
  </entry>
  <entry value="1" name="GROUND_WEATHER_PRECIPITATION_NONE">
    <description>No precipitation.</description>
  </entry>
  <entry value="2" name="GROUND_WEATHER_PRECIPITATION_RAIN">
    <description>Rain or drizzle.</description>
  </entry>
  <entry value="3" name="GROUND_WEATHER_PRECIPITATION_SNOW">
    <description>Snow.</description>
  </entry>
  <entry value="4" name="GROUND_WEATHER_PRECIPITATION_HAIL">
    <description>Hail or ice pellets.</description>
  </entry>
  <entry value="5" name="GROUND_WEATHER_PRECIPITATION_MIXED">
    <description>Mixed or other precipitation.</description>
  </entry>
</enum>
<enum name="GROUND_WEATHER_FLAGS" bitmask="true">
  <wip since="2026-12"/>
  <!-- This enum is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Weather hazards detected by a ground weather station (GROUND_WEATHER.flags). Extensions use bit 6 (other dialects) and bit 7 (private); a receiver treats a bit it does not know as an adverse condition for launch decisions.</description>
  <entry value="1" name="GROUND_WEATHER_FLAGS_LIGHTNING">
    <description>Lightning detected within the station's detection range.</description>
  </entry>
  <entry value="2" name="GROUND_WEATHER_FLAGS_ICING">
    <description>Icing conditions detected.</description>
  </entry>
</enum>
```

Wind speed is the mean over the station's averaging period, and the gust is the peak over its gust period. These definitions follow the usual meteorological practice. Wind direction is where the wind comes from. Visibility and cloud base matter for operators whose weather minima are observed from the control station. A dock's sensors support that check without replacing it.

Figure 11 shows a dock's weather station with the instrument behind each `GROUND_WEATHER` field. It also shows an example reading in the message's units, and how the readings are used.

<p align="center">
  <img src="0021-drone-as-first-responder/weather.svg" alt="A dock on a roof with a weather mast, under an overcast sky with rain, and a thunderstorm in the distance whose lightning strike lies inside a dashed arc labeled detection range. Two arrows labeled wind blow from the east onto the wind vane and the mast. The closed dock holds an aircraft and is labeled Dock and DOCK_CAP_FLAGS_WEATHER. Each instrument has a card, joined to it by a thin line, that names it and gives the GROUND_WEATHER fields it measures with an example reading. Wind vane: wind_direction 80 deg, where the wind comes from, clockwise from true north, shown by an arrow on a compass with north up. Cup anemometer: wind_speed 7.2 m/s, mean over wind_averaging_period 120 s, and wind_gust 11.8 m/s, peak over gust_period 600 s. Radiation shield with its probe: temperature 1240 cdegC and humidity 8600 c%, in hundredths 12.40 degC and 86.00 percent. Icing detector: flags ICING, clear. Barometer, clock and plate, on the station's enclosure, a box with a barometer dial, a GNSS antenna on top and a plate reading id 1: pressure 1009.6 hPa, time_usec 1796312525000000 us, the UNIX time of the observation, and id 1, the station instance. Lightning detector: flags LIGHTNING, set. Present weather sensor: precipitation_type RAIN and visibility 6000 m; a line with an arrowhead at each end, labeled horizontal visibility, runs from the sensor to a building of the far skyline. Rain gauge, on the roof: precipitation_rate 2.4 mm/h. A ceilometer on the roof sends a beam up to the clouds; a line with an arrowhead at each end, labeled cloud base, runs from the roof to the dashed base of the clouds, and the Ceilometer card gives cloud_base 450 m, above the station. Below, beside the MAVLink logo: GROUND_WEATHER is broadcast on a change of precipitation_type or flags, and at 0.2 Hz to 1 Hz. Not measured: temperature INT16_MAX, humidity UINT16_MAX, precipitation_type UNKNOWN, both periods 0, every float field NaN. Four cards on how the readings are used, each with a section number and a small drawing. Remote pilot, section 2.7, with a laptop showing the QGroundControl logo as an example remote pilot station: checks the weather before each launch. Weather minima, section 2.7, with a person and a cloud: where they are observed from the control station, visibility and cloud base support that check without replacing it. Dock limits, section 2.3, with a closed dock: its cover does not open beyond its wind limit, given in DOCK_INFO max_wind_speed; a refused action reports DOCK_ACTION_ERROR_WEATHER. Unit readiness, section 3.12, with the task manager drawn as a processor chip: weather outside the unit's operating limits, among its blockers or warnings: TASK_READINESS_FLAGS_WEATHER.">
</p>

<p align="center"><em>Figure 11. A dock's weather station: each GROUND_WEATHER field with the instrument that measures it and an example reading, and how the readings are used. Enum prefixes are omitted. Logos name example implementations.</em></p>

### 2.8 Rates and bandwidth

`DOCK_STATUS` is 28 bytes of payload and is sent at 1 Hz per bay, plus on change. `GROUND_WEATHER` is 47 bytes at 0.2 Hz to 1 Hz. With the MAVLink 2 header, checksum and signature (25 bytes), a single-bay dock adds about 125 bytes per second at the periodic rates. Each change adds a report on top of that. `DOCK_INFO` is sent only on request.

On limited links a receiver lowers these rates with `MAV_CMD_SET_MESSAGE_INTERVAL`. Changes of dock state and faults are still sent at once (3.17).

Where nearby docks take turns, each dock keeps sending `DOCK_STATUS` at 1 Hz on the site's local link, whatever rate other links use. This is because its neighbors treat 3 s of silence as a held turn (2.5).

## Part 3: Remote tasking protocol

The remote tasking protocol lets a requester ask a task manager for a task, follow it, and end it. It gives the guarantees that a launch needs:

- a request can be resent safely;
- a stale request never launches;
- acceptance is never mistaken for takeoff;
- a requester that lost contact can find out what happened without risking a second aircraft.

### 3.1 Concepts

- A **task** is one request for one outcome, for example "go to this location and observe it". One task manager carries it out, with one aircraft or, when the request asks for it, with several at the same time (3.3). A task does not depend on the kind of aircraft: the manager flies it with the behavior its aircraft supports (1.4).
- An aircraft holds at most one accepted or active task at a time. The exception is a task that pre-empts its active task: it may be accepted while the aircraft still flies the old one (3.9).
- A **task manager** is a component that accepts tasks for a unit (one aircraft, with or without a dock) or for a fleet. It decides how to fly the task within its limits and drives the dock and the aircraft through their normal interfaces. A manager that serves more than one aircraft is a **fleet manager** (`TASK_MANAGER_CAP_FLAGS_FLEET`), wherever it runs. It can run on the controller of a dock that holds several aircraft, a site computer that serves several docks, or a provider's gateway.
- A manager advertises the role with `MAV_PROTOCOL_CAPABILITY_TASK_MANAGER` in `COMPONENT_INFORMATION_BASIC.capabilities` (`AUTOPILOT_VERSION.capabilities` when it runs in the flight controller). It can also be found by requesting `TASK_MANAGER_INFO`.
- Each aircraft is tasked by exactly one task manager at a time. Other managers that can reach the aircraft (for example a fleet gateway above an onboard manager) send their tasks to that manager as requesters. They never command the aircraft for tasks of their own. Several managers can work side by side or in a chain (see Arrangements of managers).
- A manager has found a **conflict** when it sees another manager report an aircraft that it commands itself, in `TASK_MANAGER_STATUS.aircraft_system_id` or in a `TASK_STATUS` report. A report of an ended assignment (`TASK_STATUS_FLAGS_ASSIGNMENT_ENDED`), or of a terminal task, is never a conflict. Two managers that form a chain for that aircraft are not in conflict either. That is because a chained manager reports the aircraft of its downstream tasks as its own assignments (see Arrangements of managers). The two managers form a chain for that aircraft in two cases:
  - the other manager is the requester of a task to which this manager has proposed or assigned that aircraft (open, or ended within the manager's `record_retention`);
  - this manager is the requester of such a task at the other manager.
- In a conflict, the manager sends the task manager conflict event (3.14) and reports the aircraft as not ready. A manager of one aircraft reports this with `TASK_READINESS_FLAGS_CONFIGURATION`. For a fleet, the aircraft no longer counts in `aircraft_ready`, and the blocker is set only when that holds back every aircraft. The manager declines new tasks for the aircraft until an operator resolves the conflict.
- The **requester** is the system that sent the task. The requester and the remote pilot in command can end the task.
- The **task key** is the requester's system ID, the requester's component ID and the task ID. A manager identifies a task only by its key.
- A **revision** is one version of a task's content. The first request is revision 1. An update is a higher revision under the same key.
- A **group** ties tasks of one requester together at one manager, which allocates aircraft to them jointly (3.3).
- A **unit** is one aircraft with its dock or launch site, and a **fleet** is the set of aircraft that one manager serves.
- An **assignment** is one period in which an aircraft is proposed for or assigned to a task. It lasts from the moment the manager proposes or assigns the aircraft until the assignment ends (3.4). Every assignment has its own report, and an aircraft that comes back to the task later gets a new assignment.
- An aircraft **serves** a task from its assignment until it starts to return or its assignment ends. Where its pilot must confirm it, the aircraft serves from that pilot's acceptance instead. A relief counts in place of the aircraft it replaces, and an aircraft under the remote pilot's direct control keeps serving (3.11). An aircraft waiting for its pilot does not serve the task and does not count toward `aircraft_min`. The manager proposes no more aircraft than `aircraft_max` allows.
- An aircraft is **on scene** in `TASK_PHASE_ON_SCENE` (3.4, rule 4). Continuous coverage keeps `aircraft_min` aircraft on scene without a gap (3.3).

```xml
<entry value="4194304" name="MAV_PROTOCOL_CAPABILITY_TASK_MANAGER">
  <wip since="2026-12"/>
  <!-- This entry is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Component implements the task manager role of the remote tasking protocol: it accepts TASK_REQUEST and publishes TASK_MANAGER_STATUS and TASK_STATUS. TASK_MANAGER_INFO can be requested.</description>
</entry>
```

### 3.2 Task identity and idempotency

The requester chooses the task ID, so that it knows the key before the manager answers. This also lets it resend the request without creating a second task.

- Task IDs are 1 to 16,777,215 (24 bits), so that commands can carry them exactly in float parameters. Message IDs are carried the same way in `MAV_CMD_REQUEST_MESSAGE` (up to 16,777,215), and so were mission item group IDs ([mavlink/mavlink#1687](https://github.com/mavlink/mavlink/pull/1687)). A requester must not reuse a task ID with the same manager within `TASK_MANAGER_INFO.record_retention` after the task ended. A persistent counter meets this requirement.
- The key does not need to be globally unique. Within a MAVLink network the requester's system and component IDs scope it. Records that leave the network add the manager's identity and the request time. If a bridge or gateway relays requests from several sources under one system and component ID, it allocates their task IDs from one shared counter. Alternatively, it gives each source its own component ID. The same task ID sent to two managers names two tasks.
- `TASK_REQUEST.fingerprint` identifies the content of a revision. Requesters set it to the CRC-32 (IEEE 802.3) of the `TASK_REQUEST` payload (all fields, in wire order, before truncation) computed with `fingerprint` set to 0. The manager treats it as opaque, stores it with the task and echoes it in `TASK_STATUS`.
- A manager keeps each task record at least until the task's `latest_start_usec` has passed (plus its clock uncertainty), and for `record_retention` after the task ended. So a late copy of a request always finds its record or its deadline already passed.
- A group ID follows the rules for task IDs. The requester chooses it, and the requester's system and component IDs scope it. The requester does not reuse it with the same manager within `record_retention` after the group's last task ended. Each task of a group keeps its own key.

A manager handles each `TASK_REQUEST` by its key and revision:

| Received | Manager action | Reply |
|---|---|---|
| New key | Validate and process (3.5) | `TASK_STATUS` for the new task |
| Same key, same revision, same fingerprint | Nothing (it is a resend) | Current `TASK_STATUS` |
| Same key, same revision, different fingerprint | Nothing: conflicting content never changes a task. Send a "task request conflict" event | Current `TASK_STATUS`, whose fingerprint shows the conflict to the requester |
| Same key, higher revision | Apply the update if the task is updatable (3.9) | `TASK_STATUS` with the revision now in force |
| Same key, lower revision | Nothing | Current `TASK_STATUS` |
| Key of a terminal task | Nothing: a task never restarts | The terminal `TASK_STATUS` |

The last row takes precedence: a request for a terminal task changes nothing, whatever its revision. Such a request with the same revision and a different fingerprint still sends the conflict event. A reply is the report of every assignment of the task that has not ended. When none remains, the reply is the report with the highest `aircraft_index` (3.4).

Figure 12 shows where the key, the revision and the fingerprint sit in a `TASK_REQUEST`, and what a manager does with each request it receives.

<p align="center">
  <img src="0021-drone-as-first-responder/identity.svg" alt="Two panels. The upper panel, headed by the MAVLink logo and titled What identifies a task, shows a TASK_REQUEST from the requester as it travels in a MAVLink 2 frame, a row of cells: start, length, incompat flags, compat flags, sequence, system ID, component ID, message ID 525, payload, checksum and signature. A gray bracket labeled MAVLink 2 header spans the cells from start to message ID 525, and within it an indigo bracket labeled sender: the requester spans system ID and component ID, which carry a key mark. The payload is enlarged into its fields, labeled 106 bytes, 28 fields, in wire order: latest_start_usec, task_id, fingerprint, required_features, preempt_task_id, group_id, latitude, longitude, altitude, target_radius, observation_altitude, standoff_distance, on_scene_duration, revision, flags, required_aircraft_caps, target_system, target_component, task_type, priority, origin, altitude_frame, recovery_system_id, aircraft_min, aircraft_max, launch_system_ids, group_size and reference. task_id carries a key mark, fingerprint a fingerprint mark and revision a mark of two pages; target_system and target_component have dashed outlines, which a key below the fields names the task manager's address. A bracket and an arrow take all the fields into a box, CRC-32, IEEE 802.3, with a fingerprint drawn in it, labeled the fingerprint, and a note says: The CRC covers all fields in wire order, before truncation, with fingerprint set to 0. Three cards explain the parts. Task key: a counter showing 00000042, and a key whose blade reads system ID, component ID and task ID; the requester picks the task ID, 1 to 16,777,215, and does not reuse it with a manager within record_retention after the task ended; group_id follows the same rules, and each task of a group keeps its own key. Revision: two pages, revision 1 behind revision 2; one version of a task's content: 1 for the first request; an update is a higher revision under the same key. Fingerprint: a large fingerprint; it identifies the content of a revision, and the manager treats it as opaque, stores it with the task and echoes it in TASK_STATUS. The lower panel, What a manager does with each request, is a table with the columns received; key, revision and fingerprint, each headed by its mark; manager action; and reply, TASK_STATUS. On the left, a box shows the request, an envelope with TASK_REQUEST, compared with (a magnifier) the manager's record (two pages of records), kept at least until the deadline, plus the clock's uncertainty, has passed, and for record_retention after the task ended. Arrows lead from the box to six rows, each starting with a drawing; a chip marked any means the value does not matter, and an equals sign means the same as in the record. Terminal task, a padlock, tagged takes precedence: the key of a terminal task (a padlock), any revision, any fingerprint; nothing, a task never restarts, and with the same revision and a different fingerprint the conflict event is still sent, marked with a bell; reply: the terminal one. New key, a page with a plus: key new, any revision, any fingerprint; validate and process (3.5); for the new task. Resend, an equals sign in a ring: the same key, revision and fingerprint; nothing (it is a resend); the current one. Conflict, two fingerprints, one of them red: the same key and revision, a different fingerprint (a red not-equal sign); nothing, conflicting content never changes a task, and a &quot;task request conflict&quot; event is sent, marked with a bell; the current one, whose fingerprint shows the conflict to the requester. Update, two pages and a pencil: the same key, a higher revision, any fingerprint; apply the update if the task is updatable (3.9); with the revision now in force. Lower revision, a page and a clock: the same key, a lower revision, any fingerprint; nothing; the current one. A note under the table: A reply is the report of every assignment of the task that has not ended or, when none remains, of its last assignment (3.4).">
</p>

<p align="center"><em>Figure 12. A task is identified only by its key: the requester's system and component IDs and the task ID it chose. The revision and the fingerprint tell the manager whether a request is a resend, an update or a conflict, and a request for a terminal task changes nothing.</em></p>

### 3.3 Requesting a task

```xml
<message id="525" name="TASK_REQUEST">
  <wip since="2026-12"/>
  <!-- This message is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Request a task from a task manager, or update one. Sent by the requester to the manager, which replies with the TASK_STATUS reports of the task key (sender system ID, sender component ID, task_id). The request states intent: the manager plans and flies the task with the flight stack's own modes and commands, within its limits, and keeps the authority of the remote pilot in command.
    Idempotent: a repeat with the same key, revision and fingerprint changes nothing and is answered with the current TASK_STATUS, so a requester resends until it receives a TASK_STATUS for the key whose revision and fingerprint match its request. The same key and revision with a different fingerprint is a conflict: the task is not changed. A higher revision updates the task where TASK_STATUS_FLAGS_UPDATABLE is set: every field except task_type, group_id, group_size and flags may change (for example a corrected location or a merged incident reference), TASK_REQUEST_FLAGS_CONTINUOUS may change too, and latest_start_usec may only be brought forward. An update the manager cannot apply in full is not applied, and the task keeps its revision. A lower revision changes nothing and is answered with the current TASK_STATUS.</description>
  <field type="uint64_t" name="latest_start_usec" units="us">UNIX Epoch time after which the manager must not start this task with any of its aircraft, for every attempt and not only the first: it commands no arming or takeoff for it, and starts flying no aircraft already in the air for it. The one exception is a relief for a TASK_STATE_ACTIVE task with TASK_REQUEST_FLAGS_CONTINUOUS, in place of an aircraft that has served the task on scene, and only if it can reach the scene before on_scene_duration ends. An aircraft that has not started by then ends its assignment with aircraft_reason TASK_REASON_DEADLINE. If the task has not started, it ends as TASK_STATE_EXPIRED; if it started but none of its aircraft left the ground, it ends as TASK_STATE_FAILED with TASK_REASON_DEADLINE. Must be set: a request with 0 is declined with TASK_REASON_INVALID. Planned tasks use a later deadline.</field>
  <field type="uint32_t" name="task_id" minValue="1" maxValue="16777215">Task ID chosen by the requester, unique per requester and manager for at least TASK_MANAGER_INFO.record_retention after the task ends. Values are limited to 24 bits so that commands can carry them exactly.</field>
  <field type="uint32_t" name="fingerprint">CRC-32 (IEEE 802.3) of this TASK_REQUEST payload, all fields in wire order before truncation, computed with fingerprint set to 0. Echoed in TASK_STATUS so that the requester can detect a conflicting request; the manager treats it as opaque.</field>
  <field type="uint32_t" name="required_features" enum="TASK_FEATURE_FLAGS">Optional fields that the manager must apply; the request is declined (TASK_REASON_UNSUPPORTED) if any is not supported.</field>
  <field type="uint32_t" name="preempt_task_id" invalid="0">With TASK_REQUEST_FLAGS_PREEMPT: task ID of the requester's active task whose aircraft flies this task. 0: the manager's only active task of this requester (not valid for a fleet manager), or no pre-emption.</field>
  <field type="uint32_t" name="group_id" invalid="0" maxValue="16777215">ID of a group of tasks that the manager coordinates, chosen by the requester with the rules for task IDs (1 to 16,777,215, not reused with the manager within TASK_MANAGER_INFO.record_retention after the group's last task ended). A group is identified by the requester's system and component IDs and this ID, at one manager. 0: not grouped.</field>
  <field type="int32_t" name="latitude" units="degE7" invalid="INT32_MAX">Latitude of the target (WGS84). INT32_MAX: no target, for a task type that does not use one.</field>
  <field type="int32_t" name="longitude" units="degE7" invalid="INT32_MAX">Longitude of the target (WGS84). INT32_MAX: no target, for a task type that does not use one.</field>
  <field type="float" name="altitude" units="m" invalid="NaN">Altitude of the target in altitude_frame. NaN: unknown (target at ground level).</field>
  <field type="float" name="target_radius" units="m" invalid="NaN">TASK_TYPE_OBSERVE_POINT: horizontal uncertainty of the target location (95% radius). TASK_TYPE_OBSERVE_AREA: radius of the area. NaN: unknown.</field>
  <field type="float" name="observation_altitude" units="m" invalid="NaN">Requested altitude above ground level at the target while on scene, within the manager's limits. Binding when TASK_FEATURE_FLAGS_OBSERVATION_ALTITUDE is in required_features: it then applies to every aircraft of the task, as one altitude above the ground level at the target over the whole scene, and a manager that cannot fly it, or hold its aircraft at it within the error that separates altitude layers, declines (TASK_REASON_AIRSPACE); otherwise the manager may lower it to keep its limits. NaN: manager default.</field>
  <field type="float" name="standoff_distance" units="m" invalid="NaN">Minimum horizontal distance to keep from the target while on scene. 0: overflight allowed. NaN: manager default.</field>
  <field type="uint16_t" name="on_scene_duration" units="s" invalid="0">Time the task stays on scene, counted from the arrival of its first aircraft; then its aircraft return (TASK_REASON_DURATION_ELAPSED). 0: until ended by MAV_CMD_TASK_CANCEL, or until its aircraft must return to keep their energy reserve and no relief takes over. Must not be 0 with TASK_REQUEST_FLAGS_CONTINUOUS.</field>
  <field type="uint16_t" name="revision" minValue="1">Revision of the request: 1 for the first, incremented for each update.</field>
  <field type="uint16_t" name="flags" enum="TASK_REQUEST_FLAGS">Request options.</field>
  <field type="uint16_t" name="required_aircraft_caps" enum="TASK_AIRCRAFT_CAP_FLAGS">Capabilities that every aircraft serving the task must have. 0: no requirement. A requirement that the manager does not know, or that none of its aircraft can meet, is declined with TASK_REASON_UNSUPPORTED; one it cannot meet now, with TASK_REASON_BUSY or the blocker that applies.</field>
  <field type="uint8_t" name="target_system">System ID of the task manager. Must not be 0: a manager ignores a TASK_REQUEST that is not addressed to its own system and component ID.</field>
  <field type="uint8_t" name="target_component">Component ID of the task manager. Must not be 0.</field>
  <field type="uint8_t" name="task_type" enum="TASK_TYPE">Task type.</field>
  <field type="uint8_t" name="priority" invalid="0">Priority: 1 is the highest. 0: not stated.</field>
  <field type="uint8_t" name="origin" enum="TASK_ORIGIN">Who originated the request, for records.</field>
  <field type="uint8_t" name="altitude_frame" enum="MAV_FRAME">Frame of altitude: MAV_FRAME_GLOBAL (above mean sea level) or MAV_FRAME_GLOBAL_TERRAIN_ALT (above terrain).</field>
  <field type="uint8_t" name="recovery_system_id" invalid="0">System ID of the dock to recover to, for every aircraft of the task. 0: the manager chooses, for each aircraft, a dock with a free bay (one that holds no aircraft and is not assigned to another aircraft that is away) or its default recovery site. Names docks only: other recovery sites are the aircraft's rally points or mission landing patterns.</field>
  <field type="uint8_t" name="aircraft_min">Fewest aircraft the task needs at the same time: the manager accepts the task only if it can commit at least this many. 0 or 1: one aircraft; wherever aircraft are counted against aircraft_min, 0 counts as 1.</field>
  <field type="uint8_t" name="aircraft_max">Most aircraft the manager may use for the task at the same time; it may add aircraft up to this number as they become ready, before latest_start_usec. A relief counts in place of the aircraft it replaces. 0: equal to aircraft_min (1 when both are 0). A value other than 0 below aircraft_min is invalid (TASK_REASON_INVALID).</field>
  <field type="uint8_t[4]" name="launch_system_ids">System IDs of the docks the task's aircraft may launch from, in no order (an aircraft already in the air counts as launched from the dock it left); unused entries 0. All 0: any. A constraint, not a choice of aircraft: the manager chooses the aircraft within it. A requester that needs a wider choice than four docks lists none.</field>
  <field type="uint8_t" name="group_size" invalid="0">Number of tasks in the group (group_id), 1 to 255, the same in every member. 0: not grouped. group_id and group_size are both 0 or both set.</field>
  <field type="char[32]" name="reference">External reference for correlation and records, for example a dispatch incident number. ASCII printable characters, NULL-terminated unless all 32 bytes are used; empty if none. Must not contain personal data.</field>
</message>
```

Field notes:

- **Deadline.** `latest_start_usec` is required (3.8).

- **Target.** A point in WGS84. For `TASK_TYPE_OBSERVE_POINT`, `target_radius` is the uncertainty of that point as a 95 % radius. This is because an emergency call location is an estimate (a phone location, a geocoded address or a map click). It must not be treated as a precise destination. For `TASK_TYPE_OBSERVE_AREA` it is the area radius. The altitude is usually unknown (ground level); when known it is above mean sea level or above terrain, as `altitude_frame` states.

- **Observation altitude.** `observation_altitude` is above ground level, the reference that aviation limits use. The manager keeps it within its own limits (for example the 200 ft shielded-operations ceiling) and lowers it if needed. The exception is a request that lists `TASK_FEATURE_FLAGS_OBSERVATION_ALTITUDE` in `required_features`. The altitude is then binding, and a manager that cannot fly it declines the request (`TASK_REASON_AIRSPACE`). A request cannot raise a limit.

  A binding altitude gives tasks at different managers their own altitude layers over one scene (3.13). A binding `observation_altitude` is a height above the ground level at the target. It is held as one altitude over the whole scene, rather than above the terrain under the aircraft. It applies to every aircraft of the task.

- **Standoff.** `standoff_distance` lets a requester keep the aircraft away from a scene (for example to avoid disturbing it or to stay out of a hazard). A standoff is a minimum. An aircraft that must orbit wider, such as a fixed-wing aircraft at the radius it can hold in the wind, complies.

- **Duration.** `on_scene_duration` ends the task after a time on scene, counted from the arrival of its first aircraft. Without it, the task lasts until the requester or the pilot ends it. It also ends when its aircraft must return to keep their energy reserve and no relief takes over.

- **Recovery.** `recovery_system_id` names the dock to return to. That dock may differ from the dock the aircraft left (docks at both ends of a response, or a closer dock). The field names docks only. A unit without a dock recovers at the aircraft's own landing sites, which are its rally points or mission landing patterns (1.4).

  `recovery_system_id` applies to every aircraft of the task. A task with several aircraft names a dock that can receive them all, or leaves it at 0. If such a task leaves it at 0, the manager chooses, for each aircraft, a dock with a free bay. A free bay is one that holds no aircraft and is not assigned to another aircraft that is away.

  Before an aircraft takes off to recover at a dock other than its launch dock, the manager assigns it a bay there (`DOCK_ACTIONS_ASSIGN`). It does the same whenever the aircraft's recovery dock changes in flight. In both cases, it also sets the aircraft's return point to that dock (`MAV_CMD_DO_SET_HOME`, or its rally points). This way, the aircraft's lost-link return and the dock's preparation without a link (2.5) lead to that bay.

- **Several aircraft.** `aircraft_min` is the fewest aircraft the task needs at the same time. `aircraft_max` is the most the manager may use (0: as many as `aircraft_min`; both 0: one aircraft). The manager accepts the task only if it can commit `aircraft_min` aircraft. It may add aircraft up to `aircraft_max` as they become ready, before the start deadline (3.8). A relief counts in place of the aircraft it replaces.

  The request says how many aircraft; the manager decides where each one flies (3.13). `aircraft_min` binds acceptance: if fewer aircraft can start before the deadline, the manager starts those it can and sets `TASK_STATUS_FLAGS_BELOW_MINIMUM`. Wherever these definitions count aircraft against `aircraft_min`, an `aircraft_min` of 0 counts as 1.

- **Launch docks.** `launch_system_ids` lists the docks that the task's aircraft may launch from, for example to keep the aircraft of other areas available. All 0 means any of the manager's docks. The list holds up to four docks; a requester that needs a wider choice lists none.

  The list limits the manager's choice and does not choose the aircraft. The manager picks them within the list, aiming to have the scene in view as early as possible (3.13). An aircraft already in the air counts as launched from the dock it left.

- **Required aircraft.** `required_aircraft_caps` lists capabilities that every aircraft serving the task must have:
  - `TASK_AIRCRAFT_CAP_FLAGS_HOVER` (it can hold position over a point, for a steady close view);
  - `TASK_AIRCRAFT_CAP_FLAGS_THERMAL` (thermal imaging);
  - `TASK_AIRCRAFT_CAP_FLAGS_SPOTLIGHT` (a searchlight it can switch, 1.6).

  The requester states what the task needs, never an airframe, and the manager matches its aircraft to it (3.13). `TASK_MANAGER_INFO.aircraft_caps` tells a requester beforehand which capabilities a manager's aircraft offer (3.12). A requirement that the manager does not know, or that none of its aircraft can meet, is declined with `TASK_REASON_UNSUPPORTED`. One it cannot meet now is declined with `TASK_REASON_BUSY` or the blocker that applies.

- **Continuous coverage.** `TASK_REQUEST_FLAGS_CONTINUOUS` asks the manager to keep the scene in view without a gap. Before an aircraft must leave to keep its energy reserve, the manager launches a relief. The leaving aircraft departs only after its relief reports `TASK_PHASE_ON_SCENE` with `TASK_STATUS_FLAGS_TARGET_IN_VIEW`. The energy reserve still comes first: if a relief is late, the leaving aircraft departs when its reserve requires. Every report of the task then sets `TASK_STATUS_FLAGS_COVERAGE_GAP` until enough aircraft are on scene again.

  The flag also applies to a task with one aircraft, which the manager then rotates through its fleet. `on_scene_duration` then bounds the task's time on scene, not each aircraft's. A request with continuous coverage sets `on_scene_duration`. If it is 0, the request is declined with `TASK_REASON_INVALID`. A requester that needs longer coverage raises it with an update (3.9). After the start deadline, the manager launches reliefs only within `on_scene_duration`.

- **Groups.** `group_id` ties tasks of one requester into a group that the manager coordinates. The manager allocates aircraft to the group's tasks jointly, gives each task its own aircraft and keeps all of them separated (3.13). `group_size` is the number of tasks in the group, and every task of the group carries the same value. Each task of a group is a normal task, with its own key, lifecycle, confirmation, cancellation and status. Cancelling one does not cancel the others.

  A group suits different intents that belong together, for example several observation points around one incident. One intent served by interchangeable aircraft is one task with several aircraft. Groups exist within one manager. A manager that sends the tasks of a group to several managers coordinates them as their requester (see Arrangements of managers). Such a manager can accept a group all or none only if every task of it goes to one manager.

- **All or none.** With `TASK_REQUEST_FLAGS_ALL_OR_NONE`, set in every task of the group, the manager accepts every task of the group or none. It decides once all `group_size` tasks have arrived. Until then they stay `TASK_STATE_RECEIVED`. It declines them all if it cannot accept them all, or when the earliest start deadline of the group passes first. A group is decided when every task of it is accepted, or when one of them has ended.

  When the group cannot be accepted, each task still waiting ends as follows:
  - one whose own deadline has passed expires (`TASK_STATE_EXPIRED`);
  - one whose pilot declined it ends as `TASK_STATE_DECLINED` with the pilot's reason;
  - every other one ends as `TASK_STATE_DECLINED` with `TASK_REASON_GROUP`.

  A task that ends before the group is decided (cancelled, or ended for a reason of its own) leaves the group incomplete. The manager then declines the others with `TASK_REASON_GROUP`. A task that arrives for a group already decided is declined with `TASK_REASON_GROUP`.

  All or none applies to acceptance only. After acceptance, a task that ends before its first takeoff does not stop the others. A requester that needs all of them cancels the rest.

- **Reference.** `reference` links the task to an outside record, normally the CAD incident number. It is opaque to the manager, recorded in its logs and echoed in every `TASK_STATUS`. It must not contain names, addresses, phone numbers or narrative.

- **Priority and origin** are recorded and shown; they grant no authority. A manager may use priority to order pending tasks.

- **Required features.** An optional field that the manager ignores could change what the aircraft does (a standoff ignored means the aircraft overflies the scene). `required_features` lists the optional fields the requester relies on. A manager that does not apply one of them declines the request with `TASK_REASON_UNSUPPORTED`.

  New optional fields added to `TASK_REQUEST` in the future get a bit in `required_features`. Older managers then decline requests that need them, instead of silently ignoring them. This is the same idea as the incompatibility flags in the MAVLink 2 header.

  A request lists these features in `required_features`:
  - `TASK_FEATURE_FLAGS_AIRCRAFT_COUNT` when `aircraft_min` is greater than 1;
  - `TASK_FEATURE_FLAGS_LAUNCH_SYSTEMS` when it names a launch dock;
  - `TASK_FEATURE_FLAGS_CONTINUOUS` with `TASK_REQUEST_FLAGS_CONTINUOUS`;
  - `TASK_FEATURE_FLAGS_GROUP` when it belongs to a group;
  - `TASK_FEATURE_FLAGS_AIRCRAFT_CAPS` when it sets `required_aircraft_caps`.

  A manager that does not apply them then declines. Without these flags in the request, such a manager could fly one aircraft where several were asked. It could also send no relief where continuous coverage was asked, or send an aircraft that lacks what the task needs.

```xml
<enum name="TASK_TYPE">
  <wip since="2026-12"/>
  <!-- This enum is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Kind of task requested with TASK_REQUEST. A task states intent: the task manager plans and flies it with the flight stack's own modes and commands, within its configured limits. A task does not depend on the kind of aircraft: the manager flies it with the behavior its aircraft supports. Each type defines how it uses the fields of TASK_REQUEST; fields a type does not use are sent at their invalid value (0 for a field without one) and ignored. Extensions use values 128 to 191 (other dialects) and 192 to 254 (private), and each states how it uses the fields; a manager declines a type it does not know (TASK_REASON_UNSUPPORTED), and other receivers show a task of unknown type.</description>
  <entry value="0" name="TASK_TYPE_UNKNOWN">
    <description>Not set. Declined with TASK_REASON_INVALID.</description>
  </entry>
  <entry value="1" name="TASK_TYPE_OBSERVE_POINT">
    <description>Go to the target location and observe it with the primary camera on the target until the task ends, then return to the recovery site. The aircraft holds position or orbits at a safe standoff, as it can: a fixed-wing aircraft orbits at a radius it can hold in the current wind, no smaller than its minimum turn radius at its highest ground speed on the orbit.</description>
  </entry>
  <entry value="2" name="TASK_TYPE_OBSERVE_AREA">
    <description>Go to the area centered on the target location with radius TASK_REQUEST.target_radius and search or observe it with the manager's own pattern until the task ends, then return to the recovery site.</description>
  </entry>
</enum>
<enum name="TASK_REQUEST_FLAGS" bitmask="true">
  <wip since="2026-12"/>
  <!-- This enum is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Options for TASK_REQUEST.flags. Extensions use bits 12 and 13 (other dialects) and 14 and 15 (private); a manager ignores a flag it does not know, so a flag that changes what the manager does has a TASK_FEATURE_FLAGS bit, which the requester sets in TASK_REQUEST.required_features.</description>
  <entry value="1" name="TASK_REQUEST_FLAGS_REQUIRE_CONFIRMATION">
    <description>The remote pilot in command must accept the task (TASK_STATE_PENDING_CONFIRMATION) even if the manager is configured to accept tasks automatically.</description>
  </entry>
  <entry value="2" name="TASK_REQUEST_FLAGS_PREEMPT">
    <description>Fly this task with the aircraft of one of the requester's active tasks, without returning in between: the task in TASK_REQUEST.preempt_task_id (0 for a manager that is not a fleet manager means its only active task). The replaced task keeps running until this task becomes TASK_STATE_ACTIVE, and then ends as TASK_STATE_COMPLETED (if it had reached the scene) or TASK_STATE_CANCELLED, with TASK_REASON_PREEMPTED; with several aircraft, this task takes over as many of them as it needs, up to its aircraft_max, and the replaced task's terminal report follows when the others are settled (see TASK_STATE). If this task is declined, expires or is cancelled first, the replaced task continues unchanged. A request whose pre-emption target is not an active task of the same requester is declined with TASK_REASON_INVALID.</description>
  </entry>
  <entry value="4" name="TASK_REQUEST_FLAGS_CONTINUOUS">
    <description>Keep the scene in view without a gap: before an aircraft must leave (for example to keep its energy reserve), the manager launches a relief, and the leaving aircraft departs only after its relief reports on scene with the target in view; the energy reserve still comes first, and a gap sets TASK_STATUS_FLAGS_COVERAGE_GAP. Also for a task with one aircraft. TASK_REQUEST.on_scene_duration must be set, and bounds the task's time on scene, not each aircraft's. A requester that sets it lists TASK_FEATURE_FLAGS_CONTINUOUS in required_features.</description>
  </entry>
  <entry value="8" name="TASK_REQUEST_FLAGS_ALL_OR_NONE">
    <description>Accept every task of the group (TASK_REQUEST.group_id) or none: the manager decides once all group_size tasks have arrived, which stay TASK_STATE_RECEIVED until then, and declines them all if it cannot accept them all, or when the earliest latest_start_usec of the group passes first. Members end as TASK_STATE_DECLINED with TASK_REASON_GROUP unless a reason of their own applies: a member whose own deadline passes while it waits expires (TASK_STATE_EXPIRED), and one whose pilot declined it ends with the pilot's reason. Applies to acceptance only: after acceptance each member ends on its own. Set in every member of the group, which lists TASK_FEATURE_FLAGS_GROUP in required_features.</description>
  </entry>
</enum>
<enum name="TASK_FEATURE_FLAGS" bitmask="true">
  <wip since="2026-12"/>
  <!-- This enum is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Optional TASK_REQUEST fields and flags that a manager may support (TASK_MANAGER_INFO.supported_features). A requester sets the bit in TASK_REQUEST.required_features when the task must not run unless the manager applies that field or flag: a manager declines a request with an unsupported required bit (TASK_REASON_UNSUPPORTED). Future additions to TASK_REQUEST get a bit here. Extensions use bits 24 to 27 (other dialects) and 28 to 31 (private); a manager does not support a bit it does not know.</description>
  <entry value="1" name="TASK_FEATURE_FLAGS_STANDOFF_DISTANCE">
    <description>Applies TASK_REQUEST.standoff_distance.</description>
  </entry>
  <entry value="2" name="TASK_FEATURE_FLAGS_OBSERVATION_ALTITUDE">
    <description>Applies TASK_REQUEST.observation_altitude.</description>
  </entry>
  <entry value="4" name="TASK_FEATURE_FLAGS_ON_SCENE_DURATION">
    <description>Applies TASK_REQUEST.on_scene_duration.</description>
  </entry>
  <entry value="8" name="TASK_FEATURE_FLAGS_RECOVERY_SYSTEM">
    <description>Applies TASK_REQUEST.recovery_system_id.</description>
  </entry>
  <entry value="16" name="TASK_FEATURE_FLAGS_AIRCRAFT_COUNT">
    <description>Applies TASK_REQUEST.aircraft_min and aircraft_max. Required by a request with aircraft_min greater than 1.</description>
  </entry>
  <entry value="32" name="TASK_FEATURE_FLAGS_LAUNCH_SYSTEMS">
    <description>Applies TASK_REQUEST.launch_system_ids. Required by a request that names a launch dock.</description>
  </entry>
  <entry value="64" name="TASK_FEATURE_FLAGS_CONTINUOUS">
    <description>Applies TASK_REQUEST_FLAGS_CONTINUOUS. Required by a request that sets it.</description>
  </entry>
  <entry value="128" name="TASK_FEATURE_FLAGS_GROUP">
    <description>Applies TASK_REQUEST.group_id, group_size and TASK_REQUEST_FLAGS_ALL_OR_NONE. Required by a request with group_id other than 0.</description>
  </entry>
  <entry value="256" name="TASK_FEATURE_FLAGS_AIRCRAFT_CAPS">
    <description>Applies TASK_REQUEST.required_aircraft_caps. Required by a request that sets it.</description>
  </entry>
</enum>
<enum name="TASK_AIRCRAFT_CAP_FLAGS" bitmask="true">
  <wip since="2026-12"/>
  <!-- This enum is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Capabilities that every aircraft serving a task must have (TASK_REQUEST.required_aircraft_caps). A request states what the task needs, never an airframe, and the manager matches its aircraft to it. Extensions use bits 12 and 13 (other dialects) and 14 and 15 (private); a manager treats a bit it does not know as a capability that none of its aircraft has, and declines the request (TASK_REASON_UNSUPPORTED), and a requester treats one in TASK_MANAGER_INFO.aircraft_caps as a capability it does not use.</description>
  <entry value="1" name="TASK_AIRCRAFT_CAP_FLAGS_HOVER">
    <description>Can hold position over a point for the task's time on scene, for a steady close view (for example a multirotor, or a VTOL aircraft that can hover that long).</description>
  </entry>
  <entry value="2" name="TASK_AIRCRAFT_CAP_FLAGS_THERMAL">
    <description>Has a thermal imaging camera.</description>
  </entry>
  <entry value="4" name="TASK_AIRCRAFT_CAP_FLAGS_SPOTLIGHT">
    <description>Has a searchlight that it can switch (illuminator protocol).</description>
  </entry>
</enum>
<enum name="TASK_ORIGIN">
  <wip since="2026-12"/>
  <!-- This enum is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Who originated a task request, for records (TASK_REQUEST.origin). It grants no authority. Extensions use values 128 to 191 (other dialects) and 192 to 254 (private); a receiver treats a value it does not know as origin not stated.</description>
  <entry value="0" name="TASK_ORIGIN_UNKNOWN">
    <description>Not stated.</description>
  </entry>
  <entry value="1" name="TASK_ORIGIN_DISPATCHER">
    <description>A dispatcher.</description>
  </entry>
  <entry value="2" name="TASK_ORIGIN_FIELD_UNIT">
    <description>A unit in the field.</description>
  </entry>
  <entry value="3" name="TASK_ORIGIN_OPERATIONS_CENTER">
    <description>An operations or real-time information center.</description>
  </entry>
  <entry value="4" name="TASK_ORIGIN_REMOTE_PILOT">
    <description>The remote pilot (self-initiated).</description>
  </entry>
  <entry value="5" name="TASK_ORIGIN_AUTOMATION">
    <description>An automated rule (for example a sensor-triggered policy) approved in the requesting system.</description>
  </entry>
</enum>
```

### 3.4 Task status and lifecycle

The manager reports each task with `TASK_STATUS`, one report for each aircraft assignment. It is broadcast, so every requester, ground station and observer sees the same status. It is also the reply to every `TASK_REQUEST`.

```xml
<message id="526" name="TASK_STATUS">
  <wip since="2026-12"/>
  <!-- This message is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Status of one task, in one report per aircraft assignment (aircraft_index). The fields that describe the task (the key, task_type, the target and priority, state, reason, revision, fingerprint, reference, group_id, sequence, aircraft_count and the task flags) are the same in every report of the task. The target may be INT32_MAX on a link where it is hidden. The other fields describe the aircraft of the assignment. A task without an assigned aircraft has one report, with aircraft_index 0 and aircraft_count 0.
    Broadcast by the task manager on every change: the report that changed; a change of the task's state, reason, revision, fingerprint, reference or task flags also sends the reports of every assignment that has not ended or, when every assignment has ended, the report with the highest aircraft_index; a change of sequence or aircraft_count alone sends no other report. The reply to each TASK_REQUEST is the report of every assignment that has not ended, or the report with the highest aircraft_index when none remains. Periodic: at 1 Hz per assignment that has not ended while the task is active, at 0.2 Hz while the task is received, pending confirmation or accepted (the task's single report while it has no assignment), and for 10 s after an assignment or the task ends. A receiver on a limited link may lower the periodic rate with MAV_CMD_SET_MESSAGE_INTERVAL; changes are still sent when they happen.
    It can be requested with MAV_CMD_REQUEST_MESSAGE: param2 task ID, or 0 for every task that is not terminal (none if there is none); param3 and param4 requester system and component ID (both 0 with param2 = 0: all requesters). param5: aircraft_index + 1 of one report, or 0 for the reports of every assignment that has not ended, in aircraft_index order, or the report with the highest aircraft_index when none remains. The manager sends several reports at the message interval it uses for TASK_STATUS on that link. The command is acknowledged with MAV_RESULT_ACCEPTED before the messages are sent, also when the answer is TASK_STATE_NO_RECORD or no task. A request for an unknown task is answered with TASK_STATE_NO_RECORD, carrying the requested key, sequence 0 and invalid or zero values elsewhere.</description>
  <field type="uint64_t" name="time_usec" units="us" invalid="0">Timestamp (UNIX Epoch time) of this report. 0: no valid UTC time.</field>
  <field type="uint32_t" name="task_id">Task ID (TASK_REQUEST.task_id).</field>
  <field type="uint32_t" name="fingerprint">Fingerprint of the revision the manager is executing (TASK_REQUEST.fingerprint).</field>
  <field type="uint32_t" name="plan_id" invalid="0">Identifier of the on-vehicle mission plan the manager is flying for this task with this aircraft (the aircraft's MISSION_CURRENT.mission_id), so that the plan can be downloaded with the mission protocol and followed with MISSION_CURRENT. It changes when the manager replans. 0: the task is not flown as a mission plan, or not known.</field>
  <field type="uint32_t" name="group_id" invalid="0">Group of the task (TASK_REQUEST.group_id). 0: none.</field>
  <field type="uint32_t" name="flags" enum="TASK_STATUS_FLAGS">Independent facts at the time of this report.</field>
  <field type="int32_t" name="latitude" units="degE7" invalid="INT32_MAX">Latitude of the task's target (TASK_REQUEST.latitude) in the revision in force, so that the remote pilot station and observers can show it. INT32_MAX: no target (a record created by a cancellation of an unknown key, TASK_STATE_NO_RECORD, or a task type without one), or a target that the manager does not broadcast on this link.</field>
  <field type="int32_t" name="longitude" units="degE7" invalid="INT32_MAX">Longitude of the task's target (TASK_REQUEST.longitude) in the revision in force. INT32_MAX: no target.</field>
  <field type="float" name="target_radius" units="m" invalid="NaN">Target radius of the task (TASK_REQUEST.target_radius): the uncertainty of the location, or the radius of the area. NaN: unknown.</field>
  <field type="uint16_t" name="revision">Revision the manager is executing.</field>
  <field type="uint16_t" name="sequence">Report sequence number of the task, one counter for all its reports: incremented whenever a field of any of its reports changes, other than time_usec, eta, remaining_time and TASK_STATUS_FLAGS_TARGET_IN_VIEW, and every report carries the current value. Kept with the task record so that it orders reports across restarts; receivers compare it modulo 65536 (a report is newer when the difference, modulo 65536, is 1 to 32767). A TASK_STATE_NO_RECORD reply carries 0.</field>
  <field type="uint16_t" name="eta" units="s" invalid="UINT16_MAX">Estimated time until the aircraft is on scene (including time to launch). 0: on scene. UINT16_MAX: unknown or not applicable.</field>
  <field type="uint16_t" name="remaining_time" units="s" invalid="UINT16_MAX">Estimated time the aircraft can remain on scene before it must return (its energy reserve or the rest of on_scene_duration, whichever comes first). UINT16_MAX: unknown or not applicable.</field>
  <field type="uint8_t" name="requester_system_id">System ID of the task's requester.</field>
  <field type="uint8_t" name="requester_component_id">Component ID of the task's requester.</field>
  <field type="uint8_t" name="task_type" enum="TASK_TYPE">Task type.</field>
  <field type="uint8_t" name="state" enum="TASK_STATE">Lifecycle state of the task.</field>
  <field type="uint8_t" name="phase" enum="TASK_PHASE">Physical progress of the aircraft.</field>
  <field type="uint8_t" name="reason" enum="TASK_REASON">Reason for the task's current state, where applicable.</field>
  <field type="uint8_t" name="aircraft_system_id" invalid="0">System ID of the aircraft of this assignment. 0: no aircraft assigned yet.</field>
  <field type="uint8_t" name="aircraft_type" enum="MAV_TYPE" invalid="MAV_TYPE_GENERIC">Type of the aircraft of this assignment. MAV_TYPE_GENERIC: unknown, or no aircraft assigned yet. A MAV_TYPE value the receiver does not know is shown as an aircraft of unknown type.</field>
  <field type="uint8_t" name="aircraft_index">Assignment this report describes. The manager numbers the aircraft assignments of a task from 0 in the order it makes them and never reuses a number within the task; a relief is a new assignment. 0 to 254: a task has at most 255 assignments, every proposal included, and the manager makes no further assignment after the last. The first assignment takes over the report of a task without an assignment.</field>
  <field type="uint8_t" name="aircraft_count">Number of aircraft assignments the task has had, ended ones included, so that a receiver knows how many reports to expect, and how close the task is to its limit of 255. 0: no aircraft assigned yet.</field>
  <field type="uint8_t" name="launch_system_id" invalid="0">System ID of the dock this assignment's aircraft launched or will launch from. 0: none, not chosen yet, or unknown.</field>
  <field type="uint8_t" name="aircraft_reason" enum="TASK_REASON">Why this aircraft no longer serves the task while the task continues, because it is returning or its assignment has ended (for example TASK_REASON_ENERGY, TASK_REASON_FAILSAFE, or TASK_REASON_RELEASED for an aircraft released alone). TASK_REASON_NONE while it serves the task, and when it returns because the task ended (see reason).</field>
  <field type="uint8_t" name="priority" invalid="0">Priority of the task (TASK_REQUEST.priority): 1 is the highest. 0: not stated.</field>
  <field type="char[32]" name="reference">External reference of the revision the manager is executing (TASK_REQUEST.reference).</field>
</message>
```

A task has three kinds of state, reported separately:

- `state`: the decision (pending, accepted, active, completed, declined and so on);
- `phase`: physical progress as the manager observes it (preparing, launching, en route, on scene, returning, landed, secured);
- `flags`: independent facts at the time of the report (armed, airborne, target in view, under the pilot's direct control, contact lost).

Decisions belong to the task, and observations to each of its aircraft. A task flown by several aircraft has one report per assignment (3.1). `aircraft_index` numbers them from 0, in the order the manager makes the assignments. A number is never reused within the task. A relief is a new assignment, and every proposal counts as an assignment, also one that its pilot declines.

`aircraft_count` is the number of assignments the task has had, ended ones included, so a receiver knows how many reports exist. Before any aircraft is assigned, it is 0, and the task's single report has `aircraft_index` 0 and `aircraft_system_id` 0. The first assignment takes over that report.

The task's fields are the same in every report. They are the key, `task_type`, the target (`latitude`, `longitude`, `target_radius`), `priority`, `state`, `reason`, `revision`, `fingerprint`, `reference`, `group_id`, `sequence`, `aircraft_count` and the task flags. The task flags are `TASK_STATUS_FLAGS_CONDITIONAL`, `TASK_STATUS_FLAGS_UPDATABLE`, `TASK_STATUS_FLAGS_RECORDED_UNKNOWN`, `TASK_STATUS_FLAGS_BELOW_MINIMUM` and `TASK_STATUS_FLAGS_COVERAGE_GAP`. The target may be `INT32_MAX` on a link where it is withheld (4.2).

These fields belong to the aircraft of the assignment: `phase`, the other flags (among them `TASK_STATUS_FLAGS_AWAITING_CONFIRMATION` and `TASK_STATUS_FLAGS_ASSIGNMENT_ENDED`), `eta`, `remaining_time`, `plan_id`, `aircraft_system_id`, `aircraft_type` and `launch_system_id`. `aircraft_reason` says why that aircraft no longer serves the task while the task continues. In `aircraft_type`, `MAV_TYPE_GENERIC` means unknown. A `MAV_TYPE` value the receiver does not know is shown as an aircraft of unknown type.

An assignment ends when the manager no longer uses its aircraft for the task and the aircraft is settled. The aircraft is settled when one of these holds:

- it never took off for the task;
- it is on the ground and disarmed (secured, for a recovery into a dock, or after the configured time);
- it was handed to a task that replaced it;
- it cannot be recovered.

When the task ends, an aircraft under the remote pilot's direct control is settled too. An aircraft that starts to return no longer serves the task, but its assignment has not ended. Its report stays periodic until the aircraft is settled.

The last report of an assignment sets `TASK_STATUS_FLAGS_ASSIGNMENT_ENDED`. An ended assignment never changes again except in the task's fields. An assignment that ends before its aircraft takes off keeps the phase it had reached.

A task has at most 255 assignments (`aircraft_index` 0 to 254), and `aircraft_count` shows how close it is to that limit. After the last one, the manager makes no further assignment. A task with continuous coverage then keeps its remaining aircraft, and sets `TASK_STATUS_FLAGS_BELOW_MINIMUM` when fewer than `aircraft_min` serve it. A requester that needs longer coverage sends, before then, a task with `TASK_REQUEST_FLAGS_PREEMPT` naming it. That task takes over the named task's aircraft on scene without a gap (3.9).

Figure 13 follows one response through these fields and the dock bay's status.

<p align="center">
  <img src="0021-drone-as-first-responder/states.svg" alt="A table that follows one nominal DFR response from the arrival of a request to the secured aircraft, one row per event, with time running down an arrow on the left. Each row starts with a small drawing of the dock bay on the left, the incident pin on the right and the aircraft, then names the event. The columns after it are TASK_STATUS, from the task manager (a processor drawn in its header): state, phase, and the flags ARMED, AIRBORNE and TARGET_IN_VIEW; and DOCK_STATUS, from the dock bay (a dock drawn in its header): state, cover and aircraft in bay. Under the headers, each kind of state is named in a few words: for TASK_STATUS, state is the decision, phase the physical progress and flags independent facts; for DOCK_STATUS, state is the bay's operation, and cover and aircraft in bay are sensed by the dock. A key in the top left corner, headed by the MAVLink logo and the words fields at each event, names the three drawings (dock bay, aircraft and incident) and explains the marks: a highlighted box is a value that changed at that event; a light block below it holds the value while it stays unchanged, written again in gray in each row; a set flag is a filled dot, joined by a bar to the next row in which it is still set; a clear flag is an open dot; a ring marks a flag that changed; and alternating shading, with a rule between groups, groups the rows of one phase. Enum prefixes are omitted. RECEIVED is marked optional, since a manager that validates at once skips it. The rows: 1. Request arrives (drawing: an envelope arrives at the closed dock, which holds the aircraft): state RECEIVED, marked optional, phase NONE, no flag set; dock state IDLE, cover CLOSED, aircraft in bay SECURED. 2. Waits for the remote pilot (drawing: a headset and a clock): state PENDING_CONFIRMATION, phase NONE, no flag set; dock state IDLE, cover CLOSED, aircraft in bay SECURED. 3. Pilot accepts, dock prepares (drawing: a check mark, and the cover starts to open): state ACCEPTED, phase PREPARING, no flag set; dock state PREPARING_LAUNCH, cover OPENING, aircraft in bay SECURED. 4. Dock ready for launch (drawing: the cover open and the aircraft on the pad): state ACCEPTED, phase PREPARING, no flag set; dock state READY_FOR_LAUNCH, cover OPEN, aircraft in bay PRESENT. 5. Arming and takeoff commanded (drawing: an envelope, the command, for the aircraft on the pad, its rotors still): state ACTIVE, phase LAUNCHING, no flag set; dock state READY_FOR_LAUNCH, cover OPEN, aircraft in bay PRESENT. 6. Aircraft reports armed (drawing: the rotors turning on the pad): state ACTIVE, phase LAUNCHING, flag ARMED set; dock state READY_FOR_LAUNCH, cover OPEN, aircraft in bay PRESENT. 7. Airborne, pad empty (drawing: the aircraft lifting off from the open bay): state ACTIVE, phase LAUNCHING, flags ARMED and AIRBORNE set; dock state READY_FOR_LAUNCH, cover OPEN, aircraft in bay ABSENT. 8. Dock closed, aircraft en route (drawing: the dock closed and the aircraft on its way): state ACTIVE, phase EN_ROUTE, flags ARMED and AIRBORNE set; dock state IDLE, cover CLOSED, aircraft in bay ABSENT. 9. Arrives on scene (drawing: the aircraft over the incident): state ACTIVE, phase ON_SCENE, flags ARMED and AIRBORNE set; dock state IDLE, cover CLOSED, aircraft in bay ABSENT. 10. Target in the camera's view (drawing: the camera's view on the incident): state ACTIVE, phase ON_SCENE, flags ARMED, AIRBORNE and TARGET_IN_VIEW set; dock state IDLE, cover CLOSED, aircraft in bay ABSENT. 11. Released, dock prepares (drawing: the aircraft flying back while the cover opens): state ACTIVE, phase RETURNING, flags ARMED and AIRBORNE set; dock state PREPARING_RECOVERY, cover OPENING, aircraft in bay ABSENT. 12. Dock ready, aircraft descends (drawing: the landing aid on and the aircraft over the open bay): state ACTIVE, phase LANDING, flags ARMED and AIRBORNE set; dock state READY_FOR_RECOVERY, cover OPEN, aircraft in bay ABSENT. 13. Touchdown: landed, still armed (drawing: the aircraft on the pad, rotors still turning): state ACTIVE, phase LANDED, flag ARMED set; dock state READY_FOR_RECOVERY, cover OPEN, aircraft in bay PRESENT. 14. Disarmed, not yet secured (drawing: the rotors stopped and the cover closing): state ACTIVE, phase LANDED, no flag set; dock state SECURING, cover CLOSING, aircraft in bay PRESENT. 15. Secured and charging (drawing: the cover closed over the aircraft, and a charging bolt): state COMPLETED, phase SECURED, no flag set; dock state IDLE, cover CLOSED, aircraft in bay SECURED. The task is accepted before the aircraft moves and active from the command to arm and take off; the ARMED flag is set only when the aircraft reports that it is armed. The aircraft lands while still armed, is disarmed later, and the task is completed only when the dock reports the aircraft secured.">
</p>

<p align="center"><em>Figure 13. A task is accepted before the aircraft moves, active from the command to arm and take off, and completed only when the dock reports the aircraft secured, while ARMED and the other flags follow what is observed. Highlighted values changed at that event; enum prefixes are omitted.</em></p>

```mermaid
stateDiagram-v2
  [*] --> RECEIVED
  RECEIVED --> PENDING_CONFIRMATION
  RECEIVED --> ACCEPTED: auto-accept
  RECEIVED --> DECLINED: invalid, unit check, group or downstream declined
  RECEIVED --> EXPIRED: deadline passed while waiting for the group
  RECEIVED --> CANCELLED: cancel
  PENDING_CONFIRMATION --> ACCEPTED: pilot accepts
  PENDING_CONFIRMATION --> DECLINED: pilot declines
  PENDING_CONFIRMATION --> EXPIRED: deadline passed
  PENDING_CONFIRMATION --> CANCELLED: cancel
  ACCEPTED --> ACTIVE: first aircraft started, or chained and downstream outcome unknown
  ACCEPTED --> EXPIRED: deadline passed
  ACCEPTED --> CANCELLED: cancel
  ACCEPTED --> FAILED: launch checks failed
  ACTIVE --> COMPLETED: ended after reaching the scene, or pre-empted there
  ACTIVE --> CANCELLED: cancelled or pre-empted before reaching the scene
  ACTIVE --> FAILED: failsafe, fault or aircraft lost
  ACTIVE --> EXPIRED: chained, downstream confirmed not started
  COMPLETED --> [*]
  CANCELLED --> [*]
  DECLINED --> [*]
  EXPIRED --> [*]
  FAILED --> [*]
```

`TASK_STATE_RECEIVED` is optional for a request the manager decides at once: a manager that validates immediately goes straight to the next state. A task of a group accepted all or none waits in it for the rest of its group (3.3). It can be cancelled, or expire, while it waits.

With several aircraft, the task is `TASK_STATE_ACCEPTED` once the manager has assigned at least `aircraft_min` aircraft. Each of these has its own report and, where confirmation is required, its pilot's acceptance (3.6). The task is `TASK_STATE_ACTIVE` from the start of its first aircraft (rule 1).

Each assignment runs its own phases from `TASK_PHASE_PREPARING`. An aircraft that recovers into a dock ends in `TASK_PHASE_SECURED`. One that recovers elsewhere ends in `TASK_PHASE_LANDED`, with `TASK_STATUS_FLAGS_LANDED_AWAY` only when it landed away from a normal recovery site.

An aircraft that leaves while the task continues reports `TASK_PHASE_RETURNING` in its own report, with its reason in `aircraft_reason` (for example `TASK_REASON_ENERGY` or `TASK_REASON_FAILSAFE`). The manager sends another in its place when it can (3.8). It can do so when an aircraft that meets the request is ready (3.12). It can also do so when such an aircraft will be ready in time to arrive before the aircraft it replaces must leave.

Before any takeoff, an aircraft that fails its launch checks ends its assignment with the matching reason. The manager may then assign another before the deadline.

When fewer aircraft serve the task than `aircraft_min` and the manager has none to send, it sets `TASK_STATUS_FLAGS_BELOW_MINIMUM`. The flag stays set until the task is ended (released, cancelled, pre-empted or its time on scene elapsed). The manager keeps serving the task with the others. The requester decides whether to send more aircraft from elsewhere. With `TASK_REQUEST_FLAGS_CONTINUOUS`, every report sets `TASK_STATUS_FLAGS_COVERAGE_GAP` while fewer than `aircraft_min` aircraft are on scene after the task has had them, until the task is ended.

Rules that make the status trustworthy:

1. **Takeoff is the boundary.** A task is `TASK_STATE_ACTIVE` from the moment the manager commands arming or takeoff of its first aircraft. For an aircraft already in the air, the task is active from the moment the manager starts flying that aircraft. A task that ends without becoming active (declined, expired, cancelled, or failed before takeoff) did not cause a flight. The requester can rely on that.

   For a chained manager (see Arrangements of managers), the task is active from when a task it sent to another manager became active. It is also active when that task may have become active, because that manager accepted it and its outcome is now unknown. A request sent and not yet answered does not make it active.

   A chained task that was active only as a precaution ends once the manager downstream confirms that no aircraft started for it. It ends as `TASK_STATE_EXPIRED` or `TASK_STATE_CANCELLED`, and it did not cause a flight.
2. **Terminal means settled.** A task reaches a terminal state only when each of its aircraft meets one of these conditions:
   - it did not take off for the task;
   - it is on the ground and disarmed;
   - it is flying under the remote pilot's direct control (reported with `TASK_STATUS_FLAGS_OPERATOR_CONTROL`);
   - it was handed to a task that replaced it;
   - it cannot be recovered.

   Requesters never see a finished task while one of its aircraft is in the air without being told who is flying it. A terminal state is final.
3. **Phases come from observations.** `TASK_PHASE_LANDED` needs the aircraft's own landed state, and `TASK_STATUS_FLAGS_ARMED` its own armed state. `TASK_PHASE_SECURED` needs the dock's `DOCK_AIRCRAFT_STATE_SECURED`. An acknowledgement, a closed cover or a timer is never enough. If the manager loses contact with the aircraft, it sets `TASK_STATUS_FLAGS_AIRCRAFT_CONTACT_LOST` and keeps the last known phase. With several aircraft, each report follows this rule for its own aircraft.

   The phases are the same for every kind of aircraft. `TASK_PHASE_LAUNCHING` starts with the manager's arming or takeoff command (rule 1) and covers the takeoff and climb, including a fixed-wing takeoff from a runway. It ends when the aircraft heads for the target. For a VTOL aircraft that transitions near the launch site, that is when its transition to forward flight ends. A VTOL aircraft that stays in hover, or transitions later, reports `TASK_PHASE_EN_ROUTE` once it heads for the target. A transition to hover on scene stays `TASK_PHASE_ON_SCENE`.

   `TASK_PHASE_LANDING` covers the approach and touchdown, including a VTOL aircraft's transition back to hover or a fixed-wing landing pattern. An aircraft that recovers somewhere other than a dock ends in `TASK_PHASE_LANDED`. `TASK_STATUS_FLAGS_LANDED_AWAY` means it landed somewhere other than a dock or landing site that the unit uses for normal recovery, so people must go to it.
4. **On scene has two meanings, kept apart.** `TASK_PHASE_ON_SCENE` means the aircraft is within the manager's arrival radius of the target. This keeps "aircraft first on scene" comparable with ground units. For an aircraft that orbits the target, the arrival radius includes its orbit. `TASK_STATUS_FLAGS_TARGET_IN_VIEW` means the target is inside the camera's field of view, which is when the aircraft becomes useful. A task has reached the scene once any of its aircraft has.
5. **Ordering.** `sequence` is one counter per task. It increases by one whenever a field of any of the task's reports changes, and every report carries its current value. It is stored with the task, so receivers order reports even across a manager restart. `time_usec`, `eta`, `remaining_time` and `TASK_STATUS_FLAGS_TARGET_IN_VIEW` change continuously. They do not increment `sequence`, and are not changes that force a report.

   Within one record, receivers order the reports of each assignment by sequence and take the task's fields from the report with the highest sequence. A receiver whose last report of an assignment carries a lower sequence than the task's latest may have missed a change of that assignment. The assignment's next report, or a request (3.10), brings the receiver up to date. The last report of an ended assignment is final.

   Receivers compare sequence numbers modulo 65536 (serial number arithmetic, as in RFC 1982). A report is newer when the difference, modulo 65536, is between 1 and 32767. A `TASK_STATE_NO_RECORD` reply belongs to a new record. So does a report whose `time_usec` is later than the manager's `record_horizon_usec`, when the receiver's last report predates it. Receivers apply them regardless of sequence.
6. **Time.** `time_usec` is the manager's UTC time of the report. Receivers judge freshness from it and from the rate, never from when the message arrived.

How a task ends:

| End | State | Reason |
|---|---|---|
| Requester cancels before the scene | `TASK_STATE_CANCELLED` | `TASK_REASON_CANCELLED_BY_REQUESTER` |
| Remote pilot cancels, or lands the aircraft under direct control, before the scene | `TASK_STATE_CANCELLED` | `TASK_REASON_CANCELLED_BY_OPERATOR` |
| Requester releases after the scene | `TASK_STATE_COMPLETED` | `TASK_REASON_RELEASED` |
| Remote pilot releases or lands after the scene | `TASK_STATE_COMPLETED` | `TASK_REASON_CANCELLED_BY_OPERATOR` |
| Time on scene elapsed | `TASK_STATE_COMPLETED` | `TASK_REASON_DURATION_ELAPSED` |
| Energy reserve reached after the scene | `TASK_STATE_COMPLETED` | `TASK_REASON_ENERGY` |
| Accepted or active task: energy before the scene, or weather, airspace, link, failsafe, safety, equipment, policy or staffing at any time | `TASK_STATE_FAILED` | The matching reason |
| Pre-empted by a task that became active | `TASK_STATE_COMPLETED` after the scene, `TASK_STATE_CANCELLED` before | `TASK_REASON_PREEMPTED` |
| Aircraft cannot be recovered | `TASK_STATE_FAILED` | `TASK_REASON_AIRCRAFT_LOST` |
| No aircraft started before the deadline | `TASK_STATE_EXPIRED` | `TASK_REASON_DEADLINE` |
| Started, but no aircraft left the ground before the deadline | `TASK_STATE_FAILED` | `TASK_REASON_DEADLINE` |

A request refused before acceptance ends as `TASK_STATE_DECLINED` with its reason (3.5, 3.6).

With several aircraft, the table applies to the task as a whole. An aircraft that leaves while the task continues does not end it. It stops serving the task, with its reason in `aircraft_reason`, and its assignment ends when it is settled. This includes an aircraft that cannot be recovered.

When the last aircraft serving the task leaves and the manager has none to send in its place, the task ends. It ends as the table gives for that aircraft's reason, for example `TASK_STATE_COMPLETED` with `TASK_REASON_ENERGY` after the scene. It does not wait for an aircraft to recharge.

Before any takeoff, the task fails (with the last aircraft's reason) when none of its aircraft remains and none can be sent before the deadline. It expires when the deadline passes first. A reason without a row, an extension's included, ends an accepted or active task as `TASK_STATE_FAILED`. Declines follow 3.5.

The terminal report is sent when each aircraft of the task meets one of these conditions:

- it is on the ground and disarmed and, for a recovery into a dock, the dock reports `DOCK_AIRCRAFT_STATE_SECURED` or a configured time has passed;
- it is otherwise settled (rule 2).

Rates: on every change, at 1 Hz while the task is active, at 0.2 Hz while it is received, pending confirmation or accepted, and for 10 s after it ends. With several aircraft, the periodic rates apply to each assignment that has not ended, or to the task's single report while it has no assignment. An assignment's last report is repeated for 10 s. After that the status is sent only on request.

A change sends the report that changed. A change of the task's state, reason, revision, fingerprint, reference or task flags also sends the reports of every assignment that has not ended. When every assignment has ended, it sends the report with the highest `aircraft_index` instead. A change of `sequence` or `aircraft_count` alone sends no other report.

```xml
<enum name="TASK_STATE">
  <wip since="2026-12"/>
  <!-- This enum is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Lifecycle state of a task (TASK_STATUS.state), the same in every report of the task. COMPLETED, CANCELLED, DECLINED, EXPIRED and FAILED are terminal. A task reaches a terminal state only when each of its aircraft did not take off for it, is on the ground and disarmed, is flying under the direct control of the remote pilot (TASK_STATUS_FLAGS_OPERATOR_CONTROL set in its terminal report), has been handed to a task that replaced it (TASK_REASON_PREEMPTED), or cannot be recovered (TASK_REASON_AIRCRAFT_LOST). Extensions use values 128 to 191 (other dialects) and 192 to 254 (private); a receiver treats a value it does not know as TASK_STATE_UNKNOWN: the outcome is unknown and the aircraft possibly airborne. Extensions never add a terminal state: an extension state refines a non-terminal one and is followed by a standard state.</description>
  <entry value="0" name="TASK_STATE_UNKNOWN">
    <description>Unknown. Not used in TASK_STATUS.</description>
  </entry>
  <entry value="1" name="TASK_STATE_RECEIVED">
    <description>Request received and being validated (optional for a request the manager decides at once), or waiting for the rest of its group (TASK_REQUEST_FLAGS_ALL_OR_NONE).</description>
  </entry>
  <entry value="2" name="TASK_STATE_PENDING_CONFIRMATION">
    <description>Valid request waiting for the remote pilot in command to accept or decline it (MAV_CMD_TASK_RESPOND).</description>
  </entry>
  <entry value="3" name="TASK_STATE_ACCEPTED">
    <description>The manager has committed to the task, with at least TASK_REQUEST.aircraft_min aircraft (1 when it is 0) when it accepted it, and will launch for it, but no aircraft has taken off for it. The dock may be preparing (TASK_STATUS.phase).</description>
  </entry>
  <entry value="4" name="TASK_STATE_ACTIVE">
    <description>The manager has started the task: it has commanded arming or takeoff of its first aircraft, or started flying an aircraft already in the air for it, so its aircraft may be airborne. For a chained manager, from when a task it sent to another manager became active, or may have because that manager accepted it and its outcome is now unknown. A request sent and not yet answered does not make it active. A task active only as a precaution ends as TASK_STATE_EXPIRED or TASK_STATE_CANCELLED once the manager downstream confirms that no aircraft started for it.</description>
  </entry>
  <entry value="5" name="TASK_STATE_COMPLETED">
    <description>Terminal. The task reached the scene and ended normally: released by the requester (TASK_REASON_RELEASED) or by the remote pilot (TASK_REASON_CANCELLED_BY_OPERATOR) after arrival, on_scene_duration elapsed (TASK_REASON_DURATION_ELAPSED), the energy reserve was reached (TASK_REASON_ENERGY), or it was replaced by a pre-empting task (TASK_REASON_PREEMPTED).</description>
  </entry>
  <entry value="6" name="TASK_STATE_CANCELLED">
    <description>Terminal. The task was cancelled (MAV_CMD_TASK_CANCEL), or replaced by a pre-empting task (TASK_REASON_PREEMPTED), before any of its aircraft reached the scene. Aircraft that had taken off have returned or fly the replacing task (see TASK_STATUS.phase). A cancellation for a task the manager has no record of leaves a record in this state (TASK_STATUS_FLAGS_RECORDED_UNKNOWN), so that a delayed copy of the request is never executed.</description>
  </entry>
  <entry value="7" name="TASK_STATE_DECLINED">
    <description>Terminal. The request was refused before acceptance (see TASK_STATUS.reason). No aircraft took off for it.</description>
  </entry>
  <entry value="8" name="TASK_STATE_EXPIRED">
    <description>Terminal. TASK_REQUEST.latest_start_usec passed before the task started: no arming or takeoff was commanded for it, and no aircraft already in the air was started on it.</description>
  </entry>
  <entry value="9" name="TASK_STATE_FAILED">
    <description>Terminal. The task, once accepted, ended without being carried out as requested (see TASK_STATUS.reason and phase). A request refused before acceptance is TASK_STATE_DECLINED.</description>
  </entry>
  <entry value="10" name="TASK_STATE_NO_RECORD">
    <description>Only in replies to a request for a specific task: the manager has no record of the task key. If the request was sent after TASK_MANAGER_STATUS.record_horizon_usec, the manager did not receive it; otherwise its outcome is unknown.</description>
  </entry>
</enum>
<enum name="TASK_PHASE">
  <wip since="2026-12"/>
  <!-- This enum is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Physical progress of one aircraft of a task as observed by the task manager (TASK_STATUS.phase, in the report of that aircraft's assignment). Phases are reported from the manager's own observations of the aircraft and dock, never from acknowledgements alone. Extensions use values 128 to 191 (other dialects) and 192 to 254 (private); a receiver treats a value it does not know as a phase in progress, and relies on TASK_STATUS_FLAGS_ARMED and TASK_STATUS_FLAGS_AIRBORNE for whether the aircraft flies. Extensions never add a last phase: an extension phase refines a standard phase that is not final and is followed by a standard one.</description>
  <entry value="0" name="TASK_PHASE_NONE">
    <description>Nothing has started for this assignment, or no aircraft is assigned yet.</description>
  </entry>
  <entry value="1" name="TASK_PHASE_PREPARING">
    <description>Preparing to launch: dock preparation and preflight checks.</description>
  </entry>
  <entry value="2" name="TASK_PHASE_LAUNCHING">
    <description>Arming, taking off and climbing out, including a fixed-wing takeoff from a runway. Ends when the aircraft heads for the target; for a VTOL aircraft that transitions near the launch site, when its transition to forward flight ends.</description>
  </entry>
  <entry value="3" name="TASK_PHASE_EN_ROUTE">
    <description>Airborne, traveling to the target.</description>
  </entry>
  <entry value="4" name="TASK_PHASE_ON_SCENE">
    <description>Airborne within the manager's arrival radius of the target, performing the task. For an aircraft that orbits the target, the arrival radius includes its orbit. A VTOL aircraft's transition to hover on scene stays in this phase.</description>
  </entry>
  <entry value="5" name="TASK_PHASE_RETURNING">
    <description>Airborne, traveling to the recovery site.</description>
  </entry>
  <entry value="6" name="TASK_PHASE_LANDING">
    <description>Approaching and landing at the recovery site (or an alternate), including a VTOL aircraft's transition back to hover, or a fixed-wing landing pattern.</description>
  </entry>
  <entry value="7" name="TASK_PHASE_LANDED">
    <description>On the ground. See TASK_STATUS.flags for whether it is armed or landed away from the recovery site.</description>
  </entry>
  <entry value="8" name="TASK_PHASE_SECURED">
    <description>Secured in the recovery dock (DOCK_AIRCRAFT_STATE_SECURED reported by the dock). Docks only: an aircraft that recovers elsewhere ends in TASK_PHASE_LANDED.</description>
  </entry>
</enum>
<enum name="TASK_STATUS_FLAGS" bitmask="true">
  <wip since="2026-12"/>
  <!-- This enum is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Independent facts at the time of a TASK_STATUS report. CONDITIONAL, UPDATABLE, RECORDED_UNKNOWN, BELOW_MINIMUM and COVERAGE_GAP are facts about the task, the same in every report of the task; the others are facts about the aircraft of the report. Extensions use bits 24 to 27 (other dialects) and 28 to 31 (private); a receiver treats a bit it does not know as a fact it cannot use: shown and logged, never acted on.</description>
  <entry value="1" name="TASK_STATUS_FLAGS_ARMED">
    <description>The aircraft is armed.</description>
  </entry>
  <entry value="2" name="TASK_STATUS_FLAGS_AIRBORNE">
    <description>The aircraft is airborne.</description>
  </entry>
  <entry value="4" name="TASK_STATUS_FLAGS_TARGET_IN_VIEW">
    <description>The target location is inside the field of view of the aircraft's primary camera.</description>
  </entry>
  <entry value="8" name="TASK_STATUS_FLAGS_OPERATOR_CONTROL">
    <description>The remote pilot has taken direct control (for example a mode change or manual control): the manager is not steering the aircraft. The task stays active until it is ended.</description>
  </entry>
  <entry value="16" name="TASK_STATUS_FLAGS_CONDITIONAL">
    <description>Acceptance is conditional on checks that run at launch (for example the remote pilot's weather and airspace check).</description>
  </entry>
  <entry value="32" name="TASK_STATUS_FLAGS_UPDATABLE">
    <description>The manager will accept an update (a TASK_REQUEST with a higher revision) now.</description>
  </entry>
  <entry value="64" name="TASK_STATUS_FLAGS_LANDED_AWAY">
    <description>The aircraft landed somewhere other than a dock or landing site that the unit uses for normal recovery, so people must go to it: an aircraft diverted to another dock of the unit is not landed away, one that lands at a rally point is.</description>
  </entry>
  <entry value="128" name="TASK_STATUS_FLAGS_AIRCRAFT_CONTACT_LOST">
    <description>The manager has no current contact with the aircraft: phase and the other flags of the aircraft are its last known values.</description>
  </entry>
  <entry value="256" name="TASK_STATUS_FLAGS_RECORDED_UNKNOWN">
    <description>The record was created by a cancellation of a key the manager had no record of (TASK_STATE_CANCELLED, TASK_PHASE_NONE). It shows that the task never started only for a key first sent after TASK_MANAGER_STATUS.record_horizon_usec, with both clocks' uncertainty added.</description>
  </entry>
  <entry value="512" name="TASK_STATUS_FLAGS_BELOW_MINIMUM">
    <description>Fewer aircraft serve the task than TASK_REQUEST.aircraft_min (1 when it is 0) while it is accepted or active and has not been ended (released, cancelled, pre-empted, or its on_scene_duration elapsed), and the manager has none to send in their place. An aircraft serves the task from its assignment (from its pilot's acceptance, where confirmation is required) until it starts to return or its assignment ends; a relief counts in place of the aircraft it replaces, and an aircraft under the remote pilot's direct control keeps serving. Cleared once the task is ended. The manager keeps serving the task with the aircraft it has.</description>
  </entry>
  <entry value="1024" name="TASK_STATUS_FLAGS_AWAITING_CONFIRMATION">
    <description>The aircraft of this report waits for its remote pilot's answer (MAV_CMD_TASK_RESPOND): set from when the manager proposes it for the task until its pilot accepts or declines, also after the task is accepted. A task that waits for confirmation before any aircraft is assigned shows it by its state alone.</description>
  </entry>
  <entry value="2048" name="TASK_STATUS_FLAGS_ASSIGNMENT_ENDED">
    <description>The assignment of this report has ended: its aircraft is no longer used for the task and is settled (it never took off for the task; it is on the ground and disarmed and, for a recovery into a dock, secured or past the configured time; it was handed to a task that replaced it; or it cannot be recovered; when the task ends, also an aircraft under the remote pilot's direct control). The report is repeated for 10 s and then sent only on request; receivers keep it as final.</description>
  </entry>
  <entry value="4096" name="TASK_STATUS_FLAGS_COVERAGE_GAP">
    <description>The task has TASK_REQUEST_FLAGS_CONTINUOUS, has had TASK_REQUEST.aircraft_min aircraft (1 when it is 0) on scene (TASK_PHASE_ON_SCENE), has not been ended, and now has fewer on scene. A fact about the task, the same in every report.</description>
  </entry>
</enum>
<enum name="TASK_REASON">
  <wip since="2026-12"/>
  <!-- This enum is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Why a task is in its current state (TASK_STATUS.reason): the end condition of a terminal task, why a request was declined, or why an active task is returning early. Also why one aircraft of a task returns, or its assignment ends, while the task continues (TASK_STATUS.aircraft_reason). Extensions use values 128 to 191 (other dialects) and 192 to 254 (private). A receiver treats a value it does not know as a reason it cannot name, shown by its number, and never as TASK_REASON_NONE: in aircraft_reason any value other than TASK_REASON_NONE means that the aircraft no longer serves the task, and in reason it means that the task is ending or has ended.</description>
  <entry value="0" name="TASK_REASON_NONE">
    <description>No reason given.</description>
  </entry>
  <entry value="1" name="TASK_REASON_RELEASED">
    <description>The requester ended the task (MAV_CMD_TASK_CANCEL) after any of its aircraft reached the scene. In aircraft_reason: the requester released this aircraft alone, or an update lowered aircraft_max below the aircraft serving the task.</description>
  </entry>
  <entry value="2" name="TASK_REASON_DURATION_ELAPSED">
    <description>TASK_REQUEST.on_scene_duration elapsed.</description>
  </entry>
  <entry value="3" name="TASK_REASON_CANCELLED_BY_REQUESTER">
    <description>Cancelled by the requester. In aircraft_reason: a part of a chained task whose downstream manager accepted a cancellation with Only If Not Started.</description>
  </entry>
  <entry value="4" name="TASK_REASON_CANCELLED_BY_OPERATOR">
    <description>Cancelled by the remote pilot in command. In aircraft_reason: the pilot released this aircraft, or landed it under direct control.</description>
  </entry>
  <entry value="5" name="TASK_REASON_DECLINED_BY_OPERATOR">
    <description>Declined by the remote pilot in command.</description>
  </entry>
  <entry value="6" name="TASK_REASON_PREEMPTED">
    <description>Replaced by a task from the same requester that pre-empted it (TASK_REQUEST_FLAGS_PREEMPT) once that task became active.</description>
  </entry>
  <entry value="7" name="TASK_REASON_NOT_READY">
    <description>The manager cannot launch a new task now (see TASK_MANAGER_STATUS.blockers).</description>
  </entry>
  <entry value="8" name="TASK_REASON_BUSY">
    <description>The unit, or the aircraft the task needs, are committed to other tasks now: the manager cannot commit TASK_REQUEST.aircraft_min aircraft.</description>
  </entry>
  <entry value="9" name="TASK_REASON_OUT_OF_AREA">
    <description>The target is outside the manager's operating area or range.</description>
  </entry>
  <entry value="10" name="TASK_REASON_WEATHER">
    <description>Weather.</description>
  </entry>
  <entry value="11" name="TASK_REASON_AIRSPACE">
    <description>Airspace restriction or missing authorization.</description>
  </entry>
  <entry value="12" name="TASK_REASON_ENERGY">
    <description>Insufficient energy or endurance, or return to keep the energy reserve.</description>
  </entry>
  <entry value="13" name="TASK_REASON_LINK">
    <description>Command, control or video link not adequate, or lost.</description>
  </entry>
  <entry value="14" name="TASK_REASON_EQUIPMENT">
    <description>Aircraft, dock or payload fault.</description>
  </entry>
  <entry value="15" name="TASK_REASON_SAFETY">
    <description>Safety decision by the remote pilot or the manager (for example traffic, obstacles or people).</description>
  </entry>
  <entry value="16" name="TASK_REASON_POLICY">
    <description>Legal, privacy or operating policy.</description>
  </entry>
  <entry value="17" name="TASK_REASON_STAFFING">
    <description>No remote pilot available.</description>
  </entry>
  <entry value="18" name="TASK_REASON_UNSUPPORTED">
    <description>Task type, a required feature (TASK_REQUEST.required_features) or a required capability is not supported, or the manager could never serve the request as asked (for example more aircraft than it serves).</description>
  </entry>
  <entry value="19" name="TASK_REASON_INVALID">
    <description>Invalid or contradictory request parameters, or a loop between managers: a request whose requester is the manager itself, or that comes from a manager to which it has itself sent the same open task (the same non-empty reference and the same target latitude and longitude).</description>
  </entry>
  <entry value="20" name="TASK_REASON_DEADLINE">
    <description>TASK_REQUEST.latest_start_usec has passed, or cannot be met.</description>
  </entry>
  <entry value="21" name="TASK_REASON_TIME_UNAVAILABLE">
    <description>The request has a deadline and the manager has no valid UTC time to enforce it.</description>
  </entry>
  <entry value="22" name="TASK_REASON_NOT_AUTHORIZED">
    <description>The requester is not authorized to task this manager.</description>
  </entry>
  <entry value="23" name="TASK_REASON_FAILSAFE">
    <description>A flight stack failsafe ended the task.</description>
  </entry>
  <entry value="24" name="TASK_REASON_AIRCRAFT_LOST">
    <description>Contact with the aircraft is lost and its state cannot be established.</description>
  </entry>
  <entry value="25" name="TASK_REASON_GROUP">
    <description>The task belongs to a group to be accepted all or none (TASK_REQUEST_FLAGS_ALL_OR_NONE), and the group as a whole could not be accepted.</description>
  </entry>
  <entry value="26" name="TASK_REASON_OTHER">
    <description>A reason that has no value of its own in these definitions, for example a private reason replaced at a deployment boundary. In aircraft_reason, the aircraft no longer serves the task.</description>
  </entry>
</enum>
```

### 3.5 How a manager handles a new request

A manager starts a task only from a `TASK_REQUEST` it has accepted. Other messages (a shared location, an incident record, an event, an estimate request) can inform it but never make it launch.

1. **Authorize.** A request not addressed to the manager's own system and component ID is ignored. The requester must be in the manager's configured list of requesters (1.2). An unauthorized request is declined with `TASK_REASON_NOT_AUTHORIZED` at most once per key and at a limited rate. The manager need not keep a record of it.
2. **Validate.** Check the task type, the parameters, `required_features` and `required_aircraft_caps`. A task type, a required feature or a required capability that the manager does not know or does not support is declined with `TASK_REASON_UNSUPPORTED`. Parameters that are out of range or contradict each other are declined with `TASK_REASON_INVALID`:
   - `aircraft_max` other than 0 below `aircraft_min`;
   - `group_id` and `group_size` not both 0 or both set;
   - `TASK_REQUEST_FLAGS_ALL_OR_NONE` without a group;
   - a `group_size` or all-or-none setting that differs from the group's other tasks, or more tasks than `group_size`;
   - `TASK_REQUEST_FLAGS_CONTINUOUS` without `on_scene_duration`.

   A request whose requester is the manager itself is declined as a loop (`TASK_REASON_INVALID`, see Arrangements of managers). So is a request from a manager to which this manager has itself sent the same task, while that task is still open. Here the same task means the same non-empty reference and the same target latitude and longitude. A request from any other requester with the same reference and target is a separate task.
3. **Check the deadline.** A request without `latest_start_usec` is declined with `TASK_REASON_INVALID`. If the manager has no valid UTC, it declines with `TASK_REASON_TIME_UNAVAILABLE`. If the deadline has passed or cannot be met given `time_to_launch`, decline with `TASK_REASON_DEADLINE`.
4. **Check the unit.** Decline with `TASK_REASON_OUT_OF_AREA` if the target is outside the operating area or range. The manager could never serve a request as asked, and declines it with `TASK_REASON_UNSUPPORTED`, when one of these holds:
   - it serves fewer than `aircraft_min` aircraft that have the capabilities in `required_aircraft_caps` and may launch from the docks in `launch_system_ids`;
   - `launch_system_ids` names none of its docks;
   - a named recovery dock cannot receive every aircraft of the task;
   - continuous coverage is asked and it serves no aircraft beyond `aircraft_min` that could relieve one.

   A request it could serve, but not now, is declined in one of two ways:
   - with `TASK_REASON_BUSY` when the unit, or the aircraft the task needs, are committed to other tasks;
   - with the reason that matches the readiness blocker that holds them back (`TASK_REASON_WEATHER`, `TASK_REASON_ENERGY` and so on).

   The manager also checks that the aircraft it commits can all take off before the deadline, launches at a shared dock included.
5. **Decide acceptance.** If the request sets `TASK_REQUEST_FLAGS_REQUIRE_CONFIRMATION`, or the manager is configured to ask the pilot, the task goes to `TASK_STATE_PENDING_CONFIRMATION`. Otherwise the manager may accept it (`TASK_STATE_ACCEPTED`). Acceptance that still depends on checks at launch (for example the pilot's final weather and airspace check) is reported with `TASK_STATUS_FLAGS_CONDITIONAL`.

   A task of a group accepted all or none stays `TASK_STATE_RECEIVED` until all the tasks of its group have arrived. The manager then decides for them together (3.3). When it accepts a task, the manager has assigned the aircraft it commits, at least `aircraft_min`, each with its own report. It may replace one before takeoff by ending that assignment and making another.
6. **Record, then reply.** Store the record durably, then reply with `TASK_STATUS` in every case that reached this step. Step 1 ignores a request that is not addressed to the manager, and declines an unauthorized one without a record. The manager records the transition to `TASK_STATE_ACTIVE` durably before it commands arming or takeoff, so that no restart forgets a task that may have flown.

The manager holds at most one accepted or active task per aircraft (a pre-empting task excepted, 3.1). A task with several aircraft holds each of them. When the manager accepts a task, it declines other pending tasks for the same aircraft with `TASK_REASON_BUSY`, unless it can serve them with another aircraft.

Figure 14 follows a new request through these steps, with the reason that each failed check gives.

<p align="center">
  <img src="0021-drone-as-first-responder/pipeline.svg" alt="A flow down a numbered rail. At the top, a requester's screen sends TASK_REQUEST, addressed to one manager. A note says that a manager starts a task only from a TASK_REQUEST it has accepted, and that other messages (a shared location, an incident record, an event, an estimate request) can inform it but never make it launch. Six steps follow, each a card with a drawing and the checks the request must pass, shown as ticked boxes; an arrow from each check leads right to what happens when it fails. Step 1, Authorize, a clipboard with the list of requesters: addressed to its own system and component ID, otherwise ignored; requester in its configured list (1.2), otherwise TASK_REASON_NOT_AUTHORIZED, at most once per key, rate-limited, with no record needed. Step 2, Validate, a form under a magnifier: task type and required_features supported, otherwise TASK_REASON_UNSUPPORTED; parameters valid, otherwise TASK_REASON_INVALID. Step 3, Check the deadline, a stopwatch and a navigation satellite: latest_start_usec set, otherwise TASK_REASON_INVALID; valid UTC time, otherwise TASK_REASON_TIME_UNAVAILABLE; deadline not passed, and can be met given time_to_launch, otherwise TASK_REASON_DEADLINE. Step 4, Check the unit, a map with the operating area, the incident and the dock, a battery and the weather: location inside the operating area and range, otherwise TASK_REASON_OUT_OF_AREA; unit not committed to another task, otherwise TASK_REASON_BUSY; no readiness blocker, otherwise the matching reason, TASK_REASON_WEATHER, TASK_REASON_ENERGY and so on. The reasons of steps 1 to 4 sit in a red lane labeled declined, with this reason, and a red line leads from it down to the reply. Step 5, Decide acceptance, a fork: if TASK_REQUEST_FLAGS_REQUIRE_CONFIRMATION is set, or the manager is configured to ask the pilot, the task becomes TASK_STATE_PENDING_CONFIRMATION, in amber; otherwise the manager may accept it, TASK_STATE_ACCEPTED, in green, and acceptance that still depends on checks at launch, for example the pilot's final weather and airspace check, is reported with TASK_STATUS_FLAGS_CONDITIONAL. Step 6, Record, then reply, a stack of disks: store the record durably, then reply with TASK_STATUS in every case; later, the manager records TASK_STATE_ACTIVE durably before it commands arming or takeoff. The reply, an envelope with TASK_STATUS, goes to the requester, in every case, and is broadcast. The rail then splits into two ends: in amber, pending, where the remote pilot accepts or declines the task (3.6), drawn as a laptop and a headset; in green, accepted, where the manager will launch for it and declines other pending tasks for the aircraft with TASK_REASON_BUSY unless another can serve them, drawn as a dock with the aircraft inside.">
</p>

<p align="center"><em>Figure 14. How a task manager handles a new request. Each step checks the request and either passes it on or declines it with a reason; the manager stores the record before it replies, and the task is then accepted or waits for the remote pilot.</em></p>

### 3.6 Confirmation by the remote pilot

Under current US rules, the remote pilot in command has final authority over the flight. These rules are 14 CFR 107.19(b) for Part 107 operations and 14 CFR 91.3(a) for public aircraft. In most programs, a person decides whether to launch for each call ([NIJ/CJTTEC, NCJ 311130](https://cjttec.org/files/696505cbb7939)).

A task waiting for that decision is broadcast as `TASK_STATE_PENDING_CONFIRMATION`. The pilot's station shows it with its reference, priority and target, which the `TASK_STATUS` reports on the pilot's link carry (4.2). The station answers with `MAV_CMD_TASK_RESPOND`.

```xml
<entry value="5402" name="MAV_CMD_TASK_RESPOND" command="true">
  <wip since="2026-12"/>
  <!-- This command is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Accept or decline a task that is waiting for confirmation (TASK_STATE_PENDING_CONFIRMATION), or an aircraft of a task that is waiting for its remote pilot's answer.
    Sent by the ground station of the remote pilot in command of the task to the task manager; others get MAV_RESULT_NOT_IN_CONTROL. Must be addressed to one component: a command with target_system or target_component 0 is ignored.
    With several aircraft, confirmation is per aircraft: the manager proposes aircraft, each with TASK_STATUS_FLAGS_AWAITING_CONFIRMATION in its report until its pilot answers, and the response covers the aircraft in param 7. The task becomes TASK_STATE_ACCEPTED when its accepted aircraft reach TASK_REQUEST.aircraft_min (1 when it is 0), and an aircraft whose pilot declines is not used. While a task needs confirmation, an aircraft that the manager adds later (a relief, or one up to TASK_REQUEST.aircraft_max) flies only after its pilot has accepted it: that pilot answered with param 7 = 0, or the manager proposes the aircraft and it waits until its pilot answers. An acceptance that names one aircraft covers that aircraft for the rest of the task, and a declined aircraft is not proposed again for the same revision.
    The response applies to the revision the pilot reviewed: if another revision is in force, the response is refused with MAV_RESULT_FAILED and TASK_COMMAND_ERROR_REVISION_CHANGED, and the pilot reviews the current one.
    The manager keeps the response with the task. A repeat of the response that took effect is answered with MAV_RESULT_ACCEPTED. Refusals use MAV_RESULT_FAILED with TASK_COMMAND_ERROR_NOT_PENDING (a different response, or a task or aircraft that is no longer waiting for an answer), TASK_COMMAND_ERROR_ALREADY_TERMINAL, or TASK_COMMAND_ERROR_NO_SUCH_TASK for a key the manager does not know, in COMMAND_ACK.result_param2. An aircraft in param 7 that has never had an assignment in the task is refused with MAV_RESULT_DENIED and TASK_COMMAND_ERROR_NOT_ASSIGNED, one that has an assignment but is not waiting for its pilot with MAV_RESULT_FAILED and TASK_COMMAND_ERROR_NOT_PENDING, and one under another pilot's command with MAV_RESULT_NOT_IN_CONTROL.
  </description>
  <param index="1" label="Task ID" minValue="1" maxValue="16777215" increment="1">Task ID (TASK_REQUEST.task_id).</param>
  <param index="2" label="Requester System" minValue="0" maxValue="255" increment="1">System ID of the task's requester.</param>
  <param index="3" label="Requester Component" minValue="0" maxValue="255" increment="1">Component ID of the task's requester.</param>
  <param index="4" label="Accept" enum="MAV_BOOL">MAV_BOOL_TRUE: accept. MAV_BOOL_FALSE: decline.</param>
  <param index="5" label="Reason" enum="TASK_REASON">Reason for declining (TASK_REASON). 0 (TASK_REASON_NONE): not given.</param>
  <param index="6" label="Revision" minValue="1" maxValue="65535" increment="1">Revision the pilot reviewed (TASK_STATUS.revision).</param>
  <param index="7" label="Aircraft" minValue="0" maxValue="255" increment="1">System ID of the aircraft this response covers. 0: every aircraft of the task under the responding pilot's command, now and later in the task. A response before any aircraft is assigned covers the aircraft that the manager later assigns under that pilot's command; aircraft under other pilots need their own pilots' answers.</param>
</entry>
```

- Only the remote pilot in command of the task (1.2) can respond, for the aircraft under its command. Others get `MAV_RESULT_NOT_IN_CONTROL`. The response names the revision the pilot reviewed. An update to a pending task is presented to the pilot as a new decision. A response for an older revision is refused with `MAV_RESULT_FAILED` and `TASK_COMMAND_ERROR_REVISION_CHANGED`.
- An update voids the acceptances given for an older revision of a task that is still pending. Each of its proposed aircraft waits again (`TASK_STATUS_FLAGS_AWAITING_CONFIRMATION`) for its pilot's answer on the revision in force. In an accepted task, an aircraft still waiting for its pilot is answered on the revision in force.
- The manager keeps the pilot's response with the task, so a response repeated after a lost acknowledgement gets the same result. A different response after the task, or the aircraft, has left the pending state is refused.
- **Several aircraft.** Confirmation is per aircraft for two reasons. Each aircraft has its own remote pilot in command (1.2), and the US expedited waiver assumes one remote pilot per aircraft (see Motivation). The manager presents the task with a report for each aircraft it proposes. In that report, `TASK_STATUS_FLAGS_AWAITING_CONFIRMATION` is set until that aircraft's pilot answers, also after the task is accepted.

  Param 7 of `MAV_CMD_TASK_RESPOND` names the aircraft that a response covers. A value of 0 covers every aircraft of the task under the responding pilot's command, now and later. A response before any aircraft is assigned covers the aircraft that the manager later assigns under that pilot's command. Aircraft under other pilots need their own pilots' answers.

  An aircraft that has never had an assignment in the task is refused with `MAV_RESULT_DENIED` and `TASK_COMMAND_ERROR_NOT_ASSIGNED`. One that has an assignment but is not waiting for its pilot is refused with `MAV_RESULT_FAILED` and `TASK_COMMAND_ERROR_NOT_PENDING`. One under another pilot's command is refused with `MAV_RESULT_NOT_IN_CONTROL`.

  The task becomes `TASK_STATE_ACCEPTED` when the manager has assigned at least `aircraft_min` aircraft (1 when it is 0) whose pilots have accepted them. An aircraft whose pilot declines is not used, and is not proposed again for the same revision. Its assignment ends with the pilot's reason in `aircraft_reason`, or `TASK_REASON_DECLINED_BY_OPERATOR` when the pilot gives none. The manager may propose another. The task is declined when `aircraft_min` can no longer be reached, with the reason of the last decline.

  An acceptance that names one aircraft covers that aircraft for the rest of the task. While a task needs confirmation, an aircraft added later (a relief, or one up to `aircraft_max`) flies only after its pilot has accepted it. The pilot accepts it by an earlier answer with param 7 = 0, or by answering its proposal. A relief for continuous coverage can be proposed and accepted after the start deadline (3.8). Any other added aircraft must be accepted before the start deadline.

  The tasks of a group accepted all or none become accepted together, once each of them has been confirmed.
- A decline carries a reason when the pilot gives one (weather, airspace, safety, staffing, equipment, link, policy). Without a reason the task is declined with `TASK_REASON_DECLINED_BY_OPERATOR`. The task's event log records that the pilot declined it.
- A pending task that reaches its deadline expires, so no request waits indefinitely for a decision. A manager may decline it earlier, after a configured time without an answer (`TASK_REASON_STAFFING`).
- Some programs launch without a pilot decision under a standing policy (an automated launch with the pilot monitoring). The manager advertises this with `TASK_MANAGER_CAP_FLAGS_AUTO_ACCEPT`, and a requester that needs a human decision sets `TASK_REQUEST_FLAGS_REQUIRE_CONFIRMATION`. Who started the task is recorded in `TASK_REQUEST.origin`.

Figure 15 shows how a pending task reaches the remote pilot's station, what the pilot can answer, and what the manager does with an answer or without one.

<p align="center">
  <img src="0021-drone-as-first-responder/confirm.svg" alt="At the top left, the task manager, drawn as a processor, where the task waits for the pilot's decision. Radio waves and a dotted arrow labeled broadcast lead to a box where the requester and observers, a screen and a tablet, see the same status. An arrow from the manager down to the pilot station carries TASK_STATUS with state TASK_STATE_PENDING_CONFIRMATION, and a bell marks the task pending confirmation event. In the middle, the remote pilot in command, a person with a headset, sits at a monitor with an example screen, captioned as an illustration, not a required user interface. The screen, titled Task pending confirmation and tagged example, shows a map with the dock and the incident inside a dashed circle; Reference CAD-1042, Priority 1, Task 42, revision 1; the buttons Decline and Accept; and, under Reason, if declining, the choices weather, airspace, safety, staffing, equipment, link and policy. An arrow from Accept leads to the pilot's answer on the right, MAV_CMD_TASK_RESPOND, with its parameters: 1 Task ID, 42; 2 Requester System, system ID of the task's requester; 3 Requester Component, component ID of the task's requester; 4 Accept, MAV_BOOL_TRUE to accept or MAV_BOOL_FALSE to decline; 5 Reason, a TASK_REASON, or 0: not given; 6 Revision, the revision the pilot reviewed: 1. An arrow takes it to the task manager, in the lower panel, What the task manager does: a response that takes effect is acknowledged with MAV_RESULT_ACCEPTED and kept with the task, so a repeat gets the same result. Accept, MAV_BOOL_TRUE: the task becomes TASK_STATE_ACCEPTED. Refused, and the task does not change: MAV_RESULT_NOT_IN_CONTROL from anyone but the remote pilot in command of the task (1.2); TASK_COMMAND_ERROR_REVISION_CHANGED for an older revision, because an update is a new decision; TASK_COMMAND_ERROR_NOT_PENDING for a different response after the task left the pending state. Decline, MAV_BOOL_FALSE: the task becomes TASK_STATE_DECLINED with the reason the pilot gives, TASK_REASON_WEATHER, TASK_REASON_AIRSPACE, TASK_REASON_SAFETY, TASK_REASON_STAFFING, TASK_REASON_EQUIPMENT, TASK_REASON_LINK or TASK_REASON_POLICY, or, without one, TASK_REASON_DECLINED_BY_OPERATOR; the task's event log records that the pilot declined it. No answer: no request waits indefinitely for a decision. On a time line from pending to the deadline, after a configured time the manager may decline it with TASK_REASON_STAFFING, and at the deadline it expires, TASK_STATE_EXPIRED.">
</p>

<p align="center"><em>Figure 15. The remote pilot in command accepts or declines a task that waits in TASK_STATE_PENDING_CONFIRMATION. Without an answer, the task expires at its deadline, or the manager may decline it earlier.</em></p>

### 3.7 Cancellation and release

```xml
<entry value="5401" name="MAV_CMD_TASK_CANCEL" command="true">
  <wip since="2026-12"/>
  <!-- This command is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Cancel or end a task on a task manager, or release one of its aircraft.
    Accepted from the task's requester and from the remote pilot in command of the task; where the task's aircraft are under several remote pilots, each acts for the aircraft under its command. Must be addressed to one component: a command with target_system or target_component 0 is ignored. A task that has not taken off is cancelled without takeoff; an active task ends and its aircraft return to the recovery site under the manager's normal procedure (it is not an instruction to land immediately or to stop motors). A task that had reached the scene ends as TASK_STATE_COMPLETED with TASK_REASON_RELEASED (requester) or TASK_REASON_CANCELLED_BY_OPERATOR (remote pilot); otherwise it ends as TASK_STATE_CANCELLED.
    With Aircraft set, only that aircraft is released: the manager no longer uses it for the task and does not replace it, it returns if it has taken off, and its report ends with aircraft_reason TASK_REASON_RELEASED (TASK_REASON_CANCELLED_BY_OPERATOR from the remote pilot). Releasing the last aircraft that serves the task ends the task as a cancellation of the whole task does. A released aircraft is not assigned to the task again, so a delayed copy of the command has no further effect. A remote pilot's cancellation or release also withdraws that pilot's acceptance of the task.
    If the requester cancels a task key the manager has no record of, the manager records the key as cancelled (TASK_STATE_CANCELLED, TASK_PHASE_NONE, TASK_STATUS_FLAGS_RECORDED_UNKNOWN) and accepts: a delayed copy of the request is then answered with that status and never executed. The record is kept like a terminal record.
    MAV_RESULT_ACCEPTED means the cancellation was accepted, not that the aircraft has returned: the task's TASK_STATUS reports what happens.
    Repeating the command is harmless: a cancellation of a task that is already ending or has ended has no further effect and is accepted, and a release of an aircraft that is already released, or whose assignment is ending or has ended, is accepted and marks the aircraft as released for the rest of the task, so that a delayed copy has no further effect. With Only If Not Started, a task the manager has a record of is answered by whether it ever became active (for a chained manager, whether a downstream task is known to have; see below): MAV_RESULT_ACCEPTED if it never did, otherwise MAV_RESULT_DENIED with TASK_COMMAND_ERROR_ALREADY_STARTED, whatever its current state. A chained manager refuses it at once with TASK_COMMAND_ERROR_ALREADY_STARTED when one of its downstream tasks is known to be active. When one is active only as a precaution, it forwards the cancellation, keeps it in force, sends the task to no other manager and ends the command with MAV_RESULT_TEMPORARILY_REJECTED (the outcome is unknown). Otherwise it forwards it to the managers it sent the task to, and answers MAV_RESULT_IN_PROGRESS until they have answered. A manager that has not answered within the chained manager's link-loss timeout (a configured time) counts as one that cannot be reached. When every downstream manager has accepted, its own task is cancelled. When one refuses because its task has started, the chained manager refuses with the same error: the accepted parts end with aircraft_reason TASK_REASON_CANCELLED_BY_REQUESTER, and the task goes on with the others. If a manager downstream cannot be reached, it ends the command with MAV_RESULT_TEMPORARILY_REJECTED (the outcome is unknown), keeps the forwarded cancellation in force, and sends the task to no other manager. A key the manager has no record of is recorded as cancelled with TASK_STATUS_FLAGS_RECORDED_UNKNOWN and accepted: this proves that the task never started only if the requester first sent the key after TASK_MANAGER_STATUS.record_horizon_usec, with both clocks' uncertainty added.
    Refusals give the reason in COMMAND_ACK.result_param2 (TASK_COMMAND_ERROR). A cancellation from the remote pilot for a key the manager does not know is refused with MAV_RESULT_FAILED and TASK_COMMAND_ERROR_NO_SUCH_TASK.
  </description>
  <param index="1" label="Task ID" minValue="1" maxValue="16777215" increment="1">Task ID (TASK_REQUEST.task_id).</param>
  <param index="2" label="Requester System" minValue="0" maxValue="255" increment="1">System ID of the task's requester. 0: the sender of this command.</param>
  <param index="3" label="Requester Component" minValue="0" maxValue="255" increment="1">Component ID of the task's requester. 0: the sender of this command.</param>
  <param index="4" label="Only If Not Started" enum="MAV_BOOL">MAV_BOOL_TRUE: cancel only if the task has never been active (otherwise reject with TASK_COMMAND_ERROR_ALREADY_STARTED). MAV_BOOL_FALSE: cancel in any state. Values not equal to 0 or 1 are invalid.</param>
  <param index="5" label="Aircraft" minValue="0" maxValue="255" increment="1">System ID of one aircraft of the task to release. 0: the whole task; from a remote pilot, every aircraft of the task under its command, or the whole task when no aircraft is assigned yet or every aircraft of the task is under its command. An aircraft that has never had an assignment in the task is refused with MAV_RESULT_DENIED and TASK_COMMAND_ERROR_NOT_ASSIGNED, and one under another pilot's command with MAV_RESULT_NOT_IN_CONTROL. Only If Not Started applies to the whole task only: together with an aircraft, the command is refused with MAV_RESULT_DENIED and TASK_COMMAND_ERROR_INVALID. A refused command changes nothing, with two exceptions at a chained manager: a cancellation it has forwarded may still take effect downstream, and a refusal with TASK_COMMAND_ERROR_ALREADY_STARTED ends the parts whose downstream managers accepted the cancellation.</param>
</entry>
```

```xml
<enum name="TASK_COMMAND_ERROR">
  <wip since="2026-12"/>
  <!-- This enum is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Reason a task command (MAV_CMD_TASK_CANCEL or MAV_CMD_TASK_RESPOND) was refused, reported in COMMAND_ACK.result_param2. Extensions use values 128 to 191 (other dialects) and 192 to 254 (private); a receiver treats a value it does not know as a failure without a specific reason.</description>
  <entry value="0" name="TASK_COMMAND_ERROR_UNKNOWN">
    <description>Unknown or not given.</description>
  </entry>
  <entry value="1" name="TASK_COMMAND_ERROR_NO_SUCH_TASK">
    <description>The manager has no task with this key.</description>
  </entry>
  <entry value="2" name="TASK_COMMAND_ERROR_ALREADY_TERMINAL">
    <description>The task is already in a terminal state.</description>
  </entry>
  <entry value="3" name="TASK_COMMAND_ERROR_ALREADY_STARTED">
    <description>The task has started and the command asked to act only before start.</description>
  </entry>
  <entry value="4" name="TASK_COMMAND_ERROR_NOT_PENDING">
    <description>The task, or the aircraft named in the command, is not waiting for confirmation.</description>
  </entry>
  <entry value="5" name="TASK_COMMAND_ERROR_REVISION_CHANGED">
    <description>The task's revision in force differs from the one given in the command: the pilot must review the current revision.</description>
  </entry>
  <entry value="6" name="TASK_COMMAND_ERROR_NOT_ASSIGNED">
    <description>The aircraft named in the command (param 5 of MAV_CMD_TASK_CANCEL, param 7 of MAV_CMD_TASK_RESPOND) has never had an assignment in the task. Sent with MAV_RESULT_DENIED.</description>
  </entry>
  <entry value="7" name="TASK_COMMAND_ERROR_INVALID">
    <description>The parameters are inconsistent, for example Only If Not Started together with an aircraft. Sent with MAV_RESULT_DENIED.</description>
  </entry>
</enum>
```

- The requester and the remote pilot in command of the task (1.2) can end it.
- Where the task's aircraft are under several remote pilots, each pilot ends the task for the aircraft under its command. The task then ends when no aircraft serves it any more. A pilot ends the whole task when no aircraft is assigned yet or every aircraft of the task is under its command.
- A pilot's cancellation or release also withdraws its acceptance. The manager then assigns no further aircraft under that pilot's command to the task unless the pilot accepts a new proposal.
- A manager must accept a cancellation in any readiness state. Ending a task never waits for a check that a new task would need.
- Before takeoff the task is cancelled without flying. After takeoff the aircraft returns to its recovery site under the manager's normal procedure. A cancellation is not an instruction to land immediately, to stop the motors or to terminate the flight. Those stay with the remote pilot and the flight stack's own commands.
- A task that has reached the scene ends as `TASK_STATE_COMPLETED` with `TASK_REASON_RELEASED` (the normal way a dispatcher releases the aircraft). A task cancelled before reaching the scene ends as `TASK_STATE_CANCELLED`. When the remote pilot ends the task, the reason is `TASK_REASON_CANCELLED_BY_OPERATOR`.
- `MAV_RESULT_ACCEPTED` means only that the cancellation was accepted. The task's `TASK_STATUS` reports the actual effect, up to landing. Repeating a cancellation is harmless: for a task that is already ending or has ended, it has no further effect and is accepted.
- **Releasing one aircraft.** With param 5 set to the system ID of one of the task's aircraft, `MAV_CMD_TASK_CANCEL` releases that aircraft alone.
  - The manager stops using it for the task and does not replace it, even for continuous coverage. It does not assign the aircraft to the task again.
  - The aircraft returns if it has taken off. Its report ends with `aircraft_reason` `TASK_REASON_RELEASED` (`TASK_REASON_CANCELLED_BY_OPERATOR` when its pilot releases it).
  - If fewer aircraft than `aircraft_min` then serve the task, the task reports `TASK_STATUS_FLAGS_BELOW_MINIMUM`. Releasing the last aircraft that serves the task ends the task, as a cancellation of the whole task does.
  - An aircraft that has never had an assignment in the task is refused with `MAV_RESULT_DENIED` and `TASK_COMMAND_ERROR_NOT_ASSIGNED`, and one under another pilot's command with `MAV_RESULT_NOT_IN_CONTROL`.
  - A release of an aircraft that is already released, or whose assignment is ending or has ended, is accepted. It marks the aircraft as released for the rest of the task, so a delayed copy of the command has no further effect.
  - `Only If Not Started` applies to the whole task only: together with an aircraft, the command is refused with `MAV_RESULT_DENIED` and `TASK_COMMAND_ERROR_INVALID`, and changes nothing.
- **Cancellation for certainty.** The requester can cancel a key the manager has no record of (a request that never arrived, or has not arrived yet). The manager records that key as cancelled, marks the record with `TASK_STATUS_FLAGS_RECORDED_UNKNOWN`, and accepts. A delayed copy of the request is then answered with the cancelled status and never executed.
  - The record is kept like a terminal record: for at least `record_retention`, and across restarts when `TASK_MANAGER_CAP_FLAGS_PERSISTENT_RECORDS` is set.
  - With `Only If Not Started` set, a refusal with `TASK_COMMAND_ERROR_ALREADY_STARTED` proves that the task became active, even if it has since ended.
  - If the manager knew the key, an accepted cancellation proves that the task never flew and never will. The same holds if the requester first sent the key after the manager's `record_horizon_usec` (with both clocks' uncertainty added). For an older key, the manager may have forgotten a task that flew, and the outcome stays unknown.
  - A chained manager refuses at once with `TASK_COMMAND_ERROR_ALREADY_STARTED` when one of its downstream tasks is known to be active. When one is active only as a precaution, it forwards the cancellation and keeps it in force. It then answers `MAV_RESULT_TEMPORARILY_REJECTED`, as when a manager cannot be reached.
  - Otherwise the chained manager answers `MAV_RESULT_IN_PROGRESS` until the managers it sent the task to have answered, then with the final result. If one of them refuses because its task has started, the chained manager refuses too. In that case, the parts that the others cancelled end (see Arrangements of managers). `MAV_RESULT_TEMPORARILY_REJECTED`, when one of them cannot be reached, proves nothing, and the forwarded cancellation still takes effect if it arrives (3.10).
- The result reason enum `TASK_COMMAND_ERROR` is reported in `COMMAND_ACK.result_param2` and is added to the consistency-check allowlist, like `DOCK_ACTION_ERROR`.

### 3.8 Start deadline and time

A request can wait in many places before it reaches the component that launches. A cellular network, a message broker, a gateway or a dock controller that is still busy can hold it. So can a queue that empties only when an outage ends. A dispatcher's local timeout cannot recall it.

`latest_start_usec` gives the receiver the deadline. Every request carries a deadline; planned tasks use a later one. The manager must not start the task with any of its aircraft after that UTC time, for any attempt and not only the first. After that time it commands no arming or takeoff for the task, and starts flying no aircraft that is already in the air for it. There is one exception, for continuous coverage (below).

The manager reports a task that missed its start deadline as `TASK_STATE_EXPIRED` when no aircraft was ever started for it. When a launch attempt did not leave the ground, it reports `TASK_STATE_FAILED` with `TASK_REASON_DEADLINE`.

- The manager compares its UTC time with the deadline, allowing for the uncertainty of its time source. It starts only if it is certain the deadline has not passed.
- A manager without valid UTC declines tasks that carry a deadline (`TASK_REASON_TIME_UNAVAILABLE`) and reports `TASK_READINESS_FLAGS_TIME` instead of guessing the time.
- Valid UTC does not need continuous GNSS, which can be jammed or blocked. A clock that was synchronized stays usable while it holds over. It can be synchronized by GNSS, by network time, or from a ground station's `SYSTEM_TIME` with `TIMESYNC` to measure the link delay. At 20 ppm, a typical crystal tolerance, it drifts by about 0.07 s per hour, small next to a deadline of tens of seconds.
- The manager tracks how its time uncertainty grows, using its oscillator's specification. It declines deadline tasks only when the uncertainty is too large to tell whether a deadline has passed.
- A requester sets the deadline from its own need. For an emergency response, that is typically tens of seconds to a few minutes after sending. A planned task uses a later deadline.
- With several aircraft, the manager adds aircraft up to `aircraft_max`, or sends one in place of an aircraft that left, only before the deadline. The one exception is a relief for a `TASK_STATE_ACTIVE` task with `TASK_REQUEST_FLAGS_CONTINUOUS`, in place of an aircraft that has served the task on scene. It applies only if the relief can reach the scene before `on_scene_duration` ends. The requester asked for the scene in view without a gap for that long. The task is also live and can be ended at any time.
- With several aircraft, an aircraft that cannot start before the deadline ends its assignment with `aircraft_reason` `TASK_REASON_DEADLINE`. The task expires only if none of its aircraft started.

<p align="center">
  <img src="0021-drone-as-first-responder/deadline.svg" alt="A time axis from 0 to 300 seconds after the requester sent TASK_REQUEST, labeled every 60 seconds with minor ticks every 20 seconds. At the top left, the requester's screen and the words: the requester sends TASK_REQUEST at 0 s, with an arrow to the start of the axis. At the top center, a stopwatch and latest_start_usec, send time + 120 s, mark the deadline: a red line down to 120 s on the axis, whose label is red. Before it lies a green zone, may start, with a check mark; after it a red zone, must not start, with a padlock. Three numbered cases run as lanes, each with a small scene on its left. Case 1, delivered at once: the scene shows a dock on a city rooftop with its lid open and the aircraft lifting off. On the axis, the request is sent at 0 s, the dock prepares from 2 to 20 s, and the aircraft takes off at 22 s from an open dock drawn above that point, labeled takeoff at 22 s; an orange flight line runs to the end of the axis, labeled flying the task: TASK_STATE_ACTIVE. Case 2, the remote pilot answers late: the scene shows the remote pilot with a headset at a desk, a monitor with the incident on a map, and an amber clock on the wall. On the axis, an amber bar, pending, waits for the remote pilot, runs from 2 to 95 s; the remote pilot accepts at 95 s with MAV_CMD_TASK_RESPOND, marked by a green check; the dock prepares from 95 to 118 s. A marker at 118 s is magnified in an inset headed now 118 s ± 3 s: a bar from 115 s to 121 s with a dot at 118 s is crossed by the red deadline at 120 s, and its last second, past 120 s, is red; a stopwatch dial shows the same span as a wedge across a red deadline tick; the inset ends with reaches past 120 s. Beside it, under the words never arms and a red cross, the open dock holds the aircraft on its pad, and the task ends as TASK_STATE_EXPIRED. Case 3, held in a queue in an outage: the scene shows a gateway with a queue of three messages, a link cut by a red cross labeled outage, and a radio mast. On the axis, a dashed line, queued during an outage, runs from 0 s past the deadline, with the request among three envelopes in a queue at 150 s, and ends at a red dot: arrives at 260 s, declined. Above it, the dock stays closed with the aircraft inside, and the reply is TASK_STATE_DECLINED with TASK_REASON_DEADLINE. A key below explains the marks: request sent, dock prepares, waits for the remote pilot, held in a queue, takeoff, flight, arrives and is declined, and the manager's time ± its uncertainty.">
</p>

<p align="center"><em>Figure 16. A late request never launches. The manager starts a task only if its UTC time plus its time uncertainty is before latest_start_usec.</em></p>

Message signing does not provide this bound. MAVLink 2 signing drops a signed copy that arrives after a newer message on the same stream. On a new stream, it drops one that is more than a minute old (the default limit in the reference C library). Idempotent requests make those drops harmless.

But signing sees only the MAVLink part of the path. A request that waited in a dispatch queue or a cloud service before a bridge turned it into a MAVLink message carries a fresh signature. The deadline travels in the request so that it holds end to end.

This relies on synchronized clocks. RFC 9 ([mavlink/rfcs#9](https://github.com/mavlink/rfcs/pull/9), 2018) proposed stamping commands with vehicle time and UTC so that commands delayed in satellite queues are rejected. It was closed in 2019 without adoption.

This proposal applies the same idea only to the start of a task, enforced by the receiver. When the receiver has no valid time, it declines explicitly. DFR is a case where the assumption holds: docks and aircraft keep GNSS time, dispatch systems keep network time, and the deadline is coarse. Where the assumption fails, the rule above makes the manager refuse rather than start late (see Alternatives).

### 3.9 Updates, re-tasking and pre-emption

- **Updates.** A requester can correct a task by sending the same key with a higher revision. Examples of corrections are a better location from CAD, a larger search radius and a merged incident reference. The manager applies the update if the task is updatable (`TASK_STATUS_FLAGS_UPDATABLE`). The reply shows the revision in force, so a requester sees at once whether its update was applied.
  - Every field except `task_type`, `group_id`, `group_size` and the flags may change. `TASK_REQUEST_FLAGS_CONTINUOUS` may change too, and `latest_start_usec` may only be brought forward.
  - An update can change the number of aircraft, the launch docks and the time on scene. Raising `on_scene_duration` lengthens continuous coverage, and needs no new aircraft when it is applied. Aircraft that an update adds still respect the start deadline. So after the deadline, an update that needs another aircraft is not applied. An update that lowers `aircraft_max` below the aircraft serving the task returns the extra ones (`aircraft_reason` `TASK_REASON_RELEASED`).
  - An update the manager cannot apply in full is not applied, and the task keeps its revision. An update never re-starts a finished task. An update to a task that waits for the pilot is presented to the pilot as a new decision (3.6).
  - Updates are meant for corrections. A manager may refuse a change of target that comes within a configured minimum interval of the last one it applied (for example 30 s). It reports the refusal with the "task update not applied" event. Continuous steering stays with the remote pilot and the flight stack's own commands.
- **Pre-emption.** Agencies re-route an aircraft in flight to a higher-priority call. A requester does this by sending the same manager a new task with `TASK_REQUEST_FLAGS_PREEMPT` and `preempt_task_id` naming its active task.
  - The old task keeps running until the new one becomes active. It then ends with `TASK_REASON_PREEMPTED` (`TASK_STATE_COMPLETED` if it had reached the scene, `TASK_STATE_CANCELLED` otherwise). The aircraft flies the new task from where it is, without returning in between.
  - With several aircraft, the new task takes over as many of the old task's aircraft as it needs, up to its `aircraft_max`. The others return, and the old task reaches its terminal state when they are settled (3.4).
  - If the new task is declined, expires or is cancelled first, the old one continues unchanged. An airborne aircraft is therefore never left without a task.
  - Pre-empting a task that belongs to another requester is a coordination decision between the requesters and is outside this protocol. Such a request is declined with `TASK_REASON_INVALID`.
- **Relief.** On a long incident a second aircraft takes over from the first, which needs to recharge. A request with `TASK_REQUEST_FLAGS_CONTINUOUS` has the manager do this within the task (3.3).
  - Without that flag, relief takes two tasks: the requester sends the relief task, waits for `TASK_PHASE_ON_SCENE` and `TASK_STATUS_FLAGS_TARGET_IN_VIEW` from it, then releases the first task. Until then the first task keeps the scene.
  - When the two tasks are at different managers, a task never moves between them by itself. In that case the requester gives each task its own altitude layer while both aircraft are on scene (3.13).

### 3.10 Link loss, restarts and reconciliation

DFR links (cellular networks, mesh and point-to-point radios, satellite links) can fail or degrade in the situations DFR responds to. Such situations include storms, fires, crowded events, and power and network outages. A link may be lost, disrupted, intermittent or limited in bandwidth, so the protocol assumes that any message can be lost, repeated, reordered or delayed.

A requester that sends a request and gets no answer does not know whether an aircraft is flying. It can find out safely as follows:

1. **Resend.** Resending the same request is safe (3.2). Requesters resend until they receive `TASK_STATUS` for the key. The timeout starts at about twice the link's round-trip time and doubles after each unanswered try, up to a ceiling such as 30 s. Once the deadline has passed, a resend can no longer start the task, so the requester only asks for the status.
2. **Ask.** When the link returns, the requester asks for the status. It sends `MAV_CMD_REQUEST_MESSAGE` for `TASK_STATUS` with param2 = task ID and param3, param4 = its own system and component IDs.
   - The manager answers with the reports of every assignment that has not ended, in `aircraft_index` order. When none remains, it answers with the report with the highest `aircraft_index`, or with `TASK_STATE_NO_RECORD`. `aircraft_count` says how many assignments exist, and param5 = `aircraft_index` + 1 asks for one report.
   - Answering one request with several messages extends the use of `MAV_CMD_REQUEST_MESSAGE`. The manager sends them at the message interval it uses for `TASK_STATUS` on that link.
   - A requester that was cut off for a while also asks for `TASK_MANAGER_STATUS`. It recovers what happened in between from the events interface. `CURRENT_EVENT_SEQUENCE` shows which events it missed, and `REQUEST_EVENT` returns each one still buffered, or `RESPONSE_EVENT_ERROR` with the oldest one still available. The complete record stays in the manager's logs.
3. **Settle it.** If the requester needs certainty before sending another unit, it sends `MAV_CMD_TASK_CANCEL` with `Only If Not Started`.
   - `TASK_COMMAND_ERROR_ALREADY_STARTED` means the task became active, so the aircraft is flying it or has flown it.
   - An accepted cancellation of a task the manager knew means the task never flew and never will. An accepted cancellation of a key the manager did not know (`TASK_STATUS_FLAGS_RECORDED_UNKNOWN`) can mean the same. It does so only if the requester first sent the key after the manager's `record_horizon_usec`, with both clocks' uncertainty added. Otherwise the earlier outcome stays unknown.
   - A chained manager refuses at once with `TASK_COMMAND_ERROR_ALREADY_STARTED` when a downstream task is known to be active. When one is active only as a precaution, it forwards the cancellation and ends the command with `MAV_RESULT_TEMPORARILY_REJECTED`, as when a manager cannot be reached. Otherwise it answers `MAV_RESULT_IN_PROGRESS` while it waits for the managers it sent the task to, and then the final result.
   - When some of the managers downstream accepted and another refused, the parts they cancelled end and the task goes on with the parts that started. If one of them cannot be reached, the chained manager ends the command with `MAV_RESULT_TEMPORARILY_REJECTED`. The outcome is then unknown, so the requester escalates as below. The forwarded cancellation still takes effect if it arrives.
   - No answer, or an unknown earlier outcome, means the requester escalates to the remote pilot or the provider and treats the aircraft as possibly airborne.
4. **Never retry elsewhere automatically.** Sending the task to another unit while the first outcome is unknown is a new, deliberate decision. It accepts that two aircraft may fly.

<p align="center">
  <img src="0021-drone-as-first-responder/reconcile.svg" alt="A flow for a requester that sent TASK_REQUEST and has no TASK_STATUS, below a scene of the situation. In the scene, the requester's screen, titled Requester, shows key 43 marked possibly launched, with TASK_REQUEST sent and TASK_STATUS none yet. An arrow carries TASK_REQUEST to a dock with a weather mast on a rooftop. The TASK_STATUS reply from the dock is cut by a red cross, marked lost, and goes on only as a dotted line. Above the dock, the aircraft is drawn in dashed outline with a question mark, labeled possibly airborne. A banner reads: sent TASK_REQUEST, no TASK_STATUS yet; the task may have launched. Step 1: resend the same request, same key, revision and fingerprint; back off. A row of five envelopes with gaps that double and then stay the same shows that the wait doubles after each try, up to a ceiling. An arrow labeled status leads to follow its status, with a status report icon. When the link returns, step 2: ask for the status of the key, with a magnifier: MAV_CMD_REQUEST_MESSAGE for TASK_STATUS, task ID, requester system and component. An arrow labeled a status leads to follow it, in any state, terminal included. An arrow labeled no answer leads to the outcome unknown. TASK_STATE_NO_RECORD leads to step 3: settle it, with a red cancel sign: MAV_CMD_TASK_CANCEL with Only If Not Started. Its answers: MAV_RESULT_ACCEPTED for a newer key leads to never flew, never will; another unit may be sent, shown by a closed dock with its aircraft inside and a check. TASK_COMMAND_ERROR_ALREADY_STARTED leads to it became active; follow its status, shown by the aircraft. No answer, or an older key, leads to the outcome unknown. That red box reads: escalate to the remote pilot or the provider; treat as possibly airborne. It shows a person with a headset, with an arrow labeled escalate pointing up to them, and an open dock with the aircraft in dashed outline above it, labeled possibly airborne. An inset titled when the requester first sent the key defines newer and older keys on a time line: record_horizon_usec is marked on it and followed by an amber band labeled + both clocks' uncertainty; the line is red, older key, up to the end of the band, and green, newer key, after it, with an envelope on each part. Step 4, a red banner: never send the task to another unit as an automatic retry. Sending it to another unit while the first outcome is unknown is a new, deliberate decision that accepts that two aircraft may fly. Beside it, a dock whose aircraft is drawn dashed with a question mark, labeled outcome unknown, and a dashed arrow labeled automatic retry toward another unit's dock, struck through with a red cross.">
</p>

<p align="center"><em>Figure 17. Finding out what happened after a lost reply.</em></p>

A chained manager (see Arrangements of managers) follows these steps toward the managers it sends tasks to. It answers its own requesters only from what the managers downstream have confirmed (see Arrangements of managers). Step 4 holds at every hop.

`TASK_STATE_NO_RECORD` needs care. A manager that restarted without persistent records, or deleted a record after its retention, cannot know about the tasks it forgot.

`TASK_MANAGER_STATUS.record_horizon_usec` says since when the manager's records are complete. A key unknown to the manager and first sent after that time, with both clocks' uncertainty added, was not received. It may still arrive, which step 3 settles. A key first sent before then has an unknown outcome. Managers should keep task records across restarts (`TASK_MANAGER_CAP_FLAGS_PERSISTENT_RECORDS`) so that the answer is always definite.

Each link of a unit has a fixed behavior when it is lost (Figure 18):

<p align="center">
  <img src="0021-drone-as-first-responder/links.svg" alt="On the left and in the middle, the systems of a DFR unit as cards. Dispatch (CAD), with calls, incidents and units, drawn as a monitor with a map and a headset, is outside MAVLink and feeds the requester along a dashed gray line labeled outside MAVLink. The requester, dispatch or operations software, a CAD bridge or a GCS, is drawn as a monitor with a map. The remote pilot station, remote pilot in command, in control of the aircraft, is drawn as a laptop showing the QGroundControl logo. The task manager, drawn as a processor chip, runs on the aircraft, at the dock or in a gateway, shown by small drawings of an aircraft, a dock and a gateway. Observers, a CAD unit board, a map, a TAK bridge and records, read only, drawn as a tablet with the TAK logo and two pages of records, receive the task manager's broadcast status along a dashed indigo arrow. A dashed indigo line with a hollow circle, labeled confirmation, joins the remote pilot station and the task manager. On the right, the site seen from the side: sky, clouds, a far skyline and a street. High up, the aircraft, whose flight stack is for example PX4 or ArduPilot, shown by their logos. On a rooftop below it, the dock with its lid open and a mast that carries the weather sensors and an RTK base antenna; a landing aid, a sensor on the pad, looks up at the aircraft. On a lower roof to the left, an alternate landing site with a rally flag marked R. Five numbered solid indigo links, each with its number beside it: 1, requester to task manager; 2, remote pilot station to aircraft; 3, task manager to aircraft; 4, task manager to dock; 5, dock to aircraft, a local link from the dock's body to the aircraft. Below, a key headed by the MAVLink logo and traffic on each link, with a legend of the line styles: numbered link, confirmation or broadcast, outside MAVLink. 1, requester to task manager: TASK_REQUEST, TASK_STATUS, TASK_MANAGER_STATUS, TASK_ESTIMATE, MAV_CMD_TASK_CANCEL, MAV_CMD_REQUEST_MESSAGE and events; 2, remote pilot station to aircraft: CONTROL_STATUS and the standard modes, commands and telemetry; 3, task manager to aircraft: MAV_CMD_DO_REPOSITION and the standard modes, missions and telemetry, when they are separate systems; 4, task manager to dock: MAV_CMD_DO_DOCK, DOCK_INFO, DOCK_STATUS and GROUND_WEATHER; 5, dock to aircraft, local: DOCK_STATUS, MAV_CMD_DO_DOCK, LANDING_TARGET and GPS_RTCM_DATA; and, marked with a hollow circle, pilot station to task manager: TASK_STATUS, MAV_CMD_TASK_RESPOND, MAV_CMD_TASK_CANCEL and events. A last note, by a heartbeat trace: MAV_TYPE_GCS heartbeats toward the aircraft come only from the remote pilot station (1.1), so the aircraft still detects the loss of link 2; requesters, bridges and observers send none.">
</p>

<p align="center"><em>Figure 18. The MAVLink links of a DFR unit, numbered as in the table below. Logos name example implementations.</em></p>

| Link lost | What continues | What is reported | When the link returns |
|---|---|---|---|
| 1. Requester to task manager | The task, unchanged: losing the requester's link never changes a task by itself. The remote pilot stays in command and the manager keeps its records | Nothing reaches the requester, which treats its tasks as possibly launched | The requester asks for the status of its tasks and recovers the events it missed (step 2) |
| 2. Remote pilot station to aircraft (command and control) | The flight stack's lost-link action, set before flight, after its timeout | The phase that matches what the aircraft does (`TASK_PHASE_RETURNING` for a return, `TASK_PHASE_LANDING` for a landing, unchanged for a hold or for continuing), with `TASK_REASON_LINK` (in `aircraft_reason` when the task continues with other aircraft), once the action starts | The pilot takes control again; the manager does not resume the task by itself |
| 3. Task manager to aircraft, when they are separate systems | The aircraft's current mode or mission, under its own failsafes | `TASK_STATUS_FLAGS_AIRCRAFT_CONTACT_LOST` with the last known phase; no progress is inferred | The manager reports from its observations again; sequence numbers continue |
| 4. Task manager to dock | Tasks already flying; no launches from that dock. A dock left ready for launch or recovery returns to idle on its own (2.3), and an accepted task whose dock cannot be reached ends as `TASK_STATE_FAILED` with `TASK_REASON_LINK` (with aircraft at other docks, only the assignments at that dock end, with that reason in `aircraft_reason`) | `TASK_READINESS_FLAGS_DOCK` | Readiness is reassessed from `DOCK_STATUS` |
| 5. Dock to aircraft (local link) | The aircraft's return; it lands in the dock only after it has seen the dock ready for recovery, otherwise at an alternate (2.5) | Dock conditions in `DOCK_STATUS`, while the dock can still report | The dock prepares for recovery at the aircraft's request |
| 6. Chained manager to a manager downstream | The downstream task, unchanged | The downstream assignments with `TASK_STATUS_FLAGS_AIRCRAFT_CONTACT_LOST` and their last known phase; the chained manager's task is counted as possibly started and is not ended | The chained manager reconciles downstream (steps 2 and 3) |
| All links of a unit | The aircraft's lost-link action, and recovery to its dock or an alternate | Nothing until a link returns | Reconciliation as above |

`TASK_MANAGER_INFO` reports the flight stack's lost-link action (`link_loss_action`, `link_loss_timeout`), so that dispatch knows what the aircraft does when its command and control link drops. A manager that cannot confirm that a lost-link action is configured reports `TASK_READINESS_FLAGS_CONFIGURATION`. No link failure or recovery launches an aircraft. A request held in a queue during an outage cannot start after its deadline when the queue empties (3.8).

### 3.11 The remote pilot and the flight stack stay in charge

- The remote pilot can take direct control at any time, by changing mode, flying manually or sending commands. The manager detects this (for example from `CURRENT_MODE.intended_custom_mode` and the control status), stops steering, and sets `TASK_STATUS_FLAGS_OPERATOR_CONTROL`. It does not take control back on its own. The pilot ends the task with `MAV_CMD_TASK_CANCEL` or lands the aircraft. With several aircraft, this applies to the aircraft that the pilot took over, and the manager keeps flying the others.
- An aircraft under the pilot's direct control keeps its assignment and counts as serving the task. The manager neither steers it nor replaces it while the pilot flies it. When the pilot lands it or ends the task for it, its assignment ends with `aircraft_reason` `TASK_REASON_CANCELLED_BY_OPERATOR`, and it is not replaced.
- A flight stack failsafe (low battery, geofence, link loss) overrides the task. The manager reports the result: `TASK_PHASE_RETURNING` with the reason (`TASK_REASON_ENERGY`, `TASK_REASON_LINK`, `TASK_REASON_FAILSAFE`), then a terminal state when the aircraft has landed. With several aircraft, the failsafe of one aircraft is reported in its own report, with the reason in `aircraft_reason`. The task continues with the others (3.4).
- A manager never disables a flight stack safety function, never switches off anti-collision lights, and never commands flight termination (`MAV_CMD_DO_FLIGHTTERMINATION`).
- Losing a link moves no authority. When the remote pilot's station cannot be reached, neither the requester nor the manager gains the pilot's authority, and the aircraft follows its lost-link action.

### 3.12 Launch readiness

Dispatch decides which unit to send before any task exists. For each unit or fleet, it needs a current answer to these questions:

- Can you take a task now, and if not, why not?
- How soon would you be in the air?
- How far can you go, and for how long?

`TASK_MANAGER_STATUS` gives that answer; `TASK_MANAGER_INFO` describes the manager.

Figure 19 shows how dispatch sees that answer for several units, what each readiness flag means, and how a unit stays busy until its aircraft is secured.

<p align="center">
  <img src="0021-drone-as-first-responder/readiness.svg" alt="Four parts. Top left, a dispatch map with four units and a fleet around a new call, each a dock marker edged in its readiness color with a name tag. Unit 1 (green, ready) and Fleet 2 (green, ready), a capsule of three docks, two with an aircraft and one open and empty because its aircraft is on a task, flying off along a dashed orange track labeled on a task; the dashed green rings of their service_radius, labeled service_radius and drawn at their scale (3.2 km and 3.0 km), both contain the new call. Unit 3 (red, not ready) has its aircraft flying back to its open dock along a dashed orange track labeled returning. Unit 4 (red) sits under a storm cloud with rain and lightning. Unit 5 (gray, unknown) has a red clock labeled 48 s old. Top right, busy until recovered: Unit 3 through one task, each step with an icon. It reports NOT_READY and BUSY while the task is accepted, while it takes off, flies and is on scene, while it returns and lands, and while it is landed and securing. When the aircraft is secured, readiness is reassessed: NOT_READY with ENERGY while it charges, then READY once charged; time_until_ready gives the wait while it charges. Middle, a unit board: TASK_MANAGER_STATUS of each unit or fleet, as dispatch software lists it, with the age of each status. One column per unit, headed by its name in its readiness color and the age of its status: Unit 1, 2 s; Fleet 2, 4 s; Unit 3, 1 s; Unit 4, 3 s; Unit 5, 48 s, in red. Its rows are grouped by the questions dispatch asks: can it go now (readiness; aircraft_ready of aircraft_total), if not, why not (blockers, warnings), how soon in the air (time_to_launch, time_until_ready), how far, for how long (service_radius, endurance, cruise_speed), what would it send (aircraft_type), still current (validity). Unit 1: READY, 1 of 1, no blockers or warnings, 20 s, time_until_ready -, 3.2 km, 31 min, 15 m/s, QUADROTOR, 15 s. Fleet 2: READY, 2 of 3, no blockers, warning WEATHER, 30 s, -, 3.0 km, 26 min, 14 m/s, QUADROTOR, 15 s. Unit 3: NOT_READY, 0 of 1, blocker BUSY, time_to_launch -, time_until_ready 14 min, service_radius and endurance -, 15 m/s, QUADROTOR, 15 s. Unit 4: NOT_READY, 0 of 1, blocker WEATHER, 25 s, -, 9.6 km, 58 min, 22 m/s, VTOL_FIXEDROTOR, 15 s. Unit 5: UNKNOWN, its last values grayed: 1 of 1, no blockers or warnings, 30 s, -, 3.5 km, 33 min, 16 m/s, QUADROTOR, 15 s. Bottom, the seventeen TASK_READINESS_FLAGS with the MAVLink logo, each with a drawing and its meaning; the bits report blockers (the unit will not launch) and warnings (the remote pilot may accept them): AIRCRAFT, health or arming checks failing; NO_AIRCRAFT, no aircraft available to the unit; ENERGY, battery charge, temperature or health; DOCK, dock fault or the dock cannot launch, and a warning when a nearby dock is not heard; WEATHER, outside the unit's weather limits; AIRSPACE, no authorization or a restriction; LINK, command, control or video link; NAVIGATION, navigation (GNSS, RTK) not ready; REMOTE_ID, Remote ID not ready; OPERATOR, no remote pilot available or in control; MAINTENANCE, out of service for maintenance; BUSY, committed to a task or not yet secured; RECOVERY_SITE, no usable dock, landing site or alternate; CONFIGURATION, lost-link action, geofence or area unset; TIME, UTC too uncertain for deadlines; POLICY, operating policy hold; PAYLOAD, primary camera or payload not ready. A last box with a check says what the readiness values mean: READY, every input assessed, no blocker; NOT_READY, at least one blocker; UNKNOWN, not assessed, or status too old.">
</p>

<p align="center"><em>Figure 19. Launch readiness as dispatch sees it: TASK_MANAGER_STATUS tells, for each unit or fleet, whether it can take a task now and with how many aircraft, how soon and how far, and if not, why not. A unit stays busy until its aircraft is secured; enum prefixes are omitted outside the flag list.</em></p>

```xml
<message id="523" name="TASK_MANAGER_INFO">
  <wip since="2026-12"/>
  <!-- This message is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Static information about a task manager. Sent on request (MAV_CMD_REQUEST_MESSAGE) by a component that sets MAV_PROTOCOL_CAPABILITY_TASK_MANAGER. The manager also broadcasts it whenever its content changes.</description>
  <field type="uint32_t" name="capabilities" enum="TASK_MANAGER_CAP_FLAGS">Capabilities.</field>
  <field type="uint32_t" name="supported_features" enum="TASK_FEATURE_FLAGS">Optional TASK_REQUEST fields the manager applies.</field>
  <field type="uint32_t" name="record_retention" units="s">Minimum time the manager keeps the record of a task after it reaches a terminal state. A requester must not reuse a task ID within this time.</field>
  <field type="uint16_t" name="link_loss_timeout" units="s" invalid="UINT16_MAX">Time without the command and control link after which the aircraft takes its lost-link action, as configured. A fleet manager reports the longest timeout of its aircraft. UINT16_MAX: unknown, or not known for every aircraft of a fleet.</field>
  <field type="uint16_t" name="aircraft_caps" enum="TASK_AIRCRAFT_CAP_FLAGS">Capabilities that at least one of the manager's aircraft offers, so that a requester can check them before it asks (TASK_REQUEST.required_aircraft_caps). Each bit is offered by at least one aircraft, not necessarily the same one, so a request that requires several capabilities may still be declined.</field>
  <field type="uint8_t" name="link_loss_action" enum="TASK_LINK_LOSS_ACTION">Predetermined lost-link action of the manager's aircraft, as configured. A fleet manager reports the action common to all its aircraft, or TASK_LINK_LOSS_ACTION_UNKNOWN if they differ.</field>
</message>
<message id="524" name="TASK_MANAGER_STATUS">
  <wip since="2026-12"/>
  <!-- This message is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Launch readiness and current commitment of a task manager. Broadcast by the manager at 0.2 Hz to 1 Hz (or at the interval a receiver sets with MAV_CMD_SET_MESSAGE_INTERVAL) and immediately on a change of readiness, blockers, warnings, aircraft_ready, active task or pending_tasks.
    Readiness is the manager's statement about launching a new task now. It aggregates the aircraft, the dock, the environment and the operating conditions; for the aircraft it relies on the flight stack's own health and arming checks, which remain authoritative for arming. A fleet manager reports for its fleet: a blocker only when it holds back every aircraft, a condition that holds back some aircraft as a lower aircraft_ready, and the aircraft, the dock and the quantities of the aircraft it would launch next (when it has not chosen, of the ready aircraft with the shortest time_to_launch, with service_radius measured from that aircraft's dock).</description>
  <field type="uint64_t" name="time_usec" units="us" invalid="0">Timestamp (UNIX Epoch time). 0: no valid UTC time.</field>
  <field type="uint64_t" name="record_horizon_usec" units="us" invalid="0">UNIX Epoch time since which the manager holds a record of every task request it received: the later of its last restart without persistent records and the latest end time of any terminal record it has deleted. 0: unknown (no key can be shown to be unsent).</field>
  <field type="uint32_t" name="blockers" enum="TASK_READINESS_FLAGS">Known conditions that prevent launching a new task.</field>
  <field type="uint32_t" name="warnings" enum="TASK_READINESS_FLAGS">Known conditions that degrade a new task without preventing it.</field>
  <field type="uint32_t" name="active_task_id" invalid="0">ID of the task that currently holds the unit (accepted or active). 0: none, and always 0 for a fleet manager (TASK_MANAGER_CAP_FLAGS_FLEET), whose tasks are reported only in TASK_STATUS.</field>
  <field type="uint16_t" name="time_to_launch" units="s" invalid="UINT16_MAX">Expected time from accepting a task to takeoff. UINT16_MAX: unknown.</field>
  <field type="uint16_t" name="time_until_ready" units="s" invalid="UINT16_MAX">Expected time until the unit, or for a fleet the first aircraft, is ready, when not ready (for example charging). UINT16_MAX: unknown or not applicable.</field>
  <field type="uint16_t" name="endurance" units="s" invalid="UINT16_MAX">Expected flight time available for a new task, keeping the energy reserve. UINT16_MAX: unknown.</field>
  <field type="uint16_t" name="service_radius" units="dam" invalid="0">Estimated distance from the unit's location (its dock or home position) within which a new task can be served and returned from, keeping the energy reserve. 0: unknown.</field>
  <field type="uint16_t" name="cruise_speed" units="cm/s" invalid="0">Typical ground speed in transit, for arrival time estimates. 0: unknown.</field>
  <field type="uint16_t" name="validity" units="s" invalid="0">Time after time_usec during which this status may be relied on if no newer one arrives. The manager sets it to at least three times its current send interval on the link. Receivers treat readiness as unknown when it has passed (measured from arrival if time_usec is 0). 0: not stated; receivers assume 15 s.</field>
  <field type="uint8_t" name="readiness" enum="TASK_READINESS">Readiness to launch a new task.</field>
  <field type="uint8_t" name="aircraft_total" invalid="0">Number of aircraft the manager serves: 1 for a unit with one aircraft. 0: unknown.</field>
  <field type="uint8_t" name="aircraft_ready" invalid="UINT8_MAX">Number of aircraft that could launch a new task now, each with everything it needs to launch. UINT8_MAX: unknown.</field>
  <field type="uint8_t" name="active_task_requester_system_id" invalid="0">System ID of the requester of the active task. 0: none, and for a fleet manager.</field>
  <field type="uint8_t" name="active_task_requester_component_id" invalid="0">Component ID of the requester of the active task. 0: none, and for a fleet manager.</field>
  <field type="uint8_t" name="aircraft_system_id" invalid="0">System ID of the aircraft the manager would launch next (or is flying). 0: none or unknown.</field>
  <field type="uint8_t" name="aircraft_type" enum="MAV_TYPE" invalid="MAV_TYPE_GENERIC">Type of that aircraft, so that dispatch knows what kind of aircraft would come. A fleet whose aircraft are all of one type reports that type even when it chooses the aircraft at acceptance; a mixed fleet that has not chosen reports MAV_TYPE_GENERIC. MAV_TYPE_GENERIC: unknown. A MAV_TYPE value the receiver does not know is shown as an aircraft of unknown type.</field>
  <field type="uint8_t" name="dock_system_id" invalid="0">System ID of the dock the aircraft launches from and recovers to. 0: none or unknown.</field>
  <field type="uint8_t" name="pending_tasks">Number of tasks in TASK_STATE_PENDING_CONFIRMATION or waiting for the rest of their group (TASK_STATE_RECEIVED), plus accepted tasks other than active_task_id (fleet managers: all accepted tasks not yet launched).</field>
</message>
```

```xml
<enum name="TASK_READINESS">
  <wip since="2026-12"/>
  <!-- This enum is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Whether a task manager can accept and launch a new task now (TASK_MANAGER_STATUS.readiness); for a fleet manager, whether at least one of its aircraft could (TASK_MANAGER_STATUS.aircraft_ready). Extensions use values 128 to 191 (other dialects) and 192 to 254 (private); a receiver treats a value it does not know as TASK_READINESS_UNKNOWN.</description>
  <entry value="0" name="TASK_READINESS_UNKNOWN">
    <description>Not assessed or not known. Treat as not ready.</description>
  </entry>
  <entry value="1" name="TASK_READINESS_READY">
    <description>No known blocker: a task for one aircraft, of a supported type and within range, would be accepted (or presented to the remote pilot for confirmation) and launched. A fleet may accept a task for more aircraft, up to aircraft_ready, with the capabilities those aircraft have.</description>
  </entry>
  <entry value="2" name="TASK_READINESS_NOT_READY">
    <description>At least one blocker (TASK_MANAGER_STATUS.blockers).</description>
  </entry>
</enum>
<enum name="TASK_READINESS_FLAGS" bitmask="true">
  <wip since="2026-12"/>
  <!-- This enum is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Known conditions that prevent (TASK_MANAGER_STATUS.blockers) or degrade (TASK_MANAGER_STATUS.warnings) the launch of a new task. Extensions use bits 24 to 27 (other dialects) and 28 to 31 (private); a receiver treats a bit it does not know as a blocker in blockers and as a warning in warnings.</description>
  <entry value="1" name="TASK_READINESS_FLAGS_AIRCRAFT">
    <description>Aircraft health or arming checks are failing (details in the aircraft's health and arming checks report).</description>
  </entry>
  <entry value="2" name="TASK_READINESS_FLAGS_NO_AIRCRAFT">
    <description>No aircraft is available to the unit (for example none in the dock).</description>
  </entry>
  <entry value="4" name="TASK_READINESS_FLAGS_ENERGY">
    <description>Battery charge, temperature or health insufficient.</description>
  </entry>
  <entry value="8" name="TASK_READINESS_FLAGS_DOCK">
    <description>Dock fault or dock not able to launch (details in DOCK_STATUS).</description>
  </entry>
  <entry value="16" name="TASK_READINESS_FLAGS_WEATHER">
    <description>Weather outside the unit's operating limits.</description>
  </entry>
  <entry value="32" name="TASK_READINESS_FLAGS_AIRSPACE">
    <description>No airspace authorization, or a restriction is active.</description>
  </entry>
  <entry value="64" name="TASK_READINESS_FLAGS_LINK">
    <description>Command, control or video link not adequate.</description>
  </entry>
  <entry value="128" name="TASK_READINESS_FLAGS_NAVIGATION">
    <description>Navigation (for example GNSS or RTK) not ready.</description>
  </entry>
  <entry value="256" name="TASK_READINESS_FLAGS_REMOTE_ID">
    <description>Remote ID not ready.</description>
  </entry>
  <entry value="512" name="TASK_READINESS_FLAGS_OPERATOR">
    <description>No remote pilot in command available or in control.</description>
  </entry>
  <entry value="1024" name="TASK_READINESS_FLAGS_MAINTENANCE">
    <description>Out of service for maintenance.</description>
  </entry>
  <entry value="2048" name="TASK_READINESS_FLAGS_BUSY">
    <description>Committed to another task, or recovering from one (not yet secured).</description>
  </entry>
  <entry value="4096" name="TASK_READINESS_FLAGS_RECOVERY_SITE">
    <description>No usable recovery site (dock, landing site or alternate). As a warning: the aircraft cannot recover into its dock and recovers at an alternate, for example because nothing on the aircraft checks the dock before it lands.</description>
  </entry>
  <entry value="8192" name="TASK_READINESS_FLAGS_CONFIGURATION">
    <description>Required configuration missing (for example lost-link behavior, geofence or operating area not set).</description>
  </entry>
  <entry value="16384" name="TASK_READINESS_FLAGS_TIME">
    <description>UTC time not known within the uncertainty needed to enforce start deadlines (never synchronized, or held over for so long that its uncertainty is too large).</description>
  </entry>
  <entry value="32768" name="TASK_READINESS_FLAGS_POLICY">
    <description>Operating policy hold.</description>
  </entry>
  <entry value="65536" name="TASK_READINESS_FLAGS_PAYLOAD">
    <description>Primary camera or payload not ready.</description>
  </entry>
</enum>
<enum name="TASK_MANAGER_CAP_FLAGS" bitmask="true">
  <wip since="2026-12"/>
  <!-- This enum is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Task manager capabilities (TASK_MANAGER_INFO.capabilities). Extensions use bits 24 to 27 (other dialects) and 28 to 31 (private); a receiver treats a bit it does not know as a capability it does not use.</description>
  <entry value="1" name="TASK_MANAGER_CAP_FLAGS_OBSERVE_POINT">
    <description>Supports TASK_TYPE_OBSERVE_POINT.</description>
  </entry>
  <entry value="2" name="TASK_MANAGER_CAP_FLAGS_OBSERVE_AREA">
    <description>Supports TASK_TYPE_OBSERVE_AREA.</description>
  </entry>
  <entry value="4" name="TASK_MANAGER_CAP_FLAGS_CONFIRMATION">
    <description>Presents tasks to the remote pilot in command for confirmation and supports MAV_CMD_TASK_RESPOND.</description>
  </entry>
  <entry value="8" name="TASK_MANAGER_CAP_FLAGS_AUTO_ACCEPT">
    <description>May be configured to accept tasks without confirmation by the remote pilot.</description>
  </entry>
  <entry value="16" name="TASK_MANAGER_CAP_FLAGS_UPDATES">
    <description>Accepts updates (TASK_REQUEST with a higher revision).</description>
  </entry>
  <entry value="32" name="TASK_MANAGER_CAP_FLAGS_PREEMPT">
    <description>Supports TASK_REQUEST_FLAGS_PREEMPT.</description>
  </entry>
  <entry value="64" name="TASK_MANAGER_CAP_FLAGS_PERSISTENT_RECORDS">
    <description>Task records survive a restart of the manager.</description>
  </entry>
  <entry value="128" name="TASK_MANAGER_CAP_FLAGS_FLEET">
    <description>Serves more than one aircraft, wherever it runs (for example on the controller of a dock that holds several aircraft, on a site computer that serves several docks, or in a provider's gateway), and assigns aircraft to each task (TASK_STATUS.aircraft_system_id).</description>
  </entry>
  <entry value="256" name="TASK_MANAGER_CAP_FLAGS_ESTIMATES">
    <description>Provides TASK_ESTIMATE on request.</description>
  </entry>
  <entry value="512" name="TASK_MANAGER_CAP_FLAGS_MISSION_PLANS">
    <description>Flies tasks as on-vehicle mission plans and reports the plan in TASK_STATUS.plan_id.</description>
  </entry>
</enum>
<enum name="TASK_LINK_LOSS_ACTION">
  <wip since="2026-12"/>
  <!-- This enum is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>What a task's aircraft does when its command and control link is lost for longer than TASK_MANAGER_INFO.link_loss_timeout (its predetermined lost-link action, as configured in the flight stack). Extensions use values 128 to 191 (other dialects) and 192 to 254 (private); a receiver treats a value it does not know as an unknown lost-link action.</description>
  <entry value="0" name="TASK_LINK_LOSS_ACTION_UNKNOWN">
    <description>Unknown.</description>
  </entry>
  <entry value="1" name="TASK_LINK_LOSS_ACTION_RETURN">
    <description>Return to the recovery site.</description>
  </entry>
  <entry value="2" name="TASK_LINK_LOSS_ACTION_HOLD_THEN_RETURN">
    <description>Hold position (an aircraft that cannot hover loiters) for a configured time waiting for the link, then return to the recovery site.</description>
  </entry>
  <entry value="3" name="TASK_LINK_LOSS_ACTION_CONTINUE">
    <description>Continue the task without the link, then return to the recovery site.</description>
  </entry>
  <entry value="4" name="TASK_LINK_LOSS_ACTION_LAND">
    <description>Land at the current location or the nearest safe landing site.</description>
  </entry>
  <entry value="5" name="TASK_LINK_LOSS_ACTION_NONE">
    <description>No lost-link action is configured: the aircraft continues in its current mode.</description>
  </entry>
  <entry value="6" name="TASK_LINK_LOSS_ACTION_TERMINATE">
    <description>Flight termination.</description>
  </entry>
</enum>
```

Semantics:

- **Blockers and warnings.** A condition the unit will not launch with is a blocker. That holds whether the dock or the aircraft enforces it or the manager's configured policy does. A condition the remote pilot may accept (wind near the limit, a degraded video link) is a warning. Vendors differ in which weather conditions they enforce and which they leave to the pilot. The manager therefore reports each condition in the class its configuration gives it.
- **Ready means no known blocker.** `TASK_READINESS_READY` is reported only when the manager has assessed every input and found no blocker. An assessment it could not make is not ready (`TASK_READINESS_UNKNOWN`). This follows MAVLink practice of reporting known problems rather than claiming "ready", for example `MAV_BATTERY_STATUS_FLAGS_NOT_READY_TO_USE` in development.xml (from the battery status RFC, [mavlink/rfcs#19](https://github.com/mavlink/rfcs/pull/19)).
- **Busy until recovered.** A unit with an accepted or active task, or one still returning, landing or securing after a task, reports `TASK_READINESS_FLAGS_BUSY` in `blockers`. It becomes available again only when its aircraft is secured and its readiness is reassessed. For a unit without a dock, secured means landed and disarmed at its recovery site.
- **Quantities.** `time_to_launch` (from acceptance to takeoff), `endurance` and `service_radius` (keeping the energy reserve), `cruise_speed` and `time_until_ready` let dispatch compare units. `aircraft_type` says what kind of aircraft the unit would send. A requester can then weigh a steady view of a point against range and speed. For a particular incident location, dispatch asks each unit for an estimate (3.13).
- **Capabilities.** `TASK_MANAGER_INFO.aircraft_caps` lists the capabilities (`TASK_AIRCRAFT_CAP_FLAGS`) that at least one of the manager's aircraft offers. This lets a requester find a manager for a task with `required_aircraft_caps` before it asks (3.3). Each bit is offered by at least one aircraft, not necessarily the same one, so a request that requires several capabilities may still be declined.
- **Detail stays where it is.** For the aircraft, the manager relies on the flight stack's health and arming checks (`TASK_READINESS_FLAGS_AIRCRAFT`). These remain authoritative for arming, and a ground station already shows them in detail. For the dock it relies on `DOCK_STATUS`. Readiness adds what neither of them answers: the dock, the weather, airspace, crew, maintenance and the unit's commitment. It combines them in one compact statement that dispatch software can read without event metadata or flight-stack-specific code.
- **Freshness.** The status is broadcast at 0.2 Hz to 1 Hz and on every change. Where a receiver on a limited link has set an interval, it is broadcast at that interval. It states its own validity (`validity`). A receiver that has no newer status when the validity has passed treats the unit's readiness as unknown.
- **Fleets.** A fleet manager, wherever it runs (3.1), reports for its fleet. `aircraft_total` is the number of aircraft it serves, and `aircraft_ready` the number that could launch a new task now.
  - An aircraft counts as ready only with everything it needs to launch. That includes its dock and, where each aircraft needs its own remote pilot, an available pilot.
  - Readiness is `TASK_READINESS_READY` while at least one aircraft is ready. A blocker is set only when it holds back every aircraft (for example weather at the only site, or every aircraft busy). A condition that holds back some aircraft shows as a lower `aircraft_ready`. Its detail stays in the status of those aircraft and their docks.
  - `aircraft_system_id`, `aircraft_type` and `dock_system_id` give the aircraft, its type and the dock that the manager would use next. They are 0 if the manager will choose at acceptance. A fleet whose aircraft are all of one type still reports that type, and a mixed fleet that has not chosen reports `MAV_TYPE_GENERIC`.
  - The quantities describe that aircraft. When the manager has not chosen, they describe the ready aircraft with the shortest `time_to_launch`, with `service_radius` measured from that aircraft's dock. The active task fields stay at 0. Per-task status comes from `TASK_STATUS`.
  - A fleet manager never assigns an aircraft that is withheld from service, for example for maintenance.

Readiness is the manager's statement about launching, made for dispatch. It does not authorize a flight, and it does not replace the flight stack's arming decision, which stays with the flight stack.

### 3.13 Task planning and execution

A task states a goal and its constraints. The task manager decides how to achieve it. It may plan with a mission generator, a behavior tree, a symbolic planner or a learned policy. It may also plan with a remote pilot who builds the route by hand. The protocol does not depend on which.

The plan's internal form, the planner's models and costs, and any scheduling against calendars stay inside the manager. The protocol carries the parts of planning that other systems rely on:

| Planning step | In the protocol |
|---|---|
| Goal and constraints | `TASK_REQUEST`: task type, target and its uncertainty, observation altitude, standoff, time on scene, number of aircraft, required aircraft capabilities, launch docks, continuous coverage, recovery site, start deadline, group, required features |
| Feasibility before a commitment | `TASK_ESTIMATE` for a location; `TASK_MANAGER_STATUS` for the unit |
| Commitment | Acceptance, or a decline with its reason |
| The plan | `TASK_STATUS.plan_id`: the mission plan on each aircraft, which any ground station can download with the mission protocol |
| Monitoring | Phase, flags, `eta` and `remaining_time` of each aircraft; the aircraft's own `MISSION_CURRENT`, `CURRENT_MODE` and `ORBIT_EXECUTION_STATUS` |
| Replanning | A new `plan_id`, a new `eta` and a "task replanned" event |
| Explanation | Decline and end reasons (`TASK_REASON`), readiness blockers and warnings, events |

**Limits come first.** Before anything in the request, a manager's plans keep:

- the flight stack's safety functions, limits, geofences and failsafes;
- the remote pilot's decisions and direct control;
- the limits of the operating authorization configured in the manager (area, altitudes, weather minima, airspace, crew);
- the separation between its own aircraft; and
- the energy needed to reach a recovery site and an alternate.

A request never relaxes any of them. When a plan cannot meet a constraint of the request, the manager declines the request (or, for an update, does not apply it). It does not drop the constraint quietly.

**Replanning.** A manager replans when the request is updated or pre-empted, and when the recovery dock cannot become ready. It also replans when conditions change (wind, airspace restrictions, traffic, a better location for the target). A new plan keeps the same limits. A manager that finds no plan for the rest of a task returns the aircraft and ends the task with the reason.

A manager that flies tasks as mission plans uploads each new plan to the aircraft. `plan_id` then changes, and the aircraft's `MISSION_CURRENT` shows progress through the plan. A manager that steers with commands (for example `MAV_CMD_DO_REPOSITION` and `MAV_CMD_DO_ORBIT`) reports `plan_id` 0, and the aircraft's own status shows where it is going.

**Estimates.** Before choosing a unit, dispatch can ask any number of managers for an estimate of a task at a location. `TASK_ESTIMATE` is requested with `MAV_CMD_REQUEST_MESSAGE`. It says whether the task is feasible now and why not. It also gives the distance, the time to arrive including the launch, and how long the aircraft could stay on scene.

Estimates inform the requester's choice of unit, but an estimate reserves nothing and commits to nothing, and only an accepted `TASK_REQUEST` commits a unit. The requester therefore still sets a deadline and handles a decline. An estimate never starts a task, arms an aircraft or moves a dock.

An estimate reports the type of the aircraft it is for (`aircraft_type`). A fleet manager's estimate gives the arrival time, time on scene and type of the aircraft that would arrive first. It also gives `aircraft_available`, the number of aircraft the manager could commit to the task now. A request for an estimate can name the capabilities the task will require (param4), and the estimate then counts only aircraft that have them.

```xml
<message id="527" name="TASK_ESTIMATE">
  <wip since="2026-12"/>
  <!-- This message is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Estimate of whether, and how soon, a task manager could carry out a task at a location. Sent by a manager that sets TASK_MANAGER_CAP_FLAGS_ESTIMATES in response to MAV_CMD_REQUEST_MESSAGE with param2: task type (TASK_TYPE), param3: target radius in meters (TASK_TYPE_OBSERVE_AREA; NaN or 0 otherwise), param4: required aircraft capabilities (TASK_AIRCRAFT_CAP_FLAGS as an integer; 0: none), param5 and param6: latitude and longitude of the target (COMMAND_INT with frame MAV_FRAME_GLOBAL: degE7 in x and y; COMMAND_LONG: degrees). The reply's latitude and longitude are the values as the manager decoded them (COMMAND_LONG: rounded to the nearest degE7).
    An estimate reserves nothing and commits to nothing: the unit may accept other tasks, and conditions may change before a TASK_REQUEST. Requesting an estimate never starts a task. The estimate is for aircraft that have the capabilities in param4; a capability the manager does not know gives TASK_ESTIMATE_RESULT_NOT_FEASIBLE with TASK_REASON_UNSUPPORTED. For a fleet manager, the distance, eta, on_scene_time, aircraft_system_id and aircraft_type are those of the first such aircraft to arrive, and aircraft_available counts only such aircraft.</description>
  <field type="uint64_t" name="time_usec" units="us" invalid="0">Timestamp (UNIX Epoch time) of the estimate. 0: no valid UTC time.</field>
  <field type="int32_t" name="latitude" units="degE7">Latitude of the target (WGS84), as requested.</field>
  <field type="int32_t" name="longitude" units="degE7">Longitude of the target (WGS84), as requested.</field>
  <field type="uint32_t" name="blockers" enum="TASK_READINESS_FLAGS">Conditions that prevent the task now.</field>
  <field type="uint32_t" name="warnings" enum="TASK_READINESS_FLAGS">Conditions that degrade the task without preventing it.</field>
  <field type="uint32_t" name="distance" units="m" invalid="UINT32_MAX">Distance from the aircraft (or its dock or launch site, if not airborne) to the target. UINT32_MAX: unknown.</field>
  <field type="uint16_t" name="eta" units="s" invalid="UINT16_MAX">Estimated time from acceptance to arrival on scene, including the time to launch. UINT16_MAX: unknown.</field>
  <field type="uint16_t" name="on_scene_time" units="s" invalid="UINT16_MAX">Estimated time the aircraft could stay on scene before it must return, keeping the energy reserve. UINT16_MAX: unknown.</field>
  <field type="uint8_t" name="task_type" enum="TASK_TYPE">Task type, as requested.</field>
  <field type="uint8_t" name="result" enum="TASK_ESTIMATE_RESULT">Whether the task is feasible now.</field>
  <field type="uint8_t" name="reason" enum="TASK_REASON">Main reason when not feasible (for example TASK_REASON_OUT_OF_AREA, TASK_REASON_ENERGY, TASK_REASON_BUSY).</field>
  <field type="uint8_t" name="aircraft_system_id" invalid="0">System ID of the aircraft the manager would use. 0: not known.</field>
  <field type="uint8_t" name="aircraft_type" enum="MAV_TYPE" invalid="MAV_TYPE_GENERIC">Type of the aircraft the manager would use. MAV_TYPE_GENERIC: unknown. A MAV_TYPE value the receiver does not know is shown as an aircraft of unknown type.</field>
  <field type="uint8_t" name="aircraft_available" invalid="UINT8_MAX">Number of aircraft the manager could commit to this task now, within its limits. UINT8_MAX: unknown.</field>
</message>
<enum name="TASK_ESTIMATE_RESULT">
  <wip since="2026-12"/>
  <!-- This enum is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Whether a task manager could carry out a task at a location now (TASK_ESTIMATE.result). Extensions use values 128 to 191 (other dialects) and 192 to 254 (private); a receiver treats a value it does not know as not feasible.</description>
  <entry value="0" name="TASK_ESTIMATE_RESULT_UNKNOWN">
    <description>Not assessed or not known. Treat as not feasible.</description>
  </entry>
  <entry value="1" name="TASK_ESTIMATE_RESULT_FEASIBLE">
    <description>The manager would accept and could carry out the task now, within the stated estimates (see warnings).</description>
  </entry>
  <entry value="2" name="TASK_ESTIMATE_RESULT_NOT_FEASIBLE">
    <description>The manager would decline the task now (see reason and blockers).</description>
  </entry>
</enum>
```

**Allocation.** Choosing between units and between managers is the requester's decision, informed by readiness and estimates. Within a fleet, the manager allocates. The requester states how many aircraft, from which docks and for how long. The manager knows the readiness, energy, position and dock bay of each aircraft, and chooses the aircraft.

The manager aims to have the scene in view as early as possible within the request's constraints. An aircraft already in the air and closer can arrive before one in a dock. The manager reports each aircraft it assigned.

For a group, the manager allocates jointly, for example so that every task of the group has an aircraft on scene as early as possible. It gives each task its own aircraft. It sends aircraft in place of those that leave, to keep a task's minimum before the start deadline. For continuous coverage, it also does so to keep the scene in view within `on_scene_duration` (3.8).

**Mixed fleets.** A fleet may mix multirotors, VTOL aircraft and fixed-wing aircraft. The manager assigns aircraft whose type and equipment suit the task: speed and endurance for distant incidents and continuous coverage. When the request requires an aircraft that can hover (`required_aircraft_caps`), the manager assigns one. It may mix types within one task, for example a fixed-wing aircraft circling wide and a multirotor holding close. It may also relieve an aircraft with one of another type that meets the request's requirements.

**Geometry and separation.** A manager places a task's aircraft so that they view the scene from different sides, or divides an area among them. When they view the scene from different sides, each is at least the standoff distance from it. In that case, each is also separated from the others in bearing or height (in bearing only, within its layer, when the altitude is binding).

The manager keeps them, and every other aircraft it flies, separated from each other in every phase, allowing for their different speeds and turn performance:

- departure from shared docks (one bay at a time where bays share airspace);
- transit;
- on scene;
- return; and
- approach and landing at shared docks, where landings are sequenced and the other aircraft hold.

The manager does so through each aircraft's normal modes and commands, for example different holding points and altitudes. The protocol defines no coordination between aircraft.

One link failure can cut a fleet manager off from all its aircraft at once. Before each takeoff, it therefore sets up behavior that keeps its aircraft apart without it:

- Each aircraft's lost-link return and hold use an altitude or a holding point. No other aircraft of the manager uses that altitude or holding point on the same route or at the same dock.
- The energy reserve that triggers a return includes the longest wait in the landing sequence at the recovery dock.

Aircraft of different managers over one scene are separated by altitude. A requester that sends tasks for one scene to more than one manager gives each task its own altitude layer. It lists `observation_altitude` in `required_features` so that the altitude is binding (3.3).

The requester sets the layers far enough apart for the altitude errors of both aircraft. These errors come from barometric drift, GNSS vertical error and differences between the managers' terrain models. The separation between layers is, for example, 30 m, and never less than the operators' rules require. A manager that cannot hold its aircraft within that error of a binding altitude declines it (`TASK_REASON_AIRSPACE`).

A manager can also send a task for a scene where it flies aircraft of its own. It then gives that task a layer that its own aircraft do not use.

An aircraft of a task with a binding altitude flies at that altitude from 500 m before its position on scene. The deployment can configure another distance. The aircraft keeps that altitude until it is that far away after leaving. This way it climbs or descends only outside the area where other managers' aircraft fly over the scene.

The launch or recovery site of an aircraft can lie within that distance of the scene. The aircraft then climbs or descends over its site only while no other manager's aircraft is over the scene below its layer. A manager that cannot ensure this declines the binding altitude (`TASK_REASON_AIRSPACE`). For an orbit or an area, the distance counts from the edge of the orbit or the area.

Transit between managers' aircraft away from the scene is not separated by this protocol. Separation in transit relies on the operators' procedures, the remote pilots and airspace services. Traffic awareness alone does not provide detect and avoid (1.7). Deconfliction between operators that share airspace belongs to UTM services and is outside this protocol.

**New task types.** A task type is defined by its goal and the request fields it uses. Its definition also covers what counts as reaching the scene, its behavior on scene and how it normally ends. A new type adds a `TASK_TYPE` value and a `TASK_MANAGER_CAP_FLAGS` bit. Parameters that `TASK_REQUEST` does not carry are added as extension fields, each with a `TASK_FEATURE_FLAGS` bit. With that bit, managers that do not know a field decline requests that need it.

Possible future types are left for later proposals (see Unresolved Questions). Examples are searching an area along a pattern, delivering an item (for example a flotation device) and relaying radio communications over an incident. A type added by an extension (6.2) states its own use of the request's fields, using only the existing fields. Fields a type does not use are sent at their invalid value, or 0 for a field without one, and ignored.

### 3.14 Events

Task managers and docks announce changes as events, so that ground stations show and log them reliably, with translation, through the existing events interface. This RFC proposes the following common events for the libevents `common` namespace (identifiers are allocated there). Arguments fit the events interface limits; references are not arguments, because events cannot carry strings, but the task key identifies them.

| Event | Arguments | Log level |
|---|---|---|
| Task pending confirmation | task ID (uint32), requester system (uint8), requester component (uint8), priority (uint8), aircraft system (uint8; 0 for the whole task) | Notice |
| Task accepted | task ID, requester system, requester component | Info |
| Task declined | task ID, requester system, requester component, reason (`TASK_REASON`) | Warning |
| Task launched | task ID, aircraft system (uint8) | Info |
| Task on scene | task ID, aircraft system | Info |
| Task replanned | task ID, aircraft system, plan ID (uint32) | Info |
| Task returning | task ID, aircraft system, reason (`TASK_REASON`) | Notice |
| Task below minimum | task ID, aircraft serving it (uint8) | Warning |
| Task coverage gap | task ID, aircraft on scene (uint8) | Warning |
| Aircraft assignment ended | task ID, aircraft system, reason (`TASK_REASON`) | Notice |
| Task manager conflict | other manager system (uint8), other manager component (uint8), aircraft system (uint8) | Warning |
| Task ended | task ID, state (`TASK_STATE`), reason (`TASK_REASON`) | Info, or Warning when failed |
| Task request conflict | task ID, requester system, requester component | Warning |
| Task update not applied | task ID, revision (uint16) | Warning |
| Dock fault raised | bay (uint8), faults (`DOCK_FAULT_FLAGS`) | Warning |
| Dock fault cleared | bay, faults | Info |
| Dock out of service, back in service | bay | Notice |
| Nearby dock not heard | dock system (uint8) | Warning |

Events announce changes; current conditions are always in the status messages. A ground station that misses an event still sees the state in the next status message.

### 3.15 Rules for requesters

1. Choose task IDs and group IDs as 3.2 describes and never reuse one with the same manager within the manager's record retention. Keep the keys of your open tasks across your own restarts.
2. Resend a request until a `TASK_STATUS` for its key arrives, and never change the content of a revision. That status answers the request only if its revision and fingerprint match it. A different fingerprint for the same revision means the request was refused as a conflict. In that case, alert the operator and never show the task as accepted.
3. From the first send until a status says otherwise, treat the task as possibly launched, including after your own restart.
4. Reconcile an unknown outcome as 3.10 describes, and never send the task to another unit as an automatic retry.
5. Accept `TASK_STATUS` for a task only from the manager that was asked (its system and component IDs), over a signed link.
6. Order the reports of each assignment by `sequence` (modulo 65536) within one record, and never apply an older one over a newer one. Take the task's fields from the report with the highest sequence (3.4, rule 5).
   - Two reports of the same assignment with the same sequence and different content are a contradiction: keep both and alert the operator. Differences in `time_usec`, `eta`, `remaining_time` and `TASK_STATUS_FLAGS_TARGET_IN_VIEW` do not count. Nor do differences in `latitude` and `longitude` when one copy carries `INT32_MAX` (a target withheld on a link, 4.2).
   - A receiver keeps a valid target over an `INT32_MAX` one in a report with the same sequence.
7. Judge freshness from `time_usec`, the message rate and, for readiness, its stated validity. Treat a timestamp ahead of your clock by more than the clocks' uncertainty as an error.
8. Show pending, accepted, active and each phase as distinct states, for each aircraft of a task, and show `TASK_STATUS_FLAGS_BELOW_MINIMUM` and `TASK_STATUS_FLAGS_COVERAGE_GAP` to the operator. Never show a unit as on scene before `TASK_PHASE_ON_SCENE`, or as available before its readiness is `TASK_READINESS_READY`.
9. End every task you started: release it when it is no longer needed.
10. Address every request and task command to one manager (never system or component 0), and send no `MAV_TYPE_GCS` heartbeat toward the aircraft (1.1).
11. List in `required_features` every optional field and flag that your request relies on. That includes more than one aircraft, required aircraft capabilities, launch docks, continuous coverage and groups (3.3). A manager that does not apply them then declines the request.
12. Send every task of a group with the same `group_size` and all-or-none setting, and expect `TASK_STATE_RECEIVED` until the last one arrives. Watch `aircraft_count`, and before a task with continuous coverage reaches 255 assignments, pre-empt it with a new task (3.4).
13. Two managers do not separate their aircraft from each other. Send the tasks for one scene to one fleet manager. Or give each task at another manager its own altitude layer, with `TASK_FEATURE_FLAGS_OBSERVATION_ALTITUDE` in `required_features`, and tell the remote pilots of both.
14. A manager that sends tasks to other managers is their requester and follows these rules toward them, at every hop (see Arrangements of managers).

### 3.16 Example sequences

A call answered by a docked unit, with the pilot's confirmation:

```mermaid
sequenceDiagram
  participant RQ as Requester (dispatch)
  participant TM as Task manager
  participant GCS as Remote pilot station
  participant AC as Aircraft and dock
  RQ->>TM: TASK_REQUEST (key 42, revision 1, latest start +120 s, reference CAD-1042)
  TM-->>RQ: TASK_STATUS (PENDING_CONFIRMATION, sequence 1)
  TM-->>GCS: TASK_STATUS (PENDING_CONFIRMATION)
  GCS->>TM: MAV_CMD_TASK_RESPOND (accept)
  TM-->>GCS: COMMAND_ACK (ACCEPTED)
  TM-->>RQ: TASK_STATUS (ACCEPTED, PREPARING)
  TM->>AC: dock PREPARE_LAUNCH, arm, take off
  TM-->>RQ: TASK_STATUS (ACTIVE, LAUNCHING, then EN_ROUTE with eta)
  TM-->>RQ: TASK_STATUS (ACTIVE, ON_SCENE, TARGET_IN_VIEW)
  RQ->>TM: MAV_CMD_TASK_CANCEL (release)
  TM-->>RQ: COMMAND_ACK (ACCEPTED)
  TM-->>RQ: TASK_STATUS (ACTIVE, RETURNING, reason RELEASED)
  TM-->>RQ: TASK_STATUS (ACTIVE, LANDED, not armed)
  TM-->>RQ: TASK_STATUS (COMPLETED, SECURED, reason RELEASED)
```

Figure 20 draws the same sequence with the dock and the aircraft in separate lanes, the task's state along the task manager's lifeline, and what the dock and the aircraft do meanwhile.

<p align="center">
  <img src="0021-drone-as-first-responder/sequence.svg" alt="A sequence diagram with five lanes, each headed by a card with a drawing: the requester (dispatch, a monitor with a map), the task manager (a processor), the remote pilot station (a laptop showing the QGroundControl logo, and a headset), the dock (a closed dock holding the aircraft) and the aircraft (a quadcopter, with the PX4 and ArduPilot logos as example flight stacks). Fifteen numbered arrows, grouped in six phases, shaded alternately and named in the left column with a small icon each (a monitor, a laptop, an open dock, a camera focus frame, the aircraft and a battery). Request: 1, the requester sends TASK_REQUEST with key 42, revision 1, latest start 120 s after sending and reference CAD-1042; 2 and 3, the task manager broadcasts TASK_STATUS PENDING_CONFIRMATION, sequence 1, which reaches the requester and the remote pilot station. Pilot confirms: a note at the station says that it shows the task with its reference, priority and target; 4, the station sends MAV_CMD_TASK_RESPOND, accept; 5, the manager answers COMMAND_ACK with result ACCEPTED. Launch: 6, TASK_STATUS ACCEPTED, PREPARING to the requester, and a note that the station also receives every TASK_STATUS; 7, MAV_CMD_DO_DOCK PREPARE_LAUNCH to the dock, whose bar shows it preparing, with a drawing of the open dock beside it; 8, arm and take off to the aircraft, and a note that the task is ACTIVE from the arm command; 9, TASK_STATUS ACTIVE, LAUNCHING, then EN_ROUTE with an eta, while the aircraft climbs on its orange airborne bar and a note in the dock lane says that the dock closes after takeoff, beside a closed dock. On scene: 10, TASK_STATUS ACTIVE, ON_SCENE, TARGET_IN_VIEW, while the aircraft's camera view covers the incident pin. Release and return: 11, the requester sends MAV_CMD_TASK_CANCEL to release the aircraft; 12, COMMAND_ACK with result ACCEPTED, and a note that the acknowledgement only confirms the release while status reports the return; 13, TASK_STATUS ACTIVE, RETURNING, reason RELEASED, while the dock prepares for recovery and a dashed orange arrow brings the returning aircraft to it. Recovery: 14, TASK_STATUS ACTIVE, LANDED, not armed, with the aircraft back on the open dock's pad; 15, TASK_STATUS COMPLETED, SECURED, reason RELEASED, with a note that COMPLETED comes once the dock reports the aircraft secured, and the dock closed over the aircraft, which charges, with a note that the dock secures it and charges it. The task manager's lifeline is a bar colored by the task's state: amber PENDING_CONFIRMATION until the pilot accepts, green ACCEPTED, indigo ACTIVE from the arm command and dark green COMPLETED. An orange bar on the aircraft's lifeline marks the flight, and white bars on the dock's lifeline mark it preparing for launch and for recovery. A key, titled Key and headed by the MAVLink logo, explains solid arrows (requests and commands), dashed arrows (status and acknowledgements), white chips (a phase, flag, field or parameter value), the colors of the task states, the airborne bar, the dock's bar and gray notes, which are remarks and not messages.">
</p>

<p align="center"><em>Figure 20. A call answered by a docked unit, with the remote pilot's confirmation: every message of the example sequence in order, with the dock's own steps from 2.4 noted in its lane. The task manager's bar shows the task's state, and chips omit enum prefixes. Logos name example implementations.</em></p>

The reply is lost and the link drops:

```mermaid
sequenceDiagram
  participant RQ as Requester
  participant TM as Task manager
  RQ->>TM: TASK_REQUEST (key 43)
  Note over RQ,TM: The link drops: no TASK_STATUS reaches the requester
  RQ->>TM: TASK_REQUEST (key 43, resent)
  Note over RQ: Outcome unknown: the requester treats the unit as possibly launched and does not send another unit
  Note over RQ,TM: The link returns
  RQ->>TM: MAV_CMD_REQUEST_MESSAGE (TASK_STATUS, task 43)
  TM-->>RQ: TASK_STATUS (ACTIVE, EN_ROUTE, sequence 4)
  Note over RQ: The aircraft is flying the task: no second unit
```

If the manager had answered `TASK_STATE_NO_RECORD`, the requester would send `MAV_CMD_TASK_CANCEL` with `Only If Not Started` for key 43. An accepted cancellation proves that the task never flies if the requester first sent key 43 after the manager's `record_horizon_usec`, with both clocks' uncertainty added. Only then is sending another unit a safe choice.

A task flown by two aircraft from one dock that holds three, for example to watch a structure fire from two sides, with continuous coverage and one relief. To keep the example short, the manager accepts without the pilots' confirmation here:

```mermaid
sequenceDiagram
  participant RQ as Requester (dispatch)
  participant TM as Task manager (fleet)
  participant DK as Dock with aircraft 1, 2 and 3
  RQ->>TM: TASK_REQUEST (key 44, aircraft_min 2, CONTINUOUS, on_scene_duration 7200 s, required_features AIRCRAFT_COUNT and CONTINUOUS)
  TM-->>RQ: TASK_STATUS index 0 and 1 (ACCEPTED, aircraft 1 and 2, PREPARING, aircraft_count 2)
  TM->>DK: PREPARE_LAUNCH, launch aircraft 1, then aircraft 2
  TM-->>RQ: TASK_STATUS index 0 and 1 (ACTIVE, EN_ROUTE, then ON_SCENE, TARGET_IN_VIEW)
  Note over TM,DK: Aircraft 1 nears its energy reserve
  TM->>DK: launch aircraft 3 as a relief
  TM-->>RQ: TASK_STATUS index 2 (aircraft 3, LAUNCHING, then EN_ROUTE, aircraft_count 3)
  TM-->>RQ: TASK_STATUS index 2 (ON_SCENE, TARGET_IN_VIEW)
  TM-->>RQ: TASK_STATUS index 0 (RETURNING, aircraft_reason ENERGY, then SECURED, ASSIGNMENT_ENDED)
  RQ->>TM: MAV_CMD_TASK_CANCEL (release)
  TM-->>RQ: COMMAND_ACK (ACCEPTED)
  TM-->>RQ: TASK_STATUS index 1 and 2 (ACTIVE, RETURNING, reason RELEASED)
  TM-->>RQ: TASK_STATUS index 1 (ACTIVE, SECURED, ASSIGNMENT_ENDED, reason RELEASED)
  TM-->>RQ: TASK_STATUS index 2 (COMPLETED, SECURED, ASSIGNMENT_ENDED, reason RELEASED)
```

The manager launches the two aircraft one after the other from the shared dock. It sends them to view the scene from two sides, separated in bearing. Each aircraft has its own report, and the task's state is the same in all of them. Before aircraft 1 must return, the manager launches aircraft 3. The start deadline has long passed, which is allowed only for a relief of an active task with continuous coverage, within its time on scene.

Aircraft 1 leaves only when aircraft 3 reports on scene with the target in view. So the scene is never left with fewer than two aircraft. Adding aircraft 3 sends only its own report, because a change of `aircraft_count` alone sends no other report. When the task completes, the report of its last assignment carries the terminal state.

### 3.17 Rates and bandwidth

The remote tasking messages have these payload sizes and rates:

| Message | Payload | When it is sent |
|---|---|---|
| `TASK_STATUS` | 93 bytes | At 1 Hz for each aircraft of an active task, and on change |
| `TASK_MANAGER_STATUS` | 49 bytes | At 0.2 Hz to 1 Hz |
| `TASK_REQUEST` | 106 bytes | Only when needed |
| `TASK_ESTIMATE` | 38 bytes | Only when needed |

The commands are also sent only when needed. The MAVLink 2 header, checksum and signature add 25 bytes per message. With them, a unit with one active task flown by one aircraft adds about 190 bytes per second at the periodic rates. Each further aircraft adds about 120 bytes per second, and each change adds a report. That load is small next to the unit's telemetry and negligible next to its video.

On limited links (low bandwidth or high latency), a receiver lowers the periodic rates of `TASK_STATUS`, `TASK_MANAGER_STATUS`, `DOCK_STATUS` and `GROUND_WEATHER`. It uses `MAV_CMD_SET_MESSAGE_INTERVAL`, as for any other message. Changes of state are still sent when they happen. Managers and docks that serve several links apply the interval per link where they can, so that a slow link does not slow the others. `TASK_MANAGER_STATUS.validity` lets receivers tell a quiet link from a stale status.

On satellite and other high-latency links, the aircraft's position comes from `HIGH_LATENCY2`, and task managers and docks send their status messages on change only. A dock whose nearby docks take turns keeps `DOCK_STATUS` at 1 Hz on the site's local link, whatever interval other links set (2.8). If it cannot separate the links, it does not lower the rate.

What to keep on a limited link, in order:

1. commands and their acknowledgements;
2. `TASK_STATUS` on change;
3. `TASK_MANAGER_STATUS` on change;
4. the aircraft's position;
5. `DOCK_STATUS` on change;
6. the rest as capacity allows.

MAVLink has no message priorities. A deployment that shares a limited link with video therefore reserves capacity for MAVLink in the transport. It can do this, for example, with the quality-of-service settings of the radio or cellular network.

## Part 4: Safety, security and regulatory considerations

### 4.1 Hazards the design addresses

The table lists the hazards of DFR integrations that a link protocol can affect. For each one, it gives the mechanism that addresses it and what remains with other parts of the system.

Figure 21 draws hazards 1 to 18 and what addresses each, numbered in the order of the table.

<p align="center">
  <img src="0021-drone-as-first-responder/hazards.svg" alt="Eighteen cards in three gray columns, one for each of hazards 1 to 18 of the table in 4.1 and numbered in its order. Each card has a red-tinted drawing of the hazard, its name in red, an arrow to what in the design addresses it, and the MAVLink names involved. Requests and task status: 1, a second aircraft is sent after an unknown outcome (a docked aircraft with a question mark, a second one launching beside it): resend the same key, ask, settle, no retry elsewhere; TASK_REQUEST, MAV_CMD_TASK_CANCEL. 2, a queued request launches after the call is over (queued envelopes, an aircraft taking off late, a red clock): the manager enforces the start deadline and needs UTC; latest_start_usec, TASK_STATE_EXPIRED. 3, acceptance read as takeoff or a closed cover as secured (an acceptance check leading to an aircraft in the air with a question mark): state, phase and facts are separate and phases are observed; TASK_PHASE, DOCK_AIRCRAFT_STATE. 4, help is coming when it is not (a person waiting at an incident while the aircraft stays in its closed dock): pending, accepted and active differ, with declines and expiry; TASK_STATE_PENDING_CONFIRMATION. 6, the wrong aircraft or location (an aircraft flying to a pin beside the real location): key, reference and aircraft in every status, and revisions; aircraft_system_id, target_radius. 7, a standoff or other option is silently ignored (an aircraft right above an incident inside its dashed standoff ring): the manager declines what it cannot apply and limits come first; required_features, TASK_FEATURE_FLAGS. Control, addressing and links: 5, two controllers on one aircraft, or a stale one (two laptops pointing red arrows at one aircraft): control handover, only the pilot confirms and the manager yields; CONTROL_STATUS, MAV_CMD_TASK_RESPOND. 8, a requester's heartbeat hides a lost pilot link (the pilot's link cut while a monitor sends a heartbeat): only the pilot's station sends a GCS heartbeat; HEARTBEAT, MAV_TYPE_GCS. 9, a request or command broadcast to every unit (an envelope radiating to three docks): addressed to one, only a dock stop may be broadcast; TASK_REQUEST, DOCK_ACTIONS_STOP_MOTION. 10, two task managers task the same aircraft (two processors pointing at one aircraft): one manager per aircraft, others are its requesters; TASK_MANAGER_STATUS, aircraft_system_id. 16, links are lost, disrupted, intermittent or limited (a mast whose link to the aircraft is cut): a fixed behavior per lost link, resends and recovery; link_loss_action, REQUEST_EVENT. 17, stale or missing information looks current (a monitor with a red clock): UTC times, sequence numbers and a stated validity; time_usec, sequence, validity. Dock and aircraft: 11, a remote reset closes the cover on a person (a remote signal closing a dock's lids next to a person): a stop pressed at the site is reset only there, and a remote reset moves nothing; DOCK_ACTIONS_RESET_STOP. 12, energy runs out, or the dock cannot receive the aircraft (an aircraft with a low battery and a closed dock crossed out): range in readiness, the dock prepares itself, rally points as alternates; service_radius, MAV_MISSION_TYPE_RALLY. 13, the aircraft descends onto a dock that is not ready (an aircraft descending onto a closed dock): it lands only after seeing the bay ready, otherwise at an alternate; DOCK_STATE_READY_FOR_RECOVERY. 14, the dock moves over an aircraft on the pad or armed (lids closing on an aircraft with running rotors): interlocks refuse and stop motion is always accepted; DOCK_ACTION_ERROR_AIRCRAFT_ARMED. 15, the aircraft arms while charging and loses its low-battery failsafe (an aircraft with running rotors still plugged in): the dock stops charging first and an armed aircraft never reports charging; DOCK_CHARGE_STATE_NOT_CHARGING. 18, a tasking component disables a safety function (a shield crossed out and a switch turned off): a manager never disables failsafes or lights and never sends MAV_CMD_DO_FLIGHTTERMINATION. A key explains the numbered red drawings, the arrow and the name pills.">
</p>

<p align="center"><em>Figure 21. Hazards 1 to 18 of 4.1, each with what in the design addresses it, numbered as in the table. The table also lists what stays outside MAVLink.</em></p>

| Hazard | Mechanism in this proposal | What stays outside MAVLink |
|---|---|---|
| A second aircraft is sent because the outcome of the first request is unknown (lost reply, timeout, restart) | Requester-chosen task key and idempotent resends (3.2); status query by key; cancellation that settles an unknown key when it is newer than the manager's record horizon (3.7, 3.10); records kept until each deadline has passed (3.2); requester rule never to retry elsewhere automatically (3.15) | A deliberate decision to send a second aircraft, and the coordination of aircraft of different managers |
| A delayed or queued request launches after the call is over | Start deadline enforced by the manager; no deadline tasks without valid UTC (3.8) | Requester's choice of deadline |
| Acceptance read as takeoff, or a closed cover read as a secured aircraft | Separate state, phase and facts; phases only from the manager's own observations; separate dock cover, aircraft presence and charge state (Principle 2, 2.2, 3.4) | How ground software presents them |
| "Help is coming" when it is not | Pending confirmation, accepted and active are distinct states; explicit declines with reasons; every request carries a deadline, so pending tasks expire and are never left open (3.6, 3.8) | Dispatch's normal fallback to ground units |
| Two controllers fly the same aircraft, or a stale controller acts after a takeover | Control handover (`CONTROL_STATUS`); only the controlling pilot confirms tasks; the manager stops steering when the pilot takes over and does not take control back (1.2, 3.11) | Crew procedures for handover |
| The wrong aircraft or location | Task key, reference, target and assigned aircraft in every status; location uncertainty carried with the target; updates by explicit revision (3.3, 3.9) | Location verification in CAD |
| An optional constraint is silently ignored (for example a standoff) | Required features, and limits that rank above the request: managers decline requests whose constraints they cannot meet or whose required fields they do not apply (3.3, 3.13) | |
| A requester's heartbeat hides the loss of the remote pilot's link | Only the remote pilot station sends `MAV_TYPE_GCS` heartbeats toward the aircraft (1.1) | Network segmentation |
| A broadcast request or dock command reaches every unit | Requests and task and dock commands are addressed to one component; broadcasts are ignored, `DOCK_ACTIONS_STOP_MOTION` excepted (2.3, 3.5) | |
| Two task managers task the same aircraft | One task manager per aircraft; other managers act as its requesters; a manager that sees another report one of its aircraft, outside a chain, holds that aircraft back and reports the conflict (3.1, 3.14) | Deployment configuration |
| A remote reset closes the cover on a person at the site | A stop pressed at the site is reset only there; a remote stop is reset with an action that moves nothing (2.3) | Site safety procedures |
| Energy runs out, or the dock cannot receive the aircraft | Endurance and service radius in readiness; recovery dock named in the task, with a bay assigned before takeoff; recovery site blocker or warning; dock prepares for recovery without a link; alternates as rally points (1.4, 2.4, 2.5, 3.3, 3.12) | Energy model of the aircraft |
| The aircraft descends onto a dock that is not open or not ready | The aircraft lands in a dock only after it has seen the bay ready for recovery, and otherwise at an alternate; without such a check on the aircraft, it does not return to a covered bay (2.5) | Dock checks in flight stacks or companion computers (see Unresolved Questions) |
| Dock mechanisms move with an aircraft on the pad or armed | Dock interlocks and refusal reasons; stop motion always accepted (2.3) | Dock hardware safety |
| The aircraft arms while still charging and loses its low-battery failsafe | Charging stops before arming; aircraft battery never reports charging while armed (2.6) | Flight stack battery handling |
| Links are lost, disrupted, intermittent or limited | A fixed behavior for the loss of each link; the flight stack's predetermined lost-link action, reported to dispatch; contact loss reported and progress never inferred; resends with backoff and repeatable commands; recovery of missed status and events; reduced rates with a stated validity; deadlines that stop late starts; clocks that hold over without GNSS (3.8, 3.10, 3.17) | Link engineering, coverage, and capacity reserved for MAVLink |
| Stale or missing information looks current | UTC timestamps, sequence numbers and nominal rates; unknown values marked invalid; readiness with a stated validity, unknown once it has passed (Principle 7, 3.4, 3.12) | |
| A remote tasking component disables a safety function | Managers never disable flight stack safety functions, anti-collision lights or failsafes, and never command flight termination (3.11) | Flight stack configuration control |
| Aircraft of one task or group come too close to each other | The manager keeps its own aircraft separated in every phase, and launches and lands them in sequence at shared docks. Without the manager, lost-link returns and holds keep the aircraft apart, and nearby docks take turns: an approach in use first, then recoveries before launches, urgent aircraft first and then the smallest margin (2.4, 2.5, 3.13) | Deconfliction with other operators (UTM) |
| Coverage silently drops below what was asked | One report per aircraft, with its own phase and `aircraft_reason`; `TASK_STATUS_FLAGS_BELOW_MINIMUM` and `TASK_STATUS_FLAGS_COVERAGE_GAP` in every report of the task; reliefs for continuous coverage (3.3, 3.4) | The requester's decision to send more aircraft |
| Part of a group is accepted when all of it was needed | `TASK_REQUEST_FLAGS_ALL_OR_NONE`: the manager accepts every task of the group or none; after acceptance each task ends on its own, and every report shows it (3.3) | The requester's cancellation of the other tasks when one ends before launch |
| A manager flies one aircraft where several were asked, or sends no relief where continuous coverage was asked | Required features: a manager that does not apply the fields for several aircraft, or continuous coverage, declines the request (3.3) | |
| A relief launches long after the call | After the start deadline, only a relief for an active task with continuous coverage, in place of an aircraft that served it on scene, within the task's time on scene (3.8) | The requester's choice of deadline, and its release of the task |
| An aircraft is asked for a view it cannot give, for example a fixed-wing aircraft asked to hold over a point | Tasks state intent and the manager flies the geometry its aircraft can fly, with the standoff as a minimum; `required_aircraft_caps` makes the manager send only aircraft with the capabilities the task needs, or decline (1.4, 3.3, 3.13) | |
| Aircraft of two managers over one scene (a relief sent as a second task, units of two docks, or a chain of managers) | Each manager separates its own aircraft; a requester that sends tasks for one scene to several managers gives each its own altitude layer, binding through the required features; docks of different managers that share airspace take turns for their launches and recoveries (2.4, 2.5, 3.3, 3.13, 3.15) | The remote pilots' separation of their aircraft in transit to and from the scene, and UTM between operators |
| A task circulates between managers | No automatic retry at any hop; a manager declines as a loop a request from itself, or from a manager to which it has sent the same open task, with the same non-empty reference and the same target latitude and longitude (`TASK_REASON_INVALID`); the start deadline, passed down unchanged or earlier, ends any loop that is not detected (Arrangements of managers, 3.5, 3.10) | |

Known limits of the design:

- MAVLink 2 signing uses one shared key per link. Any holder of the key can impersonate any other on that link. Authorization by system ID is therefore only as strong as the key management and the network around it. Remote pilot confirmation and the manager's own limits reduce the consequence of a false request.
- The start deadline depends on the manager's clock. A manager whose time source can be spoofed (for example GNSS without integrity checks) should treat its time as uncertain. It should decline deadline tasks rather than trust a wrong clock.
- A task manager is safety-relevant software. Its correctness is not established by conforming to this protocol; the operator's safety case covers it.
- On a lost or intermittent link, a requester can be left without knowing a task's outcome for as long as the link is down. The protocol makes that state explicit and safe; it cannot shorten it.

### 4.2 Security and privacy

- **Authentication.** Links that carry tasks, task commands or dock actions use MAVLink 2 signing. Requesters accept task status only from the manager they addressed.
- **Confidentiality.** MAVLink does not encrypt. Links outside a protected network run over an encrypted, authenticated transport such as a VPN or TLS tunnel. Where an agency's rules treat any carried data as protected, the transport encryption must meet those rules. One example is criminal justice information under the FBI CJIS Security Policy. Validated cryptographic modules are one way to meet such rules; signing alone does not.
- **Minimal data.** Messages carry an opaque reference and a target location, never names, phone numbers, addresses, narrative or credentials. Stream URIs carry no long-lived credentials.
- **Authorization.** Who may request, confirm or cancel comes from control status and the manager's configuration. The identity of people, approvals, purpose and legal basis stay in the requesting systems and are reachable through the reference.
- **Location sensitivity.** Dock positions, the control station position broadcast by Remote ID and live aircraft positions reveal operations. Systems should not republish them beyond what is required.
- **Incident location.** The target in `TASK_STATUS` reveals the incident location, often a residence. Where the incident location must not be broadcast, a manager sends `INT32_MAX` in `TASK_STATUS.latitude` and `longitude` on the links where it must not appear. The protections of this section (encrypted transport, no republishing) then cover the links where it does appear. The remote pilot station still needs the target to confirm a task (3.6). Withholding applies on the links that the manager sends on; a router that joins such links carries the target to both.

### 4.3 Regulatory considerations

DFR is regulated in every jurisdiction where it is flown, and the rules change. For example, US programs fly today under Part 107 or under waivers for public safety operations. The FAA describes DFR as a concept of operations without its own set of rules. A general beyond-visual-line-of-sight rule has been proposed.

Europe, the United Kingdom, Canada and Australia authorize comparable civil operations through risk assessments such as SORA (Specific Operations Risk Assessment). In the European Union, police and fire flights are regulated by each state unless it opts in to the EU rules.

The protocol does not encode any one rule. It provides the information and controls that these rules ask operators to have:

| Requirement theme found in current and proposed rules | How the protocol supports it |
|---|---|
| Ground equipment such as docks monitors and reports the information needed for safe flight | `DOCK_STATUS` broadcast continuously, faults as conditions, events for changes |
| A predetermined action on loss of the command and control link, set before flight | `TASK_MANAGER_INFO.link_loss_action` and `link_loss_timeout`; readiness blocker when not configured |
| Designated alternate landing sites and access-controlled takeoff and landing areas | Rally points, recovery dock in the task, recovery site blocker or warning, dock identity |
| The operator knows the location and altitude of each aircraft at all times | Telemetry profile with explicit altitude references; contact loss reported |
| Weather minima and limits, including icing | `GROUND_WEATHER` (visibility, cloud base, precipitation, icing, gusts); weather blockers and warnings |
| Anti-collision lighting on in flight, dimmed or switched off only by a person and only for safety | Anti-collision lights are never commandable by a task |
| Remote ID for beyond-visual-line-of-sight flight, including the control station or takeoff location | Open Drone ID profile; Remote ID blocker |
| One remote pilot per aircraft unless authorized otherwise, and handover procedures between remote pilots | Operator blocker; an aircraft counted ready only with a pilot; confirmation per aircraft; control handover; pilot override |
| Airspace authorization, temporary flight restrictions and emergency authorizations | Kept outside MAVLink; reported as an airspace blocker or decline reason |
| Records of each flight, and reports of close encounters with crewed aircraft | Task records with reference, UTC times and aircraft; logs with positions and traffic (`ADSB_VEHICLE`) |

Because the mechanisms are generic, a change in a rule changes a manager's configuration (limits, blockers, confirmation policy) and leaves the messages unchanged.

## Part 5: Interoperability mappings

These mappings are informative. They let a bridge translate between MAVLink and the systems around a DFR response without losing meaning.

### 5.1 Dispatch unit status

CAD systems track units with status codes, which agencies map to common codes when they exchange data. The NENA Emergency Incident Data Object (EIDO) lists "UnmannedAerialVehicle" as a unit type. APCO ANS 1.116.2 defines common status codes for data exchange. A bridge can derive a unit's status from `TASK_MANAGER_STATUS` and `TASK_STATUS`:

| MAVLink | Dispatch unit status (APCO ANS 1.116.2-2020 codes; "Not available" is the EIDO primary unit status NotAvailable) |
|---|---|
| Readiness ready, no task | Available |
| Not ready: maintenance | Out of service |
| Not ready: aircraft, dock or equipment fault, or energy without charging (battery health) | Equipment issues |
| Not ready: no remote pilot | Unmanned |
| Not ready: weather or airspace, or energy while the dock charges the aircraft (`DOCK_CHARGE_STATE_CHARGING`) | Not available, at station (a hold, not a fault) |
| Request sent with no status yet, or outcome unknown (3.10) | Assigned (outcome unknown), never Available |
| `TASK_STATE_PENDING_CONFIRMATION` | Assigned (decision pending) |
| `TASK_STATE_ACCEPTED` | Acknowledged |
| `TASK_PHASE_LAUNCHING` | Dispatched |
| `TASK_PHASE_EN_ROUTE` | En route |
| `TASK_PHASE_ON_SCENE` | On scene (arrived) |
| `TASK_PHASE_RETURNING` | Cleared, returning to station |
| `TASK_PHASE_LANDED` with `TASK_STATUS_FLAGS_LANDED_AWAY` | At location (landed away from the unit's docks and normal landing sites) |
| `TASK_PHASE_LANDED` at the dock, not secured | At station, not available |
| `TASK_PHASE_SECURED`, then readiness ready again | Available |

With a fleet manager, an aircraft on a task is its own dispatch unit. A task with several aircraft, or a group, then maps to one incident with several units.

The aircraft takes its status from its current assignment. The current assignment is found among the reports that name the aircraft in tasks that are not terminal. It is the one with the highest `aircraft_index` whose assignment has not ended. A report of an ended assignment, or of a terminal task, never overrides it.

MAVLink readiness does not tell idle aircraft apart, so a board shows the fleet's idle aircraft as one entry, with `aircraft_ready` of `aircraft_total` available. Where the deployment allows, it can instead take each aircraft's availability from its dock bay (`DOCK_STATUS`). `aircraft_type` tells the board what kind of aircraft each unit is.

A unit without a dock has no `TASK_PHASE_SECURED`. It is at station once landed and disarmed at its recovery site, and available when its readiness is ready again.

The remaining states, outcomes and blockers map as follows:

- `TASK_STATE_RECEIVED` shows as pending, `TASK_PHASE_PREPARING` as accepted and `TASK_PHASE_LANDING` as returning.
- A task that ends without a flight returns the unit to its readiness status.
- `TASK_READINESS_UNKNOWN` shows Not available, never Available.
- The blockers for link, navigation, Remote ID, payload and time show Equipment issues. Those for no aircraft, configuration, policy and recovery site show Not available, at station.

A unit is never shown as available while it has a task that may still fly. It is also never shown as available before its aircraft is secured and its readiness reports ready. For a unit without a dock, secured means landed and disarmed at its recovery site.

Figure 22 shows the mapping as the unit status board that dispatch sees, numbered as the steps of one response.

<p align="center">
  <img src="0021-drone-as-first-responder/unitstatus.svg" alt="Above, a city seen from the side follows one DFR response; numbered badges mark the steps. On the left, an operations center, cut open: a small unit status board on the wall, labeled status board, with a magnifier; the dispatcher's console with a headset and a question mark, labeled dispatch (1, the request is sent and no status has come back); and the remote pilot's laptop with the QGroundControl logo and accept and decline signs, labeled remote pilot (2, the decision is pending). On a rooftop labeled Dock, the dock with its lid open and a weather mast (3, accepted, the dock prepares), the aircraft landed on its pad (9, landed, not secured), and on the facade 10 (secured, ready again). Above the dock the aircraft lifts off (4). A dashed orange track labeled to the incident arcs over the city (5, en route) to the aircraft on scene (6), which holds at a standoff with its camera slanting onto a pin in the street, inside a dashed ellipse labeled arrival radius, while a responder vehicle drives toward it. A dashed orange track labeled return leads back to the dock (7, returning), with a dotted branch to an alternate site with a rally flag, where the aircraft has landed (8, landed away). A dotted indigo arrow, labeled with the MAVLink logo and status, runs from the dock to the operations center's antenna. Below, the unit status board for a unit of type UnmannedAerialVehicle, derived by a bridge from TASK_MANAGER_STATUS and TASK_STATUS. Without a task, or after a task that ended without a flight, from TASK_MANAGER_STATUS: TASK_READINESS_READY with no task shows Available; TASK_READINESS_UNKNOWN shows Not available, never Available; TASK_READINESS_NOT_READY with a blocker for maintenance shows Out of service; for the aircraft, dock, link, navigation, Remote ID, payload or time, or energy without charging (battery health), Equipment issues; for no remote pilot, Unmanned; for weather, airspace, no aircraft, configuration, policy or recovery site, or energy while the dock charges, Not available, at station (a hold, not a fault). A fleet manager with several aircraft shows its idle aircraft as one entry, aircraft_ready of aircraft_total, for example Available, 2 of 3 aircraft, or each aircraft from its dock bay (DOCK_STATUS); aircraft_type tells the kind of aircraft. A red rule: a unit is never shown as available while it has a task that may still fly, or before its aircraft is secured (without a dock: landed and disarmed at its recovery site) and its readiness reports ready. With a task, from TASK_STATUS state and phase: 1, a request sent with no status yet, or an unknown outcome (3.10), shows Assigned (outcome unknown), never Available; 2, TASK_STATE_PENDING_CONFIRMATION or TASK_STATE_RECEIVED shows Assigned (decision pending); 3, TASK_STATE_ACCEPTED or TASK_PHASE_PREPARING shows Acknowledged; 4, TASK_PHASE_LAUNCHING shows Dispatched; 5, TASK_PHASE_EN_ROUTE shows En route; 6, TASK_PHASE_ON_SCENE shows On scene (arrived); 7, TASK_PHASE_RETURNING or TASK_PHASE_LANDING shows Cleared, returning to station; 8, TASK_PHASE_LANDED with TASK_STATUS_FLAGS_LANDED_AWAY shows At location (landed away from the unit's docks and normal landing sites); 9, TASK_PHASE_LANDED at the dock, not secured, shows At station, not available; 10, TASK_PHASE_SECURED, then readiness ready again, shows Available. Two notes: without a dock there is no TASK_PHASE_SECURED, and a unit landed and disarmed at its recovery site is At station, then Available when readiness is ready; a fleet's aircraft on a task is its own unit, with the status of its current assignment (the highest aircraft_index not ended), and several aircraft or a group of tasks make one incident. A key gives the colors in this figure: green, Available; orange, on a task or aircraft not yet secured; amber, not ready: a hold; red, not ready: maintenance or a fault.">
</p>

<p align="center"><em>Figure 22. How a bridge derives the unit status that dispatch shows from TASK_MANAGER_STATUS and TASK_STATUS, numbered as the steps of a response in the scene. A unit shows Available only with no task that may still fly, its aircraft secured and its readiness ready. Logos name example implementations.</em></p>

### 5.2 NG911 requests and emergency resource messages

NG911 conveyance (NENA-STA-024.1.1-2025) and OASIS EDXL-RM 1.0 describe how requests for resources are answered. The task states map onto them:

| MAVLink | NENA-STA-024 response | EDXL-RM |
|---|---|---|
| `TASK_STATE_RECEIVED` | 182 Queued | |
| `TASK_STATE_PENDING_CONFIRMATION` | 180 Offered | |
| `TASK_STATE_ACCEPTED` | 200 (accepted) | Accept |
| `TASK_STATE_ACCEPTED` with `TASK_STATUS_FLAGS_CONDITIONAL` | 200 (accepted) | Provisional |
| `TASK_STATE_DECLINED`, `TASK_REASON_OUT_OF_AREA` | 606 | Decline |
| `TASK_STATE_DECLINED`, `TASK_REASON_NOT_AUTHORIZED` or `POLICY` | 403 | Decline |
| `TASK_STATE_DECLINED`, `TASK_REASON_UNSUPPORTED` | 488 | Decline |
| `TASK_STATE_DECLINED`, other reasons (including `TASK_REASON_BUSY` and `TASK_REASON_NOT_READY`) | 603 | Decline |
| `TASK_STATUS.eta`, `remaining_time` | | EstimatedArrival, EndAvailable |
| No answer (outcome unknown) | 504 | |

With several aircraft, the response follows the task's state, which is the same in every report. EstimatedArrival and EndAvailable come from each aircraft's report, one resource per aircraft.

This protocol deliberately differs from NG911 guidance in one case. For a 504 (no answer), that guidance allows retrying or trying an alternate agency. For aircraft, an unanswered request may already have launched one, so this protocol requires reconciliation before another unit is sent (3.10).

The name "RequestReturn" in EDXL-RM means that an owner wants its resource back. This protocol avoids it and uses release and cancellation instead.

### 5.3 TAK and Cursor on Target

TAK clients exchange tasking and replies as Cursor on Target (CoT) events. A bridge links each reply to its tasking with the `p-t` relation. It maps task states to the CoT reply types (named as in MITRE CoTtypes.xml):

| MAVLink | CoT reply |
|---|---|
| `TASK_STATE_RECEIVED`, `TASK_STATE_PENDING_CONFIRMATION` | `y-a-r` received |
| `TASK_STATE_ACCEPTED` | `y-a-w` wilco |
| `TASK_STATE_ACTIVE` | `y-s-e` executing |
| `TASK_STATE_ACTIVE` ending on a release or cancellation, aircraft returning | `y-s-c` canceling |
| `TASK_STATE_COMPLETED` | `y-c-s` complete, success |
| `TASK_STATE_DECLINED` with `TASK_REASON_BUSY`, `TASK_REASON_NOT_READY` or `TASK_REASON_STAFFING` (no aircraft or crew available) | `y-c-f-a` fail, no assets |
| `TASK_STATE_DECLINED` with `TASK_REASON_INVALID` or `TASK_REASON_UNSUPPORTED` | `y-c-f-b` fail, bad request |
| `TASK_STATE_DECLINED` with `TASK_REASON_NOT_AUTHORIZED` or `TASK_REASON_POLICY` | `y-c-f-d` fail, denied |
| `TASK_STATE_DECLINED` with `TASK_REASON_DECLINED_BY_OPERATOR` (the remote pilot's decline without a reason) or any other reason | `y-c-f-r` fail, rejected |
| `TASK_STATE_EXPIRED`, or `TASK_STATE_DECLINED` with `TASK_REASON_DEADLINE` | `y-c-f-s` fail, stale |
| `TASK_STATE_CANCELLED` | `y-c-f-x` fail, cancelled |
| `TASK_STATE_FAILED` | `y-c-f` fail |

A declined task maps by its reason. A remote pilot's decline with a reason (for example `TASK_REASON_POLICY`) therefore maps as that reason does. From the first report of the active task whose reason is `TASK_REASON_RELEASED`, `TASK_REASON_CANCELLED_BY_REQUESTER` or `TASK_REASON_CANCELLED_BY_OPERATOR`, a bridge sends `y-s-c` in place of `y-s-e`. It does so until the task ends.

With several aircraft, each aircraft is its own marker, from its own position. The reply stays per task: it follows the task's state, which is the same in every report of the task. A bridge can choose each marker's symbol from the aircraft's `aircraft_type`. It takes each aircraft's task data from its current assignment (5.1).

A bridge places each aircraft from `GLOBAL_POSITION_INT` (latitude and longitude) and `GPS_RAW_INT.alt_ellipsoid` (1.5). It marks the tasking point from the target that a `TASK_STATUS` report carries (`latitude`, `longitude`, `target_radius`), when the report has one. Positions sent to TAK use the ellipsoid height (`GPS_RAW_INT.alt_ellipsoid`) for the CoT `hae` value. An altitude above mean sea level or above ground must not be put there. When the aircraft does not provide `alt_ellipsoid`, the bridge sends the CoT unknown height (hae 9999999.0) rather than 0.

A tasking that arrives from TAK is a candidate for a decision by the requester's operator. A bridge must not turn it into a `TASK_REQUEST` without that system's authorization. A bridge that sends one acts as a requester (Roles) and is authorized as one (1.2).

Figure 23 shows what a bridge sends to TAK for the unit and the task, with the position, camera and video messages of the profile (1.5, 1.6). It also shows how task states become CoT replies.

<p align="center">
  <img src="0021-drone-as-first-responder/tak.svg" alt="Three columns above and two panels below; numbered badges follow each item from MAVLink through the bridge to the TAK client. On the left, the DFR unit: a small scene with the aircraft (1) above a street, its camera (4) and the camera view (2) falling on a responder vehicle in a dashed tracking box (3) beside an incident pin, and a dock with its lid open and a weather mast on a rooftop labeled Dock; under it a task manager card that sends the task's status (5), and a requester card whose operator decides on each tasking from TAK (6), with a TASK_REQUEST arrow from the requester up to the task manager. A key below it: indigo arrows are MAVLink (the MAVLink logo), gray arrows are Cursor on Target (CoT), and a dashed gray arrow is the hand-off to the requester. In the middle, the TAK bridge, drawn as a server rack with the TAK logo: an observer that reads MAVLink and writes CoT events. 1, GLOBAL_POSITION_INT gives latitude and longitude, and GPS_RAW_INT gives the CoT hae from alt_ellipsoid; 2, CAMERA_FOV_STATUS gives where the camera looks; 3, CAMERA_TRACKING_GEO_STATUS gives what it tracks; 4, VIDEO_STREAM_INFORMATION gives where to get the live video, with access from a media server; 5, TASK_STATUS gives the CoT reply to the tasking (p-t) and the tasking point, from latitude, longitude and target_radius; 6, a CoT tasking from TAK is a candidate for the requester's operator, and beside a red cancel sign: no TASK_REQUEST from it without the requester's authorization; a bridge that sends one is a requester (Roles), authorized as one (1.2). Indigo arrows carry items 1 to 5 from the unit to the bridge and gray arrows carry them on to the tablet; a gray arrow brings the tasking from the tablet to the bridge, and the dashed arrow hands it to the requester. On the right, a TAK client on a tablet, with the TAK logo: a map of city blocks crossed by an avenue, with a compass marked N, the aircraft marker (1) labeled aircraft, a camera wedge and a dashed footprint of the camera view (2) with its look point, the tracked vehicle in a dashed tracking box (3), the tasking pin (6), and a reply box y-s-e, executing (5), joined to the pin by a dashed line labeled p-t; below the map, a live camera window labeled LIVE camera, with a key icon for short-lived access, showing the tracked responder vehicle in a box (4). Below left, task state to CoT reply (5), each reply linking to its tasking with p-t: a table from TASK_STATE and TASK_REASON values, prefixes omitted, to CoT replies, each row with an icon. RECEIVED and PENDING_CONFIRMATION, y-a-r received (an envelope); ACCEPTED, y-a-w wilco (a check); ACTIVE, y-s-e executing (an aircraft); ACTIVE with RELEASED, CANCELLED_BY_OPERATOR or CANCELLED_BY_REQUESTER, y-s-c canceling, which replaces y-s-e (an aircraft over its dock); COMPLETED, y-c-s complete, success (a check); DECLINED (a cancel sign) with BUSY, NOT_READY or STAFFING, y-c-f-a fail, no assets; with INVALID or UNSUPPORTED, y-c-f-b fail, bad request; with NOT_AUTHORIZED or POLICY, y-c-f-d fail, denied; with DECLINED_BY_OPERATOR or any other, y-c-f-r fail, rejected; with DEADLINE, y-c-f-s fail, stale; EXPIRED, y-c-f-s fail, stale (a clock); CANCELLED, y-c-f-x fail, cancelled (a cancel sign); FAILED, y-c-f fail (a warning sign). Below right, positions sent to TAK (1) and which height goes into CoT hae: the aircraft above a dock on a building, the ground, mean sea level and the ellipsoid, with a measure from each up to the aircraft. Above home (the dock), GLOBAL_POSITION_INT.relative_alt, above ground, and above mean sea level, GLOBAL_POSITION_INT.alt, each with a cancel sign, never go into hae; above the ellipsoid, GPS_RAW_INT.alt_ellipsoid, with a check, is hae. With a question mark: alt_ellipsoid missing, hae 9999999.0, not 0. A red note: a bridge never invents a position for an aircraft whose position is unknown, for example by placing it at its dock (1.5). An amber note with a lock: dock, control station and live aircraft positions are not republished beyond what is required (4.2).">
</p>

<p align="center"><em>Figure 23. A TAK bridge turns MAVLink positions, camera status, video and task status into what TAK clients show, numbered from the aircraft through the bridge to the map. A tasking from TAK is a candidate for the requester's operator; a bridge that turns it into a TASK_REQUEST needs the requester's authorization and acts as a requester. Logos name example implementations.</em></p>

### 5.4 Other related work

- **UNIVIP** ([univip.org](https://univip.org/), draft 0.3, 2026) is a draft protocol for connecting vehicles and docks to video management and fleet systems. Its fleet profile defines dock states and an availability state with turnaround time and deployable range. It also defines dock prepare, launch and recover commands, and an operation identifier shared by vehicles and docks. These map onto `DOCK_STATE`, `TASK_READINESS` with its blockers and quantities, `MAV_CMD_DO_DOCK` actions, and the task key with its reference.

  UNIVIP's MAVLink annex notes that MAVLink has no failsafe-reason message and no control lease. This proposal adds task reasons and relies on GCS control handover.
- **Vendor lifecycle events.** At least one dock vendor's public event interface ([event API](https://fh.dji.com/user-manual/en/custom-development/flighthub-sync-release/event-api.html)) reports DFR stages close to the task phases here. The stages are dispatch, taking off, flying to scene with an arrival estimate, on scene, returning with a reason, and ended. Its reports carry an event identifier and an incident identifier. A gateway can map these stages onto `TASK_STATUS`.
- **Video metadata.** Systems that carry MISB ST 0601 KLV in their video can put the task reference in the Mission ID (tag 3). They can also put the task's start time in the Event Start Time (tag 72).

## Part 6: Compatibility and implementation

### 6.1 Compatibility

- All new messages, commands and enums go into development.xml with `<wip since="2026-12"/>`. Systems that do not implement them ignore them.
- Changes to existing definitions: the description of `MAV_TYPE_CHARGING_STATION` (minimal.xml, no wire change), and `MAV_PROTOCOL_CAPABILITY_TASK_MANAGER` in standard.xml, with a wip marker as for `MAV_PROTOCOL_CAPABILITY_GRIPPER`. The next free bit, 2097152, is also proposed in the open [mavlink/mavlink#2624](https://github.com/mavlink/mavlink/pull/2624). This RFC uses 4194304 instead, and the maintainers allocate the final value. Discovery also works without the bit (by requesting `TASK_MANAGER_INFO`), so it can be dropped if reviewers prefer not to touch standard.xml.
- The enums reported only through `COMMAND_ACK.result_param2` (`DOCK_ACTION_ERROR`, `TASK_COMMAND_ERROR`) are added to the consistency-check allowlist, as `MAV_ARM_AUTH_DENIED_REASON` is today.
- Proposed IDs: messages 520 to 527 (with 528 to 531 left for siblings), commands 5400 to 5402 (with 5403 to 5411 left for siblings). At the time of writing these were free in every dialect, in ArduPilot's fork of the definitions and in every open pull request. The maintainers allocate the final values.
- The definitions in this RFC were checked against the full upstream set (mavlink/mavlink at c3c725a, 2026-11-28). The checks covered schema validation, unique IDs and names, enum references, and payload sizes (largest 106 bytes). With the definitions merged into minimal, standard, common and development.xml, the upstream consistency check (`scripts/xml_consistency_check.py`) reports only the two result enums that need allowlist entries.
- Each part can be implemented on its own and is discovered on its own. The profile needs no new definitions. A dock is found by `MAV_TYPE_CHARGING_STATION` and `DOCK_INFO`, and a task manager by `MAV_PROTOCOL_CAPABILITY_TASK_MANAGER` or `TASK_MANAGER_INFO`. A deployment can start with the profile and docks and add remote tasking later.

### 6.2 Extending the definitions

Every enum in this proposal can be extended by another dialect or by private values used within one system or deployment. A dialect can extend an enum because mavgen merges the enum's entries across the files it includes. Ranges are reserved so that extensions do not collide. Each enum states how a receiver treats a value it does not know, so that an extension never makes an existing receiver unsafe.

Extensions add enum values and bits only. Fields are added to the messages only by a revision of these definitions. A task type added by an extension therefore uses the existing fields of `TASK_REQUEST`.

- **Values.** Enums of values, carried in 8-bit fields, in command parameters and in `COMMAND_ACK.result_param2`, use 0 to 127 for these definitions and their future revisions. They use 128 to 191 for other dialects, allocated by the MAVLink maintainers as message ID ranges are. They use 192 to 254 for private values within one system or deployment. 255 is never used.
- **Bits.** For bitmask enums, the ranges depend on the field size. In 32-bit fields, bits 0 to 23 are for these definitions, 24 to 27 for other dialects and 28 to 31 for private use. In 16-bit fields, bits 0 to 11 are for these definitions, 12 and 13 for other dialects and 14 and 15 for private use. In 8-bit fields, bits 0 to 5 are for these definitions, bit 6 for other dialects and bit 7 for private use.
- **Private use.** Private values and bits are used only on links inside the deployment that defines them. A system that passes messages to another deployment (a gateway, a bridge, a mutual-aid link) sends no private value or bit. It declines a `TASK_REQUEST` that carries one (`TASK_REASON_UNSUPPORTED`). In status, it replaces a private value with the standard value that its definition names as its fallback, and clears private bits.
- **Fallback values.** Every private or dialect value names a standard value as its fallback. For a state or phase, the fallback is the standard one that the value refines, as the Lifecycle bullet requires. For a reason, it is a standard reason other than `TASK_REASON_NONE`, or `TASK_REASON_OTHER` when none fits.
- **Allocation.** Dialect values and dialect bits are allocated by the MAVLink maintainers, one dialect per bit, and recorded in the enum's description. Each dialect or private value names its standard fallback value in its description.
- **Lifecycle.** Extensions never add a terminal task state or a last phase. Every task still ends in one of the five terminal states. Every assignment still ends as 3.4 describes. It ends in `TASK_PHASE_LANDED` or `TASK_PHASE_SECURED`, or is handed to a task that replaced it, flown by the remote pilot, or lost. An extension state or phase refines a standard one that is not final, and is followed by a standard one. Its description names the standard value it refines.

A receiver treats a value or a bit that it does not know as the table says. This keeps the receiver on the safe side. Each enum's description states the same rule.

| Enum | A value or bit the receiver does not know is treated as |
|---|---|
| `TASK_TYPE` | Not supported: the manager declines the request with `TASK_REASON_UNSUPPORTED`, and other receivers show a task of unknown type |
| `TASK_STATE` | `TASK_STATE_UNKNOWN`: the outcome is unknown and the aircraft possibly airborne (3.10) |
| `TASK_PHASE` | A phase in progress; `TASK_STATUS_FLAGS_ARMED` and `TASK_STATUS_FLAGS_AIRBORNE` still say whether the aircraft flies |
| `TASK_REASON` | A reason the receiver cannot name, shown by its number, never `TASK_REASON_NONE`: in `aircraft_reason` it still means that the aircraft no longer serves the task |
| `TASK_ORIGIN` | Origin not stated |
| `TASK_READINESS` | `TASK_READINESS_UNKNOWN` |
| `TASK_ESTIMATE_RESULT` | Not feasible |
| `TASK_LINK_LOSS_ACTION` | Lost-link action unknown |
| `TASK_COMMAND_ERROR`, `DOCK_ACTION_ERROR` | A failure without a specific reason |
| `DOCK_STATE` | A bay that is not ready for launch or recovery |
| `DOCK_COVER_STATE` | A cover that is neither open nor closed: no launch and no landing |
| `DOCK_AIRCRAFT_STATE` | An aircraft present and not secured |
| `DOCK_CHARGE_STATE` | Possibly charging: the aircraft must not arm (2.6) |
| `DOCK_ACTIONS` | An unsupported action: the dock rejects the command with `MAV_RESULT_DENIED` and `DOCK_ACTION_ERROR_UNSUPPORTED` (2.3) |
| `GROUND_WEATHER_PRECIPITATION` | Precipitation of an unknown type |
| `TASK_READINESS_FLAGS` | A blocker in `blockers`, and a warning in `warnings` |
| `DOCK_FAULT_FLAGS` | A fault |
| `GROUND_WEATHER_FLAGS` | An adverse condition for launch decisions |
| `TASK_STATUS_FLAGS`, `DOCK_STATUS_FLAGS` | A fact the receiver cannot use: shown and logged, never acted on |
| `TASK_REQUEST_FLAGS` | Ignored by the manager. A flag that changes what the manager does therefore has a matching `TASK_FEATURE_FLAGS` bit, which the requester lists in `required_features` (3.3) |
| `TASK_FEATURE_FLAGS` | Not supported: a request that requires it is declined with `TASK_REASON_UNSUPPORTED` (3.3) |
| `TASK_AIRCRAFT_CAP_FLAGS` | For the manager, a capability that none of its aircraft has: it declines the request with `TASK_REASON_UNSUPPORTED` (3.3). For a requester reading `TASK_MANAGER_INFO.aircraft_caps`, a capability it does not use |
| `TASK_MANAGER_CAP_FLAGS`, `DOCK_CAP_FLAGS` | A capability the receiver does not use |

Each task type defines how it uses the fields of `TASK_REQUEST` (3.13). A type added by an extension states its own use. Fields a type does not use are sent at their invalid value, or 0 for a field without one, and are ignored. `DOCK_INFO.supported_actions` covers the dock actions with values 0 to 31. Support for other values is learned from the command's result.

### 6.3 Implementation and prototyping plan

Following MAVLink practice, the proposal is prototyped in development.xml before anything is promoted. The contributor, RIIS, commits to implementing it in the open-source projects that DFR systems already use, PX4 and QGroundControl first:

1. A development.xml pull request with the definitions, and a mavlink/libevents pull request with the common events.
2. PX4: the dock check before landing (2.5), so that a return or a lost-link landing never descends onto a dock that is not ready. The check is tested in simulation first. PX4 gets no task manager. The role stays outside the flight stack, on a companion computer, a dock controller or a gateway, and uses PX4's existing modes and commands.
3. QGroundControl: dock status and actions, task confirmation, task status and readiness. QGroundControl creates vehicles only for autopilot components today, so docks and task managers need explicit support.

Dock vendors implement the dock protocol. Dock and remote operations vendors or integrators implement the task manager role, and dispatch integrators the requester role. Other flight stacks and ground stations can follow the same definitions.

Promotion of each part to common.xml would follow the usual rule. That rule asks for at least one implementation in a flight stack or ground station that others do not oppose, and an end-to-end open-source demonstration.

### 6.4 Interoperability tests

Each test states the inputs and the expected observable result.

1. **Resend.** A request is sent three times with the same key, revision and fingerprint. One task exists, and every reply shows the same status.
2. **Conflict.** A request is sent again with the same key and revision but a different fingerprint. The task is unchanged, the reply shows the original fingerprint and a conflict event is sent.
3. **Lost reply.** The reply to a request is dropped. A later status query returns the task's real status, and no second task exists.
4. **Unknown key settled.** The request is withheld, the requester cancels the key with `Only If Not Started`, then the request is delivered. The cancellation is accepted and the request is answered with `TASK_STATE_CANCELLED` and no flight.
5. **Deadline.** The dock is made slow so the deadline passes during preparation. The task ends `TASK_STATE_EXPIRED` without takeoff. In a second run, the aircraft committed to the task is airborne when the deadline passes. The task expires and the aircraft is not sent.
6. **No time.** The manager loses valid UTC. It reports `TASK_READINESS_FLAGS_TIME` and declines deadline tasks with `TASK_REASON_TIME_UNAVAILABLE`.
7. **Pilot decline and expiry.** The pilot declines with a reason. The task ends `DECLINED` with that reason. In a second run, the pilot does not answer before the deadline. The task ends `EXPIRED`.
8. **Pilot takeover.** The pilot changes mode during the task. The manager sets `TASK_STATUS_FLAGS_OPERATOR_CONTROL`, stops steering and does not take control back.
9. **Failsafe.** A low-battery failsafe triggers on scene. The task reports `TASK_PHASE_RETURNING` with `TASK_REASON_ENERGY`, then a terminal state only after landing and disarming.
10. **Cancel at each point.** Cancellation before takeoff gives `CANCELLED` without flight. Cancellation after takeoff gives `CANCELLED` after return. Cancellation after arriving on scene gives `COMPLETED` with `TASK_REASON_RELEASED`.
11. **Restart.** The manager restarts mid-task, with and without persistent records. With records, status continues with increasing sequence numbers. Without records, queries return `TASK_STATE_NO_RECORD` and the record horizon moves to the restart. An Only If Not Started cancellation of the lost key after a restart without records is reported with `TASK_STATUS_FLAGS_RECORDED_UNKNOWN`. The test requester does not treat it as proof that the task never flew.
12. **Contact loss.** The manager loses its link to the aircraft. Status keeps the last known phase with `TASK_STATUS_FLAGS_AIRCRAFT_CONTACT_LOST`, and does not advance.
13. **Two requesters.** A second requester asks the busy manager for a task. It is declined `BUSY`. A pre-empting request from the first requester replaces its own task.
14. **Updates.** A location update while en route is applied and reported with the new revision. An update to a task that is not updatable is not applied, and an event says so.
15. **Late joiner.** A new ground station requests all task statuses and the manager status. It reconstructs the current tasks and readiness without waiting for changes.
16. **Authorization.** An unauthorized requester is declined `NOT_AUTHORIZED`. A confirmation from a station that is not in control is refused with `MAV_RESULT_NOT_IN_CONTROL`.
17. **Required features.** A request that requires a standoff from a manager that does not apply standoffs is declined `UNSUPPORTED`.
18. **Dock faults.** The cover is blocked, the pad is obstructed and the emergency stop is pressed. The dock refuses the affected actions with the matching reasons. The faults appear in `DOCK_STATUS`, and they clear only when the conditions end. A stop pressed at the site is not reset by any MAVLink action. A stop sent with `DOCK_ACTIONS_STOP_MOTION` is reset only by `DOCK_ACTIONS_RESET_STOP`, which moves nothing.
19. **Recovery without a link.** The link between the operations side and the unit drops during a task. The aircraft returns under its lost-link action, asks its dock to prepare for recovery, and lands.
20. **Charging and arming.** The aircraft is charging when a task is accepted. Charging stops before arming, and the battery never reports charging while armed.
21. **Delay, reordering and duplicates.** An emulated link delays messages by 0 to 120 s, reorders them and duplicates some. Each key yields one task, and no task starts after its deadline. Receivers apply status reports in sequence order.
22. **Limited link.** The requester lowers the status rates with `MAV_CMD_SET_MESSAGE_INTERVAL`. Every change of state still arrives. Readiness turns unknown when its validity passes without a newer status.
23. **Requester cut off.** The requester's link is cut for ten minutes while the remote pilot keeps control. The task continues unchanged. When the link returns, the requester recovers the task's status and the missed events.
24. **Clock holdover.** GNSS is removed from the manager. The manager keeps accepting deadline tasks while its time uncertainty allows, then declines them with `TASK_REASON_TIME_UNAVAILABLE`.
25. **Dock not ready on return.** The dock cannot open when the aircraft returns. The aircraft does not land on it and goes to an alternate.
26. **Old, future and replayed messages.** A status with an old or future `time_usec` is shown as stale or flagged. A recorded signed request replayed later is rejected by signing or answered as a resend.
27. **Estimates.** Estimates for points inside the operating area return `TASK_ESTIMATE_RESULT_FEASIBLE` with an arrival time. Estimates for points outside it return `TASK_ESTIMATE_RESULT_NOT_FEASIBLE` with `TASK_REASON_OUT_OF_AREA`. An estimate starts nothing and reserves nothing.
28. **Plan visibility.** A manager that flies a mission plan reports a `plan_id` equal to the aircraft's `MISSION_CURRENT.mission_id`. A replan after a location update changes it.
29. **Heartbeats on a shared link.** A requester's heartbeats reach the aircraft while the remote pilot station's link is cut. The aircraft takes its lost-link action after `link_loss_timeout`, because the requester sends no `MAV_TYPE_GCS` heartbeat.
30. **Revision changed during confirmation.** The requester updates a pending task while the pilot reviews it. The pilot's response for the older revision is refused with `TASK_COMMAND_ERROR_REVISION_CHANGED`.
31. **Broadcasts ignored.** A `TASK_REQUEST`, a task command and a `MAV_CMD_DO_DOCK` sent to system or component 0 change nothing, except `DOCK_ACTIONS_STOP_MOTION`.
32. **Several aircraft.** A request with `aircraft_min` 2 reaches a fleet manager with three ready aircraft in one dock. There are two assignments, each with its own report and `aircraft_count` 2, and the task's fields are identical in both. The aircraft launch one bay at a time, and the task is active from the first aircraft's arming.
33. **Continuous coverage.** With `TASK_REQUEST_FLAGS_CONTINUOUS`, an aircraft on scene nears its energy reserve after the start deadline. A relief launches, and the leaving aircraft departs only after the relief reports on scene with the target in view. With the relief held on the ground, the leaving aircraft still departs at its energy reserve. In that case, every report of the task sets `TASK_STATUS_FLAGS_COVERAGE_GAP` until the relief is on scene. A request with continuous coverage and `on_scene_duration` 0 is declined `INVALID`.
34. **Below the minimum.** One of two aircraft has a failsafe and no other can launch. Its report ends with `aircraft_reason` `TASK_REASON_FAILSAFE`, and every report of the task sets `TASK_STATUS_FLAGS_BELOW_MINIMUM`. The other aircraft keeps serving the task.
35. **Release one aircraft.** The requester releases one aircraft of two. That aircraft returns with `aircraft_reason` `TASK_REASON_RELEASED` and is not replaced. Releasing the other ends the task as `TASK_STATE_COMPLETED` with `TASK_REASON_RELEASED`, and no report sets `TASK_STATUS_FLAGS_BELOW_MINIMUM` after that release.
36. **All or none.** A group of three tasks sets `TASK_REQUEST_FLAGS_ALL_OR_NONE`, and the manager can serve two of them. All three end `TASK_STATE_DECLINED`, with `TASK_REASON_GROUP` where no reason of their own applies. In a second run, the third task is withheld past the earliest deadline of the group. The result is the same, except that the task whose deadline passed ends `TASK_STATE_EXPIRED`. The third task, when it arrives for a group already decided, is declined with `TASK_REASON_GROUP`.
37. **Older manager.** A request with `aircraft_min` 2 that requires `TASK_FEATURE_FLAGS_AIRCRAFT_COUNT` reaches a manager that does not apply it. The request is declined `UNSUPPORTED`, and no aircraft flies.
38. **Unknown values.** A receiver gets a `TASK_STATUS` with a `state` it does not know and a `DOCK_STATUS` with an unknown fault bit. The receiver shows the task's outcome as unknown with the aircraft possibly airborne, and the dock as faulted. A dock that receives an action it does not know rejects it with `MAV_RESULT_DENIED`. A receiver that gets an `aircraft_reason` it does not know shows that aircraft as no longer serving the task.
39. **Required aircraft.** A fleet with a fixed-wing aircraft and a multirotor gets a request with `TASK_AIRCRAFT_CAP_FLAGS_HOVER`. The multirotor flies it, and its report gives its `aircraft_type`. The same request to a fleet of fixed-wing aircraft only is declined `UNSUPPORTED`. A request with a required bit the manager does not know is also declined `UNSUPPORTED`.
40. **Fixed-wing and VTOL aircraft.** A fixed-wing aircraft asked for a 50 m standoff orbits at its minimum turn radius and reports `TASK_PHASE_ON_SCENE`. A VTOL aircraft that transitions near the launch site reports `TASK_PHASE_LAUNCHING` until its transition to forward flight ends. It reports `TASK_PHASE_LANDING` from its approach through its transition back to hover. An aircraft that lands at an alternate instead of its planned runway reports `TASK_STATUS_FLAGS_LANDED_AWAY`.
41. **Confirmation of a later aircraft.** In an accepted task with `aircraft_max` 3, a third aircraft is proposed. Its report sets `TASK_STATUS_FLAGS_AWAITING_CONFIRMATION` until its pilot answers. A response that names an aircraft that never had an assignment in the task is refused with `TASK_COMMAND_ERROR_NOT_ASSIGNED`. A request with `aircraft_min` 0, `aircraft_max` 2 and `TASK_REQUEST_FLAGS_REQUIRE_CONFIRMATION` stays pending until a pilot accepts an aircraft. A continuous request with `aircraft_min` 0 to a unit with one suitable aircraft is declined `UNSUPPORTED`.
42. **Capability discovery.** A fleet of a multirotor with a thermal camera and a fixed-wing aircraft reports `TASK_AIRCRAFT_CAP_FLAGS_HOVER` and `TASK_AIRCRAFT_CAP_FLAGS_THERMAL` in `TASK_MANAGER_INFO.aircraft_caps`. A request that requires `TASK_AIRCRAFT_CAP_FLAGS_SPOTLIGHT` is declined `UNSUPPORTED`.
43. **Launch docks.** A request whose `launch_system_ids` lists only a dock with no ready aircraft is declined `BUSY`. A request that names no dock of the manager is declined `UNSUPPORTED`. A request that lists a dock whose free aircraft is already in the air can be served by that aircraft.
44. **Several pilots.** Two aircraft of one task are under two remote pilots. Each pilot accepts its own aircraft. One pilot's `MAV_CMD_TASK_CANCEL` with param 5 = 0 returns only its aircraft, with `aircraft_reason` `TASK_REASON_CANCELLED_BY_OPERATOR`, while the task goes on. With `aircraft_min` 2 and both pilots declining, the task is declined with the last pilot's reason.
45. **Pre-emption with several aircraft.** A pre-empting task with `aircraft_max` 1 takes over one of two aircraft. The other returns, and the old task ends with `TASK_REASON_PREEMPTED` only once that aircraft is settled.
46. **Aircraft count updates.** An update that lowers `aircraft_max` returns the extra aircraft with `aircraft_reason` `TASK_REASON_RELEASED`. After the deadline, an update that raises `aircraft_min` is not applied, and the task update not applied event is sent.
47. **Fleet readiness.** A fleet of three aircraft has one aircraft charging and one in maintenance. It reports `aircraft_total` 3, `aircraft_ready` 1, readiness `TASK_READINESS_READY` and no blocker. With weather over its only site, it reports the weather blocker. A fleet of one type reports that `aircraft_type` before it chooses an aircraft.
48. **Estimates from a fleet.** An estimate from a fleet with two ready aircraft reports `aircraft_available` 2. It also reports the arrival time and type of the aircraft that would arrive first. Asked with `TASK_AIRCRAFT_CAP_FLAGS_HOVER` in param4, the estimate counts only aircraft that can hover.
49. **Groups.** In a group without all or none, cancelling one task leaves the others unchanged. A task whose `group_size` differs from the others, or that sets `TASK_REQUEST_FLAGS_ALL_OR_NONE` without a group, is declined `INVALID`.
50. **Assignment limit.** A task with continuous coverage reaches 255 assignments. It makes no further assignment, and sets `TASK_STATUS_FLAGS_BELOW_MINIMUM` when its aircraft leave.
51. **Fleet link loss.** The manager's backhaul is cut while three aircraft from docks side by side are on scene. All three return under their lost-link actions at different altitudes.
    - The docks take turns: the aircraft that reports a critical battery lands first, with `DOCK_STATUS_FLAGS_RECOVERY_URGENT` set on its bay. Once it has disarmed, its bay releases the turn and secures it without the manager. The other two then land in order of `recovery_margin`. A fourth aircraft returning from farther away does not compete before its bay's preparation is due.
    - In a second run, a launch has armed on one pad, and a neighbor's urgent aircraft holds until the takeoff has left the approach area. Each waiting aircraft holds at its own point and repeats its request.
    - In a third run, an aircraft that enters the approach area and then stops reporting releases the turn after the configured times. The urgent aircraft holding nearby then lands.
    - In a fourth run, a launch yields to a neighbor's recovery. An aircraft that arms in the bay that yielded, once the neighbor is ready, does not commit. It stays on the pad until the landing is on the pad. One that arms in that bay before the neighbor is ready commits the launch. In that case, the neighbor does not report itself ready, and its aircraft holds until the launch has left the approach area.
52. **Recovery at another dock without a link.** An aircraft is launched from dock A for a task that recovers to dock B. It loses all links on scene. It returns to dock B, which readies the bay assigned to it (`DOCK_ACTIONS_ASSIGN`) at its request, and lands there.
53. **Binding altitude.** A request that lists `TASK_FEATURE_FLAGS_OBSERVATION_ALTITUDE` with an altitude the manager cannot fly is declined `AIRSPACE`. Without the bit, the manager lowers the altitude to its limit.
54. **Task manager conflict.** Two managers that are not in a chain report the same aircraft. Each sends the task manager conflict event, reports that aircraft as not ready, and declines new tasks for it until the conflict is resolved. A chained manager that reports a downstream aircraft in its `TASK_STATUS` causes no conflict at the manager that commands that aircraft. Its final reports after the task ends raise no conflict either.
55. **Chained manager.** A coordinator sends a task to a site manager with the same deadline and reference. The coordinator reports the site manager's assignment as its own.
    - When the site manager's reply is lost, the coordinator reconciles with it and sends the task to no other manager.
    - A copy of the task that the site manager sends back to the coordinator is declined `INVALID` as a loop. A task with the same reference and target from another requester is handled as a separate task.
    - The site manager raises no conflict for the coordinator's reports of its aircraft, also after the assignment has ended.
    - An Only If Not Started cancellation at the coordinator, while the site manager's task has not started, is answered `MAV_RESULT_IN_PROGRESS` until the site manager answers. It is then accepted, and the coordinator's task ends as cancelled.
    - With the coordinator cut off after the site manager accepted the task, the cancellation is refused at once with `TASK_COMMAND_ERROR_ALREADY_STARTED`. The coordinator's task neither expires nor ends while the outcome is unknown.
    - When the site manager has not answered the task request and cannot be reached, the cancellation ends with `MAV_RESULT_TEMPORARILY_REJECTED`. The forwarded cancellation still takes effect when it arrives.
56. **Dock return to idle.** After `DOCK_ACTIONS_RETURN_TO_IDLE`, the bay reports `DOCK_STATE_IDLE` with the cover `CLOSING` until it is closed. During `DOCK_ACTIONS_SECURE`, the command is rejected as busy. A `DOCK_ACTIONS_PREPARE_RECOVERY` sent while the cover closes replaces it, and the cover reopens.
57. **TAK replies.** A bridge maps a task declined `BUSY` to `y-c-f-a`, declined `UNSUPPORTED` to `y-c-f-b` and declined `NOT_AUTHORIZED` to `y-c-f-d`. It maps a task declined by the remote pilot without a reason to `y-c-f-r`, an expired task to `y-c-f-s` and a failed task to `y-c-f`. Each reply is linked to its tasking with `p-t`.
58. **Chained continuous coverage.** A coordinator serves a continuous task through a site manager. The site manager's reliefs after the deadline appear as new assignments of the coordinator's task. The coordinator sends no new downstream task after the deadline.
59. **Docks of two managers.** Two docks side by side are served by two managers.
    - A launch from one waits while the other's bay holds the turn for a recovery, and the landing aircraft lands first.
    - A dock that cannot hear the other for 3 s treats it as holding the turn. It sets `DOCK_STATUS_FLAGS_NEARBY_NOT_HEARD` and sends the nearby dock not heard event, and its manager reports `TASK_READINESS_FLAGS_DOCK` as a blocker.
    - An operator removes the silent dock from the sequencing, and launches resume. The silent dock is included again as soon as it is heard.
60. **Mixed answers in a chain.** A coordinator sends the two parts of a task for two aircraft (`aircraft_min` 2) to two site managers.
    - The coordinator forwards an Only If Not Started cancellation while neither reports its task as started. One site manager accepts, and the other's task starts before the cancellation reaches it. The coordinator refuses with `TASK_COMMAND_ERROR_ALREADY_STARTED`. The cancelled part ends with `aircraft_reason` `TASK_REASON_CANCELLED_BY_REQUESTER`, and the task goes on with the part that started, with `TASK_STATUS_FLAGS_BELOW_MINIMUM`.
    - In a second run, a downstream task is already active, and the coordinator refuses at once without forwarding the cancellation.
    - In a third run, a site manager has accepted its part and then cannot be reached, so that part is active only as a precaution. The coordinator forwards the cancellation, keeps it in force and answers `MAV_RESULT_TEMPORARILY_REJECTED`.

# Alternatives

## A DFR message family

DFR could get its own family of messages and commands: a DFR mission request, a DFR status, a DFR dock state. MAVLink services are named for what they do (camera, gimbal, winch, illuminator), so that every application that needs the function can use them. Docks serve inspection, security, delivery and wildfire work as much as DFR. Any operations center that tasks an automated unit needs a durable remote task. The task needs a deadline, a reference and a lifecycle that keeps acceptance apart from physical progress.

A DFR family would duplicate these services under another name and split implementations. What is specific to DFR (CAD references, unit status, NG911 responses) stays in the profile and in the bridges to dispatch systems.

## Requesting a task with a command

A command (for example a `MAV_CMD_DO_TASK` sent with `COMMAND_INT`) would reuse the command protocol and its acknowledgements. It does not fit:

- A request needs more than seven parameters. It needs the key, a 64-bit UTC deadline, and the target with its altitude reference and uncertainty. It also needs standoff, observation altitude, duration, recovery dock, number of aircraft, launch docks, required aircraft capabilities, group, revision, fingerprint and reference.
- `COMMAND_ACK` answers one transmission on one link. A task lives for an hour, outlives links and restarts, and changes state many times, so its status needs its own message.
- The command protocol has no identity that survives a lost acknowledgement and a restart. `command_opaque_id` ([mavlink/mavlink#2458](https://github.com/mavlink/mavlink/pull/2458)) correlates a command with its acknowledgement; it is not a durable task identity.

The short actions on an existing task (cancel, confirm) are commands, because they fit the command protocol well.

## Dispatch flies the aircraft directly

Dispatch could upload a mission or send `MAV_CMD_DO_REPOSITION` and `MAV_CMD_DO_ORBIT` to the aircraft. That puts flight control in software that does not know the aircraft's limits, terrain, geofence, energy or dock. That software is also not the remote pilot in command. This approach has no deadline, no decline with a reason, no confirmation and no lifecycle beyond mission progress. Two requesters would also overwrite each other's missions. A task manager may use these interfaces internally (3.13); the requester states the intent.

## Task identity assigned by the manager, or a UUID

- **Manager-assigned IDs.** The requester learns the ID only from the reply. If the reply is lost, the requester can neither ask about the task nor cancel it. That is the situation in which a second aircraft gets sent.
- **UUIDs.** A 128-bit identifier is globally unique, but it does not fit command parameters and adds 12 bytes to every message. It also adds little inside one MAVLink network, where the requester's system and component IDs already scope the key. Records that leave the network add the manager's identity and the UTC time. A UUID can be added later as an extension field if records need one.
- **Command correlation only.** `command_opaque_id` correlates one command with its acknowledgement. The dock actions can use it, but it does not identify a task.

## A relative deadline

A time to live counted from reception ignores the time spent before reception, in queues and gateways, which is the delay that matters. A time to live counted from sending needs the receiver to know when the request was sent, which is an absolute time again. A budget that each gateway decrements would need every bridge, cloud service and dispatch queue to implement it.

The only form that bounds the whole path is an absolute UTC deadline that the receiver enforces, declining explicitly when it has no valid time. RFC 9 ([mavlink/rfcs#9](https://github.com/mavlink/rfcs/pull/9), 2018) proposed stamping commands with vehicle time and UTC for the same reason. It was closed in 2019 without adoption. This proposal applies the idea only to the start of a task, enforced by the receiver, and fails safe without valid time.

## Launch readiness from events and arming checks only

[mavlink/mavlink#1305](https://github.com/mavlink/mavlink/issues/1305), a proposal for pre-arm status, was closed in November 2026 because the events interface covers that case. Events and arming checks answer whether a flight stack can arm and run a mode, with detail for the remote pilot.

Dispatch asks a different question, about a unit rather than a flight controller. Can it take a task now, how soon would it be airborne, and how far can it go and for how long? If not, why not? The answer combines the dock, the weather, airspace, crew, maintenance and the unit's commitments, which no flight stack knows.

The answer must also be readable by dispatch software that does not load event metadata. Today it would need code for each flight stack, because PX4 reports readiness through events and ArduPilot through `SYS_STATUS` and text messages ([QGroundControl#15353](https://github.com/mavlink/qgroundcontrol/pull/15353)). The readiness summary relies on the flight stack's checks for the aircraft and leaves them authoritative for arming.

## The dock as a vehicle with modes

A dock could be a vehicle type with custom or standard modes (opening, charging, ready). Modes are mutually exclusive, while a dock's cover, aircraft presence, charging and faults are independent and are reported separately (Principle 2). Standard modes describe flight behavior, and a dock with several bays would need a mode per bay. A small interface in the style of the winch and illuminator services is clearer.

## Cancelling with COMMAND_CANCEL

`COMMAND_CANCEL` cancels a long-running command in progress. A task is not a command in progress. It may wait in a queue, wait for the pilot, be flying, or be unknown to the manager (a request that has not arrived). Cancellation must work by task key in every one of these cases, including recording a key the manager has never seen. No flight stack or ground station implements `COMMAND_CANCEL` today. The dock's long-running actions could use it once it is implemented; this proposal does not depend on it.

## Pilot confirmation through arm authorization

`MAV_CMD_ARM_AUTHORIZATION_REQUEST` lets an aircraft ask an external authority before arming. Using it for the pilot's decision would place the decision at arming, after the dock has prepared. The direction would also be wrong: the aircraft asks, and the request carries no task. The pilot decides on the task before anything moves. A deployment can still use arm authorization as well, for example for an airspace authorization.

## Component metadata instead of information messages

`DOCK_INFO` and `TASK_MANAGER_INFO` could be component metadata files (JSON over MAVLink FTP). Metadata suits static descriptions with rich, vendor-specific detail. The capabilities that dispatch checks before it sends a request must be readable without FTP and JSON parsing, over limited links and by bridges that are not ground stations. The same holds for `CAMERA_INFORMATION` and `GIMBAL_MANAGER_INFORMATION`. Vendors can still publish component metadata for detail.

## Ground weather inside the dock status, or from the aircraft's wind estimate

Weather fields could be part of `DOCK_STATUS`. A separate message keeps the dock status small and lets standalone weather stations at launch sites use the same message. `WIND_COV` is the aircraft's own wind estimate in flight; it is not a ground observation and carries no precipitation, visibility or cloud base.

## Keeping DFR above MAVLink

Dispatch systems, TAK and cloud services could integrate with docks only through vendor cloud interfaces or a higher-level protocol such as the UNIVIP draft. They do so today through bridges, and will continue to.

But the properties that keep a response safe must hold at the component that launches the aircraft. They are the deadline enforced where the launch happens, idempotent keys, cancellation that settles an unknown outcome, and landed, disarmed and secured reported separately. For systems built on open autopilots, that component speaks MAVLink. Without a common MAVLink interface, every open-autopilot dock and manager defines its own, and every bridge is written again for each of them. This proposal gives the bridges one interface to map.

## A new MAV_TYPE for docks

A `MAV_TYPE_DOCK` would be clearer by name. `MAV_TYPE_CHARGING_STATION` (31) already exists with a matching meaning and is unused. So this proposal extends its description instead of adding a second type for the same thing.

## A flag that turns a task request into an estimate

`TASK_REQUEST` with an "estimate only" flag would reuse the request's fields. A manager that does not know the flag would launch. A message that can start a flight must never gain a flag that makes it harmless, because older receivers ignore flags they do not know. An open draft RFC on fence altitudes ([mavlink/rfcs#29](https://github.com/mavlink/rfcs/pull/29)) records the same risk. In that case, an older flight stack accepts a command with new parameters and does not act on them. Estimates therefore use `MAV_CMD_REQUEST_MESSAGE`, which starts nothing.

## Reserving a unit with an estimate

An estimate could hold the unit for a short time, like the first phase of a two-phase commit. This would let dispatch compare units and then confirm one. A hold that is never confirmed (the dispatcher chose another unit, or the link dropped) blocks a unit during an emergency. It also needs its own expiry and cancellation. Pending confirmation already gives a short, visible hold once a request is sent. Reservations can be added later if operations show a need.

## The route inside the task status

`TASK_STATUS` could carry the route. That duplicates the mission protocol, which already transfers plans with flow control and identifies them (`MISSION_CURRENT.mission_id`). The task status links to the plan with `plan_id` instead.

## Letting the requester set the lost-link behavior

A request could say what the aircraft does if a link is lost. The aircraft's lost-link action is set before flight, under the remote pilot's authority and often as a condition of the operating authorization. So a dispatcher must not change it per task. The manager reports it (`TASK_MANAGER_INFO.link_loss_action`), and dispatch plans around it.

## Prefixed names

The messages could carry a longer prefix, such as `REMOTE_TASK_REQUEST`, because "task" is a common word in a namespace that every MAVLink system shares. This proposal keeps the short names because the service is meant as MAVLink's general way to task an automated unit, as `MISSION_*` is for missions. The maintainers may prefer a prefix before promotion (see Unresolved Questions).

## Only a number of aircraft, or only groups of tasks

A task could only take a number of aircraft, or a requester could send one task per aircraft and group them. The two serve different needs. A number fits one intent served by interchangeable aircraft, which the manager may place, replace and rotate on its own, as continuous coverage needs.

A group fits different intents that belong together, such as several observation points around one incident. The requester wants to follow, change and end them one by one, and sometimes to have them accepted together. A number alone cannot state different intents. Groups alone would leave the requester to replace aircraft itself, without the manager's knowledge of their energy and readiness.

## Naming the aircraft in a request

A request could name the aircraft that fly it. Allocation needs what only the manager knows. Only the manager knows the readiness, energy, position and dock bay of each aircraft, and the other flights it must keep them separated from. A named aircraft that is not ready would hold up the task while another could fly it. A requester that needs to limit the choice names the docks the aircraft may launch from (`launch_system_ids`), and the manager chooses within them.

## A list of aircraft types in a request

A request could name the kinds of aircraft it accepts, such as multirotors or VTOL aircraft. The kind is only a proxy for what the task needs. A steady close view needs an aircraft that can hover, which a VTOL aircraft can do and a fixed-wing aircraft cannot. A thermal view needs a thermal camera, which no kind of aircraft implies. A list of types would exclude aircraft that could do the task and admit some that cannot.

Required capabilities (`required_aircraft_caps`) state the need itself. Every kind of aircraft can be matched against them, and a new kind of aircraft needs no change in requesters.

## Messages between aircraft

The aircraft of a task could exchange messages with each other directly, for example to share their positions. In this proposal the manager coordinates its aircraft through each aircraft's normal modes and commands and keeps them separated, so the aircraft need nothing new, and the protocol defines no messages between aircraft.

## A custom value with its own field

Each enum could have one value that means custom, with a separate field for the custom code, as `HEARTBEAT` pairs `base_mode` with `custom_mode`. That adds a field to every message that carries an enum. A receiver that does not know the custom code still cannot tell what is safe. Reserved ranges with a fixed rule for unknown values need no extra field (6.2). They keep every field self-describing for a receiver that knows the extension, and safe for one that does not.

## A store-and-forward transport layer

A delay-tolerant transport, with store-and-forward and custody transfer, could carry requests over intermittent links. The properties that matter for safety come from the messages themselves (idempotent keys, a deadline enforced by the receiver, reconciliation by key). They hold over any transport, including such a layer where a deployment uses one. So the protocol does not need one.

# Unresolved Questions

- [ ] **System IDs wider than 8 bits.** ArduPilot ([ArduPilot#33734](https://github.com/ArduPilot/ardupilot/pull/33734)) and QGroundControl ([QGroundControl#15181](https://github.com/mavlink/qgroundcontrol/pull/15181)) have merged support for 32-bit system IDs. These IDs are carried in a MAVLink 2 header extension that the C library generated by pymavlink implements. [mavlink/rfcs#20](https://github.com/mavlink/rfcs/pull/20) proposed 16-bit IDs. Every system ID field in this proposal is 8-bit, as in every message in common.xml today. Should the system ID fields (requester, aircraft, dock, launch and recovery docks) be 32-bit from the start? The cost is 3 bytes per system ID, and command parameters carry up to 24 bits exactly.
- [ ] **Readiness per task type.** A unit may be able to observe a point but not an area, or stream video but not launch. Is one readiness for launching enough, or should readiness be reported per task type?
- [ ] **Area shapes.** `TASK_TYPE_OBSERVE_AREA` is a circle. Are polygons needed, and how should they be sent (for example as mission protocol fence items)?
- [ ] **Handing control back.** After the remote pilot takes direct control, the manager does not resume the task by itself. Should the pilot be able to hand the task back, or is a new task enough?
- [ ] **Return to a dock as a standard mode.** Managers and ground stations need a uniform way to command a precision return to the aircraft's dock. Is `MAV_STANDARD_MODE_SAFE_RECOVERY` with rally points enough, or is a dock recovery mode needed?
- [ ] **Dock checks in flight stacks.** An aircraft must not descend onto a dock that is not ready for recovery (2.5). Should flight stacks learn their dock's state from `DOCK_STATUS`, so that this holds without a companion computer?
- [ ] **Multi-bay docks.** Is one system with bays, as proposed, right for every dock, or should large docks expose a component per bay?
- [ ] **Battery swapping.** The battery inventory of a swapping dock (slots, and charge and health per slot) is not modeled. Does dispatch need it, or only maintenance?
- [ ] **Battery storage charge.** Docks may keep batteries at storage charge and top them up before a launch, which changes `time_to_launch`. Should readiness say that a launch now would start with a partly charged battery?
- [ ] **Events.** The common events proposed in 3.14 need identifiers in mavlink/libevents. Ground stations also need to show events from docks and task managers, which are not autopilots.
- [ ] **Component metadata.** Which metadata types, if any, should docks and task managers publish for vendor detail?
- [ ] **Control status.** `CONTROL_STATUS` is work in progress. Is taking the remote pilot in command from the `gcs_main` of each assigned aircraft (1.2) right for a manager that is its own system? Is a configured list of pilot stations an acceptable fallback where control status is not implemented?
- [ ] **Sharing intent between managers.** Managers that serve one scene are kept apart by the altitude layers that the requester assigns. Should managers share their intent (planned positions and altitudes) to keep their aircraft apart over one scene?
- [ ] **Horizontal sectors.** A 200 ft ceiling leaves room for about two layers. Should a requester also be able to give tasks at different managers their own horizontal sectors of a scene, in addition to altitude layers?
- [ ] **All or none across managers.** A chained manager can accept a group all or none only if one manager gets all its tasks. Should a manager be able to accept a task and hold it unstarted, so that all or none also works across managers?
- [ ] **Time until the minimum is on scene.** `TASK_ESTIMATE` gives the arrival time of the first aircraft. Should it also give the time until `aircraft_min` aircraft are on scene, which a request for several aircraft depends on?
- [ ] **Per-aircraft readiness in a fleet.** `TASK_MANAGER_STATUS` describes a fleet and the aircraft it would launch next. Should a fleet manager report readiness for each aircraft, so that each can be its own dispatch unit before it is tasked?
- [ ] **Recovery dock per aircraft.** With `recovery_system_id` 0 the manager chooses a recovery dock for each aircraft, which `TASK_STATUS` does not report. Should each report carry its recovery dock, as it carries its launch dock?
- [ ] **Estimates with full parameters.** `TASK_ESTIMATE` is requested for a location with default parameters. Should it also take the standoff, observation altitude and time on scene of a planned request, as it already takes the required capabilities?
- [ ] **Further task types.** Searching an area along a pattern, delivering an item (for example a flotation device) and relaying radio communications each need their own fields. Which should come first?
- [ ] **Remote ID for remote operations.** A docked aircraft flown from a remote station reports an operator location type (`OPEN_DRONE_ID_SYSTEM.operator_location_type`). Should that type be the aircraft's takeoff location or the remote pilot's station? Rules differ between jurisdictions and are changing.
- [ ] **Minimum record retention.** Should the protocol require a minimum `record_retention`, for example 24 hours? A requester could then always reconcile within a working shift.
- [ ] **Names.** Keep `TASK_*`, or use a prefix such as `REMOTE_TASK_*` before promotion to common.xml?
- [ ] **Further implementers.** RIIS implements the dock check in PX4 and the dock and task support in QGroundControl (6.3). Which dock vendors, task manager and dispatch integrators, and other flight stacks and ground stations will implement it?

# References

MAVLink:

- [RFC 0001: RFC format](https://github.com/mavlink/rfcs/blob/master/text/0001-rfc-format.md), [RFC 0014: Events interface](https://github.com/mavlink/rfcs/blob/master/text/0014-events_interface.md) and [RFC 0016: Standard modes](https://github.com/mavlink/rfcs/blob/master/text/0016-standard-modes.md).
- [MAVLink message definitions](https://github.com/mavlink/mavlink/tree/master/message_definitions/v1.0) (common.xml, development.xml, standard.xml and minimal.xml). The definitions in this RFC were checked against mavlink/mavlink at c3c725a (2026-11-28).
- [MAVLink developer guide: microservices](https://mavlink.io/en/services/): command, mission, events, component metadata, camera, gimbal, Open Drone ID, high latency, standard modes and message signing.
- Pull requests and issues: [mavlink/mavlink#862](https://github.com/mavlink/mavlink/pull/862) (`MAV_TYPE_CHARGING_STATION`), [#1146](https://github.com/mavlink/mavlink/pull/1146) (charging station identity), [#1305](https://github.com/mavlink/mavlink/issues/1305) (pre-arm status), [#1687](https://github.com/mavlink/mavlink/pull/1687) (mission item groups), [#2158](https://github.com/mavlink/mavlink/pull/2158) and [#2313](https://github.com/mavlink/mavlink/pull/2313) (GCS control handover), [#2458](https://github.com/mavlink/mavlink/pull/2458) (`command_opaque_id`); [mavlink/rfcs#9](https://github.com/mavlink/rfcs/pull/9) (multilink command handling), [#19](https://github.com/mavlink/rfcs/pull/19) (battery status), [#20](https://github.com/mavlink/rfcs/pull/20) (MAVLink 2.1) and [#29](https://github.com/mavlink/rfcs/pull/29) (fence altitude).

Flight stacks and ground stations:

- [PX4-Autopilot#29012](https://github.com/PX4/PX4-Autopilot/pull/29012) (low-battery failsafe after arming while charging).
- [QGroundControl#15353](https://github.com/mavlink/qgroundcontrol/pull/15353) (combining readiness reports), [QGroundControl#15181](https://github.com/mavlink/qgroundcontrol/pull/15181) and [ArduPilot#33734](https://github.com/ArduPilot/ardupilot/pull/33734) (32-bit system IDs).

Public safety and interoperability:

- [NENA-STA-024.1.1-2025](https://cdn.ymaws.com/www.nena.org/resource/resmgr/standards/NENA-STA-024.1.1-2025_EIDO_C.pdf) (conveyance of Emergency Incident Data Objects between NG9-1-1 systems, including request and response codes) and the NENA Emergency Incident Data Object (EIDO).
- APCO ANS 1.116.2 (public safety communications common status codes for data exchange).
- OASIS Emergency Data Exchange Language Resource Messaging (EDXL-RM) 1.0.
- Cursor on Target event types and link relations (MITRE CoTtypes.xml, as distributed with TAK) and the CoT event schema ([ATAK-CIV takcot/xsd](https://github.com/TAK-Product-Center/atak-civ/tree/main/takcot/xsd)).
- MISB ST 0601 (UAS Datalink Local Set).
- [UNIVIP](https://univip.org/), draft 0.3.
- Vendor interfaces: [Skydio schedule-now mission API](https://apidocs.skydio.com/reference/missions_post_v0_mission_schedule_now) and [DJI FlightHub event API](https://fh.dji.com/user-manual/en/custom-development/flighthub-sync-release/event-api.html).

Operations, regulation and policy:

- [NIJ/CJTTEC, NCJ 311130](https://cjttec.org/files/696505cbb7939) (Drone as First Responder: Practical Insights into Law Enforcement Implementation, technology brief).
- FAA: [public aircraft and public safety operations COA FAQ](https://www.faa.gov/uas/public_safety_gov/public_safety_toolkit/Public_Aircraft-Public_Safety_Operation_CoW-COA_FAQ.pdf) and [200 ft BVLOS waiver checklist](https://www.faa.gov/uas/public_safety_gov/public_safety_toolkit/PAO-PSO_91_BVLOS_200_foot_Waiver_Checklist.pdf).
- 14 CFR 107.19 (remote pilot in command), 107.29 (operation at night, including anti-collision lighting) and 91.3 (responsibility and authority of the pilot in command).
- [90 FR 38212](https://www.govinfo.gov/content/pkg/FR-2025-08-07/html/2025-14992.htm) (proposed beyond visual line of sight rule) and its [OIRA status](https://www.reginfo.gov/public/do/eoDetails?rrid=1457213).
- JARUS Specific Operations Risk Assessment (SORA).
- FBI CJIS Security Policy v6.1 (controls SC-8 and SC-13, encryption of criminal justice information in transit).
- [WIRED, July 2026](https://www.wired.com/story/sfpd-drone-video-leak-surveillance/) (police drone video feeds exposed through a shared link).
- [Illinois Attorney General guidance on 725 ILCS 167](https://www.illinoisattorneygeneral.gov/Page-Attachments/DroneGuidanceforLEA.pdf) (drone use by law enforcement).
