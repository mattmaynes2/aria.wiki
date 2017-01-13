## What We Accomplished This Week

#### Documentation

- Finished scenarios
- Added report summary and conclusion per section
- Significant report editing
- Component diagrams of system
- Entity relationship diagrams
- Deployment diagrams of system
- Communication protocol definition with sequence diagrams

#### Development

- Created a central exchange message server for all communication
- Added HTTP gateway to server a remote client
- Added remote web client that can query hub status
- Built adapter for custom devices
- Started creating adapter for WeMo devices

## Who Accomplished What

#### Cameron

- Sequence diagrams for messages
- Research report editing
- Application of non-functional requirements to research
- Developed REST protocol
- Development of HTTP gateway
- HTTP gateway test suite

#### Jeremy

- Component diagrams of system
- Deployment diagram of system
- Entity relationship diagrams
- Development of central message exchange server
- WeMo device discovery

#### Matt

- Component diagrams of system
- Deployment diagram of system
- Discovery sequence diagram
- Report editing
- Development of central message exchange server
- Server test suite
- Development of remote client interface 

#### Peter

- Report review and updating research
- Review of specification document
- Descriptions of request sequences and web client use cases
- Application of non-functional requirements to research
- Developed REST protocol
- Development of HTTP gateway


## Development Decisions

#### Implement WeMo Protocol

- Pre-built means no time spent on construction
- WeMo uses UPnP, which is more important to an end user than custom device
- WeMo has device information already, so we can verify adding a device to our system from a third party developer

## Are There Any Obstacles Currently

#### WeMo Device Communications

- Threads will not shutdown gracefully
- Currently prints out handled exception messages