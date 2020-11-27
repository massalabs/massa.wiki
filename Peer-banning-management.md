# Peer banning management

## Report

When the protocol controler detect that a peer has a strange behaviour, it can report it to the network controler using:
```
connection_controller
            .connection_closed(con_id, ConnectionClosureReason::Banned)
            .await;
```

## Manage

### Report
When a peer is reported Banned, the network controler:
 * mark it as banned in the peers database,
 * stop all connection attempt to this peer,
 * drop all incomming connection from this ip,
 * send a ConnectionBanned for all alive connections with the same ip address.

The receiver of the event must close the stream and call:

`connection_closed(con_id, ConnectionClosureReason::Normal)`

### Remove banned
Banned peers stay banned until their number exceed the configuration property:max_banned_peers.
In this case banned peers with older activity are removed to keep all banned peers under this number.