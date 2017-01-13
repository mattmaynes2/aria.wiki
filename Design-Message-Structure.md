Message Protocol
================

Messages have to be sent between all components in the smart home system. The
smart home system uses UDP to send messages. The following is a proposal for
an encoding structure for all messages sent in the system.


## General Message Header

```
    +------------+-------------------+----------------------------------+----------------------------------+
    |    type    |        size       |               sender             |             destination          |      
    +------------+-------------------+----------------------------------+----------------------------------+
    |   1 byte   |       4 bytes     |              16 bytes            |              16 bytes            |   
    +------------+-------------------+----------------------------------+----------------------------------+

```

## Message Types

| Name        | Type  | Value       |
| -----       | ----- | ----------- |
| Error       | ERR   | 0x01        |
| Request     | REQ   | 0x02        |
| Event       | EVT   | 0x03        |

## Message Payloads

All message payloads are JSON encoded
