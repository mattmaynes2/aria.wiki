## What We Accomplished This Week

This week we focused on developing the end-to-end functionality of the system. This included recording events in the database and retrieving them for usage from the user interface. The user interface included significant improvements with an added live-update event feed and device properties. The system now also has end-to-end push events for notify the web client of device updates. 

For documentation this week, we have added sections about the development of the system. This documentation includes complete specifications of the public APIs of the system as well as the database and log structures.


## Who Accomplished What

#### Cameron

- End-to-end Push Events
    - Gateway provides callback port for exchange data pushing
- Software Devices
    - Added configurable software timer
    - Added interface for adding custom devices
- Documentation of integration tests

#### Jeremy

- Exchange Database
    - Added push events to gateway
    - Stores discovered devices
- Documentation of hub design

#### Peter

- Exchange Database
    - Added event logging and retrieval
    - Stores discovered devices
- Documentation of database APIs
- Documentation of database tables


#### Matt

- Web Client
   - Dynamic event feed
   - Device information
   - Added device discovery
- End-to-end Push Events
    - Gateway can now communicate over websockets
    - Client can receive messages using a websocket
- Documentation of gateway and remote APIs
- Documentation of gateway and remote testing
