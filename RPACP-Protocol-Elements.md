# RPACP Protocol Elements
The general RPCAP message format includes a Common Message Header followed by zero or more parameters as defined by the Message Type.

[[images/messages/RPCAP_Message.png]]

## Common Message Header
The protocol messages require a message header that contains the protocol version, the message type and payload length.
[[images/messages/RPCAP_Common_Header.png]]

### Message Types
Message Type: 8 bits (unsigned integer)

The following list contains the message types for the defined messages.

| MessageType | Name | Description | 
| --- | --- | --- |
| 1 | RPCAP_MSG_ERROR | Message that keeps an error notification |
| 2  | RPCAP_MSG_FINDALLIF_REQ | Request to list all the remote interfaces |
| 3  | RPCAP_MSG_OPEN_REQ | Request to open a remote device |
| 4  | RPCAP_MSG_STARTCAP_REQ | Request to start a capture on a remote device |
| 5  | RPCAP_MSG_UPDATEFILTER_REQ | Send a compiled filter into the remote device |
| 6  | RPCAP_MSG_CLOSE | Close the connection with the remote peer |
| 7  | RPCAP_MSG_PACKET | This is a 'data' message, which carries a network packet |
| 8  | RPCAP_MSG_AUTH_REQ | Message that keeps the authentication parameters |
| 9  | RPCAP_MSG_STATS_REQ | It requires to have network statistics |
| 10 | RPACP_MSG_ENDCAP_REQ | Stops the current capture, keeping the device open |
| 11 | RPCAP_MSG_SETSAMPLING_REQ | Set sampling parameters |
| 130| RPCAP_MSG_FINDALLIF_REPLY | Keeps the list of all the remote interfaces |
| 131| RPCAP_MSG_OPEN_REPLY | The remote device has been opened correctly |
| 132| RPCAP_MSG_STARTCAP_REPLY | The capture is starting correctly |
| 133| RPCAP_MSG_UPDATEFILTER_REPLY | The filter has been applied correctly on the remote device |
| 136| RPCAP_MSG_AUTH_REPLY | Sends a message that says 'ok, authorization successful' |
| 137| RPCAP_MSG_STATS_REPLY | Message that keeps the network statistics |
| 138| RPACP_MSG_ENDCAP_REPLY | Confirms that the capture stopped succesfully |
| 139| RPCAP_MSG_SETSAMPLING_REPLY | Confirms that the set sampling succesfully |

### Payload length
The Payload Length defines the length of the payload in octets, not including the Common Header.

## RPCAP_MSG_ERROR
[[images/messages/RPCAP_MSG_ERROR.png]]

## RPCAP_MSG_FINDALLIF_REQ

## RPCAP_MSG_OPEN_REQ

## RPCAP_MSG_STARTCAP_REQ

## RPCAP_MSG_UPDATEFILTER_REQ

## RPCAP_MSG_CLOSE

## RPCAP_MSG_PACKET

## RPCAP_MSG_AUTH_REQ

## RPCAP_MSG_STATS_REQ

## RPACP_MSG_ENDCAP_REQ
## RPCAP_MSG_SETSAMPLING_REQ
## RPCAP_MSG_FINDALLIF_REPLY
## RPCAP_MSG_OPEN_REPLY
## RPCAP_MSG_STARTCAP_REPLY
## RPCAP_MSG_UPDATEFILTER_REPLY
## RPCAP_MSG_AUTH_REPLY
## RPCAP_MSG_STATS_REPLY
## RPACP_MSG_ENDCAP_REPLY
## RPCAP_MSG_SETSAMPLING_REPLY

