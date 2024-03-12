### **As of HOPLITE-1 3/12/24:**
TODO: add req_past_100, req_hour_interval to radio. Add radio outgoing, scheduler incoming/outgoing, Astraeus handler incoming/outgoing. Lastly update packet structure to accomodate for all commands.

The CommandHandler serves as the hub for the core hoplite system. All interprocess communication links through it. It is responsible for receiving and parsing commands, and routing necessary information to and from different processes. 

All communication is done through named pipes, and we pass around JSON structures. Below is the current packet structure that the command handler can parse:

```
{
    process: "RADIO" || "SCHEDULER" || "ASTRAEUS",
    dir: "INCOMING" || "OUTGOING",
    function: "REQ_TEL" || ...,
    arguments: [ argument for function ],
}
```

Current communication lines managed are:
* Radio
    * Receive: Commands sent from GC.
        * `REQ_TEL(int selection_flags)`
            * `int selection_flags`: A binary value that determines which values are sent. Below is the current set of data in the format: 
            * ```
                   Name                 | unit  | type  | responsible sensor
                ------------------------------------------------------------
                0. Epoch                | ms    | int   | Headboard
                1. Temperature          | C°    | float | Astraeus
                2. Accelerometer X/Y/Z  | m/s   | float | Astraeus
                3. Gyrometer X/Y/Z      | °/s   | float | Astraeus
                4. GPS lat/long         | dd    | float | Astraeus
                5. Pressure             | hPa   | int   | Astraeus
                6. Battery Voltage      | kv    | float | Powerboard
                7. Checksum             | -     | int   | Headboard
            * eg: REQ_TEL(11011101) would send epoch, accel, NO gyrometer, gps, pressure, NO batt voltage, checksum
  