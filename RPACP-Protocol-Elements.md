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

Error Description: variable length.

Optional Error Description can be any information to assist in identification of the error.

## RPCAP_MSG_FINDALLIF_REQ
Client sends this request to server to get list of all available interfaces. There are no any parameters. Payload length should be 0.

## RPCAP_MSG_OPEN_REQ
[[images/messages/RPCAP_MSG_OPEN_REQ.png]]

## RPCAP_MSG_STARTCAP_REQ
[[images/messages/RPCAP_MSG_STARTCAP_REQ.png]]

## RPCAP_MSG_UPDATEFILTER_REQ
Set capture filter in BPF format

[[images/messages/RPCAP_MSG_UPDATEFILTER_REQ.png]]

### BPF Filter Item
Format of single BPF filter item. More description can be found [here](https://docs.kernel.org/networking/filter.html)

[[images/messages/BPF_Filter_Item.png]]

## RPCAP_MSG_CLOSE
Message inicates to close current connection

## RPCAP_MSG_PACKET
This PDU contains single captured packet

[[images/messages/RPCAP_MSG_PACKET.png]]

## RPCAP_MSG_AUTH_REQ
[[images/messages/RPCAP_MSG_AUTH_REQ.png]]

## RPCAP_MSG_STATS_REQ
[[images/messages/RPCAP_MSG_STATS_REQ.png]]

## RPACP_MSG_ENDCAP_REQ
[[images/messages/RPACP_MSG_ENDCAP_REQ.png]]

## RPCAP_MSG_SETSAMPLING_REQ
[[images/messages/RPCAP_MSG_SETSAMPLING_REQ.png]]

## RPCAP_MSG_FINDALLIF_REPLY
Server returns list of available interfaces. In case of error server replies RPCAP_MSG_ERROR

[[images/messages/RPCAP_MSG_FINDALLIF_REPLY.png]]

## RPCAP_MSG_OPEN_REPLY
[[images/messages/RPCAP_MSG_OPEN_REPLY.png]]

## RPCAP_MSG_STARTCAP_REPLY
[[images/messages/RPCAP_MSG_STARTCAP_REPLY.png]]

## RPCAP_MSG_UPDATEFILTER_REPLY
Indicate successfully set capture filter. In case of error server replies RPCAP_MSG_ERROR

## RPCAP_MSG_AUTH_REPLY
[[images/messages/RPCAP_MSG_AUTH_REPLY.png]]

## RPCAP_MSG_STATS_REPLY
[[images/messages/RPCAP_MSG_STATS_REPLY.png]]

## RPACP_MSG_ENDCAP_REPLY
Indicate successfully stoping capture. In case of error server replies RPCAP_MSG_ERROR

## RPCAP_MSG_SETSAMPLING_REPLY
Indicate successfully set sampling. In case of error server replies RPCAP_MSG_ERROR

