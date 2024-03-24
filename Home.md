## Get list of interfaces


```mermaid
sequenceDiagram
    Client -->> rpcapd: Establish TCP connection
    
    rect rgb(191, 223, 255)
    note right of Client: Client should sends auth request during 90sec
    Client ->> rpcapd: RPCAP_MSG_AUTH_REQ (username/password)
    rpcapd ->> Client: RPCAP_MSG_AUTH_REPLY
    note left of rpcapd: If failed server returns RPCAP_MSG_ERROR with error PCAP_ERR_AUTH
    end 
    
    
    rect rgb(200, 150, 255)
    note over Client, rpcapd: Client requests list of available interfaces
        Client ->> rpcapd: RPCAP_MSG_FINDALLIF_REQ
        rpcapd ->> Client: RPCAP_MSG_FINDALLIF_REPLY

        note left of rpcapd: If failed server returns RPCAP_MSG_ERROR with error PCAP_ERR_NOREMOTEIF
        
    end

    rect rgb(191, 223, 255)
    note over Client, rpcapd: Client informs server to close RPCAP connection
        Client ->> rpcapd: RPCAP_MSG_CLOSE
    end

    Client -->> rpcapd: Close TCP connection
```
