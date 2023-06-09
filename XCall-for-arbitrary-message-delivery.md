# Introduction

XCall is a BTP service for arbitrary message delivery without any authentication.

# Problems

To add the service to the BTP network, besides implementing service logic, it also requires verification of the codes to prevent forging messages and consuming too much fee for processing messages. These verification processes create problems that slow launches and limit creativity. To expand users and convenience, we need to improve our protocol.

# Resolution

To skip the verification of codes and solve fee payment problems, the user needs to pay the fee for executing service logic.
The followings are proposed designs.

## User pays for all transactions

There are two kinds of work required to relay messages. One is delivering messages with proof from the block. The other is delivering block updates. If it delivers a message after a long silence, then it needs to deliver a lot of block updates. And this causes big differences in costs for delivering a message ignoring other latency problems. It would be a very bad experience to pay a lot for delivering a single message besides the following user pays a small.

So, it's not usable.

## User pays for message delivery transactions

Block updates are delivered by relays, but a message with proof is delivered by a user.
Of course, a user may pay a fee for block updates. But it could be spread by an operator.
This could be ideal for a payment mechanism. But for handling messages, it comes with lots of other problems.

**Prevent multiple deliveries for a message**

If someone delivers a message multiple times, Only one delivery must be successful. It would be painful for DApp developer to handle it. And also this logic is common to all normal services. So, it should be implemented in the BTP framework. This means that the contract in the destination should record all results of message delivery.

**Handle random order deliveries by DApp**

Some services don't need to receive the messages in order. The other services expect ordered message delivery.
Later services need to handle it by themselves. The most developer expects ordered message delivery.
It increases the implementation cost.

**Prepare complex proof data by DApp**

Although all block updates are handled by relay with complicated codes, a user also needs to gather proof for messages. Gathering proof is too complex to be done by users. To ease this work, codes for gathering proof for each chain must be shared. But as you can imagine, it would be enlarged more and more whenever new blockchains are integrated. Sometimes, it may not fit the platform that the user uses.

So, it's too expensive.

## User pays for service delivery transactions (SELECTED)

Compared to prior solutions, it's a balanced solution.
Relays deliver messages to the intermediate contract of the target chain.
Then a user handles service delivery from the intermediate contract to the service contract.

The role of an intermediate contract is the followings.
* Confirm that the message is not forged and delivered at once
* Notify the actual sender of the message
* Sends result back on the actual delivery

A user sends a message to the destination paying a fee for message delivery to the intermediate contract.
Then it waits for the arrival of the message, then it dispatches the message to the service contract.
With this design, a user doesn't need to know about cryptographical stuff but uses normal smart contract features.

# Design

## Scenario

![XCall Diagram TX1](https://github.com/icon-project/btp2/assets/41312340/31874f14-ef67-4045-b8f1-1e884078ffa0)

![XCall Diagram TX2](https://github.com/icon-project/btp2/assets/41312340/fdd55980-d3ff-49e7-b3cc-e60ef92be988)

![XCall Diagram TX3](https://github.com/icon-project/btp2/assets/41312340/2cd9d84e-a422-43dc-a371-b1d3fa7c758a)


