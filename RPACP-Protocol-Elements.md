# RPACP Protocol Elements
The general RPCAP message format includes a Common Message Header followed by zero or more parameters as defined by the Message Type.

[[images/messages/RPCAP_Message.png]]

## Common Message Header
The protocol messages require a message header that contains the protocol version, the message type and payload length.
[[images/messages/RPCAP_Common_Header.png]]

### Message Types
Message Type: 8 bits (unsigned integer)

The following list contains the message types for the defined messages.