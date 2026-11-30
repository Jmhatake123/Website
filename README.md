# Smart Irrigation — web dashboard

**Live dashboard:** https://citu-smart-irrigation.web.app · **Get the app:** https://citu-smart-irrigation.web.app/app

Remote monitoring and control for a real hydroponic fertigation rig — built for CIT-U EE Smart
Irrigation / Pinamungahan Automated Farm. Static site (`index.html`, `script.js`, `style.css`) on
Firebase Hosting, backed by Firebase Realtime Database and Authentication. ESP1, the rig's master
controller, is the only writer of live telemetry; this page reads it and queues commands that the
firmware validates before acting on — the dashboard has no authority of its own over the hardware.

## About the system

Three controllers, split by role rather than duplicated logic:

- **Arduino Nano** — sensor hub only. Reads soil, NPK, and environment sensors, frames packets,
  sends them on. No decisions, no actuators.
- **ESP32 #1 (master)** — the single source of authority. Scheduling, fault classification, GSM
  alerts, logging, the on-device LCD UI, and everything this dashboard talks to.
- **ESP32 #2 (actuator executor)** — drives the pumps and valves, meters the water and the doses, and
  enforces its own local safety stops (dead-man release, overcurrent, mixing-tank hold) even if ESP1 goes
  silent.

Firmware source: https://github.com/JKyle-N/Smart-Irrigation

**Firmware generation: web v.4 "pure ultrasonic" (2026-11-17).** The reservoir → mix and mix → column
flow meters are gone: the water moved by the transfer and booster pumps is measured by the two tank
ultrasonics (each with its own litres calibration), and, once measured on the LCD (Calibration → Rate
…), by each pump's constant rate × its run time. The nutrient and pH pumps keep their flow meters. What
the page shows differently:

- The reservoir and mixing tank show litres beside the % (`sensors.reservoirLiters` /
  `sensors.mixingLiters`, absent from older firmware), and may read over 100 %.
- No run starts below **18 %** in the reservoir (was 15 %).
- **Reservoir refill** is the Nano's reservoir inflow meter.
- The flow meter check lists six meters (nutrients A–D, pH up and down).
- A timed test of Transfer or a column push answers with the mixing-tank level change (`LEVEL OK +x L` /
  `NO LEVEL CHANGE`).
- Fault explanations for the v.4 texts: `FLOW_FAIL <stage>|NO_LEVEL_CHANGE|STALL|CAP|moved=…`,
  `LEVEL_BLIND`, `SERVO_FAIL`, `ESP2_DEGRADED PUMP_WEAK` and `LEVEL_DISAGREE`. `LEVEL_BLIND` and
  `SERVO_FAIL` are named in the held-fault banner. The pre-v.4 `FLOW_FAIL …|pulses=` text is still
  explained.
