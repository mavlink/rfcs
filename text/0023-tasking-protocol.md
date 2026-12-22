  * Start date: 2026-12-22
  * State: Draft for discussion
    * Not prototyped, and therefore expected to change.
    * The core can be accepted and prototyped without the optional parts (see What an implementation needs).
  * Contributors: Nuno Marques <n.marques21@hotmail.com>
  * Related RFCs:
    * [RFC 0021](https://github.com/mavlink/rfcs/pull/32), Drone as First Responder (DFR) profile: uses this protocol to send aircraft to emergency calls.
    * [RFC 0022](https://github.com/mavlink/rfcs/pull/33), Dock protocol: a task manager uses it where a vehicle waits in a dock. Neither protocol needs the other.
  * Related issues:
    * Development XML PR: to follow agreement at the MAVLink developer call.
    * Builds on: GCS control handover, `CONTROL_STATUS` and `MAV_CMD_REQUEST_OPERATOR_CONTROL` ([mavlink/mavlink#2158](https://github.com/mavlink/mavlink/pull/2158), [#2313](https://github.com/mavlink/mavlink/pull/2313)).
    * Uses where available: per-command correlation, `command_opaque_id` (open pull request [mavlink/mavlink#2458](https://github.com/mavlink/mavlink/pull/2458)); the design does not depend on it.

# Summary

This RFC proposes a MAVLink protocol for asking an automated unit to do a job, and for following and ending that job. A unit is a vehicle with the place it starts from. A requester (for example a scheduler, an alarm system or dispatch software) sends a task to a task manager. The task says what is needed: "observe this point", "watch this area", "carry out the inspection route you hold as plan 7". The task manager decides how to do it and carries it out.

MAVLink can already send a vehicle a command or a mission. Neither carries a start deadline, and neither waits for the operator's decision. A sender that loses the reply cannot tell whether the vehicle launched for its request.

The vehicle can wait with a crew in the field, on a pad or a runway, at a quay or in a dock. It can also be under way already. The task manager can run on the vehicle, in the crew's ground station, on a site or dock computer, or in a provider's gateway. The protocol is the same in every case, for aircraft, ground vehicles and boats.

The protocol gives the guarantees that a remote launch needs:

- Tasks have a durable identity chosen by the requester, and requests are idempotent: resending one creates no second task.
- The status keeps "accepted" apart from "launched", and the receiver enforces a start deadline.
- A task can be cancelled at any time, and it can wait for the decision of the vehicle's operator.
- After a lost link, the requester can find out what became of its task.
- The manager says whether it could launch now, and if not, why not.

**The core** serves one vehicle and one task at a time. It adds four messages and one command: `TASK_REQUEST`, `TASK_STATUS`, `TASK_MANAGER_INFO`, `TASK_MANAGER_STATUS` and `MAV_CMD_TASK_CANCEL`. It announces changes through the existing events interface. The manager needs UTC time and a store that survives a restart. A unit with an active task adds about 200 bytes per second.

Today's flight stacks need no new function, because the manager uses the vehicle's existing modes and commands.

**Everything else is optional.** The operator can confirm each task (`MAV_CMD_TASK_RESPOND`), and a requester can ask for an estimate first (`TASK_ESTIMATE`). A requester can also correct a task, or replace it with a more urgent one. A manager can hold stored plans. One manager can serve several vehicles, each with a task of its own. Several vehicles can also share one task, with reliefs for continuous coverage. Tasks can form groups, managers can pass tasks to other managers, and a manager can operate docks ([RFC 0022](https://github.com/mavlink/rfcs/pull/33)).

Figure 1 shows the core, and the parts that can wait.

<p align="center">
  <img src="0023-tasking-protocol/core.png" alt="The core is four messages and one command, and every other part can be added when somebody needs it">
</p>

<p align="center"><em>Figure 1. Four messages and one command serve one vehicle and one task at a time, with the vehicle's operator in charge. Each part around them stands on its own and can be added when somebody needs it; a few rules, such as the one on signed messages, bind every manager from the start.</em></p>

**What to read first.** For a first opinion, the Summary, the Motivation and the Overview are enough. Sections 2, 8 and 10 then show how the guarantees hold. The table under What an implementation needs says which sections hold the core and which can wait.

The proposal has no effect on systems that do not implement it. Besides new messages, enums and `MAV_CMD` entries, it changes two existing definitions. `MAV_PROTOCOL_CAPABILITY` gets one new bit. The text of `CONTROL_STATUS`, which is still work in progress, must allow a task manager that is a system of its own (section 1).

# Motivation

## What is missing in MAVLink

The gaps below come from a review of every service in the developer guide and every dialect in mavlink/mavlink. It also covered open pull requests, issues and the forum (see References). Figure 2 shows what the first of these gaps can lead to.

<p align="center">
  <img src="0023-tasking-protocol/today.png" alt="Today, one lost reply can put two vehicles at the same scene">
</p>

<p align="center"><em>Figure 2. MAVLink confirms that a command was accepted, but a sender that loses this reply cannot ask later what became of the command. The control room does not know that the first unit has launched and asks a second one, and both aircraft come to the same rocks.</em></p>

1. **Durable tasks.** The command protocol confirms that a command was accepted. It has no operation identity, and the acknowledgement goes only to the sender. Only one instance of a given long-running command can run, and after a link loss the sender cannot ask what became of its command. A mission has no start deadline, no decision by the operator and no status beyond its own progress.

   For a launch request this is a safety problem. The vehicle can be out for an hour, and the acknowledgement says only that the command arrived. If a request times out, the requester cannot tell whether a vehicle is under way. Sending the same request to another unit can then put two vehicles at the same scene.

   Other interfaces have met this problem. One public drone API takes a key that makes a repeated request harmless ([schedule now](https://apidocs.skydio.com/reference/missions_post_v0_mission_schedule_now)). The caller can also limit how long a request waits for the vehicle, from 60 to 300 seconds. The API does not say whether a request that has timed out can still start later.

2. **Launch readiness.** Arming readiness is reported in two incompatible ways, and [QGroundControl#15353](https://github.com/mavlink/qgroundcontrol/pull/15353) needs code for each. PX4 reports health and arming checks per mode through the events interface, and ArduPilot uses one `SYS_STATUS` pre-arm bit with `STATUSTEXT`. Neither covers what a requester asks before sending a unit. Is an operator available, is the weather within limits, is airspace authorized, and can the vehicle launch from where it is? How long until launch, and how long can the vehicle stay on scene?

3. **Correlation and records.** No field carries an external job reference. `FLIGHT_INFORMATION.flight_uuid` is a local counter, and plan identifiers are generated by the vehicle and change on every edit. No capture or log can be tied to the work order, alarm or incident it served.

## What tasking is for

A vehicle often works for someone who is not where it is: a control room, a schedule, a sensor or a dispatcher. Figure 3 shows typical jobs and who asks for them.

<p align="center">
  <img src="0023-tasking-protocol/uses.png" alt="One tasking protocol serves many kinds of work, requesters and vehicles">
</p>

<p align="center"><em>Figure 3. Whoever asks, whichever vehicle goes and wherever it starts, the messages are the same: requests and cancellations go to the task manager, and the status comes back.</em></p>

| Job | Who asks | Task | Where the vehicle may start |
|---|---|---|---|
| Look at an alarm: a fence, a grid sensor, smoke | The monitoring system | Observe a point | A pad on the site |
| Search for a missing person | The search coordinator | Observe an area | A crew's car |
| Inspect the same substation or track every day or every week | A scheduler | Carry out a stored plan | A dock |
| Survey a field every hour of selected days | A farm or research system | Carry out a stored plan | A dock, a pad or a runway at the field |
| Watch a slope more often as it becomes critical | A warning service | Observe an area, or a stored plan | A dock near the slope |
| Watch a wildfire for as long as it burns | A fire lookout | Observe an area, with continuous coverage | Crews in the field |
| Check a berth or a spill | Port control | Observe a point, by aircraft or by boat | A quay |
| Patrol a site at night | Security software | Carry out a stored plan, by aircraft or by ground vehicle | A garage |
| Send an aircraft to an emergency call | Dispatch | Observe a point ([RFC 0021](https://github.com/mavlink/rfcs/pull/32)) | A dock on a roof, a patrol car, or already in the air on another call |

Operations of this kind run today or are planned. US wildfire agencies send drone crews out on a resource order. The crew contacts the unit that ordered it, and determines what data the incident needs ([standard](https://www.nwcg.gov/publications/pms515), page 5). A university's drone flies over a field every hour on selected days ([field station](https://cals.ncsu.edu/news/precision-on-autopilot-autonomous-drone-accelerates-research-for-drought-tolerant-soybeans/)).

A geohazard study flew hourly, daily and weekly missions, and expects several flights a day when a slope becomes critical ([study](https://nhess.copernicus.org/articles/26/3107/2026/)). A utility wants the coordinates of its grid alerts fed into its drone system ([report](https://www.pge.com/assets/pge/docs/about/corporate-responsibility-and-sustainability/pge-epic-project-3.41.pdf), page 3). Drones at substations could fly every day, every week or on demand ([EPRI](https://distribution.epri.com/wildfire/public/innovation/drone/)).

## What only the receiver can guarantee

Most of the coordination around a job belongs above MAVLink, in the systems that plan the work. Two properties can only be guaranteed at the point where a request turns into a launch, which is the MAVLink side (Figure 4):

- **One commitment per vehicle.** Several requesters can reach the same unit. Examples are a schedule and an alarm system; an operations center and the operator's own station; and a retry after a restart. Bookkeeping in any one requester cannot stop a second requester from launching the same vehicle. Nor can it stop the same requester from launching twice after losing a reply. The task manager can prevent both, because it sees every request for its vehicles.
- **A start deadline.** A request can be delayed in a queue, a broker or a gateway. It must not launch hours later for an alarm that has since been cleared. Only the receiver knows when it is about to launch.

<p align="center">
  <img src="0023-tasking-protocol/guarantees.png" alt="Only the receiver of a request can guarantee one commitment per vehicle and a start deadline">
</p>

<p align="center"><em>Figure 4. The task manager sees every request for its vehicles, and only it knows when it is about to launch.</em></p>

Readiness and task status are also the same in every industry that sends vehicles on request. A MAVLink definition therefore lets ground software, planning software and gateways integrate open systems once.

## User stories

1. A search coordinator sends a task to a crew that has a drone in its car. The operator accepts it, and the crew launches from its own station, without the manager. The coordinator sees the drone under way and on scene, like any other unit.
2. A utility's scheduler sends the same inspection route every Monday at 06:00, as a stored plan with a start deadline of 07:00. When the wind is too high, the manager declines it at once with that reason. The scheduler watches the unit's readiness and sends a new task when the wind drops, or books the next slot.
3. The operator declines a request because of weather. The requester sees the decline and the reason within seconds and asks another unit.
4. The link between the operations center and a site drops right after a request is sent. When it returns, the software asks the manager about that request. It learns that the vehicle did launch, and does not send a second unit.
5. A fire lookout needs two views of a wildfire for as long as it burns. The software asks one fleet manager for two aircraft with continuous coverage. The manager launches them from its closest sites and sends a relief before each one must recharge.
6. A regional center sends a task to a coordinating manager, which passes it to the site that can serve it. The center sees one task with one status.
7. After the work, the records system lists every launch with its work order and its times, from the manager's task records and the vehicle's logs.

## Non-goals

- Tasks do not control the vehicle. A task states intent, and the task manager carries it out with the vehicle's own modes and commands.
- The protocol defines no coordination between vehicles: a task manager coordinates the vehicles it serves through their normal modes and commands.
- The protocol does not schedule work, store plans or keep calendars. It carries the request, the commitment and the status.
- It does not replace the mission protocol. A manager can use missions to carry out a task, and a stored plan can be one. The task commands are not mission items: a mission runs on the vehicle, and a task belongs to its manager.
- Airspace authorization, crew qualification, detect and avoid, privacy policy and legal purpose stay with the operating organization and the systems around MAVLink. How a ground vehicle or a boat avoids obstacles and other traffic stays with the vehicle and its operator. The protocol defines nothing for it.
- The protocol is not a way around a vendor's control of its own vehicles. A closed system takes part only if its vendor chooses to implement a role, for example in its cloud gateway.

# Detailed Design

A number in parentheses is a section of this RFC: (10) means section 10.

## Overview

Figure 5 follows an alarm that a drone on a landing pad answers, with the operator's confirmation. Section 16 has the same task with the main fields of each message, and more examples.

<p align="center">
  <img src="0023-tasking-protocol/sequence.png" alt="A drone on a landing pad answers an alarm in ten steps, from the request to the landing">
</p>

<p align="center"><em>Figure 5. The drone launches before the latest start that the request allows, and the manager broadcasts each TASK_STATUS, so the operator follows the task as well; acknowledgements are left out.</em></p>

### Roles

One system or component can hold more than one role.

| Role | What it does | Typical host | MAVLink identity |
|---|---|---|---|
| Requester | Asks for tasks, follows their status, cancels them | A scheduler, an alarm system, operations or dispatch software, or a ground station | Any system the task manager authorizes |
| Task manager | Accepts tasks, decides how to carry them out within its limits, drives the vehicle, reports task status and readiness | Companion computer, flight controller, ground station, site computer, dock computer, or a provider's gateway | Any component that sets `MAV_PROTOCOL_CAPABILITY_TASK_MANAGER` |
| Vehicle | Moves and works; reports telemetry, health and camera | Flight controller | Its own system, `MAV_COMP_ID_AUTOPILOT1`, vehicle `MAV_TYPE` |
| Operator station | The ground station of the vehicle's operator; holds control of the vehicle; confirms or declines tasks; can take direct control at any time | Ground station | `MAV_TYPE_GCS`, `CONTROL_STATUS.gcs_main` |
| Observer | Displays or records status without changing anything | A map, a status board, a records system | Read only |
| Dock (optional) | Stores, charges, launches and recovers vehicles | Dock computer | `MAV_TYPE_CHARGING_STATION` ([RFC 0022](https://github.com/mavlink/rfcs/pull/33)) |

The **operator** is the person in charge of a vehicle, for an aircraft its remote pilot in command.

```mermaid
flowchart TB
  REQ["Requester<br/>scheduler, alarm system, dispatch software or ground station"]
  TM["Task manager<br/>on the vehicle, in a ground station, site computer, dock or gateway"]
  OPS["Operator station<br/>CONTROL_STATUS gcs_main"]
  subgraph unit["Unit"]
    VH["Vehicle"]
    DK["Dock, if there is one<br/>RFC 0022"]
  end
  OBS["Observers<br/>map, status board, records"]
  REQ -- "TASK_REQUEST, MAV_CMD_TASK_CANCEL" --> TM
  TM -- "TASK_STATUS, TASK_MANAGER_STATUS, TASK_ESTIMATE" --> REQ
  TM -- "TASK_STATUS (pending confirmation)" --> OPS
  OPS -- "MAV_CMD_TASK_RESPOND" --> TM
  OPS -- "direct control at any time" --> VH
  TM -- "modes and commands" --> VH
  TM -- "MAV_CMD_DO_DOCK" --> DK
  DK -- "DOCK_STATUS, GROUND_WEATHER" --> TM
  TM -. "broadcast status" .-> OBS
```

The task manager can run in several places, and the protocol is the same in each:

- **On the vehicle side** (flight controller or companion computer): the manager carries out the task with local modes and commands.
- **In a crew's ground station**: a crew's station can host the manager, as a component of its own beside the operator's (1).
- **On the dock computer**: the manager drives the dock directly and commands the vehicle over the local link.
- **In a site computer or a provider's gateway**: one service accepts tasks for many vehicles, at one site or across an area (13.2).

Placement decides which links a task depends on. With the manager on the vehicle, in the crew's station or at the dock, acceptance, the deadline check and the recovery are local. The requester then needs only occasional contact. Deployments that expect poor or intermittent links should place it there. With the manager in a gateway or cloud service, the backhaul sits between it and the vehicle (10).

Figure 6 shows the roles and the places where a task manager can run.

<p align="center">
  <img src="0023-tasking-protocol/roles.png" alt="The task manager can run in four places, and its place decides which link a task depends on">
</p>

<p align="center"><em>Figure 6. With the task manager on the vehicle, in a crew's station or in a dock, the start deadline and the recovery still work when the dashed link drops. With it in a gateway, only the vehicle's own failsafes remain. Wherever it runs, the manager starts no vehicle while it does not hear the operator station (11). Logos name example implementations.</em></p>

A manager with a system ID of its own must be one that the vehicle is configured to accept (1). Where a flight controller stands between the manager and its requester, it must pass on signed messages, and messages that it does not know. ArduPilot does so from 4.7 with a port option (bit 3 of `MAVx_OPTIONS`). PX4 does so on its main branch, and not in release 1.18 (December 2026, [PX4-Autopilot#28891](https://github.com/PX4/PX4-Autopilot/pull/28891)). Section 19 says what a dock adds.

### What an implementation needs

The core is one manager, one vehicle and one task at a time. The other parts are optional, and each has a section of its own. The manager announces them, and declines a request that needs a part it does not have (5, step 2).

| Part | Sections | Announced by |
|---|---|---|
| **Core:** request a task, follow it, cancel it, settle a lost reply, read readiness | 1 to 5, 7, 8, 10 to 12, 14, 15, 17 | `MAV_PROTOCOL_CAPABILITY_TASK_MANAGER` and the task types in `capabilities` |
| **Always:** the limits that come before a request, replanning, two managers at one vehicle, signed messages, unknown values | 13 (Limits come first, Replanning), 18.2 (Conflicts), 20.2, 21.2 | Nothing: these rules bind every manager |
| Optional fields of a request: altitude, standoff, time on scene, docks, required capabilities | 3 | Their `TASK_FEATURE_FLAGS` bits in `supported_features` |
| Stored plans | 3 | `TASK_MANAGER_CAP_FLAGS_STORED_PLAN` |
| Confirmation by the operator | 6 | `TASK_MANAGER_CAP_FLAGS_CONFIRMATION` |
| Updates and preemption | 9 | `TASK_MANAGER_CAP_FLAGS_UPDATES`, `TASK_MANAGER_CAP_FLAGS_PREEMPT` |
| Estimates | 13.1 | `TASK_MANAGER_CAP_FLAGS_ESTIMATES` |
| Several vehicles at one manager, each with its own task | 13.2, 13.6 | `TASK_MANAGER_CAP_FLAGS_FLEET` |
| Several vehicles for one task, continuous coverage, groups | 13.3 to 13.6 | `TASK_FEATURE_FLAGS_VEHICLE_COUNT`, `TASK_FEATURE_FLAGS_CONTINUOUS`, `TASK_FEATURE_FLAGS_GROUP` in `supported_features` |
| Managers that pass tasks to other managers | 18 | Nothing: toward its requesters it is one manager |
| Docks | 19 | The dock itself ([RFC 0022](https://github.com/mavlink/rfcs/pull/33)) |

A requester needs less than a manager: sections 1 to 4, 7, 8, 10, 12 and 15. Section 15 is for requesters only. The rules for receivers in 20.2 and 21.2 bind it too.

### Design principles

1. **Tasks state intent.** A task says what is needed ("observe this location, from at least 50 m away, until released"). The task manager plans it and carries it out with the vehicle's own modes, commands, geofence and failsafes. It never disables a safety function of the flight stack (the vehicle's autopilot software).

   The operator keeps final authority (6) and can take direct control at any time. The manager then stops steering and reports it (11).
2. **Decisions and observations are kept apart.** Separate fields hold a task's state (accepted, active), its vehicle's phase (en route, on scene) and single facts (armed, target in view). A landing does not prove that the vehicle is disarmed or secured.
3. **Requests are idempotent.** The requester chooses the task ID. So a requester can resend a request until it receives an answer, without creating a second task.
4. **The receiver enforces the deadline.** Every request carries a start deadline, the latest time at which the manager may start its vehicle (1). The only later start is that of a relief that keeps the continuous coverage of a task that is already active (13.4).
5. **Uncertainty is never resolved by launching another vehicle.** A requester that does not know what became of a request asks the manager about it (10).
6. **A task can be ended at any time.** Each task can be cancelled before and after launch. Cancellation is accepted even when the unit is not ready or the manager would refuse a new task.
7. **Unknown values are explicit.** Every number that can be unknown has an `invalid` value, and every state an unknown one. Receivers do not read an unknown value as zero, as current or as ready. A value too large for its field is sent as the largest valid one.
8. **No effect on others.** Nothing changes for systems that do not implement these messages.

## 1. Concepts

Sections 1 to 8 describe one manager with one vehicle and one task. Figure 7 shows most of the words that this section defines.

<p align="center">
  <img src="0023-tasking-protocol/words.png" alt="Somebody asks, a task manager decides and steers, and a unit is one vehicle with the place it starts from">
</p>

<p align="center"><em>Figure 7. The requester does not command the vehicle: it asks the task manager, which decides and steers, while the operator station can take over at any time. The key of the task joins the requester's system ID, its component ID and the task ID; the airplane is under way from its launch until it is at rest again.</em></p>

- A **task** is one request for one outcome, for example "go to this location and observe it". It does not depend on the kind of vehicle: the manager carries it out with the behavior its vehicle supports.
- The **target** is the place to observe. The **scene** is the place where the task is carried out: the target and its surroundings, or where a stored plan leads.
- A **task manager** accepts tasks, decides how to carry them out within its limits, and drives the vehicle. Each vehicle is tasked by exactly one manager at a time, and holds at most one accepted or active task. Any other manager that can reach the vehicle is a requester (18.2).
- A **unit** is one vehicle with its launch site. A **launch site** is where a vehicle starts from: a pad, a runway, a quay, the place where its crew is, or a dock.
- A vehicle **launches** when it leaves its launch site; for an aircraft, this is its takeoff. It is **under way** from its launch until it is at rest. It is **at rest** when it is disarmed and, for an aircraft, on the ground. Armed and disarmed are MAVLink's words for motors that are enabled or not.
- The manager **starts** the vehicle on a task when it commands the vehicle's arming or launch for the task. A vehicle that is already under way is started when the manager begins to steer it for the task. The task has then **started**. A vehicle that a person launches or steers without the manager is started when the task is accepted (4). At a stop that is part of the work (3), the vehicle stays under way: arming it again is neither a launch nor a start.
- The **requester** is the system that sent the task. It must be in the manager's configured list of requesters. That list gives it no direct command of a vehicle. The requester and the operator can end the task.
- The **operator station** is the one in the vehicle's `CONTROL_STATUS.gcs_main`. Where control status is not implemented, or the vehicle is switched off, it is one that the manager is configured with. While `gcs_main` is 0, no station is in control, and the unit has no operator (`TASK_READINESS_FLAGS_OPERATOR`).
- The **task key** is the requester's system ID, the requester's component ID and the task ID. A manager identifies a task only by its key. Its ID fields are 8-bit, so every system of this protocol has an ID up to 255. For a wider one, a manager reports 0, never the low byte, which can be another system's ID. It ignores requests from such a system, because no status could name their tasks.
- A **revision** is one version of a task's content. The first request is revision 1. An update is a higher revision under the same key (9).

A manager appears on the network as follows:

- It advertises the role with `MAV_PROTOCOL_CAPABILITY_TASK_MANAGER` in `COMPONENT_INFORMATION_BASIC.capabilities` (`AUTOPILOT_VERSION.capabilities` when it runs in the flight controller). It can also be found by broadcasting `MAV_CMD_REQUEST_MESSAGE` for `TASK_MANAGER_INFO`.
- It never identifies as a ground station. Inside the flight controller or the dock's own component, it is part of that component's `HEARTBEAT`. Everywhere else, also as a component of its own on a dock computer, it uses `MAV_TYPE_ONBOARD_CONTROLLER`, the closest existing type. There, it has `MAV_AUTOPILOT_INVALID` and a component ID other than `MAV_COMP_ID_AUTOPILOT1`.
- **Authority over the vehicle.** The vehicle must accept the manager's commands. A manager that is a component of the vehicle's own system has that authority. A manager with its own system ID does not: a vehicle with control status answers `MAV_RESULT_NOT_IN_CONTROL` to any system outside `CONTROL_STATUS.gcs_main` and `gcs_secondary`. Such a flight stack must list the manager in `gcs_secondary`.
- **Control status today (December 2026).** No release of PX4 or ArduPilot has it, and both accept the commands of such a manager by default. ArduPilot's draft ([ArduPilot#33332](https://github.com/ArduPilot/ardupilot/pull/33332)) lists only stations that send a `HEARTBEAT`, and can drop the commands of others without an answer. A flight stack that lists a manager therefore does so from its own configuration.
- Upstream, the systems in `gcs_secondary` are ground stations, and the vehicle takes its lost-link action only when all stations in control are gone. A task manager in that list must not count as one: the loss of the operator's link alone must start the action. This use therefore needs a change of the text of `CONTROL_STATUS` (see Unresolved Questions). A manager whose commands the vehicle would reject or ignore reports `TASK_READINESS_FLAGS_CONFIGURATION`.
- In a ground station, the manager has a component ID of its own under the station's system ID. The vehicle accepts its commands for as long as that station is in control.
- **The operator's link.** A manager must never hide the loss of the operator's link, because the vehicle's lost-link action would not start. ArduPilot takes every heartbeat from a system ID that it accepts as a ground station for that link. A manager with such an ID therefore sends the vehicle no `HEARTBEAT`, and no `MANUAL_CONTROL` or `RC_CHANNELS_OVERRIDE`, which ArduPilot also counts. One in a ground station sends the vehicle nothing once the operator's component stops. Signing keeps no stranger's heartbeat out: PX4 accepts unsigned ones on every link ([documentation](https://docs.px4.io/main/en/mavlink/message_signing)).

```xml
<entry value="4194304" name="MAV_PROTOCOL_CAPABILITY_TASK_MANAGER">
  <wip since="2026-12"/>
  <!-- This entry is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Component is a task manager of the tasking protocol: it accepts TASK_REQUEST, publishes TASK_STATUS and TASK_MANAGER_STATUS, and sends TASK_MANAGER_INFO on request.</description>
</entry>
```

## 2. Task identity and idempotency

The requester chooses the task ID, so that it knows the key before the manager answers.

- Task IDs are 1 to 16,777,215 (24 bits), so that commands can carry them exactly in float parameters. A requester must not reuse a task ID with the same manager within `TASK_MANAGER_INFO.record_retention` after the task ended. A persistent counter meets this requirement.
- The key does not need to be globally unique. Within a MAVLink network the requester's system and component IDs scope it. Records that leave the network add the manager's identity and the request time. The same task ID sent to two managers names two tasks.
- A bridge that relays requests from several sources gives each its own component ID, or takes their task IDs from one shared counter. With a shared component ID, it checks which source may cancel a task, because the manager cannot tell them apart. It never passes on task ID 0 (7), which would end the tasks of all of them.
- `TASK_REQUEST.fingerprint` identifies the content of a revision. The requester derives the value from the content, so that different content gives a different value. An example is a CRC-32 of the payload, computed with `fingerprint` set to 0. The manager does not interpret it. It stores the value with the task and echoes it in `TASK_STATUS`.
- A manager keeps each task record until three things are true, also across a restart. The task has ended, its vehicle is at rest, and its `latest_start_usec` has passed (plus its clock uncertainty). It also keeps the record for `record_retention` after the task ended. So a late copy of a request always finds its record or its deadline already passed. `record_retention` should be at least 24 hours. A requester can then reconcile within a working shift and set deadlines up to a day ahead (8).
- The manager logs each task's key, reference, revisions and state changes with UTC times. It also logs the vehicle, its launch site or dock and its recovery site.
- The protocol does not carry results. A picture belongs to the task that its vehicle was carrying out when it was taken. `CAMERA_IMAGE_CAPTURED` gives its UTC time, its position and the address of its file.

A manager handles each `TASK_REQUEST` by its key and revision:

| Received | Manager action | Reply |
|---|---|---|
| New key | Validate and process (5) | `TASK_STATUS` for the new task |
| Same key, same revision, same fingerprint | Nothing (it is a resend) | Current `TASK_STATUS` |
| Same key, same revision, different fingerprint | Nothing: conflicting content never changes a task. Send a "task request conflict" event | Current `TASK_STATUS`, whose fingerprint shows the conflict to the requester |
| Same key, higher revision | Apply the update if the task is updatable (9) | `TASK_STATUS` with the revision now in force |
| Same key, lower revision | Nothing | Current `TASK_STATUS` |
| Key of a terminal task | Nothing: a task never restarts | The terminal `TASK_STATUS` |

The last row takes precedence: a request for a terminal task changes nothing, whatever its revision. Such a request with the same revision and a different fingerprint still sends the conflict event.

Figure 8 shows how a manager tells a new request from one it already has.

<p align="center">
  <img src="0023-tasking-protocol/identity.png" alt="Three marks on a request tell the manager whether it is new, a repeat, an update or a conflict">
</p>

<p align="center"><em>Figure 8. A task is identified only by its key: the requester's system and component IDs and the task ID it chose. The revision and the fingerprint tell the manager which content a request carries.</em></p>

## 3. Requesting a task

```xml
<message id="525" name="TASK_REQUEST">
  <wip since="2026-12"/>
  <!-- This message is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Request a task from a task manager, or update one. The manager answers with TASK_STATUS. A repeat with the same task key (sender system ID, sender component ID, task_id), revision and fingerprint changes nothing, so a requester can resend until it gets an answer.</description>
  <field type="uint64_t" name="latest_start_usec" units="us">Start deadline (UNIX Epoch time): the manager does not start the task after it. Must be set. An update cannot change it.</field>
  <field type="uint32_t" name="task_id" minValue="1" maxValue="16777215">Task ID, chosen by the requester (24 bits, so that commands can carry it exactly).</field>
  <field type="uint32_t" name="fingerprint">A value derived from the content of the request, so that different content gives a different value, for example a CRC-32 of the payload. Echoed in TASK_STATUS.</field>
  <field type="uint32_t" name="required_features" enum="TASK_FEATURE_FLAGS">Optional fields and flags that the manager must apply, or else decline the request.</field>
  <field type="uint32_t" name="preempt_task_id" invalid="0" maxValue="16777215">With TASK_REQUEST_FLAGS_PREEMPT: ID of the requester's accepted or active task to replace. 0: its latest such task at this manager, or no preemption.</field>
  <field type="uint32_t" name="group_id" invalid="0" maxValue="16777215">Group of tasks that belong together, chosen by the requester. 0: none.</field>
  <field type="uint32_t" name="stored_plan_id" invalid="0" maxValue="16777215">TASK_TYPE_STORED_PLAN: number that the plan has at this manager. 0: none.</field>
  <field type="int32_t" name="latitude" units="degE7" invalid="INT32_MAX">Latitude of the target (WGS84). INT32_MAX: no target.</field>
  <field type="int32_t" name="longitude" units="degE7" invalid="INT32_MAX">Longitude of the target (WGS84). INT32_MAX: no target.</field>
  <field type="float" name="altitude" units="m" invalid="NaN">Altitude of the target in altitude_frame. NaN: unknown (target at ground level).</field>
  <field type="float" name="target_radius" units="m" invalid="NaN">TASK_TYPE_OBSERVE_POINT: uncertainty of the target's position (95% radius). TASK_TYPE_OBSERVE_AREA: radius of the area. NaN: unknown.</field>
  <field type="float" name="observation_altitude" units="m" invalid="NaN">For aircraft: altitude on scene, above the ground level at the target. NaN or 0: manager default.</field>
  <field type="float" name="standoff_distance" units="m" invalid="NaN">Minimum horizontal distance from the target (for an area, its center) while on scene. 0: no minimum. NaN: manager default.</field>
  <field type="uint16_t" name="on_scene_duration" units="s" invalid="0">Time on scene after which the task ends, counted from the first arrival. 0: no limit.</field>
  <field type="uint16_t" name="revision" minValue="1">Revision of the request: 1 for the first, higher for each update.</field>
  <field type="uint16_t" name="flags" enum="TASK_REQUEST_FLAGS">Request options.</field>
  <field type="uint16_t" name="required_vehicle_caps" enum="TASK_VEHICLE_CAP_FLAGS">Capabilities that every vehicle of the task must have. 0: no requirement.</field>
  <field type="uint8_t" name="target_system">System ID of the task manager. Must not be 0.</field>
  <field type="uint8_t" name="target_component">Component ID of the task manager. Must not be 0.</field>
  <field type="uint8_t" name="task_type" enum="TASK_TYPE">Task type.</field>
  <field type="uint8_t" name="priority" invalid="0">Priority: 1 is the highest. 0: not stated.</field>
  <field type="uint8_t" name="origin" enum="TASK_ORIGIN">Who originated the request, for records.</field>
  <field type="uint8_t" name="altitude_frame" enum="MAV_FRAME">Frame of altitude: MAV_FRAME_GLOBAL (above mean sea level) or MAV_FRAME_GLOBAL_TERRAIN_ALT (above terrain).</field>
  <field type="uint8_t" name="recovery_system_id" invalid="0">System ID of the dock to recover to. 0: the manager chooses a dock with a free bay, or the unit's normal recovery site.</field>
  <field type="uint8_t" name="vehicle_min">Fewest vehicles that the task needs at the same time. 0 or 1: one vehicle.</field>
  <field type="uint8_t" name="vehicle_max">Most vehicles that the manager may use at the same time. 0: as many as vehicle_min.</field>
  <field type="uint8_t[4]" name="launch_system_ids" invalid="[0]">System IDs of the docks that the vehicles may launch from, in no order; unused entries 0. All 0: any launch site.</field>
  <field type="uint8_t" name="group_size" invalid="0">Number of tasks in the group, the same in each of them. 0: not grouped.</field>
  <field type="char[32]" name="reference">External reference, for example a work order or an incident number. No personal data. Terminated by NULL if the length is less than 32 human-readable chars and WITHOUT null termination (NULL) byte if the length is exactly 32 chars - applications have to provide 32+1 bytes storage if the reference is stored as string. Encoded as 7-bit ASCII.</field>
</message>
```

A request names one of three task types. Figure 9 draws them.

<p align="center">
  <img src="0023-tasking-protocol/types.png" alt="A point and an area are given by a place and a radius, a stored plan only by its number">
</p>

<p align="center"><em>Figure 9. A request gives a place, an area or the number of a plan that the manager holds; each field is drawn where it applies.</em></p>

| | `TASK_TYPE_OBSERVE_POINT` | `TASK_TYPE_OBSERVE_AREA` | `TASK_TYPE_STORED_PLAN` |
|---|---|---|---|
| Goal | Keep the camera on a point | Search or observe an area with the manager's own pattern | Carry out a plan that the manager holds |
| Where | `latitude` and `longitude`, with the uncertainty in `target_radius` | The same fields as the center, with the radius of the area in `target_radius` | The plan says it: `stored_plan_id` |
| On scene from | Arrival within the manager's arrival radius of the target | Arrival at the area, or at a standoff outside it | The start of the plan |
| Ends normally | When released, or after `on_scene_duration` | The same | At the end of the plan (`TASK_REASON_DONE`), or as the others |

Field notes:

- **Deadline.** `latest_start_usec` is required (8).

- **Target.** The place to observe, given as a point in WGS84. For `TASK_TYPE_OBSERVE_POINT`, `target_radius` is the uncertainty of that point as a 95 % radius. A reported location is often an estimate: the zone of an alarm sensor, a phone location, a geocoded address or a map click. It must not be treated as a precise destination. For `TASK_TYPE_OBSERVE_AREA`, `target_radius` is the radius of the area. The altitude is usually unknown (ground level); when known it is above mean sea level or above terrain, as `altitude_frame` states.

- **Stored plan.** `stored_plan_id` names a plan by the number it has at this manager. Examples are an inspection route, a survey of a field and a security patrol of a site. The plan can be a mission in the mission protocol's format or in the manager's own format. How plans reach the manager and get their numbers is outside this protocol (see Unresolved Questions).

  The plan sets where the vehicle goes and what it does there, within the manager's limits (13). It starts at its first point after the launch and ends at its last point before the return.

  A plan can contain stops, at which the vehicle lands or halts and later goes on. Examples are loading, taking a sample or changing its battery. Only such a stop is part of the work. The plan says when it ends. The manager lets no vehicle at rest leave it earlier, also after a cancellation.

  The task carries out the plan as the manager held it when the request arrived. So the operator confirms the version that will be carried out.

  If the vehicle must return before the end of the plan, the task ends as `MAV_TASK_STATE_FAILED` with the reason, for example `TASK_REASON_ENERGY`. Only `TASK_REASON_DONE` means that the plan was carried out to its end. A new task carries out an interrupted plan from its start (see Unresolved Questions). Work that takes several trips is therefore several plans, or one plan with stops.

  The target, altitude and standoff fields are not used, because the plan sets them. A request that requires one of them with a stored plan is therefore declined with `TASK_REASON_INVALID` (5).

- **Observation altitude.** For aircraft. `observation_altitude` is above ground level, the reference that aviation limits use. The manager keeps it within its own limits (for example the ceiling of its operating authorization) and lowers it if needed. The exception is a request that lists `TASK_FEATURE_FLAGS_OBSERVATION_ALTITUDE` in `required_features`. The altitude is then binding, and a manager that cannot fly it declines the request (`TASK_REASON_AIRSPACE`). A request cannot raise a limit.

  A binding altitude is a height above the ground level at the target. It is held as one altitude over the whole scene, rather than above the terrain under the aircraft. It keeps aircraft of different managers apart over one scene (13.6).

- **Standoff.** `standoff_distance` lets a requester keep the vehicle away from a scene (for example to avoid disturbing it or to stay out of a hazard). For an area, the distance is from its center. A standoff is a minimum. A fixed-wing aircraft orbits at a radius that it can hold in the wind. That radius is no smaller than its minimum turn radius at its highest ground speed on the orbit.

- **Duration.** `on_scene_duration` ends the task after a time on scene, counted from the vehicle's arrival. The field holds about 18 hours. For longer work, the requester sends 0 and releases the vehicle. Without it, the task lasts until its work is done (a stored plan), or until the requester or the operator ends it. It also ends when the vehicle must return to keep its energy reserve.

- **Docks.** `recovery_system_id` names the dock to return to. It may differ from the dock the vehicle left, for example with docks at both ends of a route, or a closer dock. A unit without a dock recovers where it normally does. That is the vehicle's home position, a rally point, a mission landing pattern or the place where its crew is. `launch_system_ids` lists up to four docks that the vehicle may launch from. All 0 means any launch site.

- **Required capabilities.** `required_vehicle_caps` lists capabilities that the vehicle must have:
  - `TASK_VEHICLE_CAP_FLAGS_HOLD_POSITION` (it can hold its position, for a steady close view);
  - `TASK_VEHICLE_CAP_FLAGS_THERMAL` (thermal imaging);
  - `TASK_VEHICLE_CAP_FLAGS_SPOTLIGHT` (a searchlight it can switch with the illuminator protocol).

  The requester states what the task needs, never a type of vehicle. `TASK_MANAGER_INFO.vehicle_caps` tells a requester beforehand which capabilities a manager offers (12).

- **Reference.** `reference` links the task to an outside record, for example a work order or an incident number. It is opaque to the manager, recorded in its logs, echoed in every `TASK_STATUS`, and free of personal data (20.2).

- **Priority and origin** are recorded, and the status shows the priority. They grant no authority. A manager may use priority to order pending tasks. `origin` lets records tell a launch that a person asked for from one that a rule or a schedule triggered.

- **Required features.** An optional field that the manager ignores could change what the vehicle does (a standoff ignored means the aircraft overflies the scene). `required_features` lists the optional fields and flags that the requester relies on. A manager that does not apply one of them declines the request with `TASK_REASON_UNSUPPORTED`.

  A request that names a launch dock lists `TASK_FEATURE_FLAGS_LAUNCH_SYSTEMS`, and one that sets `required_vehicle_caps` lists `TASK_FEATURE_FLAGS_VEHICLE_CAPS`.

The remaining fields serve optional parts, and are 0 without them: `preempt_task_id` (9), `vehicle_min` and `vehicle_max` (13.3), `group_id` and `group_size` (13.5).

```xml
<enum name="TASK_TYPE">
  <wip since="2026-12"/>
  <!-- This enum is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Kind of task requested with TASK_REQUEST. Fields that a type does not use are sent at their invalid value, or 0 for a field without one.</description>
  <entry value="0" name="TASK_TYPE_UNKNOWN">
    <description>Not set. Not a valid request.</description>
  </entry>
  <entry value="1" name="TASK_TYPE_OBSERVE_POINT">
    <description>Go to the target and keep the primary camera on it until the task ends, then return. The vehicle holds its position or orbits, as it can.</description>
  </entry>
  <entry value="2" name="TASK_TYPE_OBSERVE_AREA">
    <description>Go to the area around the target (TASK_REQUEST.target_radius) and search or observe it with the manager's own pattern until the task ends, then return.</description>
  </entry>
  <entry value="3" name="TASK_TYPE_STORED_PLAN">
    <description>Carry out a plan that the manager holds (TASK_REQUEST.stored_plan_id) from its start to its end, then return, for example an inspection route, a survey of a field or a security patrol of a site. The plan sets the places and the altitudes.</description>
  </entry>
</enum>
<enum name="TASK_REQUEST_FLAGS" bitmask="true">
  <wip since="2026-12"/>
  <!-- This enum is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Options of a TASK_REQUEST. A manager declines a request with one of these options that it does not support (TASK_REASON_UNSUPPORTED).</description>
  <entry value="1" name="TASK_REQUEST_FLAGS_REQUIRE_CONFIRMATION">
    <description>The operator must accept the task, even if the manager is configured to accept tasks on its own.</description>
  </entry>
  <entry value="2" name="TASK_REQUEST_FLAGS_PREEMPT">
    <description>Take over the vehicle of another accepted or active task of this requester (TASK_REQUEST.preempt_task_id). That task ends when this one becomes active.</description>
  </entry>
  <entry value="4" name="TASK_REQUEST_FLAGS_CONTINUOUS">
    <description>Keep the scene in view without a gap: relieve each vehicle before it must leave. Needs on_scene_duration. Not for TASK_TYPE_STORED_PLAN.</description>
  </entry>
  <entry value="8" name="TASK_REQUEST_FLAGS_ALL_OR_NONE">
    <description>Accept every task of the group (TASK_REQUEST.group_id) or none. Set in every task of the group.</description>
  </entry>
</enum>
<enum name="TASK_FEATURE_FLAGS" bitmask="true">
  <wip since="2026-12"/>
  <!-- This enum is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Optional fields and flags of TASK_REQUEST. A manager lists those it applies (TASK_MANAGER_INFO.supported_features). A requester lists those it relies on (TASK_REQUEST.required_features), and a manager that does not apply one of them declines the request.</description>
  <entry value="1" name="TASK_FEATURE_FLAGS_STANDOFF_DISTANCE">
    <description>Applies TASK_REQUEST.standoff_distance.</description>
  </entry>
  <entry value="2" name="TASK_FEATURE_FLAGS_OBSERVATION_ALTITUDE">
    <description>Applies TASK_REQUEST.observation_altitude. When required, the altitude is binding.</description>
  </entry>
  <entry value="4" name="TASK_FEATURE_FLAGS_ON_SCENE_DURATION">
    <description>Applies TASK_REQUEST.on_scene_duration.</description>
  </entry>
  <entry value="8" name="TASK_FEATURE_FLAGS_RECOVERY_SYSTEM">
    <description>Applies TASK_REQUEST.recovery_system_id.</description>
  </entry>
  <entry value="16" name="TASK_FEATURE_FLAGS_VEHICLE_COUNT">
    <description>Applies TASK_REQUEST.vehicle_min and vehicle_max.</description>
  </entry>
  <entry value="32" name="TASK_FEATURE_FLAGS_LAUNCH_SYSTEMS">
    <description>Applies TASK_REQUEST.launch_system_ids.</description>
  </entry>
  <entry value="64" name="TASK_FEATURE_FLAGS_CONTINUOUS">
    <description>Applies TASK_REQUEST_FLAGS_CONTINUOUS.</description>
  </entry>
  <entry value="128" name="TASK_FEATURE_FLAGS_GROUP">
    <description>Applies TASK_REQUEST.group_id, group_size and TASK_REQUEST_FLAGS_ALL_OR_NONE.</description>
  </entry>
  <entry value="256" name="TASK_FEATURE_FLAGS_VEHICLE_CAPS">
    <description>Applies TASK_REQUEST.required_vehicle_caps.</description>
  </entry>
</enum>
<enum name="TASK_VEHICLE_CAP_FLAGS" bitmask="true">
  <wip since="2026-12"/>
  <!-- This enum is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Capabilities that a task can require of its vehicle (TASK_REQUEST.required_vehicle_caps).</description>
  <entry value="1" name="TASK_VEHICLE_CAP_FLAGS_HOLD_POSITION">
    <description>Can hold its position for the task's time on scene, for a steady close view (for example a multirotor, a VTOL aircraft that can hover that long, or a ground vehicle).</description>
  </entry>
  <entry value="2" name="TASK_VEHICLE_CAP_FLAGS_THERMAL">
    <description>Has a thermal imaging camera.</description>
  </entry>
  <entry value="4" name="TASK_VEHICLE_CAP_FLAGS_SPOTLIGHT">
    <description>Has a searchlight that it can switch (illuminator protocol).</description>
  </entry>
</enum>
<enum name="TASK_ORIGIN">
  <wip since="2026-12"/>
  <!-- This enum is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Who originated a task request, for records (TASK_REQUEST.origin). It grants no authority.</description>
  <entry value="0" name="TASK_ORIGIN_UNKNOWN">
    <description>Not stated.</description>
  </entry>
  <entry value="1" name="TASK_ORIGIN_DISPATCHER">
    <description>A dispatcher.</description>
  </entry>
  <entry value="2" name="TASK_ORIGIN_FIELD_UNIT">
    <description>A crew or a person in the field, for example a maintenance crew.</description>
  </entry>
  <entry value="3" name="TASK_ORIGIN_OPERATIONS_CENTER">
    <description>An operations, control or information center.</description>
  </entry>
  <entry value="4" name="TASK_ORIGIN_OPERATOR">
    <description>The vehicle's operator.</description>
  </entry>
  <entry value="5" name="TASK_ORIGIN_AUTOMATION">
    <description>An automated rule or a schedule (for example a sensor alarm or a planned inspection) approved in the requesting system.</description>
  </entry>
</enum>
```

## 4. Task status and lifecycle

The manager reports a task with `TASK_STATUS`. It is broadcast, so every requester, ground station and observer sees the same status. It is also the reply to every `TASK_REQUEST`.

```xml
<message id="526" name="TASK_STATUS">
  <wip since="2026-12"/>
  <!-- This message is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Status of a task, in one report per vehicle assignment. Broadcast on every change, at 1 Hz while the task is active and at 0.2 Hz before that. MAV_CMD_REQUEST_MESSAGE requests it: param2 task ID (0: every open task), param3 and param4 requester system and component ID, param5 vehicle_index + 1 (0: all that have not ended).</description>
  <field type="uint64_t" name="time_unix_usec" units="us" invalid="0">Timestamp (UNIX Epoch time). 0: no valid UTC time.</field>
  <field type="uint32_t" name="task_id">Task ID (TASK_REQUEST.task_id). 0: none of the tasks asked for is open; the requester fields repeat the question (0: every requester).</field>
  <field type="uint32_t" name="fingerprint">Fingerprint of the revision in force (TASK_REQUEST.fingerprint).</field>
  <field type="uint32_t" name="plan_id" invalid="0">Mission plan on the vehicle that carries out the task (its MISSION_CURRENT.mission_id), which any ground station can download. 0: none, or not known.</field>
  <field type="uint32_t" name="stored_plan_id" invalid="0">TASK_TYPE_STORED_PLAN: plan that the task carries out (TASK_REQUEST.stored_plan_id). 0: none.</field>
  <field type="uint32_t" name="group_id" invalid="0">Group of the task (TASK_REQUEST.group_id). 0: none.</field>
  <field type="uint32_t" name="flags" enum="TASK_STATUS_FLAGS">Facts at the time of this report.</field>
  <field type="int32_t" name="latitude" units="degE7" invalid="INT32_MAX">Latitude of the target in the revision in force. INT32_MAX: no target, or withheld on this link.</field>
  <field type="int32_t" name="longitude" units="degE7" invalid="INT32_MAX">Longitude of the target in the revision in force. INT32_MAX: no target, or withheld on this link.</field>
  <field type="float" name="target_radius" units="m" invalid="NaN">Uncertainty of the target's position, or radius of the area (TASK_REQUEST.target_radius). NaN: unknown.</field>
  <field type="uint16_t" name="revision">Revision in force.</field>
  <field type="uint16_t" name="sequence">Sequence number of the task's reports. Every report carries the current value.</field>
  <field type="uint16_t" name="eta" units="s" invalid="UINT16_MAX">Estimated time until the vehicle is on scene, the time to launch included. 0: on scene. UINT16_MAX: unknown or not applicable.</field>
  <field type="uint16_t" name="remaining_time" units="s" invalid="UINT16_MAX">Estimated time until the vehicle must leave the scene, for its energy reserve, on_scene_duration or the end of its stored plan, whichever comes first. UINT16_MAX: unknown or not applicable.</field>
  <field type="uint8_t" name="requester_system_id">System ID of the task's requester.</field>
  <field type="uint8_t" name="requester_component_id">Component ID of the task's requester.</field>
  <field type="uint8_t" name="task_type" enum="TASK_TYPE">Task type.</field>
  <field type="uint8_t" name="state" enum="MAV_TASK_STATE">Lifecycle state of the task.</field>
  <field type="uint8_t" name="phase" enum="TASK_PHASE">Physical progress of the vehicle.</field>
  <field type="uint8_t" name="reason" enum="TASK_REASON">Reason for the task's state, where applicable.</field>
  <field type="uint8_t" name="vehicle_system_id" invalid="0">System ID of the vehicle. 0: none assigned yet.</field>
  <field type="uint8_t" name="vehicle_type" enum="MAV_TYPE" invalid="MAV_TYPE_GENERIC">Type of the vehicle. MAV_TYPE_GENERIC: unknown, or none assigned yet.</field>
  <field type="uint8_t" name="vehicle_index">Vehicle assignment that this report describes, counted from 0 within the task.</field>
  <field type="uint8_t" name="vehicle_count">Number of vehicle assignments that the task has had. 0: none yet.</field>
  <field type="uint8_t" name="launch_system_id" invalid="0">System ID of the dock that the vehicle launches from. 0: none, or not known.</field>
  <field type="uint8_t" name="vehicle_reason" enum="TASK_REASON">Why this vehicle no longer serves the task while the task goes on, or that it was lost on its way back. TASK_REASON_NONE: it serves the task, or returns because the task ended.</field>
  <field type="uint8_t" name="priority" invalid="0">Priority of the task (TASK_REQUEST.priority). 0: not stated.</field>
  <field type="char[32]" name="reference">External reference of the revision in force (TASK_REQUEST.reference).</field>
</message>
```

A task has three kinds of state, reported separately:

- `state`: the decision (pending, accepted, active, completed, declined and so on);
- `phase`: physical progress as the manager observes it (preparing, launching, en route, on scene, returning, landed, secured);
- `flags`: independent facts at the time of the report (armed, airborne, target in view, under the operator's direct control, contact lost).

The manager assigns its vehicle to the task at the latest when it accepts it. Until a vehicle is assigned, `vehicle_system_id` and `vehicle_count` are 0. From then on, `vehicle_count` is 1. `vehicle_index` stays 0 and `vehicle_reason` stays `TASK_REASON_NONE`: both serve tasks with several vehicles (13.3).

In `vehicle_type`, `MAV_TYPE_GENERIC` means unknown. A `MAV_TYPE` value the receiver does not know is shown as a vehicle of unknown type. The target may be `INT32_MAX` on a link where it is withheld (20.2).

Between the cause that ends a task and its final state, the task is **ending**: its vehicle still has to come back. The vehicle is **settled** when one of these holds:

- it was never started on the task;
- it is at rest where it stays after the task and, for a recovery into a dock, the dock reports `DOCK_VEHICLE_STATE_SECURED` or a configured time has passed;
- the task is ending and the vehicle is under its operator's direct control;
- it cannot be recovered: people have given it up, or, unless it is at rest at a stop (3), its silence has outlasted its energy.

Only a report from after the last moment at which the vehicle can have launched, or left a stop (3), proves that it is at rest. The manager allows for the time that the vehicle needs to launch and to report it.

Figure 10 follows one task through these fields.

<p align="center">
  <img src="0023-tasking-protocol/states.png" alt="One task in eight moments: its state, its phase and its flags are reported separately">
</p>

<p align="center"><em>Figure 10. An alarm task from the request until the drone is at rest, with the three kinds of state that TASK_STATUS reports. The task stays active after the landing for as long as the motors run; enum prefixes are omitted.</em></p>

```mermaid
stateDiagram-v2
  [*] --> RECEIVED
  RECEIVED --> PENDING_CONFIRMATION
  RECEIVED --> ACCEPTED: auto-accept
  RECEIVED --> DECLINED: invalid, or unit check
  RECEIVED --> CANCELLED: cancel
  PENDING_CONFIRMATION --> ACCEPTED: operator accepts
  PENDING_CONFIRMATION --> DECLINED: operator or manager declines
  PENDING_CONFIRMATION --> EXPIRED: deadline passed
  PENDING_CONFIRMATION --> CANCELLED: cancel
  ACCEPTED --> ACTIVE: vehicle started
  ACCEPTED --> EXPIRED: deadline passed
  ACCEPTED --> CANCELLED: cancel
  ACCEPTED --> FAILED: launch checks failed
  ACTIVE --> COMPLETED: ended after reaching the scene
  ACTIVE --> CANCELLED: cancelled before reaching the scene
  ACTIVE --> FAILED: failsafe, fault, stored plan cut short or vehicle lost
  COMPLETED --> [*]
  CANCELLED --> [*]
  DECLINED --> [*]
  EXPIRED --> [*]
  FAILED --> [*]
```

`MAV_TASK_STATE_RECEIVED` is optional: a manager that validates a request at once goes straight to the next state. The diagram leaves out some paths. A task that waits for its group or for more data can expire while it is received (13.5, 13.7). The task of a chained manager (one that passes tasks to other managers, 18) can become active without being accepted first. A task that is active only as a precaution can still expire (18.1).

Rules that make the status trustworthy:

1. **The start is the boundary.** A task is `MAV_TASK_STATE_ACTIVE` from the start of its vehicle (1). A task that ends without becoming active (declined, expired, cancelled, or failed before the start) never started. No vehicle launched for it or changed its course for it. The requester can rely on that, except for a task that the manager has carried out and since forgotten (10).
2. **Terminal means settled.** A task reaches a terminal state, which is final, only when its vehicle is settled (above). The terminal report is sent then. If the vehicle is still under its operator's direct control, that report sets `TASK_STATUS_FLAGS_OPERATOR_CONTROL`. So a report of a finished task whose vehicle is still under way says that the operator steers it, unless another task has it (9.2). If a vehicle was assigned, the terminal report also sets `TASK_STATUS_FLAGS_ASSIGNMENT_ENDED`.
3. **Phases come from observations.** `TASK_PHASE_LANDED` needs the vehicle's own landed state, or its own position and speed if it does not fly. `TASK_STATUS_FLAGS_ARMED` needs its own armed state, the end of a stored plan its own progress, and `TASK_PHASE_SECURED` the dock's `DOCK_VEHICLE_STATE_SECURED`. An acknowledgement, a closed cover or a timer is never enough. If the manager loses contact with the vehicle, it sets `TASK_STATUS_FLAGS_VEHICLE_CONTACT_LOST` and keeps the last known phase.

   `TASK_PHASE_LAUNCHING` starts with the manager's arming or launch command, or when a vehicle launched by a person reports that it is armed. It ends when the vehicle heads for the scene. A vehicle that is already under way starts in `TASK_PHASE_EN_ROUTE`. One that never launches keeps the phase it had reached.

   After a failed launch, the phase is `TASK_PHASE_PREPARING` again, and the state stays active. The manager starts the vehicle again only when it knows, for example from `FLIGHT_INFORMATION`, that the vehicle did not get under way, and why. It sends a vehicle on from a stop (3) only when it knows that the vehicle is at that stop, not back from its work. After a failed departure, it must also know why. Otherwise the task ends once the vehicle is at rest, with the reason that the manager can establish.

   `TASK_STATUS_FLAGS_LANDED_AWAY` means the vehicle landed, or stopped, somewhere other than a site that the unit uses for normal recovery, so people must go to it. A vehicle that comes back to its crew, or to another dock of the unit, has not landed away. One that is diverted to a rally point has, unless the unit normally recovers there. At a stop that is part of the work (3), the flag is not set, and the phase stays `TASK_PHASE_ON_SCENE`. Both change once the task ends there (11).
4. **On scene has two meanings, kept apart.** `TASK_PHASE_ON_SCENE` means that the vehicle has arrived. It is within the manager's arrival radius of the target, at the area to observe, or carrying out its stored plan. The arrival radius includes the standoff and the vehicle's orbit. `TASK_STATUS_FLAGS_TARGET_IN_VIEW` means that the target, or a part of the area, is inside the camera's field of view. That is when the vehicle becomes useful.

   On scene lasts until the vehicle starts to return, its task ends at a stop, or an update moves the target beyond the arrival radius. An operator who leaves the target to follow what happens does not end it.
5. **Ordering.** `sequence` counts the task's reports, from 1. It increases by one whenever a field of the report changes, except for four that change all the time. These are `time_unix_usec`, `eta`, `remaining_time` and `TASK_STATUS_FLAGS_TARGET_IN_VIEW`. They do not increment `sequence`, and their changes do not force a report. After a restart, the manager goes on above every value that it can have sent, so receivers order reports across a restart too.

   Receivers compare sequence numbers modulo 65536 (serial number arithmetic, as in [IETF RFC 1982](https://www.rfc-editor.org/rfc/rfc1982)). A report is newer when the difference, modulo 65536, is between 1 and 32767. A `MAV_TASK_STATE_NO_RECORD` reply belongs to a record of its own. Two reports also belong to different records when the manager's `record_horizon_usec` (10) lies between their times. Between records, the later `time_unix_usec` counts, whatever the sequence.
6. **Time.** `time_unix_usec` is the manager's UTC time of the report. Receivers judge freshness from it and from the rate, and from the arrival only when it is 0. A report dated ahead of the receiver's clock counts as an error (15, rule 7).

**A crew that launches without the manager.** Some crews launch from their own station, and the manager cannot hold them back. This block holds for them, and for a vehicle that a person steers to the scene. Skip it where every vehicle is launched and steered through the manager.

Figure 11 shows the last ten seconds before the start deadline in two cases.

<p align="center">
  <img src="0023-tasking-protocol/crew.png" alt="A crew that launches on its own is told to stop ten seconds before the deadline, so that a launch already made still shows in time">
</p>

<p align="center"><em>Figure 11. The manager cannot hold this crew's launch back, so it reports its reason ten seconds early: for 5 s the crew can still launch on an older report, and 5 s more leave the vehicle time to report the launch. A unit that needs longer uses longer times.</em></p>

- **Acceptance.** The task is active as soon as it is accepted. With less than 10 s left before the start deadline, the manager declines it (`TASK_REASON_DEADLINE`).
- **Launch.** The crew launches only while a report of its own vehicle shows the task active with `TASK_REASON_NONE`. The report carries a time and is at most 5 s old, the clocks' uncertainty included. Once the vehicle has been under way for the task, the crew does not launch it for the task again. Leaving a stop that is part of the work is no launch (1). After the launch, the vehicle is under its operator's direct control (11).
- **A task that ends before the launch.** The manager reports the reason at once and keeps the state active. The final state follows when the vehicle reports that it is at rest. That report must have been sent at least 10 s after the reason. This leaves the vehicle about 5 s to report its launch. The other 5 s are the life of the last report that still allowed a launch. A unit that needs longer uses longer times.
- **The last ten seconds.** From ten seconds before the start deadline on, also right after a restart, the manager likewise reports `TASK_REASON_DEADLINE`. It does so even if it does not hear the vehicle, but not once it has seen it under way. A vehicle that is seen under way before the final state is reported was launched in time. The manager then withdraws the reason, and the task goes on. A cancellation that arrives after this reason takes its place, and then nothing is withdrawn.
- **A vehicle that is not heard.** The task stays active, because the vehicle may be under way. Its operator can still end it with `MAV_CMD_TASK_CANCEL`. The final report follows 10 s after the reason and sets `TASK_STATUS_FLAGS_OPERATOR_CONTROL`, because the operator may have the vehicle out. If nobody ends it, the task ends once the vehicle's energy cannot last any longer. It keeps its reason: `TASK_REASON_VEHICLE_LOST` is only for a vehicle that was seen under way.

The phases are the same for every kind of vehicle:

| Phase | Aircraft | Vehicle that does not fly |
|---|---|---|
| `TASK_PHASE_PREPARING` | Made ready by its crew, by its dock or on its own, with the prelaunch checks | The same |
| `TASK_PHASE_LAUNCHING` | Arming, takeoff and climb, including a fixed-wing takeoff from a runway. For a VTOL aircraft that transitions near the launch site, the phase ends when its transition to forward flight ends. One that stays in hover, or transitions later, is en route once it heads for the scene | Arming and leaving the launch site |
| `TASK_PHASE_EN_ROUTE` | Flying to the scene or to the start of the stored plan | Driving or sailing there |
| `TASK_PHASE_ON_SCENE` | Holding or orbiting within the arrival radius, or flying over the area or along the stored plan. A transition to hover on scene stays in this phase | Standing, station-keeping or moving within the arrival radius or the area, or following the stored plan |
| `TASK_PHASE_RETURNING` | Flying to the recovery site | Driving or sailing there |
| `TASK_PHASE_LANDING` | Approach and touchdown, including a VTOL aircraft's transition back to hover or a fixed-wing landing pattern | The final approach to the recovery site |
| `TASK_PHASE_LANDED` | On the ground (`EXTENDED_SYS_STATE.landed_state`) | Stopped at the recovery site, or elsewhere with `TASK_STATUS_FLAGS_LANDED_AWAY` |
| `TASK_PHASE_SECURED` | Secured in its dock | Secured in its dock |

The last phase is `TASK_PHASE_LANDED`, or `TASK_PHASE_SECURED` for a vehicle that recovers into a dock. A vehicle that does not fly never sets `TASK_STATUS_FLAGS_AIRBORNE`. ArduPilot's rovers and boats do not disarm by themselves, so the manager disarms them once they have stopped at their recovery site.

How a task ends (the **end table**):

| End | State | Reason |
|---|---|---|
| The work is done (a stored plan reached its end) | `MAV_TASK_STATE_COMPLETED` | `TASK_REASON_DONE` |
| Requester cancels before the scene | `MAV_TASK_STATE_CANCELLED` | `TASK_REASON_CANCELLED_BY_REQUESTER` |
| Operator cancels, or lands the vehicle under direct control, before the scene | `MAV_TASK_STATE_CANCELLED` | The operator's reason, or `TASK_REASON_CANCELLED_BY_OPERATOR` |
| Requester releases after the scene | `MAV_TASK_STATE_COMPLETED` | `TASK_REASON_RELEASED` |
| Operator releases or lands after the scene | `MAV_TASK_STATE_COMPLETED` | The operator's reason, or `TASK_REASON_CANCELLED_BY_OPERATOR` |
| Time on scene elapsed | `MAV_TASK_STATE_COMPLETED` | `TASK_REASON_DURATION_ELAPSED` |
| Energy reserve reached after the scene, except before the end of a stored plan | `MAV_TASK_STATE_COMPLETED` | `TASK_REASON_ENERGY` |
| Accepted or active task that no person ended: energy before the scene or before the end of a stored plan, or weather, airspace, link, failsafe, safety, equipment, policy or staffing at any time | `MAV_TASK_STATE_FAILED` | The matching reason |
| Vehicle cannot be recovered | `MAV_TASK_STATE_FAILED` | `TASK_REASON_VEHICLE_LOST` |
| The vehicle was not started before the deadline | `MAV_TASK_STATE_EXPIRED` | `TASK_REASON_DEADLINE` |
| Started before the deadline, but the vehicle did not get under way for the task | `MAV_TASK_STATE_FAILED` | `TASK_REASON_DEADLINE` |

A request refused before acceptance ends as `MAV_TASK_STATE_DECLINED` with its reason (5, 6). A reason without a row ends an accepted or active task as `MAV_TASK_STATE_FAILED`, except preemption (9.2). An extension's reason ends it as the standard reason that it names (21.2). A task does not wait for its vehicle to recharge, except at a stop that is part of the work.

The first cause that ends a task gives its state and its reason. Only the loss of the vehicle replaces them, and, for a crew, a cancellation after `TASK_REASON_DEADLINE` (above).

**Rates.** A report is sent on every change. It is also sent at 1 Hz while the task is active, and at 0.2 Hz while it is received, pending confirmation or accepted. After the task ends, its last report is repeated at 0.2 Hz for 10 s, and then sent only on request. A receiver's interval (17) lowers the periodic rates and this repetition.

```xml
<enum name="MAV_TASK_STATE">
  <wip since="2026-12"/>
  <!-- This enum is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Lifecycle state of a task (TASK_STATUS.state). COMPLETED, CANCELLED, DECLINED, EXPIRED and FAILED are final. A value that the receiver does not know means that the outcome is unknown and a vehicle may be under way.</description>
  <entry value="0" name="MAV_TASK_STATE_UNKNOWN">
    <description>Unknown. Not used in TASK_STATUS.</description>
  </entry>
  <entry value="1" name="MAV_TASK_STATE_RECEIVED">
    <description>Received and being validated, or waiting for the rest of its group or of its request.</description>
  </entry>
  <entry value="2" name="MAV_TASK_STATE_PENDING_CONFIRMATION">
    <description>Waiting for the operator to accept or decline it (MAV_CMD_TASK_RESPOND).</description>
  </entry>
  <entry value="3" name="MAV_TASK_STATE_ACCEPTED">
    <description>The manager has committed to the task and has not started a vehicle on it yet.</description>
  </entry>
  <entry value="4" name="MAV_TASK_STATE_ACTIVE">
    <description>The task has started: the manager has commanded arming or launch for it, or steers a vehicle that was already under way. With a crew that launches from its own station, without the manager, the task is active from its acceptance. A vehicle may be under way (see TASK_STATUS.phase).</description>
  </entry>
  <entry value="5" name="MAV_TASK_STATE_COMPLETED">
    <description>Final. The task reached the scene and ended normally; TASK_STATUS.reason says how.</description>
  </entry>
  <entry value="6" name="MAV_TASK_STATE_CANCELLED">
    <description>Final. The requester or the operator ended the task, or another task replaced it, before a vehicle reached the scene.</description>
  </entry>
  <entry value="7" name="MAV_TASK_STATE_DECLINED">
    <description>Final. Refused before acceptance (see TASK_STATUS.reason). No vehicle was started on the task.</description>
  </entry>
  <entry value="8" name="MAV_TASK_STATE_EXPIRED">
    <description>Final. TASK_REQUEST.latest_start_usec passed before the task started.</description>
  </entry>
  <entry value="9" name="MAV_TASK_STATE_FAILED">
    <description>Final. Accepted, but not carried out as requested (see TASK_STATUS.reason and phase).</description>
  </entry>
  <entry value="10" name="MAV_TASK_STATE_NO_RECORD">
    <description>Only in answers, not a state of the task: the manager does not know this task key. It never received the request, the task has ended and is forgotten, or the manager has lost its records. With task ID 0: no task is open.</description>
  </entry>
</enum>
<enum name="TASK_PHASE">
  <wip since="2026-12"/>
  <!-- This enum is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Physical progress of a vehicle on its task, from the manager's own observations (TASK_STATUS.phase). A vehicle that does not fly uses the same phases: it launches when it leaves its launch site, and lands when it comes in and stops.</description>
  <entry value="0" name="TASK_PHASE_NONE">
    <description>Nothing has started, or no vehicle is assigned yet.</description>
  </entry>
  <entry value="1" name="TASK_PHASE_PREPARING">
    <description>Being made ready to launch by its crew, by its dock or on its own.</description>
  </entry>
  <entry value="2" name="TASK_PHASE_LAUNCHING">
    <description>Arming and leaving the launch site; for an aircraft, takeoff and climb. Ends when the vehicle heads for the scene; for a VTOL aircraft that transitions near the launch site, when its transition to forward flight ends.</description>
  </entry>
  <entry value="3" name="TASK_PHASE_EN_ROUTE">
    <description>Traveling to the scene, or to the start of a stored plan.</description>
  </entry>
  <entry value="4" name="TASK_PHASE_ON_SCENE">
    <description>Has arrived: within the manager's arrival radius of the target (standoff and orbit included), at the area to observe, or carrying out its stored plan. Lasts until the vehicle starts to return, its task ends at a stop or an update moves the target away, also when its operator leaves the target to follow what happens.</description>
  </entry>
  <entry value="5" name="TASK_PHASE_RETURNING">
    <description>Traveling to the recovery site.</description>
  </entry>
  <entry value="6" name="TASK_PHASE_LANDING">
    <description>Approaching and landing at the recovery site or an alternate, a VTOL aircraft's transition back to hover included.</description>
  </entry>
  <entry value="7" name="TASK_PHASE_LANDED">
    <description>On the ground; for a vehicle that does not fly, stopped. TASK_STATUS.flags says whether it is armed, or away from its recovery site.</description>
  </entry>
  <entry value="8" name="TASK_PHASE_SECURED">
    <description>Secured in its recovery dock (DOCK_VEHICLE_STATE_SECURED). Only with a dock.</description>
  </entry>
</enum>
<enum name="TASK_STATUS_FLAGS" bitmask="true">
  <wip since="2026-12"/>
  <!-- This enum is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Facts at the time of a TASK_STATUS report. CONDITIONAL, UPDATABLE, RECORDED_UNKNOWN, BELOW_MINIMUM and COVERAGE_GAP are facts about the task, the others about the vehicle of the report.</description>
  <entry value="1" name="TASK_STATUS_FLAGS_ARMED">
    <description>The vehicle is armed: its motors are enabled (MAV_MODE_FLAG_SAFETY_ARMED in its HEARTBEAT).</description>
  </entry>
  <entry value="2" name="TASK_STATUS_FLAGS_AIRBORNE">
    <description>The vehicle is airborne. Never set for a vehicle that does not fly.</description>
  </entry>
  <entry value="4" name="TASK_STATUS_FLAGS_TARGET_IN_VIEW">
    <description>The target, or a part of the area to observe, is inside the field of view of the vehicle's primary camera. Not set for a task without a target.</description>
  </entry>
  <entry value="8" name="TASK_STATUS_FLAGS_OPERATOR_CONTROL">
    <description>The operator has, or may have, direct control: the manager does not steer the vehicle. In a terminal report, this holds for at least one vehicle of the task.</description>
  </entry>
  <entry value="16" name="TASK_STATUS_FLAGS_CONDITIONAL">
    <description>Acceptance depends on checks that run at launch, for example the operator's weather and airspace check.</description>
  </entry>
  <entry value="32" name="TASK_STATUS_FLAGS_UPDATABLE">
    <description>The manager accepts an update now (a TASK_REQUEST with a higher revision).</description>
  </entry>
  <entry value="64" name="TASK_STATUS_FLAGS_LANDED_AWAY">
    <description>The vehicle landed, or stopped, somewhere other than a site that the unit uses for normal recovery, so people must go to it. Not set at a stop that is part of the work, until the task ends there.</description>
  </entry>
  <entry value="128" name="TASK_STATUS_FLAGS_VEHICLE_CONTACT_LOST">
    <description>The manager has no current contact with the vehicle: its phase and its other flags are the last known values.</description>
  </entry>
  <entry value="256" name="TASK_STATUS_FLAGS_RECORDED_UNKNOWN">
    <description>The record was created by the cancellation of a task key that the manager did not know: it never received the request, or the task has ended and was forgotten.</description>
  </entry>
  <entry value="512" name="TASK_STATUS_FLAGS_BELOW_MINIMUM">
    <description>Several vehicles: fewer serve the task than TASK_REQUEST.vehicle_min, and the manager has none to send.</description>
  </entry>
  <entry value="1024" name="TASK_STATUS_FLAGS_AWAITING_CONFIRMATION">
    <description>The vehicle of this report waits for its operator's answer (MAV_CMD_TASK_RESPOND).</description>
  </entry>
  <entry value="2048" name="TASK_STATUS_FLAGS_ASSIGNMENT_ENDED">
    <description>Last report of this vehicle for the task: the manager no longer uses it for the task.</description>
  </entry>
  <entry value="4096" name="TASK_STATUS_FLAGS_COVERAGE_GAP">
    <description>Continuous coverage: fewer vehicles are on scene than TASK_REQUEST.vehicle_min. A vehicle without contact does not count.</description>
  </entry>
</enum>
<enum name="TASK_REASON">
  <wip since="2026-12"/>
  <!-- This enum is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Why a task is in its state (TASK_STATUS.reason), or why one of its vehicles no longer serves it while the task goes on (TASK_STATUS.vehicle_reason).</description>
  <entry value="0" name="TASK_REASON_NONE">
    <description>No reason given.</description>
  </entry>
  <entry value="1" name="TASK_REASON_RELEASED">
    <description>The requester ended the task after the vehicle reached the scene. In vehicle_reason: the requester released this vehicle alone, or asked for fewer vehicles.</description>
  </entry>
  <entry value="2" name="TASK_REASON_DURATION_ELAPSED">
    <description>TASK_REQUEST.on_scene_duration elapsed.</description>
  </entry>
  <entry value="3" name="TASK_REASON_CANCELLED_BY_REQUESTER">
    <description>Cancelled by the requester.</description>
  </entry>
  <entry value="4" name="TASK_REASON_CANCELLED_BY_OPERATOR">
    <description>Ended by the operator without another reason, with a command or by landing the vehicle under direct control.</description>
  </entry>
  <entry value="5" name="TASK_REASON_DECLINED_BY_OPERATOR">
    <description>Declined by the operator without another reason.</description>
  </entry>
  <entry value="6" name="TASK_REASON_PREEMPTED">
    <description>Replaced by another task of the same requester (TASK_REQUEST_FLAGS_PREEMPT).</description>
  </entry>
  <entry value="7" name="TASK_REASON_NOT_READY">
    <description>The unit cannot launch a new task now, for a cause without a reason of its own, or its readiness is unknown.</description>
  </entry>
  <entry value="8" name="TASK_REASON_BUSY">
    <description>The unit, or the vehicles the task needs, are committed to other tasks, or in use by their operators without a task.</description>
  </entry>
  <entry value="9" name="TASK_REASON_OUT_OF_AREA">
    <description>The target, or part of the area or of the stored plan, is outside the manager's operating area or range.</description>
  </entry>
  <entry value="10" name="TASK_REASON_WEATHER">
    <description>Weather.</description>
  </entry>
  <entry value="11" name="TASK_REASON_AIRSPACE">
    <description>Airspace restriction or missing authorization.</description>
  </entry>
  <entry value="12" name="TASK_REASON_ENERGY">
    <description>Not enough energy or endurance, or return to keep the energy reserve.</description>
  </entry>
  <entry value="13" name="TASK_REASON_LINK">
    <description>Command, control or video link not adequate, or lost.</description>
  </entry>
  <entry value="14" name="TASK_REASON_EQUIPMENT">
    <description>Vehicle, dock or payload fault.</description>
  </entry>
  <entry value="15" name="TASK_REASON_SAFETY">
    <description>Safety decision by the operator or the manager (for example traffic, obstacles or people).</description>
  </entry>
  <entry value="16" name="TASK_REASON_POLICY">
    <description>Legal, privacy or operating policy.</description>
  </entry>
  <entry value="17" name="TASK_REASON_STAFFING">
    <description>No operator available.</description>
  </entry>
  <entry value="18" name="TASK_REASON_UNSUPPORTED">
    <description>The manager does not support the task type, a request flag, a required feature or a required capability, or could never serve the request as asked.</description>
  </entry>
  <entry value="19" name="TASK_REASON_INVALID">
    <description>The request's parameters are invalid or contradict each other, or the request is a loop between managers.</description>
  </entry>
  <entry value="20" name="TASK_REASON_DEADLINE">
    <description>TASK_REQUEST.latest_start_usec has passed, or cannot be met.</description>
  </entry>
  <entry value="21" name="TASK_REASON_TIME_UNAVAILABLE">
    <description>The manager has no valid UTC time to enforce the start deadline.</description>
  </entry>
  <entry value="22" name="TASK_REASON_NOT_AUTHORIZED">
    <description>The requester is not authorized to task this manager.</description>
  </entry>
  <entry value="23" name="TASK_REASON_FAILSAFE">
    <description>A failsafe of the vehicle's flight stack ended the task.</description>
  </entry>
  <entry value="24" name="TASK_REASON_VEHICLE_LOST">
    <description>The vehicle cannot be recovered: people have given it up, or, unless it is at rest at a stop that is part of the work, contact has been lost for longer than its energy can last.</description>
  </entry>
  <entry value="25" name="TASK_REASON_GROUP">
    <description>The task's group was to be accepted all or none, and could not be accepted.</description>
  </entry>
  <entry value="26" name="TASK_REASON_OTHER">
    <description>A reason that has no value of its own in these definitions.</description>
  </entry>
  <entry value="27" name="TASK_REASON_DONE">
    <description>The work of the task is done, for example a stored plan carried out to its end.</description>
  </entry>
</enum>
```

## 5. How a manager handles a new request

A manager starts a task only from a `TASK_REQUEST` it has accepted. Other messages (a shared location, a job record, an event, an estimate request) can inform it but never make it launch.

1. **Authorize.** A request that is not addressed to the manager's own system and component ID is ignored. So is one without a signature, on a link that needs it (20.2). The requester must be in the manager's configured list of requesters (1). An unauthorized request is declined with `TASK_REASON_NOT_AUTHORIZED`, at a limited rate and without a record.
2. **Validate.** Check the task type, the flags, `required_features`, `required_vehicle_caps` and the parameters. The manager declines with `TASK_REASON_UNSUPPORTED`:
   - a task type, a required feature or a required capability that it does not know or does not support;
   - a flag of section 3 whose part it does not have, for example confirmation (6);
   - a request for several vehicles (`vehicle_min` above 1), if it serves one.

   Parameters that are out of range or contradict each other are declined with `TASK_REASON_INVALID`:
   - `task_type` `TASK_TYPE_UNKNOWN` (not set);
   - `TASK_TYPE_OBSERVE_POINT` or `TASK_TYPE_OBSERVE_AREA` without a target (`INT32_MAX`);
   - `TASK_TYPE_OBSERVE_AREA` without a radius (`target_radius` `NaN`);
   - `TASK_TYPE_STORED_PLAN` without `stored_plan_id`;
   - a bit in `required_features` for a field that the task type does not use, for example a binding altitude with a stored plan;
   - a binding altitude without an `observation_altitude`.
3. **Check the deadline.** A request without `latest_start_usec`, or with one further ahead than `record_retention` (both clocks' uncertainty added), is declined with `TASK_REASON_INVALID` (8). If the manager has no valid UTC, it declines with `TASK_REASON_TIME_UNAVAILABLE`. If the deadline has passed, decline with `TASK_REASON_DEADLINE`.
4. **Check the unit.** Decline with `TASK_REASON_OUT_OF_AREA` if the target, or any part of the stored plan, is outside the operating area or range. The same holds for an area that the vehicle could observe only in part. The manager could never serve a request as asked, and declines it with `TASK_REASON_UNSUPPORTED`, when one of these holds:
   - `launch_system_ids` lists docks, but none of its own;
   - the dock named in `recovery_system_id` cannot receive the vehicle;
   - it does not hold the plan that `stored_plan_id` names, or its vehicle could never finish that plan.

   A request it could serve, but not now, is declined in one of three ways:
   - with `TASK_REASON_BUSY` when the unit is committed to another task, or in use without one (12);
   - with the reason of the readiness blocker holding it back (`TASK_REASON_WEATHER`, `TASK_REASON_ENERGY` and so on). `TASK_REASON_ENERGY` also applies when the vehicle cannot finish the stored plan now;
   - with `TASK_REASON_DEADLINE` when the vehicle cannot launch, or start when already under way, before the deadline. A vehicle at rest needs its `time_to_launch`, one already under way no launch time.

   The matching reasons are `TASK_REASON_EQUIPMENT` for the vehicle, dock and payload blockers and `TASK_REASON_STAFFING` for the operator blocker. Weather, airspace, energy, link, policy and busy give the reason of the same name, and time gives `TASK_REASON_TIME_UNAVAILABLE` (step 3). Any other blocker, or an unknown readiness, gives `TASK_REASON_NOT_READY`.

   When several blockers other than time apply, the manager gives `TASK_REASON_BUSY` first, then the reason of the blocker with the lowest `TASK_READINESS_FLAGS` value. `TASK_REASON_DEADLINE` comes last: the manager gives it only when no other reason of this step applies.
5. **Decide acceptance.** If the request sets `TASK_REQUEST_FLAGS_REQUIRE_CONFIRMATION`, or the manager is configured to ask the operator, the task goes to `MAV_TASK_STATE_PENDING_CONFIRMATION`. Otherwise the manager may accept it (`MAV_TASK_STATE_ACCEPTED`). Acceptance that still depends on checks at launch (for example the operator's final weather and airspace check) is reported with `TASK_STATUS_FLAGS_CONDITIONAL`.
6. **Record, then reply.** The manager stores each change durably before it reports or acts on it. That holds for each new state, ending reason, applied update, accepted task command, and target or mode that it gives the vehicle. It also stores when each vehicle first got under way, first reached the scene and came to rest at a stop (3). The same holds for the start of its operator's direct control (11), and for all else that these rules ask about the past. Declined and cancelled tasks are stored too, and only step 1 ends without a record (for a full store, see 10).

When the manager accepts a task, it declines other pending tasks for the same vehicle with `TASK_REASON_BUSY`. It limits how many tasks wait at a time, and declines more with `TASK_REASON_NOT_READY`.

Figure 12 follows a new request through these steps.

<p align="center">
  <img src="0023-tasking-protocol/pipeline.png" alt="A task manager checks each new request step by step, and stores what it decides before it replies">
</p>

<p align="center"><em>Figure 12. A request that fails a check is declined with a reason (one that is for another component, or lacks a signature that its link needs, is ignored); an example stands below each check, and prefixes are omitted. The manager stores every outcome before it reports it, except when the requester is not authorized, and accepted means that nothing has started yet.</em></p>

## 6. Confirmation by the operator

This part is optional, and announced with `TASK_MANAGER_CAP_FLAGS_CONFIRMATION`.

The operator has final authority over the vehicle. In civil aviation, [ICAO Annex 2, Rules of the Air](https://store.icao.int/en/annex-2-rules-of-the-air), sets this principle for every pilot in command (paragraph 2.4). For example, US rules state it in 14 CFR 107.19(b) for Part 107 operations and 14 CFR 91.3(a) for public aircraft.

A task waiting for that decision is broadcast as `MAV_TASK_STATE_PENDING_CONFIRMATION`. A report that names a vehicle then also sets `TASK_STATUS_FLAGS_AWAITING_CONFIRMATION`. The operator station shows the task with its reference, priority and target or stored plan, which the `TASK_STATUS` reports on the operator's link carry (20.2). The station answers with `MAV_CMD_TASK_RESPOND`.

```xml
<entry value="5402" name="MAV_CMD_TASK_RESPOND" command="true">
  <wip since="2026-12"/>
  <!-- This command is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Accept or decline a task that waits for confirmation, or one of its vehicles. Sent by the operator's ground station to the task manager. A refusal gives a TASK_COMMAND_ERROR in COMMAND_ACK.result_param2.</description>
  <param index="1" label="Task ID" minValue="1" maxValue="16777215" increment="1">Task ID (TASK_REQUEST.task_id).</param>
  <param index="2" label="Requester System" minValue="1" maxValue="255" increment="1">System ID of the task's requester.</param>
  <param index="3" label="Requester Component" minValue="1" maxValue="255" increment="1">Component ID of the task's requester.</param>
  <param index="4" label="Accept" enum="MAV_BOOL">MAV_BOOL_TRUE: accept. MAV_BOOL_FALSE: decline. Values not equal to 0 or 1 are invalid.</param>
  <param index="5" label="Reason" enum="TASK_REASON">Reason for declining. TASK_REASON_NONE: not given.</param>
  <param index="6" label="Revision" minValue="1" maxValue="65535" increment="1">Revision that the operator reviewed (TASK_STATUS.revision). Refused when another revision is in force.</param>
  <param index="7" label="Vehicle" minValue="0" maxValue="255" increment="1">System ID of the vehicle that this response covers. 0: every vehicle of the task under this operator's command, now and later, until that operator declines or cancels.</param>
</entry>
```

- Only the vehicle's operator (1) can respond. The response names the revision that the operator reviewed. When the operator accepts, the manager repeats step 4 of section 5 before it accepts the task. If it declines the task then, the command is still accepted, and the task's status shows the reason.
  - When an operator has accepted and another is in command right before the start, the vehicle starts only after the new operator's own answer (`TASK_STATUS_FLAGS_AWAITING_CONFIRMATION`). A decline then ends the task like a cancellation (7).
- The manager keeps each operator's response with the task, so a response repeated after a lost acknowledgement gets the same result. A different response of the same operator is refused once the task has left the pending state. When the manager asks that operator again about the same vehicle, the new response counts. An acceptance goes only over a link that cannot deliver it late (8). The station stops repeating it once its operator takes control, calls the vehicle back or ends the task.
- A decline carries a reason when the operator gives one (weather, airspace, safety, staffing, equipment, link, policy). Without a reason the task is declined with `TASK_REASON_DECLINED_BY_OPERATOR`. The task's event log records that the operator declined it.
- A pending task that reaches its deadline expires, unless it was declined first, so no request waits indefinitely for a decision. A manager may decline it earlier, after a configured time without an answer (`TASK_REASON_STAFFING`).
- Some operations launch without a person's decision for each task, under a standing policy (an automated launch that an operator monitors). The manager advertises this with `TASK_MANAGER_CAP_FLAGS_AUTO_ACCEPT`, which a manager without the confirmation part always sets.
- A requester that needs a human decision sets `TASK_REQUEST_FLAGS_REQUIRE_CONFIRMATION`, and a manager that cannot ask the operator then declines the request (5).

The manager answers `MAV_CMD_TASK_RESPOND` as follows (section 7 has the rules for both task commands):

| Result | When |
|---|---|
| `MAV_RESULT_ACCEPTED` | The response takes effect, or repeats the one that did |
| `MAV_RESULT_NOT_IN_CONTROL` | The sender is not the vehicle's operator |
| `MAV_RESULT_FAILED` with `TASK_COMMAND_ERROR_REVISION_CHANGED` | Another revision is in force: the operator reviews that one |
| `MAV_RESULT_FAILED` with `TASK_COMMAND_ERROR_NOT_PENDING` | A different response of the same operator, or a task that no longer waits for one |
| `MAV_RESULT_FAILED` with `TASK_COMMAND_ERROR_ALREADY_TERMINAL` | The task has ended |
| `MAV_RESULT_FAILED` with `TASK_COMMAND_ERROR_NO_SUCH_TASK` | The manager has no task with this key |
| `MAV_RESULT_DENIED` with `TASK_COMMAND_ERROR_INVALID` | A parameter is invalid |

Param 7 can name one vehicle of several (13.3). A manager of one vehicle takes that vehicle's system ID like 0, and refuses any other with `MAV_RESULT_DENIED` and `TASK_COMMAND_ERROR_NOT_ASSIGNED`.

Figure 13 shows how the operator's answer reaches the manager.

<p align="center">
  <img src="0023-tasking-protocol/confirm.png" alt="The operator accepts or declines a pending task; without an answer it expires at its deadline">
</p>

<p align="center"><em>Figure 13. The operator station shows a pending task with its reference, its priority, and its target or stored plan; the screen is an example. The task goes ahead only when the operator accepts it. Logos name example implementations.</em></p>

## 7. Cancellation and release

```xml
<entry value="5401" name="MAV_CMD_TASK_CANCEL" command="true">
  <wip since="2026-12"/>
  <!-- This command is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Cancel or end a task, or release one of its vehicles. Accepted from the task's requester and from the operator of its vehicles. A vehicle under way returns to its recovery site and does not land at once. At rest at a stop of its plan, it can wait there. TASK_STATUS reports the effect. A refusal gives a TASK_COMMAND_ERROR in COMMAND_ACK.result_param2.</description>
  <param index="1" label="Task ID" minValue="0" maxValue="16777215" increment="1">Task ID (TASK_REQUEST.task_id). 0, with params 2 to 5 also 0: every open task of the sender, and every vehicle under the sender's command.</param>
  <param index="2" label="Requester System" minValue="0" maxValue="255" increment="1">System ID of the task's requester. 0: the sender of this command.</param>
  <param index="3" label="Requester Component" minValue="0" maxValue="255" increment="1">Component ID of the task's requester. 0: the sender of this command.</param>
  <param index="4" label="Only If Not Started" enum="MAV_BOOL">MAV_BOOL_TRUE: cancel only a task that has never started, otherwise refuse with TASK_COMMAND_ERROR_ALREADY_STARTED. MAV_BOOL_FALSE: cancel in any state. Values not equal to 0 or 1 are invalid.</param>
  <param index="5" label="Vehicle" minValue="0" maxValue="255" increment="1">System ID of the one vehicle to release. 0: the whole task; from an operator, every vehicle of the task under their command.</param>
  <param index="6" label="Reason" enum="TASK_REASON">Why the operator ends the task or takes the vehicle out of it, for example TASK_REASON_SAFETY. TASK_REASON_NONE: not given, or sent by the requester.</param>
</entry>
```

```xml
<enum name="TASK_COMMAND_ERROR">
  <wip since="2026-12"/>
  <!-- This enum is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Why MAV_CMD_TASK_CANCEL or MAV_CMD_TASK_RESPOND was refused (COMMAND_ACK.result_param2).</description>
  <entry value="0" name="TASK_COMMAND_ERROR_UNKNOWN">
    <description>Unknown or not given.</description>
  </entry>
  <entry value="1" name="TASK_COMMAND_ERROR_NO_SUCH_TASK">
    <description>The manager has no task with this key.</description>
  </entry>
  <entry value="2" name="TASK_COMMAND_ERROR_ALREADY_TERMINAL">
    <description>The task has already ended.</description>
  </entry>
  <entry value="3" name="TASK_COMMAND_ERROR_ALREADY_STARTED">
    <description>The task has started, and the command was to act only before that.</description>
  </entry>
  <entry value="4" name="TASK_COMMAND_ERROR_NOT_PENDING">
    <description>The task, or the vehicle named in the command, is not waiting for confirmation.</description>
  </entry>
  <entry value="5" name="TASK_COMMAND_ERROR_REVISION_CHANGED">
    <description>Another revision is in force than the one given in the command.</description>
  </entry>
  <entry value="6" name="TASK_COMMAND_ERROR_NOT_ASSIGNED">
    <description>The vehicle named in the command never had an assignment in the task.</description>
  </entry>
  <entry value="7" name="TASK_COMMAND_ERROR_INVALID">
    <description>The parameters are invalid or contradict each other.</description>
  </entry>
  <entry value="8" name="TASK_COMMAND_ERROR_OUTCOME_UNKNOWN">
    <description>The outcome is not known yet: the cancellation was passed on to other managers and may still take effect, or the manager lost its records. A repeat of the command gets the current answer.</description>
  </entry>
</enum>
```

Figure 14 shows the four moments at which a cancellation can find a task, and how the task then ends.

<p align="center">
  <img src="0023-tasking-protocol/cancel.png" alt="One cancellation works at every moment: a task that has not started never will, and a vehicle that is out comes back">
</p>

<p align="center"><em>Figure 14. Port control sends the same command at any moment; a task whose boat is out gets its final state only when the boat is back and at rest. With Only If Not Started (param 4), the manager cancels only a task that has not started; enum prefixes are omitted.</em></p>

- The requester and the vehicle's operator can end the task. A manager must accept a cancellation in any readiness state. It waits for no check of the unit, except before a vehicle at rest leaves a stop (11).
- Before its start (1), the task is cancelled and never starts. After it, a vehicle that has not left stays if the manager can still stop it. One that is under way for the task returns to its recovery site under the manager's normal procedure. At a stop (3), a vehicle at rest waits after a cancellation from its operator's station until the operator sends it home. If nobody does, the task ends there (11). A cancellation is not an instruction to land immediately, to stop the motors or to terminate the flight.
- A task that has reached the scene ends as `MAV_TASK_STATE_COMPLETED` with `TASK_REASON_RELEASED` (the normal way a requester releases the vehicle). A task cancelled before reaching the scene ends as `MAV_TASK_STATE_CANCELLED`. A station that is both the requester and the operator ends its task as the requester.
- When the operator ends the task, the reason is the one in param 6, which can be any reason for a decline (6). Without one of these, it is `TASK_REASON_CANCELLED_BY_OPERATOR`: the manager never refuses a cancellation because of its reason.
- `MAV_RESULT_ACCEPTED` means only that the cancellation was accepted. The task's `TASK_STATUS` reports the actual effect, up to landing. The sender repeats the command until that status shows that the task, or the part of their vehicles (13.3), is ending or has ended. While the task is active, `TASK_REASON_DEADLINE` does not show that, because the manager can still withdraw it (4). Repeating one's own cancellation has no further effect.
- **Only If Not Started** (param 4). The manager cancels a task that has never started, and then it never will. It refuses the command with `TASK_COMMAND_ERROR_ALREADY_STARTED` for a task that has started, whatever its state is now. No other refusal says that.
- **Everything at once.** With 0 in params 1 to 5, one command ends every open task of its sender, for example when a helicopter comes in. It also ends the part of every vehicle under the sender's command, in whatever task. Each of these tasks ends as if it had been cancelled by its key. For a task that waits for the sender's answer, the command counts as a decline. After that, no vehicle under the sender's command starts for a task that was open then without a new acceptance (13.3).
  - The command acts on what is open when it arrives, and is accepted also when nothing is. It does not stop a request that is still on its way. Nor does it stop another requester's task that has no vehicle and does not wait for the sender. A late copy of it ends newer tasks too.
- **Cancellation for certainty.** The requester can cancel a key the manager has no record of (a request that never arrived, or has not arrived yet). The manager records that key as cancelled and accepts. The record is `MAV_TASK_STATE_CANCELLED` with `TASK_PHASE_NONE` and `TASK_STATUS_FLAGS_RECORDED_UNKNOWN`. Its reason is `TASK_REASON_CANCELLED_BY_REQUESTER`, its `sequence` starts at 1, and its other fields are zero or invalid, as in a `MAV_TASK_STATE_NO_RECORD` report (10). A delayed copy of the request is then answered with that status and never executed.
  - The record is kept for at least `record_retention`, also across a restart. No start deadline is further ahead than that (15, rule 1), so no copy of the request outlives the record.

The manager answers `MAV_CMD_TASK_CANCEL` as follows:

| Result | When |
|---|---|
| `MAV_RESULT_ACCEPTED` | The task is ending or has ended, or its key is now recorded as cancelled |
| `MAV_RESULT_DENIED` with `TASK_COMMAND_ERROR_ALREADY_STARTED` | `Only If Not Started` is set and the task has started |
| `MAV_RESULT_DENIED` with `TASK_COMMAND_ERROR_INVALID` | A parameter is invalid |
| `MAV_RESULT_NOT_IN_CONTROL` | The sender is neither the task's requester nor the vehicle's operator, or is not authorized (5, step 1) |
| `MAV_RESULT_FAILED` with `TASK_COMMAND_ERROR_NO_SUCH_TASK` | An operator cancels a key that the manager does not know |
| `MAV_RESULT_FAILED` with `TASK_COMMAND_ERROR_OUTCOME_UNKNOWN` | The manager cannot know yet what became of the task (10, 18.1) |

A refused command changes nothing, with one exception: a cancellation that a chained manager has passed on can still take effect (18.1). These rules hold for both task commands:

- Each is addressed to one component. A manager ignores one that is sent to system or component 0.
- `COMMAND_ACK` names the command, never the task, so it can be a late answer to another one. What counts is the task's `TASK_STATUS`.
- The reason for a refusal is reported in `COMMAND_ACK.result_param2`, which exists for command-specific error enums.
- In a `COMMAND_INT`, params 5 and 6 are plain integers, and the frame is `MAV_FRAME_MISSION`. This also holds for a request for `TASK_STATUS` (10).
- `MAV_CMD_TASK_CANCEL` does not use param 7, which is [reserved](https://mavlink.io/en/guide/define_xml_element.html#reserved) and sent as `NaN`. The manager also accepts 0 there, which some ground software sends today ([source](https://github.com/mavlink/MAVSDK/blob/main/cpp/src/mavsdk/core/mavlink_command_sender.cpp)). It refuses any other value with `MAV_RESULT_DENIED` and `TASK_COMMAND_ERROR_INVALID`.

Param 5 can release one vehicle of several (13.3). A manager of one vehicle takes that vehicle's system ID like 0, for the whole task, and refuses any other with `MAV_RESULT_DENIED` and `TASK_COMMAND_ERROR_NOT_ASSIGNED`.

## 8. Start deadline and time

A request can wait in a queue until an outage ends, and a requester's local timeout cannot recall it.

`latest_start_usec` gives the receiver the deadline, and every request carries one. The manager must not start the task after that UTC time, for any attempt and not only the first. After that time it commands no arming or launch for the task, except after a stop (1) or for a relief (13.4). Nor does it then begin to steer, for the task, a vehicle that is already under way.

A launch commanded shortly before the deadline is in time, and the manager waits for its result (4).

- The manager compares its UTC time with the deadline, allowing for the uncertainty of its time source. It starts only if it is certain the deadline has not passed.
- A manager that reaches its vehicle over a link that can hold messages back guards its own commands in the same way. It counts the longest delay of that link against the deadline. It sends a command that starts the vehicle (1) only while it hears the vehicle, and never through a queue that can deliver it later. Where it cannot ensure that, it passes the task to a manager beside the vehicle (18), which checks the deadline itself.
- A manager without valid UTC reports `TASK_READINESS_FLAGS_TIME` and declines every request with `TASK_REASON_TIME_UNAVAILABLE`. When this lasts longer than a configured time, it ends each task whose vehicle has not got under way, with the same reason (4).
- Valid UTC does not need continuous GNSS (satellite navigation), which can be jammed or blocked. A clock that was synchronized stays usable while it holds over. It can be synchronized by GNSS, by network time, or from a ground station's `SYSTEM_TIME` with `TIMESYNC` to measure the link delay.
- The manager tracks how its time uncertainty grows, using its oscillator's specification. It declines only when the uncertainty is too large to tell whether a deadline has passed.
- A requester sets the deadline from its own need. After an alarm, that is typically tens of seconds to a few minutes after sending. A planned task uses a later deadline, for example the end of its time slot. None lies further ahead than the manager's `record_retention`, because a cancelled key is remembered only that long (7).
- There is no earliest start, and a manager does not hold a request until its unit is ready. It starts an accepted task as soon as it can, and declines one that it could not start now (5). A scheduler therefore sends each request when the work may begin and the unit reports ready (12).

Figure 15 follows four requests against one deadline.

<p align="center">
  <img src="0023-tasking-protocol/deadline.png" alt="No vehicle starts for a task after its deadline, wherever the request waited">
</p>

<p align="center"><em>Figure 15. Four requests against one deadline. The manager starts the task only while its UTC time plus its time uncertainty is before latest_start_usec; a vehicle that started in time goes on.</em></p>

The deadline relies on synchronized clocks, and message signing cannot replace it (see Alternatives).

## 9. Updates, preemption and relief

A manager announces the first two parts of this section in its `capabilities`. Without them it answers a higher revision with the status of the revision in force, and declines a request to preempt (5).

### 9.1 Updates

A requester can correct a task by sending the same key with a higher revision. Examples of corrections are a better location, a larger search radius and a merged reference. The manager applies the update if the task is updatable (`TASK_STATUS_FLAGS_UPDATABLE`). The reply shows the revision in force. The new revision shows that the update was applied, and the event below that it was not.

- Every field except `latest_start_usec`, `task_type`, `stored_plan_id`, `preempt_task_id`, `group_id`, `group_size` and the flags may change (for `TASK_REQUEST_FLAGS_CONTINUOUS`, see 13.4). An update does not repeat the checks of 9.2 and 13.5. The deadline is fixed: a requester that no longer wants a start by then cancels the task.
- An update the manager cannot apply in full is not applied, and the task keeps its revision. The manager then sends the "task update not applied" event (task ID, requester system, requester component and the revision as uint16; Warning). A late copy of the update can still be applied, so a requester that gives it up sends a higher revision.
- An update never restarts a finished task. An update to a task that waits for the operator is presented to the operator as a new decision (6).
- Updates are for corrections. After an operator's answer has made the task accepted, the manager applies them only within configured limits. An example is a target less than 500 m from the one that the vehicle's operator accepted, also after a restart. For more, the requester sends a new task that replaces the first (9.2), and the operator decides again. The operator station announces every update that was applied ("task replanned", 14).
- A manager may refuse a change of target that comes within a configured minimum interval of the last one it applied (for example 30 s). Continuous steering stays with the operator and the flight stack's own commands.
- With several vehicles, sections 13.3 and 13.4 say what a change of their number, the launch docks or the time on scene does.

### 9.2 Preemption

An urgent job can need a vehicle that is already out on another one. The requester then sends the same manager a new task with `TASK_REQUEST_FLAGS_PREEMPT` and `preempt_task_id` naming its accepted or active task. With one vehicle, `preempt_task_id` 0 means the requester's latest such task at this manager. A manager that serves several vehicles needs the ID.

Figure 16 shows an urgent task that takes over an aircraft in mid-flight. In the rules below, the first task is the old one and the urgent task the new one.

<p align="center">
  <img src="0023-tasking-protocol/preempt.png" alt="An urgent task takes over a vehicle that is already out, and the first task runs until the urgent one starts">
</p>

<p align="center"><em>Figure 16. Both tasks come from the same requester, and the first one also goes on when the urgent one expires or is cancelled before its start. Here the first task ends as CANCELLED, because the aircraft had not reached its scene yet; otherwise it would end as COMPLETED, with the same reason (the prefix MAV_TASK_STATE_ is omitted).</em></p>

- The old task keeps running until the new one becomes active. While an accepted new task waits for its start, the old one does not start. The manager stores the start of the new task and the end of the old one together. The old task then ends with `TASK_REASON_PREEMPTED`, as `MAV_TASK_STATE_COMPLETED` if it had reached the scene and as `MAV_TASK_STATE_CANCELLED` otherwise. This adds a case to the end table, and a vehicle that is handed over is settled for the old task (4). An old task that was already ending keeps its state and reason (4).
  - With a stored plan, the vehicle is on scene from the start of the plan (3). So a plan that is preempted while it runs also ends as completed. Only `TASK_REASON_DONE` means that it was carried out.
- The vehicle carries out the new task from where it is, without returning in between. Until the new task becomes active, the vehicle has several accepted or active tasks, the one exception to the rule of one (1, 5).
- If the new task is declined, expires or is cancelled first, the old one continues unchanged. A later task that names either of them before the new one starts replaces both, also when the old one has ended.
- With several vehicles, the new task takes over as many of the old task's vehicles as it needs, up to its `vehicle_max`. The others return, and the old task reaches its terminal state when they are settled.
- Until the old task reaches its final state, the new one can still take over its vehicles, also on their way back. After that, the new one is handled like any other request, also when it arrives only then, or with `preempt_task_id` 0.
- A vehicle that its operator has called back or steers is taken over only when that operator has since accepted the new task (6). This also holds when the old task was already ending.
- Preempting a task that belongs to another requester is a coordination decision between the requesters and is outside this protocol. A request whose `preempt_task_id` names no task of the same requester that is accepted or active, or has ended, is declined with `TASK_REASON_INVALID`.

### 9.3 Relief by a second task

On a long job a second vehicle takes over from the first, which needs to recharge. A manager with several vehicles can do this within one task (13.4).

Otherwise relief takes two tasks. The requester sends the relief task, waits for `TASK_PHASE_ON_SCENE` and `TASK_STATUS_FLAGS_TARGET_IN_VIEW` from it, then releases the first task. Until then the first task keeps the scene. When the two tasks are at different managers, each aircraft flies in its manager's altitude layer (13.6).

## 10. Link loss, restarts and reconciliation

The protocol assumes that any message can be lost, repeated, reordered or delayed.

A requester that sends a request and gets no answer does not know whether a vehicle is under way. It can find out safely as follows:

1. **Resend.** Resending the same request is safe (2). Requesters resend until they receive `TASK_STATUS` for the key. The timeout starts at about twice the link's round-trip time and doubles after each unanswered try, up to a ceiling such as 30 s. Once the deadline has passed, a resend can no longer start the task, so the requester only asks for the status.
2. **Ask.** When the link returns, the requester asks for the status. It sends `MAV_CMD_REQUEST_MESSAGE` for `TASK_STATUS` with param2 = task ID and param3, param4 = its own system and component IDs. A status request that gets no answer leads to step 3.
   - The manager acknowledges the command with `MAV_RESULT_ACCEPTED`, then sends the task's report. For a key it does not know, it sends a report with `MAV_TASK_STATE_NO_RECORD`. It never received that request, the task has ended and is forgotten, or the manager has lost its store (below). That report carries the requested key, `sequence` 0, and invalid or zero values in the other fields.
   - Param2 = 0 asks for every task that has not ended. Param3 and param4 then name one requester, or are 0 for all of them. When none of them is open, one report says so: `MAV_TASK_STATE_NO_RECORD` with task ID 0 and the requester IDs from param3 and param4. An acknowledgement alone does not say it, because the reports after it can be lost. The manager sends several reports at the message interval it uses for `TASK_STATUS` on that link.
   - With a task ID, 0 in param3 or param4 means the sender, as in `MAV_CMD_TASK_CANCEL`. `NaN` in any of these parameters counts as 0.
   - A requester that was cut off for a while also asks for `TASK_MANAGER_STATUS`. The events interface returns the events that it missed, as far as they are still buffered. The complete record stays in the manager's logs.
3. **Settle it.** A final state settles it: nothing is under way for the task, and nothing will start. This also holds when the manager had forgotten the task and answers a cancellation of its key with a final state (7). A manager forgets only ended tasks whose deadline has passed (2). An active task has started: the vehicle is carrying it out, or a person was asked to launch it. Through a chained manager, it may have started (18.1).
   - While the manager answers `MAV_TASK_STATE_NO_RECORD`, or a state before the start, the requester can send `MAV_CMD_TASK_CANCEL` with `Only If Not Started` and ask for the status again.
   - Without an answer that settles it, the outcome is unknown. The requester repeats the command and escalates to the operator or the provider. It treats the vehicle as possibly under way. The cancellation still takes effect if it arrives.
4. **Never retry elsewhere automatically.** Sending the task to another unit while the first outcome is unknown is a new, deliberate decision. It accepts that two vehicles may go.

Figure 17 draws these steps as a flow.

<p align="center">
  <img src="0023-tasking-protocol/reconcile.png" alt="After a lost reply, only the task's own status tells whether another unit can go">
</p>

<p align="center"><em>Figure 17. Only the state in the task's TASK_STATUS counts, and the acknowledgement of a command settles nothing; completed, cancelled, declined, expired and failed are final. Until the state is final, no other unit is sent automatically.</em></p>

**Was it carried out?** That is another question, for records and for work that must not be repeated. A final state leaves it open when both of these are true, with both clocks' uncertainty added:

- the report of the final state is dated after the start deadline;
- the requester first sent the key before the manager's `record_horizon_usec`, as a `TASK_MANAGER_STATUS` dated after that report gives it.

The manager may then have carried the task out and forgotten it.

`TASK_MANAGER_STATUS.record_horizon_usec` says since when the manager's records are complete. It is the later of two times: the last restart without persistent records, and the latest end of a task whose record was deleted. 0 means unknown, and then the question stays open.

Managers should keep all task records across restarts (`TASK_MANAGER_CAP_FLAGS_PERSISTENT_RECORDS`). Records of open tasks (5) and of cancelled unknown keys (7) always survive a restart. So do those of tasks whose vehicle is not at rest, or whose start deadline has not passed (2). So no manager forgets a vehicle that is out, and no late copy launches a second one. After a restart, the manager goes on with each task from its record and from what it observes of the vehicle.

A manager that starts without its store, or with an older copy of it, cannot know which tasks were open or declined. A replaced computer and a restored backup are examples. It accepts no task and gives no final state until it sees every vehicle settled (4) and `record_retention` has passed. No earlier start deadline is open then. The operator can confirm both sooner, as at a first installation. With several operators, all of them must.

Until then, also across a restart, it answers every key with `MAV_TASK_STATE_NO_RECORD` and every cancellation with `TASK_COMMAND_ERROR_OUTCOME_UNKNOWN`. It refuses a request for all open tasks (step 2) with `MAV_RESULT_TEMPORARILY_REJECTED`. It reports `TASK_READINESS_FLAGS_CONFIGURATION`. A chained manager waits longer (18.1). A manager that cannot store a new record answers a key that it does not know in the same way, and reports the same blocker.

Each link has a fixed behavior when it is lost (Figure 18):

<p align="center">
  <img src="0023-tasking-protocol/links.png" alt="When one of the six links around a vehicle is lost, what happens next is fixed beforehand">
</p>

<p align="center"><em>Figure 18. The links around one vehicle, numbered as in the table below, which also says what is reported and what happens when each one returns. The dashed links exist only with a dock.</em></p>

| Link lost | What continues | What is reported | When the link returns |
|---|---|---|---|
| 1. Requester to task manager | The task, unchanged: losing the requester's link never changes a task by itself. The operator stays in charge and the manager keeps its records | Nothing reaches the requester, which treats its tasks as possibly launched | The requester asks for the status of its tasks and recovers the events it missed (step 2) |
| 2. Operator station to vehicle (command and control) | The flight stack's lost-link action, set before launch, after its timeout; no vehicle starts (11) | Once the action starts, `TASK_PHASE_RETURNING` for a return or `TASK_PHASE_LANDING` for a landing, both with `TASK_REASON_LINK`. A hold, or continuing without the link, changes neither the phase nor the reason | The operator takes control again; the manager does not resume the task by itself |
| 3. Task manager to vehicle, when they are separate systems | The vehicle's current mode or mission, under its own failsafes; the manager starts no vehicle that it does not hear (8) | `TASK_STATUS_FLAGS_VEHICLE_CONTACT_LOST` with the last known phase; no progress is inferred | The manager reports from its observations again; sequence numbers continue |
| 4. Task manager to dock | A task already under way; no launches from that dock. A dock left ready for launch or recovery returns to idle on its own ([RFC 0022](https://github.com/mavlink/rfcs/pull/33), section 3), and an accepted task whose dock cannot be reached ends as `MAV_TASK_STATE_FAILED` with `TASK_REASON_LINK` | `TASK_READINESS_FLAGS_DOCK` | Readiness is reassessed from `DOCK_STATUS` |
| 5. Dock to vehicle (local link) | The vehicle's return; an aircraft lands in the dock only after it has seen the dock ready for recovery, otherwise at an alternate (RFC 0022, section 5.1) | Dock conditions in `DOCK_STATUS`, while the dock can still report | The dock prepares for recovery at the vehicle's request |
| 6. Operator station to task manager | A task that waits for the operator expires at its deadline (6). An accepted task does not start until the manager hears the station again, directly or through the vehicle (11). An active task goes on, and the operator can still take direct control of the vehicle. A crew that launches without the manager holds its launch (4) | Nothing reaches the station | The station asks for the status of all open tasks (step 2) |
| All links of a unit | The vehicle's lost-link action, and recovery to its dock or an alternate | Nothing until a link returns | Reconciliation as above |

With a lost-link action that holds or continues, the task goes on and ends as the end table gives (4).

`TASK_MANAGER_INFO` reports the flight stack's lost-link action (`link_loss_action`, `link_loss_timeout`), so that a requester knows what the vehicle does when its command and control link drops. A manager that cannot confirm that a lost-link action is configured reports `TASK_READINESS_FLAGS_CONFIGURATION`: PX4 and ArduPilot ship with none. No link failure or recovery launches a vehicle.

## 11. The operator and the flight stack stay in charge

Figure 19 shows who steers a vehicle during its task.

<p align="center">
  <img src="0023-tasking-protocol/takeover.png" alt="The task manager steers only until the operator takes over or a failsafe acts, and after a takeover it does not take control back on its own">
</p>

<p align="center"><em>Figure 19. The plug in the vehicle's socket shows who steers, and in a failsafe the socket is empty. The task manager does not take control back on its own, and a takeover alone does not end the task.</em></p>

- The operator can take direct control at any time, by changing mode, steering manually or sending commands. The manager then stops steering, and sets `TASK_STATUS_FLAGS_OPERATOR_CONTROL`. It does not take control back on its own. The task stays active until the operator ends it with `MAV_CMD_TASK_CANCEL` or lands the vehicle. The requester, the end of its time on scene or a failsafe can end it too.
- **How the manager notices.** It watches the control status, the vehicle's mode and the vehicle's target (`POSITION_TARGET_GLOBAL_INT`). The mode is in `CURRENT_MODE.intended_custom_mode`, or in `HEARTBEAT` with ArduPilot, which sends no `CURRENT_MODE` (December 2026). An operator who pauses or moves a vehicle under `MAV_CMD_DO_REPOSITION` can change only the target. A target that the manager did not set is therefore a takeover.
- **Right before the start, and before a vehicle at rest leaves a stop (3),** the manager checks the unit again (5, step 4). It lets no vehicle go while a blocker other than the task itself remains.
  - The operator station must be connected to the vehicle, and the manager must still hear that station, directly or through the vehicle (`CONTROL_STATUS.gcs_main` counts). ArduPilot takes no lost-link action for a ground station that it has not heard since power-on ([guide](https://ardupilot.org/copter/docs/gcs-failsafe.html)).
  - Before the start, the manager ends the task with the blocker's reason (4) once it knows that the blocker will not clear in time.
  - At a stop, `TASK_READINESS_FLAGS_TIME` holds no vehicle back. When a vehicle at rest cannot leave the stop within a configured time, heard or not, the task ends there with the matching reason. One that the manager has let go, and has not heard since, counts as having left.
- A flight stack failsafe (low battery, geofence, link loss) overrides the task. The manager reports the phase that matches what the vehicle does, with the reason (`TASK_REASON_ENERGY`, `TASK_REASON_LINK`, `TASK_REASON_FAILSAFE`). A lost-link action that holds or continues gives none (10). A terminal state follows once the vehicle is settled (4).
- **While a failsafe acts,** the manager does not steer the vehicle for the task. PX4 and ArduPilot take any command that changes the mode for the operator's, and give up the failsafe's action ([PX4](https://docs.px4.io/main/en/config/safety.html), [ArduPilot](https://ardupilot.org/copter/docs/failsafe-battery.html)). The manager may only divert a returning vehicle to another recovery site, or return one that the failsafe merely holds.
- **A late command must not undo a failsafe or a takeover.** Once it steers, the manager sends `MAV_CMD_DO_REPOSITION` without `MAV_DO_REPOSITION_FLAGS_CHANGE_MODE`. PX4 and ArduPilot then refuse the command when the mode has changed meanwhile ([PX4-Autopilot#27563](https://github.com/PX4/PX4-Autopilot/pull/27563)). They accept it when the mode is still the same, for example when the operator has only paused the vehicle. So every steering command goes only over a link that cannot deliver it late (8).
- A manager never disables a flight stack safety function, never switches off anti-collision lights, and never commands flight termination (`MAV_CMD_DO_FLIGHTTERMINATION`).
- Losing a link moves no authority: when the operator station cannot be reached, neither the requester nor the manager gains it.

## 12. Launch readiness

A requester decides which unit to send before any task exists. For each unit, it needs a current answer to these questions:

- Can you take a task now, and if not, why not?
- How soon would you launch?
- How far can you go, and for how long?

`TASK_MANAGER_STATUS` gives that answer; `TASK_MANAGER_INFO` describes the manager.

Figure 20 shows what a requester sees of its units.

<p align="center">
  <img src="0023-tasking-protocol/readiness.png" alt="A requester sees which of its units can take a new task now, how soon, and why the others cannot">
</p>

<p align="center"><em>Figure 20. Four units and a fleet as their requester sees them when a new task comes in, here to check a power line tower. TASK_MANAGER_STATUS answers the requester's questions about each unit or fleet, and one that has gone silent for longer than its validity counts as unknown.</em></p>

```xml
<message id="523" name="TASK_MANAGER_INFO">
  <wip since="2026-12"/>
  <!-- This message is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Static information about a task manager. Sent on request (MAV_CMD_REQUEST_MESSAGE), and broadcast when its content changes.</description>
  <field type="uint32_t" name="capabilities" enum="TASK_MANAGER_CAP_FLAGS">Parts of the protocol that the manager supports.</field>
  <field type="uint32_t" name="supported_features" enum="TASK_FEATURE_FLAGS">Optional TASK_REQUEST fields and flags that the manager applies.</field>
  <field type="uint32_t" name="record_retention" units="s">Minimum time the manager keeps the record of a task after it ended.</field>
  <field type="uint16_t" name="link_loss_timeout" units="s" invalid="UINT16_MAX">Time without the command and control link after which the vehicle takes its lost-link action. UINT16_MAX: unknown.</field>
  <field type="uint16_t" name="vehicle_caps" enum="TASK_VEHICLE_CAP_FLAGS">Capabilities that at least one of the manager's vehicles has.</field>
  <field type="uint8_t" name="link_loss_action" enum="TASK_LINK_LOSS_ACTION">What the vehicle does when the command and control link is lost.</field>
</message>
<message id="524" name="TASK_MANAGER_STATUS">
  <wip since="2026-12"/>
  <!-- This message is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Launch readiness and current commitment of a task manager. Broadcast at 0.2 Hz to 1 Hz, and at once when readiness, blockers, warnings, vehicle_ready, the active task, pending_tasks or record_horizon_usec change.</description>
  <field type="uint64_t" name="time_unix_usec" units="us" invalid="0">Timestamp (UNIX Epoch time). 0: no valid UTC time.</field>
  <field type="uint64_t" name="record_horizon_usec" units="us" invalid="0">UNIX Epoch time since which the manager holds a record of every request it received. 0: unknown.</field>
  <field type="uint32_t" name="blockers" enum="TASK_READINESS_FLAGS">Known conditions that prevent launching a new task.</field>
  <field type="uint32_t" name="warnings" enum="TASK_READINESS_FLAGS">Known conditions that degrade a new task without preventing it.</field>
  <field type="uint32_t" name="active_task_id" invalid="0">ID of the task that holds the unit (accepted or active). 0: none, and for a manager of several vehicles.</field>
  <field type="uint16_t" name="time_to_launch" units="s" invalid="UINT16_MAX">Expected time from accepting a task to launch (for an aircraft, takeoff). UINT16_MAX: unknown.</field>
  <field type="uint16_t" name="time_until_ready" units="s" invalid="UINT16_MAX">Expected time until the unit is ready, when it is not (for example charging). UINT16_MAX: unknown or not applicable.</field>
  <field type="uint16_t" name="endurance" units="s" invalid="UINT16_MAX">Expected operating time (for an aircraft, flight time) for a new task, keeping the energy reserve. UINT16_MAX: unknown.</field>
  <field type="uint16_t" name="service_radius" units="dam" invalid="0">Distance from the launch site within which a new task can be served and returned from, keeping the energy reserve. 0: unknown.</field>
  <field type="uint16_t" name="cruise_speed" units="cm/s" invalid="0">Typical ground speed in transit. 0: unknown.</field>
  <field type="uint16_t" name="validity" units="s" invalid="0">Time after time_unix_usec for which this status may be relied on if no newer one arrives. 0: not stated.</field>
  <field type="uint8_t" name="readiness" enum="TASK_READINESS">Readiness to launch a new task.</field>
  <field type="uint8_t" name="vehicle_total" invalid="0">Number of vehicles the manager serves. 0: unknown.</field>
  <field type="uint8_t" name="vehicle_ready" invalid="UINT8_MAX">Number of vehicles that could launch a new task now. UINT8_MAX: unknown.</field>
  <field type="uint8_t" name="active_task_requester_system_id" invalid="0">System ID of the requester of the active task. 0: none.</field>
  <field type="uint8_t" name="active_task_requester_component_id" invalid="0">Component ID of the requester of the active task. 0: none.</field>
  <field type="uint8_t" name="vehicle_system_id" invalid="0">System ID of the vehicle that would launch next, or that carries out the active task. 0: none or unknown.</field>
  <field type="uint8_t" name="vehicle_type" enum="MAV_TYPE" invalid="MAV_TYPE_GENERIC">Type of that vehicle. MAV_TYPE_GENERIC: unknown.</field>
  <field type="uint8_t" name="dock_system_id" invalid="0">System ID of the dock that the vehicle launches from. 0: none or unknown.</field>
  <field type="uint8_t" name="pending_tasks">Number of tasks that wait for confirmation or for their group, plus accepted tasks that have not started, active_task_id excluded.</field>
</message>
```

```xml
<enum name="TASK_READINESS">
  <wip since="2026-12"/>
  <!-- This enum is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Whether a task manager can accept and launch a new task now (TASK_MANAGER_STATUS.readiness). A value that the receiver does not know means not ready.</description>
  <entry value="0" name="TASK_READINESS_UNKNOWN">
    <description>Not assessed or not known. Treat as not ready.</description>
  </entry>
  <entry value="1" name="TASK_READINESS_READY">
    <description>No known blocker: a task for one vehicle, of a supported type and within range, would be accepted, or presented to the operator, and launched.</description>
  </entry>
  <entry value="2" name="TASK_READINESS_NOT_READY">
    <description>At least one blocker (TASK_MANAGER_STATUS.blockers).</description>
  </entry>
</enum>
<enum name="TASK_READINESS_FLAGS" bitmask="true">
  <wip since="2026-12"/>
  <!-- This enum is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Known conditions that prevent (TASK_MANAGER_STATUS.blockers) or degrade (TASK_MANAGER_STATUS.warnings) the launch of a new task.</description>
  <entry value="1" name="TASK_READINESS_FLAGS_VEHICLE">
    <description>Vehicle health or arming checks are failing (details in the flight stack's own report).</description>
  </entry>
  <entry value="2" name="TASK_READINESS_FLAGS_NO_VEHICLE">
    <description>No vehicle is available to the unit (for example none at its launch site).</description>
  </entry>
  <entry value="4" name="TASK_READINESS_FLAGS_ENERGY">
    <description>Battery charge, temperature or health insufficient.</description>
  </entry>
  <entry value="8" name="TASK_READINESS_FLAGS_DOCK">
    <description>Dock fault, or dock not able to launch (details in DOCK_STATUS).</description>
  </entry>
  <entry value="16" name="TASK_READINESS_FLAGS_WEATHER">
    <description>Weather outside the operating limits of the unit or its dock.</description>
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
    <description>No operator available or in control.</description>
  </entry>
  <entry value="1024" name="TASK_READINESS_FLAGS_MAINTENANCE">
    <description>Out of service for maintenance.</description>
  </entry>
  <entry value="2048" name="TASK_READINESS_FLAGS_BUSY">
    <description>Committed to a task, recovering from one, or used by its operator without a task.</description>
  </entry>
  <entry value="4096" name="TASK_READINESS_FLAGS_RECOVERY_SITE">
    <description>No usable recovery site (dock, landing site or alternate). As a warning: the vehicle recovers at an alternate.</description>
  </entry>
  <entry value="8192" name="TASK_READINESS_FLAGS_CONFIGURATION">
    <description>Required configuration missing (for example lost-link behavior, geofence, operating area or authority over the vehicle).</description>
  </entry>
  <entry value="16384" name="TASK_READINESS_FLAGS_TIME">
    <description>UTC time not known well enough to enforce start deadlines.</description>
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
  <description>Parts of the tasking protocol that a task manager supports (TASK_MANAGER_INFO.capabilities).</description>
  <entry value="1" name="TASK_MANAGER_CAP_FLAGS_OBSERVE_POINT">
    <description>Supports TASK_TYPE_OBSERVE_POINT.</description>
  </entry>
  <entry value="2" name="TASK_MANAGER_CAP_FLAGS_OBSERVE_AREA">
    <description>Supports TASK_TYPE_OBSERVE_AREA.</description>
  </entry>
  <entry value="4" name="TASK_MANAGER_CAP_FLAGS_CONFIRMATION">
    <description>Asks the operator to confirm tasks (MAV_CMD_TASK_RESPOND).</description>
  </entry>
  <entry value="8" name="TASK_MANAGER_CAP_FLAGS_AUTO_ACCEPT">
    <description>Can accept tasks without the operator's confirmation.</description>
  </entry>
  <entry value="16" name="TASK_MANAGER_CAP_FLAGS_UPDATES">
    <description>Accepts updates (TASK_REQUEST with a higher revision).</description>
  </entry>
  <entry value="32" name="TASK_MANAGER_CAP_FLAGS_PREEMPT">
    <description>Supports TASK_REQUEST_FLAGS_PREEMPT.</description>
  </entry>
  <entry value="64" name="TASK_MANAGER_CAP_FLAGS_PERSISTENT_RECORDS">
    <description>All task records survive a restart of the manager.</description>
  </entry>
  <entry value="128" name="TASK_MANAGER_CAP_FLAGS_FLEET">
    <description>Serves more than one vehicle and assigns them to tasks.</description>
  </entry>
  <entry value="256" name="TASK_MANAGER_CAP_FLAGS_ESTIMATES">
    <description>Sends TASK_ESTIMATE on request.</description>
  </entry>
  <entry value="512" name="TASK_MANAGER_CAP_FLAGS_MISSION_PLANS">
    <description>Carries out tasks as mission plans on the vehicle and reports them in TASK_STATUS.plan_id.</description>
  </entry>
  <entry value="1024" name="TASK_MANAGER_CAP_FLAGS_STORED_PLAN">
    <description>Supports TASK_TYPE_STORED_PLAN.</description>
  </entry>
</enum>
<enum name="TASK_LINK_LOSS_ACTION">
  <wip since="2026-12"/>
  <!-- This enum is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>What the vehicle does when its command and control link is lost for longer than TASK_MANAGER_INFO.link_loss_timeout, as configured in the flight stack.</description>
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
    <description>Land, or stop, at the current location or the nearest safe place.</description>
  </entry>
  <entry value="5" name="TASK_LINK_LOSS_ACTION_NONE">
    <description>No lost-link action is configured: the vehicle continues in its current mode.</description>
  </entry>
  <entry value="6" name="TASK_LINK_LOSS_ACTION_TERMINATE">
    <description>Flight termination.</description>
  </entry>
</enum>
```

Semantics:

- **Blockers and warnings.** A condition the unit will not launch with is a blocker, whether the vehicle, a dock or the manager's policy enforces it. A condition the operator may accept (wind near the limit, a degraded video link) is a warning. The manager's configuration gives each condition its class, because vendors differ in what they enforce and what they leave to the operator.
- **Ready means no known blocker.** `TASK_READINESS_READY` is reported only when the manager has assessed every input and found no blocker. An assessment it could not make is not ready (`TASK_READINESS_UNKNOWN`). A crew that keeps its vehicle switched off can make one beforehand, and section 19 says what replaces one in a dock. Other MAVLink messages report known problems in the same way, for example with `MAV_BATTERY_STATUS_FLAGS_NOT_READY_TO_USE` ([mavlink/rfcs#19](https://github.com/mavlink/rfcs/pull/19)).
- **Busy until recovered.** A unit with an accepted or active task, or one still returning, landing or securing after a task, reports `TASK_READINESS_FLAGS_BUSY` in `blockers`. So does a unit whose operator uses the vehicle without a task. A vehicle under way that its operator has left to the manager for its next task is not busy. After a task, the unit becomes available again only when its vehicle is secured in its dock. Without a dock, it must be at rest at its recovery site. Its readiness is then reassessed.
- **Not ready without an operator.** An operator counts as absent (`TASK_READINESS_FLAGS_OPERATOR`) while their station is silent, also through the vehicle, where the manager normally hears it directly. So does one who does not answer a request, until they report back, but this holds back no task that they have accepted.
- **Not ready after a failure.** A unit that failed to launch reports the matching blocker until the failed check passes or a person clears it. Otherwise the next request would fail there in the same way. When the manager does not know why the launch failed, only a person clears it, also after a restart.
- **Quantities.** `time_to_launch` (from acceptance to launch, 0 for a vehicle already under way), `endurance` and `service_radius` (keeping the energy reserve), `cruise_speed` and `time_until_ready` let a requester compare units. `vehicle_type` says what kind of vehicle the unit would send.
- **Detail stays where it is.** The flight stack's own checks stay authoritative for arming, and `DOCK_STATUS` has the detail of a dock. Readiness adds what neither covers: airspace, the operator, the weather limits of the operation and the unit's commitment. A flag names a class of condition. A manager that wants to say more sends an event of its own with the cause.
- **Freshness.** The status is broadcast at 0.2 Hz to 1 Hz, and at once on a change of the fields that its definition names. Section 17 has the rules for limited links.
- **Validity.** The status says how long it may be relied on (`validity`). The manager sets that time to at least three of its current send intervals on the link. A receiver counts it from `time_unix_usec`, or from arrival when that is 0. When it has passed without a newer status, the receiver treats the unit's readiness as unknown. If `validity` is 0, the receiver assumes 15 s.

A manager of one vehicle reports `vehicle_total` 1, `vehicle_ready` 1 or 0, and its own vehicle in `vehicle_system_id` and `vehicle_type`. Section 13.2 says what a manager of several vehicles reports.

Readiness does not authorize a launch.

## 13. Task planning and execution

A task states a goal and its constraints. The task manager decides how to achieve it, and how it plans stays inside the manager. The protocol carries the parts of planning that other systems rely on:

| Planning step | In the protocol |
|---|---|
| Goal and constraints | `TASK_REQUEST` (3) |
| Feasibility before a commitment | `TASK_ESTIMATE` for a location or a stored plan; `TASK_MANAGER_STATUS` for the unit |
| Commitment | Acceptance, or a decline with its reason |
| The plan | `TASK_STATUS.plan_id`: the mission plan on each vehicle, which any ground station can download with the mission protocol |
| Monitoring | Phase, flags, `eta` and `remaining_time` of each vehicle; the vehicle's own `MISSION_CURRENT`, `CURRENT_MODE`, `POSITION_TARGET_GLOBAL_INT` and `ORBIT_EXECUTION_STATUS` |
| Replanning | A new `plan_id`, a new `eta` and a "task replanned" event |
| Explanation | Decline and end reasons (`TASK_REASON`), readiness blockers and warnings, events |

**Limits come first.** Before anything in the request, a manager's plans keep:

- the flight stack's safety functions, limits, geofences and failsafes;
- the operator's decisions and direct control;
- the limits of the operating authorization configured in the manager (area, altitudes, weather minima, airspace, crew);
- the separation between its own vehicles, if it has several (13.6); and
- the energy needed to reach a recovery site and an alternate.

A request never relaxes any of them. When a plan cannot meet a constraint of the request, the manager declines the request (or, for an update, does not apply it).

**Replanning.** A manager replans when the request is updated or preempted, and when the recovery dock cannot become ready. It also replans when conditions change (wind, airspace restrictions, traffic, a better location for the target). A new plan keeps the same limits. A manager that finds no plan for the rest of a task returns the vehicle and ends the task with the reason.

A manager that carries out tasks as mission plans (`TASK_MANAGER_CAP_FLAGS_MISSION_PLANS`) uploads each new plan to the vehicle. `plan_id` then changes, and the vehicle's `MISSION_CURRENT` shows progress through the plan. A manager that steers with commands (for example `MAV_CMD_DO_REPOSITION` and `MAV_CMD_DO_ORBIT`) reports `plan_id` 0, and the vehicle's own status shows where it is going. `plan_id` is not `stored_plan_id`, which names a plan at the manager.

PX4 flies the old plan until the new one is complete, while ArduPilot replaces a running plan item by item ([source](https://github.com/ArduPilot/ardupilot/blob/master/libraries/GCS_MAVLink/MissionItemProtocol.cpp)). The manager therefore takes such a vehicle out of the mission before the upload, and starts the new plan once the upload is acknowledged.

Subsections 13.1 to 13.5 are optional parts, each announced by the manager (see What an implementation needs).

### 13.1 Estimates

Before choosing a unit, a requester can ask any number of managers for an estimate of a task. `TASK_ESTIMATE` says whether the task is feasible now and why not. It also gives the distance, the time to arrive including the launch, and how long the vehicle could stay on scene.

Figure 21 shows a requester that asks three managers about one crack in the snow.

<p align="center">
  <img src="0023-tasking-protocol/estimate.png" alt="Before it chooses, a requester can ask several task managers how soon a vehicle could be there and how long it could stay; asking reserves nothing">
</p>

<p align="center"><em>Figure 21. The drone at the hut is the nearest, but it cannot launch in the wind; the aircraft farthest away would be there first and could stay longest. Nothing has moved, because only an accepted TASK_REQUEST commits a unit; the numbers are examples, and enum prefixes are omitted.</em></p>

```xml
<message id="527" name="TASK_ESTIMATE">
  <wip since="2026-12"/>
  <!-- This message is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Estimate of whether, and how soon, a task manager could carry out a task. It reserves nothing. MAV_CMD_REQUEST_MESSAGE requests it: param2 task type, param3 target radius (m) or stored plan ID, param4 required vehicle capabilities, param5 and param6 latitude and longitude of the target.</description>
  <field type="uint64_t" name="time_unix_usec" units="us" invalid="0">Timestamp (UNIX Epoch time). 0: no valid UTC time.</field>
  <field type="int32_t" name="latitude" units="degE7" invalid="INT32_MAX">Latitude of the target (WGS84), as requested. INT32_MAX: no target.</field>
  <field type="int32_t" name="longitude" units="degE7" invalid="INT32_MAX">Longitude of the target (WGS84), as requested. INT32_MAX: no target.</field>
  <field type="uint32_t" name="stored_plan_id" invalid="0">TASK_TYPE_STORED_PLAN: the plan, as requested. 0: none.</field>
  <field type="uint32_t" name="blockers" enum="TASK_READINESS_FLAGS">Conditions that prevent the task now.</field>
  <field type="uint32_t" name="warnings" enum="TASK_READINESS_FLAGS">Conditions that degrade the task without preventing it.</field>
  <field type="uint32_t" name="distance" units="m" invalid="UINT32_MAX">Distance from the vehicle, or from its launch site, to the target or to the start of the stored plan. UINT32_MAX: unknown.</field>
  <field type="uint16_t" name="eta" units="s" invalid="UINT16_MAX">Estimated time from acceptance to arrival on scene, the time to launch included. UINT16_MAX: unknown.</field>
  <field type="uint16_t" name="on_scene_time" units="s" invalid="UINT16_MAX">Estimated time that the vehicle could stay on scene, keeping its energy reserve; for a stored plan, at most the time that the plan takes. UINT16_MAX: unknown.</field>
  <field type="uint8_t" name="task_type" enum="TASK_TYPE">Task type, as requested.</field>
  <field type="uint8_t" name="result" enum="TASK_ESTIMATE_RESULT">Whether the task is feasible now.</field>
  <field type="uint8_t" name="reason" enum="TASK_REASON">Main reason when it is not feasible.</field>
  <field type="uint8_t" name="vehicle_system_id" invalid="0">System ID of the vehicle that the manager would use. 0: not known.</field>
  <field type="uint8_t" name="vehicle_type" enum="MAV_TYPE" invalid="MAV_TYPE_GENERIC">Type of that vehicle. MAV_TYPE_GENERIC: unknown.</field>
  <field type="uint8_t" name="vehicle_available" invalid="UINT8_MAX">Number of vehicles that the manager could commit to the task now. UINT8_MAX: unknown.</field>
</message>
<enum name="TASK_ESTIMATE_RESULT">
  <wip since="2026-12"/>
  <!-- This enum is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Whether a task manager could carry out a task now (TASK_ESTIMATE.result).</description>
  <entry value="0" name="TASK_ESTIMATE_RESULT_UNKNOWN">
    <description>Not assessed or not known. Treat as not feasible.</description>
  </entry>
  <entry value="1" name="TASK_ESTIMATE_RESULT_FEASIBLE">
    <description>The manager would accept and could carry out the task now, within the stated estimates.</description>
  </entry>
  <entry value="2" name="TASK_ESTIMATE_RESULT_NOT_FEASIBLE">
    <description>The manager would decline the task now (see reason and blockers).</description>
  </entry>
</enum>
```

It is requested with `MAV_CMD_REQUEST_MESSAGE`:

| Param | Content | Without one |
|---|---|---|
| 2 | Task type | |
| 3 | Target radius in meters for an area, or the number of the stored plan | `NaN` or 0 |
| 4 | Capabilities that the task will require (`TASK_VEHICLE_CAP_FLAGS` as a number) | 0 |
| 5 and 6 | Latitude and longitude of the target: degE7 in a `COMMAND_INT` with frame `MAV_FRAME_GLOBAL`, degrees in a `COMMAND_LONG` | `INT32_MAX` in a `COMMAND_INT`, `NaN` in a `COMMAND_LONG` |

The reply repeats the target or the stored plan, so that the requester can match it to its request. It does not repeat the radius and the capabilities, so a requester has one request for an estimate open at a manager at a time. The target is given as the manager decoded it (from a `COMMAND_LONG`, rounded to the nearest degE7).

An estimate reserves nothing and commits to nothing. Only an accepted `TASK_REQUEST` commits a unit. The manager sends an estimate only on the link that asked, because it names the target (20.2).

An estimate counts only vehicles that have the capabilities in param 4. A capability that the manager does not know gives `TASK_ESTIMATE_RESULT_NOT_FEASIBLE` with `TASK_REASON_UNSUPPORTED`. When the task is not feasible for another cause, the estimate gives the main reason, chosen as for a declined request (5).

An estimate reports the type of the vehicle it is for (`vehicle_type`). A manager of several vehicles gives the distance, arrival time, time on scene and type of the vehicle that would arrive first. It also gives `vehicle_available`, the number of vehicles the manager could commit to the task now.

### 13.2 A manager with several vehicles

A manager that serves several vehicles is a **fleet manager**, wherever it runs (`TASK_MANAGER_CAP_FLAGS_FLEET`). Examples are the vehicles of one crew, of a site or of a provider. A dock that holds several vehicles has one manager for all of them.

It holds one accepted or active task for each vehicle, so several tasks can run at once. When it accepts a task, it declines other pending tasks for the same vehicle with `TASK_REASON_BUSY`, unless it can serve them with another. The operator of a task is that of the vehicle that carries it out. While no vehicle is assigned, the manager uses its configured operator stations.

**Readiness.** The fleet manager reports for its fleet. `vehicle_total` is the number of vehicles it serves, and `vehicle_ready` the number that could launch a new task now.

- A vehicle counts as ready only with everything it needs to launch. That includes its launch site or dock, and an operator who may take charge of one more vehicle. The operating authorization says how many one operator may have under way. A vehicle that the manager keeps for a relief (13.4) does not count.
- Readiness is `TASK_READINESS_READY` while at least one vehicle is ready. A blocker is set only when it holds back every vehicle (for example weather at the only site, or every vehicle busy). A condition that holds back some vehicles shows as a lower `vehicle_ready`. When no vehicle is ready and no condition holds back all of them, the manager sets every blocker that holds one back, for example busy and operator.
- `vehicle_system_id`, `vehicle_type` and `dock_system_id` give the vehicle, its type and the dock that the manager would use next. They are 0 if the manager will choose at acceptance. A fleet whose vehicles are all of one type still reports that type, and a mixed fleet that has not chosen reports `MAV_TYPE_GENERIC`.
- The quantities describe that vehicle. When the manager has not chosen, they describe the ready vehicle with the shortest `time_to_launch`, with `service_radius` measured from that vehicle's launch site. `time_until_ready` is that of the first vehicle to become ready.
- The active task fields stay at 0. `pending_tasks` therefore includes every accepted task that has not started.
- `TASK_MANAGER_INFO.vehicle_caps` lists each capability that at least one vehicle offers, not necessarily the same one. So a request that requires several capabilities may still be declined.
- `link_loss_action` is the action common to all vehicles, or `TASK_LINK_LOSS_ACTION_UNKNOWN` if they differ. `link_loss_timeout` is the longest of them, or `UINT16_MAX` if it is not known for each.

**Allocation.** The requester chooses between managers. Within a fleet, the manager chooses the vehicle, because it knows the readiness, energy, position and dock bay of each. It reports each vehicle it assigned, and never assigns one that is withheld from service, for example for maintenance.

The manager aims to have the scene in view as early as possible within the request's constraints. If the vehicle fails its launch checks, the manager may assign another before the deadline (13.3). Once a vehicle has, or may have, reached the start of a stored plan, no other takes the plan over.

`launch_system_ids` limits the manager's choice, for example to keep the vehicles of other areas available, and does not choose the vehicle. A requester that needs a wider choice than four docks lists none. A vehicle already under way counts as launched from the dock it left. A required capability that no vehicle of the fleet has is declined with `TASK_REASON_UNSUPPORTED`. One that none of them can offer now is declined with `TASK_REASON_BUSY` or the blocker that applies.

**Mixed fleets.** A fleet may mix all kinds of vehicles, also within one task and in a relief. The manager assigns those whose type and equipment suit the task, for example with speed and endurance for a distant scene.

### 13.3 Several vehicles for one task

One task can need several vehicles at the same time, for example to watch a fire from two sides. The request then sets `vehicle_min` or `vehicle_max` above 1. A task with continuous coverage (13.4) counts as one too, because its vehicles rotate. Figure 22 shows such a task.

<p align="center">
  <img src="0023-tasking-protocol/fleet.png" alt="One task manager has two aircraft watch a wildfire from two sides, and sends a third to relieve one of them">
</p>

<p align="center"><em>Figure 22. One task for two aircraft, with continuous coverage for two hours (13.3, 13.4). The task manager chooses and places the aircraft, each has a report of its own, and B leaves only when C reports on scene with the fire in view.</em></p>

**The request.** `vehicle_min` is the fewest vehicles that the task needs at the same time. `vehicle_max` is the most that the manager may use (0: as many as `vehicle_min`). Wherever vehicles are counted against `vehicle_min`, 0 counts as 1. Altitude, standoff, required capabilities and recovery dock hold for every vehicle of the task. With `recovery_system_id` 0, the manager chooses a dock for each vehicle (19).

A request with `vehicle_min` above 1 lists `TASK_FEATURE_FLAGS_VEHICLE_COUNT` in `required_features`.

**Assignments.** An **assignment** is one period in which a vehicle is proposed for or assigned to a task. Every assignment has its own `TASK_STATUS` report. `vehicle_index` numbers them from 0, in the order the manager makes them, and a number is never reused within the task. A relief is a new assignment, and so is a vehicle that comes back to the task later. Every proposal to an operator counts as one, also one that the operator declines.

`vehicle_count` is the number of assignments the task has had, ended ones included, so a receiver knows how many reports exist. Before any vehicle is assigned, the task has a single report with `vehicle_index` 0, which the first assignment takes over.

**Two kinds of field.** Decisions belong to the task, and observations to each of its vehicles.

- The task's fields are the same in every report. They are the key, `task_type`, the target (`latitude`, `longitude`, `target_radius`), `stored_plan_id`, `priority`, `state`, `reason`, `revision`, `fingerprint`, `reference`, `group_id`, `sequence`, `vehicle_count` and the task flags. The task flags are `TASK_STATUS_FLAGS_CONDITIONAL`, `TASK_STATUS_FLAGS_UPDATABLE`, `TASK_STATUS_FLAGS_RECORDED_UNKNOWN`, `TASK_STATUS_FLAGS_BELOW_MINIMUM` and `TASK_STATUS_FLAGS_COVERAGE_GAP`.
- The vehicle's fields are `phase`, the other flags, `eta`, `remaining_time`, `plan_id`, `vehicle_system_id`, `vehicle_type`, `launch_system_id` and `vehicle_reason`. `vehicle_reason` says why that vehicle no longer serves the task while the task continues.

**Serving.** A vehicle **serves** a task from its assignment until it starts to return or its assignment ends. Where its operator must confirm it, it serves from that operator's acceptance. A vehicle that waits for its operator does not serve the task, and does not count toward `vehicle_min`. A vehicle under its operator's direct control keeps serving. The manager does not steer it, and sends another in its place only as a relief (13.4). It keeps steering the others.

**End of an assignment.** An assignment ends when the manager no longer uses its vehicle for the task and the vehicle is settled (4). Its last report sets `TASK_STATUS_FLAGS_ASSIGNMENT_ENDED`. It never changes again, except in the task's fields and in `TASK_STATUS_FLAGS_OPERATOR_CONTROL`, which a terminal report sets for the whole task (below). A vehicle that starts to return no longer serves the task, but its report stays periodic until the vehicle is settled.

**Checks on a request.** In addition to section 5, the manager declines with `TASK_REASON_INVALID` a request with `vehicle_max` other than 0 below `vehicle_min`. It does the same for a stored plan with `vehicle_min` or `vehicle_max` above 1, because one vehicle carries out a plan. Work that needs several vehicles is several plans, with one task each, which can form a group (13.5).

The manager declines with `TASK_REASON_UNSUPPORTED` a request that it could never serve:

- it serves fewer than `vehicle_min` vehicles that have the capabilities in `required_vehicle_caps` and may launch from the docks in `launch_system_ids`;
- a named recovery dock cannot receive every vehicle of the task.

It declines with `TASK_REASON_BUSY` when the vehicles the task needs are committed to other tasks, or in use by their operators without a task. It declines with `TASK_REASON_DEADLINE` when fewer than `vehicle_min` vehicles can launch, or start when already under way, before the deadline. Vehicles that launch one at a time from a shared launch site count only if their turn comes in time.

**Acceptance and start.** The task is `MAV_TASK_STATE_ACCEPTED` once the manager has assigned at least `vehicle_min` vehicles. It commits only vehicles that can start before the deadline, and proposes no more than `vehicle_max`.

The manager stores each assignment durably before it starts the vehicle (5, step 6). For each assignment, it also stores the start of the vehicle and the reason that ends it. Before launch it may replace one by ending that assignment and making another. The task is `MAV_TASK_STATE_ACTIVE` from the start of its first vehicle, and it has reached the scene once any of its vehicles has.

**Second starts and crews.** The rules of section 4 on a second start, and for a crew that launches without the manager, hold for each assignment. Where they end the task of a single vehicle, they end the assignment here. A new assignment allows a new launch, if the vehicle is ready (12). The report on which a crew launches must also show `vehicle_reason` `TASK_REASON_NONE`, and no `TASK_STATUS_FLAGS_AWAITING_CONFIRMATION`.

**Deadline.** No vehicle starts for the task after the deadline, except for a relief (13.4). Vehicles from one site start one after another, so a request for several needs a later deadline. A vehicle that cannot start in time ends its assignment with `vehicle_reason` `TASK_REASON_DEADLINE`, also while the task waits for its operators.

Only before the deadline does the manager add vehicles up to `vehicle_max`, or send one in place of a vehicle that left. If fewer than `vehicle_min` can start in time, it starts those it can, and the task is below its minimum. The task expires only if none started.

**A vehicle that leaves** while the task continues does not end it. Its own report gives `TASK_PHASE_RETURNING` and its reason in `vehicle_reason` (for example `TASK_REASON_ENERGY`, `TASK_REASON_LINK` or `TASK_REASON_FAILSAFE`). The same holds for a vehicle that cannot be recovered, that fails its launch checks, or whose dock cannot be reached.

The manager sends another in its place when it can. For that, a vehicle that meets the request must be ready, or become ready in time to arrive before the one it replaces must leave. It replaces a vehicle that failed to launch only once that vehicle is settled (4), because both could launch otherwise.

**Below the minimum.** Fewer vehicles than `vehicle_min` can serve the task while the manager has none to send. It then sets `TASK_STATUS_FLAGS_BELOW_MINIMUM` in every report of the task. The flag clears when enough vehicles serve the task again, or when the task is ending (released, cancelled, preempted or its time on scene elapsed). The manager keeps serving the task with the others.

**End of the task.** The end table (4) applies to the task as a whole. The task is terminal when each of its vehicles is settled. The terminal report sets `TASK_STATUS_FLAGS_OPERATOR_CONTROL` when any vehicle of the task is still under its operator's direct control.

When the last vehicle serving the task leaves, and the manager has none to send in its place, the task ends. It ends as the table gives for that vehicle's reason, for example `MAV_TASK_STATE_COMPLETED` with `TASK_REASON_ENERGY` after the scene. A vehicle lost after that shows it in its own `vehicle_reason`, and the task's state and reason stay.

Before any launch, the task fails (with the last vehicle's reason) when none of its vehicles remains and none can be sent before the deadline. It expires when the deadline passes first.

**Confirmation.** Confirmation is per vehicle, because the vehicles of one task can have different operators.

- The manager presents the task with a report for each vehicle it proposes. `TASK_STATUS_FLAGS_AWAITING_CONFIRMATION` is set in that report until the vehicle's operator answers, also after the task is accepted. A task that waits before any vehicle is assigned shows it by its state alone.
- Param 7 of `MAV_CMD_TASK_RESPOND` names the vehicle that a response covers. 0 covers every vehicle of the task under the responding operator's command, now and later. A response before any vehicle is assigned covers the vehicle that the manager later assigns under that operator's command. Vehicles under other operators need their own operators' answers.
- The task becomes `MAV_TASK_STATE_ACCEPTED` when at least `vehicle_min` vehicles have been accepted by their operators. A vehicle whose operator declines is not used, and is not proposed again for the same revision. Its assignment ends with the operator's reason in `vehicle_reason`, or `TASK_REASON_DECLINED_BY_OPERATOR` when the operator gives none. The manager may propose another.
- The task is declined when `vehicle_min` can no longer be reached. Its reason is the `vehicle_reason` of the last proposal that ended, for example the operator's reason, `TASK_REASON_DECLINED_BY_OPERATOR` or `TASK_REASON_DEADLINE`.
- An acceptance that names one vehicle covers that vehicle for the rest of the task, until another operator takes command of it (6). While a task needs confirmation, a vehicle added later launches only after its operator has accepted it. The operator does so with an earlier answer for param 7 = 0, or by answering the proposal.
- An update voids the acceptances given for an older revision of a task that is still pending, and each proposed vehicle waits again. In an accepted task, a vehicle still waiting for its operator is answered on the revision in force.
- A response for a vehicle that has never had an assignment in the task is refused with `MAV_RESULT_DENIED` and `TASK_COMMAND_ERROR_NOT_ASSIGNED`. The other refusals are those of section 6, for the vehicle that the response names.

**Ending it with several operators.** Each operator ends the task for the vehicles under their command. Those vehicles are not replaced. The task then ends when no vehicle serves it any more. An operator ends the whole task when no vehicle is assigned yet or every vehicle of the task is under their command.

An operator's cancellation or release is accepted and withdraws that operator's acceptance, even without a vehicle in the task. The manager then assigns no further vehicle under their command to the task unless they accept a new proposal. After a decline or a cancellation, that operator's acceptance counts only when param 7 names the vehicle. From then on, the manager asks that operator about no vehicle a second time for the same revision.

**Releasing one vehicle.** With param 5 set to the system ID of one of the task's vehicles, `MAV_CMD_TASK_CANCEL` releases that vehicle alone.

- The manager stops using it for the task and does not replace it, even for continuous coverage. It does not assign the released vehicle to the task again. If fewer vehicles are enough, the requester also lowers `vehicle_min`, which clears the flags for a shortfall.
- The vehicle returns if it is under way for the task. Its report ends with `vehicle_reason` `TASK_REASON_RELEASED` (when its operator releases it, the operator's reason or `TASK_REASON_CANCELLED_BY_OPERATOR`), also when its release ends the task.
- Releasing the last vehicle that serves the task ends the task, as a cancellation of the whole task does.
- A vehicle that has never had an assignment in the task is refused with `MAV_RESULT_DENIED` and `TASK_COMMAND_ERROR_NOT_ASSIGNED`, and one under another operator's command with `MAV_RESULT_NOT_IN_CONTROL`.
- A release of a vehicle that is already released, or whose assignment is ending or has ended, is accepted. It marks the vehicle as released for the rest of the task, so a delayed copy of the command has no further effect.
- `Only If Not Started` applies to the whole task only. Together with a vehicle, the command is refused with `MAV_RESULT_DENIED` and `TASK_COMMAND_ERROR_INVALID`.

**What counts toward `vehicle_max`.** Three kinds of vehicle no longer serve the task and still count. The manager adds no other in their stead until an update changes `vehicle_max`:

- a vehicle that was released alone;
- a vehicle that its operator took out of the task, whatever the reason;
- a vehicle that its operator landed under direct control (`TASK_REASON_CANCELLED_BY_OPERATOR`), unless its energy reserve was reached (`TASK_REASON_ENERGY`).

A relief that the manager had already assigned for such a vehicle is not recalled. It takes the vehicle's place, and counts toward `vehicle_max` in its stead.

**Updates.** An update (9.1) can change the number of vehicles and the launch docks. Vehicles that it adds still respect the start deadline. So after the deadline, an update that raises `vehicle_min` above the number of vehicles serving the task is not applied. The requester then adds a vehicle with a second task at the same manager, or with a new one that preempts this one (9.2).

Any other update is applied when at least `vehicle_min` of the vehicles can follow it, or all of them. One that cannot returns with its reason. An update that lowers `vehicle_max` below the number of vehicles serving the task returns the extra ones (`vehicle_reason` `TASK_REASON_RELEASED`).

**Reports.** The periodic rates (4) apply to each assignment that has not ended. If there is none, they apply to the task's report with the highest `vehicle_index`. Each further vehicle adds about 120 bytes per second.

- `sequence` is one counter for all reports of the task, and every report carries its current value. A change sends the report that changed. A change of the task's state, reason, revision, fingerprint, reference or task flags also sends the reports of every assignment that has not ended. When every assignment has ended, it sends the report with the highest `vehicle_index` instead. A change of `sequence` or `vehicle_count` alone sends no other report.
- After an assignment ends, its last report is repeated at 0.2 Hz for 10 s, unless a periodic rate still covers it. After that it is sent only on request or by the change rule above.
- The reply to a `TASK_REQUEST` is the report of every assignment that has not ended, in `vehicle_index` order. So is the answer to a request for the task's status. When none remains, it is the report with the highest `vehicle_index`. Param5 = `vehicle_index` + 1 asks for one report. An index without an assignment is refused with `MAV_RESULT_DENIED`.

**Rules for receivers.** Within one record, receivers order the reports of each assignment by `sequence`. They take the task's fields from the report with the highest one. A receiver whose last report of an assignment carries a lower sequence than the task's latest may have missed a change of that assignment. The assignment's next report, or a request (10), brings the receiver up to date. An ended assignment's last report is final for its vehicle. A receiver shows each phase for each vehicle, and shows `TASK_STATUS_FLAGS_BELOW_MINIMUM` to its user.

**Events.** Two events (14) announce these changes:

| Event | Arguments | Log level |
|---|---|---|
| Task below minimum | task ID, requester system, requester component, vehicles serving it (uint8) | Warning |
| Vehicle assignment ended | task ID, requester system, requester component, vehicle system, reason (`TASK_REASON`) | Notice |

### 13.4 Continuous coverage

With `TASK_REQUEST_FLAGS_CONTINUOUS` the manager keeps the scene in view without a gap. Before a vehicle must leave, for example to keep its energy reserve, the manager launches a relief. The leaving vehicle departs only after its relief reports `TASK_PHASE_ON_SCENE` with `TASK_STATUS_FLAGS_TARGET_IN_VIEW`. The energy reserve still comes first: if a relief is late, the leaving vehicle departs when its reserve requires.

A relief counts in place of the vehicle it replaces. The flag also works for a task that needs one vehicle at a time, which the manager then rotates through its fleet. Figure 23 shows vehicles that take turns over one place.

<p align="center">
  <img src="0023-tasking-protocol/coverage.png" alt="The task manager lets the vehicle on scene leave only when its relief has the scene in view, so nobody loses sight of the river">
</p>

<p align="center"><em>Figure 23. The task needs one vehicle at a time, and the light over the river follows the hours below; the hours are an example, and enum prefixes are omitted. The energy reserve still comes first: if a relief is late, the vehicle on scene leaves when its reserve requires, and every report of the task shows the gap until the relief is on scene.</em></p>

- **The request.** The requester sets `on_scene_duration`, which bounds the task's time on scene and not each vehicle's. It counts from the arrival of the first vehicle. The requester also lists `TASK_FEATURE_FLAGS_CONTINUOUS` in `required_features`. A request without `on_scene_duration`, or with a stored plan, is declined with `TASK_REASON_INVALID`. A manager declines the request with `TASK_REASON_UNSUPPORTED` when it serves no vehicle beyond `vehicle_min` that could relieve another. It need not have reliefs for the whole time, and a gap then shows in the status.
- **Reliefs after the deadline.** Once the task has reached the scene, reliefs may start after the start deadline, one in place of each vehicle that was started on it. Excepted are the kinds of vehicle that still count toward `vehicle_max` after they have left (13.3). The task must be active and not ending, and the relief must be able to reach the scene before `on_scene_duration` ends. The operator can also accept such a relief after the deadline. Any other added vehicle must be accepted before it.
- **Crews.** A vehicle under its operator's direct control is relieved like any other, and its operator brings it back once the relief is on scene. A crew that launches without the manager (4) has no start deadline for a relief. The last moment at which the relief can still reach the scene in time takes its place.
- **Gaps.** Every report sets `TASK_STATUS_FLAGS_COVERAGE_GAP` while fewer than `vehicle_min` vehicles are on scene after the task has had them, until the task is ending. A vehicle with `TASK_STATUS_FLAGS_VEHICLE_CONTACT_LOST` does not count as on scene here. `TASK_STATUS_FLAGS_COVERAGE_GAP` counts vehicles on scene, not what their cameras see. When the target leaves a camera's field of view, only that vehicle's report clears `TASK_STATUS_FLAGS_TARGET_IN_VIEW`. An event announces the gap: "task coverage gap" (task ID, requester system, requester component and vehicles on scene as uint8; Warning). The requester shows the flag to its user.
- **Updates.** An update can set or clear the flag. A requester that needs longer coverage raises `on_scene_duration`, which needs no new vehicle when it is applied.
- **Limits.** `on_scene_duration` can hold about 18 hours. A task has at most 255 assignments (`vehicle_index` 0 to 254), and `vehicle_count` shows how close it is to that limit. After the last one, the manager makes no further assignment. It keeps the remaining vehicles, and sets `TASK_STATUS_FLAGS_BELOW_MINIMUM` when fewer than `vehicle_min` serve the task.
- **Beyond the limits.** Before either limit, the requester sends a new task with `TASK_REQUEST_FLAGS_PREEMPT` naming the first. The new task takes over the vehicles on scene without a gap (9.2).

An example: two aircraft from one dock that holds three watch a fire from two sides, with one relief. To keep it short, the manager accepts without the operators' confirmation here:

```mermaid
%%{init: {"sequence": {"mirrorActors": false, "diagramMarginY": 65}}}%%
sequenceDiagram
  participant RQ as Requester
  participant TM as Task manager (fleet)
  participant DK as Dock with<br/>vehicles 1, 2 and 3
  RQ->>TM: TASK_REQUEST (key 44, vehicle_min 2, CONTINUOUS, on_scene_duration 1800 s,<br/>required_features VEHICLE_COUNT and CONTINUOUS)
  TM-->>RQ: TASK_STATUS index 0 and 1 (ACCEPTED, vehicles 1 and 2, PREPARING,<br/>vehicle_count 2)
  TM->>DK: PREPARE_LAUNCH, launch vehicle 1, then vehicle 2
  TM-->>RQ: TASK_STATUS index 0 and 1 (ACTIVE, EN_ROUTE, then ON_SCENE, TARGET_IN_VIEW)
  Note over TM,DK: Vehicle 1 nears its energy reserve
  TM->>DK: launch vehicle 3 as a relief
  TM-->>RQ: TASK_STATUS index 2 (vehicle 3, LAUNCHING, then EN_ROUTE, vehicle_count 3)
  TM-->>RQ: TASK_STATUS index 2 (ON_SCENE, TARGET_IN_VIEW)
  TM-->>RQ: TASK_STATUS index 0 (RETURNING, vehicle_reason ENERGY,<br/>then SECURED, ASSIGNMENT_ENDED)
  RQ->>TM: MAV_CMD_TASK_CANCEL (release)
  TM-->>RQ: COMMAND_ACK (ACCEPTED)
  TM-->>RQ: TASK_STATUS index 1 and 2 (ACTIVE, RETURNING, reason RELEASED)
  TM-->>RQ: TASK_STATUS index 1 (ACTIVE, SECURED,<br/>ASSIGNMENT_ENDED, reason RELEASED)
  TM-->>RQ: TASK_STATUS index 2 (COMPLETED, SECURED,<br/>ASSIGNMENT_ENDED, reason RELEASED)
```

### 13.5 Groups of tasks

`group_id` ties tasks of one requester into a group that the manager coordinates. A group suits different intents that belong together, for example several observation points around one site. One intent served by interchangeable vehicles is one task with several vehicles (13.3).

- **Each task stays a task,** with its own key, lifecycle, confirmation, cancellation and status. Canceling one does not cancel the others.
- **Allocation.** The manager allocates vehicles to the group's tasks jointly, for example so that every task has a vehicle on scene as early as possible. It gives each task its own vehicle and keeps all of them separated (13.6).
- **Identity.** A group is identified by the requester's system and component IDs and the group ID, at one manager. Group IDs follow the rules for task IDs (2), and are not reused within `record_retention` after the group's last task ended. `group_size` is the number of tasks in the group, and every task of the group carries the same value.
- **Checks.** The requester lists `TASK_FEATURE_FLAGS_GROUP` in `required_features`. The manager declines a request with `TASK_REASON_INVALID` in these cases:
  - only one of `group_id` and `group_size` is set;
  - `TASK_REQUEST_FLAGS_ALL_OR_NONE` is set without a group;
  - its `group_size` or all-or-none setting differs from the group's other tasks;
  - the group already has `group_size` tasks.

**All or none.** With `TASK_REQUEST_FLAGS_ALL_OR_NONE`, set in every task of the group, the manager accepts every task of the group or none. It decides once all `group_size` tasks have arrived. Until then they stay `MAV_TASK_STATE_RECEIVED`, and each can be cancelled. Where confirmation is required, they become accepted together, once each has been confirmed. The manager stores all these acceptances before it reports one or starts a vehicle. The manager declines them all if it cannot accept them all, or when the earliest start deadline of the group passes first.

Figure 24 shows this decision and its two ends.

<p align="center">
  <img src="0023-tasking-protocol/group.png" alt="With all or none, the task manager accepts every task of a group or none of them, and it decides once it has them all">
</p>

<p align="center"><em>Figure 24. When one of the vehicles cannot go, its task is declined with a reason of its own, and the others, which could have gone, are declined because of the group. The rule covers only the acceptance: after it, a task that ends before its first launch does not stop the others.</em></p>

When the group cannot be accepted, each task still waiting ends as the first fitting line says:

- one whose own deadline has passed expires (`MAV_TASK_STATE_EXPIRED`);
- one whose operator declined it ends as `MAV_TASK_STATE_DECLINED` with the operator's reason;
- one that the manager could not serve even alone ends as `MAV_TASK_STATE_DECLINED` with its own reason (5);
- every other one ends as `MAV_TASK_STATE_DECLINED` with `TASK_REASON_GROUP`.

A group with this flag is decided when every task of it is accepted, or when one of them has ended. A task that ends before then (cancelled, or ended for a reason of its own) leaves the group incomplete. The others then end as above. A task that arrives for a group already decided is declined with `TASK_REASON_GROUP`.

All or none applies to acceptance only. After acceptance, a task that ends before its first launch does not stop the others. A requester that needs all of them cancels the rest.

### 13.6 Keeping vehicles apart

**Vehicles of one manager.** A manager places a task's vehicles so that they view the scene from different sides, or divides an area among them. It divides the area again when a vehicle joins or leaves. When they view the scene from different sides, each is at least the standoff distance from it. In that case, each is also separated from the others in bearing or height (in bearing only, within its layer, when the altitude is binding).

The manager keeps them, and every other vehicle it steers, separated in every phase, from the departure to the landing. It allows for their different speeds and turn performance. At shared sites, they launch one at a time where they share airspace, landings are sequenced, and the other aircraft hold. The manager does so through each vehicle's normal modes and commands, for example different holding points and altitudes. The protocol defines no coordination between vehicles.

An operator who takes direct control of a vehicle keeps it clear of the others. The manager keeps the others clear of it too, and of one that it no longer hears, by its last known position and plan.

**Without the manager.** One link failure can cut a fleet manager off from all its vehicles at once, and the operators with it. Before each launch of an aircraft, it therefore sets up behavior that keeps its aircraft apart without it:

- Each aircraft's lost-link return and hold use an altitude or a holding point. No other aircraft of the manager uses that altitude or holding point at the same recovery site, or on a route that meets this aircraft's.
- In PX4 and ArduPilot's Copter, a return altitude is only a minimum: an aircraft that is higher returns at its present altitude ([PX4](https://docs.px4.io/main/en/flight_modes/return.html), [ArduPilot](https://ardupilot.org/copter/docs/rtl-mode.html)). The manager therefore keeps each aircraft at or below its own return altitude during the whole task.
- By default, a multirotor lands at the end of its return, and a fixed-wing aircraft circles there ([PX4](https://docs.px4.io/main/en/flight_modes/return.html)). In PX4, that circle has a height of its own (RTL_DESCEND_ALT), by default the same for every fixed-wing aircraft. A VTOL aircraft lands with PX4 and circles with ArduPilot by default ([PX4](https://docs.px4.io/main/en/flight_modes_vtol/return.html), [ArduPilot](https://github.com/ArduPilot/ardupilot/blob/master/ArduPlane/quadplane.cpp)). None waits for another. So each lands or circles at a place of its own, also at its alternate. Only aircraft that check a dock before landing (RFC 0022, section 5.1) can share docks that take turns.
- The energy reserve that triggers a return includes the longest wait in the landing sequence at the recovery site.

Figure 25 shows three aircraft of one manager on their ways home after one failure has cut off the manager and the operator.

<p align="center">
  <img src="0023-tasking-protocol/apart.png" alt="When one failure cuts off the task manager and the operator, every aircraft still has a way home of its own, set before it launched">
</p>

<p align="center"><em>Figure 25. One mast carries the links of the task manager and of the operator here; when it fails, every aircraft flies home from its white dot, at a height of its own and to a place of its own. By default, a multirotor lands at the end of its return and a fixed-wing aircraft circles there, a VTOL aircraft does one or the other, and none waits for another; nothing is to scale.</em></p>

**Aircraft of different managers.** Two managers do not separate their aircraft from each other. A requester sends the tasks for one scene to one fleet manager. Where several managers serve an area, each has one altitude layer, agreed beforehand and known to all their operators. Every request for that area carries the layer of the manager that it goes to. This holds from the first request on, because nobody can add a layer while an outcome is unknown (10). The altitude is binding: the request lists `TASK_FEATURE_FLAGS_OBSERVATION_ALTITUDE` in `required_features` (3).

The layers count from one reference. An observation altitude counts from the ground at the target of its request (3), and the ground at two targets can differ. Requests for one scene therefore name one common target, or altitudes that keep the layers apart above mean sea level. An update that moves the target changes the altitude with it, so that the layer keeps its height above mean sea level.

The layers are far enough apart for the altitude errors of both aircraft. These errors come from barometric drift, GNSS vertical error and differences between the managers' terrain models. The separation between layers is, for example, 30 m, and never less than the rules of the operating organizations require. A manager that cannot hold its aircraft within that error of a binding altitude declines it (`TASK_REASON_AIRSPACE`).

A stored plan has no altitude layer, because its altitudes are in the plan. A requester sends no stored plan for a scene where another manager's aircraft fly.

An aircraft of a task with a binding altitude flies at that altitude from 500 m before its position on scene (or another configured distance). It keeps that altitude until it is that far away after leaving, also when it returns without a link or with a low battery. This way it climbs or descends only outside the area where other managers' aircraft fly over the scene. Flight stacks can change to the return altitude at once, over the scene. The return altitude is therefore that of the layer.

Figure 26 shows two such layers, and where each aircraft climbs and descends.

<p align="center">
  <img src="0023-tasking-protocol/layers.png" alt="Aircraft of two managers stay apart over one scene because each manager has an altitude layer of its own">
</p>

<p align="center"><em>Figure 26. Every request, from the first one on, carries the layer of the manager that it goes to, as a binding altitude that is measured from the ground at the pin and held level over the whole scene. An aircraft climbs and descends only outside the area where the other one flies, and away from the scene this protocol does not separate them; nothing is to scale, and a deployment can configure another distance than 500 m.</em></p>

The launch or recovery site of an aircraft can lie within that distance of the scene. The aircraft then climbs or descends over its site only while no other manager's aircraft is over the scene below its layer. A manager that cannot ensure this, or the return altitude, declines the binding altitude (`TASK_REASON_AIRSPACE`). For an orbit or an area, the distance counts from the edge of the orbit or the area.

Transit between managers' aircraft away from the scene is not separated by this protocol. It relies on the operating organizations' procedures, the operators and airspace services. Deconfliction between organizations that share airspace belongs to UTM (drone traffic management) services.

### 13.7 New task types

A task type is defined by its goal and the request fields it uses. Its definition also covers what counts as reaching the scene, its behavior and stops on scene, and how it normally ends. Work that has an end of its own ends as a stored plan does (4).

A new type in these definitions adds a `TASK_TYPE` value and a `TASK_MANAGER_CAP_FLAGS` bit. Parameters that `TASK_REQUEST` does not carry are added as extension fields, for which 0 means not set, each with a `TASK_FEATURE_FLAGS` bit. With that bit, older managers decline requests that need a field, instead of silently ignoring it.

A dialect can add a type of its own (21.2). Where that type needs more data, the dialect defines a message for them. The requester sends it to the manager beside the request, signed like it (20.2). It names the task by `task_id`, `revision` and `fingerprint`. A manager that does not know the type declines the request.

One that knows it acts only when it holds both, in whatever order they arrive. Until then, a new task stays `MAV_TASK_STATE_RECEIVED`, and an update is not applied. The requester resends both until the status shows that revision in a later state.

Fields a type does not use are sent at their invalid value, or 0 for a field without one, and ignored.

## 14. Events

Task managers announce changes as events, so that ground stations show and log them reliably, with translation, through the existing events interface. This RFC proposes the following common events for the libevents `common` namespace (identifiers are allocated there). Arguments fit the events interface limits. Events cannot carry strings, so an event names its task by its task key, not by its reference.

| Event | Arguments | Log level |
|---|---|---|
| Task pending confirmation | task ID (uint32), requester system (uint8), requester component (uint8), priority (uint8), vehicle system (uint8; 0 for the whole task) | Notice |
| Task accepted | task ID, requester system, requester component | Info |
| Task declined | task ID, requester system, requester component, reason (`TASK_REASON`) | Warning |
| Task launched | task ID, requester system, requester component, vehicle system (uint8) | Notice |
| Task on scene | task ID, requester system, requester component, vehicle system | Info |
| Task replanned | task ID, requester system, requester component, vehicle system, plan ID (uint32) | Notice |
| Task returning | task ID, requester system, requester component, vehicle system, reason (`TASK_REASON`) | Notice |
| Task ended | task ID, requester system, requester component, state (`MAV_TASK_STATE`), reason (`TASK_REASON`) | Info, or Warning when failed |
| Task request conflict | task ID, requester system, requester component | Warning |
| Task manager conflict (18.2) | other manager system (uint8), other manager component (uint8), vehicle system (uint8) | Warning |

The optional parts add four events, each defined where it is used (9.1, 13.3 and 13.4).

Events announce changes; current conditions are always in the status messages. The dock events are in [RFC 0022](https://github.com/mavlink/rfcs/pull/33).

## 15. Rules for requesters

1. Choose task IDs as section 2 describes and never reuse one with the same manager within the manager's record retention. Set no start deadline further ahead than that time (8). Store the key of a task and the time before you first send it, and keep both across your own restarts. After a loss of your own store, ask every manager for your open tasks (10, step 2). Take only task IDs that all of them answer with `MAV_TASK_STATE_NO_RECORD`.
2. Resend a request until a `TASK_STATUS` for its key arrives, and never change the content of a revision. That status answers the request only if its revision and fingerprint match it. A different fingerprint for the same revision means the request was refused as a conflict. In that case, alert your user and never show the task as accepted.
3. From the first send until a final state arrives (10, step 3), treat the task as possibly launched, including after your own restart. An acknowledgement settles nothing.
4. Reconcile an unknown outcome as section 10 describes, and never send the task to another unit as an automatic retry.
5. Accept `TASK_STATUS` for a task only from the manager that was asked (its system and component IDs). The link must be signed, or configured as physically protected (20.2).
6. Order the reports of a task by `sequence` (modulo 65536) within one record, for each `vehicle_index`. Never apply an older one over a newer one (4, rule 5).
   - Two reports with the same `vehicle_index`, the same sequence and different content are a contradiction: keep both and alert your user. Differences in `time_unix_usec`, `eta`, `remaining_time` and `TASK_STATUS_FLAGS_TARGET_IN_VIEW` do not count. Nor do differences in `latitude` and `longitude` when one copy carries `INT32_MAX` (a target withheld on a link, 20.2).
   - A receiver keeps a valid target over an `INT32_MAX` one in a report with the same sequence.
   - A report dated after a final state and showing the task active is a contradiction too: alert your user and cancel the task.
7. Judge freshness from `time_unix_usec`, the message rate and, for readiness, its stated validity. Treat a timestamp ahead of your clock by more than the clocks' uncertainty as an error.
8. Show pending, accepted, active and each phase as distinct states. Never show a unit as launched while its phase is `TASK_PHASE_PREPARING`, as on scene before `TASK_PHASE_ON_SCENE`, or as available before its readiness is `TASK_READINESS_READY`.
9. End every task you requested: cancel or release it when it is no longer needed.
10. Address every request and task command to one manager (never system or component 0). Unless you are the operator station, never look like it to the vehicle.
    - Send no `MAV_TYPE_GCS` heartbeat toward the vehicle, and use a system ID that the vehicle does not take for its ground station.
    - PX4 counts every `MAV_TYPE_GCS` heartbeat as a live ground control link. ArduPilot counts every heartbeat from its configured ground station IDs (MAV_GCS_SYSID to MAV_GCS_SYSID_HI, 255 by default), whatever its type.
11. List in `required_features` every optional field and flag that your request relies on (3). A manager that does not apply them then declines the request.

A requester that asks for several vehicles, continuous coverage or groups also follows sections 13.3 to 13.5. One that sends tasks for the same scene to several managers follows section 13.6.

## 16. Example sequences

The alarm of the Overview (Figure 5), with the main fields of each message:

```mermaid
%%{init: {"sequence": {"mirrorActors": false, "diagramMarginY": 65}}}%%
sequenceDiagram
  participant RQ as Requester (alarm system)
  participant TM as Task manager
  participant OP as Operator station
  participant VH as Vehicle
  RQ->>TM: TASK_REQUEST (key 42, revision 1, OBSERVE_POINT,<br/>latest start +120 s, reference ALARM-1042)
  TM-->>RQ: TASK_STATUS (PENDING_CONFIRMATION, sequence 1)
  TM-->>OP: TASK_STATUS (PENDING_CONFIRMATION)
  OP->>TM: MAV_CMD_TASK_RESPOND (accept)
  TM-->>OP: COMMAND_ACK (ACCEPTED)
  TM-->>RQ: TASK_STATUS (ACCEPTED, PREPARING)
  TM->>VH: arm, launch
  TM-->>RQ: TASK_STATUS (ACTIVE, LAUNCHING, then EN_ROUTE with eta)
  TM-->>RQ: TASK_STATUS (ACTIVE, ON_SCENE, TARGET_IN_VIEW)
  RQ->>TM: MAV_CMD_TASK_CANCEL (release)
  TM-->>RQ: COMMAND_ACK (ACCEPTED)
  TM-->>RQ: TASK_STATUS (ACTIVE, RETURNING, reason RELEASED)
  TM-->>RQ: TASK_STATUS (COMPLETED, LANDED, reason RELEASED)
```

With a dock, the bay is made ready first. The task ends once the vehicle is secured in it, or a configured time has passed (4).

A scheduled inspection of a site, as a stored plan. The manager accepts it under a standing policy, without a person's decision for each task. The vehicle's operator monitors it, and it ends by itself:

```mermaid
%%{init: {"sequence": {"mirrorActors": false, "diagramMarginY": 65}}}%%
sequenceDiagram
  participant RQ as Requester (scheduler)
  participant TM as Task manager
  RQ->>TM: TASK_REQUEST (key 210, STORED_PLAN, stored_plan_id 7, latest start 06:30 UTC)
  TM-->>RQ: TASK_STATUS (ACCEPTED, PREPARING)
  TM-->>RQ: TASK_STATUS (ACTIVE, LAUNCHING, then EN_ROUTE)
  TM-->>RQ: TASK_STATUS (ACTIVE, ON_SCENE, stored_plan_id 7, plan_id of the mission on the vehicle)
  Note over TM: The vehicle reaches the end of the plan
  TM-->>RQ: TASK_STATUS (ACTIVE, RETURNING, reason DONE)
  TM-->>RQ: TASK_STATUS (COMPLETED, LANDED, reason DONE)
```

The reply is lost and the link drops:

```mermaid
%%{init: {"sequence": {"mirrorActors": false, "diagramMarginY": 65}}}%%
sequenceDiagram
  participant RQ as Requester
  participant TM as Task manager
  RQ->>TM: TASK_REQUEST (key 43)
  Note over RQ,TM: The link drops: no TASK_STATUS reaches the requester
  RQ->>TM: TASK_REQUEST (key 43, resent)
  Note over RQ: Outcome unknown: the requester treats the unit as possibly launched and does not send another unit
  Note over RQ,TM: The link returns
  RQ->>TM: MAV_CMD_REQUEST_MESSAGE (TASK_STATUS, task 43)
  TM-->>RQ: COMMAND_ACK (ACCEPTED)
  TM-->>RQ: TASK_STATUS (ACTIVE, EN_ROUTE, sequence 4)
  Note over RQ: The vehicle is carrying out the task: no second unit
```

If the manager had answered `MAV_TASK_STATE_NO_RECORD`, the requester would settle key 43 first (10, step 3).

Section 13.4 has an example with two aircraft and a relief.

## 17. Rates and bandwidth

The tasking messages have these payload sizes and rates:

| Message | Payload | When it is sent |
|---|---|---|
| `TASK_STATUS` | 97 bytes | At 1 Hz while the task is active and 0.2 Hz before that, and on change (4) |
| `TASK_MANAGER_STATUS` | 49 bytes | At 0.2 Hz to 1 Hz, and on change |
| `TASK_MANAGER_INFO` | 17 bytes | On request, and when its content changes |
| `TASK_REQUEST` | 110 bytes | Only when needed |
| `TASK_ESTIMATE` | 42 bytes | Only when needed |

The commands are also sent only when needed. The MAVLink 2 header, checksum and signature add 25 bytes per message. With them, a unit with one active task adds about 200 bytes per second at the periodic rates, and each change adds a report.

On limited links (low bandwidth or high latency), a receiver lowers the periodic rates of `TASK_STATUS` and `TASK_MANAGER_STATUS`. It uses `MAV_CMD_SET_MESSAGE_INTERVAL`, as for any other message. Changes are still sent when they happen (4). The interval holds only for the link that the command comes on ([guide](https://mavlink.io/en/guide/message_rates.html)), so a slow link does not slow the others.

On high-latency links, for example some satellite links, MAVLink's [high latency protocol](https://mavlink.io/en/services/high_latency.html) sends only commands and `HIGH_LATENCY2`, with the vehicle's position. Task managers add `TASK_STATUS` on change, and `TASK_MANAGER_STATUS` on change and before its `validity` passes, which is a configured time there. Nothing repeats a `TASK_STATUS` that was lost, so a requester asks for its open tasks at an interval of its own (10, step 2).

What to keep on a limited link, in order:

1. commands and their acknowledgements;
2. `TASK_STATUS` on change;
3. `TASK_MANAGER_STATUS` on change;
4. the vehicle's position;
5. `DOCK_STATUS` on change;
6. the rest as capacity allows.

MAVLink has no message priorities. A deployment that shares a limited link with video therefore reserves capacity for MAVLink in the transport, for example with the network's quality-of-service settings.

## 18. Arrangements of managers

This section is for deployments with more than one task manager. Its rule on conflicts (18.2) binds every manager. The protocol has two roles for tasking, the requester and the task manager, and a manager may also act as a requester toward other managers. The arrangements below are built from these two roles:

| Arrangement | Who allocates vehicles | Who keeps vehicles apart | Typical deployment |
|---|---|---|---|
| Central | One manager, for every vehicle and dock | That manager (13.6) | A site computer or a provider's gateway |
| Hierarchical | A coordinating manager over site or vendor managers, acting as their requester | Each manager its own vehicles; each manager has one altitude layer (13.6) | A regional coordinator over several sites |
| Federated | Each manager its own vehicles; a common requester chooses between managers | Each manager its own vehicles; each manager has one altitude layer (13.6) | Operations software that uses two providers |
| Per vehicle | A manager on each vehicle (on the vehicle side) | Over the scene, the altitude layer of each manager (13.6); elsewhere, the operating organizations' procedures, the operators and airspace services | Vehicles without a fleet service |
| Mesh | Managers ask one another for help, each acting as a requester to the others | As in the federated arrangement | Mutual help between organizations or providers |

Figure 27 draws the five arrangements.

<p align="center">
  <img src="0023-tasking-protocol/arrangements.png" alt="These five arrangements of task managers are all built from two roles, the requester and the task manager">
</p>

<p align="center"><em>Figure 27. The five arrangements of the table above. Orange arrows are tasks, from a requester to a manager, and blue lines join a manager to its own vehicles and docks; in the hierarchical and the mesh arrangement, managers are also requesters to other managers.</em></p>

Every rule of the protocol holds at every hop of these arrangements (18.1). A central manager is a single point of failure. Without it, its aircraft rely on their own failsafes and on the ways home that it set up (10, 13.6), or a redundant manager takes over (below).

The protocol defines no messages between vehicles. In these arrangements, managers coordinate the vehicles through each vehicle's normal modes and commands. Four cases need more than the table says:

- **Peers** (federated and per vehicle). Several managers serve different vehicles in one area. A requester discovers each one (`HEARTBEAT`, `MAV_PROTOCOL_CAPABILITY_TASK_MANAGER`, `TASK_MANAGER_INFO`, `TASK_MANAGER_STATUS`), compares them with estimates (13.1), and sends each task to exactly one manager. Docks that share airspace take turns for their launches and recoveries, also when one manager serves them all ([RFC 0022](https://github.com/mavlink/rfcs/pull/33), section 6).
- **Chained managers** (hierarchical and mesh). A chained manager accepts tasks and sends them on to other managers, which are **downstream** of it. Toward its own requesters it is one manager, normally a fleet manager. Toward the managers it sends tasks to, it is a requester and follows every rule for requesters (15). It also follows the rules for chained managers below.
- **Handover between managers.** The protocol defines no transfer of a task between managers. Relief by another manager's vehicle is two tasks (9.3).
- **Redundant managers.** A deployment that runs a standby manager for the same vehicles presents the pair as one manager. How the pair stays consistent is outside MAVLink.
  - The pair has one system and component ID and one set of task records (`TASK_MANAGER_CAP_FLAGS_PERSISTENT_RECORDS`), and only one of its members is active.
  - Until the active one has stopped, the standby sends nothing under the shared IDs, `HEARTBEAT` included, and commands no vehicle or dock.
  - The conflict rule (18.2) cannot detect two active members of a pair, so the deployment must ensure that only one is active.
  - On takeover the standby signs on its own link ID, or with a timestamp newer than any the active one used.

### 18.1 Rules for chained managers

Figure 28 shows what goes down in a chain of managers, what comes back up, and who decides at the end.

<p align="center">
  <img src="0023-tasking-protocol/chain.png" alt="A task goes down a chain of managers with the same deadline or an earlier one, its status comes back up, and the vehicle's own operator still decides">
</p>

<p align="center"><em>Figure 28. At each step the start deadline stays the same or gets earlier, and the requirement that the vehicle's operator decides goes down with the task. For one vehicle, the coordinating manager asks a second site only when it knows the outcome at the first. It ends its own task only when it knows that every task it passed down is over; the times are examples.</em></p>

A chained manager follows these rules:

1. **Passing a task down.** It passes each task's start deadline down unchanged or earlier, never later, and its reference unchanged. It also passes `TASK_REQUEST_FLAGS_REQUIRE_CONFIRMATION` down, so that the vehicle's own operator decides. A stored plan goes down under the number that it has at the downstream manager. It sends no new downstream task after the start deadline. It stores which manager it asks, and under which key, with its own task before it sends the request. It stores a cancellation before it passes it on (5, step 6).

   Each part of its task is one vehicle, or for continuous coverage one position that keeps the scene in view. It sends each part as one downstream task. `preempt_task_id` and `group_id` go down as its own numbers at that manager. With each part, it passes `TASK_REQUEST_FLAGS_CONTINUOUS` and `on_scene_duration` down. The reliefs after the start deadline then come from the downstream manager, within that task.
2. **Reports.** It reports each downstream assignment as an assignment of its own task, under its own sequence. The report gives the downstream assignment's vehicle, launch dock, vehicle type, phase, flags and `vehicle_reason`. When the downstream task ends and the manager's own goes on, `vehicle_reason` is the downstream task's `reason`. For vehicles that it reaches only through other managers, it reports 0 in `TASK_MANAGER_STATUS.vehicle_system_id`. A crew that launches without the manager (4) goes by the report of the manager downstream, never by this copy of it.
3. **Retries and link loss.** It never sends a part of its task to another manager while the outcome of that part at the first one is unknown (10). After a link loss it reconciles with the managers downstream, as any requester does. It answers its own requesters only from the downstream tasks' status, and only a final state settles one of them (10, step 3).

   If it has lost its store (10), it also asks every manager downstream for its own open tasks there. It waits until each one reports that none is open, in a report dated after `record_retention` has passed.
4. **The state of its task.** Its own task follows its downstream tasks. It becomes `MAV_TASK_STATE_ACTIVE` when a downstream task becomes active, or may have (the downstream manager accepted it and its outcome is now unknown). When one part has started and no manager takes another, the task goes on below its minimum (13.3). The chained manager reports a downstream assignment whose outcome is unknown with `TASK_STATUS_FLAGS_VEHICLE_CONTACT_LOST` and its last known phase.

   A task that is active only as a precaution did not cause a launch. It ends as rule 5 says once the manager downstream confirms that no vehicle started for it. No other task is active without a start (4, rule 1).
5. **How its task ends.** Its task reaches a terminal state only when every downstream task is known to be terminal. It then ends as the end table (4) gives for its assignments, the downstream assignments included. When no vehicle started, it ends as `MAV_TASK_STATE_CANCELLED` after a cancellation and as `MAV_TASK_STATE_EXPIRED` after its deadline. Otherwise it ends as `MAV_TASK_STATE_DECLINED` if it never accepted the task, and as `MAV_TASK_STATE_FAILED` if it did (13.3).

   A downstream final state can leave open whether the task was carried out (10). Before its own task ends, the chained manager then moves its `record_horizon_usec` forward to that of the downstream manager.
6. **A request without an answer.** A request that was sent and not answered keeps the chained task in its current state. While it has no answer, the chained manager reports that part of its task with `vehicle_system_id` 0 and `TASK_STATUS_FLAGS_VEHICLE_CONTACT_LOST`. It uses the task's single report when the task has no assignment yet. Otherwise it uses a new assignment, which the downstream vehicle takes over once it is known.
7. **Cancellation.** It accepts a cancellation at once, as every manager does (7). It then sends the task to no other manager. It forwards the cancellation to each manager it sent the task to, and repeats it until the downstream task's status shows the effect. There it names the key of that task, never task ID 0, which would end the tasks of its other requesters too. Its task ends as rule 5 says, and its `TASK_STATUS` shows what happens.
8. **Only If Not Started.** This cancellation asks for a fact that the chained manager may not know yet.
   - It refuses at once, with `TASK_COMMAND_ERROR_ALREADY_STARTED`, when one of its downstream tasks or a vehicle of its own is known to have started.
   - It accepts at once when it has sent no downstream task, or when each of them has reached a final state.
   - Otherwise it forwards the cancellation as in rule 7, and answers `MAV_RESULT_FAILED` with `TASK_COMMAND_ERROR_OUTCOME_UNKNOWN`. The cancellation was passed on and may still take effect. A repeat of the command gets the answer that is known by then.
9. **After an Only If Not Started cancellation.** When every downstream task has then reached a final state without a start, the chained manager's task ends as `MAV_TASK_STATE_CANCELLED`. When one has started, the chained manager's task goes on with the parts that started. The parts that were cancelled end as assignments cancelled by the requester (`vehicle_reason` `TASK_REASON_CANCELLED_BY_REQUESTER`), with `TASK_STATUS_FLAGS_BELOW_MINIMUM` when fewer than `vehicle_min` remain.
10. **Unreachable managers.** The outcome stays unknown while a manager downstream cannot be reached or does not know it. The chained manager's task then neither expires nor ends. Its requester escalates (10, step 3). The forwarded cancellation stays in force and takes effect when it arrives. When that manager answers, rules 4 and 5 apply, and after an Only If Not Started cancellation rule 9.
11. **Groups.** It coordinates the tasks of a group that it sends to several managers. A downstream manager may start a task as soon as it accepts it. So a chained manager accepts a group all or none only if it sends every task of the group to one manager. Otherwise it declines the group with `TASK_REASON_UNSUPPORTED`. The manager that gets the whole group applies `TASK_REQUEST_FLAGS_ALL_OR_NONE` itself.
12. **Required features.** Its `required_features` are the union of what it needs from the managers downstream. So a feature that one of them does not apply is declined end to end.
13. **Updates.** It sets `TASK_STATUS_FLAGS_UPDATABLE` only while a single updatable downstream task carries out its whole task. It passes an update on to that task, and reports the new revision once the downstream status shows it.

### 18.2 Conflicts and loops

**One manager per vehicle.** However managers are arranged, each vehicle is tasked by one manager at a time. Reports and releases name a vehicle by its system ID, so no two vehicles of these managers share one, also in separate networks. Other managers that can reach the vehicle, for example a gateway above a manager on the vehicle, send their tasks to that manager as requesters. They never command the vehicle for tasks of their own.

**Conflicts.** A manager has found a conflict when another one names a vehicle that the first commands, in a signed `TASK_MANAGER_STATUS` or `TASK_STATUS` (20.2). It then sends the "task manager conflict" event (14). It holds the vehicle back until a person resolves the conflict, or until reports show that the other manager is in a chain for it:

- It declines new tasks for the vehicle, does not start it for a task that it has accepted, and reports it as not ready.
- A manager of one vehicle reports this with `TASK_READINESS_FLAGS_CONFIGURATION`. For a fleet, the vehicle no longer counts in `vehicle_ready`, and section 13.2 says when the blocker is set.

A report of an ended assignment (`TASK_STATUS_FLAGS_ASSIGNMENT_ENDED`), or of a terminal task, is never a conflict. Neither is a report from a manager in a chain for that vehicle. A chained manager reports the vehicles of its downstream tasks as its own assignments. Two managers form a chain for a vehicle in three cases:

- the other manager is the requester of a task to which this manager has proposed or assigned that vehicle (open, or ended within the manager's `record_retention`);
- this manager is the requester of such a task at the other manager;
- the other manager is the requester of a task in which a manager of the chain reports that vehicle (open, or ended as above).

**Loops.** A manager declines a request as a loop (`TASK_REASON_INVALID`) in only two cases:

1. The request's requester is the manager itself.
2. The request comes from a manager to which it has itself sent the same task, and that task is still open. The same task means the same non-empty reference and the same target latitude and longitude, or for a stored plan the same plan. For another type without a target, both requests carry `INT32_MAX`, which counts as the same target. In this second case, a request with an empty reference is never declined.

A request from any other requester with the same reference and target is a separate task. A manager never sends a task to a manager that has asked it for the same one. It also passes on no task from another manager while it has passed on the same task for a different requester. It serves that task itself or declines it. The start deadline ends any loop that is not detected.

## 19. Tasks and docks

Tasking does not need docks. Where a vehicle waits in a dock that speaks [RFC 0022](https://github.com/mavlink/rfcs/pull/33), the task manager operates the dock. Figure 29 follows one flight that leaves one dock and comes home to another.

<p align="center">
  <img src="0023-tasking-protocol/docks.png" alt="The task manager makes each dock ready in time, so a vehicle can leave one dock and come home to another">
</p>

<p align="center"><em>Figure 29. The numbers give the order: the manager assigns the bay at the second dock and moves the vehicle's home there before the launch, so a return without a link leads there as well. Before it lands, the aircraft checks for itself that the bay is ready, open and empty; dashed outlines show an earlier moment, and enum prefixes are omitted.</em></p>

The two protocols meet in these places:

- **Naming docks.** Requests name a dock by its system ID (`launch_system_ids`, `recovery_system_id`). The task manager chooses the bay and assigns it (`DOCK_ACTIONS_ASSIGN`).
- **Launch.** For each launch from a dock, also after a stop there (3), the manager sends `DOCK_ACTIONS_PREPARE_LAUNCH`. Before each launch command, repetitions included, a dock status at most 3 s old has to show this vehicle, `DOCK_STATE_READY_FOR_LAUNCH` and no launch blocker. The weather must also be within every limit that it knows (RFC 0022, section 4).
  - Where docks take turns, a manager that hears `DOCK_APPROACH_STATUS` arms the vehicle first. It commands the takeoff only once the vehicle's bay, and no nearby one, reports its approach in use (RFC 0022, section 6.2).
  - Both commands come before the start deadline, where it binds the launch (8). The dock's preparation (`TASK_PHASE_PREPARING`) counts in `time_to_launch`.
- **After the launch.** Once the vehicle has left, the manager returns the bay to idle, because the next launch in that airspace waits for this.
- **Recovery.** The manager sends `DOCK_ACTIONS_PREPARE_RECOVERY` early enough for the bay to be ready before the vehicle arrives, also when the operator has direct control. If the bay does not become ready, it diverts the vehicle while there is still energy for that (RFC 0022, section 4). Once the vehicle is in the bay and disarmed, the manager sends `DOCK_ACTIONS_SECURE`.
- **Recovery at another dock.** Before a vehicle launches to recover at a dock other than its launch dock, the manager assigns it a bay there (`DOCK_ACTIONS_ASSIGN`). It does the same whenever the vehicle's recovery dock changes on the way. In both cases, it also moves the vehicle's home position to the one that this dock publishes (`MAV_CMD_DO_SET_HOME`; RFC 0022, section 5). This way, the vehicle's lost-link return and the dock's preparation without a link lead to that bay.
- **The manager's choice of dock.** With `recovery_system_id` 0, the manager recovers the vehicle to a dock with a free bay. A free bay holds no vehicle and is assigned to none that is still out. Once a vehicle is secured in another dock than the one it left, the manager ends its assignment at the one it left.
- **Landing in a dock.** An aircraft lands in a dock only after its own check of the dock (RFC 0022, section 5.1). Without that check, it does not recover into a covered dock, or one that takes turns.
- **A vehicle that cannot be checked in its dock.** It can be switched off, or have no satellite reception under the cover. Its manager then judges it by its last checks, known faults, and the battery charge that the dock reports. The flight stack's checks run during the dock's preparation, and the acceptance sets `TASK_STATUS_FLAGS_CONDITIONAL`. When they fail, the task ends as the end table gives (4).
- **Docks that share airspace.** The docks take turns (RFC 0022, section 6). One manager for all of them also sequences launches and landings itself.
- **Readiness.** The manager copies what the dock decides into its own readiness, as this table gives. The rows on `launch_blockers` hold for a vehicle that waits in the dock, or is missing there. For one that is under way, only the other rows count.

| The dock reports | A manager of one vehicle reports |
|---|---|
| In `launch_blockers`: wind, precipitation, temperature, icing or lightning | `TASK_READINESS_FLAGS_WEATHER` in `blockers` |
| `DOCK_BLOCKER_FLAGS_VEHICLE_BATTERY`, or `DOCK_BLOCKER_FLAGS_BUSY` during a battery exchange (`DOCK_CHARGE_STATE_SWAPPING`) | `TASK_READINESS_FLAGS_ENERGY` in `blockers` |
| `DOCK_BLOCKER_FLAGS_BUSY` at any other time | `TASK_READINESS_FLAGS_BUSY` in `blockers` |
| `DOCK_BLOCKER_FLAGS_VEHICLE_ABSENT` | `TASK_READINESS_FLAGS_NO_VEHICLE` in `blockers` |
| `DOCK_BLOCKER_FLAGS_VEHICLE_ARMED` or `DOCK_BLOCKER_FLAGS_VEHICLE_NOT_HEARD` | `TASK_READINESS_FLAGS_VEHICLE` in `blockers` |
| `DOCK_BLOCKER_FLAGS_OUT_OF_SERVICE`, `DOCK_BLOCKER_FLAGS_LOCAL_CONTROL` or `DOCK_BLOCKER_FLAGS_UPDATING` | `TASK_READINESS_FLAGS_MAINTENANCE` in `blockers` |
| `DOCK_BLOCKER_FLAGS_NEARBY_NOT_HEARD` | `TASK_READINESS_FLAGS_DOCK` in `warnings`, or in `blockers` when no bay of the unit can launch |
| `DOCK_BLOCKER_FLAGS_TURN` | Nothing; the wait counts in `time_to_launch` |
| Any other launch blocker, also one that the manager does not know | `TASK_READINESS_FLAGS_DOCK` in `blockers` |
| In `recovery_blockers` of the dock that the vehicle comes back to: a flag that sends it elsewhere (RFC 0022, section 5.1) | `TASK_READINESS_FLAGS_RECOVERY_SITE` in `warnings`, or in `blockers` when it has no alternate |
| `GROUND_WEATHER` readings outside a limit of the vehicle or the operation | `TASK_READINESS_FLAGS_WEATHER`, as its configuration says |
| A covered dock, or one that takes turns, and nothing on the aircraft that checks it before landing | `TASK_READINESS_FLAGS_RECOVERY_SITE` in `warnings` |

For a fleet, section 13.2 says when a blocker is set. A condition at one of its docks shows as a lower `vehicle_ready`.

## 20. Safety and security

### 20.1 Hazards the design addresses

| Hazard | Mechanism in this protocol | What stays outside it |
|---|---|---|
| A second vehicle is sent because the outcome of the first request is unknown (lost reply, timeout, restart) | Requester-chosen task key and safe resends (2); status by key, with final states that are always true (10); cancellation of an unknown key (7); records that outlast the deadline and a restart (2); no automatic retry elsewhere (15) | A deliberate decision to send a second vehicle, and the coordination of vehicles of different managers |
| A delayed or queued request launches after its need has passed | Start deadline enforced by the manager; no request accepted without valid UTC; no launch command through a link that can deliver it late (8) | Requester's choice of deadline |
| Acceptance read as a launch | Separate state, phase and facts; phases only from the manager's own observations (Principle 2; section 4) | How ground software presents them |
| The requester believes a unit is coming when it is not | Pending, accepted and active are distinct states (4); declines give a reason; a pending task ends by its deadline (6, 8) | The requester's fallback |
| Two controllers steer the same vehicle, or a stale controller acts after a takeover | Control handover (`CONTROL_STATUS`); only the vehicle's operator confirms tasks; the manager stops steering when the operator takes over, its late commands have no effect, and it does not take control back (1, 11) | Crew procedures for handover |
| The wrong vehicle or location | Task key, reference, target or stored plan, and assigned vehicle in every status; location uncertainty carried with the target; updates by explicit revision, and a new decision of the operator for a distant target (3, 4, 9) | Location verification in the requesting system |
| A constraint is silently ignored (for example a standoff, a person's decision, the number of vehicles or continuous coverage) | Required features, and limits that rank above the request: managers decline requests whose constraints they cannot meet, or whose required fields or flags they do not support (3, 5, 13) | |
| The heartbeat of a requester or a manager hides the loss of the operator's link | Only the operator station looks like a ground station to the vehicle: rules for requesters (15, rule 10) and for managers (1) | Network segmentation, and the flight stack's list of ground station IDs |
| A broadcast request reaches every unit | Requests and task commands are addressed to one component; broadcasts are ignored (5) | |
| Two task managers task the same vehicle | One task manager per vehicle; a manager that sees another one name its vehicle, outside a chain, holds that vehicle back and reports the conflict (18.2) | Deployment configuration |
| Energy runs out before the vehicle is back | Endurance and service radius in readiness; a bay assigned before launch; recovery site blocker or warning (12, 19); alternates (RFC 0022, section 5) | Energy model of the vehicle |
| Links are lost, disrupted, intermittent or limited | A fixed behavior for the loss of each link, progress never inferred, resends with backoff, recovery of missed status and events (10); reduced rates with a stated validity (17); deadlines, and clocks that hold over without GNSS (8) | Link engineering, coverage, and capacity reserved for MAVLink |
| Stale or missing information looks current | UTC timestamps, sequence numbers and nominal rates; unknown values marked invalid; readiness with a stated validity, unknown once it has passed (Principle 7; sections 4 and 12) | |
| A tasking component disables a safety function, or steers against a failsafe | Managers never do so, and never command flight termination (11) | Flight stack configuration control |
| Vehicles of one task or group come too close to each other | The manager keeps the vehicles that it steers separated in every phase, and clear of one that it does not steer. It launches and lands them in sequence at shared sites. Docks that share airspace take turns. Without the manager, the returns, holds and landing places that it set before each launch keep the aircraft apart (13.6, 19) | Deconfliction with others (UTM) |
| Coverage silently drops below what was asked | One report per vehicle; `TASK_STATUS_FLAGS_BELOW_MINIMUM` and `TASK_STATUS_FLAGS_COVERAGE_GAP` in every report of the task; reliefs (13.3, 13.4) | The requester's decision to send more vehicles |
| Part of a group is accepted when all of it was needed | `TASK_REQUEST_FLAGS_ALL_OR_NONE`: the manager accepts every task of the group or none (13.5) | The requester's cancellation of the other tasks when one ends before launch |
| A relief launches long after the request | After the start deadline, only a relief for an active task with continuous coverage, in place of a vehicle that was started on it, within the task's time on scene (13.4) | The requester's choice of deadline, and its release of the task |
| A vehicle is asked for a view it cannot give, for example a fixed-wing aircraft asked to hold over a point | The manager uses the geometry its vehicle can hold, with the standoff as a minimum; `required_vehicle_caps` states what the vehicle must be able to do (3) | |
| Aircraft of two managers over one scene (a relief sent as a second task, units of two docks, or a chain of managers) | Each manager separates its own aircraft; each has one altitude layer, which every request for a shared area carries (13.6) | The operators' separation of their aircraft in transit to and from the scene, and UTM between organizations |
| A task circulates between managers | No automatic retry at any hop (10); a manager declines a loop, and the start deadline ends any loop that is not detected (18.2) | |
| A stored plan changes between the request and the launch | The task carries out the plan as the manager held it when the request arrived (3) | Control of the plans at the manager |

Known limits of the design:

- Any holder of a signing key can impersonate any other holder. Authorization by system ID is therefore only as strong as the key management and the network around it. The manager's own limits reduce the consequence of a false request.
- The operator's confirmation stops a false request only when no requester holds the key of the operator's link. With one key for everybody, a requester that is broken into can confirm its own request.
- The start deadline depends on two clocks. A requester whose clock is ahead asks for a later deadline than it means, and the manager cannot tell. A manager whose time source can be spoofed (for example GNSS without integrity checks) should treat its time as uncertain. It should decline requests rather than trust a wrong clock.
- A false report of a vehicle, or a second vehicle with its system ID, holds the vehicle back until a person resolves the conflict (18.2).
- A request declined as not authorized leaves no record. If somebody authorizes its requester before the start deadline, a late copy can still start the task. New requesters are therefore authorized only when the start deadlines of their declined requests have passed.
- An operator who confirms early that a manager's lost store does no harm can be wrong about a request that is still on its way (10). A report of an active task after its final state then shows it (15, rule 6).
- With a crew that launches from its own station, without the manager, the manager cannot stop a launch. The deadline and a cancellation then depend on the crew, which launches only on a current report of the active task (4).
- A task manager is safety-relevant software. Its correctness is not established by conforming to this protocol; the operating organization's safety case covers it.

### 20.2 Security and privacy

Figure 30 shows which requests get through to a task manager.

<p align="center">
  <img src="0023-tasking-protocol/signed.png" alt="A request gets through to a task manager only when it is signed and its requester is on the list">
</p>

<p align="center"><em>Figure 30. What the task manager ignores stays in the dark and gets no answer: a message without a signature, and an old copy, because the manager remembers the time of the latest message from each sender (the times are examples). A request that comes in still has the other checks before it (5); a link that the configuration marks as physically protected needs no signature.</em></p>

- **Authentication.** Links that carry tasks or task commands use MAVLink 2 message signing, which PX4, ArduPilot and QGroundControl implement. Signing authenticates messages; it does not encrypt them. It rejects replays only while the receiver keeps its signing time, also across a restart ([guide](https://mavlink.io/en/guide/message_signing.html#timestamp)). A receiver that hears more than 16 signed components raises the limit of its library (RFC 0022, section 12.2).
- **What must be signed.** A task manager ignores `TASK_REQUEST`, `MAV_CMD_TASK_CANCEL` and `MAV_CMD_TASK_RESPOND` that are not signed. It also takes no operator station (`CONTROL_STATUS`, `HEARTBEAT`), vehicle state (4), time (`SYSTEM_TIME`) or conflict (18.2) from an unsigned message. A crew launches only on a signed report (4). None of this applies to a link that the configuration marks as physically protected.
- **Confidentiality.** MAVLink does not encrypt. Links outside a protected network run over an encrypted, authenticated transport such as a VPN or TLS tunnel.
- **Minimal data.** Messages carry an opaque reference and a target location, never names, phone numbers, addresses, narrative or credentials.
- **Authorization.** Who may request, confirm or cancel comes from control status and the manager's configuration. Where the operator's link has a key that no requester holds, the manager takes confirmations only from that link. The identity of people, approvals, purpose and legal basis stay in the requesting systems and are reachable through the reference.
- **Location of the target.** The target in `TASK_STATUS` can reveal a sensitive place, such as a home. Where the location must not be broadcast, a manager sends `INT32_MAX` in `TASK_STATUS.latitude` and `longitude` on the links where it must not appear. The operator station still needs the target, or the number of the stored plan, to confirm a task (6). Withholding applies on the links that the manager sends on; a router that joins such links carries the target to both. Even without the target, the vehicle's position and its camera's view (`CAMERA_FOV_STATUS`) lead to the place.

## 21. Compatibility and implementation

### 21.1 Compatibility

- All new messages, commands and enums go into development.xml with `<wip since="2026-12"/>`.
- Proposed IDs: messages 523 to 527, commands 5401 and 5402, and protocol capability bit 4194304. At the time of writing these were free in every dialect, in ArduPilot's fork of the definitions and in every open pull request. [RFC 0022](https://github.com/mavlink/rfcs/pull/33) proposes messages 520 to 522 and 528, and commands 5400 and 5403. The maintainers allocate the final values.
- The definitions were checked against the full upstream set (mavlink/mavlink at bff594d, 2026-12-18), on their own and together with those of RFC 0022. The upstream consistency check (`scripts/xml_consistency_check.py`) reports an enum that no field uses, and `TASK_COMMAND_ERROR` therefore needs an allowlist entry.
- Two existing definitions change. The text of `CONTROL_STATUS` in development.xml must allow a task manager that is a system of its own (1), which changes nothing on the wire. `MAV_PROTOCOL_CAPABILITY_TASK_MANAGER` is new in standard.xml, with a wip marker as for `MAV_PROTOCOL_CAPABILITY_GRIPPER`. The next free bit, 2097152, is also proposed in the open [mavlink/mavlink#2624](https://github.com/mavlink/mavlink/pull/2624), so this RFC uses 4194304.
- Discovery also works without the bit (1), so it can be dropped if reviewers prefer not to touch standard.xml.

### 21.2 Extending the definitions

Another dialect, or one deployment for its own use, can add values and bits to the enums of this RFC. mavgen merges the entries of an enum across the files that a dialect includes. The upper part of each range is theirs:

| | These definitions and their revisions | Everybody else |
|---|---|---|
| Values | 0 to 127 | 128 to 254 (255 is never used) |
| Bits of a 32-bit field | 0 to 23 | 24 to 31 |
| Bits of a 16-bit field | 0 to 11 | 12 to 15 |

- **Who takes which.** A published dialect takes the lowest free numbers of that part, private use the highest. Dialects that never share a build or a link can use the same number.
- **More data.** An extension puts them in a message of its own, which names the task by its key (13.7). The messages of this RFC get new fields only in a revision. The checksum does not cover the layout of extension fields, so a receiver could not tell two versions apart.
- **Refinements.** Where a standard value fits, an extension sends it, and puts the detail in its own message. An added reason names the closest standard one in its description, or `TASK_REASON_OTHER`.
- **Shared links.** On a link between two deployments, a sender uses only added values that both define alike. Routers pass every message on unchanged.
- **Lifecycle.** An added state or phase refines a standard one that is not final, and is followed by a standard one. Requesters settle a task only on a final state that they know, so every task still ends in one of the five.

An addition must never make an existing receiver unsafe. A receiver therefore treats a value or a bit that it does not know as this table says:

| Enum | A value or bit the receiver does not know is treated as |
|---|---|
| `TASK_TYPE` | Not supported: the manager declines the request with `TASK_REASON_UNSUPPORTED`, and other receivers show a task of unknown type |
| `MAV_TASK_STATE` | `MAV_TASK_STATE_UNKNOWN`: the outcome is unknown and the vehicle possibly under way (10) |
| `TASK_PHASE` | A phase in progress; `TASK_STATUS_FLAGS_ARMED` and `TASK_STATUS_FLAGS_AIRBORNE` still say whether the vehicle is armed and flies |
| `TASK_REASON` | A reason the receiver cannot name, shown by its number, never `TASK_REASON_NONE`: in `vehicle_reason` it still means that the vehicle no longer serves the task |
| `TASK_ORIGIN` | Origin not stated |
| `TASK_READINESS` | `TASK_READINESS_UNKNOWN` |
| `TASK_ESTIMATE_RESULT` | Not feasible |
| `TASK_LINK_LOSS_ACTION` | Lost-link action unknown |
| `TASK_COMMAND_ERROR` | A failure without a specific reason |
| `TASK_READINESS_FLAGS` | A blocker in `blockers`, and a warning in `warnings` |
| `TASK_STATUS_FLAGS` | A fact the receiver cannot use: shown and logged, never acted on |
| `TASK_REQUEST_FLAGS` | Ignored by the manager. An added flag that changes what the manager does therefore gets a `TASK_FEATURE_FLAGS` bit, which the requester lists in `required_features` (3) |
| `TASK_FEATURE_FLAGS` | Not supported: a request that requires it is declined with `TASK_REASON_UNSUPPORTED` (3) |
| `TASK_VEHICLE_CAP_FLAGS` | For the manager, a capability that none of its vehicles has: it declines the request with `TASK_REASON_UNSUPPORTED` (3). For a requester reading `TASK_MANAGER_INFO.vehicle_caps`, a capability it does not use |
| `TASK_MANAGER_CAP_FLAGS` | A capability the receiver does not use |

### 21.3 Implementation and prototyping plan

Following MAVLink practice, the proposal is prototyped in development.xml before anything is promoted. The author ([TSC21](https://github.com/TSC21)) will open the pull requests for the definitions, and will implement the ground side in QGroundControl:

1. A development.xml pull request with the definitions, a mavlink/libevents pull request with the common events (14), and a mavlink-devguide pull request with the service page.
2. QGroundControl: task confirmation, task status and readiness. QGroundControl creates vehicles only for autopilot components today, so task managers need explicit support.

Today's flight stacks need no new function, because the task manager uses the existing modes and commands of PX4 and ArduPilot. One that adds control status must also let a manager with a system ID of its own command the vehicle (1). A flight controller can host a task manager, but this plan has none.

common.xml holds what at least one core flight stack implements ([MAVLink standard definitions](https://mavlink.io/en/messages/)), and in this plan no flight stack hosts a task manager. What can take its place is a question for the maintainers (see Unresolved Questions).

### 21.4 Interoperability tests

Each test states the inputs and the expected observable result. The first group covers the core and is the place to start. Each other group applies to managers with that part.

<details>
<summary>61 tests in six groups, the core first</summary>

**The core: one manager, one vehicle, one task**

1. **Resend.** A request is sent three times with the same key, revision and fingerprint. One task exists, and every reply shows the same status.
2. **Conflict.** A request is sent again with the same key and revision but a different fingerprint. The task is unchanged, the reply shows the original fingerprint and a conflict event is sent.
3. **Lost reply.** The reply to a request is dropped. A later status query returns the task's real status, and no second task exists.
4. **Unknown key settled.** The request is withheld, the requester cancels the key with `Only If Not Started`, then the request is delivered. The request is answered with `MAV_TASK_STATE_CANCELLED` and no launch, and that status settles the task for the requester.
    - In a second run, the vehicle is under way for the task and the status is lost. A late acknowledgement of another cancellation arrives. The test requester does not take the task for settled.
5. **Invalid requests.** A request without a deadline, or with one further ahead than the manager's `record_retention`, is declined `INVALID`. So are an observation without a target, an area without a radius and a binding altitude without an `observation_altitude`. An area that reaches beyond the geofence is declined with `TASK_REASON_OUT_OF_AREA`.
6. **Deadline.** The preparation is made slow so that the deadline passes before the launch. The task ends `MAV_TASK_STATE_EXPIRED` without a launch. In a second run, the vehicle committed to the task is already under way when the deadline passes. The task expires and the vehicle is not sent.
    - In a further run, the manager commands the launch two seconds before the deadline, and the vehicle needs five seconds to take off. The task goes on, and no final state is reported before the vehicle is back.
    - With a crew that launches without the manager, the task is `MAV_TASK_STATE_ACTIVE` from its acceptance. An Only If Not Started cancellation is refused with `TASK_COMMAND_ERROR_ALREADY_STARTED`. Without a launch, the manager reports `TASK_REASON_DEADLINE` ten seconds before the deadline and `MAV_TASK_STATE_FAILED` at the deadline, and not before. An acceptance in the last ten seconds is declined.
    - The crew launches five seconds before the deadline. The manager withdraws the reason, and the task goes on. In a second run, the requester cancels in those ten seconds. The cancellation counts, whether it arrives before or after the launch is reported.
    - The link of the crew's station is cut. The station does not let the crew launch on a report older than 5 s, dated ahead or without a time. With the vehicle switched off, the manager reports no final state until it hears the vehicle or the operator ends the task. After the operator's command, the final state sets `TASK_STATUS_FLAGS_OPERATOR_CONTROL`.
    - The crew's vehicle lands while the manager does not hear it, so the station still shows the task as active. The crew does not launch again.
    - A crew accepts, leaves its vehicle switched off and never launches, and nobody ends the task. It ends `MAV_TASK_STATE_FAILED` with `TASK_REASON_DEADLINE`, and not with `TASK_REASON_VEHICLE_LOST`.
7. **No time.** The manager loses valid UTC. It reports `TASK_READINESS_FLAGS_TIME` and declines every request with `TASK_REASON_TIME_UNAVAILABLE`. A task that is pending, accepted, or active before the launch ends with that reason after the configured time.
8. **Clock holdover.** GNSS is removed from the manager. The manager keeps accepting requests while its time uncertainty allows, then declines them with `TASK_REASON_TIME_UNAVAILABLE`.
9. **Authorization.** An unauthorized requester is declined `NOT_AUTHORIZED`. A cancellation from a system that is neither the requester nor the operator is refused with `MAV_RESULT_NOT_IN_CONTROL`.
10. **Authority over the vehicle.** A manager has a system ID of its own that the vehicle does not list in `CONTROL_STATUS.gcs_secondary`. It reports `TASK_READINESS_FLAGS_CONFIGURATION` as a blocker and declines a request with `TASK_REASON_NOT_READY`. Once the vehicle lists it, the manager becomes ready.
    - Two managers that are not in a chain report the same vehicle. Each sends the task manager conflict event and reports that vehicle as not ready. Until the conflict is resolved, each declines new tasks for it and does not start it for an accepted one. Without a signature, the same report raises no conflict on a signed link.
11. **Required features.** A request that requires a standoff from a manager that does not apply standoffs is declined `UNSUPPORTED`. So is a request with `TASK_REQUEST_FLAGS_REQUIRE_CONFIRMATION` at a manager without `TASK_MANAGER_CAP_FLAGS_CONFIRMATION`, whatever features it lists.
12. **Two requesters.** A second requester asks the busy manager for a task. It is declined `BUSY`. The second requester uses the first requester's task ID, and each task's events carry its own requester's system and component IDs.
13. **Cancel at each point.** Cancellation before launch gives `CANCELLED` without a launch. Cancellation after launch gives `CANCELLED` after return. Cancellation after arriving on scene gives `COMPLETED` with `TASK_REASON_RELEASED`. A cancellation by the operator with `TASK_REASON_SAFETY` in param 6 ends the task with that reason.
    - A requester with two open tasks sends `MAV_CMD_TASK_CANCEL` with task ID 0. Both end, and another requester's task goes on. Sent again when nothing is open, the command is accepted.
    - The operator accepts a task, and the command is lost. The operator sends task ID 0, and a late copy of the acceptance arrives. No vehicle starts.
    - An operator accepts a task, and another one takes command before the start. The first operator sends task ID 0 and then takes the command back. The vehicle does not start, also when a late copy of the first acceptance arrives.
14. **Broadcasts and unused parameters.** A `TASK_REQUEST` or a task command sent to system or component 0 changes nothing. A `MAV_CMD_TASK_CANCEL` with 0 in param 7 is accepted, and one with 1 there is denied.
15. **Operator takeover.** The operator changes mode during the task. The manager sets `TASK_STATUS_FLAGS_OPERATOR_CONTROL`, stops steering and does not take control back. When the operator then leaves the arrival radius to follow what happens, the phase stays `TASK_PHASE_ON_SCENE`.
    - In a second run, the operator pauses the vehicle from a ground station, and its mode does not change.
    - In a third run, the link holds a steering command back until after the takeover. It has no effect, and the operator keeps control. In a fourth run, the link stalls, the operator only pauses the vehicle, and the link recovers. No steering command arrives after the pause.
16. **Failsafe.** A low-battery failsafe triggers on scene. The task reports `TASK_PHASE_RETURNING` with `TASK_REASON_ENERGY`, then a terminal state only after landing and disarming. In a second run, a location update arrives in the second in which the failsafe starts. The vehicle still returns.
17. **Kinds of vehicle.** A fixed-wing aircraft asked for a 50 m standoff orbits at its minimum turn radius and reports `TASK_PHASE_ON_SCENE`. A VTOL aircraft that transitions near the launch site reports `TASK_PHASE_LAUNCHING` until its transition to forward flight ends. It reports `TASK_PHASE_LANDING` from its approach through its transition back to hover.
    - An aircraft sent to an area reports `TASK_PHASE_ON_SCENE` once it reaches the area. With a standoff wider than the area, it does so at the standoff.
    - An aircraft that lands at an alternate instead of its planned runway reports `TASK_STATUS_FLAGS_LANDED_AWAY`. A ground vehicle that reports no landed state goes through the same phases and never sets `TASK_STATUS_FLAGS_AIRBORNE`.
18. **Restart.** The manager restarts mid-task, with and without persistent records. In both runs, the revision in force stays, status continues with increasing sequence numbers, and a release still brings the vehicle back. A task that had reached the scene ends as `MAV_TASK_STATE_COMPLETED`.
    - While the manager is down, the vehicle carries out the whole task and is back at rest before the start deadline. The manager ends the task and does not launch again. The same holds for a plan with a stop at the vehicle's own dock.
    - The manager restarts while it steers the vehicle with commands. It does not set `TASK_STATUS_FLAGS_OPERATOR_CONTROL`, and a release brings the vehicle home. When it restarts after the operator has paused the vehicle, it does not steer the vehicle.
    - A manager without persistent records restarts after the task has ended and its start deadline has passed. Queries return `MAV_TASK_STATE_NO_RECORD`, and a `TASK_MANAGER_STATUS` with the new record horizon is sent at once. An Only If Not Started cancellation of the lost key is reported with `TASK_STATUS_FLAGS_RECORDED_UNKNOWN`. In another run, a late copy of the request is declined instead. The test requester takes either final state for settled, and records that the task may have been carried out.
    - The manager starts without its store, and in another run with an older copy of it, while the vehicle is out. It gives no final state and accepts no task until the vehicle is settled and `record_retention` has passed, or the operator confirms both. It refuses the question for all open tasks. A late copy of a request that it had declined starts nothing.
    - In a further run without persistent records, the manager restarts before the start deadline and the request is sent again. The manager answers with the status of the task it has, and no second vehicle launches.
19. **Contact loss.** The manager loses its link to the vehicle. Status keeps the last known phase with `TASK_STATUS_FLAGS_VEHICLE_CONTACT_LOST`, and does not advance.
20. **Requester cut off.** The requester's link is cut for ten minutes while the operator keeps control. The task continues unchanged. When the link returns, the requester recovers the task's status and the missed events.
21. **Heartbeats on a shared link.** A requester's heartbeats reach the vehicle while the operator station's link is cut. The vehicle takes its lost-link action after `link_loss_timeout`. In a second run, a manager's messages reach it in the same way, and the vehicle does the same. The test runs with PX4, which goes by `MAV_TYPE`, and with ArduPilot, which goes by the system ID (1; 15, rule 10).
    - The operator station is switched off after the acceptance, while the vehicle is still off in its dock. The vehicle is switched on and does not launch. The task starts once the station is connected to the vehicle and the manager hears it, or expires.
    - In a further run, only the link between the station and the manager is cut. The manager still hears the station through the vehicle, and the task starts.
22. **Late joiner.** A new ground station requests all task statuses and the manager status. It reconstructs the current tasks and readiness without waiting for changes. When no task is open, it gets one report with task ID 0 and the requester IDs that it asked for.
23. **Delay, reordering and duplicates.** An emulated link delays messages by 0 to 120 s, reorders them and duplicates some. Each key yields one task, and no task starts after its deadline. Receivers apply status reports in sequence order.
    - In a second run, the link between a manager and its vehicle fails just before the launch, and holds messages back until after the deadline. The vehicle does not launch when the link returns.
24. **Limited link.** The requester lowers the status rates with `MAV_CMD_SET_MESSAGE_INTERVAL`. Every change of state still arrives. Readiness turns unknown when its validity passes without a newer status.
25. **Old, future and replayed messages.** A status with an old or future `time_unix_usec` is shown as stale or flagged. A recorded signed request replayed later is rejected by signing or answered as a resend.
26. **Unknown values.** A receiver gets a `TASK_STATUS` with a `state` it does not know. It shows the task's outcome as unknown with the vehicle possibly under way.
    - A request of a type from another dialect arrives without its message, and in a second run with a message of another fingerprint. At a manager that knows the type, the task stays `MAV_TASK_STATE_RECEIVED` until the right message arrives. A manager that does not know the type declines the request.

**Optional parts for one vehicle**

27. **Operator decline and expiry.** The operator declines with a reason. The task ends `DECLINED` with that reason. In a second run, the operator does not answer before the deadline. The task ends `EXPIRED`, the unit reports `TASK_READINESS_FLAGS_OPERATOR`, and a further request is declined `STAFFING`. A confirmation from a station that is not in control is refused with `MAV_RESULT_NOT_IN_CONTROL`. So is one that arrives with the operator's system ID on the requester's link, when the two links have different keys.
    - An operator has accepted one task and misses the next. The first one still starts, and its vehicle still leaves a stop.
28. **Revision changed during confirmation.** The requester updates a pending task while the operator reviews it. The operator's response for the older revision is refused with `TASK_COMMAND_ERROR_REVISION_CHANGED`.
    - In a second run, revision 2 arrives first. The task ends, its start deadline passes, and the manager restarts without its record. Revision 1 then arrives and is declined, because an update cannot change the deadline.
    - Another operator takes command after the acceptance and before the start. The vehicle starts only after that operator's answer.
29. **Stored plan.** A request names a stored plan that the manager holds, and the status carries its number while the operator decides. The vehicle carries it out, reports `TASK_PHASE_ON_SCENE` from the start of the plan, returns at its end, and the task ends `COMPLETED` with `TASK_REASON_DONE`. A change of the stored plan after the request does not change the task.
    - In a second run, the vehicle must return for energy before the end. The task ends `FAILED` with `TASK_REASON_ENERGY`, and no other vehicle takes the plan over.
    - The plan contains a stop at which the vehicle lands, disarms and is loaded, and the start deadline passes meanwhile. The manager arms the vehicle again. The task goes on in `TASK_PHASE_ON_SCENE`, without `TASK_STATUS_FLAGS_LANDED_AWAY`. In a further run, the requester cancels during the stop. The vehicle comes home, and only then does the task end.
    - The vehicle's battery is changed at a stop. The vehicle leaves only once the operator station is connected to it again. When the manager loses valid UTC during the stop, the vehicle still goes on.
    - A blocker holds the vehicle at its stop, or it is switched off there, for longer than the configured time. The task ends there with the matching reason, and not with `TASK_REASON_VEHICLE_LOST`. In a further run, the link drops in the moment in which the manager lets the vehicle leave. No final state comes while the vehicle may be under way.
    - The operator sends `MAV_CMD_TASK_CANCEL` with task ID 0 while the vehicle stands at the stop. It stays there until the operator sends it home, also when one station is both requester and operator. A vehicle that halts in the air at its stop comes home at once.
    - A request for a plan the manager does not hold is declined `UNSUPPORTED`. One without `stored_plan_id` or with a binding altitude is declined `INVALID`.
30. **Plan visibility.** A manager that carries out a task as a mission plan reports a `plan_id` equal to the vehicle's `MISSION_CURRENT.mission_id`. A replan after a location update changes it. With ArduPilot, which sends no plan identifiers (December 2026), `plan_id` is 0.
31. **Binding altitude.** A request that lists `TASK_FEATURE_FLAGS_OBSERVATION_ALTITUDE` with an altitude the manager cannot fly is declined `AIRSPACE`. Without the bit, the manager lowers the altitude to its limit.
    - An aircraft with a binding altitude is at that altitude from 500 m before the scene until 500 m after it. One that loses its link there leaves the scene without a climb.
    - Two managers get requests for one scene on a slope, with targets at different heights. Their aircraft are apart by the agreed separation, measured above mean sea level. The requester then moves one of the targets to higher ground, and the update for the other is lost. The separation stays.
32. **Updates.** A location update while en route is applied and reported with the new revision. An update to a task that is not updatable, or one with another start deadline, is not applied, and an event says so. Nor is one that moves the target of a confirmed task by 5 km, or makes ten hours of its ten minutes on scene. When the upload of a new plan is cut in the middle, the vehicle never flies a mix of the two plans.
33. **Preemption.** A preempting request from the requester of the active task replaces that task, and the vehicle does not return in between. One that names another requester's task is declined `INVALID`. In a second run, the requester also releases the old task while the operator decides. The new task takes the vehicle over on its way back.
    - In another run, the old task is only accepted, and its dock still opens. The new task takes the vehicle over, and nothing launches for the old one. The same holds for both older tasks when a third one replaces the second before its start.
    - In a third run, the operator ends the old task, and the preempting request reaches a manager that accepts tasks on its own. It is declined `BUSY`, and the vehicle returns. The same holds when the requester had ended the old task before the operator did.
    - In a fourth run, the old task has just ended when the request arrives. The request is handled like any other.
    - The operator accepts the new task and takes direct control before it starts. The station does not repeat the acceptance, and the manager does not steer the vehicle.
    - An update of the new task is applied, although the old one is over.
34. **Estimates.** Estimates for points inside the operating area return `TASK_ESTIMATE_RESULT_FEASIBLE` with an arrival time. Estimates for points outside it return `TASK_ESTIMATE_RESULT_NOT_FEASIBLE` with `TASK_REASON_OUT_OF_AREA`. An estimate for a stored plan gives its number and the distance to its start. An estimate starts nothing and reserves nothing.

**A manager with several vehicles**

35. **Fleet readiness.** A fleet of three vehicles has one charging and one in maintenance. It reports `vehicle_total` 3, `vehicle_ready` 1, readiness `TASK_READINESS_READY` and no blocker. With weather over its only site, it reports the weather blocker. A fleet of one type reports that `vehicle_type` before it chooses a vehicle.
36. **Estimates from a fleet.** An estimate from a fleet with two ready vehicles reports `vehicle_available` 2. It also reports the arrival time and type of the vehicle that would arrive first. Asked with `TASK_VEHICLE_CAP_FLAGS_HOLD_POSITION` in param4, the estimate counts only vehicles that can hold their position.
37. **Required capabilities.** A fleet with a fixed-wing aircraft and a multirotor gets a request with `TASK_VEHICLE_CAP_FLAGS_HOLD_POSITION`. The multirotor carries it out, and its report gives its `vehicle_type`. The same request to a fleet of fixed-wing aircraft only is declined `UNSUPPORTED`. A request with a required bit the manager does not know is also declined `UNSUPPORTED`.
38. **Capability discovery.** A fleet of a multirotor with a thermal camera and a fixed-wing aircraft reports `TASK_VEHICLE_CAP_FLAGS_HOLD_POSITION` and `TASK_VEHICLE_CAP_FLAGS_THERMAL` in `TASK_MANAGER_INFO.vehicle_caps`. A request that requires `TASK_VEHICLE_CAP_FLAGS_SPOTLIGHT` is declined `UNSUPPORTED`.
39. **Launch docks.** A request whose `launch_system_ids` lists only a dock whose vehicles are all committed to other tasks is declined `BUSY`. A request whose `launch_system_ids` lists only docks of other managers is declined `UNSUPPORTED`. A request that lists a dock whose free vehicle is already under way can be served by that vehicle.
40. **Fleet link loss.** One failure cuts the manager and the operator stations off from the vehicles while three aircraft are on scene. All three return under their lost-link actions. Each uses an altitude or a holding point that no other aircraft of the manager uses. On scene, none of them is above its own return altitude. With closed docks, each lands at a place of its own. In a layer with a binding altitude, all three return at one altitude, and their routes do not meet.

**Several vehicles for one task**

41. **Several vehicles.** A request with `vehicle_min` 2 reaches a fleet manager with three ready vehicles in one dock. There are two assignments, each with its own report and `vehicle_count` 2, and the task's fields are identical in both. The vehicles launch one bay at a time, and the task is active from the first vehicle's arming.
    - A stored plan with `vehicle_max` 2 is declined `INVALID`.
    - In a second run, the deadline leaves time for only one launch from the dock, and the request is declined with `TASK_REASON_DEADLINE`.
    - In a third run, with `TASK_REQUEST_FLAGS_REQUIRE_CONFIRMATION`, the operators do not answer until the second launch can no longer meet the deadline. The task is declined with `TASK_REASON_DEADLINE`, and no vehicle launches.
    - The manager restarts right after it has started the second vehicle, and the requester ends the task. No final state comes before that vehicle is at rest. After another restart, a vehicle that its operator landed is not replaced.
42. **Older manager.** A request with `vehicle_min` 2 that requires `TASK_FEATURE_FLAGS_VEHICLE_COUNT` reaches a manager that does not apply it. The request is declined `UNSUPPORTED`, and no vehicle launches.
43. **Below the minimum.** One of two vehicles has a failsafe and no other can launch. Its report ends with `vehicle_reason` `TASK_REASON_FAILSAFE`, and every report of the task sets `TASK_STATUS_FLAGS_BELOW_MINIMUM`. The other vehicle keeps serving the task. When the requester lowers `vehicle_min` to 1, the flag clears. A receiver that gets a `vehicle_reason` it does not know shows that vehicle as no longer serving the task.
    - The operator of one of two vehicles disarms it on its pad. The manager launches it again neither with a new assignment nor for another task, until a person has cleared it.
44. **Reports between assignments.** An accepted task's only vehicle fails its launch checks, and another becomes ready more than 10 s later, before the deadline. The ended report keeps arriving at 0.2 Hz until the new assignment's report does, and then stops.
45. **Confirmation of a later vehicle.** In an accepted task with `vehicle_max` 3, a third vehicle is proposed. Its report sets `TASK_STATUS_FLAGS_AWAITING_CONFIRMATION` until its operator answers. A response that names a vehicle that never had an assignment in the task is refused with `TASK_COMMAND_ERROR_NOT_ASSIGNED`. A request with `vehicle_min` 0, `vehicle_max` 2 and `TASK_REQUEST_FLAGS_REQUIRE_CONFIRMATION` stays pending until an operator accepts a vehicle. When another operator takes command of an accepted vehicle, it starts again only after that operator's answer.
46. **Several operators.** Two vehicles of one task are under two operators. Each operator accepts their own vehicle. One operator's `MAV_CMD_TASK_CANCEL` with param 5 = 0 returns only their vehicle, with `vehicle_reason` `TASK_REASON_CANCELLED_BY_OPERATOR`, while the task goes on. No other vehicle is assigned in its place. A late copy of an earlier acceptance with param 7 = 0 then accepts no vehicle that is proposed after that command. With `vehicle_min` 2 and both operators declining, the task is declined with the last operator's reason.
    - An operator has accepted the task for every vehicle, and their vehicle has come home. The operator sends `MAV_CMD_TASK_CANCEL` with task ID 0. No other vehicle under their command launches for the task without a new answer. The same holds when they cancel the task by its key.
    - In a further run, one operator takes direct control of their vehicle, and the requester ends the task. The other vehicle comes back while the first is still out, and the terminal report sets `TASK_STATUS_FLAGS_OPERATOR_CONTROL`.
47. **Release one vehicle.** A task with `vehicle_min` 1 and `vehicle_max` 2 has two vehicles on scene. The requester releases one of them. That vehicle returns with `vehicle_reason` `TASK_REASON_RELEASED`, and no other vehicle is assigned to the task, also before the start deadline. With one vehicle still serving, the task is not below `vehicle_min`, and no report sets `TASK_STATUS_FLAGS_BELOW_MINIMUM`. Releasing the other ends the task as `MAV_TASK_STATE_COMPLETED` with `TASK_REASON_RELEASED`, and no report after this second release sets `TASK_STATUS_FLAGS_BELOW_MINIMUM`.
48. **Vehicle count updates.** An update that lowers `vehicle_max` returns the extra vehicle with `vehicle_reason` `TASK_REASON_RELEASED`. After the deadline, an update that raises `vehicle_min` is not applied, and the task update not applied event is sent. With `vehicle_min` 2, a new target that one of three vehicles cannot reach is applied, and that vehicle returns.
    - With `vehicle_min` 1, one operator has accepted at one target, and another one at a later one. An update beyond the first operator's limit returns the first vehicle.
49. **Preemption with several vehicles.** A preempting task with `vehicle_max` 1 takes over one of two vehicles. The other returns, and the old task ends with `TASK_REASON_PREEMPTED` only once that vehicle is settled. Cancelled on the way, the new task ends only once the vehicle it took over is at rest.
50. **Continuous coverage.** With `TASK_REQUEST_FLAGS_CONTINUOUS`, a vehicle on scene nears its energy reserve after the start deadline. A relief launches, and the leaving vehicle departs only after the relief reports on scene with the target in view. With the relief held on the ground, the leaving vehicle still departs at its energy reserve. In that case, every report of the task sets `TASK_STATUS_FLAGS_COVERAGE_GAP` until the relief is on scene.
    - A request with continuous coverage and `on_scene_duration` 0, or for a stored plan, is declined `INVALID`. One with `vehicle_min` 0 to a unit with one suitable vehicle is declined `UNSUPPORTED`.
    - In a further run, the requester releases the leaving vehicle while its relief is on its way. The relief continues and reports on scene, and no other vehicle is assigned in the released vehicle's place. In another, the relief is still preparing in its dock: it launches and takes that place.
    - The link to a vehicle on scene is cut. Its phase stays `TASK_PHASE_ON_SCENE`, and every report of the task sets `TASK_STATUS_FLAGS_COVERAGE_GAP` until enough vehicles are heard on scene.
    - With one of two vehicles on scene, the other fails on its way after the start deadline. A relief takes its place. Released by the requester before that, it gets none.
    - Two crews launch from their own stations. The relief is proposed before the first vehicle must leave, and the first crew brings its vehicle back once the relief is on scene.
51. **Assignment limit.** A task with continuous coverage reaches 255 assignments. It makes no further assignment, and sets `TASK_STATUS_FLAGS_BELOW_MINIMUM` when its vehicles leave.
52. **Groups.** In a group without all or none, cancelling one task leaves the others unchanged. A task whose `group_size` differs from the others, or that sets `TASK_REQUEST_FLAGS_ALL_OR_NONE` without a group, is declined `INVALID`.
53. **All or none.** A group of three tasks sets `TASK_REQUEST_FLAGS_ALL_OR_NONE`, and the manager can serve two of them. All three end `MAV_TASK_STATE_DECLINED`, with `TASK_REASON_GROUP` where no reason of their own applies. In a second run, the third task is withheld past the earliest deadline of the group. The result is the same, except that the task whose deadline passed ends `MAV_TASK_STATE_EXPIRED`. The third task, when it arrives for a group already decided, is declined with `TASK_REASON_GROUP`.
    - In a third run, the manager restarts while it accepts a group. Afterwards, either every task of the group is accepted or none.

**Several managers**

54. **No conflict in a chain.** A chained manager that reports a downstream vehicle in its `TASK_STATUS` causes no conflict at the manager that commands that vehicle. Its final reports after the task ends raise no conflict either. The same holds when a third manager stands between the two, also for a late report of that manager after the task has ended.
55. **Chained manager.** A coordinator sends a task to a site manager with the same deadline and reference. The coordinator reports the site manager's assignment as its own.
    - When the site manager's reply is lost, the coordinator reconciles with it and sends the task to no other manager.
    - A copy of the task that the site manager sends back to the coordinator is declined `INVALID` as a loop. A task with the same reference and target from another requester, or for another stored plan under the same reference, is handled as a separate task.
    - The site manager raises no conflict for the coordinator's reports of its vehicle, also after the assignment has ended.
    - The coordinator passes an update on, and reports the new revision once the site manager does. With parts at two site managers it does not apply the update, and an event says so.
56. **Cancellation in a chain.** The site manager's task has not started. An Only If Not Started cancellation at the coordinator is answered at once with `TASK_COMMAND_ERROR_OUTCOME_UNKNOWN`. Once the site manager reports its task as cancelled, a repeat is accepted, and the coordinator's task ends as cancelled.
    - With the coordinator cut off after the site manager accepted the task, the coordinator's task is active as a precaution. The cancellation is answered the same way, also when it is repeated, and stays in force. The coordinator's task neither expires nor ends while the outcome is unknown.
    - The coordinator starts without its store while the site manager's vehicle is out for its task. It gives no final state until `record_retention` has passed and the site manager has reported that no task of the coordinator is open. An acknowledgement without a report does not end the wait.
    - The coordinator restarts after it sent the task, and again after it passed a cancellation on. It asks no other manager.
    - A cancellation with task ID 0 at the coordinator ends the tasks of its sender. At the site manager, the coordinator's tasks for other requesters go on.
    - A cancellation without Only If Not Started is accepted at once. When the site manager cannot be reached, the coordinator's task does not end until the forwarded cancellation has arrived and the site manager has answered.
57. **Mixed answers in a chain.** A coordinator sends the two parts of a task for two vehicles (`vehicle_min` 2) to two site managers.
    - The coordinator forwards an Only If Not Started cancellation while neither reports its task as started. One site manager cancels its part, and the other's task starts before the cancellation reaches it. A repeat at the coordinator is refused with `TASK_COMMAND_ERROR_ALREADY_STARTED`. The cancelled part ends with `vehicle_reason` `TASK_REASON_CANCELLED_BY_REQUESTER`, and the task goes on with the part that started, with `TASK_STATUS_FLAGS_BELOW_MINIMUM`.
    - In a second run, a downstream task is already active, and the coordinator refuses at once without forwarding the cancellation.
    - In a third run, a site manager has accepted its part and then cannot be reached, so that part is active only as a precaution. The coordinator forwards the cancellation, keeps it in force and answers every repeat with `TASK_COMMAND_ERROR_OUTCOME_UNKNOWN`.
58. **Chained continuous coverage.** A coordinator serves a continuous task through a site manager. The site manager's reliefs after the deadline appear as new assignments of the coordinator's task. The coordinator sends no new downstream task after the deadline.

**Docks**

59. **Recovery at another dock.** A task names a recovery dock that is not the launch dock. Before the launch, the manager assigns the vehicle a bay there and moves its home position to that dock. When the vehicle loses all links on scene, it returns to that dock. In a second run, the vehicle then launches from its first dock again and returns there.
60. **Dock conditions in readiness.** The condition behind each row of the table in section 19 is created in turn. The manager reports what the row gives before any request comes, and declines a request with the matching reason (5).
    - A dock does not hear a nearby one. Its manager reports `TASK_READINESS_FLAGS_DOCK` as a warning while another bay can launch, and as a blocker when none can.
    - The vehicle is under way, and its empty bay shows `DOCK_BLOCKER_FLAGS_VEHICLE_ABSENT`. The manager does not report `TASK_READINESS_FLAGS_NO_VEHICLE`.
    - After a recovery, the dock reports its cover closed and the vehicle present. The task does not end until the dock reports the vehicle secured, or the configured time has passed.
61. **A vehicle switched off in its dock.** After a task that ended without a fault, the dock switches the vehicle off. A day later, the manager still reports `TASK_READINESS_READY`, and accepts a request with `TASK_STATUS_FLAGS_CONDITIONAL`. The checks run once the dock has switched the vehicle on. When one fails, the task ends as failed.

</details>

# Alternatives

## Task messages for one application

Each application could define its own request and status: a response request for public safety, an inspection order for utilities, a patrol order for security. The software that asks differs, but it needs the same guarantees. MAVLink services are named for what they do (camera, gimbal, winch, illuminator). What is specific to one use stays in its profile, as [RFC 0021](https://github.com/mavlink/rfcs/pull/32) does for drone as first responder.

## Requesting a task with a command

A command (for example a `MAV_CMD_DO_TASK` sent with `COMMAND_INT`) would reuse the command protocol and its acknowledgements. It does not fit:

- A request needs more than seven parameters, among them a 64-bit UTC deadline and a reference of 32 characters (3).
- `COMMAND_ACK` answers one transmission on one link. A task lives for an hour, outlives links and restarts, and changes state many times, so its status needs its own message.
- The command protocol has no identity that survives a lost acknowledgement and a restart. `command_opaque_id` ([mavlink/mavlink#2458](https://github.com/mavlink/mavlink/pull/2458)) correlates a command with its acknowledgement, and lets the recipient recognize a resend for up to 60 seconds. It is not a durable task identity.

The short actions on an existing task (cancel, confirm) are commands, because they fit the command protocol well.

## The requester steers the vehicle directly

A requester could upload a mission, start one that the vehicle holds (`MAV_CMD_MISSION_START`), or send `MAV_CMD_DO_REPOSITION` and `MAV_CMD_DO_ORBIT`. That puts vehicle control in software that does not know the vehicle's limits, terrain, geofence, energy or launch site. That software is also not the vehicle's operator.

This approach has no deadline, no decline with a reason, no confirmation and no lifecycle beyond mission progress. After a lost acknowledgement, the requester cannot find out whether the vehicle started. Two requesters would also overwrite each other's missions. A task manager may use these interfaces internally (13); the requester states the intent.

## Task identity assigned by the manager, or a UUID

- **Manager-assigned IDs.** The requester learns the ID only from the reply. If the reply is lost, the requester can neither ask about the task nor cancel it. That is the situation in which a second vehicle gets sent.
- **UUIDs.** A 128-bit identifier is globally unique, but it does not fit command parameters and adds 12 bytes to every message. It also adds little inside one MAVLink network, where the requester's system and component IDs already scope the key. Records that leave the network add the manager's identity and the UTC time.

## A relative deadline

A time to live counted from reception ignores the time spent before reception, in queues and gateways, which is the delay that matters. A time to live counted from sending needs the receiver to know when the request was sent, which is an absolute time again. A budget that each gateway decrements would need every bridge, cloud service and queue to implement it.

The only form that bounds the whole path is an absolute UTC deadline that the receiver enforces, declining explicitly when it has no valid time. RFC 9 ([mavlink/rfcs#9](https://github.com/mavlink/rfcs/pull/9), 2018) proposed stamping commands with vehicle time and UTC for the same reason. It was closed in 2019 without adoption. This proposal applies the idea only to the start of a task, enforced by the receiver, and fails safe without valid time.

It relies on synchronized clocks. That holds where vehicles and managers keep GNSS time, the requesting systems keep network time, and the deadline is coarse.

Message signing does not provide this bound. It drops old copies of a signed message, but it sees only the MAVLink part of the path. A request that waited in a queue or a cloud service before a bridge turned it into a MAVLink message carries a fresh signature.

## Launch readiness from events and arming checks only

The events interface can report a state as well as a change. Its [health and arming checks](https://mavlink.io/en/services/events.html) are a report made of events: a summary, and one event for each problem, sent again whenever the result changes. [mavlink/mavlink#1305](https://github.com/mavlink/mavlink/issues/1305), a proposal for pre-arm status, was closed in November 2026 because events cover that case. Readiness could be a second report of this kind. It would be easier to extend, because a new cause needs a new event and no change to a message.

Readiness differs from arming checks in four ways:

- **Who reads it.** Scheduling and dispatch software compares units by numbers and fixed classes: how soon, how far, for how long, and what prevents it. Without the metadata of the sending component, a receiver knows only the number of an event.
- **Who has just connected.** A report made of events is sent on a change or on request. So a requester that connects must ask every unit for one. `TASK_MANAGER_STATUS` repeats, and states how long it may be relied on.
- **What a lost message costs.** A report of several events can be used only when all of them have arrived. The status is complete in one message of 49 bytes, which suits a slow link.
- **What it covers.** Arming checks belong to one flight stack. Readiness adds the weather, airspace, the operator, maintenance, the unit's other tasks and a dock, which no flight stack knows.

The proposal therefore uses both. The status gives the numbers and a short list of classes. Events carry the changes and the detailed causes behind a class (12, 14), so a new cause needs no change to these definitions. A new class is safe as well, because a receiver treats a blocker it does not know as a blocker (21.2).

## Canceling with COMMAND_CANCEL

`COMMAND_CANCEL` cancels a long-running command in progress. A task is not a command in progress. It may wait in a queue, wait for the operator, be under way, or be unknown to the manager (a request that has not arrived). Cancellation must work by task key in every one of these cases, including recording a key the manager has never seen. PX4, ArduPilot, QGroundControl, Mission Planner and MAVSDK do not implement `COMMAND_CANCEL` today.

## Confirmation through arm authorization

`MAV_CMD_ARM_AUTHORIZATION_REQUEST` lets a vehicle ask an external authority before arming. Using it for the operator's decision would place the decision at arming, after the vehicle or its dock has prepared. The direction would also be wrong: the vehicle asks, and the request carries no task. The operator decides on the task before anything moves.

## Component metadata instead of an information message

`TASK_MANAGER_INFO` could be a component metadata file (JSON over MAVLink FTP). Metadata suits static descriptions with rich, vendor-specific detail. A requester checks a manager's capabilities before it sends a request. It must be able to do so without FTP and JSON parsing, over limited links, and from a bridge that is not a ground station.

## A flag that turns a task request into an estimate

`TASK_REQUEST` with an "estimate only" flag would reuse the request's fields. A manager that does not know the flag would launch. A message that can start a launch must never gain a flag that makes it harmless, because older receivers ignore flags they do not know. An open draft RFC on fence altitudes ([mavlink/rfcs#29](https://github.com/mavlink/rfcs/pull/29)) records the same risk. In that case, an older flight stack accepts a command with new parameters and does not act on them. Estimates therefore use `MAV_CMD_REQUEST_MESSAGE`, which starts nothing.

## Reserving a unit with an estimate

An estimate could hold the unit for a short time, like the first phase of a two-phase commit. This would let a requester compare units and then confirm one. A hold that is never confirmed (the requester chose another unit, or the link dropped) blocks a unit when it may be needed. It also needs its own expiry and cancellation. Pending confirmation already gives a short, visible hold once a request is sent.

## The route inside the task status

`TASK_STATUS` could carry the route. That duplicates the mission protocol, which already transfers plans with flow control and identifies them (`MISSION_CURRENT.mission_id`). The task status links to the plan with `plan_id` instead.

## The route inside the request

A request could carry the inspection or survey route itself. That needs a transfer with flow control for every request, and the manager would check a new route each time it is asked to launch. A stored plan is checked once, by the people responsible for it, and then started by number.

## Letting the requester set the lost-link behavior

A request could say what the vehicle does if a link is lost. The vehicle's lost-link action is set before launch, under the operator's authority and often as a condition of the operating authorization. So a requester must not change it per task. The manager reports it (`TASK_MANAGER_INFO.link_loss_action`), and the requester plans around it.

## Prefixed names

The messages could carry a longer prefix, such as `REMOTE_TASK_REQUEST`, because "task" is a common word in a namespace that every MAVLink system shares. This proposal keeps the short names because the service is meant as MAVLink's general way to task an automated unit, as `MISSION_*` is for missions. The maintainers may prefer a prefix before promotion.

One enum has a prefix, `MAV_TASK_STATE`, because TASK_STATE and TASK_STATE_UNKNOWN are names in the Windows SDK ([taskschd.h](https://learn.microsoft.com/en-us/windows/win32/api/taskschd/ne-taskschd-task_state)).

## Only a number of vehicles, or only groups of tasks

A task could only take a number of vehicles, or a requester could send one task per vehicle and group them. The two serve different needs (13.3, 13.5). A number alone cannot state different intents, which the requester wants to follow, change and end one by one. Groups alone would leave the requester to replace vehicles itself, without the manager's knowledge of their energy and readiness.

## Naming the vehicle in a request

A request could name the vehicles that carry it out. A named vehicle that is not ready would hold up the task while another could do it. Only the manager knows the state of each (13.2). A requester that needs to limit the choice names the docks the vehicles may launch from (`launch_system_ids`).

## A list of vehicle types in a request

A request could name the kinds of vehicle it accepts, such as multirotors or VTOL aircraft. The kind is only a proxy for what the task needs. A steady close view needs a vehicle that can hold its position, which a VTOL aircraft can do and a fixed-wing aircraft cannot. A thermal view needs a thermal camera, which no kind of vehicle implies. Required capabilities (`required_vehicle_caps`) state the need itself, and a new kind of vehicle needs no change in requesters.

## Messages between vehicles

The vehicles of a task could exchange messages with each other directly, for example to share their positions. In this proposal the manager coordinates its vehicles through each vehicle's normal modes and commands and keeps them separated. The vehicles need nothing new, and the protocol defines no messages between them.

## A custom value with its own field

Each enum could have one value that means custom, with a separate field for the custom code, as `HEARTBEAT` pairs `base_mode` with `custom_mode`. That adds a field to every message that carries an enum. A receiver that does not know the custom code still cannot tell what is safe. Reserved ranges with a fixed rule for unknown values need no extra field (21.2).

## A store-and-forward transport layer

A delay-tolerant transport, with store-and-forward and custody transfer, could carry requests over intermittent links. The properties that matter for safety come from the messages themselves (idempotent keys, a deadline enforced by the receiver, reconciliation by key). They hold over any transport, including such a layer where a deployment uses one. So the protocol does not need one.

## An existing job interface

Other fields have interfaces for asking robots to work. They run above MAVLink, over MQTT, web services or robot middleware, and none of them reaches a unit that speaks only MAVLink. The design follows what they have in common:

| Interface | What this proposal shares with it |
|---|---|
| [VDA 5050](https://github.com/VDA5050/VDA5050/blob/main/VDA5050_EN.md) 3.0.1, orders for mobile robots | The sender chooses the order ID; a repeat with the same content is ignored, and one with different content is an error; a cancelled order never comes back |
| [Open-RMF](https://github.com/osrf/ros2multirobotbook/blob/master/src/task_new.md), fleets of robots in buildings | The requester's own `request_id`; estimates before a dispatch; the state of finding a robot apart from the state of doing the work |
| [OGC Sensor Planning Service](https://docs.ogc.org/is/09-000/09-000.pdf) 2.0, tasking of sensors | Request states apart from task states; "feasible" is no promise; new states refine known ones |
| DJI FlightHub 2, operations software for docks: [plans](https://fh.dji.com/user-manual/en/task-plan-library/single-dock-plan-library.html) and [relays](https://fh.dji.com/user-manual/en/real-time-project-information/relay-task.html) | A plan that cannot start by its latest start time fails; a relief takes over before the first aircraft leaves |

VDA 5050 has no start deadline and leaves timeouts to the sender. This proposal puts the deadline in the request, because the sender of a MAVLink request can be cut off while the request still waits.

# Unresolved Questions

**The core**

- [ ] **Promotion without a flight stack.** common.xml holds what at least one core flight stack implements. In this plan the task manager runs outside the flight stack (21.3). Can implementations of a task manager and of a ground station take the place of a flight stack here?
- [ ] **Control status.** `CONTROL_STATUS` calls the systems in `gcs_secondary` connected ground stations. Should it allow a task manager there (1)? How does the vehicle know a manager that sends it no `HEARTBEAT`, and how does it watch the link of `gcs_main` alone? ArduPilot's draft meets the second question too ([ArduPilot#33332](https://github.com/ArduPilot/ardupilot/pull/33332)). May a task manager on the vehicle accept a `TASK_REQUEST` from a system that is not in control of the vehicle? Is `gcs_main` the right place to take the operator from, with a configured list as the fallback?
- [ ] **What the status repeats.** `TASK_STATUS` repeats 58 of its 97 bytes at 1 Hz although they do not change while a revision is in force. The reference and the target alone have 44. They could move to a message of their own, sent on request and on a change, and leave 39 bytes. It could also carry what the operator cannot see before confirming: altitude, standoff, time on scene, number of vehicles and origin. The reply to a request would then be two messages: is that better?
- [ ] **System IDs wider than 8 bits.** PX4 ([PX4-Autopilot#29366](https://github.com/PX4/PX4-Autopilot/pull/29366)), ArduPilot ([ArduPilot#33734](https://github.com/ArduPilot/ardupilot/pull/33734)) and QGroundControl ([QGroundControl#15181](https://github.com/mavlink/qgroundcontrol/pull/15181)) have merged support for 32-bit system IDs. [mavlink/rfcs#20](https://github.com/mavlink/rfcs/pull/20) proposed 16-bit ones. Every system ID field in this proposal is 8-bit, as in every message in common.xml today. Should they be 32-bit from the start? The cost is 3 bytes per system ID, and command parameters carry up to 24 bits exactly.
- [ ] **Waiting until the unit is ready.** A manager declines a task that it could not start now. A planned task could instead wait, within its start deadline, for a charge, the weather or the vehicle's return. Should a request be able to ask for that, and to name a time by which the vehicle must be back?
- [ ] **The deadline in the status.** The operator station sees a pending task, but not how long remains to decide. `TASK_STATUS` does not carry the start deadline. Should it, for example as the seconds that are left (2 bytes)?
- [ ] **An operator on duty.** A manager learns that nobody sits at the operator station only when a request gets no answer. One that accepts tasks on its own never learns it. Should a station be able to say that its operator is on duty, on a break or at the limit of vehicles?
- [ ] **Units without a dock.** A vehicle that is switched off has no position on the network, and a crew moves. Should the manager publish where its unit is, and how can that not be mistaken for the vehicle's own position? Should a request be able to name a recovery place that is not a dock, for example a pad or another crew?
- [ ] **Readiness per task type.** A unit may be able to observe a point but not an area, or stream video but not launch. Is one readiness for launching enough, or should readiness be reported per task type?
- [ ] **Handing control back.** After the operator takes direct control, the manager does not resume the task by itself. Should the operator be able to hand the task back, or is a new task enough? Should a task have a hold, so that its vehicles wait clear of the scene and then go on, for example while a helicopter lands?
- [ ] **Task types.** Which type should come next? A move to another dock needs no new field. A parcel delivery, a search along a given pattern and a radio relay need fields of their own. `TASK_TYPE_OBSERVE_AREA` is a circle. Are polygons needed, and how should they be sent (for example as mission protocol fence items)?
- [ ] **Events and metadata.** The common events (14) need identifiers in mavlink/libevents. Ground stations also need to show events from task managers, which are not autopilots. Which component metadata types, if any, should task managers publish for vendor detail?
- [ ] **Further implementers.** The author will implement the task support in QGroundControl (21.3). Which makers of task managers, of requesting software, and of other ground stations will implement it?

**Stored plans and estimates**

- [ ] **Stored plans at the manager.** A deployment can configure them, or transfer them with MAVLink FTP or the mission protocol. Should a manager accept a mission upload, give it a number, and list its plans with a name and an area?
- [ ] **Edited and interrupted plans.** The requester cannot see that a plan was edited since. Should the request carry a version or a hash, so that the manager declines when they differ? Should it also be able to continue a plan where the last task stopped, as [QGroundControl](https://github.com/mavlink/qgroundcontrol/blob/master/docs/en/qgc-user-guide/fly_view/fly_view.md) can after a battery change?
- [ ] **Estimates with full parameters.** `TASK_ESTIMATE` is requested for a location or a stored plan, with default parameters. Should it also take the standoff, observation altitude and time on scene of a planned request, as it already takes the required capabilities? For several vehicles, should it give the time until `vehicle_min` of them are on scene, and for how long the manager could keep them there?

**Several vehicles and managers**

- [ ] **Reports for each vehicle of a fleet.** `TASK_MANAGER_STATUS` describes a fleet and the vehicle it would launch next. Should a fleet manager report readiness for each vehicle, so that each can be shown as its own unit before it is tasked? With `recovery_system_id` 0 the manager chooses a recovery dock for each vehicle. Should each report carry it, as it carries the launch dock?
- [ ] **Separation between managers.** Managers that serve one scene are kept apart by one altitude layer for each. Should managers share their intent (planned positions and altitudes)? A low ceiling (for example 200 ft in some US operations) leaves room for about two layers. Should a requester also be able to give each manager a horizontal sector of the scene? What should keep ground vehicles or boats of different managers apart?
- [ ] **Several vehicles.** Should a preempting task be able to take one vehicle, while the others go on with the old task? Should a request be able to ask for a view from the ground or from the water, for example as a capability?
- [ ] **All or none across managers.** A chained manager can accept a group all or none only if one manager gets all its tasks. Should a manager be able to accept a task and hold it unstarted, so that all or none also works across managers?
- [ ] **Confirmation through a chained manager.** The operator answers at the manager that commands the vehicle, and a chained manager reports the same vehicle as waiting. Should it also take the answer and pass it on?

**Docks**

- [ ] **Battery storage charge.** Docks may keep batteries at storage charge and top them up before a launch, which changes `time_to_launch`. Should readiness say that a launch now would start with a partly charged battery?

# References

MAVLink:

- [RFC 0021](https://github.com/mavlink/rfcs/pull/32) (DFR profile) and [RFC 0022](https://github.com/mavlink/rfcs/pull/33) (dock protocol).
- [RFC 0001: RFC format](https://github.com/mavlink/rfcs/blob/master/text/0001-rfc-format.md), [RFC 0014: Events interface](https://github.com/mavlink/rfcs/blob/master/text/0014-events_interface.md) and [RFC 0016: Standard modes](https://github.com/mavlink/rfcs/blob/master/text/0016-standard-modes.md).
- [MAVLink message definitions](https://github.com/mavlink/mavlink/tree/master/message_definitions/v1.0) (common.xml, development.xml, standard.xml and minimal.xml). The definitions in this RFC were checked against mavlink/mavlink at bff594d (2026-12-18).
- [MAVLink developer guide: microservices](https://mavlink.io/en/services/): command, mission, [events](https://mavlink.io/en/services/events.html) (with the health and arming checks report), component metadata, high latency, standard modes and message signing. Also its rules for [reserved command parameters](https://mavlink.io/en/guide/define_xml_element.html#reserved) and for the [standard definitions](https://mavlink.io/en/messages/).
- Pull requests and issues in mavlink/mavlink: [#1305](https://github.com/mavlink/mavlink/issues/1305) (pre-arm status), [#2158](https://github.com/mavlink/mavlink/pull/2158) and [#2313](https://github.com/mavlink/mavlink/pull/2313) (GCS control handover), [#2458](https://github.com/mavlink/mavlink/pull/2458) (`command_opaque_id`) and [#2624](https://github.com/mavlink/mavlink/pull/2624) (another capability bit).
- Pull requests in mavlink/rfcs: [#9](https://github.com/mavlink/rfcs/pull/9) (multilink command handling), [#19](https://github.com/mavlink/rfcs/pull/19) (battery status), [#20](https://github.com/mavlink/rfcs/pull/20) (MAVLink 2.1) and [#29](https://github.com/mavlink/rfcs/pull/29) (fence altitude).

Flight stacks and ground stations:

- [QGroundControl#15353](https://github.com/mavlink/qgroundcontrol/pull/15353) (combining readiness reports), [QGroundControl#15181](https://github.com/mavlink/qgroundcontrol/pull/15181), [ArduPilot#33734](https://github.com/ArduPilot/ardupilot/pull/33734) and [PX4-Autopilot#29366](https://github.com/PX4/PX4-Autopilot/pull/29366) (32-bit system IDs).
- [PX4-Autopilot#28891](https://github.com/PX4/PX4-Autopilot/pull/28891) (forwarding of unknown and signed messages), [PX4-Autopilot#27563](https://github.com/PX4/PX4-Autopilot/pull/27563) (repositioning only in the mode that is expected) and [ArduPilot#33332](https://github.com/ArduPilot/ardupilot/pull/33332) (draft of control status).
- Returns and failsafes: PX4 on [return](https://docs.px4.io/main/en/flight_modes/return.html) and [safety](https://docs.px4.io/main/en/config/safety.html); ArduPilot on [return to launch](https://ardupilot.org/copter/docs/rtl-mode.html), the [ground station failsafe](https://ardupilot.org/copter/docs/gcs-failsafe.html) and the [battery failsafe](https://ardupilot.org/copter/docs/failsafe-battery.html).
- Windows SDK, [TASK_STATE enumeration](https://learn.microsoft.com/en-us/windows/win32/api/taskschd/ne-taskschd-task_state) (taskschd.h).

Other job interfaces:

- [VDA 5050](https://github.com/VDA5050/VDA5050/blob/main/VDA5050_EN.md) 3.0.1, December 2026 (orders, updates and cancellation, section 6.1).
- Open-RMF: [task requests](https://github.com/osrf/ros2multirobotbook/blob/master/src/task_new.md) and [task states](https://github.com/open-rmf/rmf_api_msgs/tree/main/rmf_api_msgs/schemas).
- [OGC Sensor Planning Service 2.0](https://docs.ogc.org/is/09-000/09-000.pdf) (sections 6.3 and 6.4).
- Vendor interfaces: [Skydio schedule-now mission API](https://apidocs.skydio.com/reference/missions_post_v0_mission_schedule_now), DJI FlightHub 2 [plan library](https://fh.dji.com/user-manual/en/task-plan-library/single-dock-plan-library.html) and [relay tasks](https://fh.dji.com/user-manual/en/real-time-project-information/relay-task.html).

Uses:

- National Wildfire Coordinating Group, [Standards for Fire Unmanned Aircraft Systems Operations](https://www.nwcg.gov/publications/pms515), PMS 515, April 2025 (mobilization of drone crews, page 5).
- PG&E, [EPIC 3.41 final report](https://www.pge.com/assets/pge/docs/about/corporate-responsibility-and-sustainability/pge-epic-project-3.41.pdf), May 2025 (alerts from grid sensors; docks at substations), and [EPRI](https://distribution.epri.com/wildfire/public/innovation/drone/) on docks at substations.
- [North Carolina State University](https://cals.ncsu.edu/news/precision-on-autopilot-autonomous-drone-accelerates-research-for-drought-tolerant-soybeans/) (hourly flights over a field).
- Maschler et al., [Natural Hazards and Earth System Sciences 26, 3107](https://nhess.copernicus.org/articles/26/3107/2026/), 2026 (from weekly to several flights a day).

Operations and regulation:

- [ICAO Annex 2, Rules of the Air](https://store.icao.int/en/annex-2-rules-of-the-air), Eleventh Edition, July 2024 (paragraph 2.4, authority of the pilot in command).
- 14 CFR 107.19 (remote pilot in command) and 91.3 (responsibility and authority of the pilot in command).
