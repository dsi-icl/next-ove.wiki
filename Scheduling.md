There are three power modes:
1. Manual mode: Calls gracefulShutdown() to clear all jobs - no scheduling happens in manual mode.
2. Auto mode: 
- Calls gracefulShutdown() to clear existing jobs
- Schedules recurring jobs based on env.POWER.SCHEDULE (wake/sleep times for each day of week) => Fixed daily schedule (same time every day)  
3. Eco mode:
- Fetches calendar data from URL (ICS format)
- Calls gracefulShutdown() to clear existing jobs
- Groups events that are close together (based on GAP_THRESHOLD = the break gap between two events) to avoid frequent on/off cycles
- Schedules start/end jobs for each group (with a START_DELTA/END_DELTA = how long before/after the event should the DO be power on/off)
- Sets up a refresh interval to periodically update the schedule according the calendar

Notes:
- The auto scheduling bug was due to incorrect use of gracefulShutdown which is clearing all jobs and recreating the calendar but also doing something else causing a problem 
- Even on eco mode, can power on or off manually, then the machines will turn on again by schedule. 
- The modes only try to power on once before jobs as scheduled, ie if power off after the scheduled power on time, it won’t try to power on all time (ie not checking if the machines are on or off)
- On next-ove hardware manager, click the i button on left top to see the next scheduled power on and off time. Sun = power on, moon = power off.
- The scheduled time shown in i button is based on the scheduled jobs (from code) not from  actual calendar => need to check if the code has misscheduled some jobs (ie it did not schedule an event that is on calendar).