- Hardening from the web v.3 log of 17 Nov 2026 (a delivery reported done within a second, nothing reached
  the column): `FLOW_FAIL MAIN|STALL|left=…` (a delivery that stopped with most of its water still in the
  tank is held, not finished), `ESP2_DEGRADED LEVEL_JUMP` (a level "done" faster than the pump can move
  water is ignored) and `ESP2_DEGRADED FLOW_NOISE` (a nutrient meter's noise burst is left out of the dose)
  are explained in words.
- From 17 Nov 2026 (later the same day) a fill is timed by the transfer pump's run time from the inverter switch-on,
  then checked on the mixing tank after about a minute of settling and topped up when more than 3 L short; a delivery
  runs until the mixing tank is under 5 % and 10 s more. `ESP2_DEGRADED FILL_SHORT`, `FILL_NOT_STEADY` and
  `FILL_SETTLE_BLIND` are explained in words, and `PUMP_WEAK` now compares with the run time.

From 18 Nov 2026 each column has an **Operation**: **Automatic** (waters on its watering times, as before) or
**Manual** (readings only: ESP1 starts no scheduled run, and the operator waters or fertigates it with a forced run).
Edit settings has the default plus a **day plan** calendar: click a day to make that date Manual, Automatic, or back
to the default, up to about two months ahead. ESP1 keeps the plan (`run_plan.h`) and follows it by its own clock,
publishing `sensors.zones.<id>.operation`, `operationToday`, `plan` (one character a day: `-` default, `M`, `A`)
and `planFrom` (its date); `SET_COLUMN` takes `{operation, plan, planFrom}`. The plan shows under the column's
readings, and Up next says when a column is Manual. Firmware without it doesn't publish those fields, and the page
then leaves the feature out. The same day, the Manual/Test tab's SD card log panel was merged into Diagnostics → SD
card logs (today's state, idle-only requests, a stalled upload now says it stopped).

Firmware parity (18 Nov 2026, later): Manual/Test can test **Nutrient D** (the owner opened it on 16 Nov; it is still
never dosed by a run). Every one of ESP1's 52 alert codes now shows in plain words (its own SMS headline and advice) in
Recent events, the fault banner and Diagnostics. A column switched off on ESP1 can be switched on from the forced-run
form. With ESP1's firmware of 18 Nov 2026 the page also shows: a **tank check** banner (scheduled runs wait until
someone confirms the mixing tank, with an "I've checked the tank" button → `TANK_CHECK_OK`); ESP1's last start reason
and starts today (`system.bootReason`, `bootsToday`, `uptimeS`); the watering thresholds as ESP1 has them
(`system.soilStartPct`, `fertGap`); the LCD's calibration values, read-only (`diagnostics.calibration`); and why a due
column is passed over (`zones.<id>.restMin`, `skippedToday`). Older firmware just shows "not reported".

The page works with web v.3 firmware too (no litres shown).

## What the dashboard does

- **Simple and Complete modes** (18 Nov 2026) — a switch at the top changes how much the site shows; it
  changes nothing on the rig. Both share one farm-green design. **Simple** (the default) shows the farm at a
  glance in big, plain words: whether it is running, how much water is left, how wet each zone's soil is,
  a drawn picture of the system, what it is doing now, when it waters next, and the watering plan. Its tabs
  are Dashboard, Zone profiles, Controls and Help (plus User Management for operators), with the technical
  parts folded away. **Complete** is the same cards with every reading and control in them, and every tab.
  Both use the same live report and the same safety checks; when ESP1's report is old, both say the state is
  unknown rather than guess (the pump lamps say UNKNOWN, never OFF). The choice, the theme (light by default)
  and whether the plan is shown are kept in this browser only.
- **The owner's second round** (18 Nov 2026):
  - *The picture*: blue water in both tanks whose surface is a small wave simulation (springs between points
    across the surface), stirred by what ESP1 reports (water pouring in or drawn off, the mixer, nutrient
    drops, a level change); still when the report is old, the page is hidden or reduced motion is asked for.
    Over the mixing tank: calcium nitrate (A), ammonium phosphate (B), potassium nitrate (C), pH Up and pH Down.
  - *Times* on the 12-hour clock everywhere (6:00 AM – 8:00 AM); *who is signed in* in the top bar (the name on
    the account's record).
  - *Watering plan* on the dashboard (a month, each column Automatic or Manual each day), hidden or shown with
    the Plan button in Next watering.
  - *Zone cards*: the zone's own name on top, the column under it; the moisture over a bar marking Soil start
    and Too wet; the readings shown unless hidden; this week (Sun–Sat, A or M, today ringed) with today's
    times, progress, feeding and targets; Operation as one word, its meaning in the (i). Edit settings has
    Operation as two buttons and **Soil moisture lines**: the column's own Soil start and Too wet, by slider or
    box, or the System tab's defaults.
  - *System, Watering thresholds*: Too wet % (default 90, a warning only) and the **reservoir pause** % (18 to
    50; never under 18, where the reservoir's sensor stops seeing water).
  - Needs ESP1's firmware of 18 Nov 2026 (b) (`system.firmware` "web v.4 (2026-11-18b)") for the own lines,
    Too wet and the pause; on older firmware those parts say so and stay off.
- **Link lite, no realtime** (18 Nov 2026 g, the owner: "make the website communication back to before, no longer
  high realtime update ... but still it automatically refreshes to request data from the system, and a refresh
  button. To lessen the load of ESP1"). ESP1 (web v.4 of 18 Nov g) reports **once a minute** by itself, as before
  17 Nov; it is *busy* during a run, its warm-up, a pump exercise, an armed forced run, a dosed tank waiting, or a
  watering window that is open and not yet served or opens within 10 minutes, and then answers a refresh at most every
  30 s (10 s otherwise) and holds any SD log upload. Commands and every stop are still read every 3 s. The page asks
  ESP1 for one report (`irrigation/viewer/refreshAt`) when it opens or comes back to the front, and when **Refresh** is
  pressed (until 19 Nov also by itself when the regular report was overdue: a link ping now, see below). It no longer touches
  `viewer/at` (the 17 Nov – 18 Nov f "watched" pace), ESP1 no longer uploads old SD logs by itself (only a day asked
  for with "Upload from the rig"), and ESP1's two polls from 17 Nov are slower (refresh every 6 s, log requests every
  30 s). Why: the SD card shows ESP1's reports failing 1–8 % a day from 10 to 17 Nov at −84 to −89 dBm, and 97 % on
  18 Nov with the extra traffic. ESP1 publishes its pace and mode as `meta.refreshMs` / `meta.linkMode` ("idle" /
  "busy"); the page takes every threshold from them (`linkPaceText()`, `deviceDelayMs()`, `deviceIsFresh()`),
  so a pace change in the firmware needs no website change. After failed reports ESP1 opens a fresh connection
  (every 3 failures) and rejoins Wi-Fi (after 10); Diagnostics shows both counts, and how many reports needed their
  text cleaned (noise bytes swapped for "?", which Firebase would otherwise refuse with HTTP 400).
- **Connected = online, Refresh with an answer** (19 Nov 2026, the owner: "decide ESP's offline if it wasn't connected
  ... if it's connected and has its old snapshot consider it as online", and "make the refresh button request to the
  rig more like manual/test way, but don't show on LCD ... less heavy work load to ESP1"). ESP1's ~5 KB report is the
  request most likely to fail (weak Wi-Fi; and memory: a new TLS session needs two ~16.7 KB buffers), while it still
  reads the command queue every 3 s and answers each row with a ~100-byte status.
  - **Link ping**: `RECOVER {action:"ping"}` in `irrigation/commands`. Every ESP1 build so far marks it `received` on the
    3 s poll and then refuses it (`no held fault to recover from` / `action must be ...`): no LCD, no SD row, no event, no
    extra report. ESP1 Plan B (`..\ESP1_PlanB`, not flashed) answers `completed` with `pong|state|manual|block|uptime`,
    which the page uses for the Manual/Test hold (`newerPong()`).
  - **Online** (`esp1Online()`): the report is current **or** ESP1 answered any command row within the same window
    (2 report intervals + 15 s, at least 90 s). Every gate uses it: the controls, the stops, Manual/Test, the tank check,
    the SD log request, Save to rig. The numbers keep their age (`deviceIsFresh()`); the top bar says "ESP1 connected ·
    its full report is late" (amber), and "ESP1 isn't connected" only when nothing answers.
  - **Refresh** asks for a report (`viewer/refreshAt`, as before) **and** sends a ping; it says "ESP1 answered in x s:
    it's connected", then "Fresh report in y s", or that the report didn't get through, or that nothing answered.
  - **Automatically** the page no longer asks for extra reports when one is overdue; it sends a ping at most once a
    minute for all open pages together (one pending at a time), and only while the report is overdue. ESP1's own
    minute report is the automatic refresh.
  - **Housekeeping** (`syncLinkPings()`): an unanswered ping is withdrawn after 20 s; finished or withdrawn pings are
    deleted after 2 minutes by any page; pings never appear in Command status (`commandData` excludes them).
  - **Rules**: any approved account may create a queued ping, withdraw it, and delete it once ESP1 has finished with
    it (and delete a type-less row, which is only ever ESP1's late answer to a deleted row). A stop is accepted when
    ESP1's report is under 3 minutes old **or** `payload.proof` names a row ESP1 answered under 3 minutes ago (only the
    device account writes those statuses). Tests: `npm run test:rules-emu` (53), `npm run test:link` (12).
- **19 Nov 2026, second round** (the owner's list):
  - **Auto stage** (Complete mode, each column card under Compared with): **Start auto stage (Day 1)** makes today day 1
    of the stage picked; the stage then moves on by itself by each stage's **Days** in the crop profile (0 skips a stage)
    and stays on the last one until **End** or another crop; **Pause** / **Resume** stop and carry on the count. Locked
    until every stage of that crop has its Days. Website only: `irrigation/config/zones/{id}/autoStage = {crop, from,
    start, pausedOn, pausedDays, by, at}`; `autoStageState()` works the stage out by the rig's date, `zoneCrop()` returns
    it, and a page with zone editing writes it to the column's `stage` when it moves on (`syncAutoStages()`).
  - **Website title** (System tab, **the operator and the backup operator only**): the name and the line under it at
    the top left, for everyone (`irrigation/config/site = {name, sub, updatedAt, updatedBy}`; the rules refuse anyone
    else). **Back to the original** removes it.
  - **Download today's log** (Diagnostics, SD card logs): what the website already holds for the rig's today, never a
    request to the rig. ESP1 Plan B (`..\ESP1_PlanB`, not flashed) keeps it there by itself, only the new lines, every hour
    and after a run or a fault (index `sync: "auto"`).
  - **Pumps and valves:** *"The schedule, forced runs and tests can run."* In Simple mode an animated picture
    (`#sActCard`: pump, valve, sprinkler, plant; on / off / sending / unknown) and a bigger switch.
  - Soil moisture lines: the tick is **Default** (was "Same as the System tab"). Complete mode no longer shows "Saved on
    ESP1 (its reply: …)" under a column card; Simple mode says "Saved on the rig.".
  - Rules: `config/site` and `config/zones/$zone/autoStage` (shape only). Tests: `npm run test:features` (18),
    `npm run test:rules-emu` (56). The full reference: `..\Website_Reference_FINAL.md`.
- **20 Nov 2026, the link fix** (why ESP1 reported every 30 min to hours, not every minute; the firmware side is in
  `..\ESP1_PlanB\PLAN_B_README.md`, *web v.4 (2026-11-20 Plan B + link fix)*, not flashed when written):
  - Rules: `irrigation/commands` gains `".indexOn": ["status"]`, so ESP1 can ask "does anything wait?" (2 bytes) instead
    of downloading the newest 10 rows every 3 s. Harmless for 18h; the new firmware falls back without it.
  - Opening the page, or coming back to it, asks ESP1 for a report only when the one on screen is 20 s old or more
    (`REPORT_FRESH_ENOUGH_MS`): every tab switch on every open page used to ask for one more ~6 KB report.
  - Diagnostics (link health) also shows *Reports that waited*, *Connection memory* (ESP1's TLS buffer pool, reserved at
    start) and *Network task stack*, when the firmware publishes them. Test: `npm run test:linkfix` (8).
- **23 Nov 2026, live while watched** (the owner: "must be realtime but possible that ESP1 can handle"; the firmware side
  is in `..\ESP1_PlanB\PLAN_B_README.md`, *web v.4 (2026-11-23 Plan B + link fix + live)*, not flashed when written):
  - While the page is open **and on screen** it writes `irrigation/viewer/at` (Firebase's time) every 30 s
    (`beatViewer()`, `VIEWER_BEAT_MS`), at once when it comes back into view. ESP1 then reports every 10 s (15 s while
    busy) and soon after a pump or its state changes; with nobody watching, once a minute as before. Older ESP1 builds
    ignore it. No rules change: `viewer/at` was already allowed (Firebase's time of the last minute, approved accounts).
  - The age line says "every 10 s, live while the website is open" when the report has `meta.watched`; "late" now
    needs one interval plus at least **30 s** (it was 5 s), so one report lost on weak Wi-Fi doesn't flash amber at the
    10 s pace. Test: `npm run test:livewatch` (13).
- **23 Nov 2026, bug fix: rows ESP1 never finished.** A command row ESP1 picked up ("received") but never answered,
  because it restarted in between (the live database had two, since September and 17 Nov), kept "I checked the tank"
  switched off until 25 newer commands pushed it out of view, and left the pumps-and-valves and column switches on
  "Sending…" until a reload. `commandStillPending()`: "queued" still counts (ESP1 runs it whenever it next reads the
  queue), "received" only for 3 minutes (`RECEIVED_ANSWER_MAX_MS`). Command status says **"no final answer"** for such a
  row, and for one "accepted" (a run or test started) over an hour ago, instead of "pending" for good.
  Test: `npm run test:stuckrow` (6; 5 fail against the website of before).
- **23 Nov 2026 (evening), bug hunt 2** (the firmware side, *web v.4 (2026-11-23 Plan B + link fix + live, fixes 2)*, is
  in `..\ESP1_PlanB\PLAN_B_README.md`, not flashed when written):
  - **Rules: an account's own record must name its own sign-in email** (`users/$uid/email`, compared without letter
    case). User Management shows that email, and approving or deleting an account goes by it, but a new account could
    write any address into its record. Operators' changes to a record are not affected. Sign-up now stores the sign-in's
    own email (`credential.user.email`). Test: `npm run test:rules-emu` (57).
  - Signing out, or losing approval, also drops `commandRows` (the rows `esp1Online()` reads, pings included): the next
    account to sign in on that browser could otherwise see "ESP1 connected" from the last account's rows for a moment.
  - SD card logs: ESP1 reads "Upload from the rig" every **30 s** (since 18 Nov 2026 g), not every 10 s as the page said;
    the day now shows "asked" for 45 s (`LOG_ASK_PICKUP_MS`), so the button doesn't come back on just before ESP1 starts.
- **25 Nov 2026, the owner's list** (backup of this folder before it: `..\..\Website_Backup_before_owner_list_2026-11-25`):
  - **"System", not "rig"**, in every word a person reads (texts, (i) icons, Help, messages; code names and comments keep
    `rig`). "Rig default" is just "Default".
  - **No solar or battery readings** (the sensors may not be installed): the Solar and Battery chips, the More information
    tiles, Complete mode's Main battery and Solar and second battery panels, their Diagnostics groups and warnings. The
    System tab keeps the **battery switch fault**, because a latched one blocks the AC pumps.
  - **AC pump reminder**: the transfer and booster pumps share the inverter, and the servo moves the pump selector before
    it comes on, so a motor starts seconds after its step or test. Wherever the page starts one (Water a column now, the
    timed test, hold-to-run, the pump exercise) and on the dashboard during any watering, a reminder says "Starting the
    ... pump…" (`renderAcWaits()`), and with ESP1 Plan B of 25 Nov 2026 ("AC on", `actuators.acPump`: the pump ESP2
    really powered) it turns into **"The motor is now running."**; the pump lamps say STARTING, then ON, and the picture's
    water only moves once the motor runs. Older firmware: the reminder only, for 45 s.
  - **Zone profiles**: the readings' notes say **Target** (was "Crop profile"), the crop picker **Crops** (was "Compared
    with"), Today's **Not watered yet** / **Watered** is a pill (amber / green), no "Check for a leak or a stuck valve".
    Edit settings: **"Default: 6:00 AM – 8:00 AM (once a day)"**, **"Water + Nutrients"**, and an **Automatic settings**
    group (what it does, when it runs, the soil lines, the targets) that is hidden while the column is Manual, unless the
    day plan still has an Automatic day.
  - **ESP1 offline**: a column's switch and Save to system no longer wait for ESP1. The change waits in the queue (ESP1
    runs queued rows whenever it reads the queue again); the card shows it as made, with "1 change is waiting: the system
    is offline" and **Cancel it** (`zoneSettings()` applies pending rows, `renderZonePending()`). Only this browser being
    offline still stops them.
  - **Crop profiles**: an (i) on every column of the stage tables and every box of the crop editor, saying what N, P, K,
    pH, EC, moisture, days and notes are for.
  - **Manual/Test**: the Flow meter check is gone (the water is measured by the tank ultrasonics and run times).
  - **Diagnostics**: operators, the backup operator, 1-hour access and Sub-operators only (Control no longer opens it);
    `DIAG_SWEEP` needs the same tier in the rules.
  - **User Management**: each account's actions in labelled groups (Decide, Access, Extra access, Account), every button
    with its (i), Restrict / Block / Delete included. **Operator role** panel: **add** another operator, **hand the role
    over**, or (26 Nov 2026) **Step down** with nobody new (a button, shown only while 2 or more operators are listed,
    so one always stays), each confirmed by a 6-digit code emailed to the operator who asks
    (`..\delete-user-api\api\operator-code.js`, email settings in Vercel: see its README). The backup operator is
    offered Add only and isn't counted. Operators now come from the database: the backup operator always, the original operator
    unless `operators/<uid>` is false, anyone `operators/<uid>` names true; the rules (`operators`, `operatorCodes`,
    `operatorLog`), the page (`isOperatorUid()`) and the API use the same rule. No data needs adding first.
  - **Simple mode, simpler**: plain hints; the watering plan, the zone readings and crop pickers ("Show readings") and
    This week folded away; the countdown box hidden (its value in words); Help shows the guides first, then **Show all
    topics**. **Simple's extras in Complete mode**: the pumps-and-valves picture, the "Add nutrients (optional)" fold, More
    information, the friendlier headings and the folds. **More animation**: cards rise in as a tab opens, buttons press in,
    pills and badges pop, the status icon breathes; all off for reduced motion and while the page is hidden.
  - Tests: `npm run test:ownerlist` (26), `npm run test:rules-emu` (60), `npm run test:simple` (49).
- **Connection line** (18 Nov 2026) — the connection line in the top bar
  (and the Controller chip in Simple mode) is green while ESP1's reports arrive on time, **amber "Delayed"**
  once a report is one interval plus at least 5 s late (30 s since 23 Nov) (`deviceDelayMs()`: over 60 s at the 30 s
  pace, over 120 s at the 60 s pace, over 40 s at the 10 s live pace), and red when this browser is offline or ESP1 has
  stopped reporting (`deviceIsFresh()`, as
  before). While on screen and offline for 20 s, the page restarts Firebase's reconnect attempt instead of waiting
  out the SDK's growing delay (up to 5 minutes), and again 2 s after the page comes back to the front.
  Diagnostics shows the Wi-Fi signal with what it means for the reports, and, with ESP1's firmware of
  18 Nov 2026 (c), the reports sent and failed, new connections and free memory since ESP1's last start.
- **Rig lock** — one switch, at the top of every tab and on System, that locks this website's controls
  and the buttons on the rig's LCD together. It is ESP1's own Lock Screen flag, so locking or unlocking at
  the rig does the same to the website. Automatic watering carries on; Emergency stop, switching pumps and
  valves off and cancelling a forced run still work. Operators and privileged accounts can lock and unlock.
- **Live Dashboard** — the picture of the system (the same in both modes since 18 Nov 2026) with its tanks, pumps and columns as ESP1 reports them,
  readings grouped by what they're about (water, air and light; the battery and solar readings left on 25 Nov 2026),
  the current run with its pumps, **Up next** beside it (each column's watering times today and
  tomorrow with dates, a forced run counting down, each pump's next exercise), and the recent commands with
  ESP1's replies, read straight from ESP1's telemetry snapshot.
- **Zone Profiles** — one card per column: its soil readings (compared with a crop profile you pick),
  what ESP1 does with it in plain words (what it does, when it runs, its nutrient targets), what it got
  today, an ON/OFF switch, a website-only name, and **Edit settings** (up to 4 watering times a day), which
  sends ESP1 only what you changed and shows the change first. Below them, **Crop profiles**: the built-in
  crops and your own, each with its growth stages.
- **Controls** — emergency stop, a Pumps and valves ON/OFF switch (ESP1's actuation lockout), a forced
  run ("Water a column now") with its countdown and Cancel, and restarting one of the three boards. The
  stops are only sent while ESP1 is reporting: a stop is never left waiting in the queue to fire later,
  so while ESP1 is silent the page says to use the physical cutoff, MODE + BACK on the unit, or SMS STOP,ALL.
- **Manual/Test** *(privileged accounts)* — direct hardware control: the pump selector switch (which pump
  the Nano's servo is on, with Transfer and Booster buttons that move it while the inverter stays off), a
  timed test, a hold-to-run test and the pump exercise (setting and run-now), all under ESP1/ESP2's own dead-man
  timers and safety limits (the flow meter check left on 25 Nov 2026).
- **Diagnostics** *(privileged accounts, since 25 Nov 2026)* — a summary, in words, of anything ESP1 reports as wrong;
  then ESP1's diagnostic values item by item, sensor readings before conversion, an on-demand ESP2 sensor sweep, and
  recent events.
- **System** *(privileged accounts)* — remote versions of the LCD's Settings menu: the rig lock, clock,
  watering thresholds, AC voltage limits and AC current limits,
  battery-switch fault, restore factory settings.
- **User Management** *(operators only)* — the operator role (add an operator, hand the role over, or step down, with a
  code emailed to the operator who asks; 25–26 Nov 2026), the requests waiting for an answer, then accounts grouped by
  status, waiting-for-approval first; approve, reject, restrict, or block them; give or take back control
  and zone editing; give 1-hour access or make a Sub-operator; see each account's online/offline state and
  recent activity in plain words.
- **Help** — how the rig decides when to water and add nutrients, step-by-step guides for each task,
  and a definition of every word the site uses, searchable. The small "i" icons across the site give
  the short version and link to the matching Help entry.

Access is tiered — pending / approved / restricted / rejected / blocked, plus the operator accounts, two
separate grants an approved account can ask for (control, and zone editing), and an optional temporary or
Sub-operator elevation on top of "approved" — and enforced server-side by `firebase-rules.json`, not just
by what the page shows or hides. Only approved accounts and operators can see readings: pending,
restricted, rejected and blocked accounts see only a page to ask for access, and an account restricted
while its page is open loses them immediately.

### The owner's list of 26 Nov 2026 (second round)

- **Zones by name on the dashboard**: the system picture, the soil card, Next watering, Up next, the status and
  activity cards and the watering plan say **Zone A/B/C**, or the name a zone was given on Zone profiles
  (`zoneShownName()`; a long name wraps to two lines under its bed and is whole in its tooltip). Zone profiles,
  Controls and Help still say "column" for the physical column.
- **Simple mode**: the **Watering plan** shows on the dashboard (Hide plan still hides it; the choice is kept as
  `localStorage.dashPlanHidden`, a new key so the old Simple-mode default doesn't keep it away), and each zone card shows
  **This week** again. **More information** is Simple-only: Complete mode has All readings.
- **Reservoir refill** is gone (the dashboard's All readings, and Diagnostics' raw tank card and calibration): the
  inlet flow meter was removed from the rig. The nutrient and pH dosing meters' calibration stays.
- **System lock and Emergency stop**: why either one is off is written under it and stays (`#lockBarNote`,
  `#estopBarNote`, and `#sysLockNote` on the System tab), above all "ESP1 isn't connected", instead of a tooltip. And the
  bar is pinned at the top of the page, above the header, instead of floating over the page while scrolling (the owner:
  "dont hover the system lock and emergency stop. They must be pin at top"; release 2026-11-26.7).
- **System**: a **clock face** with the system's own time, ticking between reports (`renderSysClockFace()`); the
  **watering thresholds** as cards whose meaning pops up when pointed at or tapped (`.th-card`, `.th-tip`); plainer words
  throughout; an icon on each card.
- **Manual/Test**: icons, plainer words, and the hold-to-run buttons in three groups (Water, Nutrients, pH).
- **Diagnostics**: an icon and a status dot on each card, values coloured by what they mean, icons in the summary.
- Test: `..\Website_Dev` `npm run test:ui26` (22 checks).

### 30 Nov 2026: every zone's default watering time 6:00 AM – 8:00 AM (release 2026-11-30.1)

The owner: "change the default time to 6:00 am - 8:00 am. Since i notice the zone B is different default time." Zone B's
default was 8:00 AM – 10:00 AM; A and C were already 6:00 AM – 8:00 AM. The default is built into ESP1, so the change is
in its firmware (`ESP1_PlanB`, *web v.4 (2026-11-30 Plan B …)*) and here:
- `DEFAULT_WINDOWS` is 6:00–8:00 AM for every zone, and **`defaultWindow(id)`** names the window a zone on its default
  *reports* (else the last one it reported so, else `DEFAULT_WINDOWS`). Until the new firmware is flashed the rig still
  waters Zone B at 8:00–10:00 AM, and the card and the editor's "Default: …" say so; once it is, 6:00–8:00 AM, without a
  reload (the zone cards are rebuilt when the reported defaults change).
- Help (Watering times, and the schedule notes) says 6:00 AM – 8:00 AM for every column.
- Test: `..\Website_Dev` `npm run test:defaultwin` (8 checks).

## Tech stack

Vanilla HTML/CSS/JS, no framework or build step · Firebase Realtime Database + Authentication ·
Firebase Hosting (site `citu-smart-irrigation` in the `smart-irrigation-web2` project) · a small Vercel
function (`delete-user-api`) for the operations Firebase Auth can't do client-side — permanently
deleting a user account, and the operator role's emailed codes.

**On every release, change the release in `index.html`** (`?v=` on `style.css`, `firebase-config.js` and `script.js`, e.g.
`?v=2026-11-26.5` → `?v=2026-11-27.1`; 26 Nov 2026). GitHub Pages let a browser keep those files for 10 minutes, and
a reload could pair the new page with the old script: the owner saw the new Step down choice still asking for an
account. A new `?v=` makes the browser fetch them with the page. (Firebase Hosting now tells browsers to check every file
on each load, `Cache-Control: no-cache` in `firebase.json`, but keep changing `?v=`.)

## Publishing (26 Nov 2026: Firebase Hosting, not GitHub Pages)

The owner: *"The website link was my personal account's github. Can you instead make this website link a professional
link"*. The site moved from `https://jmhatake123.github.io/Website/` to **https://citu-smart-irrigation.web.app** (also
answers at `citu-smart-irrigation.firebaseapp.com`).

1. Commit, then `git push` (GitHub keeps the source, nothing more).
2. **`firebase deploy --only hosting`** in this folder publishes the site. `firebase.json` says what goes out: this folder
   minus its `ignore` list (README, rules, `.github`, the forward page, `download/`...), with `/app` → `app.html`,
   `assetlinks.json` as JSON, and the APK link forwarded (below). Every deploy replaces the whole site, so deploy from a
   complete, up-to-date copy. Then check the live site, hard refresh.
3. Rules are still separate: `firebase deploy --only database` (see Security rules). A plain `firebase deploy` would do
   both.

**The APK isn't on Firebase**: the free (Spark) plan refuses executable files ("Executable files are forbidden on the
Spark billing plan"). The page's link, `/download/CIT-U-Smart-Irrigation.apk`, is a 302 in `firebase.json` to
https://citu-smart-irrigation.vercel.app/CIT-U-Smart-Irrigation.apk, a free Vercel project (team website-29bb) that holds
only the file: `../Android_App/download-site` (its README). If it can't be reached, `app.html` hides the button and sends
Android to Chrome's own install.

**The old address** forwards in two ways: `.github/workflows/static.yml` publishes only `github-pages-redirect/`, and, since
GitHub Pages is still set to *Deploy from a branch* (its own "pages build and deployment" also runs on every push and
publishes the whole repo; whichever finishes last wins), `index.html` and `app.html` forward themselves at once when
opened on any `*.github.io` address (`script.js` then starts neither Firebase nor the offline page:
`FORWARDING_TO_SITE`). To make GitHub serve only the forwarding page, set GitHub > Settings > Pages > Source to
**GitHub Actions**. To retire the old address, turn Pages off; the repository could then be made private without
affecting the site.

**The app** (`manifest.webmanifest`, `icons/`, `sw.js` + `offline.html`, `app.html`, `.well-known/assetlinks.json`): the
site installs as an app on any phone or computer, and the Android app (`../Android_App`, a Trusted Web Activity) opens
this same site full screen. `sw.js` only shows `offline.html` when a page can't load at all; it never answers from a cache
otherwise. Inside the app the page drops its "Get the app" links (`initGetApp()` in `script.js`).
Tests: `..\Website_Dev` `npm run test:app` (31 checks) and `npm run test:cors` (the Vercel API's allowed addresses).

**delete-user-api** answers only the addresses in its `ALLOWED_ORIGIN` setting (several, comma-separated, since 26 Nov
2026): `https://citu-smart-irrigation.web.app`, its `firebaseapp.com` twin, and the old GitHub address for open pages.

## Contributors

CIT-U EE Smart Irrigation / Pinamungahan Automated Farm

- Christian Jay A. Tibon
- Mark Bon Q. Compuesto
- Johnbert Kyle T. Nacor
- John Michael N. Sugian
- John Ray C. Lagamayo
- John Christopher S. Cabrillos

---

## Realtime Database layout

| Node | Written by | Purpose |
|---|---|---|
| `irrigation/live` | ESP1 only | Telemetry snapshot, faults, event log, `diagnostics.webManual` |
| `irrigation/commands/$id` | page (queued) → ESP1 (status) | One-shot commands; ESP1 validates every payload. The page may also change a row from `queued` to `withdrawn` (not `EMERGENCY_STOP`, `DISABLE_ACTUATIONS` or `CANCEL_FORCE`), because ESP1 runs a queued row however old it is. While `irrigation/live/diagnostics/system/lcdLocked` is true (the rig lock), a new row must be `EMERGENCY_STOP`, `DISABLE_ACTUATIONS`, `CANCEL_FORCE`, `ACK_FAULT` or `LCD_LOCK`. `LCD_LOCK` needs the privileged tier, and an optional `byName` must be the sender's own name (or `Operator` for an operator account). Since 2026-11-05 a new row needs `controlAccess` (every type but `SET_COLUMN`, the stops included) or `zoneEditAccess` (`SET_COLUMN`), or the privileged tier; withdrawing follows the same split. `SET_COLUMN` may carry `windows` (2026-11-05): every own watering time of the column as `[[start, end], ...]`, 1 to 4 pairs of minutes 0–1439 (the rule checks the shape and range; ESP1 checks the order). The page sends it only to firmware whose snapshot reports each zone's `runs`, and `winStart`/`winEnd` to older firmware. Since 2026-11-06 a new `EMERGENCY_STOP`, `DISABLE_ACTUATIONS` or `CANCEL_FORCE` row is refused when `irrigation/live/meta/updatedAt` is more than 3 minutes old (ESP1 isn't reporting), so a stop never waits in the queue to fire hours later. Since 2026-11-14 `SET_AC_VOLT` (`{ vMin, vMax }`, the AC voltage limits ESP2's PZEM check enforces) needs the privileged tier (operator, approved Sub-operator, or, since 2026-11-16, 1-hour access) and both values as numbers: `vMin` 80–255, `vMax` 85–260, `vMax` at least 5 above `vMin`. Since 2026-11-16 `SET_AC_AMP` (`{ aMin10, aMax10 }`, the AC no-current and overcurrent limits in tenths of an amp) needs the same accounts and both values as numbers: `aMin10` 1–98, `aMax10` 3–100, `aMax10` at least 2 above `aMin10` |
| `irrigation/viewer` | page (approved accounts) → ESP1 | `{at, refreshAt}`, server timestamps (2026-11-17). Until 18 Nov f an open, visible page touched `at` every 15 s; since 18 Nov g the page leaves `at` alone and ESP1 no longer reads it: it uploads `live` once a minute whoever watches, and reports the pace as `meta.refreshMs` / `meta.linkMode` (firmware of 17 Nov to 18 Nov d: every 1–4 s while watched and `meta.live`; 18 Nov e–f: 30 s while watched). The page touches only `refreshAt`: when it opens, when a report is overdue, and on Refresh; ESP1 polls it every 6 s and answers with an upload at once (at most every 10 s, 30 s while busy). The rule takes only those two fields, each within the last minute, and `refreshAt` at most every 2 s. ESP1's device account reads it |
| `irrigation/logRequest` | page (privileged tier) → ESP1 | `{day, at}` (2026-11-17): "Upload from the rig" for one day's SD CSV (`day` yyyymmdd, `at` a server timestamp at most every 5 s). ESP1 polls it every 10 s |
| `logs/index/$day`, `logs/files/$day/$n` | ESP1 only | The daily SD CSV logs (2026-11-17, replacing the expired Supabase upload): the file in ~12 KB text pieces, and `{state: uploading/done/missing/failed, size, chunks, partial, at}`. Read by operators and the privileged tier (the logs hold SMS texts and phone numbers); Diagnostics > SD card logs joins the pieces into a download. ESP1 keeps the last 14 days |
| `irrigation/config/zones` | page only | Each column's website name (`name`, 1 to 60 characters, checked by the rule; the page allows 40), the crop and stage it is growing, and its saved setups (`savedSettings`, whose `windows` hold every watering time as `{from, to}`). Written by accounts with zone editing (or Sub-operator, 1-hour access, operators) since 2026-11-05; every approved account reads it. Dashboard-side notes — the numeric targets reach the rig through `SET_COLUMN`, not from here, and ESP1 keeps its own column names (LCD, SMS) |
| `irrigation/config/crops/$crop` | page only, privileged tier | The crop library's changes (2026-11-05): `{name, variety?, notes?, stages: {$stage: {name, order, n, p, k, ph, ec, moisture, days?, notes?}}, updatedAt, updatedBy}` replaces the built-in crop of the same key or adds a new one; `{removed: true}` hides a built-in until it is restored (deleting the key restores it). Written by operators and the privileged tier (1-hour access, Sub-operator), read by every approved account. The rule checks every value (N/P/K 0–2000 ppm, pH 3–9, EC 0–20 mS/cm, moisture 0–100 %, days 0–365, `order` 0–19; the page keeps a crop to 10 stages) and refuses any other field. ESP1 never reads it |
| `irrigation/manual` | page only | `{seq, want}` — the Manual/Test mutual-exclusion hold. ESP1 reads it and answers in `live` under `diagnostics.webManual`. Acquiring (`want:true`) requires the privileged tier (operator/temp-access/sub-operator, see `users/$uid` below) and an unlocked rig; releasing (`want:false`) is open to anyone signed in |
| `irrigation/testHold` | page only | `{seq, bit, want}` — Manual/Test's press-and-hold buttons. ESP1's `firebasePollTestHold()` reads it and drives ESP2's existing `TEST,HOLD`/`TEST,RELEASE` dead-man; `bit` is restricted (by the rule) to the same 10-target whitelist as `TEST_PULSE`'s `target` field (transfer/colA/colB/colC/mixer/nutA/nutB/nutC/phUp/phDn). Starting a hold (`want:true`) needs the privileged tier on an account that is still approved, and an unlocked rig, the same as `irrigation/manual`; releasing is open to anyone signed in. The page registers an `onDisconnect` release while a button is held, because ESP1 acts on a leftover `want:true` when it boots. ESP1 never answers a hold it won't run, so the page switches off any hold button ESP1 would ignore and says why |
| `presence/$uid` | every signed-in session, its own | Since 2026-11-05 one entry per open page, `sessions/$id = {since, lastActive, visible}`, removed by the server (`onDisconnect`) when the page goes; `lastActive` moves only on real use (a tap, a key, scrolling) while the page is on screen, at most once a minute; `lastActive` and `lastSeen` at the top keep the latest for when no page is open. The old `{online, lastChanged}` is still accepted from a page that hasn't reloaded, and is cleared by the new one. Read-restricted to the operator accounts (plus self) — powers User Management's "Active now / Page open but idle / Offline, last active" |
| `activity/$uid` | every signed-in session, its own | `{what, at}` entries: since 2026-11-05 every change made on the website (sign-in and sign-out, rig commands, column and crop edits, requests, account decisions, Manual/Test), not only commands. Read-restricted to **only** the operator accounts, not even the account's own owner — powers User Management's recent actions |
| `users/$uid` | see `status`/`tempAccessUntil`/`subOperator`/`controlAccess`/`zoneEditAccess` | `tempAccessUntil` (ms timestamp) is a 1-hour, operator-granted Manual/Test+System elevation; `subOperator` (boolean) is the same elevation but persistent until an operator withholds it again. `controlAccess` and `zoneEditAccess` (2026-11-05, booleans): an approved account on its own only looks (Live dashboard, Zone profiles, Help); `controlAccess` opens Controls, Diagnostics, the Emergency stop and every rig command except a column's settings, `zoneEditAccess` opens the column cards and `SET_COLUMN`. All four settable only by the operator accounts, never at sign-up, and cleared by User Management the moment status leaves `'approved'`; the rules also ignore them on an account that isn't approved |
| `accessRequests/$uid/$kind` | the account, its own; operators | 2026-11-05. `{state: 'waiting' \| 'declined', at, decidedAt?}`. `$kind` is `approval` (pending or rejected accounts), `unrestrict` (restricted), `zones` or `control` (approved without that access, not Sub-operators); blocked accounts can't ask. An account can ask once at a time (again after a decline), with the server's time, and take a waiting request back; operators read all of them and answer (accept = the grant or status plus removing the request in one write; decline = `state: 'declined'`) |
| `operators/$uid` | the operator API only (Admin SDK) | 2026-11-25. `true` = an operator (added, or handed the role); `false` only for the original operator, after it handed the role over. Who is an operator everywhere in the rules: the backup operator always, the original one unless this says `false`, anyone this says `true`. Each account reads its own entry; operators read all. No page may write it |
| `operatorCodes/$uid` | the operator API only | 2026-11-25. The waiting confirmation code's hash (never the code), its action and target, expiry and tries. No page may read or write it |
| `operatorLog/$id` | the operator API only | 2026-11-25. `{at, by, byEmail, action: 'add' \| 'transfer', target, targetEmail}` for every operator change. Operators read it |

## Security rules

`firebase-rules.json` is the authoritative copy of the database rules. Rules are enforced
server-side, so keeping them in the repo costs nothing in security and makes changes reviewable.

**After editing it, publish it**: dry-run with `firebase deploy --only database --dry-run`, then run
`firebase deploy --only database`, or paste the whole file into Firebase Console → Realtime Database →
Rules. The deployed copy is the live source; this file is only version control, and the two drift apart
silently if you change one without the other.

`irrigation/manual` needs its rule present or the Manual/Test tab does not work at all — RTDB denies
by default where no rule matches, so without it both the page's write and ESP1's read are rejected
and the hold is never granted. Proceed itself (2026-09-10 revision) no longer waits for that grant —
it reveals the panel for any privileged-tier account regardless of ESP1's connection state, so the
individual test buttons (gated on a fresh snapshot) are what actually stays unusable, not the screen.

Credentials and the device UID live in `Firebase infos.txt` at the repo root, which is gitignored.
