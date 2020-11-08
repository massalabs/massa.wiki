## Network contoller planned update

* Use one task to manage all network operation in a loop. On the network wire only one operation is processed at a time so using one async loop should be ok. It's the nodejs model. Avoid task , thread and other context switch. Can be more efficient than using a task for each operation. Avoid state synchronisation between task that can be very tricky. Error management can be complexe for example. 
 * Peer selection task: A async task that manage next peer to be connected between peer defined in config file  and those that are banned. Manage peer state change and db persistence too. Send next peer to the network loop via an async channel. The network loop test the channel and start the connection if a peer is available. ex API: async get_next_peer_to_connect() -> Option<PeerInfo>
 * handshake is done on not connected peer. A peer to exist must have passed the handshake. In this version it's done in the network loop for simplicity. Can be turn into async call using future. This point is still in WIP. 
 * Non existing peer is managed with PeerInfo struct that is persisted between restart.
 * When a peer is connected the PeerInfo is converted to a Peer.
 * When a peer is disconnected the Peer struct return a PeerInfo.
 * Send to message task: A message is send to all peers. It's not currently validated but I would like to use the same network loop to send the message to all connected peer. The idea is to use the same idea as the PeerInfo connection management. When a message is send, a list of peer to send is defined, the list is pop one by one using the loop: API get_next_message() -> Option<(PeerStream, Message)> .
 * Add gossip process to the send to message task. Filter peers to forward message
 * change NetworkController init with a PeerDatabaseController interface to allow PeerDatabase that isn't a file so allow to start several peers in one main process for test purpose.