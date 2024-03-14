### **As of HOPLITE-1 3/12/24:**
TODO: add Astraeus handler incoming/outgoing. Detail each variable in the packet structure. Lastly update packet structure to accomodate for all commands.

The CommandHandler serves as the hub for the core hoplite system. All interprocess communication links through it. It is responsible for receiving and parsing commands, and routing necessary information to and from different processes. 

All communication is done through named pipes, and we pass around JSON structures. 
### Packet Structure:
Below is the current packet structure that the command handler can parse:
```
{
    process: "RADIO" || "SCHEDULER" || "ASTRAEUS",
    dir: "INCOMING" || "OUTGOING",
    function: "REQ_TEL" || ...,
    arguments: [ argument for function ],
}
```
* `process`: Denotes the relevant processes.
* `dir`: Denotes the relationship with respect to the CMD handler. (eg: a command sent to the astraeus handler is outgoing from the CMD handler. The data returned from that request is incoming.) This determines if the command will be forwarded to the `process`, or handled here.
* `function`: Name of the relevant function. Listed in section below.
* `arguments` List of arugmnets if needed.
### Summary of current inter-process communication:
Below is a table displaying the different types of commmunication going on, with respect the the command handler.
| Process name | CMD Handler Receives | CMD Handler Sends|
|--------------|----------|----------|
|Radio | Uplinked commands from ground control. | Data for radio to downlink to ground control. |
|Scheduler | Commands sent at exact time they were scheduled. | Requests to set new scheduled jobs.
|Astraeus Handler | Telemetry data upon request. | Requests for telemetry data.
### Current list of commands handled by the CMD handler:
* Radio
    * `REQ_TEL(int selection_flags)`: Requests certain current telemetry readings based on `selection_flags`.
        * `int selection_flags`: A binary value that determines which values are sent. Below is the current set of data in the format: 
        * 
            | index |Name                 | unit  | type  | responsible sensor|
            | ----- | ------------------- | ----- | ----- | ----------------- |
            | 0     | Epoch                | ms    | int   | Headboard|
            | 1     | Temperature          | C°    | float | Astraeus|
            | 2     | Accelerometer X/Y/Z  | m/s   | float | Astraeus|
            | 3     | Gyrometer X/Y/Z      | °/s   | float | Astraeus|
            | 4     | GPS lat/long         | dd    | float | Astraeus|
            | 5     | Pressure             | hPa   | int   | Astraeus|
            | 6     | Battery Voltage      | kv    | float | Powerboard|
            | 7     | Checksum             | -     | int   | Headboard|
        * eg: `REQ_TEL(11011101)` would send epoch, accel, NO gyrometer, gps, pressure, NO batt voltage, checksum
    * `REQ_PAST_HUNDRED()`: Requests the past 100 readings.
    * `REQ_PAST_HOUR()`: Requests 100 readings spread out from the past hour.
* Scheduler 
    * `SCHED_ONCE(std::chrono::time_point time, String command)`: Schedules `command` to be forwarded to the CMD handler at the provided `time`.
        * `std::chrono::time_point time` a scheduled time according to the Pi's local clock for the command to run at.
        * `String command` a serialized JSON command for the CMD handler to execute at the specified time.
        * eg:`SCHED_ONCE(time, "{process:"SCHEDULER",dir:"OUTGOING",function:"REQ_TEL",arguments:[11010111]}")`
    * `SCHED_INTVL(std::chrono::time_point inital_time, std::chrono::milliseconds repeat_time, String command, int repeat_count)`: Schedules for `command` to be executed at `initial_time`, and again at every `repeat_time` milliseconds, repeating `repeat_count` times.
    * `SCHED_LIST()`: Lists all currently scheduled jobs.
    * `SCHED_CANCEL(int task_id)`: Cancel a scheduled job based on it's `task_id`.
* Astraeus Handler:
    * `RET_TEL(String returned_data)` Returns data requested by `REQ_TEL`
    * `RET_PAST_HUNDRED()` Returns data requested by `REQ_PAST_HUNDRED()`
    * `RET_PAST_HOUR()` Returns data requested by `REQ_PAST_HOUR()`