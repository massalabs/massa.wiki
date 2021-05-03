# Proposal: use an account number-based ledger

## Addresses

Instead of `Address(Hash(PublicKey))`, use `AccountId(thread: u8, index: u64)`
where `thread` is the thread number to which the account belongs,
and `index` is the account index within that thread.

Consequences:

* address length reduced from 32 bytes to 9 bytes for account Ids (or less when using VarInt compression)

## Ledger

The ledger of thread `tau` called `L_tau` will essentially be a `BTreeMap<index; u64, AccountData>`
that associates account data to each account index.

```rust
struct AccountData {
    public_key: PublicKey,
    balance: u64,
    smart_contract_data: SmartContractData,
}
```

The ledger of each thread will also maintain a single integer `next_account_index: u64` containing the next account index.
Account indices are sequentially attributed. When an account is deleted, its index is not reused.

Consequences:

* the size of each ledger entry (without smart contract data, no compression) goes from 32 + 8 = 40 bytes to 8 + 33 + 8 = 49 bytes

* indices are shorter (therefore faster) and more compressible access keys than hashes.
The Sled documentation states: `If keys are the same length and sequential then the system can avoid storing 99%+ of the key data in most cases, essentially acting like a learned index`

* sequential account indices allow for streaming bootstrap:
we know that new accounts will never appear before the last one that we sent.
This allows resuming ledger transmission after the reference block changed,
simply by sending the changes this block induced to the already-sent accounts

* multiple accounts can be held by the same private/public key pair, even in multiple threads


## Roll registry

The roll registry will associate each roll with an optional AccountId to which it belongs.

Consequences:

* the roll registry size will drop from 1M * 33 = 33MB to 1M * 10 = 10MB

## Operations

All operations published by a sender account will end up in blocks belonging to the sender account thread.

### CreateAccount

A Massa holder with an existing Source account can create and credit a new Target account using the `CreateAccount`operation.

Structure:

```rust
struct CreateAccount {
    source_account_id: AccountId,
    fee: u64,
    target_public_key: PublicKey,
    credit_amount: u64,
    source_signature: Signature,
    target_signature: Signature
}
```
Size = 9 + 8 + 33 + 8 + 64 + 64 = 186 bytes (less if multisig is used to fuse the 2 signatures)

The source signature is verified by finding its public key in the ledger.

When this operation gets included in a block B of thread `tau = source_account_id.thread`:

* the amount `fee + credit_amount + storage_deposit` is removed from the source account.
`storage_deposit` is proportional to the total size of the target ledger entry,
and defined so that the whole massa initial supply is locked if 1TB of ledger space are occupied

* `fee` is credited to the block producer

* a `target_thread` is chosen as the thread with minimal `(next_account_index, thread_number)` from the point of view of the block before executing the operation.
This allows auto-balancing account creation between threads. Note that we could also let the operation decide the target thread explicitly instead.

* the following happens when executing the operation in B if `target_thread == tau`, or in a block Bt of thread `target_thread` that references B as a parent:

  * a new account is added to the ledger `L_target` of the target thread with:
  
    * `index = L_target.next_account_index`
    
    * `public_key = CreateAccount.target_public_key`
    
    * `balance = CreateAccount.credit_amount`
  
  * the index counter in the target thread is incremented: `L_target.next_account_index += 1`

Consequences:

* there is an incentive to have only one account per person

* ledger space allocation is controlled


### DeleteAccount

Account holders can delete their accounts. If they were holding rolls, those rolls are freed.

Structure:

```rust
struct DeleteAccount {
    account_id: AccountId,
    fee: u64,
    target_account_id: Option<AccountId>,
    signature: Signature,
}
```
size = 9 + 8 + 10 + 64 = 91 bytes

`target_account_id` is the account to which the remaining balance + deposit will be sent on deleteion.

`signature` is signed by the holder of the account to be deleted.

If `fee > storage_deposit + (freed_rolls) + balance` the operation is invalid.
If `target_account_id̀` is set to a non-existing account ID from the point of view of the block before executing the operation, the operation is invalid.

When this operation is executed in a block of thread `tau = account_id.thread`:

* `fee` is credited to the block producer

* Rolls held by the account are freed

* `storage_deposit + (freed_rolls) + balance - fee` is credited to `target_account_id` if defined. If not defined, this amount is burned.

* the account is removed from the ledger of its thread. Its index will never be reused.



### Transfer

An account A can send massas to an account B.

Structure:

```rust
struct Transfer {
    source_account_id: AccountId,
    fee: u64,
    destination_account_id: AccountId,
    amount: u64,
    source_signature: Signature,
}
```

The operation is invalid if any of the accounts do not exist from the point of view of the block before executing the operation.


Consequences:

* the size of a transaction drops from 33 + 8 + 32 + 8 + 64 = 145 bytes to 9 + 8 + 9 + 8 + 64 = 98 bytes or less if varints are used