# Hardware checklist - EH3D-NODE-BUNGARD-HMI

The screen has no API of its own: it reads the EH3D server (port 18200). The automatic part needs no screen and no server.

## Automatic part

```
python tools/selftest.py
python tools/selftest.py --cfg hmi.cfg --server SERVER:18200 --token TOKEN --machine ID
```

It checks every line of the settings file with the rules of the firmware, starts a toy server on this computer and checks that its answers are what the screen expects. With `--server` it asks a real server the same questions using GET only: nothing is started, paused or cancelled. The token can also come from `EH3D_TOKEN` and is never printed. The report `selftest_bungard-hmi_<time>.txt` lands in the current folder.

A value in `hmi.cfg` must stand alone on its line: a `#` comment after a value is read as part of the value and the line is rejected. Comments go on their own lines.

## By hand (with the screen and a server running)

| Step | What to do | What must happen | Result |
|---|---|---|---|
| 1 | Power the screen with `hmi.cfg` and `server_host` set | The home page shows the machine and its state within a few seconds | |
| 2 | Unplug the server | The screen says the link is lost and offers no movement; it recovers when the server returns | |
| 3 | Touch Start on a prepared job | A confirmation appears; nothing moves until you confirm | |
| 4 | Touch Pause, then Resume | The job pauses at a safe point and resumes from the same hole | |
| 5 | Touch Stop during a job | The machine stops at once, whatever the screen was showing | |
| 6 | Make the job reach a tool change | The notice sounds (if switched on) and the screen asks for the tool | |
| 7 | Cause a message (a refused move, a job error) | The message is shown in the language of `hmi.cfg` and can be dismissed | |
| 8 | Leave the screen idle | It stays at `brightness_percent`: dimming (`idle_dim_s`) is not done yet | |
| 9 | Turn the unit to portrait | The layout follows (with `orientation = auto`) | |
| 10 | Choose a drilling file with several tools and start the job | The machine page names the model, the tool at work with its holes done, the next tool, the tools finished and the time left; the numbers move with the job | |
| 11 | Start the confirmation of a job whose plan the server warned about | The confirmation shows the estimated time and each warning in the language of `hmi.cfg` | |
| 12 | With a changer (ATC) model, make the job reach a tool change | The page says the machine changes the tools by itself; if the server still asks for the tool it says the bar is not ready and names the tool to put in | |
| 13 | Choose another file on the card while a job runs | The file is refused and the job is still followed | |
| 14 | Start a job that drills and then routes (two files chosen on the card) | When the drilling ends the stage notice plays, not the sound of the end, and the window says the routing comes next; "Follow the routing" goes to the machine page and the routing waits for your start; the order to take the board out comes only after the routing | |
| 15 | While the card of the work is shown, let a job run | The four blocks move; what the server does not report is a dash; the hour of the end matches the clock of the room (set `clock_utc_offset_min`) | |
| 16 | With no job running, press an arrow of the panel that moves the machine by hand | A confirmation appears; once the link to the node exists the head moves by the step chosen, never past the table, and not across the board while Z is low | |
| 17 | With a job running (or the hardware stop pressed), press an arrow of the panel | The screen refuses and says why; nothing moves | |
| 18 | With an ATC model, give two tools the same place in "Positions in the bar", then touch Start | The start is refused and the screen names the tool and the shared place; with the places right the job starts | |
| 19 | With an ATC model, run a drilling and a routing job against a server that does not take the bar | The job is sent again without it and a red line says the tool changes were not chained; the tools are in the bar in the order of the job | |
| 20 | With the login of an administrator (`server_user`) open the settings page | The block "Server settings" says the values are read from the server and lists 184 settings in 18 groups with their values; reading the answer (some 250 KB) does not reset the screen or stall the touch | |
| 21 | Use the login of an operator (or only the `token`) and restart | The block shows the copy the screen carries, read only, without values, and says that the server gives its settings to an administrator only | |
| 22 | Set the language to Japanese, then to Chinese | The labels are drawn in that language without boxes | |
| 23 | Put a proxy page or another service on the address of the server | The block shows the copy, nothing is changed and no token goes to the other service | |
| 24 | Set `settings_write = on` and `settings_write_keys = keep_jobs, tasks_enabled`, with an administrator login (`server_user`) and `settings_write = on` in the `server.cfg` of the server; open the settings page | `keep_jobs` and `tasks_enabled` have a pencil; every other row (also one that `settings_write_keys` lists, such as a key of the security page) is read only and says why | |
| 25 | Touch `keep_jobs`, type 5 and then 50 on the numeric pad | 5 is drawn in red and the OK button does nothing; 50 turns OK on; OK closes the pad and asks `Change Finished jobs kept to 50?` with the seconds left; the audit of the server shows no write yet | |
| 26 | Touch the confirm button | The note says it was saved and that it takes effect when the server restarts; the page reads the contract again and the row says what is waiting; `server.cfg` has `keep_jobs = 50` | |
| 27 | Touch `tasks_enabled`, choose the value it already has, then the other one | OK stays off for the value in force and turns on for the other one | |
| 28 | Ask a change and let the question run out, then ask another and touch cancel, then ask another and touch the stop | Nothing is sent in any of the three, the question closes, and the stop still stops the job | |
| 29 | Log in as an operator, then (administrator again) set `settings_write = off` in the `server.cfg` of the server, then switch the server off before the confirm | No pencil for the operator; with the writing off the rows say so and a confirm that is answered with 403 says `Changing settings from a client is off on this server`; with the server off the note says that nothing was sent | |
| 30 | Start a job, then open the page | No row has a pencil while the job runs or waits (`settings_block_running`) | |
| 31 | With `machine_kind = laser` and the id of a laser of the server in `server_machine`, start a job on a laser (a real controller with `laser_grbl_jobs` and a link, or a simulated one) and touch the stop | The server audit shows `laser_emergency_stop`; the machine latches. With a real controller the answer says `controller.sent` true and no red line shows; with a simulated machine or a controller that cannot be reached it says false and the red line "STOP NOT DELIVERED" stays, large, until a stop gets there, and the screen tries the stop again (`stop_retries`) | |
