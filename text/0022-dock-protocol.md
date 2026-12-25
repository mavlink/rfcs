  * Start date: 2026-12-22
  * State: Draft for discussion
    * Not prototyped, and therefore expected to change.
    * The dock messages and the ground weather message can be accepted, prototyped and promoted separately.
  * Contributors: Nuno Marques <n.marques21@hotmail.com>
  * Related RFCs:
    * [RFC 0021](https://github.com/mavlink/rfcs/pull/32), Drone as First Responder (DFR) profile: uses this protocol for the docks of public-safety programs.
    * [RFC 0023](https://github.com/mavlink/rfcs/pull/34), Tasking protocol: a task manager can operate docks through this protocol. Neither protocol needs the other.
  * Related issues:
    * Development XML PR: to follow agreement at the MAVLink developer call.
    * Earlier dock discussion: [mavlink/mavlink#862](https://github.com/mavlink/mavlink/pull/862) (`MAV_TYPE_CHARGING_STATION`, 2018) and [#1146](https://github.com/mavlink/mavlink/pull/1146) (charging station identity, 2019 to 2021).

# Summary

This RFC proposes a MAVLink protocol for docks. A dock stores one or more vehicles, lets them launch and receives them back, and usually charges them or swaps their batteries. It is also called a drone-in-a-box, nest, hangar or charging station. MAVLink has had a type for it since 2018, `MAV_TYPE_CHARGING_STATION`, without a message or a command to go with it.

With this protocol, a ground station or other software can operate a dock without knowing its make. It adds two commands and four messages:

- `DOCK_INFO` says what each bay (the place for one vehicle) can do, and the limits for a launch from it.
- `DOCK_STATUS` reports each bay: its state, cover, vehicle, charging and faults. It also shows every reason why the dock would refuse a launch or a recovery, before anybody asks.
- `MAV_CMD_DO_DOCK` starts one action on one bay, from opening the cover to preparing a launch. `MAV_CMD_DOCK_STOP` is the emergency stop.
- `GROUND_WEATHER` (optional) carries what a weather station measures, at a dock or on its own.
- `DOCK_APPROACH_STATUS` (optional) lets docks that share airspace take turns.

**Where to start.** A dock with one bay and a ground station need sections 1 to 4 and 7, and four short rules (5.1, 10, 12.2, 13.2). Recovery without a link (5), turns between docks (6) and ground weather (8) are for sites that need them.

**Who needs it.** Makers of docks, of ground stations and of other software that operates them. Flight stacks need no new function, if a component on the aircraft checks the dock before landing (5.1).

**What it costs.** At most about 130 bytes per second to a ground station (one bay), plus a report on each change. Systems that do not implement the protocol ignore it. The only change to an existing definition is a clarified description of `MAV_TYPE_CHARGING_STATION`.

**What it is for.** Any use of docked vehicles, from inspection and farming to public safety. Most examples here are multirotors and VTOL (vertical takeoff and landing) aircraft. The definitions say "vehicle", so that ground vehicles and boats can use them as well.

# Motivation

## Where docks are used

Figure 1 shows typical sites, and the table gives an example of each: docks in regular use, trials, studies and plans.

<p align="center">
  <img src="0022-dock-protocol/uses.png" alt="Docks serve ten kinds of work, and at every site the vehicle needs the same from its dock">
</p>

<p align="center"><em>Figure 1. Where docks are used. The work differs from site to site, and what the vehicle needs from its dock is the same, so one interface serves them all.</em></p>

| Use | What the docks do there | Example |
|---|---|---|
| Power grids | Hold aircraft at substations, to inspect lines and equipment | [outlook](https://distribution.epri.com/wildfire/public/innovation/drone/), [utility trial](https://www.pge.com/assets/pge/docs/about/corporate-responsibility-and-sustainability/pge-epic-project-3.41.pdf) |
| Railways | Stand along the track, where aircraft land to recharge and pass on their data | [EU project](https://cordis.europa.eu/article/id/457208-safer-more-efficient-railways-with-help-of-drones) |
| Farming | Launch the same flight over a field every hour of selected days | [university field station](https://cals.ncsu.edu/news/precision-on-autopilot-autonomous-drone-accelerates-research-for-drought-tolerant-soybeans/) |
| Environment and natural hazards | Watch glaciers, rock slopes and landslides, and report the weather there | [study](https://nhess.copernicus.org/articles/26/3107/2026/) |
| Ports and large sites | Cover berths, infrastructure and spills, and support security | [port](https://maritime-executive.com/article/antwerp-deploys-autonomous-drones-to-boost-port-security) |
| Offshore | Launch from a floating platform that moves while the aircraft is away | [offshore trial](https://www.worldoil.com/news/2026/12/9/shell-tests-autonomous-offshore-drones-to-speed-post-hurricane-restarts-in-the-u-s-gulf/) |
| Delivery | Store, charge and load aircraft, with up to 20 docks at one site and flights from dock to dock | [planned network](https://www.faa.gov/uas/advanced_operations/nepa_and_drones/Zipline-draft-DFW-EA) |
| Public safety | Launch to an emergency call within seconds | [RFC 0021](https://github.com/mavlink/rfcs/pull/32) |
| Ground robots | Let a robot drive in to charge | [Nav2 docking](https://github.com/ros-navigation/navigation2/tree/main/nav2_docking) |
| Boats and underwater vehicles | Recharge a survey boat in a seaport, or an inspection vehicle on the sea floor | [seaport study](https://cp.catapult.org.uk/trig-project/chargenest-docking-stations-for-resident-usvs-in-seaports-and-offshore/), [underwater trial](https://arxiv.org/html/2602.16360) |

## What is missing in MAVLink

One charging station, whose ground software is public, shows what integrators do without a protocol. It puts its state in `HEARTBEAT.custom_mode` and its rain and humidity in `NAMED_VALUE_FLOAT`, and needs its own build of QGroundControl ([source](https://github.com/CopterExpress/qgroundcontrol/blob/charging_station_dronepoint/src/FirmwarePlugin/ChargingStation/ChargingStationFirmwarePlugin.cc), last changed in 2020). Two things are missing:

1. **Docks.** `MAV_TYPE_CHARGING_STATION` (31) was added in 2018 ([mavlink/mavlink#862](https://github.com/mavlink/mavlink/pull/862)) with no messages or commands. No dialect defines any for docks. No flight stack (autopilot software) works with such a station, and ground stations at most keep it off their list of vehicles.

2. **Ground weather.** `WIND_COV` carries the vehicle's own wind estimate and `HYGROMETER_SENSOR` temperature and humidity. An arm authorizer can refuse because of the weather (`MAV_ARM_AUTH_DENIED_REASON_BAD_WEATHER`), without saying what it is. No message carries the gusts, precipitation, visibility or lightning that a weather station measures. The maker of that charging station wrote that reporting its weather station over MAVLink needs an RFC ([in the description linked in this comment](https://github.com/mavlink/mavlink/pull/1146#issuecomment-499137027)).

## Why one interface

Without a common definition, each ground station needs a plugin for each dock.

The definition also carries safety rules that dock, vehicle and software of different makers have to keep together. A vehicle must not arm while it charges. A cover must not close on a vehicle that is not secured, and an aircraft must not descend onto a closed dock.

## User stories

1. An operator in a control room prepares the dock at a remote substation and launches the aircraft for an inspection. The dock closes behind it.
2. One ground station shows docks from three makers on its map, with every bay, its vehicle and its charge, and needs no plugin.
3. Before anybody asks for a launch, a ground station shows that the dock would refuse. The wind is 13.5 m/s, and the limit for a launch 12 m/s.
4. The wind rises above that limit while an aircraft is out. The dock lets no other one leave, and still takes this one back.
5. An aircraft on an inspection flight loses its link and returns. Its dock still hears it directly, opens and receives it.
6. Two docks with different controllers stand side by side on one roof. A launch and a landing fall in the same minute, and the docks take turns.
7. A survey ship carries a dock. The aircraft comes back to where the dock is by then.
8. A mowing robot drives back into its dock, and the same status shows it present, secured and charging.

## Non-goals

- It does not define a dock's mechanics. A controller asks for a result, and the dock runs its own sequence with its own interlocks.
- It is not part of a mission: a mission item cannot name another system to carry it out.
- It does not steer the vehicle. Takeoff, landing and docking use the vehicle's own modes and commands, and the existing landing target messages.
- It does not say what the vehicle does between launch and recovery. [RFC 0023](https://github.com/mavlink/rfcs/pull/34) proposes a protocol for that.
- It does not authorize a flight. The operator of the vehicle (for an aircraft, its remote pilot in command) keeps final authority over every launch.

# Detailed Design

A number in parentheses is a section of this RFC: (5) means section 5.

## Overview

### Roles

| Role | What it does | Examples | MAVLink identity |
|---|---|---|---|
| Dock | Stores, charges, launches and recovers vehicles; reports its state and, if it has sensors, the weather | A drone-in-a-box on a roof, a charging dock for a ground robot, a dock on a survey ship | Its own system, `MAV_TYPE_CHARGING_STATION` |
| Vehicle | Leaves the dock and comes back to it | Multirotor, VTOL aircraft, ground vehicle, boat | Its own system, its vehicle `MAV_TYPE` |
| Controller | Operates the dock: asks for actions and reads the status | A ground station, software on a site computer, a task manager ([RFC 0023](https://github.com/mavlink/rfcs/pull/34)) | Any system that the dock is configured to accept |
| Observer | Shows or records the status | A map, a maintenance system, a log | Read only |

A dock can have several controllers. An **automatic controller**, for example a task manager, launches vehicles on its own. A ground station leaves each launch to a person, the operator of the vehicle. Any vehicle can ask its dock to prepare for its own recovery (5). It is a controller only if the dock is configured to accept it as one, for example with a task manager on board.

A vehicle **launches** when it leaves the dock; for an aircraft, this is its takeoff. It is **recovered** when it has come back into the dock. The **pad** is the place in a bay where the vehicle stands, or the cradle or berth that holds a boat.

Figure 2 shows who operates a dock.

<p align="center">
  <img src="0022-dock-protocol/controllers.png" alt="Controllers ask a dock for actions, the dock decides, and everyone on the link can read its status">
</p>

<p align="center"><em>Figure 2. A dock, the controllers that operate it, and the observers that show or record its status. A vehicle can ask its dock to prepare for its own recovery (5), the task manager is the subject of RFC 0023, and enum prefixes are omitted. Logos name example implementations.</em></p>

### What an implementation needs

The first six rows are the core, and bind whoever they name. The others are for sites that need them, and a dock announces which of them it has in `DOCK_INFO.capabilities`.

| Part | Sections | Who needs it |
|---|---|---|
| Identity, information and status | 1, 2 | Every dock |
| Actions, launch and recovery | 3, 4 | Every dock that is operated over MAVLink |
| Charging and arming | 7 | Every dock that charges |
| The aircraft's check before landing | 5.1 | Every aircraft that recovers into a dock with a cover, or into a bay that takes turns (6) |
| Signed messages, unknown values | 12.2, 13.2 | Every dock and controller, and every vehicle that checks a dock |
| Lower rates on a limited link, full rates on the site's local link | 10 | Every dock, and every receiver that uses `MAV_CMD_SET_MESSAGE_INTERVAL` |
| Recovery without a link | 5 | Docks whose vehicles go out of reach of the controller's link |
| Docks that share airspace | 6 | Sites where docks, or the bays of one dock, share airspace |
| Ground weather | 8 | Docks and launch sites with weather sensors |

### Design principles

1. **The dock reports what it senses.** Cover, vehicle presence, charging and faults are separate fields. A closed cover does not prove that a vehicle is in the bay. A secured vehicle can still be armed, which in MAVLink means that its motors are enabled.
2. **Commands start actions, and the status reports them.** A controller that lost an acknowledgement sends the same action again, and nothing moves twice.
3. **Interlocks belong to the dock.** The dock refuses an action that is unsafe in its current state, whoever asks for it. Its status shows the reasons before anybody asks (2).
4. **Unknown values are explicit.** Every number that can be unknown has an `invalid` value, and every state an unknown one. A receiver does not read an unknown value as zero, as current or as ready. A clear bit says only that nothing was observed.
5. **People keep the last word.** The operator of a vehicle can launch it from a bay that is not ready, after a warning. A stop or local control at the site comes first. Automatic controllers launch only under the conditions of section 4.

The interface follows recent component services such as the winch (`WINCH_STATUS`, `MAV_CMD_DO_WINCH`).

Figure 3 follows a bay through a launch and a recovery.

<p align="center">
  <img src="0022-dock-protocol/dock.png" alt="A dock bay opens, lets its vehicle leave, closes, takes it back and secures it, step by step, at a controller's request or by itself">
</p>

<p align="center"><em>Figure 3. One round trip of a vehicle: the actions of MAV_CMD_DO_DOCK, and the dock itself, move a bay from state to state. DOCK_STATUS reports the state and, separately, the cover, the vehicle, the charging, the faults, and the reasons to refuse a launch or a recovery; enum prefixes are omitted.</em></p>

## 1. Identity and topology

- A dock publishes `HEARTBEAT` with `MAV_TYPE_CHARGING_STATION`. A ground station finds it by this type, and requests `DOCK_INFO`, and `COMPONENT_INFORMATION_BASIC` for vendor, model, serial number and versions. The existing description of the type is extended:

```xml
<entry value="31" name="MAV_TYPE_CHARGING_STATION">
  <description>Charging station or dock (for example a drone in a box): equipment that stores, charges, launches and recovers vehicles.</description>
</entry>
```

- `autopilot` is `MAV_AUTOPILOT_INVALID`, the value for components that are not flight controllers ([heartbeat service](https://mavlink.io/en/services/heartbeat.html)). The decision on [mavlink/mavlink#1146](https://github.com/mavlink/mavlink/pull/1146) in 2021 was `MAV_AUTOPILOT_GENERIC`.
- A dock uses any component ID except `MAV_COMP_ID_AUTOPILOT1`. QGroundControl, for example, shows every system with that component ID as a vehicle ([source](https://github.com/mavlink/qgroundcontrol/blob/master/src/Vehicle/MultiVehicleManager.cc)), and ignores the others until it has dock support (13.3).
- A dock is a MAVLink system of its own: it exists when its vehicle is away, may host several vehicles and can be replaced separately. Commands go to its system ID and to the component ID of its `HEARTBEAT`.
- Its system ID lies outside the range that the vehicles accept as a ground station, or its `HEARTBEAT` does not reach them. ArduPilot takes every heartbeat from such an ID for the operator's link, whatever its type ([source](https://github.com/ArduPilot/ardupilot/blob/master/libraries/GCS_MAVLink/GCS_Common.cpp)). Its lost-link action would then not start.
- Every dock and vehicle at a site has a system ID of its own, up to 255. This includes those of different owners (PX4 and ArduPilot both start with 1). The dock recognizes a vehicle by this ID, and takes its word that it is disarmed (3). For a wider ID, it reports 0 and never the low byte, which can be another vehicle's ID.
- A dock with several bays sends one `DOCK_INFO` and one `DOCK_STATUS` per bay (`bay_id`). Each names the vehicle that the bay holds or is assigned to. The controller chooses the bay (5), and its configuration says which vehicles fit.
- A dock publishes its position with `GLOBAL_POSITION_INT`, for maps and as a return destination. `hdg` is the heading of a vehicle in the bay. A dock that does not know its position, for example indoors, sends none, because the message has no value for unknown.
- A fixed dock sends its position at a low rate, for example every 10 s. A mobile one, for example on a road vehicle or a ship, sets `DOCK_CAP_FLAGS_MOBILE` and sends it at 1 Hz or more. While a vehicle comes in, it can add its motion with `TARGET_ABSOLUTE` (work in progress in development.xml).
- A dock whose landing aid measures the vehicle's position publishes `LANDING_TARGET` in the frame that its vehicle takes: `MAV_FRAME_LOCAL_NED` for PX4, `MAV_FRAME_BODY_FRD` for ArduPilot ([guide](https://mavlink.io/en/services/landing_target.html)). The message names no vehicle, and neither stack checks who sent it. The dock therefore sends it only while its bay is ready for a vehicle, on a link that reaches no other one. On a shared link, a component on each vehicle passes on only the target of its own dock.

Figure 4 shows docks, bays and vehicles with their system IDs.

<p align="center">
  <img src="0022-dock-protocol/topology.png" alt="Each dock is a MAVLink system of its own, and each of its bays reports the system ID of its vehicle">
</p>

<p align="center"><em>Figure 4. The docks and the vehicles in this port are MAVLink systems, each with a system ID of its own. A bay reports the vehicle that it holds or is assigned to, so ground software can join the two. Logos name example implementations.</em></p>

## 2. Information and status

A requester of `DOCK_INFO` asks again for a bay that is missing (`bay_count`). The limits for a launch are those that the site has given the dock for the vehicle (8.1).

```xml
<message id="520" name="DOCK_INFO">
  <wip since="2026-12"/>
  <!-- This message is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>What one bay of a dock (MAV_TYPE_CHARGING_STATION) can do, and the limits for a launch from it. Sent by the dock on request (MAV_CMD_REQUEST_MESSAGE, param 2: the bay, 0 for every bay), and broadcast when its content changes.</description>
  <field type="uint32_t" name="capabilities" enum="DOCK_CAP_FLAGS">Capabilities of this bay and of its dock.</field>
  <field type="uint32_t" name="supported_actions" display="bitmask">Actions that this bay supports: bit n is set if the DOCK_ACTIONS value n is supported.</field>
  <field type="uint16_t" name="preparation_time" units="s" invalid="0">Longest time that the bay normally needs to become ready for a launch or a recovery. 0: not provided.</field>
  <field type="float" name="max_open_wind_speed" units="m/s" invalid="NaN">Highest mean wind speed in which the dock opens. A launch can have a lower limit. NaN: not provided.</field>
  <field type="float" name="max_launch_wind_speed" units="m/s" invalid="NaN">Highest mean wind speed for a launch of the vehicle in this bay. NaN: not provided.</field>
  <field type="float" name="max_launch_wind_gust" units="m/s" invalid="NaN">Highest wind gust for a launch of the vehicle in this bay. NaN: not provided.</field>
  <field type="int8_t" name="min_launch_temperature" units="degC" invalid="INT8_MAX">Lowest outside temperature for a launch of the vehicle in this bay. INT8_MAX: not provided.</field>
  <field type="int8_t" name="max_launch_temperature" units="degC" invalid="INT8_MAX">Highest outside temperature for a launch of the vehicle in this bay. INT8_MAX: not provided.</field>
  <field type="uint8_t" name="max_launch_precipitation" enum="GROUND_WEATHER_INTENSITY" invalid="GROUND_WEATHER_INTENSITY_UNKNOWN">Heaviest precipitation for a launch of the vehicle in this bay. GROUND_WEATHER_INTENSITY_UNKNOWN: not provided.</field>
  <field type="uint8_t" name="min_launch_battery" units="%" invalid="UINT8_MAX">Lowest battery charge for a launch of the vehicle in this bay. UINT8_MAX: not provided.</field>
  <field type="uint8_t" name="vehicle_system_id" invalid="0">System ID of the vehicle that the limits for a launch are for. 0: none or unknown.</field>
  <field type="uint8_t" name="bay_id" instance="true" minValue="1">Bay number, 1 to bay_count.</field>
  <field type="uint8_t" name="bay_count" minValue="1">Number of bays of the dock. Each has its own DOCK_INFO and DOCK_STATUS instance.</field>
</message>
<message id="521" name="DOCK_STATUS">
  <wip since="2026-12"/>
  <!-- This message is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Status of one dock bay, as the dock observes it. Broadcast by the dock for each bay at 1 Hz, and at once on a change of any field except time_usec, time_to_charged and battery_remaining. A receiver treats a bay it has not heard for five of its periods (5 s at 1 Hz) as unknown.</description>
  <field type="uint64_t" name="time_usec" units="us">Timestamp (UNIX Epoch time or time since system boot). The receiving end can infer timestamp format (since 1.1.1970 or since system boot) by checking for the magnitude of the number. A dock whose clock is within 1 s of UTC sends UNIX Epoch time.</field>
  <field type="uint32_t" name="faults" enum="DOCK_FAULT_FLAGS">Faults present.</field>
  <field type="uint32_t" name="launch_blockers" enum="DOCK_BLOCKER_FLAGS">Reasons why the dock would refuse to prepare this bay for a launch now, or why the launch that it prepares has to wait. 0: the dock knows of none.</field>
  <field type="uint32_t" name="recovery_blockers" enum="DOCK_BLOCKER_FLAGS">Reasons why the dock would refuse to prepare this bay now for the recovery of the vehicle in vehicle_system_id (of any vehicle if that is 0), or why that recovery has to wait. 0: the dock knows of none.</field>
  <field type="uint16_t" name="time_to_charged" units="s" invalid="UINT16_MAX">Estimated time until the charge is complete. UINT16_MAX - 1: that long or longer. UINT16_MAX: unknown or not charging.</field>
  <field type="uint16_t" name="flags" enum="DOCK_STATUS_FLAGS">Conditions that are neither faults nor blockers.</field>
  <field type="uint8_t" name="bay_id" instance="true" minValue="1">Bay number, 1 to DOCK_INFO.bay_count.</field>
  <field type="uint8_t" name="state" enum="DOCK_STATE">State of the bay.</field>
  <field type="uint8_t" name="cover_state" enum="DOCK_COVER_STATE">State of the cover.</field>
  <field type="uint8_t" name="vehicle_state" enum="DOCK_VEHICLE_STATE">Presence of a vehicle in the bay.</field>
  <field type="uint8_t" name="battery_remaining" units="%" invalid="UINT8_MAX">Charge of the vehicle battery as measured by the dock. UINT8_MAX: unknown.</field>
  <field type="uint8_t" name="charge_state" enum="DOCK_CHARGE_STATE">Charging state.</field>
  <field type="uint8_t" name="vehicle_system_id" invalid="0">System ID of the vehicle in the bay, or of the vehicle assigned to it when absent. 0: none or unknown.</field>
</message>
```

The checks before a launch (4) and a landing (5.1) go by the age of a status (`time_usec`), whatever path it took. They add the possible error of both clocks to this age, for the dock 1 s. Where the dock or the receiver has no UTC, they use only statuses that arrive directly, and count the age from the arrival. A status dated ahead by more than the clocks' uncertainty passes neither check.

```xml
<enum name="DOCK_STATE">
  <wip since="2026-12"/>
  <!-- This enum is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>State of a dock bay. A receiver treats a value it does not know as a bay that is not ready.</description>
  <entry value="0" name="DOCK_STATE_UNKNOWN">
    <description>Unknown.</description>
  </entry>
  <entry value="1" name="DOCK_STATE_IDLE">
    <description>No launch or recovery in progress. The bay may be empty or hold a vehicle, and its cover may be open or still closing (DOCK_STATUS.cover_state).</description>
  </entry>
  <entry value="2" name="DOCK_STATE_PREPARING_LAUNCH">
    <description>Preparing for a launch: for example opening the cover, releasing the vehicle, stopping charging and powering the vehicle.</description>
  </entry>
  <entry value="3" name="DOCK_STATE_READY_FOR_LAUNCH">
    <description>The vehicle can leave: cover open (if any), vehicle released, powered and not charging.</description>
  </entry>
  <entry value="4" name="DOCK_STATE_PREPARING_RECOVERY">
    <description>Preparing to receive a vehicle: for example opening the cover, clearing the pad and switching on the landing aid.</description>
  </entry>
  <entry value="5" name="DOCK_STATE_READY_FOR_RECOVERY">
    <description>A vehicle can come in: cover open (if any), pad clear and landing aid on. The bay keeps this state while a vehicle that has come in is not yet secured (DOCK_VEHICLE_STATE_PRESENT).</description>
  </entry>
  <entry value="6" name="DOCK_STATE_SECURING">
    <description>Securing a vehicle on the pad: for example centering, locking, closing the cover and connecting the charger. Nothing moves while the vehicle is not known to be disarmed, except a catch that is built to hold it with its motors running.</description>
  </entry>
  <entry value="7" name="DOCK_STATE_OUT_OF_SERVICE">
    <description>Out of service at the site, for example for maintenance. The dock refuses every remote action that moves something.</description>
  </entry>
  <entry value="8" name="DOCK_STATE_FAULT">
    <description>A fault or an engaged stop prevents both launches and recoveries (DOCK_STATUS.faults).</description>
  </entry>
</enum>
<enum name="DOCK_COVER_STATE">
  <wip since="2026-12"/>
  <!-- This enum is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>State of the cover (lid, roof or doors) of a dock bay. A receiver treats a value it does not know as neither open nor closed.</description>
  <entry value="0" name="DOCK_COVER_STATE_UNKNOWN">
    <description>Unknown.</description>
  </entry>
  <entry value="1" name="DOCK_COVER_STATE_CLOSED">
    <description>Fully closed.</description>
  </entry>
  <entry value="2" name="DOCK_COVER_STATE_OPENING">
    <description>Opening.</description>
  </entry>
  <entry value="3" name="DOCK_COVER_STATE_OPEN">
    <description>Fully open, or the bay has no cover.</description>
  </entry>
  <entry value="4" name="DOCK_COVER_STATE_CLOSING">
    <description>Closing.</description>
  </entry>
  <entry value="5" name="DOCK_COVER_STATE_STOPPED">
    <description>Partly open and not moving.</description>
  </entry>
</enum>
<enum name="DOCK_VEHICLE_STATE">
  <wip since="2026-12"/>
  <!-- This enum is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Presence of a vehicle in a dock bay, as sensed by the dock. It says nothing about whether the vehicle is armed. A receiver treats a value it does not know as a vehicle that is present and not secured.</description>
  <entry value="0" name="DOCK_VEHICLE_STATE_UNKNOWN">
    <description>Unknown.</description>
  </entry>
  <entry value="1" name="DOCK_VEHICLE_STATE_ABSENT">
    <description>No vehicle in the bay.</description>
  </entry>
  <entry value="2" name="DOCK_VEHICLE_STATE_PRESENT">
    <description>A vehicle is on the pad but is not secured.</description>
  </entry>
  <entry value="3" name="DOCK_VEHICLE_STATE_SECURED">
    <description>A vehicle is secured in the bay: positioned and, where the dock has such mechanisms, centered and locked.</description>
  </entry>
</enum>
<enum name="DOCK_CHARGE_STATE">
  <wip since="2026-12"/>
  <!-- This enum is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>What the dock is doing with the battery of the vehicle in a bay. A receiver treats a value it does not know as possibly charging: the vehicle must not arm.</description>
  <entry value="0" name="DOCK_CHARGE_STATE_UNKNOWN">
    <description>Unknown.</description>
  </entry>
  <entry value="1" name="DOCK_CHARGE_STATE_NOT_CHARGING">
    <description>Not charging: no vehicle, charging stopped, or a dock that does not charge.</description>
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
    <description>Exchanging the battery.</description>
  </entry>
  <entry value="6" name="DOCK_CHARGE_STATE_FAULT">
    <description>Charging or battery exchange fault.</description>
  </entry>
</enum>
```

**Blockers** are the reasons for which a dock would refuse a launch or a recovery. The dock works them out all the time, as a flight stack runs its arming checks. It shows them in `launch_blockers` and `recovery_blockers`, with one flag for each reason, and gives the same flags when it refuses (3).

A ground station can therefore name the reason before anybody asks, and say whether it clears by waiting or needs somebody to act (3). With `DOCK_BLOCKER_FLAGS_FAULT`, it also reads `faults`, because an obstruction clears by waiting.

Figure 5 shows docks that will not launch, each for a reason of its own.

<p align="center">
  <img src="0022-dock-protocol/reasons.png" alt="A bay that will not launch shows why before anybody asks, so a controller knows whether to wait or to send somebody">
</p>

<p align="center"><em>Figure 5. Six docks that will not launch, each with the flag that says why; a ground station reads them all from DOCK_STATUS. Rain stops only a launch, so the third dock still takes its drone back (its empty bay also sets VEHICLE_ABSENT); enum prefixes are omitted.</em></p>

```xml
<enum name="DOCK_BLOCKER_FLAGS" bitmask="true">
  <wip since="2026-12"/>
  <!-- This enum is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Reasons why a dock does not launch a vehicle from a bay (DOCK_STATUS.launch_blockers), does not receive one in it (DOCK_STATUS.recovery_blockers), or refuses an action (COMMAND_ACK.result_param2 of MAV_CMD_DO_DOCK and MAV_CMD_DOCK_STOP). A receiver treats a flag that it does not know as a reason.</description>
  <entry value="1" name="DOCK_BLOCKER_FLAGS_FAULT">
    <description>A fault that prevents the action (DOCK_STATUS.faults).</description>
  </entry>
  <entry value="2" name="DOCK_BLOCKER_FLAGS_EMERGENCY_STOP">
    <description>The bay is stopped, with MAV_CMD_DOCK_STOP or at the site (DOCK_STATUS.faults).</description>
  </entry>
  <entry value="4" name="DOCK_BLOCKER_FLAGS_OUT_OF_SERVICE">
    <description>The dock is out of service.</description>
  </entry>
  <entry value="8" name="DOCK_BLOCKER_FLAGS_LOCAL_CONTROL">
    <description>The dock is under local control at the site (for example a maintenance panel) and refuses every remote action except a stop.</description>
  </entry>
  <entry value="16" name="DOCK_BLOCKER_FLAGS_UPDATING">
    <description>The dock is starting up, or its software or that of the vehicle is being updated.</description>
  </entry>
  <entry value="32" name="DOCK_BLOCKER_FLAGS_DOCK_POSITION">
    <description>The dock does not know its position, or moves or tilts too much for a launch or a recovery.</description>
  </entry>
  <entry value="64" name="DOCK_BLOCKER_FLAGS_BUSY">
    <description>The bay is busy with something that the action may not interrupt, for example securing a vehicle or exchanging a battery.</description>
  </entry>
  <entry value="128" name="DOCK_BLOCKER_FLAGS_TURN">
    <description>A nearby bay that shares the airspace holds the turn or has its approach in use, or the time slot of this dock is not open.</description>
  </entry>
  <entry value="256" name="DOCK_BLOCKER_FLAGS_NEARBY_NOT_HEARD">
    <description>The dock does not hear a nearby dock that shares its airspace, and treats it as holding the turn with its approach in use.</description>
  </entry>
  <entry value="512" name="DOCK_BLOCKER_FLAGS_VEHICLE_ABSENT">
    <description>No vehicle in the bay, or the dock does not know whether there is one.</description>
  </entry>
  <entry value="1024" name="DOCK_BLOCKER_FLAGS_VEHICLE_PRESENT">
    <description>A vehicle in or at the bay, or one that is coming in, is in the way, or the dock does not know whether there is one.</description>
  </entry>
  <entry value="2048" name="DOCK_BLOCKER_FLAGS_VEHICLE_ARMED">
    <description>The vehicle is armed, or its motors are running. Not set while the bay is ready for launch.</description>
  </entry>
  <entry value="4096" name="DOCK_BLOCKER_FLAGS_VEHICLE_NOT_HEARD">
    <description>The dock needs to hear the vehicle and does not, for example because it did not start, or it does not know which vehicle the bay holds. The armed state is then unknown.</description>
  </entry>
  <entry value="8192" name="DOCK_BLOCKER_FLAGS_VEHICLE_BATTERY">
    <description>The vehicle battery has too little charge for a launch (DOCK_INFO.min_launch_battery), is too cold or too hot, or cannot be used.</description>
  </entry>
  <entry value="16384" name="DOCK_BLOCKER_FLAGS_WIND">
    <description>The wind or its gusts are above the limit, or were until recently.</description>
  </entry>
  <entry value="32768" name="DOCK_BLOCKER_FLAGS_PRECIPITATION">
    <description>Rain, snow or hail is heavier than the limit, or was until recently.</description>
  </entry>
  <entry value="65536" name="DOCK_BLOCKER_FLAGS_TEMPERATURE">
    <description>The outside temperature is outside the limits, or was until recently.</description>
  </entry>
  <entry value="131072" name="DOCK_BLOCKER_FLAGS_ICING">
    <description>Icing conditions, now or until recently.</description>
  </entry>
  <entry value="262144" name="DOCK_BLOCKER_FLAGS_LIGHTNING">
    <description>Lightning nearby, now or until recently.</description>
  </entry>
  <entry value="524288" name="DOCK_BLOCKER_FLAGS_OTHER">
    <description>A reason without a flag of its own. The dock sends an event that says what it is.</description>
  </entry>
</enum>
```

- **Flags and refusals go together.** The dock refuses a valid request for a launch while `launch_blockers` shows a flag, and at no other time. `recovery_blockers` works in the same way for the vehicle in `vehicle_system_id`. A bay that prepares for that vehicle, or is ready for it, refuses the recovery of another one as busy, whatever the field shows. In spite of a flag, it accepts a repeat of the running action (3), and a recovery that only has to wait for its turn (6.3, 6.4).
- **The dock decides what stops it.** An empty bay, a low battery, rain and cold stop only a launch (8.1). A vehicle in the bay stops only a recovery. A fault can stop both, one or neither. Lost external power, for example, can stop launches and leave the way back open.
- **No flag is not a permission.** The dock knows of no reason. It cannot judge the vehicle's own checks, the airspace or the minima of the operation. Nor does it know hazards that it does not sense, or limits that nobody has given it.

Acknowledging a fault in a ground station does not clear its flag. Nobody can judge from afar what a fire or an intrusion has left behind. These flags stay set until somebody resets them at the site, also across a restart. A fire also ends the charging, and is set for every bay of the enclosure.

A dock that measures the climate inside a bay publishes `HYGROMETER_SENSOR`, with the bay number as `id`.

```xml
<enum name="DOCK_FAULT_FLAGS" bitmask="true">
  <wip since="2026-12"/>
  <!-- This enum is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Faults of a dock bay. A flag is set for as long as the dock observes the condition.</description>
  <entry value="1" name="DOCK_FAULT_FLAGS_COVER">
    <description>Cover mechanism fault.</description>
  </entry>
  <entry value="2" name="DOCK_FAULT_FLAGS_CHARGER">
    <description>Charger fault.</description>
  </entry>
  <entry value="4" name="DOCK_FAULT_FLAGS_POSITIONING">
    <description>Vehicle centering or locking mechanism fault.</description>
  </entry>
  <entry value="8" name="DOCK_FAULT_FLAGS_CLIMATE">
    <description>Heating or cooling fault.</description>
  </entry>
  <entry value="16" name="DOCK_FAULT_FLAGS_POWER">
    <description>External power lost, or power system fault.</description>
  </entry>
  <entry value="32" name="DOCK_FAULT_FLAGS_NETWORK">
    <description>The network link of the dock is down or degraded.</description>
  </entry>
  <entry value="64" name="DOCK_FAULT_FLAGS_WEATHER_SENSOR">
    <description>Weather sensor fault.</description>
  </entry>
  <entry value="128" name="DOCK_FAULT_FLAGS_OBSTRUCTION">
    <description>The pad or the cover path is obstructed.</description>
  </entry>
  <entry value="256" name="DOCK_FAULT_FLAGS_INTRUSION">
    <description>Enclosure opened or tampered with outside a dock action. Reset only at the site.</description>
  </entry>
  <entry value="512" name="DOCK_FAULT_FLAGS_FIRE">
    <description>Smoke, fire or battery thermal event detected. Reset only at the site.</description>
  </entry>
  <entry value="1024" name="DOCK_FAULT_FLAGS_LANDING_AID">
    <description>Landing aid fault (for example a beacon, a marker light or the positioning sensor).</description>
  </entry>
  <entry value="2048" name="DOCK_FAULT_FLAGS_BATTERY_SWAP">
    <description>Battery exchange mechanism fault.</description>
  </entry>
  <entry value="4096" name="DOCK_FAULT_FLAGS_EMERGENCY_STOP">
    <description>Stopped with MAV_CMD_DOCK_STOP.</description>
  </entry>
  <entry value="8192" name="DOCK_FAULT_FLAGS_RTK_BASE">
    <description>RTK base station fault.</description>
  </entry>
  <entry value="16384" name="DOCK_FAULT_FLAGS_EMERGENCY_STOP_LOCAL">
    <description>Stopped at the site (button or local panel). Reset only at the site.</description>
  </entry>
  <entry value="32768" name="DOCK_FAULT_FLAGS_OTHER">
    <description>A fault without a flag of its own.</description>
  </entry>
</enum>
<enum name="DOCK_STATUS_FLAGS" bitmask="true">
  <wip since="2026-12"/>
  <!-- This enum is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Conditions of a dock bay that are neither faults nor reasons to refuse an action (DOCK_BLOCKER_FLAGS).</description>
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
    <description>The landing aid is on (for example a beacon, or LANDING_TARGET is being published).</description>
  </entry>
  <entry value="16" name="DOCK_STATUS_FLAGS_VEHICLE_POWERED">
    <description>The vehicle in the bay is powered on.</description>
  </entry>
</enum>
<enum name="DOCK_CAP_FLAGS" bitmask="true">
  <wip since="2026-12"/>
  <!-- This enum is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Capabilities of a dock.</description>
  <entry value="1" name="DOCK_CAP_FLAGS_COVER">
    <description>The bay has a cover (lid, roof or doors).</description>
  </entry>
  <entry value="2" name="DOCK_CAP_FLAGS_CHARGING">
    <description>Charges the vehicle battery in place.</description>
  </entry>
  <entry value="4" name="DOCK_CAP_FLAGS_BATTERY_SWAP">
    <description>Exchanges the vehicle battery.</description>
  </entry>
  <entry value="8" name="DOCK_CAP_FLAGS_CLIMATE_CONTROL">
    <description>Controls the bay temperature (heating and/or cooling).</description>
  </entry>
  <entry value="16" name="DOCK_CAP_FLAGS_WEATHER">
    <description>Has weather sensors and publishes GROUND_WEATHER.</description>
  </entry>
  <entry value="32" name="DOCK_CAP_FLAGS_LANDING_TARGET">
    <description>Publishes LANDING_TARGET for precision landing or docking.</description>
  </entry>
  <entry value="64" name="DOCK_CAP_FLAGS_RTK_BASE">
    <description>Provides RTK corrections (GPS_RTCM_DATA).</description>
  </entry>
  <entry value="128" name="DOCK_CAP_FLAGS_CENTERING">
    <description>Mechanically centers and/or locks the vehicle.</description>
  </entry>
  <entry value="256" name="DOCK_CAP_FLAGS_VEHICLE_POWER">
    <description>Can switch the vehicle power on and off.</description>
  </entry>
  <entry value="512" name="DOCK_CAP_FLAGS_BACKUP_POWER">
    <description>Has a backup power supply.</description>
  </entry>
  <entry value="1024" name="DOCK_CAP_FLAGS_MOBILE">
    <description>The dock can move, for example on a road vehicle or a ship.</description>
  </entry>
  <entry value="2048" name="DOCK_CAP_FLAGS_RECOVERY_WITHOUT_LINK">
    <description>Prepares also without a controller for the recovery of a vehicle associated with a bay, at the vehicle's request or on its own.</description>
  </entry>
  <entry value="4096" name="DOCK_CAP_FLAGS_TURNS">
    <description>Takes turns with nearby docks that share its airspace (DOCK_APPROACH_STATUS).</description>
  </entry>
</enum>
```

## 3. Dock actions

`MAV_CMD_DO_DOCK` starts one action on one bay. Simple actions work on the cover, the charger, the battery or the vehicle's power. Composite actions (prepare for launch or recovery, secure, return to idle) run the dock's own sequence, so a controller need not know the dock's mechanics.

```xml
<entry value="5400" name="MAV_CMD_DO_DOCK" command="true">
  <wip since="2026-12"/>
  <!-- This command is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Start an action on a bay of a dock (MAV_TYPE_CHARGING_STATION).
    MAV_RESULT_ACCEPTED means that the dock has started the action, or that its end state is already reached. DOCK_STATUS reports the progress and the end.
    A refusal gives its reasons in COMMAND_ACK.result_param2 (DOCK_BLOCKER_FLAGS, 0 if none is given).</description>
  <param index="1" label="Bay" minValue="0" increment="1">Bay (DOCK_STATUS.bay_id). 0: the only bay of a dock with one bay.</param>
  <param index="2" label="Action" enum="DOCK_ACTIONS">Action to start.</param>
  <param index="3" label="Vehicle" minValue="0" maxValue="255" increment="1">System ID of the vehicle for DOCK_ACTIONS_PREPARE_RECOVERY or DOCK_ACTIONS_ASSIGN. 0: the vehicle already assigned to the bay, denied if there is none; with DOCK_ACTIONS_ASSIGN no vehicle, which ends the assignment.</param>
</entry>
<entry value="5403" name="MAV_CMD_DOCK_STOP" command="true">
  <wip since="2026-12"/>
  <!-- This command is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Stop the mechanisms and the charging of one bay, or of all bays, at once and keep them stopped, or allow them to work again.
    It has its own command ID so that it can be sent while MAV_CMD_DO_DOCK waits for an acknowledgement.
    A refusal gives its reasons in COMMAND_ACK.result_param2 (DOCK_BLOCKER_FLAGS, 0 if none is given).</description>
  <param index="1" label="Release" enum="MAV_BOOL">MAV_BOOL_TRUE: allow motion again, accepted only from a controller of the dock; nothing moves until the next action, and a stop engaged at the site is reset only there. Any other value: stop.</param>
  <param index="2" label="Bay" minValue="0" increment="1">Bay (DOCK_STATUS.bay_id). 0: all bays. A bay that the dock does not have: all bays for a stop, denied for a release.</param>
</entry>
```

```xml
<enum name="DOCK_ACTIONS">
  <wip since="2026-12"/>
  <!-- This enum is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Actions of a dock (MAV_CMD_DO_DOCK). The dock runs its own sequence and interlocks for each action.</description>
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
    <description>Prepare for a launch. Ends in DOCK_STATE_READY_FOR_LAUNCH.</description>
  </entry>
  <entry value="4" name="DOCK_ACTIONS_PREPARE_RECOVERY">
    <description>Prepare to receive the vehicle in param 3, and assign the bay to it. Ends in DOCK_STATE_READY_FOR_RECOVERY.</description>
  </entry>
  <entry value="5" name="DOCK_ACTIONS_SECURE">
    <description>Secure the vehicle on the pad, close the cover (if any) and start to charge (if the dock can). Ends in DOCK_STATE_IDLE with the vehicle secured.</description>
  </entry>
  <entry value="6" name="DOCK_ACTIONS_RETURN_TO_IDLE">
    <description>Close the bay after a launch, or give up a launch or a recovery. A vehicle that is on the pad is secured first. Ends in DOCK_STATE_IDLE with the cover (if any) closed.</description>
  </entry>
  <entry value="7" name="DOCK_ACTIONS_START_CHARGING">
    <description>Start charging the vehicle battery.</description>
  </entry>
  <entry value="8" name="DOCK_ACTIONS_STOP_CHARGING">
    <description>Stop charging the vehicle battery.</description>
  </entry>
  <entry value="9" name="DOCK_ACTIONS_SWAP_BATTERY">
    <description>Exchange the vehicle battery.</description>
  </entry>
  <entry value="10" name="DOCK_ACTIONS_VEHICLE_POWER_ON">
    <description>Switch the vehicle on.</description>
  </entry>
  <entry value="11" name="DOCK_ACTIONS_VEHICLE_POWER_OFF">
    <description>Switch the vehicle off.</description>
  </entry>
  <entry value="12" name="DOCK_ACTIONS_ASSIGN">
    <description>Assign the bay to the vehicle in param 3, for its recovery or because it is in the bay, or to none. Moves nothing.</description>
  </entry>
</enum>
```

The dock acknowledges an action when it starts it, and refuses it with one of these results:

- `MAV_RESULT_DENIED`: it does not support the action, the bay or a parameter value.
- `MAV_RESULT_NOT_IN_CONTROL` (work in progress in common.xml): the sender does not operate the dock.
- Any other refusal gives all its reasons in `COMMAND_ACK.result_param2` (`DOCK_BLOCKER_FLAGS`), and the dock sends `DOCK_STATUS` with it. The result says whether waiting helps (for `DOCK_BLOCKER_FLAGS_OTHER`, the dock knows):
  - `MAV_RESULT_TEMPORARILY_REJECTED` if all the reasons clear by waiting: updating, busy, the turn, a vehicle that is present or armed, the battery, the weather, an obstruction.
  - `MAV_RESULT_FAILED` if somebody has to act on one of them: any other fault, a stop, out of service, local control, the position, no vehicle, a vehicle or a nearby dock that is not heard.

An action can end early, for example when the cover is blocked. The status shows the reason at once, and an event announces it (9). The dock then returns the bay to idle, unless a stop or a fault prevents both launches and recoveries (`DOCK_STATE_FAULT`).

A repeat of an action that is running is accepted and restarts nothing, so it is harmless after a lost acknowledgement. Only a battery exchange that has ended would run again, so a controller reads `charge_state` before it repeats one.

Unused params of `MAV_CMD_DO_DOCK` are sent as `NaN` (`INT32_MAX` for params 5 and 6 of a `COMMAND_INT`), and param 3 as 0 where it is unused. The dock denies any other value, so that it can get a meaning later ([guide](https://mavlink.io/en/guide/define_xml_element.html#reserved), [maintainer's comment](https://github.com/mavlink/mavlink/issues/2646#issuecomment-7761023883)).

Bays work side by side. On one bay, a composite action replaces whatever is running, and opening and closing the cover replace each other. Other simple actions run at the same time, and `DOCK_ACTIONS_ASSIGN` replaces nothing. The dock refuses an action as busy (`DOCK_BLOCKER_FLAGS_BUSY`) while the bay

- secures a vehicle or exchanges a battery, except for `DOCK_ACTIONS_ASSIGN` and `DOCK_ACTIONS_VEHICLE_POWER_ON` while it waits for evidence (interlocks below);
- is preparing or ready, for a simple action that would change something;
- prepares for a vehicle or is ready for it, for an action that is for another vehicle or gives this one another bay or none.

With `DOCK_ACTIONS_RETURN_TO_IDLE` and no vehicle on the pad, the bay reports `DOCK_STATE_IDLE` at once. The cover closes as soon as the interlocks below allow it. After a fault, a stop, a restart, local control or a time out of service, a bay in service reports `DOCK_STATE_IDLE` with its cover unmoved.

An engaged stop, local control, out of service and the assignments survive a restart. The dock then waits as if the bay had just stopped being ready (interlocks below). A bay that takes turns reports `DOCK_TURN_UNKNOWN` until it may release the turn (6.1, 6.2).

Ground software refuses or delays a second command with the same ID until the first is acknowledged ([QGroundControl](https://github.com/mavlink/qgroundcontrol/blob/master/src/Vehicle/MavCommandQueue.cc), [MAVSDK](https://github.com/mavlink/MAVSDK/blob/main/cpp/src/mavsdk/core/mavlink_command_sender.cpp)). The stop therefore has a command of its own:

- `MAV_CMD_DOCK_STOP` stops the mechanisms and the charging of one bay, or of all bays, at once. Bays that share a mechanism are stopped together, until each one that somebody stopped is released. The dock accepts it from any system that signs it (12.2), also out of service and under local control. Any value but `MAV_BOOL_TRUE` in param 1 stops, whatever the other parameters hold, and with every parameter 0 or `NaN` it stops every bay.
- Ground software sends a stop at once, also while an earlier `MAV_CMD_DOCK_STOP` has no answer, and stops repeating an earlier release. It repeats the stop until a `DOCK_STATUS` that was sent at least 3 s later shows it.
- While a bay is stopped, the dock refuses every action on it (`DOCK_BLOCKER_FLAGS_EMERGENCY_STOP`), and the other bays go on. A stop does not reach the vehicle: its controller disarms one that is still on the pad (4).
- A release (`MAV_BOOL_TRUE` in param 1) is refused under local control, and with `DOCK_BLOCKER_FLAGS_EMERGENCY_STOP` for a stop engaged at the site. An automatic controller never sends one, because a person decides that the dock may move again.

Interlocks belong to the dock. A reader who writes only a controller can skip this list and the times at the end of the section:

- **Cover.** It does not open in wind above the dock's limit to open (8.1). It does not close while a vehicle that is not secured is on the pad, or while one is coming in. An unknown presence counts as a vehicle on the pad. After a vehicle has left the pad, the cover closes only when the vehicle is clear of it. A dock that cannot tell waits for a configured time, for example 30 s.
- **Coming in.** This is a vehicle whose bay is ready for it, and that is silent or within a configured distance (its final approach). When the bay stops being ready, the vehicle can still act on the last ready status (5.1). It then counts as coming in until it comes to rest, or a position sent at least 4 s later shows it outside that distance. Without a position, it counts for a configured time from then on, for example 60 s, longer than an approach takes.
- **At rest off its pad**, a vehicle that was coming in or has left under its own power may be in the way, unless its last known position was clear. It keeps the cover open and other vehicles out until it is clear, or the site gives the dock back.
- **Evidence.** The dock moves the vehicle, switches it off, exchanges its battery or closes the cover over it only with current evidence that it is disarmed. It stops when that evidence ends. An unknown armed state counts as armed. Without evidence, `DOCK_ACTIONS_SECURE` is refused, and `DOCK_ACTIONS_RETURN_TO_IDLE` is accepted and waits for it. A catch that is built to hold a vehicle while its motors run, such as a hook, needs none. The evidence is one of these:
  - a `HEARTBEAT` from the vehicle's flight controller, not another component, without `MAV_MODE_FLAG_SAFETY_ARMED`. It is signed where the link is signed (12.2), and no older than a configured time, for example three heartbeat periods;
  - the dock's own knowledge that motor power is off, because it senses that or has switched the vehicle off itself;
  - for a vehicle that has fallen silent in the bay, last messages that showed it disarmed and losing power (`MAV_STATE_POWEROFF`, or a critical or emergency battery).
- **Which vehicle.** Another vehicle than the expected one may have come in. The messages of the expected one are therefore evidence only once it reports itself landed, or stopped, at the dock.
- **Put in or exchanged by hand**, a vehicle is unknown. So is the one in the bay after the dock was switched off, or when the site gives the dock back, whatever its assignment. The exception is a dock that can tell that it is the same one. Until `DOCK_ACTIONS_ASSIGN` names it, the bay reports `vehicle_system_id` 0 and `DOCK_BLOCKER_FLAGS_VEHICLE_NOT_HEARD` in `launch_blockers`, and no message is evidence. An earlier switch-off never counts again, even once the vehicle is named.
- **A launch that is given up.** When a bay stops being ready for launch, for whatever reason, a launch command can still be on its way. With the vehicle on the pad, nothing then moves for 5 s, or longer where a link is slower. These are 3 s for the age of the status (4) and 2 s for the command.
- **After these 5 s**, the dock needs evidence that was sent after this wait. A bay that gives up the launch reports `DOCK_STATE_SECURING` meanwhile. If the vehicle has armed instead, a bay that was ready is ready again until the vehicle leaves or disarms, or the site takes over.
- **A silent vehicle.** A dock that cannot sense motor power opens a bay that holds a vehicle only after it has heard the vehicle. Otherwise it could not close the bay again. A vehicle that is only switched off is no blocker in a dock that can switch it on. If it does not start in time, `DOCK_BLOCKER_FLAGS_VEHICLE_NOT_HEARD` shows until the dock hears it (`DOCK_ACTIONS_VEHICLE_POWER_ON` tries again).

Figure 6 shows a launch that is given up while the command to take off is still on its way.

<p align="center">
  <img src="0022-dock-protocol/giveup.png" alt="When a launch is given up, nothing in the bay moves for 5 s, and after that only with proof that the vehicle is disarmed">
</p>

<p align="center"><em>Figure 6. Here a second controller gives up the launch while the first one's command is still on its way. Proof is a new heartbeat that says disarmed, or the dock's own knowledge that motor power is off; silence with a good battery proves nothing, and enum prefixes are omitted. Logos name example implementations.</em></p>

The dock's configuration says who may operate it:

- These are its controllers, among them the ground stations that operate the vehicles it holds or expects. The configuration can limit a controller to some bays. The dock accepts `DOCK_ACTIONS_PREPARE_RECOVERY` also from the vehicle associated with the bay (5).
- All controllers are equal: the last action on a bay counts, within the rules above. Where one must come first, the site uses `CONTROL_STATUS` (work in progress in development.xml).
- Commands with target system or component 0 are ignored.
- **Local control** protects the people who work at the dock. The dock refuses every remote action except a stop, and nothing moves unless somebody at the site makes it move. **Out of service**, it refuses every remote action that moves something. Charging, vehicle power and assignments stay possible. In both cases, no bay is ready, and the site decides about an open one.

An open bay returns to idle and closes on its own, and first secures a vehicle on its pad (with the evidence above). The times are configured, and these are examples:

| A bay that is | does so when | after |
|---|---|---|
| preparing for a launch or a recovery | it does not become ready | 3 minutes, and more than `DOCK_INFO.preparation_time` |
| ready for launch | no launch follows, counted from its first report of `DOCK_STATE_READY_FOR_LAUNCH` | 2 minutes |
| preparing or ready for launch, and left by its vehicle | no controller closes it | 30 s |
| ready for recovery, and empty | no vehicle comes in | 2 minutes |
| ready for recovery, with a vehicle that has come in | no controller secures the vehicle | 30 s |
| preparing or ready | it loses its controllers (five `HEARTBEAT` messages in a row missed from every one that may operate it) | at once |
| idle, with its cover not closed | no other action follows | 5 minutes |

Nothing in this table ends a recovery while the vehicle of the bay is expected back (but see 6.3). It is expected back if the dock has heard it within the 60 s for silent vehicles and it has not come to rest.

When a blocker appears in a bay that is preparing or ready, the first row that fits says what follows:

| Blocker | During a launch (`launch_blockers`) | During a recovery (`recovery_blockers`) |
|---|---|---|
| A stop, or a fault that prevents both | `DOCK_STATE_FAULT`, nothing moves | The same |
| Out of service, local control | `DOCK_STATE_OUT_OF_SERVICE`, or `DOCK_STATE_IDLE` with the cover where it is, nothing moves | The same |
| Weather | The bay gives up the launch | The bay returns to idle after a configured time (8.1) |
| The turn, a nearby dock that is not heard | The launch waits or yields (6.2 to 6.4) | The recovery waits (6.3, 6.4) |
| The vehicle is absent, present, armed or not heard | Nothing, the times above count | The same |
| Any other | The bay gives up the launch | The bay returns to idle |

A bay that gives up a launch secures the vehicle, with the wait and the evidence above, and returns to idle. If nothing has moved yet, it returns at once. It does not give up while the vehicle is armed, or once it has left. The vehicle's battery counts only when the launch is requested. In a bay that is preparing or ready, it sets no flag. Nor does an armed vehicle in a bay that is ready for its launch.

A bay stays open until somebody acts if its vehicle may be armed, or if a stop or a fault has left it open. The dock then sends the dock action ended early event (9).

## 4. Launch and recovery

```mermaid
%%{init: {"sequence": {"mirrorActors": false, "diagramMarginY": 65}}}%%
sequenceDiagram
  participant CT as Controller
  participant DK as Dock
  participant VH as Vehicle
  CT->>DK: MAV_CMD_DO_DOCK (PREPARE_LAUNCH)
  DK-->>CT: COMMAND_ACK (ACCEPTED, the action has started)
  DK-->>CT: DOCK_STATUS (PREPARING_LAUNCH, cover OPENING, charge NOT_CHARGING)
  DK-->>CT: DOCK_STATUS (READY_FOR_LAUNCH, cover OPEN, VEHICLE_POWERED)
  CT->>VH: arm and take off (standard mode or MAV_CMD_NAV_TAKEOFF)
  VH-->>CT: HEARTBEAT (armed), EXTENDED_SYS_STATE (in air)
  DK-->>CT: DOCK_STATUS (vehicle ABSENT)
  CT->>DK: MAV_CMD_DO_DOCK (RETURN_TO_IDLE)
  DK-->>CT: COMMAND_ACK (ACCEPTED)
  DK-->>CT: DOCK_STATUS (IDLE, cover CLOSING, then CLOSED)
  Note over CT,VH: The vehicle is away
  CT->>DK: MAV_CMD_DO_DOCK (PREPARE_RECOVERY)
  DK-->>CT: COMMAND_ACK (ACCEPTED)
  DK-->>CT: DOCK_STATUS (PREPARING_RECOVERY, cover OPENING)
  DK-->>CT: DOCK_STATUS (READY_FOR_RECOVERY, cover OPEN, LANDING_AID_ACTIVE)
  CT->>VH: return and precision land
  VH-->>CT: EXTENDED_SYS_STATE (on ground), HEARTBEAT (disarmed)
  DK-->>CT: DOCK_STATUS (vehicle PRESENT)
  CT->>DK: MAV_CMD_DO_DOCK (SECURE)
  DK-->>CT: COMMAND_ACK (ACCEPTED)
  DK-->>CT: DOCK_STATUS (SECURING, then IDLE, vehicle SECURED, CHARGING)
```

A controller first assigns a vehicle that somebody has put into the bay by hand, as at every new dock (`DOCK_ACTIONS_ASSIGN`). Until then, the dock prepares no launch (3).

An automatic controller launches only while both of these hold. It checks them before it arms the vehicle, before it commands the takeoff, and before it repeats either command:

- A `DOCK_STATUS` no more than 3 s old shows its vehicle, `DOCK_STATE_READY_FOR_LAUNCH` and no launch blocker.
- The weather is within every limit that the controller knows, by readings no more than 25 s old. These are its own limits for the vehicle and the operation, and those of a `DOCK_INFO` that names the same vehicle as `DOCK_STATUS`. The controller requests it for each launch, and again if it names another. Without a reading or a limit, a person decides, at the launch or beforehand in the controller's configuration.

If one of them fails while the vehicle stands armed on the pad, the controller disarms it, or waits with it for the turn (6.2).

A ground station warns its operator before a launch while one of them fails, names the blockers, and shows each reading next to its limit. The operator can still open the bay with `DOCK_ACTIONS_OPEN_COVER`, which no limit for launches stops. While the bay is stopped or under local control, the ground station offers no launch.

A controller starts `DOCK_ACTIONS_PREPARE_RECOVERY` at least `DOCK_INFO.preparation_time` before the vehicle arrives. If `recovery_blockers` shows that the dock would not take the vehicle back, or the dock is not ready in time, it diverts the vehicle while the energy allows. The vehicle itself, as it comes in and lands, is no reason to divert it (5.1). The alternate is a rally point or another dock. An aircraft lands only after its own check of the dock (5.1).

The sequence is the same for a vehicle that does not fly. It arms, and drives or sails out in place of the takeoff and into the bay in place of the landing. ArduPilot's rovers and boats stay armed there ([source](https://github.com/ArduPilot/ardupilot/blob/master/Rover/mode_dock.cpp), December 2026). The controller therefore disarms such a vehicle in the bay, or a component on board does without a link.

Bays or docks that share airspace also take turns (6). Figure 7 draws the sequence at the start of this section.

<p align="center">
  <img src="0022-dock-protocol/launch.png" alt="In twelve steps, from launch to recovery, the controller asks and the dock acts, then reports what it has done">
</p>

<p align="center"><em>Figure 7. Launch and recovery in six scenes: down the left side goes the controller's command, to the dock or to the vehicle, and up the right side comes the dock's status with the result. A check mark shows where the dock accepts a command and starts the action. The plate below the dock is its state; enum prefixes are omitted. Logos name example implementations.</em></p>

## 5. Recovery without a link

When the link to the site drops for the controller and the operator, an aircraft returns under its own lost-link failsafe, if one is set. PX4 and ArduPilot ship with none (December 2026). The dock and the aircraft still hear each other on the site's **local link**, for example a radio at the dock.

A vehicle is associated with the bay that holds it, or that a controller has assigned to it for recovery (`DOCK_STATUS.vehicle_system_id`). The controller assigns a bay with `DOCK_ACTIONS_ASSIGN`, or with `DOCK_ACTIONS_PREPARE_RECOVERY` and that vehicle in param 3:

- The dock refuses an assignment with `DOCK_BLOCKER_FLAGS_VEHICLE_PRESENT` while another known vehicle is in the bay. With 0 in param 3, that vehicle becomes unknown again (3), for example to correct a wrong ID.
- A bay stays assigned to the vehicle that leaves it. The assignment ends when a controller assigns the bay to another vehicle or to none, or the vehicle to another bay of the same dock.
- A controller gives away the bay of a vehicle that is still out only after it has assigned it another one and set its return point.

A vehicle can have a recovery dock other than the one it launched from. Before it leaves for that dock, its controller assigns it a bay there, and moves its home position there (`MAV_CMD_DO_SET_HOME`). Once the vehicle is secured there, the controller ends the assignment at the dock that it left (`DOCK_ACTIONS_ASSIGN` with 0 in param 3).

The controller checks before every launch where a return leads, because flight stacks have rules of their own (December 2026):

- **A rally point does not replace home.** By default, PX4 and ArduPilot's Copter return to whichever is closer ([PX4](https://docs.px4.io/main/en/flight_modes/return.html), [ArduPilot](https://ardupilot.org/copter/docs/common-rally-points.html)). Copter also leaves out a rally point more than 300 m from the vehicle.
- **A home position set by command stays** for later launches, until the flight controller restarts. Altitudes and height limits that count from home move with it.
- **A return under way keeps its destination.** To change it, the controller sets the new home position, holds the vehicle, and commands the return again.

The return point of a vehicle that goes back to a mobile dock follows the dock's `GLOBAL_POSITION_INT`. The controller updates it while it is connected, and otherwise the vehicle or a component on board does, from the local link. Whoever does this during a return starts the return again. The return point moves only to positions inside the vehicle's geofence that it can reach with its reserve. For any other position, and for a vehicle that cannot follow the dock without the controller, it is a fixed alternate.

The vehicle associated with the bay asks for it with `DOCK_ACTIONS_PREPARE_RECOVERY`. The flight controller or an onboard computer sends this when the vehicle starts its return. It sends it again whenever the bay is idle while the vehicle is on its way back. The dock may also prepare on its own when it sees that vehicle return, unless it hears another dock that names the same vehicle.

The vehicle finds its bay by its own system ID in `DOCK_STATUS`. If two docks name it, for example also the one that it left, its bay is the one closest to its return point.

### 5.1 The aircraft's check before landing

An aircraft starts its final approach to a dock only after it has seen, in a `DOCK_STATUS` no more than 3 s old:

- its bay in `DOCK_STATE_READY_FOR_RECOVERY`,
- the cover open (a bay without a cover always reports it open), and
- no vehicle in the bay (`DOCK_VEHICLE_STATE_ABSENT`; unknown does not pass). A dock that receives aircraft must therefore sense whether a vehicle is in the bay.

An aircraft that needs a landing target must also see it, because even `PRECISION_LAND_MODE_REQUIRED` lands normally without one.

If a later status shows during the descent that the bay has left `DOCK_STATE_READY_FOR_RECOVERY`, the aircraft climbs away. A change of `vehicle_state` alone does not count, because the pad senses the aircraft itself. If the status only stops arriving, the aircraft goes on, because the dock keeps the bay open for it (3).

An aircraft that fails the check or climbs away holds while its energy allows. It then lands at an alternate under its failsafe configuration. It goes there at once if `recovery_blockers` shows the weather, a flag that it cannot sort, or a reason that needs somebody to act (3). For a nearby dock that is not heard, it holds.

At a bay with a cover, or one that takes turns, a vehicle that does not fly waits outside until it has seen the same.

The check runs in the flight stack, or in an onboard component (a companion computer). Without a ground link, this component commands the hold and the landing at the alternate itself. PX4 and ArduPilot take its hold for the operator's command, and do not resume the return ([PX4](https://docs.px4.io/main/en/config/safety.html)).

The component hears the dock on a link of its own, or through a flight controller that passes on signed messages and messages that it does not know. PX4 does so after v1.18 ([PX4-Autopilot#28891](https://github.com/PX4/PX4-Autopilot/pull/28891)), and ArduPilot from 4.7 with bit 3 of `MAVx_OPTIONS` ([source](https://github.com/ArduPilot/ardupilot/blob/master/libraries/GCS_MAVLink/GCS_MAVLink_Parameters.cpp), December 2026).

Without the check, an aircraft returns only to a bay that has no cover and takes no turns (6), also when its link is lost. For any other bay, its return point is an alternate outside the approach area. Before the launch, the controller makes that alternate the aircraft's home position (5). It warns its operator that the aircraft does not recover into its dock.

Figure 8 follows an aircraft that comes back without its link.

<p align="center">
  <img src="0022-dock-protocol/nolink.png" alt="An aircraft that has lost its link asks its dock to open, and lands there only if it sees the bay ready, open and empty">
</p>

<p align="center"><em>Figure 8. An aircraft whose link has dropped comes back on its own, asks its dock to prepare, and lands only after it has seen its bay ready, open and empty in the dock's status. It holds while waiting can help and its energy allows, and otherwise goes to an alternate, here a rally point; enum prefixes are omitted. Logos name example implementations.</em></p>

## 6. Docks that share airspace

A dock with one bay that stands alone can go on with section 7. This section applies where docks, or the bays of one dock, are so close together that their aircraft cannot take off and land independently. Docks whose vehicles share a ramp or a berth can follow the same rules for that approach.

These docks take turns at all times. One automatic controller that serves all of them also sequences launches and landings itself, one aircraft at a time, and holds the others clear. It then finds the turn free. Within one dock, the same rules need no message. Docks that take turns with others set `DOCK_CAP_FLAGS_TURNS` and send this message:

```xml
<message id="528" name="DOCK_APPROACH_STATUS">
  <wip since="2026-12"/>
  <!-- This message is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Turn of one bay, where docks share airspace. Broadcast on the site's local link, for each bay at 1 Hz and at once on a change of turn or flags, only by docks that take turns (DOCK_CAP_FLAGS_TURNS). A dock treats a nearby dock it has not heard for 3 s as holding the turn with its approach in use.</description>
  <field type="int16_t" name="recovery_margin" units="s" invalid="INT16_MAX">Flight time that the vehicle will have left above its reserve when it reaches the bay. Negative: it will arrive below its reserve. INT16_MAX: unknown.</field>
  <field type="uint8_t" name="bay_id" instance="true" minValue="1">Bay number (DOCK_STATUS.bay_id).</field>
  <field type="uint8_t" name="vehicle_system_id" invalid="0">System ID of the vehicle that takes off or comes in. 0: none or unknown.</field>
  <field type="uint8_t" name="turn" enum="DOCK_TURN">Whether the bay has the turn.</field>
  <field type="uint8_t" name="flags" enum="DOCK_APPROACH_FLAGS">Conditions of the approach.</field>
</message>
<enum name="DOCK_TURN">
  <wip since="2026-12"/>
  <!-- This enum is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Whether a bay has the turn, where nearby docks share airspace. A receiver treats a value it does not know as a bay that holds the turn.</description>
  <entry value="0" name="DOCK_TURN_UNKNOWN">
    <description>Unknown, for example after a restart. Treated as holding the turn.</description>
  </entry>
  <entry value="1" name="DOCK_TURN_NONE">
    <description>The bay does not need the turn, has released it or lets others go first.</description>
  </entry>
  <entry value="2" name="DOCK_TURN_WAITING">
    <description>The bay is due to prepare a recovery and waits for the turn.</description>
  </entry>
  <entry value="3" name="DOCK_TURN_LAUNCH">
    <description>The bay holds the turn for a launch.</description>
  </entry>
  <entry value="4" name="DOCK_TURN_RECOVERY">
    <description>The bay holds the turn for a recovery.</description>
  </entry>
</enum>
<enum name="DOCK_APPROACH_FLAGS" bitmask="true">
  <wip since="2026-12"/>
  <!-- This enum is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Conditions of a bay that takes turns (DOCK_APPROACH_STATUS.flags).</description>
  <entry value="1" name="DOCK_APPROACH_FLAGS_IN_USE">
    <description>A vehicle of the bay is taking off or landing in the bay's approach area, or may be, because the dock does not hear it. The bay does not yield the turn.</description>
  </entry>
  <entry value="2" name="DOCK_APPROACH_FLAGS_RECOVERY_URGENT">
    <description>The vehicle that the bay prepares for reports a critical or emergency battery, or an emergency.</description>
  </entry>
</enum>
```

In short, one bay at a time holds the turn. Recoveries go before launches, an aircraft with a critical battery before the others, and then the one with the least flight time to spare. A dock that falls silent counts as holding the turn with its approach in use.

### 6.1 Taking turns

The site configures which docks share airspace, and each dock listens to the others. Each pad has a landing marker of its own. At most one of these bays at a time is ready for a launch, ready and empty for a landing, or has its approach in use.

A bay holds the turn (`DOCK_TURN_LAUNCH` or `DOCK_TURN_RECOVERY`) from when it takes it (6.3) until it releases it. Meanwhile it prepares, is ready, and has its approach in use. It releases the turn once none of these is true any more, but a bay that was ready keeps it at first (6.2). A bay that only waits does not hold it. The bay that takes the turn next may prepare while this one still releases it.

A bay whose aircraft has landed on the pad and disarmed releases the turn (`DOCK_TURN_NONE`), also while the aircraft is not yet secured. So does a bay whose aircraft has stood on the pad in silence for a configured time, for example 20 s, armed or not. A launch there is given up first, and the turn stays for the 5 s of section 3. The dock still moves nothing without evidence (3). In section 6, an unknown vehicle (3) counts as silent.

If an aircraft leaves the pad again, its bay stops being ready for recovery and waits for the turn.

Figure 9 shows docks that take turns.

<p align="center">
  <img src="0022-dock-protocol/turns.png" alt="Docks that share airspace take turns, so that only one of their approaches is in use at a time">
</p>

<p align="center"><em>Figure 9. The dock on the left holds the turn while its aircraft lands, and the other aircraft waits outside both approach areas until its own bay is ready. Every dock works out the same order from the DOCK_APPROACH_STATUS of all, its own included; the times to spare are examples, and names are shortened.</em></p>

### 6.2 The approach area

A bay's approach area is the volume around it that its aircraft use for takeoff and the final approach, configured for the site. It takes the place of the distance in section 3. Holding points lie outside every approach area of the nearby docks. Each aircraft has a holding point and an alternate of its own, because without a link nobody sequences them there.

The bay sets `DOCK_APPROACH_FLAGS_IN_USE` during two intervals:

| From when | Until |
|---|---|
| its aircraft arms on the pad while the bay holds the turn, or takes off without it | the aircraft has left the approach area, or has disarmed on the pad |
| its aircraft enters the approach area to land, or falls silent for 3 s while the bay is ready for it | the aircraft is on the pad, or is heard outside the area |

The flag also clears when the dock has had no position from the aircraft for a configured time. This time, for example 60 s, is longer than any takeoff or approach takes. It clears as well when the aircraft reports itself landed (`EXTENDED_SYS_STATE.landed_state`) and disarmed anywhere. The bay then falls back to the no-landing timeout (6.3).

A launch commits when its aircraft arms on the pad while its bay holds the turn. A landing commits when its aircraft enters the approach area after seeing the bay ready. After that nothing preempts the bay, urgent aircraft included, because an aborted takeoff or final approach would create the conflict that the turn prevents. A commitment lasts well under a minute, and an aircraft that cannot wait that long lands under its failsafe.

The dock can learn of a commitment late. A bay that was ready therefore keeps the turn at first:

- When it stops being ready for a launch with its aircraft on the pad, it keeps the turn until it has the evidence that section 3 demands after the 5 s. If the aircraft has armed instead, the launch has committed.
- When it stops being ready for a recovery, it keeps the turn until its aircraft no longer counts as coming in (3).

A bay becomes ready only when no other bay holds the turn or has its approach in use. It waits at least 8 s after it took the turn. In 3 s, every nearby dock hears of the turn, or counts this dock as silent (6.4). For another 3 s, an aircraft can act on an earlier ready status (5.1). The other 2 s are for messages that are each up to 0.5 s late. The aircraft therefore sends its position at 2 Hz or more.

Figure 10 shows the turn passing to the next dock, and what the 8 s are made of.

<p align="center">
  <img src="0022-dock-protocol/handover.png" alt="When one aircraft is down and disarmed, the next dock takes the turn, and is ready 8 s later at the earliest">
</p>

<p align="center"><em>Figure 10. The 8 s run while the cover opens, so they delay only a bay that would be ready sooner. A neighbor that does not hear the dock with the turn counts it as silent within the same 3 s, and waits as well; names are shortened.</em></p>

While a nearby approach is in use, a bay that was ready for launch reports `DOCK_STATE_PREPARING_LAUNCH`. One that was ready for recovery waits for the turn again, unless its own approach is in use. As a second guard, an automatic controller that hears `DOCK_APPROACH_STATUS` arms the aircraft first. It commands the takeoff only once its own bay reports its approach in use and no nearby bay does. If two bays report it at once, the aircraft on the pad waits for the other, and a ground station warns its operator.

### 6.3 Which bay takes the turn

A dock starts to prepare a recovery only when it expects the aircraft within its preparation time (`DOCK_INFO.preparation_time`, at least the 8 s of 6.2). It estimates the arrival from the aircraft's position on the local link and its configured return speed. An aircraft that is still far, or that the dock does not hear yet, thus does not hold up one that is near. The local link must therefore reach the holding points.

A request that comes earlier, or before the turn is free, is accepted and waits. The bay reports `DOCK_STATE_PREPARING_RECOVERY` with its cover closed, and `DOCK_BLOCKER_FLAGS_TURN` in `recovery_blockers` while it has to wait for another bay. Once the preparation is due, it also reports `DOCK_TURN_WAITING`. The bay stops waiting when it no longer expects the aircraft back (3). For one that it has not heard since the request, it stops when its time to become ready is over.

A launch does not wait for the turn. While a nearby bay holds it or has its approach in use, `launch_blockers` shows `DOCK_BLOCKER_FLAGS_TURN`, and the dock refuses to prepare a launch. To launch several vehicles soon after each other, a controller opens the next covers and switches those vehicles on beforehand. Neither needs the turn.

With each `DOCK_APPROACH_STATUS` that it sends or hears, every dock ranks the bays that wait for the turn or hold it. It goes by the last status of each, its own included, in this strict order:

1. a bay whose approach is in use comes first, and never yields (if two do, an automatic controller does not launch from the pad, 6.2);
2. then a recovery before a launch;
3. among recoveries, an urgent aircraft (`DOCK_APPROACH_FLAGS_RECOVERY_URGENT`) before one that is not;
4. then the smaller `recovery_margin`, with an unknown margin (`INT16_MAX`) last;
5. then the lower `vehicle_system_id`, and then the lower system ID of the dock, for equal values only.

Among launches, no bay takes the turn from another. If two took it before they heard each other, the one with the lower `vehicle_system_id` keeps it.

An aircraft is urgent when it reports a critical or emergency battery (`MAV_BATTERY_CHARGE_STATE_CRITICAL`, `MAV_BATTERY_CHARGE_STATE_EMERGENCY`), or `MAV_STATE_EMERGENCY` in its `HEARTBEAT`. A failsafe return (`MAV_STATE_CRITICAL`) alone is not urgent.

A bay's `recovery_margin` is the aircraft's remaining flight time, minus its time to reach the bay, minus its reserve:

- The remaining flight time is `BATTERY_STATUS.time_remaining`, with several batteries the smallest. A value of 0 means not provided, and the dock then uses its own estimate, if it has one.
- The time to reach the bay is taken at the aircraft's return speed.
- The reserve is the flight time that the aircraft needs to reach its alternate and land there.

Each dock is configured with the return speed and the reserve of every aircraft that may land there. Without them, or without a remaining flight time, it reports the margin as unknown. A holding aircraft's margin falls by 1 s each second, so its rank rises by itself. At a margin of 0, it lands at its alternate under its failsafe configuration.

When the turn is free, the waiting bay that ranks first takes it. A waiting bay may also take it from a holder that ranks after it, while the holder's approach is not in use. Between two recoveries that are both urgent, or both not, its margin must also be smaller by more than a configured tolerance, for example 60 s. Docks need not agree on it. The aircraft that yielded can take the turn back only after its margin has fallen by more than twice the tolerance.

A bay that holds the turn yields when a bay that ranks before it takes the turn too. When two bays start at once, the one that ranks after the other yields in the same way:

- A launch stops, secures its aircraft (3) and returns to idle. A controller may prepare it again.
- A recovery goes back to waiting once it has released the turn (6.2). Its aircraft sees the bay leave `DOCK_STATE_READY_FOR_RECOVERY`, and holds at its own point.

A launch does not yield to a nearby approach in use, but waits for it (6.2), while its configured times (3) keep running.

A bay that is ready for recovery, with its approach not in use, does not wait forever. It returns to idle after a configured time without a landing (the **no-landing timeout**), for example 60 s, even with its aircraft expected back (3). This also releases the turn of an aircraft in `MAV_STATE_EMERGENCY` that cannot land in the bay.

The bay prepares again when its aircraft repeats the request, but lets the others go first, even if its own aircraft is urgent. It reports `DOCK_TURN_NONE` until a nearby bay has used the turn, or until none waits for it or holds it.

### 6.4 Silent neighbors and fixed turns

After 3 s without the `DOCK_APPROACH_STATUS` of a nearby dock, a dock treats it as holding the turn with its approach in use. This holds for launches and recoveries alike, until it hears that dock again. Meanwhile, both blocker fields show `DOCK_BLOCKER_FLAGS_NEARBY_NOT_HEARD`. Its own bays release the turn (6.2) and report `DOCK_TURN_NONE`, so that they hold up no dock that still hears them. They take it again as section 6.3 allows.

The nearby dock not heard event gives the silent dock's system ID (9). A person at the site who confirms that this dock is not operating removes it from the sequencing in the configuration. It is included again as soon as it is heard. A mobile dock that was last heard outside the shared airspace does not count as nearby.

A site may instead configure fixed turns, which need no link between the docks. Each dock may then hold the turn only in its own time slots, from a common clock. It stops being ready early enough for its aircraft to finish within the slot. Outside the slot, both blocker fields show `DOCK_BLOCKER_FLAGS_TURN`. Fixed turns do not apply the order. An urgent aircraft that cannot wait for its dock's slot lands at its alternate.

## 7. Charging and arming

A dock stops charging, and reports `DOCK_CHARGE_STATE_NOT_CHARGING` or `DOCK_CHARGE_STATE_CHARGED`, before its vehicle arms. If the vehicle arms all the same, for example from another ground station, the dock stops charging at once. It starts no charging while the vehicle reports itself armed, or while a launch command can be on its way (3).

While a vehicle is armed, its battery must not report `MAV_BATTERY_CHARGE_STATE_CHARGING`, and its low-battery failsafes must be valid from the launch. In one case that PX4 fixed, an aircraft armed while still charging on a dock, and had no low battery failsafe for the whole flight ([PX4-Autopilot#29012](https://github.com/PX4/PX4-Autopilot/pull/29012)).

## 8. Ground weather

`GROUND_WEATHER` carries what a weather station on the ground measures. A dock that has one sets `DOCK_CAP_FLAGS_WEATHER` and publishes the message. A station that is a component of its own can send it too, as [suggested](https://github.com/mavlink/mavlink/pull/1146#issuecomment-533362987) for a charging station in 2019. It publishes its position with `GLOBAL_POSITION_INT`, and `id` tells several stations of one sender apart.

```xml
<message id="522" name="GROUND_WEATHER">
  <wip since="2026-12"/>
  <!-- This message is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Weather measured by a station on the ground, for example at a dock or a launch site. Broadcast by the station at 0.2 Hz to 1 Hz, and at once on a change of precipitation_type, precipitation_intensity or flags. A receiver treats a station it has not heard for five of its periods (25 s at 0.2 Hz) as unknown.</description>
  <field type="uint64_t" name="time_usec" units="us">Timestamp of the measurement (UNIX Epoch time or time since system boot). The receiving end can infer timestamp format (since 1.1.1970 or since system boot) by checking for the magnitude of the number.</field>
  <field type="float" name="wind_speed" units="m/s" invalid="NaN">Mean wind speed over wind_averaging_period. NaN: not measured.</field>
  <field type="float" name="wind_gust" units="m/s" invalid="NaN">Highest wind speed over gust_period. NaN: not measured.</field>
  <field type="float" name="wind_direction" units="deg" minValue="0" maxValue="360" invalid="NaN">Azimuth (relative to true north) from where the wind is blowing. NaN: not measured, or calm.</field>
  <field type="float" name="pressure" units="hPa" invalid="NaN">Air pressure at the station. NaN: not measured.</field>
  <field type="float" name="precipitation_rate" units="mm/h" invalid="NaN">Precipitation rate. NaN: not measured (see precipitation_intensity).</field>
  <field type="float" name="visibility" units="m" invalid="NaN">Horizontal visibility. NaN: not measured.</field>
  <field type="float" name="cloud_base" units="m" invalid="NaN">Height of the lowest cloud base above the station. INFINITY: no cloud detected. NaN: not measured.</field>
  <field type="int16_t" name="temperature" units="cdegC" invalid="INT16_MAX">Air temperature. INT16_MAX: not measured.</field>
  <field type="uint16_t" name="humidity" units="c%" invalid="UINT16_MAX">Relative humidity. UINT16_MAX: not measured.</field>
  <field type="uint16_t" name="wind_averaging_period" units="s" invalid="0">Averaging period of wind_speed, typically 2 or 10 minutes. 0: unknown.</field>
  <field type="uint16_t" name="gust_period" units="s" invalid="0">Period over which wind_gust is the highest, typically 10 minutes. 0: unknown.</field>
  <field type="uint8_t" name="id" instance="true" minValue="1">Station number, starting at 1.</field>
  <field type="uint8_t" name="precipitation_type" enum="GROUND_WEATHER_PRECIPITATION">Type of precipitation.</field>
  <field type="uint8_t" name="precipitation_intensity" enum="GROUND_WEATHER_INTENSITY">Intensity of precipitation, for a station that reports a level and not a rate.</field>
  <field type="uint8_t" name="flags" enum="GROUND_WEATHER_FLAGS">Weather hazards detected.</field>
</message>
```

```xml
<enum name="GROUND_WEATHER_PRECIPITATION">
  <wip since="2026-12"/>
  <!-- This enum is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Type of precipitation.</description>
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
<enum name="GROUND_WEATHER_INTENSITY">
  <wip since="2026-12"/>
  <!-- This enum is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Intensity of precipitation, for stations that report a level and for limits (DOCK_INFO.max_launch_precipitation).</description>
  <entry value="0" name="GROUND_WEATHER_INTENSITY_UNKNOWN">
    <description>Unknown or not measured.</description>
  </entry>
  <entry value="1" name="GROUND_WEATHER_INTENSITY_NONE">
    <description>No precipitation.</description>
  </entry>
  <entry value="2" name="GROUND_WEATHER_INTENSITY_LIGHT">
    <description>Light (rain: less than 2.5 mm/h).</description>
  </entry>
  <entry value="3" name="GROUND_WEATHER_INTENSITY_MODERATE">
    <description>Moderate (rain: 2.5 to 10 mm/h).</description>
  </entry>
  <entry value="4" name="GROUND_WEATHER_INTENSITY_HEAVY">
    <description>Heavy (rain: 10 mm/h or more).</description>
  </entry>
</enum>
<enum name="GROUND_WEATHER_FLAGS" bitmask="true">
  <wip since="2026-12"/>
  <!-- This enum is work-in-progress and it can therefore change. It should NOT be used in stable production environments. -->
  <description>Weather hazards that a station detects. A clear flag means that the station did not detect the hazard, or cannot.</description>
  <entry value="1" name="GROUND_WEATHER_FLAGS_LIGHTNING">
    <description>Lightning within the station's detection range.</description>
  </entry>
  <entry value="2" name="GROUND_WEATHER_FLAGS_ICING">
    <description>Icing conditions.</description>
  </entry>
</enum>
```

- One message is one observation with one time. It therefore repeats the temperature, humidity and pressure of `HYGROMETER_SENSOR` and `SCALED_PRESSURE`.
- The fields are what docks report today (wind, temperature and precipitation, some only as a level), and what airport stations add ([US guide](https://www.weather.gov/media/asos/aum-toc.pdf)).
- The levels for rain are those of the WMO ([guide](https://old.wmo.int/extranet/pages/prog/www/IMOP/publications/CIMO-Guide/Prelim_2018_ed/8_I_14_en_MR_clean.pdf), annex). US stations call rain heavy from 0.30 inch (7.6 mm) per hour ([handbook](https://www.icams-portal.gov/resources/ofcm/fmh/FMH1/fmh1_2019.pdf), table 8-1).
- Fields that a station does not measure take their invalid value. A clear bit in `flags` does not prove that a hazard is absent, because not every station can detect it.
- The wind is a mean and the gust a peak, each over the period that the message gives. US stations report a 2-minute mean and the highest gust of the past 10 minutes (the same handbook, chapter 5). On a moving dock, both are corrected for the dock's own motion, as on ships ([WMO guide](https://old.wmo.int/extranet/pages/prog/www/IMOP/publications/CIMO-Guide/Prelim_2018_ed/8_II_4_en_MR_tc.pdf), 4.2.2.6.2).

### 8.1 Limits, blockers and readings

`DOCK_INFO` has the limits, `DOCK_STATUS` shows the weather that stops a launch or a recovery at the moment, and `GROUND_WEATHER` carries the readings. A dock with weather sensors publishes the readings that it goes by.

**A launch and a recovery have different limits.** One maker's manual shows this for the wind ([manual](https://support.skydio.com/hc/article_attachments/53404046050203), printed pages 145, 146 and 262). Launches and landings are rated up to 27 mph (`max_launch_wind_speed`, 12 m/s). The drone should not be flown in winds or gusts above 28 mph (`max_launch_wind_gust`, 12.5 m/s). The dock should not be opened above 40 mph (`max_open_wind_speed`, 17.9 m/s).

At 35 mph, such a dock shows the wind in `launch_blockers` only. It keeps its drone in, and still opens for one that is out. That landing is outside its rating, but its open dock can be the best place to land. Figure 11 follows the wind at a dock through one day, with the two limits and the two blocker fields.

<p align="center">
  <img src="0022-dock-protocol/weather.png" alt="Between the limit for a launch and the limit to open, the dock keeps its drone in and still opens for one that is out">
</p>

<p align="center"><em>Figure 11. One day at a dock, with one maker's limits for the mean wind (8.1). Above the lower limit the wind stops only a launch, and above the higher one also a recovery; the ribbons show only the flag WIND, the day is an example, and enum prefixes are omitted.</em></p>

Weather stops a recovery only where an open dock would be damaged or endanger people. In practice, that is wind above the limit to open.

**The site gives the dock the limits for a launch**, for each vehicle and whoever made it, like the return speed and the reserve (6.3). `DOCK_INFO` holds the strictest of the vehicle's limit, the dock's own rating for launches and a tighter limit of the site. For an empty bay, the vehicle is the one assigned to it.

- Without the limits of the vehicle, the fields for a launch are not provided, even when the dock applies a rating of its own. A controller would take that rating for the limit of the vehicle.
- A site can leave the decision on a limit to the operator. The dock then gives the limit and sets no flag for it.

**No flag does not mean good weather.** The wind at flight height can be stronger than at the dock. A sensor close to a wall can be wrong by a quarter ([WMO guide](https://old.wmo.int/extranet/pages/prog/www/IMOP/publications/CIMO-Guide/Prelim_2018_ed/8_I_5_en_MR_tc.pdf), 5.9.2). Without working weather sensors, a clear flag proves nothing.

The readings show a person who is not at the dock how close the weather is to a limit, and whether it gets worse. The vehicle's estimator can use the wind before the takeoff (`MAV_CMD_EXTERNAL_WIND_ESTIMATE`).

When weather stops a recovery under way:

- An open bay stays open for a configured time, for example 60 s, for a vehicle that is close. It then returns to idle, unless the vehicle is coming in. A bay whose cover is still closed returns to idle at once.
- A vehicle that is farther away goes elsewhere. Its controller sends it to another dock or an alternate while its energy allows (4). Without a link, it goes by its own check (5.1).

A weather flag clears once the weather has been within the limit for a configured time, for example the 10 minutes of the gust reading.

## 9. Events

Docks announce changes through the existing events interface, with translation. This RFC proposes these events for the libevents `common` namespace (identifiers are allocated there):

| Event | Arguments | Log level |
|---|---|---|
| Dock fault raised | bay (uint8), faults (`DOCK_FAULT_FLAGS`) | Warning, or Critical for smoke or fire |
| Dock fault cleared | bay, faults | Info |
| Dock action ended early | bay, action (`DOCK_ACTIONS`), reasons (`DOCK_BLOCKER_FLAGS`; 0 if a time of section 3 or the loss of the controllers ended it) | Warning |
| Dock blockers changed | bay, launch blockers, recovery blockers (`DOCK_BLOCKER_FLAGS`) | Notice |
| Nearby dock not heard | dock system (uint8) | Warning |

The dock action ended early event also covers what the dock starts itself, for example a return to idle that an armed vehicle prevents (3). The dock blockers changed event skips flags that come with every flight: busy, the turn, and a vehicle that is absent, present or armed.

Current conditions are always in `DOCK_STATUS`. Only what stands behind `DOCK_BLOCKER_FLAGS_OTHER` is in an event alone. The dock sends that event when the flag sets, and again with each refusal for this reason.

## 10. Rates and bandwidth

`DOCK_STATUS` is 31 bytes at 1 Hz per bay, plus on change, and `GROUND_WEATHER` 48 bytes at 0.2 Hz to 1 Hz. With header, checksum and signature (25 bytes), that is at most about 130 bytes per second for a dock with one bay. Each further bay adds 56. `DOCK_APPROACH_STATUS` (6 bytes) adds 31 per bay on the site's local link. `DOCK_INFO` has 29 bytes.

On limited links a receiver lowers these rates with `MAV_CMD_SET_MESSAGE_INTERVAL`, for the link that the command comes on ([guide](https://mavlink.io/en/guide/message_rates.html)). It then waits for five of the longer periods before it treats a bay as unknown. Changes are still sent at once. A receiver can also ask for `DOCK_STATUS` and `GROUND_WEATHER` (`MAV_CMD_REQUEST_MESSAGE`, with the bay or station number in param 2, 0 for all).

On high-latency links, for example some satellite links, MAVLink's [high latency protocol](https://mavlink.io/en/services/high_latency.html) sends only commands and `HIGH_LATENCY2`, and no `HEARTBEAT`. There, a dock also sends `DOCK_STATUS` on a change, and repeats it and `GROUND_WEATHER` at a configured interval, for example every 10 minutes. This interval takes the place of the periods in the definitions. A controller on such a link does not count as lost, but the configured times still close its bay (3).

On the site's local link, a dock keeps sending `DOCK_STATUS` and `DOCK_APPROACH_STATUS` at 1 Hz, whatever rate other links use. Returning vehicles (5.1) and nearby docks (6.4) need them. If it cannot separate the links, it does not lower the rate.

A dock has to hear its vehicles, on a direct link or through the controller. Unless it senses motor power, it needs their `HEARTBEAT` (3). It asks for `EXTENDED_SYS_STATE`, `GLOBAL_POSITION_INT` and `BATTERY_STATUS` with `MAV_CMD_SET_MESSAGE_INTERVAL`, or each vehicle is configured to send them. ArduPilot's Copter, for example, sends little more than its `HEARTBEAT` until somebody asks ([source](https://github.com/ArduPilot/ardupilot/blob/master/libraries/GCS_MAVLink/GCS_MAVLink_Parameters.cpp), December 2026).

## 11. Use with the tasking protocol and the DFR profile

Toward a dock, a task manager ([RFC 0023](https://github.com/mavlink/rfcs/pull/34)) is an automatic controller. RFC 0023, section 19, says how it chooses bays and turns the dock's status into its own readiness. The DFR profile ([RFC 0021](https://github.com/mavlink/rfcs/pull/32)) says what a public-safety program needs of its docks. Neither changes a rule of this protocol.

## 12. Safety and security

### 12.1 Hazards the design addresses

| Hazard | Mechanism in this protocol | What stays outside it |
|---|---|---|
| A closed cover is read as a secured vehicle | Separate fields (2) | How ground software presents them |
| Dock mechanisms move with a vehicle on the pad or armed | Evidence that it is disarmed, the wait after a launch is given up, the stop (3) | Dock hardware safety |
| The dock moves, or a vehicle launches or comes in, while a person is at the dock | Local control and the stop at the site, also across a restart (3) | Site safety procedures, warning light and sound at the dock, and the operator's check that the area is clear |
| A battery burns in the dock | The charging ends, and the fault is reset only at the site (2) | Detection, extinguishing and ventilation in the dock |
| A broadcast command reaches every dock | Broadcasts are ignored (3) | |
| A bay stays open after a launch or a landing | The dock closes it on its own (3) | |
| The cover closes on a vehicle that is leaving, or whose link drops while it comes in | Interlocks (3) | |
| An aircraft descends onto a dock that is not open or not ready | The check before landing, or an alternate (5.1) | Dock checks in flight stacks or companion computers |
| The dock cannot receive a vehicle whose link is lost, or has moved away | Preparation at the vehicle's request, a return point that follows the dock, alternates (5) | Energy model of the vehicle |
| Two aircraft use the same approach | Turns; a silent neighbor counts as using its approach (6) | Deconfliction with other traffic |
| The vehicle arms while still charging and loses its low-battery failsafe | Charging stops before arming (7) | Flight stack battery handling |
| A vehicle launches, or the dock opens, in weather that it cannot stand | Limits and blockers (4, 8.1) | The operator's weather decision; limits that do not fit the vehicle |
| No blocker is read as a permission to launch | What the fields mean (2) | How ground software presents them |
| Stale or missing information looks current | Timestamps, rates and unknown values (Principle 4; sections 2 and 10) | |

### 12.2 Security

- Links between docks, vehicles and controllers use MAVLink 2 message signing. A dock ignores every command that is not signed, the stop included. Signing libraries decide by message ID which unsigned messages pass, so an exception for the stop would admit every unsigned command. People at the site have the button. A dock keeps its signing time across a restart ([guide](https://mavlink.io/en/guide/message_signing.html#timestamp)), or a recorded command would work again.
- The same holds for status. Vehicles land (5.1) and follow their dock (5), controllers launch (4), and docks move (3, 5) and take turns (6) only on signed messages. PX4, for example, accepts a `HEARTBEAT` without a signature on every link ([documentation](https://docs.px4.io/main/en/mavlink/message_signing)). The only exception to both is a link that the configuration marks as physically protected.
- Whoever can check a signature can also sign in another's name, and only the dock's interlocks limit what a false command can do. An observer therefore gets no key: it can read signed messages without one.
- PX4 and ArduPilot use one key for all links of a vehicle ([PX4](https://docs.px4.io/main/en/mavlink/message_signing), [ArduPilot](https://github.com/ArduPilot/ardupilot/blob/master/libraries/GCS_MAVLink/GCS_Signing.cpp)). A dock that holds this key can therefore also command the vehicle. When a dock or a vehicle is lost or stolen, every key that it held is replaced.
- Docks of different operators that take turns (6) send `DOCK_APPROACH_STATUS` over a link with a key of its own, and accept no command on it.
- A receiver keeps a signing stream for each component that it hears. The reference C library has room for 16, and rejects signed messages from any further component until it restarts ([guide](https://mavlink.io/en/mavgen_c/message_signing_c.html)). Docks, vehicles and stations on a link with more components raise this limit.
- MAVLink does not encrypt. Links outside a protected network run over an encrypted, authenticated transport such as a VPN or TLS tunnel.
- Dock positions reveal where an operation works from, and should not be republished beyond what is required.

## 13. Compatibility and implementation

### 13.1 Compatibility

- All new messages, commands and enums go into development.xml with `<wip since="2026-12"/>`.
- Proposed IDs: messages 520 to 522 and 528, and commands 5400 and 5403. At the time of writing these were free in every dialect, in ArduPilot's fork of the definitions and in every open pull request. [RFC 0023](https://github.com/mavlink/rfcs/pull/34) proposes the IDs in between. The maintainers allocate the final values.
- The definitions were checked against the full upstream set (mavlink/mavlink at bff594d, 2026-12-18), alone and together with those of RFC 0023. The check covers the schema, unique IDs and names, enum references and payload sizes (largest 48 bytes).
- `DOCK_BLOCKER_FLAGS` has no entry for 0, because the upstream consistency check allows none in a bitmask. Its bit 31 is never used, because `COMMAND_ACK.result_param2` is a signed number.

### 13.2 Extending the definitions

Another dialect, or one deployment for its own use, can add values and bits to every enum in this proposal. mavgen merges the entries of an enum across the files that a dialect includes. The upper part of each range is theirs:

| | These definitions and their revisions | Everybody else |
|---|---|---|
| Values | 0 to 127 | 128 to 254 (255 is never used) |
| Bits of a 32-bit field | 0 to 23 | 24 to 31 |
| Bits of a 16-bit field | 0 to 11 | 12 to 15 |
| Bits of an 8-bit field | 0 to 5 | 6 and 7 |

- **Who takes which.** A published dialect takes the lowest free numbers of that part, private use the highest (30 in `DOCK_BLOCKER_FLAGS`, 13.1). Dialects that never share a build or a link can use the same number.
- **More data.** An extension puts them in a message of its own, which names the bay by the dock's system ID and `bay_id`. An added action can also use params 4 to 7 of `MAV_CMD_DO_DOCK`. The messages of this RFC get new fields only in a revision, because a receiver could not tell two versions of extension fields apart.
- **Refinements.** Where a standard value fits, an extension sends it, and puts the detail in its own message.
- **Shared links.** On a link between two deployments, a sender uses only added values that both define alike. Routers pass every message on unchanged.

An extension never makes a receiver unsafe. An enum whose unknown values could mislead a receiver says how it treats them. A dock denies an action that it does not know. An unknown fault bit is a fault, and an unknown weather hazard or type of precipitation an adverse condition for a launch. Any other unknown value or bit is shown and logged, and never acted on.

`DOCK_INFO.supported_actions` covers the actions with values 0 to 31. Support for other values is learned from the command's result.

### 13.3 Implementation and prototyping plan

The proposal is prototyped in development.xml before anything is promoted. Once the design is agreed, pull requests follow for development.xml, mavlink/libevents (the dock events, 9) and the MAVLink developer guide. The author ([TSC21](https://github.com/TSC21)) will implement, first:

1. In PX4, the dock check before landing (5.1), tested in simulation first. PX4 builds work-in-progress definitions only into its `mavlink-dev` variants ([PX4-Autopilot#30129](https://github.com/PX4/PX4-Autopilot/pull/30129)), so the check reaches a release once `DOCK_STATUS` is in common.xml.
2. In QGroundControl, dock status, weather and actions. QGroundControl creates vehicles and reads events only for autopilot components today, so docks need explicit support.

Promotion to common.xml needs at least one core flight stack that implements the definitions ([standard definitions](https://mavlink.io/en/messages/)). The dock check in PX4 is meant to be that implementation for `DOCK_STATUS`. For the other definitions, it is an open question (see Unresolved Questions).

### 13.4 Interoperability tests

Each test states the inputs and the expected observable result.

<details>
<summary>21 tests for every dock, and two for docks that take turns</summary>

1. **Launch and recovery.** A controller runs the sequence of section 4. The dock accepts each command when it starts the action, and `DOCK_STATUS` shows each change in order. `launch_blockers` is 0 until the vehicle has left. In a second run, the controller sends nothing after the launch and after the landing. The dock closes the bay, and later secures the vehicle, on its own.
    - The vehicle has been exchanged by hand, in another run while the dock is switched off. `launch_blockers` shows `DOCK_BLOCKER_FLAGS_VEHICLE_NOT_HEARD`, and no launch starts until a controller assigns the bay to the new one. While the new one is armed, the cover does not close, even if the dock had switched off the one before it.
2. **Repeated command.** The acknowledgement of `DOCK_ACTIONS_PREPARE_LAUNCH` is dropped and the controller sends it again. The dock accepts it, and the cover moves once. When a refusal is dropped, the repeat gets the same reasons.
3. **Dock faults.** The cover is blocked halfway, and the pad is obstructed. The action ends early, the faults appear in `DOCK_STATUS`, and an event gives the reason. New actions are refused with the matching reasons. In one run, the fault ends the ready state while a launch command is on its way, and nothing moves for 5 s. When the conditions end, the faults clear, the bay reports `DOCK_STATE_IDLE`, and nothing moves until the next action.
    - Smoke in the bay ends the charging, and its event has the level Critical. A fire or intrusion flag stays set, also after a restart, until a person resets it at the site.
    - A fault that stops only launches, for example lost external power, shows as `DOCK_BLOCKER_FLAGS_FAULT` in `launch_blockers` alone. A launch in preparation is given up, and a vehicle that is out comes back in. A fault that stops neither shows in `faults` alone.
4. **Emergency stop.** `MAV_CMD_DOCK_STOP` is sent for one bay while its cover moves, before the running action has been acknowledged. The cover and the charging stop, and every action on that bay is refused. At a dock with two bays, the other one still carries out its actions. The release moves nothing, and does not reset a stop pressed at the site. A stop sent right after the release stops the cover, also when one of these messages is lost.
    - The dock restarts while it is stopped, out of service or under local control. It is still so, and an open cover stays open.
    - The stop at the site is pressed after the aircraft has armed. The automatic controller commands no takeoff, and disarms it. It never sends a release.
5. **Weather limits.** The wind rises above `DOCK_INFO.max_launch_wind_speed`, and later above `DOCK_INFO.max_open_wind_speed`. First, `DOCK_BLOCKER_FLAGS_WIND` appears in `launch_blockers` alone. The dock refuses to prepare a launch and still prepares a recovery. Then the flag is in both fields, and the dock refuses both. Each clears with no command once the wind has stayed within its limit for the configured time.
    - A bay that is ready for launch when the first flag appears secures the vehicle and returns to idle.
    - Rain and cold outside the limits for a launch stop a launch, and a vehicle that is out comes in.
    - At a bay that is ready for recovery when the second flag appears, a vehicle that is close comes in. For a vehicle that is far, the bay closes after its configured time, and the vehicle lands at its alternate.
6. **Recovery without a link.** While the aircraft is out, the link to the site drops for the controller and the operator. No controller has assigned the aircraft a bay. The dock has asked it for its messages before the link dropped. The aircraft returns under its lost-link action, asks the dock it left to prepare for recovery, and lands. The dock secures it on its own.
7. **Recovery at another dock without a link.** An aircraft is launched from dock A, and its controller assigns it a bay of dock B (`DOCK_ACTIONS_ASSIGN`). It loses all links, returns to dock B, which readies the bay at its request, and lands there. Once it is secured, its controller ends the assignment at dock A, which then reports no vehicle.
    - Dock B is mobile and moves while the aircraft has no link to a controller. The aircraft follows it and lands there. When the dock reports a position outside the geofence, the aircraft goes to its alternate.
8. **Dock not ready on return.** The dock cannot open, its `vehicle_state` is present or unknown, or the last `DOCK_STATUS` is older than 3 s or dated in the future. The aircraft lands at its alternate. In a second run, the bay stops being ready during the descent, and the aircraft climbs away. In a third, the local link drops during the descent. The bay stays open, and the aircraft lands.
    - The dock goes out of service while the aircraft is on its way back. The aircraft goes to its alternate at once, without holding. For an obstruction on the pad it holds, and it lands when the pad is clear in time.
    - The aircraft has no check, its bay has a cover, and its alternate is farther away than its dock. It returns to the alternate.
9. **Silent vehicle.** A vehicle lands with a critical battery, disarms and falls silent. The dock secures it. In a second run, a vehicle with a good battery loses its link after landing. The dock moves nothing until it hears the vehicle again. In a third, the vehicle is still armed on the pad. `DOCK_ACTIONS_SECURE` is refused with `DOCK_BLOCKER_FLAGS_VEHICLE_ARMED`, and nothing moves.
10. **Charging and arming.** The vehicle is charging when a launch is prepared. Charging stops before arming, and the battery never reports charging while armed. In a second run, another ground station arms the vehicle while it charges. The charging stops at once, and `DOCK_ACTIONS_START_CHARGING` is refused.
11. **Dock return to idle.** After `DOCK_ACTIONS_RETURN_TO_IDLE`, the bay reports `DOCK_STATE_IDLE` with the cover `CLOSING` until it is closed. A `DOCK_ACTIONS_PREPARE_RECOVERY` sent meanwhile reopens it. While the bay secures a vehicle after `DOCK_ACTIONS_SECURE`, both are refused as busy.
12. **Broadcast and unsigned messages.** A dock command sent to system or component 0 changes nothing. Nor does an unsigned one on a signed link. An unsigned `DOCK_STATUS` that shows the bay ready does not let an aircraft land. An unsigned `HEARTBEAT` of a disarmed vehicle does not let the dock move. A recorded signed command is refused, also right after a restart of the dock.
13. **Unused parameters.** A `DOCK_ACTIONS_OPEN_COVER` with a value in a parameter that it does not use is denied, and nothing moves. A `MAV_CMD_DOCK_STOP` with such a value stops the dock, and so does one with every parameter 0. A release for a bay that the dock does not have releases nothing.
14. **Two controllers.** One controller has a bay ready for launch. The other sends `DOCK_ACTIONS_VEHICLE_POWER_OFF`, which is refused as busy, and then `DOCK_ACTIONS_RETURN_TO_IDLE`, which the dock carries out. The first sees the bay leave the ready state and does not launch. In a second run, its launch command is already on the way. Nothing moves, and the bay reports itself ready again.
15. **Unknown values.** A receiver shows a dock with an unknown fault bit as faulted, and one with an unknown launch blocker as blocked. A dock denies an action that it does not know.
16. **Late joiner.** A new ground station requests `DOCK_INFO` and receives the next `DOCK_STATUS` of every bay. It then knows the dock's state, its faults, its limits and every reason against a launch or a recovery, without waiting for changes.
17. **Limited link.** A receiver lowers the status rates with `MAV_CMD_SET_MESSAGE_INTERVAL`. Every change still arrives. In a second run, on a link without `HEARTBEAT`, one change is lost. The next repetition brings it, and the dock does not count its controller as lost.
18. **A vehicle that does not fly.** A ground vehicle drives into its bay. The dock reports it present, secures it and starts to charge it, with the same states as for an aircraft. When it leaves, it stops in the doorway. `DOCK_ACTIONS_RETURN_TO_IDLE` does not close the door on it, and the dock refuses to prepare for another vehicle (`DOCK_BLOCKER_FLAGS_VEHICLE_PRESENT`).
    - A task manager on the vehicle is the dock's only controller. The dock accepts its request to prepare the launch.
    - The vehicle stays armed after it has stopped in the bay. Its controller disarms it before the dock secures it.
19. **Every reason before the refusal.** The condition behind each blocker that the dock uses is created while the bay is idle. The next `DOCK_STATUS` shows the flag, and the action is refused with the same flag. A recovery that only waits for its turn is accepted in spite of the flag (6.3, 6.4). Two conditions at once show two flags. When they end, the field is 0 and the action is accepted.
    - A vehicle does not start. After its configured time, the bay returns to idle, and `launch_blockers` shows `DOCK_BLOCKER_FLAGS_VEHICLE_NOT_HEARD` until the dock hears the vehicle.
    - The charge falls below `DOCK_INFO.min_launch_battery` while the bay prepares the launch. The launch goes on.
20. **Automatic launch.** The bay is ready for launch, and one condition of section 4 fails. The status is old or names another vehicle, a blocker shows, no recent reading has come, or a reading is above a limit left to the operator. The automatic controller does not arm the vehicle. When the condition fails after it has armed, it does not command the takeoff, and disarms. It checks again before it repeats a command. A ground station warns its operator, names the blocker and shows the reading next to its limit.
    - While the bay is stopped or under local control, the ground station offers no launch.
21. **Local control and out of service.** Somebody at the site takes local control while the bay is ready for launch. The bay reports `DOCK_STATE_IDLE` with `DOCK_BLOCKER_FLAGS_LOCAL_CONTROL` in both fields, nothing moves, and no automatic controller launches. In a second run, an aircraft is on its way down. It climbs away and goes to its alternate.
    - The dock is out of service. It refuses `DOCK_ACTIONS_CLOSE_COVER`, and still charges its vehicle.
    - The site gives the dock back with an empty bay open. The bay closes after its configured time.
    - The site gives the dock back with a vehicle in the open bay. A controller assigns the bay to a wrong ID that the dock does not hear. After its configured time, the bay starts to secure the vehicle and waits, and nothing moves. The controller can still assign 0 and then the right ID (5), and the bay closes once it hears that vehicle report itself disarmed.

Docks that take turns (6) also pass these:

22. **Taking turns without a controller.** The links of the controller and the operators are cut while three aircraft from docks side by side are out. All three return under their lost-link actions at different altitudes.
    - The aircraft that reports a critical battery lands first, with `DOCK_APPROACH_FLAGS_RECOVERY_URGENT` set on its bay. Once it has disarmed, its bay releases the turn. The other two land in order of `recovery_margin`. A fourth aircraft, farther away, does not compete before its bay's preparation is due.
    - A launch has armed on one pad. A neighbor's urgent aircraft holds at its own point until the takeoff has left the approach area.
    - Two docks without covers take the free turn in the same second, and in another run a ready bay yields just before its aircraft arrives. With 20 % of the messages lost, two aircraft are never in the approach areas at the same time. No bay is ready within 8 s of taking the turn.
    - An aircraft that enters the approach area and then stops reporting releases the turn after the configured times. The urgent aircraft holding nearby then lands.
    - An urgent aircraft cannot land in its ready bay. After the no-landing timeout, a neighbor's aircraft lands before that bay has the turn again.
    - Two aircraft have equal margins. One bay becomes ready within the times of section 6, and the other waits. In another run, both aircraft miss their first landing. Both still land.
    - A launch yields to a neighbor's recovery. An aircraft that arms while its bay still holds the turn commits the launch, and the neighbor becomes ready only when the launch has left the approach area. In one run, the launch command arrives in the second in which the bay yields. The bay keeps the turn, and the neighbor waits.
    - The cover of a bay jams after its launch, and the bay reports `DOCK_STATE_FAULT`. It releases the turn once its aircraft has left the approach area, and the neighbor can launch.
    - An aircraft loses its link in the second in which its bay yields. In another run, a dock restarts while its aircraft is armed on the pad. The neighbor becomes ready only after the configured waits.
23. **Docks with two controllers.** Two docks side by side have one automatic controller each, and one ground station can operate both. More than 16 components send signed messages on their link.
    - While one dock's bay holds the turn for a recovery, the other dock shows `DOCK_BLOCKER_FLAGS_TURN` and refuses to prepare a launch. The aircraft lands first, and the same action is accepted after that.
    - A dock that does not hear the other for 3 s sends the nearby dock not heard event, and shows `DOCK_BLOCKER_FLAGS_NEARBY_NOT_HEARD` in both blocker fields. A bay that is ready for recovery leaves the ready state, and its aircraft holds. A bay that is ready for launch goes back to `DOCK_STATE_PREPARING_LAUNCH`. It is ready again once it hears the other and has taken the turn again.
    - If the silence outlasts the bay's configured times, the bay secures the aircraft and returns to idle.
    - When only one dock does not hear the other, the aircraft of the other one still lands.
    - In a run with one automatic controller for both docks, one dock loses it while its aircraft comes back. The aircraft lands when its bay has the turn.
    - A person at the site removes the silent dock from the sequencing, and launches resume. The silent dock is included again as soon as it is heard.

</details>

# Alternatives

## A dock interface inside each application

Each use of docked vehicles could define its own dock messages, for example in a public-safety profile. But docks on a police station and at a solar farm open, charge and close in the same way. MAVLink services are named for what they do (camera, gimbal, winch).

## The dock as a vehicle with modes

A dock could be a vehicle type with modes (opening, charging, ready). Modes are mutually exclusive, while a dock's cover, vehicle, charging and faults are independent. A dock with several bays would need a mode per bay.

## A new MAV_TYPE for docks

A `MAV_TYPE_DOCK` would be clearer by name. `MAV_TYPE_CHARGING_STATION` (31) has a matching meaning and is unused, so this proposal extends its description.

## Names that say aircraft

Most docks hold aircraft, and the definitions could say so (`aircraft_state`, `aircraft_system_id`). ArduPilot's rovers and boats already dock ([Dock mode](https://ardupilot.org/rover/docs/dock-mode.html)), and a name cannot change once it is in common.xml. "Vehicle" is MAVLink's own word and leaves none out.

## Events in place of status flags

A dock could report its blockers only as events, as PX4 reports its arming checks ([events interface](https://mavlink.io/en/services/events.html)). An event can carry translated text, and a new cause needs no change to a message. A proposal for flags of pre-arm checks was closed in November 2026 because [events handle that case](https://github.com/mavlink/mavlink/issues/1305#issuecomment-7147837765). A dock is a different case:

- **Who reads it.** An aircraft that is about to land has no event metadata. QGroundControl reads events only from an autopilot, and ArduPilot does not send any yet.
- **Who has just connected.** `DOCK_STATUS` shows everything within a second. A report made of events is sent on a change or on request, and is complete only when all its events have arrived.
- **How long the list is.** A dock has some twenty reasons and two decisions. The arming report covers tens of components in tens of modes, and it starts with bitmasks too.

Either form is useful only when every refusal names its cause, which an arming report does not always do ([QGroundControl#15352](https://github.com/mavlink/qgroundcontrol/issues/15352)). Section 2 therefore ties each refusal to a flag, and events add detail (9).

## One list of reasons for launches and recoveries

One field could hold the reasons against both, but its wind flag could stand for only one of the two limits (8.1). At the limit for a launch, the dock would turn away a vehicle that is out and has to land somewhere. At the limit to open, the flag would be clear in weather in which the vehicle must stay in.

## Weather in the dock status, in place of a message

The blockers do not say how close the weather is to a limit, or that it gets worse while a vehicle is out. Weather fields in `DOCK_STATUS` would, but a message of its own keeps the status small, stays optional, and serves stations without a dock. `WIND_COV` is the aircraft's own estimate in flight, without precipitation, visibility or cloud base.

## Component metadata instead of an information message

`DOCK_INFO` could be a component metadata file (JSON over MAVLink FTP). What a controller checks before it uses a dock must be readable without FTP and JSON parsing, also over limited links, as with `CAMERA_INFORMATION`. Vendors can still publish component metadata for detail.

## Canceling with COMMAND_CANCEL

A dock action could be a long-running command that `COMMAND_CANCEL` ends early. The [command protocol](https://mavlink.io/en/services/command.html) lets only one instance of such a command run at a time, so two bays could not work at once. PX4, ArduPilot, QGroundControl, Mission Planner and MAVSDK do not implement `COMMAND_CANCEL` today. `DOCK_ACTIONS_RETURN_TO_IDLE` also works after a lost acknowledgement.

## Reserved ranges or a custom value

Each enum could have one value that means custom, with a separate field for the custom code, as `HEARTBEAT` pairs `base_mode` with `custom_mode`. That adds a field to every message, and a receiver that does not know the code still cannot tell what is safe. Reserved ranges need no extra field (13.2).

# Unresolved Questions

- [ ] **Further implementers.** Who will build the dock's side? Which flight stacks and ground stations will follow PX4 and QGroundControl (13.3)?
- [ ] **Promotion without a flight stack.** Can a dock and a ground station take the place of a flight stack for the definitions that the dock check does not use (13.3)?
- [ ] **Names.** `MAV_CMD_DO_DOCK` follows `MAV_CMD_DO_WINCH`, but it can be read as "go and dock", and ArduPilot's rover has a mode with that name. Is MAV_CMD_DOCK_ACTION better?
- [ ] **Reasons that are missing.** The flags of section 2 follow what dock makers document, for example in these [error codes](https://github.com/dji-sdk/Cloud-API-Doc/blob/master/docs/en/71.error-code.md). Which reasons are missing?
- [ ] **Launching over a blocker.** An operator can open a blocked bay (4), but no action releases a locked vehicle on its own. One maker's dock lets a person confirm a launch over a named check, such as rain, wind or battery ([paper](https://heishatech.com/wp-content/uploads/2026/11/Technical-Framework-for-Customized-UAV-docks-%E2%80%93-HEISHA-V2.pdf), 7.5.4). Should `MAV_CMD_DO_DOCK` carry the blockers that the operator accepts?
- [ ] **Limits from the vehicle.** PX4 has a wind limit of its own ([COM_WIND_MAX](https://github.com/PX4/PX4-Autopilot/blob/main/src/modules/commander/commander_params.yaml)), but a vehicle that is switched off in its dock cannot tell anybody. Should vehicles publish such limits?
- [ ] **Return to a dock as a standard mode.** In `MAV_STANDARD_MODE_SAFE_RECOVERY`, settings of the flight stack choose the destination and the kind of landing (5). Is that enough for a precision return to the aircraft's dock, or is a dock recovery mode needed?
- [ ] **Dock checks in flight stacks.** Should flight stacks check `DOCK_STATUS` before landing (5.1), without a companion computer? Should they also refuse to arm in a bay whose cover is closed?
- [ ] **A short fault.** Should a bay that a fault has left open close on its own once the fault ends, as after a restart (3)?
- [ ] **Multi-bay docks.** Is one system with bays right for every dock, or should large docks expose a component per bay? Does each bay need a position of its own?
- [ ] **Battery swapping and cargo.** Does an operation need the battery inventory of a swapping dock (slots, charge and health per slot), or the loading of cargo?
- [ ] **Docks for vehicles that do not fly.** Which fields would a dock for ground vehicles or boats miss, for example the water depth at a ramp?
- [ ] **Moving docks.** `TARGET_ABSOLUTE` is proposed for common.xml ([mavlink/mavlink#2722](https://github.com/mavlink/mavlink/pull/2722)), and PX4's estimator for landing targets takes it ([PX4-Autopilot#23726](https://github.com/PX4/PX4-Autopilot/pull/23726)). A dock can fill it without knowing the vehicle, unlike `LANDING_TARGET`. Should every dock publish it, and at which rate should one on a ship or a road vehicle?
- [ ] **A weather station on its own.** Which `MAV_TYPE` should a station without a dock have, and how does it report the height of its wind sensor?
- [ ] **System IDs wider than 8 bits.** ArduPilot ([ArduPilot#33734](https://github.com/ArduPilot/ardupilot/pull/33734)), PX4 ([PX4-Autopilot#29366](https://github.com/PX4/PX4-Autopilot/pull/29366)) and QGroundControl ([QGroundControl#15181](https://github.com/mavlink/qgroundcontrol/pull/15181)) have merged support for 32-bit system IDs. Should the `vehicle_system_id` fields and param 3 of `MAV_CMD_DO_DOCK` be 32-bit from the start, unlike every system ID in common.xml today?
- [ ] **Signing keys.** PX4, ArduPilot and [MAVSDK](https://github.com/mavlink/MAVSDK/blob/main/cpp/src/mavsdk/core/mavlink_signing.hpp) use one key for all links. Is that enough for a dock that serves two operators, or should a component hold one key for each link?

# References

The links in the text lead to its sources. These are the main documents:

- [RFC 0001: RFC format](https://github.com/mavlink/rfcs/blob/master/text/0001-rfc-format.md) and [RFC 0014: Events interface](https://github.com/mavlink/rfcs/blob/master/text/0014-events_interface.md).
- [MAVLink message definitions](https://github.com/mavlink/mavlink/tree/master/message_definitions/v1.0), at bff594d (2026-12-18), and the [microservices](https://mavlink.io/en/services/) of the developer guide.
- Skydio, Dock for X10 [operator manual](https://support.skydio.com/hc/article_attachments/53404046050203), July 2026.
- DJI Cloud API: [Dock 2 properties](https://github.com/dji-sdk/Cloud-API-Doc/blob/master/docs/en/60.api-reference/20.dock-to-cloud/00.mqtt/20.dock/10.dock2/00.properties.md) (rainfall as a level) and [error codes](https://github.com/dji-sdk/Cloud-API-Doc/blob/master/docs/en/71.error-code.md).
- HEISHA, [technical framework for docks](https://heishatech.com/wp-content/uploads/2026/11/Technical-Framework-for-Customized-UAV-docks-%E2%80%93-HEISHA-V2.pdf), November 2026.
- US [Federal Meteorological Handbook No. 1](https://www.icams-portal.gov/resources/ofcm/fmh/FMH1/fmh1_2019.pdf), 2019, and [ASOS User's Guide](https://www.weather.gov/media/asos/aum-toc.pdf), March 1998.
- WMO-No. 8, preliminary 2018 edition: volume I, [chapter 5](https://old.wmo.int/extranet/pages/prog/www/IMOP/publications/CIMO-Guide/Prelim_2018_ed/8_I_5_en_MR_tc.pdf) (wind) and [chapter 14](https://old.wmo.int/extranet/pages/prog/www/IMOP/publications/CIMO-Guide/Prelim_2018_ed/8_I_14_en_MR_clean.pdf) (rain); volume III, [chapter 4](https://old.wmo.int/extranet/pages/prog/www/IMOP/publications/CIMO-Guide/Prelim_2018_ed/8_II_4_en_MR_tc.pdf) (wind on a moving ship).
- Other docking interfaces: [ArduPilot Rover Dock mode](https://ardupilot.org/rover/docs/dock-mode.html), [Nav2 docking](https://github.com/ros-navigation/navigation2/tree/main/nav2_docking) for ROS 2, and the charger states of [Open-RMF](https://github.com/open-rmf/rmf_internal_msgs/tree/main/rmf_charger_msgs/msg).
