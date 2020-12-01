We have two Block structs: 
- one in Message
- one in Consensus

The Message variant is the one that is transmitted around. At the end of the day, it will contain just necessary to the blockclique.

A Message::Block is transmitted to the Consensus module and it is transformed into a block that we will be able to use for max clique computing. For example, it may include block's known children.

In consensus we will be able to switch easily between those two variants.