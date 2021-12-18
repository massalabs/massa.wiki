# Rationale

This page describes how blocks and bytecode in the block graph are brought to the smart contract VM for execution.

## Summary

The general idea is that the Smart Contract Engine (SCE) takes an initial SCE ledger loaded from file and iteratively updates it by executing all Slots in order from (0,0) up to the current latest slot.
At each one of those slots, there might be a block (either final or in the active Blockclique) containing a certain number of ExecuteSC operations, or a miss (lack of block in the slot). ExecuteSC operations within a block are tentatively executed in the order they appear in the block.

Each one of those ExecuteSC operations has already spent `max_gas * gas_price + coins` from the CSS ledger so that the block creator is certain to get the gas fees (they cannot be spent in-between).
When an ExecuteSC operation is executed on the SCE side, it immediately credits the block producer with `max_gas * gas_price` in the SCE ledger, then it credits the target address with `coins` in the SCE ledger, then it executes the bytecode inside the ExecuteSC operation.
If bytecode execution fails (invalid bytecode or execution error), everything is reverted except the `max_gas * gas_price` credit to the block producer and `coins` are sent back to the sender on the SCE side.

This scheme works in theory but requires heavy optimizations in practice because not everything can be recomputed from genesis at every slot or Blockclique change, especially since old blocks are forgotten.

# Block sequencing

## CSS: notifying SCE about Blockclique changes

The Blockclique can change whenever a new block is added to the graph:
* another maximal clique can become the new Blockclique if its fitness becomes higher than the current Blockclique's
* an new active non-final block can be added to the Blockclique
* blocks are removed from the Blockclique when they become final

Everytime the Blockclique changes, Consensus calls `ExecutionCommandSender::blockclique_changed(..)` with the list of blocks that became final, and the list of blocks that belong to the updated Blockclique.

## SCE: processing Blockclique change notifications

