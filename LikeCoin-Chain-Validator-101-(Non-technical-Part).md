# LikeCoin Chain Validator 101 (Non-technical Part)

This document explains some non-technical concepts which are related to LikeCoin Chain validators.

# One Pager

 - Validators run the node software and process transactions to earn coin rewards.
 - Users (including validaotrs themselves) can delegate coins to validators. This increases validators' voting power, in exchange of sharing part of their rewards.
 - Validators should:
   - keep their keys secure;
   - not have malicious behaviors (i.e. signing conflicting blocks);
   - do their best to keep their node online.
 - Validators (and the delegators delegated to these validaotrs) failing the above points will have penalty on delegated coins (slashing).
 - Validators should also participate in governance of the chain, which is in the form of submitting proposal and voting.

# Proof of Stake

## Validator

Validators runs LikeCoin Chain software, connect to each other, accept transactions and produce blocks.

Validators have different voting power. The voting power is the weighting as a validator, which affect the reward ratio, and how frequently a validator can propose new block.

Validators have responsibility to keep the chain safe and secure:

 - keep the chain available
 - never sign conflicting blocks
   - implicitly include keeping the key secure

Validators who failed any of these 2 poitns will be punished.

## Delegation

Delegators (could be validator themselves) stake their coin to validators to increase validators' voting power.

As return, delegatos can share block rewards and transaction fee collected by validators they have delegated.

Delegators trust the validators they staked, certify them with their coins, therefore shares responsibility of the validators and are punished when validators did something wrong.

## Inflation and Block Reward

The chain will mint coins according to the inflation rate, which is set as chain parameter.

For example, if the total supply is 1,000,000,000 LikeCoin, the inflation rate is 4% and the block time is set to 6,311,520 blocks per year (i.e. 5 seconds per block), then each block will mint `1,000,000,000 * 4% / 6,311,520 = 6.3376 LikeCoin`.

These 6.3376 LikeCoins will be distributed to validators and delegators according to the commission rates of validators and delegation amounts.

## Transaction Fee

Transactions in the chain will cost transaction fee. These transaction fee are also distributed to validators and delegators.

The distribution is basically the same as block rewards, except that the block proposer (and its delegators) will get bonus in distribution.

### Gas Price

Each transaction will set a transaction fee, and also the maximum gas consumption.

The gas price is calculated as the transaction fee divided by the maximum gas consumption.

When executing the transaction, nodes will calculate the transaction's gas consumption according to the operations needed for executing the transaction. If the gas consumption is higher than the amount claimed by the transaction, the execution will fail.

Each node can set its minimum gas price, and reject transactions with gas price lower than this value.

## Commission

The commission rate is the "tax" which validators get before distributing rewards to its delegators.

For example, a validator and its delegators get 1000 coins for rewards.

If the validator has set commission rate to 40%, then 400 coins are distributed to the validator.

The remaining 600 coins are then further distributed to delegators according to their delegation amounts.

The commission is for validators' cost on maintaining the nodes.

## Slashing

If any of the below happens:

 - a validator signed conflicting blocks (double signing)
 - a validator is not online for a long period of time (uptime failure)

Then the validator and its delegators will got punished by slashing (burning) a certain amount of their delegations.

### Double Signing

Double signing means signing (certifying) messages on conflicting blocks.

This is considered as malicious behavior, though this can also be caused by wrong failover setups.

If double signing is detected, then 5% of its delegations will be slashed, and the validator will be jailed permanantly, which means that the validator will not be able to participate in block production anymore.

### Uptime Failure

If a validator's uptime is less than 5% in pervious 10000 blocks, then 0.01% of its delegations will be slashed.

The validator will also get jailed, but once online again, it can unajil itself using the unjail transaction.

## Operations

Below are the basic operations about staking.

### Create Validator

Create a validator and stake some coins into the validator.

The Create Validator transaction must provide consensus public key, operator address, moniker (the name of the validator), amount to self-delegate, and parameters about commission rate.

The operator address will be used for managing the validator in the future.

Optionally, the transaction can also provide descriptive info about the validator, e.g. details, website, identity (e.g. Keybase / Uport).

### Delegate

Delegate coins to a validator.

Rewards will be accumulated, but will not be counted into delegation automatically.

### Unbond

Remove a delegation and take back coins.

The coins will be locked for 3 weeks before it can be moved freely.

### Redelegate

Move coins delegated on one validator to another.

This operation does not need to wait for unbonding period.

However, if user delegated to A and then redelegated from A to B, then the user needs to wait for 3 weeks before redelegating from B to C.

### Withdraw Rewards

Get the accumulated rewards from delegation.

These rewards will not be delegated automatically, so one may want to periodically withdraw rewards and delegate.

# Governanace

Governance is a mechanism for validators to vote for proposals about the chain.

The basic flow of governance is as follows:

```
          validator submit proposal
                      |
                      v
       deposit period (at most 2 weeks)
                      |
                      | after deposit period /
                      | collected enough deposit
                      v
collected enough deposit (1,000,000 LikeCoin)?  -------no-------> fail, no refund
                      |
                      | yes
                      v
          voting period (2 weeks)
                      |
                      | after voting period
                      v
                meet quorum?
(i.e. more than 40% voting power voted) -----------no-----------> fail, no refund
                      |
                      | yes
                      v
        more than 1/3 of voting power
          voted for 'no with veto'? -------------yes------------> fail, no refund
                      |
                      | no
                      v
   all voting power voted for 'abstain'? ----------yes----------> fail, refund
                      |
                      | no
                      v
    more than 50% non-abstain voting powers
                  voted 'yes'? ---------------no----------------> fail, refund
                      |
                      | yes
                      v
                 pass, refund
```

Below are some details.

## Deposit Period

The deposit period is for proposals to get nomination by LikeCoin deposits.

A proposal needs to get 1,000,000 LikeCoins deposit within 2 weeks before getting into voting stage.

If the proposal does not get enough deposit after 2 weeks, the proposal will fail, and the existing deposits will not be refunded.

Once the proposal gets enough deposit, it automatically enters the voting stage.

## Voting Period

In the voting period, validators can vote on the proposal for the options below:

 - yes
 - no
 - no with veto
 - abstain

A validator's voting power is proportional to delegations on this validator.

This power is counted only at the end of the voting period (i.e. 2 weeks), therefore delegators who are not satisfied with their validators' vote can redelegate to other validators.

Since voting power is counted only at the end of the voting period, the voting period will not end early like the deposit period.

## Voting Result

At the end of the voting period, validaots' votes will be counted. Details can be found in the graph above.

If the proposal does not meet quorum (i.e. less than 40% voting power voted), or is vetoed out (i.e. more than 1/3 voting power voted for 'no with veto'), then the deposits will not be refunded.