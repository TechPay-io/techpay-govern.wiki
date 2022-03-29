# Governance contract calls reference

## Place a vote

To make a proposal vote, the following parameters will be needed.

Parameters:
1. Address of a voter which receives the delegation. If sender is a self-voter, then sender address should be used
1. Proposal ID (number)
1. An array of choices. Number of choices must be equal to the number of options. Index of a choice in the array
corresponds to an index of option. Example: [0, 3, 4] represents "0 for option 0, 3 for option 1, 4 for option 2"
Make a vote from a self-voter:

         gov.vote(voter, proposalID, choices, {from: voter}); 

Make a vote from a delegator:

         gov.vote(delegatedTo, proposalID, choices, {from: voter});

Check out voting model for additional details.

## Checks


* Voter has a non-zero weight
* Vote with a tuple {voter, delegatedTo, proposalID} must not already exist
* Proposal isn't finalized
* Proposal voting has started
* Number of choices specified is equal to the number of options
* Every opinion is smaller than a number of opinion scales for the proposal

## Cancel a vote

To cancel a proposal vote, following parameters are required.

Parameters:

1.     Address of a voter to receive the delegation. If sender is a self-voter, then sender address should be used
1.     Proposal ID (number)

Cancel a vote from a self-voter:

        gov.cancelVote(voter, proposalID, {from: voter});

Cancel a vote from a delegator:
        gov.vote(delegatedTo, proposalID, {from: voter});

## Checks

* Proposal exists
* Proposal isn't finalized
* Proposal has no votes
* Caller is the proposal contract


