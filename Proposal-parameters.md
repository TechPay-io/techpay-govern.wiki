# Proposal parameters
A proposal contract holds proposal parameters. If the proposal is executable, then it also defines an execution code.

Parameters:
* proposal type (uint): This parameter must match to an ID of a proposal template. The proposal will be validated according to the chosen template.
* execution type (uint): Execution type when proposal gets resolved. Possible options: 0 = not executable, 1 = call, 2 = delegatecall.
* minVotes (ratio): Minimum voting turnout for the proposal to get resolved. The ratio has 18 decimals.
* minAgreement (ratio): Minimum acceptable ratio of agreement for an option. It's guaranteed not to win otherwise. The ratio has 18 decimals.
* options (bytes32[]): List of options to vote for. Each option has a short title (no longer than 32 bytes).
* votingStartTime (unix timestamp): Date when the voting starts. See proposal states for details.
* votingMinEndTime (unix timestamp): Date of the earliest possible voting end. See proposal states for details.
* votingMaxEndTime (unix timestamp): Date of the latest possible voting end. See proposal states for details.

## Proposal template constraints

